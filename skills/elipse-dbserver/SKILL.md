---
name: elipse-dbserver
description: >
  Elipse E3/Power DBServer — conexão SQL p/ Hist/Historian/E3Query/AlarmServer/
  E3SectionReport. SourceType 0-4 (Access/Oracle/SqlServer/PostgreSQL/MySQL);
  SetDBParameters preferida. **CRIAR só design-time via CreateFile
  "DB.DBServer", TOP-LEVEL (AddObject em DataServer e CreateFile no Viewer
  FALHAM).** **Access: SetDBParameters (SourceDatabase e READ-ONLY).**
  **Prop de provider (OracleUseADODrivers/MsSQLProvider) com objeto ATIVO
  falha com 0x8004F014 (E3_E_OBJECT_ACTIVE; OERN engole) →
  Deactivate/Activate/FlushDBReconfig.** **Prop em runtime: timer ~1 s; FlushDBReconfig =
  já.** **"Gerar tabela" pós Hist é checkpoint MANUAL GUI-only (sem ele,
  consulta dá 80040E37).** Triggers: DBServer, CustomConnectionString, SourceType,
  Access ACE, SQL Server connection, Oracle Elipse, PostgreSQL, MySQL,
  TimeOutCommand, ReconnectDelay, SetDBParameters, Deactivate Activate runtime,
  DBServer top-level, Gerar tabela Hist, design-time CreateFile, SourceDatabase
  Access, provider runtime 0x8004F014, ordem das colunas do backup.
---

# Elipse E3 / Power — DBServer (database connections)

The Elipse object that manages **SQL database connections** consumed by Hist, Historian, E3Query, AlarmServer (alarm storage), and E3SectionReport. One DBServer per database — multiple consumers share the connection.

> **Companion skills:**
> - [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) — Hist and Historian both consume a DBServer for storage
> - [`elipse-e3query`](../elipse-e3query/SKILL.md) — E3Query reads via DBServer (qtDBServer mode)
> - [`elipse-alarms`](../elipse-alarms/SKILL.md) — AlarmServer historizes alarms via a DBServer
> - [`elipse-e3report`](../elipse-e3report/SKILL.md) — E3SectionReport consumes data via E3Query → DBServer
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — orchestration pattern for creating DBServer via VBS

---

## Quick start — criar e conectar

```vb
Sub CriarDBServer()
    Dim db
    ' Studio context — cria o DBServer:
    ' Application.CreateFile "MeuPrj", "DB.DBServer", "BancoDados", , False, False
    
    Set db = Application.GetObject("BancoDados")
    db.SourceType = 2                                  ' 2 = SQL Server
    
    ' Forma RECOMENDADA — usa SetDBParameters:
    db.SetDBParameters "SERVIDOR-SQL", "sa", "senha", "MeuDB"
    
    db.TimeOutConnection = 30                          ' 30s pra estabelecer conn
    db.TimeOutCommand    = 300                         ' 5min pra commands
End Sub
```

`SetDBParameters` é a API preferida — abstrai a connection string. Para casos avançados, há `CustomConnectionString`.

---

## `SourceType` enum

Define qual SGBD você vai usar — afeta qual driver OLE DB é selecionado internamente:

| Valor | Constante | DBMS |
|-------|-----------|------|
| `-1` | `stUnknown` | (inválido / não definido) |
| `0` | `stAccess` | Microsoft Access (`.accdb` ou `.mdb`) — **default** |
| `1` | `stOracle` | Oracle |
| `2` | `stSqlServer` | Microsoft SQL Server |
| `3` | `stPostgreSQL` | PostgreSQL |
| `4` | `stMySQL` | MySQL |

✅ via typelib — confirmado, com `stUnknown=-1` adicional.

### Outros enums relacionados (via typelib)
- **`SqlNetworkLibrary`** — a propriedade no DBServer é **`MsSQLNetworkLibrary`** (NÃO `NetLibrary`, que é de outra interface): nlDefault=0 / nlNamedPipes=1 / nlTcpIp=2 / nlSpxIpx=3 / nlBanyanVines=4 / nlMultiProtocol=5
- **`EDBEngineBitness`**: dbBitDefault=0 / dbBitX86=1 / dbBitX64=2 — bitness do processo do banco (propriedade **`EngineBitness`**, E3 7.0). Medido no 7.0.647:
  - É **por DBServer**: x86 (`Bin32\E3DBEngine.exe`) e x64 (`Bin\E3DBEngine.exe`) convivem no mesmo Domínio. `0 - Default` = o motor da instalação (x64 numa instalação x64).
  - DBServer **novo** nasce `0`; aplicação **gravada antes da propriedade** carrega com `1` (x86) — quem atualiza fica no motor de antes até optar.
  - **A bitness troca o provider do Access**: x64 = **ACE** (`Microsoft.ACE.OLEDB.12.0`, o ACE 14 instalado pelo E3), x86 = **`Microsoft.Jet.OLEDB.4.0`** do Windows. 🔴 **Faltar o ACE de 32 bits NÃO deixa o motor x86 sem Access:** o Jet 4.0 x86 vem com o Windows e cria/grava `.mdb` (medido numa máquina só com ACE x64: Jet x86 `Create`+`INSERT` OK, ACE x86 *Class not registered*). Não conclua "o motor x86 não grava alarme/histórico em Access" por isso; o limite do Jet é o formato `.mdb` (não abre `.accdb`). MySQL x64 usa o ODBC **9.5** x64; Oracle x64 exige o **client Oracle x64** instalado à parte.
  - Mudar em **runtime** só vale após `Deactivate()`/`Activate()` do DBServer (o processo antigo segue até lá). No **Studio**, o próximo *Testar conexão* com a bitness diferente da última **reinicia** o motor.
  - Valor fora do enum = `0x5` (mantém o anterior). Oracle: o provider da Oracle é obrigatório (`OracleUseADODrivers` só aceita `True`), então x64/Default são aceitos.
  - Pedir x64 numa instalação **só x86** devolve `E3_E_NOX64` (`0x8004F00C`) na criação do motor.

### Pasta dos arquivos de fila (`.e3i`/`.e3o`) — opção de Domínio `DBQueuePath` (a partir do 7.0.659)

A fila em disco do DBServer (operações pendentes `.e3i`/`.e3o`, os `_Failed_` e o `.sql` gerado) pode ficar numa
pasta à parte. **Não é propriedade do DBServer nem tem API de script:** é a opção de Domínio **"Pasta dos arquivos de
fila do Banco de Dados"** (E3Admin → Opções do Domínio → Propriedades → Banco de Dados), **GUI-only**.

- **Vazia (padrão):** a fila fica junto ao PRJ, com o nome de sempre `<título do PRJ>_<objeto>.e3i/.e3o`.
- **Configurada:** a fila vai para a pasta, com o nome `<título>_<CRC32 da pasta do PRJ>_<objeto>` (o CRC evita
  colisão entre projetos de mesmo título). Caminho **relativo** parte da **pasta do Domínio**, não do PRJ.
- É lida **uma vez por ativação** do DBServer: cria a pasta e testa a escrita. Se falhar, o log registra
  `Failed using the queue folder … will use the project folder instead` e a fila volta para a pasta do projeto.
- **Nome que não cabe** (limite de ~260 caracteres; com projeto `APPQ` e objeto `BD`, pasta de 201 caracteres cabe,
  de 202 não): a fila volta para a pasta do projeto, o log registra `would exceed the maximum path length`, **sem
  perda de operações**. Cada DBServer do Domínio decide por si.
- **Pasta de rede:** aceita (log `is not on a local disk`), mas **recusada** (`E3_E_NOT_ALLOWED`) no servidor de
  reserva de um Hot-Standby. Em Hot-Standby o reserva usa a mesma pasta e o mesmo nome do principal; na comutação
  com fila pendente, tudo é entregue.
- A **Verificação de Domínio** do Studio avisa quando a pasta não existe ou não pode ser criada, não aceita escrita,
  está fora de disco local ou é um **arquivo** (inclusive no meio do caminho). O Studio acha os `_Failed_` na mesma
  pasta que a execução.
- 🔴 **Escreva o caminho com `\`.** Barras `/` não são convertidas: com **um** nível de pasta novo, a fila é gravada
  nele, mas a Verificação diz que a pasta não existe; com **dois ou mais**, a pasta não é criada e a fila fica junto
  ao projeto (nada se perde, mas a opção é ignorada).

### Fila com um só consumidor — `<fila>.lock` (a partir do 7.0.660)

A fila principal do DBServer (`.e3i`/`.e3o`) tem **posse exclusiva** por um arquivo `<fila>.lock` ao lado dela. O
E3DBEngine só lê a fila depois de tomar a posse e a solta ao terminar, depois da última confirmação.

- **`Deactivate()` → `Activate()` com a fila em consumo é seguro:** o engine novo espera o anterior terminar o lote
  em curso (até ~2 s, ou mais se o comando em execução for longo) e então assume. Vale também para o Reconfig
  (`FlushDBReconfig`), que troca o runtime do banco dentro do mesmo processo.
- **Log** (tracer `DBTHREAD`): `still being consumed by another engine ...` durante a espera e `took over the queue`
  ao assumir.
- O `.lock` traz o dono (`R <pid> <máquina>`, UTF-16) e **some quando o Domínio para**. Se o E3DBEngine terminar
  inesperadamente, a posse some com o processo e o engine relançado assume; o lote em curso do processo encerrado
  pode ser executado de novo (semântica "pelo menos uma vez").
- Com outro dono segurando a posse, a fila não anda, mas `Execute(True)` (síncrono) grava na hora.
- Se o `.lock` não puder ser criado por outro motivo, a fila é consumida sem posse (log `could not be taken,
  consuming it without it`).
- 🔴 **Até o 7.0.659, só reative o DBServer (`Deactivate`/`Activate`) com a fila vazia:** com fila pendente, dois
  E3DBEngine passam a ler o mesmo `.e3o`, e parte das operações é gravada **duas vezes** e parte **nunca**, sem
  `_Failed_`, sem `AsyncDiscardedOps` e sem nada no log.

### Operações que esgotam as tentativas: preservar, reprocessar, suspender e converter em SQL (a partir do 7.0.684)

Uma operação **assíncrona** da fila (`Execute(False)`, `Hist.WriteRecord`, Historian, Storage) que falha em todas as
tentativas (padrão 6) por erro que **não é de conexão** (ex.: tabela inexistente, permissão) segue uma política:

- **Opção do Domínio** "Operações de banco de dados que falharam" (E3Admin → Opções do Domínio → Propriedades →
  Banco de Dados): **Descartar** (padrão) ou **Salvar em arquivo binário**.
- **Override no DBServer `FailedOperationsAction`**: `0` = segue o Domínio (padrão), `1` = Descartar, `2` = Salvar.
  Valor fora da faixa dá erro `5` (`E_INVALIDARG`). Ex.: Domínio em Descartar com um DBServer em `2` = só esse preserva.
- **`FailedOperationsMaxMBytes`**: limite por arquivo, `0` = ilimitado, até `10240`. No limite, **um** `W00259` por
  arquivo e o excedente é descartado; falha ao criar o arquivo = `E00206` e a operação conta como descartada.
- Política e limite valem **a quente** (~1 s), sem reativar.
- **Salvar** grava em `<fila>_Failed_<aaaammdd local>.e3i` (pasta da fila, ver `DBQueuePath` acima); a fila principal
  segue andando.
- **Contadores** (zeram na reativação): `TotalPreservedWrites`, `TotalDiscardedWrites`; `TotalFailedWrites` continua
  contando **tentativas** (20 operações × 6 = 120). `FailedOperationsFiles` = nº de `_Failed_*.e3i` + suspensos
  aguardando (lê o disco; funciona com o DBServer inativo). Linha de estatísticas do log: `AsyncPreservedOps/Bytes`.

**Métodos** (no runtime, com o DBServer **inativo** os três falham com `0x80041113` e mensagem própria; o arquivo
fica intacto. No **Studio** funcionam a partir do 7.0.695: ver "Janela Filas de operações" abaixo):

| Método | O que faz |
|---|---|
| `ReprocessFailedOperations()` | Renomeia os `_Failed_` para `_Retry_` e os drena **intercalados** com a fila principal (que não acumula). Retorna o nº de arquivos. Re-falha vai para a geração seguinte (`_01`, `_02`, `_03`, mantendo a data original); a **3ª geração não é mais reprocessada** (retorno 0, log `will not be retried again`). Chamado com outro em andamento: `0x8004FB16`. Parada do Domínio no meio: a ativação seguinte **retoma sozinha**. |
| `SuspendReprocessFailedOperations()` | Interrompe a drenagem: a fila vira `_RetrySuspended_…`. Retorna 1 (0 se nada em andamento). A reativação **não** retoma; só um novo `ReprocessFailedOperations`, que conclui só a sessão suspensa. |
| `RenderFailedOperationsToSql()` | Cada `_Failed_*.e3i` (e suspenso) vira `.sql` **UTF-8 com BOM**, com cabeçalho e `Summary: N operation(s), R rendered`, e o binário é apagado. Mesmo nome no mesmo dia: `<base> (1).sql`. Retorna o nº de arquivos. Durante um reprocessamento: `0x8004FB16`. Operação de esquema (CreateTable) vira comentário "sem representação em SQL". Banco fora só importa quando a conversão precisa dele (campos de Historian/Storage: `0x80041113`, arquivo intacto); INSERT literal converte sem banco. `InsertStorageData` sai como bloco `BEGIN; DELETE … INSERT … COMMIT;`. Arquivo incompleto no fim: converte o que dá, com `WARNING: the source file was truncated`. |

- 🔴 **Operação já preservada nunca é descartada por um reprocessamento.** Se a re-falha não cabe na geração seguinte
  (política em Descartar, limite de tamanho, erro de gravação ou a `_Retry_` parada ~5 min por lock), o pedido vira
  `_RetrySuspended_` com o resto (log `could not be kept in the next generation`). Descartar vale só para falhas novas.
- Fluxo típico: corrigir a causa (criar a tabela, dar a permissão) → `ReprocessFailedOperations`. Sem corrigir:
  `RenderFailedOperationsToSql` e executar o `.sql` à mão depois.
- `UseTransaction = True` com lote misto: as boas são confirmadas uma vez, cada ruim é preservada **uma** vez.
- 🕰️ **Até o 7.0.683** não há a política: a operação que esgota as tentativas não é guardada, e o sinal é só o
  `TotalFailedWrites` e o log. Confira a tabela e as permissões antes de pôr a aplicação para gravar.

### Janela "Filas de operações" do Studio e os métodos das falhadas no Studio (a partir do 7.0.695)

No Studio, o menu de contexto do DBServer (Organizer) tem **Filas de operações...**: inspeciona e resolve as filas do
objeto **sem script e sem ferramenta à parte**, com o Domínio parado ou em execução. Em build anterior a janela não
existe: use os métodos por script no runtime (acima).

- **Lista** os arquivos de fila do objeto, cada um com o tipo: Fila principal, Operações falhadas, Reprocessamento
  pendente, Reprocessamento suspenso, Fila de sincronização (`_Sync` do Hot-Standby), cópia de arquivo danificado
  (`.e3i<n>`) e Script SQL. Mostra Pendentes/Processados, tamanho e data; o `.lock` nunca aparece. Os **Registros**
  do arquivo selecionado vêm decodificados (o SQL do INSERT, a tabela e o valor do Hist). Arquivo acima de 64 MB
  mostra só os primeiros registros; arquivo incompleto no fim = aviso, com os registros íntegros; arquivo que não pode
  ser lido = "Não foi possível ler o arquivo (erro …)". Fila principal acima de 4 GB abre em segundos e é lida **sem
  consumir nada**.
- **Pasta:** a mesma do runtime (inclusive a do `DBQueuePath`); **Escolher pasta** lê uma cópia sem tocar a do
  Domínio. Pasta inacessível é avisada.
- **Botões:** Gerar SQL, Reprocessar, Suspender, Abrir SQL, Apagar (com confirmação; leva o par `.e3i`/`.e3o`;
  desabilitado na fila principal e na de sincronização), Abrir pasta e Atualizar (F5). Fechar a janela ou o Studio
  durante a drenagem pergunta se suspende. Ao fechar o Studio, a pergunta lista só os DBServers que estão reprocessando
  nele: **Não** mantém o Studio aberto, **Sim** suspende e fecha (a partir do 7.0.717). 🔴 Enter nas listas ou no combo **fecha** a janela (Fechar é o botão
  padrão).
- **Studio × Domínio × outro Studio:** cada arquivo de falhadas é consumido por **um** engine por vez (posse pelo
  `.lock`). A janela mostra quem drena ("este Studio", "Domínio, <máquina>", "outro Studio, <máquina>") e recusa
  Reprocessar/Apagar o que está com outro. O E3DBEngine do Studio respeita o `EngineBitness` do objeto.
- **Métodos no Studio:** `ReprocessFailedOperations`, `SuspendReprocessFailedOperations`, `RenderFailedOperationsToSql`
  e `FailedOperationsFiles` funcionam também em design-time, por script do Studio (drena no E3DBEngine do Studio,
  `.lock` `S <pid>`). Com o Domínio reprocessando, o `Reprocess` no Studio dá `0x80070020` com mensagem; com outro
  em andamento, `E3_E_BUSY`. Um `/SILENT /runscript` que pede o Reprocess e sai deixa as filas **suspensas**.
- **Dono no cabeçalho:** os `_Failed_`/`_Retry_`/`_RetrySuspended_` gravam a fila dona (cabeçalho `E3 v 3.00`) e
  o `.sql` ganha `-- E3 Queue: <fila>`. A janela e o E3DBEngine decidem pelo **dono, não pelo nome**: um DBServer
  chamado `BD_Retry_X` não tem a fila dele tratada como falhada do `BD`. A fila principal e a de sincronização
  continuam `E3 v 2.00` (o Domínio ainda volta para a 6.9).
- **Arquivo em uso por outro processo:** fica como está e é informado (Gerar SQL: "1 arquivo(s) ficaram como
  estavam"); o Reprocessar drena os livres e diz só "Reprocessamento concluído", sem citar o que ficou. Nada se perde:
  confira a lista depois e repita para os que sobraram.
- 🔴 **Regras de uso:** a fila garante que a operação é executada, **não que é executada uma vez só** (unidade da fila
  removida no meio do Reprocessar = a mesma operação gravada de novo no Reprocessar seguinte). E não dê a um DBServer
  o nome `<BD>_Sync` quando houver um DBServer `<BD>`: é o nome da fila de sincronização do `<BD>`.

---

## 3 métodos do DBServer

### ⚠️ Pós-configuração — "Gerar tabela" do Hist (todos os 5 SourceTypes)

Configurar o DBServer **não é suficiente** se você for usar Hist + Consultas. Após DBServer + Hist estarem prontos, **você precisa clicar manualmente em "Gerar tabela"** no painel de Propriedades do Hist → aba "Histórico" → seção "Geração da estrutura no BD". Isso emite o DDL `CREATE TABLE` específico de cada engine:

| SourceType | DDL gerado |
|-----------|------------|
| 0 stAccess | Tabela criada dentro do `.accdb` (tipos Jet/ACE) |
| 1 stOracle | `CREATE TABLE` com VARCHAR2/NUMBER/TIMESTAMP |
| 2 stSqlServer | `CREATE TABLE` com NVARCHAR/DATETIME2 |
| 3 stPostgreSQL | `CREATE TABLE` com TEXT/INTEGER/TIMESTAMP |
| 4 stMySQL | `CREATE TABLE` com VARCHAR/INT/DATETIME |

**Sem este passo manual:** o DB existe, a conexão funciona ("Testar conexão" passa), mas a tabela do Hist não está lá → Consultas/E3Browser/Chart historic falham silenciosamente. Veja [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) → callout do topo.

> 💡 **Não há método VBScript exposto** para automatizar "Gerar tabela" — é checkpoint GUI-only (Path C híbrido). Confirme via [`elipse-project-installer`](../elipse-project-installer/SKILL.md) → Path C → 6º checkpoint canônico.

> 🔴 **O que "Gerar tabela" realmente antecipa** (empírico 7.0.593): **a tabela e os índices também são
> criados na ATIVAÇÃO do Domínio** — subir o Domínio já emite o DDL, sem passar pela GUI. Logo o checkpoint manual
> **não é pré-requisito para o `Hist` GRAVAR**; ele é o que faz a estrutura existir **antes** de rodar, para que se
> possa **consultar em design-time** (Consultas/E3Browser/Chart no Studio). Numa automação headless que sobe o
> Domínio, o `CREATE TABLE` sai de graça na 1ª ativação.

> 🔴 **A estrutura é RECONFERIDA a cada ativação — use 7.0.577 (MySQL/Oracle) / 7.0.578 (PostgreSQL) ou posterior.**
> Em build anterior, DDL de `DROP`/`ADD` de índice ou de chave primária no log do banco **em toda ativação**, num
> Domínio cuja configuração não mudou, **não é erro de configuração** — **MySQL** recria a PK sempre (até o
> 7.0.576), **Oracle** ignora coluna acrescentada a índice existente (até o 7.0.576) e **PostgreSQL** recria a PK
> quando a ordem configurada difere da ordem física das colunas (até o 7.0.577). Tabela completa e as ressalvas em
> [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) → *Idempotência de índice/chave primária*.

> 🔴 **Segunda assimetria por provider: a ORDEM DAS COLUNAS lida do banco** (MySQL: use
> **7.0.591+**). Não é o mesmo assunto do bloco acima — lá é índice/PK reconferidos a cada ativação; aqui é a
> **criação da tabela de backup do descarte**. A `<tabela>_Backup` é preenchida por SQL **posicional**
> (`INSERT INTO … SELECT *`, sem lista de colunas nos dois lados), então precisa nascer com as colunas na
> **mesma ordem física** da principal. Até o 7.0.590 a consulta de colunas do **MySQL** (`information_schema.columns`) não
> usa `ORDER BY ordinal_position`; o **PostgreSQL** já tinha `ORDER BY attnum` e o **Oracle** entrega em
> ordem física pelo `Describe` do OCI. Medido: o **MySQL 8.2 devolvia na ordem física** e o **8.3 passou a
> devolver na ordem dos nomes** — com E3 até o 7.0.590 a `_Backup` pode nascer torta **sem nada mudar no E3**, só
> com o servidor subindo de versão. Se você for verificar, use `ORDER BY ordinal_position` **explícito** na sua consulta, senão ela
> herda o mesmo viés e mede a si mesma. Detalhe em
> [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) → *Ordem das colunas da tabela de backup*: a ordem no
> backup de **alarmes** vale a partir do **7.0.407**, e a `_Backup` espelha a nulabilidade da principal a partir
> do **7.0.582** (antes nascia toda `NOT NULL` e o descarte deixava de mover); no **Access** a `_Backup` sai com as
> colunas em ordem alfabética e sem espelho de nulabilidade — confira a ordem antes de ligar `EnableBackupTable`.

---

### 🔴 Metadados por SQL direto no lugar de ADO — e o que **NÃO** mudou (≥ 7.0.581)

Cinco rotinas de metadados do E3DBEngine deixaram de delegar a geração do SQL ao driver
(`OpenSchema` + navegação de `_RecordsetPtr`) e passaram a emitir **SQL direto**: `GetDBTables`,
`GetE3Tables`, `NeedCreateTable`, `GetTableFields` e `CheckFields`.

🔴 **A camada ADO/ODBC CONTINUA no produto** — a mudança só *abre caminho* para removê-la. Isto importa na hora
de ler o log do banco: **você vai continuar vendo consultas ao catálogo**, e elas **não** significam que o fix
não entrou. Medido no 7.0.593 (PostgreSQL, psqlODBC 18 x64), por ativação:

| origem | forma | volume | é esperado? |
|---|---|---|---|
| **E3DBEngine** (as 5 rotinas) | SQL próprio, **sempre com filtro** por nome/oid | poucas | ✅ é o novo comportamento |
| **driver** — `SQLDescribeCol` | descreve cada resultset, `c.oid = N` | 3-27 | ✅ restrita, esperada |
| **driver** — `SQLPrimaryKeys` | chave do recordset, `tc.relname = '…'` | 39-121 | ✅ restrita, esperada |

> ⚠️ É fácil tomar essas ~81 consultas do driver como
> resíduo do ADO. Se você for auditar isso, **classifique por origem** antes de concluir qualquer coisa.

**Escopo por provedor — no MySQL quase nada mudou.** No 7.0.593 a única rotina do MySQL que mudou é
**`GetDBTables`**; `NeedCreateTable`, `CheckFields` e `GetTableFields` do MySQL
**já eram** SQL direto, de versões anteriores. O eixo novo de verdade é o
**PostgreSQL**.

🔵 **`GetE3Tables` não é alcançável por script.** Ela só roda via
`E3C_DBEnumTables` da **E3ConnectionLib** (cliente externo), e o método do Domínio que a dispara é **bloqueado** para
script. Não tente enumerar as tabelas do E3 por VBScript — não há superfície.

🔎 **Ressalva que o fix NÃO remove:** a **duração** da enumeração de tabelas segue sensível a relações
**invisíveis**, porque o SQL faz *seq scan* em `pg_class` e filtra depois. Medido: 84,9 ms → **315,4 ms
(3,7×)** ao plantar 1 milhão de relações num schema **fora do `search_path`** — devolvendo exatamente as
mesmas linhas. A mudança elimina o **tráfego** (o payload), não o **scan**. Se um cliente reclamar de custo de
ativação com catálogo gigante, é aqui que se olha.

🔑 **Como o E3 grava identificadores (vale para quem pré-cria tabela / usa `UserTable`):** nome **simples**
vai **sem aspas** (e o PostgreSQL dobra para minúsculas); só nome **complexo** — espaço, acento, palavra
reservada — sai entre aspas. ⚠️ Consequência prática: se você criar a coluna
**com aspas** (`"MinhaColuna"`), ela é uma coluna **DISTINTA** da que o E3 procura, e o E3 acrescenta a dele —
a tabela fica com **as duas**.

> Verificado no **7.0.593**.

---

### 🟢 Configuração SIMPLES para Access (validada empiricamente 2026-06-09)

> 🔴 **CORREÇÃO: `SourceDatabase` é SOMENTE LEITURA.** `db.SourceDatabase = "..."` dá **`0x1C2`** (*Wrong number
> of arguments or invalid property assignment*), medido no Power 7.0.656. Sob `On Error Resume Next` o erro passa
> calado e o arquivo fica sem configurar. A receita antiga desta seção estava errada. **Para Access use
> `SetDBParameters "<caminho do .mdb/.accdb>", "", ""`**: popula o campo "Arquivo MDB" e depois `db.SourceDatabase`
> **lê** o caminho.

```vb
db.SourceType     = 0                                ' 0 = stAccess
db.SetDBParameters "C:\Dados\HistoricoNivel.accdb", "", ""   ' NÃO: db.SourceDatabase = ... (read-only, 0x1C2)
db.ReconnectDelay = 5000
db.TimeOutCommand = 30
db.TimeOutConnection = 15
```

> ⚠️ **Pitfall comum:** setar **só `UseCustomConnectionString = True` + `CustomConnectionString`** deixa o campo "Arquivo MDB" do GUI VAZIO, confundindo quem inspeciona a aba "Configuração" depois. Mesmo que funcione em runtime, a UX no Studio é ruim. **Para Access, prefira sempre `SetDBParameters` (popula o `SourceDatabase`, que é read-only)**. Use CustomConnectionString **apenas** quando precisar de provider específico (ex: ACE OLEDB 16.0 com flags exóticas, ou ODBC DSN-less).

```vb
' ❌ Funciona em runtime mas deixa GUI confuso (campo Arquivo MDB vazio):
db.UseCustomConnectionString = True
db.CustomConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\Dados\db.accdb;"

' ✅ Pattern recomendado — populated GUI + script working:
db.SourceType     = 0
db.SetDBParameters "C:\Dados\db.accdb", "", ""
```

> 🔴 **"Testar conexão" com `.mdb` INEXISTENTE no E3DBEngine x64, até o 7.0.611, em máquina com o Office 2016/M365:** crie o `.mdb` antes do primeiro *Testar conexão* de cada processo E3DBEngine x64, ou use `EngineBitness = 1` (Jet x86); se o primeiro teste falhar, clique de novo (no log: `E3DBEngine process for '<db>' ... is dead! restarting...`). A partir do 7.0.612 o teste funciona com o arquivo ainda inexistente. O `.mdb` criado pelo x64 (`Jet OLEDB:Engine Type=5`) é Jet4, legível pelo Jet x86.

### `SetDBParameters(ServerName, UserName, Password, [DBName], [Port])` — preferido para SQL/Oracle/PostgreSQL/MySQL

Configura conexão de uma vez. Para Access, `ServerName` é o caminho do arquivo:

```vb
' Access (forma correta; SourceDatabase é read-only):
db.SetDBParameters "C:\Dados\app.accdb", "", ""

' SQL Server local:
db.SetDBParameters "(local)", "sa", "senha", "MeuDB"

' SQL Server com instância nomeada:
db.SetDBParameters "SERVIDOR\SQLEXPRESS", "user", "senha", "MeuDB"

' Oracle:
db.SetDBParameters "ORCL", "user", "senha", , 1521

' PostgreSQL:
db.SetDBParameters "localhost", "postgres", "senha", "mydb", 5432

' MySQL:
db.SetDBParameters "localhost", "root", "senha", "mydb", 3306
```

### `FlushDBReconfig()`

Aplica **na hora** a reconfiguração pendente do DBServer (a partir do 7.0.177). Mudar uma propriedade do DBServer
com o Domínio rodando **não reconfigura o E3DBEngine na hora**: a mudança fica pendente e um **timer a aplica ~1 s
depois**; uma operação **síncrona** (`GetADORecordset`) força a aplicação antes de executar. O `FlushDBReconfig` é o
flush manual, para quando a próxima operação é **assíncrona**:

```vb
Set db = Application.GetObject("BancoDados1")
db.TimeoutCommand = 60
db.FlushDBReconfig                                         ' aplica antes de retornar
Application.GetObject("Dados.Consulta").GetAsyncADORecordset  ' ja roda com a config nova
```

Medido no 7.0.649 (ordem dos eventos no log `.etl`; a aplicação aparece como a linha
`DBENGINE … DBServer '<nome>' props: …`):
- **sem flush:** a linha `props` sai **1,0-1,1 s depois** do retorno da atribuição (timer);
- **com `FlushDBReconfig`:** sai **antes** do flush retornar; com conexão já aberta, o flush descarta o runtime
  velho (`Database parameters will be updated asynchronously...`) e o novo nasce na operação seguinte;
- **operação síncrona:** aplica antes de executar a consulta;
- 🔴 **`TimeoutCommand` recria o runtime do motor**: se o timer aplicar a mudança com uma consulta **assíncrona em
  voo**, ela é **cancelada** (`ADOROWSET … E3_E_DB_OPERATION_CANCELED`, `OnAsyncQueryFinish` com `Error = True`).
  Com `FlushDBReconfig` antes do disparo a consulta completa. **`ReconnectDelay`** é aplicado ao vivo e não recria
  o runtime (não cancela nada).

> ### ⚠️ Alterar props de conexão/provider em RUNTIME exige driver PARADO (`Deactivate`→`Activate`)
>
> Várias propriedades do DBServer (**`OracleUseADODrivers`**, **`OracleEnableTimestamp`**,
> **`OracleEnableBinaryFloat`**, **`MsSQLProvider`**, **`MsSQLNetworkLibrary`**, **`UseCustomConnectionString`**,
> **`CustomConnectionString`** e o método **`AccessSetDBPassword`**) **são recusadas com o objeto ATIVO**: a escrita
> falha com **`0x8004F014` (`E3_E_OBJECT_ACTIVE`)** e o valor não muda. **`Err.Description` vem VAZIO** nesse
> erro — cheque `Err.Number`, não a descrição; sob `On Error Resume Next` a recusa passa despercebida. Já
> `TimeoutCommand` muda a quente, com o objeto ativo. Pare o objeto, altere, reative e dê `FlushDBReconfig`:
>
> ```vb
> Dim d : Set d = Application.GetObject("BancoOracle")
> d.Deactivate()                                  ' driver parado
> d.OracleUseADODrivers = Not d.OracleUseADODrivers
> d.Activate()                                    ' reativa
> d.FlushDBReconfig
> ```
>
> ⚠️ **Outros objetos de banco: só em parte verificado.** No **Hist**, incluir chave primária ou índices com o
> Hist ativo é recusado com o mesmo `0x8004F014`. Para **Historian (Storage)**, **AlarmServer** e **E3Query** a
> regra não foi medida; o padrão seguro é o mesmo (`Deactivate()` → alterar → `Activate()`) e conferir
> `Err.Number` depois de cada escrita.
> *(Mesmo princípio do `WriteFeedbackMode` de
> driver na skill [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md): "cannot be changed while driver is active".)*

### `AccessSetDBPassword(DBPwd)`

Específico pra bancos Access protegidos por senha:

```vb
db.AccessSetDBPassword "senha-do-access"
```

---

## Propriedades

### Connection state

| Property | Default | Meaning |
|----------|---------|---------|
| `ConnectionActive` | — | Read-only. **⚠️ NÃO é detector confiável de falha** — pode retornar False mesmo com DB funcionando. Use logs/error handlers em vez disso. |

### Custom connection string

| Property | Default | Meaning |
|----------|---------|---------|
| `UseCustomConnectionString` | False | Se True, ignora `SetDBParameters`/`SourceDatabase` e usa `CustomConnectionString` |
| `CustomConnectionString` | `""` | OLE DB connection string completa (só se `UseCustomConnectionString=True`) |
| `SourceDatabase` | — | Read-only — formato varia por SourceType |

### Credentials

| Property | Default | Meaning |
|----------|---------|---------|
| `UserName` | — | Read-only — definido via `SetDBParameters` |
| Password | — | Not exposed via API (set via `SetDBParameters`) |

### Timeouts

| Property | Default | Meaning |
|----------|---------|---------|
| `TimeoutConnection` | 15 s | Timeout pra **estabelecer** conexão |
| `TimeoutCommand` | 180 s | Timeout pra **qualquer operação** (query, insert, update) |
| `ConnectionTimeOut` | 15 s | **Alias legado oculto** de `TimeoutConnection` (mesmo timeout de conexão; mantido só por compatibilidade com projetos antigos — prefira `TimeoutConnection`). Confirmado via typelib. |

> ℹ️ **Grafia correta (via typelib): `TimeoutConnection` / `TimeoutCommand`** (com "o" minúsculo em "Timeout"). Como o VBScript é **case-insensitive**, as formas `TimeOutConnection`/`TimeOutCommand` (com "O" maiúsculo, usadas nos exemplos desta skill) também funcionam — são o mesmo membro. Não há necessidade de reescrever scripts existentes.

### Resiliência

| Property | Default | Meaning |
|----------|---------|---------|
| `nRetries` | 5 | Quantas vezes repete uma operação da fila que o banco **recusou** (erro que não é de conexão). Não limita a reconexão |
| `ReconnectDelay` | 2000 ms | Tempo entre tentativas, contado do fim da tentativa que falhou. A partir do 7.0.708, abaixo de 1000 vale 1000 |
| `EnableSynchronization` | False | Sincronização hot-standby (replica writes pro par) |
| `UseTransaction` | False | Se True, agrupa até 200 operações em uma transação (melhor performance) |
| `TotalFailedWrites` | 0 | Read-only — conta writes falhas. **Reseta** quando DBServer é desabilitado/reabilitado |
| `FailedOperationsAction` | 0 | ≥ 7.0.684: `0` = opção do Domínio, `1` = Descartar, `2` = Salvar em arquivo — ver "Operações que esgotam as tentativas" |
| `FailedOperationsMaxMBytes` | 0 | ≥ 7.0.684: limite por arquivo `_Failed_` (0 = ilimitado, até 10240) |
| `TotalPreservedWrites` / `TotalDiscardedWrites` / `FailedOperationsFiles` | 0 | ≥ 7.0.684, read-only: preservadas, descartadas e arquivos aguardando |

### SQL Server específico

| Property | Default | Meaning |
|----------|---------|---------|
| `MsSQLProvider` | 2 | `1` = `SQLOLEDB` (deprecated!) / `2` = `MSOLEDBSQL` (default, recomendado) |
| `MsSQLNetworkLibrary` | 0 | Network library (enum `SqlNetworkLibrary`): `0`=Default / `1`=NamedPipes / `2`=TcpIp / `3`=SpxIpx / `4`=BanyanVines / `5`=MultiProtocol. ⚠️ A propriedade é `MsSQLNetworkLibrary` — **não existe `NetLibrary`** no DBServer. |

### Oracle específico

| Property | Default | Meaning |
|----------|---------|---------|
| `OracleEnableTimestamp` | **True** (obj novo) | `TIMESTAMP` com precisão ms; `False` → `DATE` (só segundos). Default **True** em DBServer Oracle novo; `False` só em **domínio legado migrado** (sem a prop persistida). |
| `OracleUseADODrivers` | **True** (obj novo) | Liga o **provedor nativo Oracle** (OraOLEDB / "Usar Oracle ADO"); `False` = provedor MS legado **MSDAORA** (depreciado). Default **True** em objeto novo; `False` só em domínio legado. |

> ⚠️ **ms precision em Oracle precisa dos dois True** (`OracleEnableTimestamp` + `OracleUseADODrivers`) — e num DBServer Oracle **NOVO ambos já vêm `True` por padrão**. O caso `False` (sem ms) só ocorre em **domínio legado migrado** (sem as props persistidas → caem no fallback `False`).

> **DBServer Oracle novo num Domínio antigo (criado antes da 6.6):** nasce com o provedor da Microsoft e o Studio mostra
> *Provedor Oracle Descontinuado*. Se a opção *Usar tipos BINARY por padrão no Oracle* do Domínio foi ligada no E3 Admin,
> ele já nasce com o **provedor nativo**, sem aviso e com um `I00294` no log (a partir do 7.0.716; antes apareciam dois
> avisos, com o mesmo resultado); o `OracleEnableTimestamp` fica `False`: ligue-o se precisar dos milissegundos. DBServer
> antigo salvo com TIMESTAMP ou BINARY sem o provedor nativo é corrigido ao carregar, com o aviso *Configuração Inválida
> Detectada*.

---

## CustomConnectionString — patterns por DBMS

Quando `SetDBParameters` não é suficiente (ex: precisa de opções específicas como `Encrypt`, `Trust Server Certificate`, etc.), use connection string custom.

```vb
db.UseCustomConnectionString = True
db.CustomConnectionString = "..."
```

### Microsoft Access

**.accdb (Office 2007+):**
```
Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\Dados\app.accdb;Persist Security Info=False;
```

**.accdb com senha:**
```
Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\Dados\app.accdb;Jet OLEDB:Database Password=senha;
```

**.mdb (Office 2003-):**
```
Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\Dados\app.mdb;
```

### SQL Server

**Recomendado (MSOLEDBSQL, suporta TLS moderno):**
```
Provider=MSOLEDBSQL;Server=SERVIDOR;Database=MeuDB;UID=user;PWD=senha;Encrypt=yes;TrustServerCertificate=yes;
```

**Legacy (SQLOLEDB — só pra compat):**
```
Provider=SQLOLEDB;Data Source=SERVIDOR;Initial Catalog=MeuDB;User ID=user;Password=senha;DataTypeCompatibility=80;
```

**Windows Auth (sem user/pwd):**
```
Provider=MSOLEDBSQL;Server=SERVIDOR;Database=MeuDB;Integrated Security=SSPI;
```

### Oracle

```
Provider=OraOLEDB.Oracle;Data Source=ORCL;User Id=user;Password=senha;FetchSize=200;
```

### PostgreSQL

```
Provider=PGNP.1;Data Source=localhost;Initial Catalog=mydb;User ID=postgres;Password=senha;Port=5432;
```

> PostgreSQL precisa do driver **PGNP** (PgOleDb provider) instalado separadamente.

### MySQL

```
Provider=MySQLProv;Data Source=localhost;User Id=root;Password=senha;Initial Catalog=mydb;Port=3306;
```

> MySQL precisa do **MySQL Connector OLE DB** instalado.

---

## Resiliência: como funciona o retry

O que acontece com uma operação da **fila** (Hist, alarmes) depende do erro:

| Erro | O que o DBServer faz |
|---|---|
| Conexão perdida | A operação **fica na fila** e é gravada quando o banco volta. Não consome o `nRetries` |
| Erro temporário do banco (ex.: falta de espaço em disco) | Fica na fila e é tentada de novo mais tarde. Não consome o `nRetries` |
| Qualquer outro (ex.: o banco recusou o SQL) | Repete na hora, até `nRetries` vezes. Esgotou: descarta ou preserva em arquivo, conforme o `FailedOperationsAction` |

### Banco fora do ar: as operações falham na hora (a partir do 7.0.708)

A reconexão roda numa thread própria, uma por DBServer. Enquanto a conexão está perdida:

- **Consultas, execuções imediatas e gravações síncronas falham na hora** com `0x80041113`
  (`E3_E_DB_NOT_AVAILABLE`), sem esperar o `TimeoutConnection`. A **primeira** operação depois da queda ainda pode demorar
  e trazer o erro do próprio driver (ex.: `80004005` no Oracle).
- **`E3Query.Execute` devolve `False`**, sem levantar erro: teste o retorno.
- **A fila (Hist, alarmes) espera em disco** e é gravada quando o banco volta, também depois de parar e iniciar o Domínio.
- **A volta é automática**, a cada `ReconnectDelay`, sem precisar de uma consulta para acordar a conexão. Mudar o
  `ReconnectDelay` durante a queda já vale para a próxima tentativa.
- **No Studio** não há tentativa em segundo plano: cada operação tenta na hora, e o `ReconnectDelay` é ignorado.
- **SQL Server (`MSOLEDBSQL`):** a string de conexão ganha `Connect Retry Count=0`. Um valor já definido é mantido.
- **Servidor que aceita a conexão e não responde:** a chamada que estava em andamento ainda pode ficar presa até o watchdog
  do motor. As seguintes falham na hora.

Até o 7.0.707, cada consulta espera o `TimeoutConnection` e as esperas se somam: use um tempo curto e não dispare
consultas em sequência com o banco fora. Medido no Power x64 7.0.720 com PostgreSQL, MySQL, SQL Server, Oracle e Access.

**Não há evento `OnError`** ou `OnConnect` no DBServer — falhas só aparecem em:
- Log do Elipse (Event Viewer / Trace)
- `TotalFailedWrites` (counter)
- Falha da operação que disparou (insert/update/query retorna erro)

Para detectar falha **proativamente**, polle os contadores ou use o log do servidor.

---

## Programmatic creation patterns

> 🔴 **Onde o DBServer vive — TOP-LEVEL do projeto, NUNCA filho de uma DataServer.** O DBServer (`DB.DBServer`) é um EcoFile **top-level** — irmão da DataServer/Screen/Driver no projeto, criado **exclusivamente** via `Application.CreateFile` em design-time. Idem os demais objetos de banco top-level: `DB.Hist`, `DB.Historian`, `DB.AlarmConfig`, `DB.AlarmServer`, `DB.Formula`. Uma DataServer só aceita tags/DataFolders (+ `E3Query`/`AppXQuery`/`AlarmFilter`) — **não** um DBServer.
>
> ```vb
> ' ❌ ERRADO — falha com -2147467259 (E_FAIL): "Não é permitido adicionar um objeto do tipo 'DBServer' como filho de 'Dados'"
> Application.GetObject("Dados").AddObject "DBServer", True, "BancoDados"
> ' ✅ CORRETO — top-level via CreateFile (design-time):
> Application.CreateFile "MeuPrj", "DB.DBServer", "BancoDados", , False, False
> ```
> *(Confirmado empiricamente — erro `-2147467259`.)*

> 🔵 **CRIAR o objeto = design-time; CONFIGURAR/usar = runtime.** Com o app **rodando (Viewer) NÃO dá pra criar** um DBServer: `CreateFile` é API de Studio (erra no runtime) e `AddObject` falha (`-2147467259`). O objeto precisa existir desde o **design-time**. Em **runtime** você só **pega o DBServer já criado e o configura** — isso é permitido:
>
> ```vb
> Dim db : Set db = Application.GetObject("Banco")   ' criado antes, em design-time
> db.SourceType = 2
> db.SetDBParameters "SERVIDOR", "user", "senha", "BaseDeDados"
> ```
>
> Cenário "vários bancos / conexão escolhida em runtime" → crie os DBServers em **design-time** e, em runtime, troque só os **parâmetros de conexão** (`SetDBParameters` / `CustomConnectionString`), nunca o objeto. *(Props de provider, ex. `OracleUseADODrivers`: `Deactivate` → alterar → `Activate` → `FlushDBReconfig`.)*

### Mínimo — SQL Server

```vb
Sub CriarDBSQLServer()
    ' Studio context:
    ' Application.CreateFile "MeuPrj", "DB.DBServer", "BancoDados", , False, False
    Dim db
    Set db = Application.GetObject("BancoDados")
    db.SourceType = 2
    db.SetDBParameters "SERVIDOR-SQL", "sa", "senha123", "Producao"
    db.TimeOutConnection = 30
    db.TimeOutCommand    = 120
    db.UseTransaction    = True       ' batch 200 ops
End Sub
```

### Access local

```vb
Sub CriarDBAccess()
    Dim db
    Set db = Application.GetObject("BancoDados")
    db.SourceType = 0
    db.SetDBParameters "C:\Dados\projeto.accdb", "", ""
End Sub
```

### Conexão custom (TLS obrigatório no SQL Server)

```vb
Sub CriarDBCustom()
    Dim db
    Set db = Application.GetObject("BancoDados")
    db.UseCustomConnectionString = True
    db.CustomConnectionString = _
        "Provider=MSOLEDBSQL;" & _
        "Server=tcp:sqlservidor.empresa.com,1433;" & _
        "Database=Producao;" & _
        "UID=sa;PWD=senha;" & _
        "Encrypt=yes;" & _
        "TrustServerCertificate=no;" & _
        "Connection Timeout=30;"
End Sub
```

### Vários DBs no mesmo projeto

Comum ter um DB pra históricos e outro pra alarmes — separados:

```vb
Sub CriarDoisDBs()
    Dim dbHist, dbAlm
    
    Set dbHist = Application.GetObject("DBHistoricos")
    dbHist.SourceType = 2
    dbHist.SetDBParameters "SERVIDOR-SQL", "sa", "senha", "Historicos"
    
    Set dbAlm = Application.GetObject("DBAlarmes")
    dbAlm.SourceType = 2
    dbAlm.SetDBParameters "SERVIDOR-SQL", "sa", "senha", "Alarmes"
End Sub
```

---

## Notes & gotchas

- **`ConnectionActive` não é confiável** — retorna False mesmo com DB funcionando às vezes. Não use pra dashboard "DB OK/erro" — use logs/counters em vez disso.
- **`SQLOLEDB` é deprecated** — Microsoft tirou suporte. Use `MsSQLProvider = 2` (MSOLEDBSQL) sempre. Projetos antigos têm flag `DataTypeCompatibility=80` automático pra compat.
- **`OracleEnableTimestamp` E `OracleUseADODrivers` ambos True** pra ter precisão de ms — num DBServer Oracle **novo já vêm True por padrão** (`False` só em domínio legado migrado).
- **Drivers 32-bit vs 64-bit** — ACE/Jet (Access), Oracle, PostgreSQL têm versões separadas. Elipse Server é 32 ou 64 bit; o driver instalado deve casar com a arquitetura.
- **Não há `Connect()`/`Disconnect()`** — Elipse gerencia conexão internamente. `SetDBParameters` reconecta automaticamente.
- **Props de conexão/provider em runtime exigem `Deactivate()` → alterar → `Activate()`** — ex.: `OracleUseADODrivers`. Com o objeto ativo a escrita falha com `0x8004F014` (`E3_E_OBJECT_ACTIVE`), que o `On Error Resume Next` engole — confira `Err.Number` (`Err.Description` vem vazio; `TimeoutCommand` muda a quente). Nos outros objetos de banco só o Hist (chave primária/índices) recusa do mesmo jeito; Historian/AlarmServer/E3Query não medidos (ver callout em `FlushDBReconfig`).
- **Não há eventos** `OnError`/`OnConnect`/`OnDisconnect` — falhas só aparecem em log / contador / falha de operação.
- **`TotalFailedWrites` reseta** quando você desabilita/reabilita o DBServer ou reinicia E3DBEngine — não é persistente.
- **`UseTransaction = True`** agrupa até 200 ops em uma transação. Trade-off: melhor performance, pior visibilidade em caso de falha (rollback de batch inteiro).
- **`SetDBParameters` é a API preferida** — `CustomConnectionString` só pra casos específicos.
- **`nRetries` não é o número de reconexões:** com a conexão perdida, a fila espera o banco voltar, seja qual for o valor.
- **Hot-standby + `EnableSynchronization`** — em par ativo/standby, writes são replicadas pro par. Sem isso, o standby não tem o histórico do ativo.
- **Versão do servidor de banco no log:** a partir do **7.0.690** o bloco `ADO CONFIGURATION` das conexões **OLE DB** traz `DBMS Version` com a versão que o provider e o servidor informam (SQL Server 2017/2019/2022 com MSOLEDBSQL e SQLOLEDB, motores x64 e x86; Oracle com OraOLEDB; Access ACE/Jet `04.00.0000`). 🕰️ Até o 7.0.689 as conexões OLE DB não tinham essa linha. Nas conexões **ODBC** (PostgreSQL, MySQL) ela já existia e agora aparece logo depois de `DBMS Name`, uma vez só. Para ler o log: `eeLogExport -s <arquivo.etl> -d <pasta> -qn`.

---

## Erros típicos e diagnóstico

| Erro | Causa provável | Fix |
|------|----------------|-----|
| `"Provider 'Microsoft.ACE.OLEDB.12.0' is not registered"` | Driver Access não instalado **ou** arquitetura errada (32-bit driver + 64-bit Elipse) | Instalar **Access Database Engine Redistributable** na mesma arquitetura |
| Access x64: dúvida se o ACE 14 do E3 está instalado (máquina com Office) | 🔴 **ACE 14 e ACE 16 registram o MESMO CLSID `{3BE786A0-0366-4F5C-9434-25CF162E475E}` e o MESMO ProgID `Microsoft.ACE.OLEDB.12.0`** (não existe `ACE.OLEDB.14.0`), e o Office Click-to-Run reaponta o `InprocServer32` para si → **a presença do CLSID NÃO prova o ACE 14** | Conferir a chave versionada `HKLM\SOFTWARE\Microsoft\Office\14.0\Access Connectivity Engine\InstallRoot` (+ `ACEOLEDB.DLL` lá). Desde o 7.0.611 o E3DBEngine x64 carrega o ACE 14 por caminho absoluto (log: `ACE14: using the provider from <InstallRoot>\ACEOLEDB.DLL`) e o instalador o instala mesmo com o Office presente (antes era pulado) |
| `"Login failed for user 'sa'"` | Senha errada ou SQL Auth desabilitada no SQL Server | Conferir credentials + habilitar SQL Auth no servidor |
| `"Cannot open database"` | DB não existe / sem permissão | Conferir DBName + permissões do user |
| Consulta falha **na hora** com `80041113` (a partir do 7.0.708) | A conexão está perdida e a thread de reconexão ainda não conseguiu voltar | Não é a consulta: ver o banco e a rede. Volta sozinha; ver "Banco fora do ar" |
| Conexão lenta, timeouts frequentes | `TimeOutConnection` muito baixo, rede ruim | Aumentar `TimeOutConnection` pra 60-90s |
| Hist parou de gravar de repente | Banco fora do ar (a fila espera em disco) ou operação recusada pelo banco até esgotar o `nRetries` | Ver o log: queda volta sozinha; operação recusada pede corrigir a causa (permissão, tabela, SQL) |
| Oracle timestamps sem precisão de ms | `OracleEnableTimestamp` ou `OracleUseADODrivers` em False | Setar ambos True |
| Mudança de prop (ex. `OracleUseADODrivers`) "não pega" em runtime | Prop alterada com o objeto ATIVO — a escrita falhou com `0x8004F014` (`E3_E_OBJECT_ACTIVE`) e o `On Error Resume Next` engoliu | `Deactivate()` → alterar → `Activate()` → `FlushDBReconfig`; confira `Err.Number` |
| Consulta **assíncrona** cancelada (`E3_E_DB_OPERATION_CANCELED`, `Error = True` em ~1 s) logo depois de mudar uma prop do DBServer (ex. `TimeoutCommand`) | A reconfiguração pendente foi aplicada pelo timer (~1 s) com a consulta em voo e recriou o runtime do motor (medido 7.0.649) | `FlushDBReconfig` **antes** de disparar a assíncrona |
| E3DBEngine morto pelo watchdog com `E00501 … stalled` / `Operation: Destroying AdoRowset`; Viewer com `RPC_E_SERVER_UNAVAILABLE` ao fechar ou trocar Tela | Build **< 7.0.641**: o motor esperava o banco fechar o resultado de uma consulta assíncrona lenta liberada em voo | Atualizar para **≥ 7.0.641** (liberação em segundo plano). Em build antigo, evitar fechar a Tela com consulta lenta em voo |
| `E00204: N detached rowset workers stuck … terminating E3DBEngine` | Proteção do 7.0.641: 20 consultas liberadas presas no banco além do watchdog | Não é o defeito: a causa é o banco bloqueado ou lento. Exporte o log com `eeLogExport -s <arquivo.etl> -d <saida> -qn` e procure as consultas presas |
| E3DBEngine **não termina** depois da parada do Domínio (processo órfão); log com `WaitForMultipleObjects failed - error(80070057) E_INVALIDARG` logo depois de `DBRuntime(#1): destroyed` | Build **≤ 7.0.656**: o motor não encerra quando o thread pool dele passou de **64 threads** (muitas consultas em voo na parada) | Atualizar para **≥ 7.0.657**. Em build antigo: DWORD `DisableThreadPool = 1` em `HKLM\SOFTWARE\Elipse Software\E3\E3DBEngine` (também no E3Tweak) |
| Fila do DBServer não está na pasta configurada no Domínio | A pasta não pôde ser usada (log `Failed using the queue folder …`), o nome não cabe (`would exceed the maximum path length`) ou o caminho usa `/` | Ver "Pasta dos arquivos de fila" acima. A fila vai para a pasta do projeto, sem perda |
| Depois de `Deactivate`/`Activate` do DBServer, linhas **duplicadas** e outras **faltando** na tabela, sem `_Failed_` nem log | Build **≤ 7.0.659**: dois E3DBEngine consumiram a mesma fila `.e3o` | Atualizar para **≥ 7.0.660** (posse por `<fila>.lock`; ver "Fila com um só consumidor" acima). Em build antigo, só reative com a fila vazia |
| Gravações assíncronas somem (tabela inexistente, permissão), `TotalFailedWrites` sobe e nada vai para o banco | Erro que não é de conexão esgota as tentativas e a política é **Descartar** (padrão) | **≥ 7.0.684**: `FailedOperationsAction = 2` (ou a opção do Domínio) para guardar em `_Failed_`; corrigir a causa e `ReprocessFailedOperations`, ou `RenderFailedOperationsToSql` (ver "Operações que esgotam as tentativas" acima) |

