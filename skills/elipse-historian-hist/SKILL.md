---
name: elipse-historian-hist
description: >
  Elipse E3/Power historization, 2 estratégias: **Hist** (SQL, schema explícito, requer DBServer)
  e **Historian** (Storage, BoxCar, licença separada). **🔴 `Hist.Indexes` NÃO é propriedade
  (erro 438): a coleção é FILHO — `hist.Item("Indexes")`; `Hist.Fields` É propriedade.** **"Gerar
  tabela" é CHECKPOINT MANUAL GUI-ONLY (sem API) só p/ CONSULTAR em DESIGN-TIME — tabela+índices
  nascem na ATIVAÇÃO do Domínio.** HistField Type é 0-6 (não só 0-3: fdNone/fdGUID/fdSingle).
  **Ordem da PK = ordem em que PrimaryKey=True é SETADO; precisa conter E3TimeStamp.**
  **CompressedTable=True grava só na variação maior que DeadBand (DeadBandUnit 0=%,
  1=absoluto).** **UseTagQuality default True em Hist novo, False em legado; UserTable=True
  read-only.** Triggers: "Hist", "Historian", "HistField", "HistIndex", "historiar",
  "WriteRecord", "StartAcquisition", "CompressionRate", "StorageSession", "gravar dados", "tabela
  histórica", "Gerar tabela", "CompressedTable", "DeadBandUnit", "UseTagQuality", "UserTable",
  "Hist.Indexes 438".
---

# Elipse E3 / Power — Historian & Hist (data historization)

The Elipse data historization layer — **two distinct strategies** with different trade-offs. Pick based on whether you need full SQL audit trail or compressed event-driven storage.

> ⚠️ **CHECKPOINT MANUAL OBRIGATÓRIO — "Gerar tabela"** (validado empiricamente 2026-06-09): após criar o `Hist` via script (TableName + HistFields), **antes de qualquer Consulta/E3Query funcionar contra essa tabela**, você precisa clicar no botão **"Gerar tabela"** no **painel de Propriedades do Hist → aba "Histórico"**. Isso materializa a estrutura da tabela emitindo o `CREATE TABLE` apropriado para o `SourceType` configurado no DBServer.
>
> **Vale para TODOS os 5 SourceTypes** (Access/Oracle/SqlServer/PostgreSQL/MySQL — o Elipse gera o DDL específico de cada engine):
> - **Access (`.accdb`)** → cria tabela no arquivo, colunas com tipos Jet/ACE
> - **SQL Server** → `CREATE TABLE` com tipos T-SQL (NVARCHAR/DATETIME2/etc.)
> - **Oracle** → `CREATE TABLE` com tipos Oracle (VARCHAR2/NUMBER/TIMESTAMP)
> - **PostgreSQL** → `CREATE TABLE` com tipos PG (TEXT/INTEGER/TIMESTAMP)
> - **MySQL** → `CREATE TABLE` com tipos MySQL (VARCHAR/INT/DATETIME)
>
> **Sem este passo, o banco existe mas a tabela do Hist não existe lá dentro** — a consulta à tabela inexistente **dá erro** `80040E37` (tabela não encontrada): `E3Query.GetADORecordset()` devolve o erro e `rs = Nothing`, em runtime (Viewer) e em design-time (Studio). E3Browser/E3Chart/relatórios que consomem essa Consulta ficam sem dados. Não há método VBScript exposto na API oficial para automatizar essa geração — é GUI-only.
>
> 🔴 **Escopo exato deste bloqueio (empírico 7.0.593): é um bloqueio de DESIGN-TIME, não de gravação.**
> A tabela **e os índices também são criados na ATIVAÇÃO do Domínio** — subir o Domínio emite o DDL sozinho (mesma
> mecânica do Storage). Ou seja: o "Gerar tabela" **antecipa** a estrutura para que se possa *consultar
> antes de rodar*; ele **não** é pré-requisito para o `Hist` gravar. Numa automação headless que sobe o Domínio
> (`E3Admin /Start`), o `CREATE TABLE` sai de graça na 1ª ativação e o checkpoint GUI deixa de ser bloqueante —
> o que ainda quebra é montar Consulta/Browser/Chart **em design-time** contra uma tabela que ainda não existe
> (a cascata abaixo).
>
> **Diálogo de sucesso:** *"A estrutura de tabelas foi criada com sucesso."*
>
> **Pré-requisitos:** (1) DBServer configurado e testado (Testar Conexão OK); (2) Hist com TableName + Fields + ScanTime; (3) HistFields apontando para tags reais (`Link = "Dados.Nivel1.Value"`).
>
> #### 🔗 Dependências cascateadas — quem QUEBRA até "Gerar tabela" rodar (validado 2026-06-09)
>
> Esquecer o "Gerar tabela" não afeta só o próprio Hist — **TUDO que consome a tabela Hist quebra** (por script, a consulta devolve erro `80040E37`; nos objetos visuais o sintoma é ficar sem dados). Lista exaustiva:
>
> | Objeto downstream | Sintoma sem Gerar tabela | Onde aparece |
> |-------------------|--------------------------|--------------|
> | **E3Query (`Consulta1`)** com `AddTable "HistoricoNivel"` | Aba "Visualizar" da Query mostra "Erro ao executar consulta" / fica vazia | `TelaGrafico.Consulta1` ou DataServer-level |
> | **E3Browser** com `SourceQuery=Consulta1` | Grid vazio (header só, sem rows). `RetrieveE3QueryFields` falha em popular `Fields` collection | `TelaGrafico.BrowserHistorico` |
> | **E3Chart historic pens** (`DataSourceType=1`, query pointing to Hist) | Penas sem dados — tracejado fica no zero ou tela cinza | `TelaGrafico.E3Chart` |
> | **E3SectionReport `Query`** apontando para Hist | Report exporta vazio (eof=True imediato no FetchData) | `RelatorioNivel.Consulta1` |
> | **Scripts** que fazem `query.Execute` ou `GetADORecordset` contra Hist | Erro `80040E37` (tabela não encontrada) e `rs = Nothing` — não é recordset vazio; trate o `Err` | Qualquer script VBS/VB.NET |
>
> **Cascata típica visível:** o usuário rodou o Setup_Studio.vbs, vai para TelaGrafico em runtime, vê o E3Browser com **headers mas sem rows** e o E3Chart com **penas sem dados**. Conclusão imediata: "rode Gerar tabela manualmente" (e re-configure a Consulta se ela tiver sido criada antes).
>
> #### ⏰ Ordem de operações canônica (com Gerar tabela)
>
> ```
> 1. [SCRIPT]  Criar DBServer + configurar (SourceType + SourceDatabase)
> 2. [SCRIPT]  Criar Hist + TableName + HistFields (apontando para Tags)
> 3. ► [GUI] ◄ "Gerar tabela" no Hist (botão em Propriedades → Histórico)  ← BLOCKER do passo 4 (design-time);
>             se a app for subir por E3Admin /Start, a 1ª ativação já cria a tabela
> 4. [SCRIPT]  Criar E3Query/E3Browser/E3Chart pens/Report que consomem Hist
>             OU configurar manualmente via GUI (`AddTable`/`AddField`)
> 5. [SCRIPT]  StartAcquisition (se quiser iniciar a coleta)
> 6. F9       Executar — dados começam a aparecer
> ```
>
> **Anti-padrão (sintoma típico):** trocar a ordem de 3 e 4. Se você criar a Consulta1 ANTES do "Gerar tabela", o E3Query tenta validar a tabela na criação, falha, e a Consulta fica num estado inconsistente. **Solução:** delete a Consulta, faça "Gerar tabela", recrie a Consulta.

> **Companion skills:**
> - [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) — the source tags being historized
> - [`elipse-dbserver`](../elipse-dbserver/SKILL.md) — the database connection that both Hist and Historian depend on
> - [`elipse-e3query`](../elipse-e3query/SKILL.md) — querying historized data (especially `qtStorage` mode for Historian)
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md) — historic pens that consume Hist/Historian data
> - [`elipse-e3report`](../elipse-e3report/SKILL.md) — reports built on historized data
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — orchestration pattern for creating these via VBS

---

## 🎯 Decisão: Hist vs Historian

```
┌──────────────────────────────────────────────────────────────┐
│  Hist  (SQL-style)                                            │
│  Schema explícito você define · Tabela SQL real · Sem comp.  │
│  Audit trail completo · Queries flexíveis · Licença base     │
│  ✅ Use quando: precisa SQL access; reports complexos;       │
│     integração com BI; baixa frequência (1Hz, segundos)      │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  Historian  (Storage proprietário)                            │
│  Schema auto-gerado · BoxCar/BackSlope · DeadBand-driven     │
│  Compactação inteligente · Licença Storage separada          │
│  ✅ Use quando: muitas tags + alta frequência; armazenamento │
│     compacto; tendências contínuas; lossless suficiente      │
└──────────────────────────────────────────────────────────────┘
```

| Critério | **Hist** | **Historian** |
|----------|----------|---------------|
| Storage | Tabela SQL (você controla schema) | Formato proprietário comprimido |
| `DBServer` | **Obrigatório** | **Obrigatório** |
| Trigger de escrita | Time-based (`ScanTime`) ou manual via `WriteRecord` | Event-based (`DeadBand` excedido) + scan |
| Compressão | Nenhuma (SQL nativo) | BoxCar / BackSlope (lossless quando DeadBand respeitado) |
| Schema | Manual (Fields + Indexes + PrimaryKey) | Auto-gerado a partir de IStorageFields |
| Type enum | `0=fdText/1=fdInteger/2=fdDouble/3=fdDateTime` | `0=eStorageDouble/1=eStorageBit/2=eStorageText/3=eStorageInteger` |
| Licença | Base | **Storage (separada)** |
| Custom queries | Direto via SQL | Via E3Query qtStorage mode |
| Best for | Audit, BI, queries complexas | Trending, alta freq., compactação |

---

## 1️⃣ Hist — SQL-style historian

Cria uma tabela SQL no DBServer, com colunas (Fields) que você define explicitamente, e popula linhas em `ScanTime` regular OU sob comando manual via `WriteRecord()`.

### Estrutura

```
Hist                                     ObjectType: "Hist"  (file-level: CreateFile "DB.Hist")
  ├── DBServer (link string)             aponta pro DBServer destino
  ├── TableName (string)                 nome da tabela SQL
  ├── Fields (HistFieldsCollection)      ⚙ SINGLETON auto-criado (nome fixo "Fields"); já vem com HistField "E3TimeStamp"
  │     └── HistField                    cada coluna (Field, Link, Type, Size, PrimaryKey)
  ├── Indexes (HistIndexesCollection)    ⚙ SINGLETON auto-criado (nome fixo "Indexes"); já vem com HistIndex "IndexE3Timestamp"
  │     └── HistIndex
  │           └── HistIndexField         coluna do índice — filho DIRETO do HistIndex
  └── PrimaryKey (HistPrimaryKey)        nome fixo; nasce ao setar HistField.PrimaryKey=True, ou por AddObject SEM nome (1 por Hist)
        └── HistPrimaryKeyField
```

> 🔬 **Estrutura confirmada empiricamente (2026-06-24, E3 7.0.547):**
> - `Fields` (HistFieldsCollection) e `Indexes` (HistIndexesCollection) são **singletons auto-criados** com o `Hist` (nomes fixos). **Não se faz `AddObject` deles** (`Hist.AddObject("HistFieldsCollection")` = erro 5) — eles **já existem**. Um `Hist` recém-criado já traz o campo `E3TimeStamp` e o índice `IndexE3Timestamp`.
> - 🔴 **As duas coleções NÃO se acessam do mesmo jeito** (empírico 7.0.593): **`Hist.Fields` É propriedade** (`hist.Fields.AddField …` funciona), mas **`Hist.Indexes` NÃO existe como propriedade** → **erro 438**. A coleção de índices é **FILHO**: obtenha-a com **`hist.Item("Indexes")`** e aí `.AddObject "HistIndex", …` funciona. `hist.AddObject "HistIndex"` direto no `Hist` também falha (`-2147467259`).
>   ```vb
>   Set idxs = hist.Item("Indexes")            ' ✅  (hist.Indexes = erro 438)
>   Set idx  = idxs.AddObject("HistIndex", True, "IXA")
>   ```
> - **`HistIndexField` é criado diretamente no `HistIndex`** (`HistIndex.AddObject("HistIndexField", …)` — pai declarado na tabela de classes do AddObject, confirmado por AddObject + enumeração). **`HistIndexFieldsCollection` NÃO existe** — nem como classe AddObject (não está nas 243 da tabela) nem como propriedade: `idx.Fields` retorna **erro 438 ("Object doesn't support this property or method")**. As colunas do índice são **filhas diretas** do `HistIndex`; itere com `For Each f In idx`.
> - **`HistPrimaryKey` tem nome fixo `PrimaryKey` e é um só por `Hist`.** Nasce automaticamente ao setar **`HistField.PrimaryKey = True`**, ou por **`hist.AddObject("HistPrimaryKey", True)` SEM ObjectName** (medido no 7.0.681). Com nome próprio dá **erro 5**; uma 2ª chamada dá `0x80004005`. O `HistPrimaryKeyField` entra nele normalmente, quantos quiser.
> - O mesmo vale para o `Historian`: `Fields` (IStorageFieldsCollection) é singleton auto-criado.
> - 🔴 **`HistField.Field` nasce VAZIO e não persiste** quando seria igual ao nome do objeto → para **localizar** um campo já existente (ex.: o `E3TimeStamp` que vem de fábrica) itere por **`.Name`**, não por `.Field` (empírico 7.0.593 — foi o que fez uma rotina de marcação de PK concluir que o `E3TimeStamp` não existia).
> - **`HistIndex.IndexName` vazio (default)** → o E3 nomeia o índice no banco **`<tabela>_<nome do objeto>`** (ex.: `MinhaTabela_IXA`), e a PK do `Hist` sai como **`<tabela>_E3INDEX`**; nomes **truncados a 30 caracteres** (limite do Oracle). Confirmado 7.0.593.
> - **O `Hist` também cria a tabela auxiliar `<tabela>_Fields`** — não é exclusividade do `Historian`.
> - 🔴 **Tabela e índices são criados na ATIVAÇÃO do Domínio**, não no checkpoint GUI: subir o Domínio já emite o DDL (mesma mecânica do Storage). O *"Gerar tabela"* (ver [`elipse-dbserver`](../elipse-dbserver/SKILL.md)) é a **antecipação em design-time**, necessária para *consultar* antes de rodar — não é pré-requisito para o `Hist` gravar. Confirmado 7.0.593.

### Propriedades do `Hist`

| Property | Default | Meaning |
|----------|---------|---------|
| `DBServer` | `""` | Nome do DBServer destino — **obrigatório** |
| `TableName` | `""` | Nome da tabela SQL — **obrigatório** |
| `ScanTime` | 1000 ms | Intervalo de gravação automática (`0` = só manual via `WriteRecord`) |
| `EnableDiscard` | False | Liga descarte automático de registros antigos |
| `DiscardInterval` / `DiscardTimeUnit` | 1 / 2 (Month) | Janela de retenção principal |
| `EnableBackupTable` | **False** | Mantém tabela de backup (espelho) antes de descartar — ligue junto com `EnableDiscard`. ⚠️ O espelho é **POSICIONAL**: a `<tabela>_Backup` tem de nascer com as colunas na **mesma ordem física** da principal — ver *Ordem das colunas da tabela de backup* abaixo |
| `BackupDiscardInterval` / `BackupDiscardTimeUnit` | 12 / 2 (Month) | Retenção do backup (deve ser > main) |
| `VerificationInterval` / `VerificationUnit` | 1 / 2 (Month) | Frequência da verificação de descarte |
| `CacheSize` | 1 | Registros por batch enviado ao DB (performance) |
| `CompressedTable` | False | Liga o modo **Tabela Comprimida** do Hist — em vez de gravar 1 linha por scan, só grava quando o valor varia além do `DeadBand` (estilo Historian, mas dentro de uma tabela SQL normal). Confirmado via typelib. |
| `DeadBand` | 0 | Banda morta **da Tabela Comprimida** (`Hist.DeadBand`, distinto do `DeadBand` do Historian/IStorageField). Só tem efeito com `CompressedTable=True`: min change pra gravar (0 = sempre grava no scan). Confirmado via typelib. |
| `UseTagQuality` | **True** (Hist novo) | usa a Quality real do tag (grava coluna `Quality` nos registros). ⚠️ Um Hist **NOVO** nasce com `True`; o `False` é o valor de um objeto legado carregado sem a prop persistida. |
| `EnableQualityLogs` | False | True → o histórico começa com um registro de quality ruim (`0`) datado 1 segundo antes do primeiro registro real (marca gap de início). Confirmado via typelib. |
| `UserTable` | False | True → modo **UserTable**: aponta pra tabela existente e não cria/gerencia o schema (sem índices automáticos). Confirmado via typelib. |

### Métodos

| Método | Efeito |
|--------|--------|
| `StartAcquisition()` | Inicia gravação periódica |
| `StopAcquisition()` | Pausa gravação |
| `WriteRecord()` | Grava um registro **imediatamente** (mesmo se `ScanTime=0`) |

### `HistField` (coluna)

| Property | Meaning |
|----------|---------|
| `Field` | **Nome da coluna na tabela SQL (read/write).** Em branco = usa o nome do objeto. ⚠️ É `Field` — **NÃO existe `Name`** no HistField. |
| `Link` | Caminho do tag/expressão (ex: `"Dados.Nivel1.Value"`) |
| `Type` | Tipo da coluna — ver enum abaixo |
| `Size` | Tamanho (relevante pra strings) |
| `PrimaryKey` | Boolean — se True, cria `HistPrimaryKey` automaticamente |

> Membros do `HistField`: **`Field`, `Link`, `Type`, `Size`, `PrimaryKey`** (não há `Name` **como membro do HistField** — mas o objeto tem `.Name` de EcoObject, que é o que sobra quando `Field` está vazio; ver a nota empírica acima).

> 🔴 **Ordem das colunas da chave primária** (empírico 7.0.593): a ordem das colunas da
> `HistPrimaryKey` segue a **ordem em que `HistField.PrimaryKey = True` é setado** — **não** a ordem dos
> `HistField` na coleção. Setar `K1` antes de `E3TimeStamp` produz a chave `(K1, E3TimeStamp)`, ainda que
> `E3TimeStamp` seja a primeira coluna da tabela.
> Consequência prática: **a chave precisa conter o `E3TimeStamp` para ser única** — sem ele, a partir do 2º
> registro com os mesmos valores de chave o banco recusa o `INSERT` por violação de unicidade, e o erro vai **só
> para o log** (`.etl`), sem caixa nem erro no script — é o comportamento previsto. Cada `INSERT` recusado é
> **tentado 6 vezes** e depois **descartado** (no Access, erro 3022 de chave duplicada no `.etl`; na parada,
> `AsyncDiscardedOps` conta os descartes). A chave em si **é criada** numa tabela nova: nasce na ativação, com a
> tabela ainda vazia. Ela só **fica sem existir** quando é aplicada sobre uma tabela que **já tem linhas
> repetidas** (PK incluída depois, ou tabela reaproveitada): a chave não é criada, a tabela segue aceitando
> linhas e, no Access, essa falha **não aparece no `.etl` padrão**.
> **Regra: inclua o `E3TimeStamp` na PK** e, ao incluir PK num Hist que já gravou, confira no banco se ela nasceu.
> Como o `E3TimeStamp` é a
> primeira coluna da tabela, configurar `(K1, E3TimeStamp)` é o caminho para montar de propósito uma chave cuja
> ordem **difira** da ordem física das colunas.

### `HistFieldsCollection` — gerenciar as colunas (confirmado via typelib)

| Membro | Efeito |
|--------|--------|
| `AddField([Name], [SourceLink], [Type], [Size])` | Adiciona uma coluna e retorna o `HistField`. ⚠️ **Nome inválido é RECUSADO** — ver abaixo |
| `DeleteField(Index)` | Remove a coluna no índice (ou nome) informado |

```vb
hist.Fields.DeleteField 2              ' remove a 3ª coluna (índice)
hist.Fields.DeleteField "Temperatura2" ' ou pelo nome
```

> 🔴 **Nome de `HistField`: o que é inválido, e o que acontece com cada caminho** (empírico 7.0.597).
> Nome inválido = **string vazia** *ou* uma das **6 palavras reservadas**, *case-insensitive*:
> `true`, `false`, `nothing`, `null`, `empty`, `application` (é a validação de nomes genérica do E3, não algo
> do Histórico). **Não há restrição de caracteres.**
>
> | caminho | nome reservado | nome vazio |
> |---|---|---|
> | **script** — `Fields.AddField("false")` | **FALHA** (erro ≠ 0) e **não cria** o campo | **aceito**, usa o nome **default `Campo1`** |
> | **CSV/import** | `E3_E_INVALID_ITEM_NAME` | idem ao script |
> | **carga de app da era 4.x** (formato legado de campos) | **auto-rename** para `Campo_<nome>` | inalcançável (nenhum editor jamais aceitou) |
>
> - ⚠️ Não confunda o **default de criação** (`Campo1`, `Campo2`, …) com o **substituto de rename**
>   (`Campo_false`): são mecanismos diferentes. Um `AddField("")` **não** gera `Campo_`.
> - O auto-rename só é alcançável carregando aplicação da **era 4.x**: os campos viraram objetos nativos no
>   **5.0 build 261**, e o editor do **260 já recusa** nome reservado. Se o substituto **colidir** com um
>   campo existente, o E3 desambigua com sufixo numérico (`Campo_false2`) e **nenhum campo é
>   descartado**.
> - 📌 Até 7.0.551 esse caminho de auto-rename tinha um **use-after-free** latente — corrigido no
>   **7.0.552**, sem efeito observável em uso normal.

### `HistField.Type` enum (`FieldTypes`) — ✅ via typelib: vai de 0 a 6!

| Valor | Constante | Tipo SQL |
|-------|-----------|----------|
| `0` | `fdText` | VARCHAR / NVARCHAR |
| `1` | `fdInteger` | INTEGER / INT |
| `2` | `fdDouble` | FLOAT / NUMERIC |
| `3` | `fdDateTime` | DATETIME / TIMESTAMP |
| `4` | `fdNone` | (sem tipo / não tipado) |
| `5` | `fdGUID` | GUID / UNIQUEIDENTIFIER |
| `6` | `fdSingle` | REAL (float 32-bit) |

> ⚠️ **Correção (via typelib):** a skill antes listava só 0-3. O enum real `FieldTypes` tem **7 valores (0-6)** — faltavam `fdNone=4`, `fdGUID=5`, `fdSingle=6`.

> ⚠️ **Atenção**: este enum é **diferente** do enum do `IStorageField` do `Historian` — mesmos números, semânticas diferentes!

### `HistIndex` (índice da tabela)

| Property | Meaning |
|----------|---------|
| `IndexName` | Nome do índice no SQL |
| `Unique` | Boolean — restrição de unicidade |

> ⚠️ **NÃO existe propriedade `Fields` no `HistIndex`** (`idx.Fields` → **erro 438**; confirmado empiricamente 2026-06-24). A skill antes listava `Fields` aqui — **errado**. Os campos do índice (`HistIndexField`) são **filhos diretos** do `HistIndex`: crie com `idx.AddObject("HistIndexField", True, "x")` e itere com `For Each f In idx`.

### `HistIndexField`

| Property | Meaning |
|----------|---------|
| `Field` | Coluna participante |
| `Order` | `EFieldOrder` (via typelib): `foAscending`=0 / `foDescending`=1 |

> ⚠️ Índices **não podem ser inseridos em tabelas existentes** (`UserTable=True`).

### Enums adicionais confirmados via typelib
- **`DBTimeUnit`** (Discard/BackupDiscardTimeUnit): dtHour=0 / dtDay=1 / **dtMonth=2 (default)** / dtMinute=3
- **`DBSubType`**: stContinuous=0 / stBatch=1 — modo do Hist (contínuo por ScanTime vs batch/lotes)
- **`EHistoriatorType`** (como uma Tag é historiada): htNotHistorizing=-1 / htDBServer=0 (Hist) / htStorage=1 (Historian) / htEPM=2 (Elipse Plant Manager)

### Exemplo completo — criar via script

```vb
Sub CriarHistTemperaturas()
    Dim hist, fld
    
    ' Cria o Hist (filho do projeto, não da Tela!):
    ' (no Studio, criar via Application.CreateFile "MeuPrj", "DB.Hist", "HistTemperaturas", , False, False)
    Set hist = Application.GetObject("HistTemperaturas")
    
    hist.DBServer  = "BancoDados"
    hist.TableName = "Temperaturas"
    hist.ScanTime  = 5000          ' grava a cada 5s
    hist.EnableDiscard = True
    hist.DiscardInterval = 6
    hist.DiscardTimeUnit = 2       ' 2 = Month → mantém 6 meses
    
    ' 🔴 NÃO crie o E3TimeStamp: o Hist novo JÁ nasce com ele. AddField("E3TimeStamp") cria
    ' uma coluna "E3TimeStamp2" sem link (valor constante); marcada como PrimaryKey, ela barra
    ' todo INSERT depois do 1º (medido no Power 7.0.656: 1 registro por tabela).
    ' Para marcar a PK no E3TimeStamp existente, localize-o por .Name (ver nota sobre HistField.Field).
    
    ' Tags a historizar:
    Set fld = hist.Fields.AddField("Temperatura1")
    fld.Link = "Dados.Temp1.Value"
    fld.Type = 2                   ' fdDouble
    
    Set fld = hist.Fields.AddField("Temperatura2")
    fld.Link = "Dados.Temp2.Value"
    fld.Type = 2
    
    Set fld = hist.Fields.AddField("Operador")
    fld.Link = ":Viewer1.User"
    fld.Type = 0                   ' fdText
    fld.Size = 50
    
    ' Inicia gravação:
    hist.StartAcquisition
End Sub
```

### Gravação manual (`WriteRecord`)

Útil pra **registros sob demanda** — ex: evento de batch finalizado:

```vb
Sub BtnFimBatch_Click()
    ' Grava UM registro agora (não periódico):
    Application.GetObject("HistBatches").WriteRecord
End Sub
```

Combinado com `ScanTime = 0`, vira **historian event-only** — só grava quando você chama.

---

## 2️⃣ Historian — Storage proprietário com compressão

Usa um formato de armazenamento próprio do Elipse com **compressão BoxCar/BackSlope** — algoritmos que só gravam pontos quando a mudança excede um `DeadBand`, preservando reprodução fiel da curva (lossless até a tolerância configurada).

> **Licença separada** — Storage não vem na licença base do Elipse Power. Confirme antes de modelar a arquitetura.

### Estrutura

```
Historian                                ObjectType: "Historian"
  ├── DBServer (link)                    armazenamento ainda usa SQL
  ├── TableName                          tabela interna proprietária
  └── Fields (IStorageFieldsCollection)  campos com DeadBand individual
        └── IStorageField                cada campo (Link, Type, DeadBand, MaxRecTime, MinRecTime)
```

### Propriedades do `Historian`

| Property | Default | Meaning |
|----------|---------|---------|
| `DBServer` | `""` | Banco onde os blocos comprimidos vão |
| `TableName` | `""` | Tabela proprietária no banco |
| `CompressionRate` | — | Taxa de compressão configurada |
| `StringFieldSize` | 500 | Tamanho máximo de fields tipo string |
| `CacheSize` | 10 | Batch writes (registros por lote; mín 1) |
| `EnableDiscard` / `DiscardInterval` / `DiscardTimeUnit` | — | Retenção (igual Hist) |
| `EnableBackupTable` / `BackupDiscardInterval` / `BackupDiscardTimeUnit` | — | Backup retention |
| `VerificationInterval` / `VerificationUnit` | — | Verificação periódica |
| `UseIncludeInIndexes` | False | **Só PostgreSQL.** True → inclui as colunas `FieldValue` e `Quality` nos índices (cláusula `INCLUDE`), acelerando queries que só leem esses campos. Sem efeito nos outros SourceTypes. Confirmado via typelib. |

### Métodos

| Método | Efeito |
|--------|--------|
| `StartAcquisition()` | Inicia gravação |
| `StopAcquisition()` | Pausa gravação |
| `CreateNewSession([DefaultType], [DefaultMinRecTime], [DefaultMaxRecTime], [DefaultDeadBand], [DefaultDeadBandUnit], [DefaultScanTime])` | Retorna um `StorageSession` para batch programático. Todos os args são **opcionais** com defaults (via typelib): `DefaultType=eStorageDouble` (0), `DefaultMinRecTime=0`, `DefaultMaxRecTime=3600`, `DefaultDeadBand=1`, `DefaultDeadBandUnit=dbAbsolute` (1), `DefaultScanTime=0`. Esses defaults são herdados por campos adicionados via `session.AddField` sem parâmetros explícitos. Chamar `CreateNewSession()` sem args funciona. |

### `IStorageField` (cada campo do Historian)

| Property | Meaning |
|----------|---------|
| `Link` | Tag source. ⚠️ `IStorageField` **não tem `Name`** ( — membros: `Link`/`Type`/`MinRecTime`/`MaxRecTime`/`DeadBand`/`DeadBandUnit`/`ScanTime`). |
| `Type` | Ver enum abaixo |
| `DeadBand` | Min change pra gravar — fundamental no Historian |
| `DeadBandUnit` | **`0`=dbPercent / `1`=dbAbsolute** ( — 0 é PERCENT, não absoluto) |
| `MaxRecTime` | Tempo máximo sem gravar (segundos) — força registro mesmo sem mudança |
| `MinRecTime` | Tempo mínimo entre gravações (ms) — anti-flicker |
| `ScanTime` | Período de varredura/polling do campo (ms) |

### `IStorageField.Type` enum (DIFERENTE do HistField!)

| Valor | Constante | Tipo |
|-------|-----------|------|
| `0` | `eStorageDouble` | Float 64-bit |
| `1` | `eStorageBit` | Boolean / bit |
| `2` | `eStorageText` | String |
| `3` | `eStorageInteger` | Integer |

> ⚠️ **NÃO confundir** com `HistField.Type` — o Historian usa `eStorage*`, o Hist usa `fd*`. Mesmos números, NOMES diferentes, semânticas semelhantes (Double/Integer/Text vs Bit-extra).

### `IIStorageFieldsCollection` — gerenciar os campos do Historian (confirmado via typelib)

| Membro | Efeito |
|--------|--------|
| `AddField(FieldLink, [FieldName], [FieldType], [FieldMinRecTime], [FieldMaxRecTime], [FieldScanTime], [FieldDeadBand], [FieldDeadBandUnit])` | Adiciona um campo (⚠️ 1º arg é o **LINK**) e retorna o `IStorageField` |
| `DeleteField(Index)` | Remove o campo no índice (ou nome) informado |
| `RemoveAll()` | Remove **todos** os campos da coleção de uma vez |

```vb
h.Fields.DeleteField "Pressao"     ' remove um campo pelo nome (ou índice)
h.Fields.RemoveAll                 ' limpa todos os campos
```

### `StorageSession` — batch writes programáticos

Permite escrever múltiplos valores manualmente, com timestamp customizado, sem depender do scan:

```vb
Sub GravarLoteHistorico()
    Dim session, hist
    Set hist = Application.GetObject("HistorianProcesso")
    Set session = hist.CreateNewSession()
    
    ' Adiciona valores ao lote — AddValue é POR CAMPO:
    ' AddValue(FieldName, Timestamp, Quality, Value)   []
    session.AddField "Temperatura"
    session.AddField "Pressao"

    session.AddValue "Temperatura", Now, 192, 45.6     ' campo, timestamp, quality(192=Good), valor
    session.AddValue "Pressao",     Now, 192, 8.2
    session.AddValue "Temperatura", DateAdd("s",-1,Now), 192, 45.1
    session.AddValue "Pressao",     DateAdd("s",-1,Now), 192, 8.0

    session.Commit       ' grava tudo no DB de uma vez
End Sub
```

### Exemplo — criação via script

> 🔴 **ORDEM DOS ARGS INVERTIDA vs Hist:** no Historian o **1º arg de `AddField` é o LINK** (`AddField(FieldLink, [FieldName], …)`), ao contrário do `Hist.Fields.AddField(Name, SourceLink, …)` onde o 1º é o NOME. Copiar a ordem do Hist faz o field historiar a tag errada **silenciosamente**. Idem: `DeadBandUnit = 0` é **dbPercent** (% do range), `1` é **dbAbsolute** — para DeadBand em unidade de engenharia (ex.: 0.5°C) use `1` (ver tabelas acima).

```vb
Sub CriarHistorianProcesso()
    Dim h, f
    Set h = Application.GetObject("HistorianProcesso")
    
    h.DBServer  = "BancoDados"
    h.TableName = "HistProcesso"
    h.StringFieldSize = 100
    
    ' Field com DeadBand 0.5°C — só grava se variar > 0.5:
    Set f = h.Fields.AddField("Temperatura")
    f.Link        = "Dados.Temp1.Value"
    f.Type        = 0           ' eStorageDouble
    f.DeadBand    = 0.5
    f.DeadBandUnit = 1          ' 1=dbAbsolute (0 seria dbPercent)
    f.MaxRecTime  = 60          ' força gravação a cada 60s mesmo sem mudança
    f.MinRecTime  = 1000        ' não grava mais de 1x por segundo
    f.ScanTime    = 100         ' lê a cada 100ms, decide se grava
    
    ' Bit (status digital):
    Set f = h.Fields.AddField("MotorLigado")
    f.Link = "Dados.Motor1.Status"
    f.Type = 1                  ' eStorageBit (Boolean)
    
    h.StartAcquisition
End Sub
```

---

## Retention (descarte de dados antigos) — comum aos dois

| Property | Default | Effect |
|----------|---------|--------|
| `EnableDiscard` | False | Liga o descarte automático |
| `DiscardInterval` + `DiscardTimeUnit` | 1 + 2 (Month) | Janela de retenção principal |
| `EnableBackupTable` | **False** | Mantém uma tabela espelho dos dados descartados |
| `BackupDiscardInterval` + `BackupDiscardTimeUnit` | 12 + 2 (Month) | Retenção do backup (deve ser > main) |
| `VerificationInterval` + `VerificationUnit` | 1 + 2 (Month) | Frequência da verificação |

### Time unit enum

| Valor | Constante | Unidade |
|-------|-----------|---------|
| `0` | `dtHour` | Horas |
| `1` | `dtDay` | Dias |
| `2` | `dtMonth` | Meses (**padrão**) |
| `3` | `dtMinute` | Minutos |

### Exemplo — manter 30 dias, backup 6 meses

```vb
hist.EnableDiscard          = True
hist.DiscardInterval        = 30
hist.DiscardTimeUnit        = 1          ' dtDay
hist.EnableBackupTable      = True
hist.BackupDiscardInterval  = 6
hist.BackupDiscardTimeUnit  = 2          ' dtMonth
hist.VerificationInterval   = 1
hist.VerificationUnit       = 1          ' verifica diariamente
```

> **Regra:** `BackupDiscardInterval` (em unidades absolutas) deve ser **maior** que `DiscardInterval`, senão o Elipse ajusta automaticamente pra o dobro.

### 🔎 Oráculo: a política de descarte de cada tabela sai no log

Desde o **7.0.584**, ao **gerar/abrir** as tabelas o E3 registra a política **efetiva de cada
uma**, uma linha por tabela:

```
DB  Table 'SelfHealing_Steps' discard policy: ON, older than 5 minute(s), run every 1 hour(s); backup ON, discard older than 6 minute(s)
DB  Table 'SelfHealing_Simulations' discard policy: ON, older than 2 month(s), run every 1 hour(s); backup OFF, discard older than 6 minute(s)
```

Use isso em vez de reler as props: é o que a tabela **realmente** recebeu, tabela por tabela, e denuncia de
uma vez unidade errada, backup ligado onde não devia e — onde houver mais de um grupo de retenção — tabela
caída no grupo errado.

⚠️ **Alcance declarado:** a linha está **provada** nas tabelas do **Self-Healing** (é onde a feature foi
testada). A descrição da mudança diz que "deve funcionar tanto para as tabelas do self healing, como
de histórico normal e de alarmes" — plausível (é o caminho de tabela do DB), mas **não verificado** para
`Hist` nem para `AlarmServer`: a validação usou contagem de linhas por tabela, não esta linha. Se
depender dela num Hist, **confirme antes**.

🔗 **Cuidado com a analogia:** no **Power**, o Self-Healing **não** segue mais o modelo de descarte único
desta seção — desde o 7.0.584 tem **dois grupos** (eventos × diagnósticos), com idade e flag de backup
próprias, e só `EnableDiscard`, a verificação e a retenção do backup ficam compartilhados. Ver
[`elipse-power`](../elipse-power/SKILL.md) → `ISelfHealingStudy`.

---

## Como consultar dados historizados

### Hist → query SQL direto via E3Query

```vb
' Query qtDBServer (SQL puro):
Set q = Screen.Item("Consulta1")
q.QueryType  = 0                     ' qtDBServer
q.DataSource = "BancoDados"
q.AddTable "Temperaturas"
q.AddField  "E3TimeStamp"
q.AddField  "Temperatura1"
q.Where = "E3TimeStamp BETWEEN #<%DataIni%># AND #<%DataFim%>#"   ' variável de data = #<%Nome%>#
q.SetVariableValue "DataIni", DateAdd("d", -1, Now)
q.SetVariableValue "DataFim", Now
Set rec = q.GetADORecordset()
```

> Detalhes em [`elipse-e3query`](../elipse-e3query/SKILL.md).

### Historian → query qtStorage

```vb
' Query qtStorage (função sobre Tags armazenados):
Set q = Screen.Item("Consulta1")
q.QueryType    = 1                   ' qtStorage
q.DataSource   = "HistorianProcesso"
q.FunctionType = 5                   ' ftSampledData
q.AddStorageTag "Dados.Temp1.Value", 0    ' 0=Double
q.SetVariableValue "StartTime",    DateAdd("h",-1,Now)
q.SetVariableValue "EndTime",      Now
q.SetVariableValue "TimeInterval", 60     ' amostragem a cada 60s
Set rec = q.GetADORecordset()
```

---

## Padrões úteis

### Audit log de eventos importantes

```vb
' Hist com ScanTime=0, escrita apenas via WriteRecord:
Sub CriarAuditLog()
    Dim h, f
    Set h = Application.GetObject("AuditLog")
    h.DBServer = "BancoDados"
    h.TableName = "AuditTrail"
    h.ScanTime = 0                   ' só manual!
    
    Set f = h.Fields.AddField("Quando")    : f.Type = 3 : f.PrimaryKey = True
    Set f = h.Fields.AddField("Operador")  : f.Type = 0 : f.Size = 50
    Set f = h.Fields.AddField("Acao")      : f.Type = 0 : f.Size = 200
    Set f = h.Fields.AddField("Valor")     : f.Type = 2
End Sub

' Disparar registro em qualquer evento:
Sub RegistrarAcao(operador, acao, valor)
    Dim h
    Set h = Application.GetObject("AuditLog")
    Application.GetObject("Dados.AudOperador").Value = operador
    Application.GetObject("Dados.AudAcao").Value     = acao
    Application.GetObject("Dados.AudValor").Value    = valor
    h.WriteRecord
End Sub
```

### Pausar gravação durante calibração

```vb
Sub BtnIniciarCalibragem_Click()
    Application.GetObject("HistProducao").StopAcquisition
End Sub

Sub BtnTerminarCalibragem_Click()
    Application.GetObject("HistProducao").StartAcquisition
End Sub
```

### 🔴 Registro "zerado" (qualidade ruim) na partida do Domínio

**Sintoma:** um Hist periódico grava, a cada partida, um registro **antes da 1ª leitura do driver**: valor `0` com
`Quality = 28` (observado no E3 7.0.633–655). **Por quê:** o timer do Hist grava sempre que o banco está conectado
e a aquisição está ligada; ele **não olha a qualidade** dos tags, e a aquisição já nasce ligada.

**Padrão** (`StopAcquisition` no `OnStartRunning` + retomar pela `Quality`):

```vb
' (1) OnStartRunning do Hist (Case A inline): parar se algum tag ainda não está bom
tags = Array("Dados.A09.TT01", "Dados.A09.TT02")   ' os tags dos HistFields
For Each t In tags
    If Application.GetObject(t).Quality < 192 Then
        StopAcquisition
        Exit For
    End If
Next
```

```vb
' (2) Na montagem (design-time): evento de usuário NO PRÓPRIO Hist que libera a gravação
Set h = Application.GetObject("HistTemperatura")
Set ue = h.ObjectEvents.AddUserEvent("LiberaGravacao", _
    "(Dados.A09.TT01.Quality >= 192) And (Dados.A09.TT02.Quality >= 192)", 0)   ' 0 = passou a True
ue.AddScript "StartAcquisition"
```

- ⚠️ **`HistField.Link` pode apontar para o tag SEM `.Value`** (`"Dados.A09.TT01"`). Quem monta a expressão de
  `Quality` a partir dos campos precisa tratar as duas formas (tirar o `.Value` antes de anexar `.Quality`).
- **Limitação:** se um sensor ficar ruim desde a partida, aquele Hist **não começa a gravar**. Se isso não for
  aceitável, troque o `And` por uma regra por tag, ou aceite e esconda os ruins na tela (`ShowBadPoints = False` +
  `UseTagQuality`, ver `elipse-e3chart`).
- Com **`EnableQualityLogs = True`** (default False), `Start`/`StopAcquisition` também marcam o início/fim da pausa
  no cache (`EnableVirtualRecord`). Confira o efeito no banco antes de usar junto.
- 🟢 **Validado em partida real (Power 7.0.656, 3 partidas, UaDriver + Access):**
  | Hist | Registros ruins por partida | 1º registro |
  |---|---|---|
  | sem o padrão | **2** (`0`, `Quality = 28`, nos ~2 s iniciais) | ruim |
  | com o padrão | **0** | bom, **no mesmo segundo** do 1º bom do Hist sem padrão (o `LiberaGravacao` não perde ciclo) |
  | com o padrão + 1 tag ruim desde a partida | **0 registros em 40 s**, nem dos tags bons | — (limitação acima) |
- ⚠️ O padrão só cobre a **partida**. Se um tag ficar ruim **depois**, o Hist continua gravando com a qualidade
  ruim; para isso use um evento de usuário que chame `StopAcquisition` ou filtre na tela.

### Batch programático no Historian

```vb
' Importar dados externos (CSV, OPC HDA, etc.):
Sub ImportarHistorico(arquivo)
    Dim h, session, fso, f, linha, partes
    Set h = Application.GetObject("HistorianProcesso")
    Set session = h.CreateNewSession()
    session.AddField "Temperatura"
    
    Set fso = CreateObject("Scripting.FileSystemObject")
    Set f = fso.OpenTextFile(arquivo, 1)
    Do While Not f.AtEndOfStream
        partes = Split(f.ReadLine, ",")
        ' AddValue(FieldName, Timestamp, Quality, Value):
        session.AddValue "Temperatura", CDate(partes(0)), 192, CDbl(partes(1))
    Loop
    f.Close
    
    session.Commit
End Sub
```

---

## Notes & gotchas

- **`HistField.Type` (0/1/2/3) ≠ `IStorageField.Type` (0/1/2/3)** — mesmos números, semânticas diferentes (Text/Int/Double/DateTime vs Double/Bit/Text/Integer). Cuidado ao migrar.
- **`Historian` exige licença Storage separada** — sem ela, criação funciona mas a aquisição falha.
- **`Hist` requer DBServer existente E acessível** — sem DBServer válido, `StartAcquisition` falha silenciosamente.
- **`ScanTime = 0` no Hist** = só grava via `WriteRecord` manual. Útil pra audit logs.
- **`BackupDiscardInterval` deve ser > `DiscardInterval`** — senão é ajustado pra 2× automaticamente.
- **`HistIndex` não funciona em `UserTable=True`** — só índices em tabelas que o Elipse cria.
- **`DeadBandUnit`: `0`=dbPercent (% do range do tag) / `1`=dbAbsolute** (unidade de engenharia). Para um DeadBand absoluto (ex.: 0.5°C) use `DeadBandUnit = 1`.
- **No Historian, `Fields.AddField(FieldLink, [FieldName], [FieldType], …)`** — o **1º arg é o LINK** (≠ `Hist.Fields.AddField(Name, SourceLink, Type, Size)`, onde o 1º é o Name). Na dúvida, sete `.Link` e `.Field`/nome explicitamente após criar.
- **`MaxRecTime`** força registro mesmo sem mudança — essencial pra reconstruir curva se tag fica parado muito tempo.
- **`PrimaryKey` no HistField** cria automaticamente um `HistPrimaryKey` interno — não precisa criar manualmente.
- **`E3TimeStamp`** é a convenção do Elipse pro timestamp — use esse nome em vez de `Timestamp`/`DateTime` pra compatibilidade com queries do E3Browser/E3Chart.

### 🔴 Idempotência de índice/chave primária no banco — use 7.0.577 (MySQL/Oracle) / 7.0.578 (PostgreSQL) ou posterior

A cada **ativação do Domínio** o E3 reconfere a estrutura da tabela do `Hist` contra a configurada e emite DDL
corretivo. Antes dos builds abaixo, essa reconferência **reescreve estrutura que já está correta** — com
alcance diferente em cada banco. Se você observa `DROP`/`ADD` de índice ou de PK no log do servidor **a cada
`Activate`**, num Domínio cuja configuração não mudou e num build anterior a esses, é este comportamento e
**não** erro de configuração — atualize o build:

| Provider | Comportamento antes do build mínimo | Build mínimo |
|---|---|---|
| **MySQL** | PK **removida (`DROP`) e recriada em TODA ativação**, qualquer chave (simples ou composta, qualquer ordem) — a comparação era pelo **nome**, e no MySQL a PK se chama sempre `PRIMARY`, então nunca casava. Agravante: em **InnoDB** recriar a PK **reconstrói a tabela inteira**, renovando o ID de **todos** os índices dela. | E3 **v7.0.577** |
| **Oracle** | Coluna **acrescentada** a um índice existente era **silenciosamente ignorada** (o índice ficava com a definição antiga). | E3 **v7.0.577** |
| **PostgreSQL** | PK recriada a cada ativação **quando a ordem configurada diferia da ordem física das colunas**. ⚠️ E o inverso também falhava: **trocar a chave para a ordem natural não era aplicado** — a leitura devolvia as colunas em ordem de `attnum`, que passava a coincidir com a nova configuração, e o E3 concluía que já estava correto, deixando no banco uma chave que **não** é a configurada. | E3 **v7.0.578** |
| SQL Server / Access | Não afetados nestes cenários. | — |

### 🔴 Ordem das colunas da tabela de backup — o espelho é POSICIONAL (MySQL: use 7.0.591+)

Assunto **diferente** do anterior (lá é índice/PK reconferidos a cada ativação; aqui é a **criação** da
tabela de backup), mas com a mesma raiz: a leitura da estrutura existente varia por provider.

Com `EnableBackupTable = True`, o descarte move os registros vencidos com um SQL **posicional**:

```sql
INSERT INTO <tabela>_Backup SELECT * FROM <tabela> WHERE E3TimeStamp < <corte>
```

Não há lista de colunas em nenhum dos dois lados — o casamento é **coluna 1 com coluna 1**. Por isso a
`_Backup` precisa nascer com as colunas na **mesma ordem física** da principal, e o E3 garante isso
reordenando a sua declaração para a ordem **lida do banco** — comparando **por posição**. Se a leitura devolver a ordem errada,
a tabela de backup nasce torta e o descarte falha (ou, pior, grava valor na coluna errada).

| Provider | Leitura das colunas | Ordenação | Situação |
|---|---|---|---|
| **MySQL** | `information_schema.columns` | `ORDER BY ordinal_position` **a partir do 7.0.591** | até o 7.0.590 a ordem pode vir errada — use **7.0.591+** |
| PostgreSQL | consulta ao catálogo do banco | já tinha `ORDER BY attnum` | não afetado |
| Oracle | `Describe` do OCI | entrega em ordem física por natureza | não afetado |
| SQL Server / Access | — | — | não se aplica (Access: ver abaixo) |

- 🔑 **Atenção ao subir a versão do MySQL:** o MySQL documenta que a ordem das linhas de uma consulta ao
  `information_schema` depende de escolhas do otimizador sobre as tabelas do *data dictionary* e **pode mudar
  de versão para versão**. Medido: o **8.2 devolve na ordem física** e o **8.3 passou a devolver na ordem
  dos NOMES**. Por isso, com E3 até o 7.0.590, a `_Backup` pode nascer torta **sem nada mudar no E3** — só com o
  servidor subindo de versão. Use o 7.0.591+ antes de migrar o servidor.
- 🔑 **A verificação de estrutura da tabela principal no MySQL casa as colunas por NOME** e por isso nunca dependeu da ordem: a
  questão é **exclusiva** do caminho da tabela de backup. Não procure sintoma na tabela principal.
- 🔴 **Se você for medir isso, a sua própria consulta precisa de `ORDER BY ordinal_position` explícito** —
  senão, no 8.3, ela devolve a ordem dos nomes tanto para o E3 quanto para você, e o teste mede a si mesmo.
- ⚠️ **Mesma tabela de backup, outros eixos:** ordem das colunas no backup de **alarmes** (resolvido)
  e nulabilidade (abaixo). 🔴 **No Access a `_Backup` nasce com as colunas em ordem alfabética** (o E3 não lê
  a ordem física via ADO); como o descarte é posicional, confira a ordem das colunas antes de ligar
  `EnableBackupTable` em Access (conferido em 2026-09-08).

#### 🔴 Nulabilidade das colunas do backup — o espelho também é de `NULL` (use 7.0.582+)

Na **mesma** tabela e no **mesmo** momento (a criação da `_Backup`), noutro eixo: **até o 7.0.581** a `_Backup`
nasce com **todas** as colunas `NOT NULL` mesmo quando a principal aceita `NULL`. O `INSERT` do descarte é
então recusado com **`0x80040E2F`** (*"does not allow nulls"*) e, como o `DELETE` só roda se o `INSERT` tiver
êxito, **nada** é movido nem apagado — o histórico cresce sem descartar.

**A partir do 7.0.582:**

- a `_Backup` **espelha** a nulabilidade da principal (coluna por coluna — **não** "tudo nulável");
- uma `_Backup` **já existente** no formato antigo é **relaxada** na verificação de estrutura da geração
  seguinte, **sem** intervenção manual no banco — o log registra `I00292 … Table[X_Backup]: column 'Y' type
  changed to 'FLOAT'`;
- **só relaxa, nunca aperta:** as colunas `NOT NULL` legítimas (`E3TimeStamp` e os campos do Hist, que nunca
  são nuláveis) ficam intactas. Apertar falharia de todo modo, por causa dos `NULL` já gravados.

🔴 **Até o 7.0.581, a ORDEM DAS FASES decide se isso aparece — por isso parece intermitente no campo.** Uma coluna de
Hist só passa a aceitar `NULL` porque entrou por **`ALTER TABLE … ADD`** numa tabela **que já tinha
registros** (as linhas antigas ficam com o campo novo em `NULL`); e a `_Backup` só nasce errada se for criada
**depois** dessa expansão. Aplicação que nunca expandiu o Hist, ou que já tinha a `_Backup` criada antes de
expandir, não é afetada. A sequência que leva a isso: criar → popular → `ALTER` (acrescentar campo) → só então
ligar `EnableBackupTable`.

> ⚠️ **No Access a `_Backup` não espelha a nulabilidade**, de propósito: o ADOX não informa a nulabilidade
> corretamente no Jet *e* devolve as colunas em ordem alfabética; espelhar só o `NULL` faria o descarte mover
> dados **trocados de coluna**.


### 🔴 Historian (Storage) e atualização a quente do Domínio — `does not exist on Storage table` (até o 7.0.665)

**Sintoma (até o 7.0.665):** um ou mais campos param de gravar, o log mostra *"Field (...) does not exist on
Storage table"* e os arquivos `.e3i`/`.e3o` crescem sem parar.

- **Quando acontece:** atualização a quente do Domínio que recarrega **o PRJ dos dados e o PRJ do Storage na
  mesma atualização**, com o PRJ dos dados **antes** na ordem do Domínio e a opção *"Não desconectar links
  durante atualizações do Domínio"* **desligada**. Também: **Fonte criada depois** que o Storage já conectou
  ao banco (o campo não é registrado, nem após reiniciar).
- **Regra de uso até o 7.0.665:** depois de uma atualização assim, reinicie o Domínio, ou ligue a opção acima
  (Domínio novo já nasce com ela ligada; Domínios antigos ficam com ela desligada). Para a Fonte criada depois
  do Storage conectado, a solução é o 7.0.666 ou posterior.
- **A partir do 7.0.666:** os campos seguem gravando (o log registra `keeping field`); a Fonte criada depois é
  registrada na `_Fields` em até ~4 s, inclusive se o banco estava fora do ar na hora (registra quando volta).
  Validado no Elipse Power x64 7.0.675, com PostgreSQL 15 e SQL Server 2019.
- ⚠️ **Esperado:** a mesma Fonte criada depois pode ficar com **dois FieldIDs** na `_Fields` — o da regra
  de exceção (`<projeto>_<Storage>.<campo>`, gerado na conexão) **sem amostras** e o do caminho do objeto, com
  as amostras. A `_Fields` só recebe inserções. Consulte por `FieldSource`, não assuma um FieldID por Fonte.
- ⚠️ Ao atualizar para o 7.0.666 ou posterior, registros que já estavam enfileirados com o nome errado continuam
  recusados.
