---
name: elipse-e3query
description: >
  Elipse E3/Power E3Query (Consulta), motor de consulta do E3Browser e
  pens do E3Chart. 3 modos (QueryType): -1 qtUndefined (default),
  0 qtDBServer (SQL), 1 qtStorage (Tags arquivadas, exige FunctionType),
  2 qtOpcUa. **Setar QueryType PRIMEIRO, so RUNTIME** (Studio=E_FAIL):
  AddField/AddStorageTag/AddUaField falham SILENCIOSO se o QueryType nao bate. **DEFAULT IgnoreQuality=True**
  (objeto novo JA exclui qualidade ruim; setar False para INCLUIR).
  **q.Fields e STRING SELECT, NAO colecao**: iterar por
  GetE3QueryFields() (Item/Count, SEM Add). RefreshUaNodeIds() retorna
  True/False, CHECAR retorno. **Hist por script exige o checkpoint GUI-only
  "Gerar tabela" no Studio** antes de querar em qtDBServer, senao a consulta da
  erro 80040E37. Cache inert por padrao. Triggers:
  "E3Query", "Consulta", "QueryType", "QueryType first", "qtStorage",
  "FunctionType", "SetVariableValue", "GetADORecordset", "OnAsyncQueryFinish",
  "AddStorageTag", "IgnoreQuality", "GetE3QueryFields", "q.Fields",
  "RefreshUaNodeIds", "Gerar tabela".
---

# Elipse E3 / Power — E3Query (Consulta)

The `E3Query` (Consulta) is the SQL/Storage/OPC-UA query engine that powers `E3Browser`, historic pens in `E3Chart`, custom report data sources, and any ADO-recordset-based script logic. Same object, **three operating modes** depending on the data source.

> **Companion skills:**
> - [`elipse-e3browser`](../elipse-e3browser/SKILL.md) — the visual grid that consumes a query.
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md) — historic pens reference a query by name.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts that call `Execute`, `GetADORecordset`, react to `OnAsyncQueryFinish`.

---

## Three modes — `QueryType` is the master switch

> 🔴 **Setar `QueryType` PRIMEIRO — falha é SILENCIOSA, não exceção.** Chamar `AddField`/`AddTable`/`AddStorageTag`/`AddUaField` com o `QueryType` errado não levanta erro: o método simplesmente não faz efeito (ou retorna `False`), gerando bug invisível. Veja "Failure rules" abaixo.
> 🔴 **`QueryType` só aceita escrita em RUNTIME** (medido 2026-10-20, Power 7.0.647). Num `/runscript`, `CustomConfig` ou qualquer script de design-time, `q.QueryType = 0` devolve **`0x80004005`** e o valor **continua `-1` (qtUndefined)** — sob `On Error Resume Next` isso passa despercebido. Não atrapalha a consulta SQL: com `-1`, `q.DataSource = "<DBServer>"` + `AddTable` + `AddField` **montam o `SQL` normalmente** (`SELECT Tab.Campo,... FROM Tab`). O caminho medido: em design-time configure `DataSource`/`AddTable`/`AddField`; no script de **runtime** faça `q.QueryType = 0` (aí aceita, `Err=0`) e só então `GetADORecordset` / `GetAsyncADORecordset`.

| Value | Constant | What it queries | Methods enabled | Use for |
|-------|----------|-----------------|-----------------|---------|
| `-1` | `qtUndefined` | Tries DBServer first, falls back to Storage | All — but `FunctionType` must be valid for the Storage fallback | Default; legacy projects |
| `0` | `qtDBServer` | A relational database via DBServer | `AddField`, `AddTable`, `RemoveField`, `RemoveTable` | Custom SQL on Historian/Alarms tables |
| `1` | `qtStorage` | Archived Tags (`Storage`) — function-based | `AddStorageTag`, `RemoveStorageTag` (+ `FunctionType`!) | Trend data, last-value lookups, statistics |
| `2` | `qtOpcUa` | Historical OPC UA server | `AddUaField`, `RemoveUaField`, `RefreshUaNodeIds`, `UaQueryType` | OPC UA Historical Access |

**Failure rules (must memorize):**
- `AddField`, `AddTable`, `RemoveTable` **fail** when `QueryType = 1 (qtStorage)`.
- `AddStorageTag`, `RemoveStorageTag` **fail** when `QueryType = 0 (qtDBServer)`.
- `AddUaField`, `RemoveUaField`, `UaQueryType` writes — **return False** unless `QueryType = 2 (qtOpcUa)`.
- `FunctionType = -1 (ftNoFunction)` **not accepted** when `QueryType = 1 (qtStorage)`.
- **Tip:** when manipulating a query at runtime, set `QueryType` **first**, then configure the rest. (In design-time — Studio, `/runscript`, `CustomConfig` — the `QueryType` setter returns E_FAIL by design; see the callout above.)

---

## Structure

```
E3Query                                  ActiveX (inside Tela, E3Browser, or standalone)
  ├── Fields (BSTR)                      a lista SELECT separada por vírgula (string, NÃO coleção!)
  ├── GetE3QueryFields() → E3QueryCollection  Item, Remove, Count, RefreshUaNodeIds (SEM Add)
  │     └── E3QueryField                 Alias, ColumnName, Criteria, Function, GroupBy,
  │                                      OrderBy ("ASC"/"DESC"/""), OrderNumber, TableName,
  │                                      UaNodeId (read-only), Visible
  └── UaNamespaceArray (read-only)       OPC UA namespace collection (only for qtOpcUa)
```

> 🔢 **`UaNamespaceArray` lida por cliente COM (C#/C++):** até o **7.0.644**, o `Skip` do enumerador (`IEnumVARIANT`) podia **reentregar itens** e não parava no fim. Com o enumerador já avançado, `Skip(0xFFFFFFFF)` voltava ao início e respondia `S_OK`; depois de um `Skip` além do fim, o `Next` ainda entregava o último item. Corrigido no **7.0.645**: o `Skip` agora responde `S_FALSE` além do fim e nunca recua. `For Each`, `Item` e `Count` do VBScript não usam `Skip` e não foram afetados. Em build antigo, percorra por `For Each` ou por índice.

> 📍 **Onde criar um E3Query (pais válidos do `AddObject`)** — validado empiricamente 2026-06-24: a tabela oficial declara **`Screen`, `DrawGroup`, `E3SectionReport`**; na prática o `AddObject` **também** aceita e persiste em **`DataServer`, `Viewer`, `DataFolder`, `ViewerFolder`** (a tabela oficial omite esses 4). Sintaxe: `Set q = pai.AddObject("E3Query", True, "Consulta1")`. Normalmente vive numa **Tela**, ao lado do `E3Browser`/`E3Chart` que o consome.

---

## Mode 0 — `qtDBServer` (pure SQL)

> ⚠️ **PRÉ-REQUISITO CRÍTICO ao querar Hist tables — "Gerar tabela" deve estar feito (validado empiricamente 2026-06-09):**
>
> Se o `AddTable` aponta para uma tabela criada via objeto **`Hist`** (ex: `q.AddTable "HistoricoNivel"`), a tabela **só existe fisicamente no BD** depois da **1ª ativação do Domínio** ou — para consultar já em design-time — depois que alguém clica no botão **"Gerar tabela"** em Propriedades do Hist → aba "Histórico" (checkpoint **GUI-only**).
>
> **Sintoma quando você esquece:** Consulta criada com sucesso, fields configurados, mas:
> - Aba "Visualizar" da Query mostra "Erro ao executar consulta" ou fica vazia
> - E3Browser ligado a esta Query mostra só os headers (sem rows)
> - E3Chart historic pens ficam sem dados
> - `GetADORecordset()` dá erro `80040E37` (tabela não encontrada) e devolve `Nothing`, em runtime e em design-time — não é recordset vazio
>
> **Ordem canônica:** criar Hist + Fields via script → **`Gerar tabela`** manual no Studio → SÓ ENTÃO criar/configurar Consulta1. Detalhes completos em **[`elipse-historian-hist`](../elipse-historian-hist/SKILL.md)** seção "Dependências cascateadas".

```vb
Sub BtnConsulta_Click()
    Dim q
    Set q = Screen.Item("Consulta1")

    q.QueryType  = 0                ' qtDBServer
    q.DataSource = "DBServerHistorico"

    q.AddTable "Historico"
    q.AddField "E3TimeStamp"
    q.AddField "Nivel1"
    q.AddField "Nivel2"

    ' Variável de DATA = #<%Nome%>#  (String = '<%Nome%>', número = <%Nome%>; Manual do Usuário, filtro do E3Query)
    ' "#DataIni#" sem <% %> NÃO é variável (manual: só <%Nome%> é variável)
    q.Where    = "E3TimeStamp BETWEEN #<%DataIni%># AND #<%DataFim%>#"
    q.OrderBy  = "E3TimeStamp"

    q.SetVariableValue "DataIni", Now - 1
    q.SetVariableValue "DataFim", Now

    Set rec = q.GetADORecordset()
    While Not rec.EOF
        MsgBox rec.Fields("E3TimeStamp").Value & " — " & rec.Fields("Nivel1").Value
        rec.MoveNext
    Wend
End Sub
```

**SQL clauses ↔ properties:**

| Property | SQL clause |
|----------|------------|
| `Table` | `FROM` |
| `Fields` | `SELECT` (comma-separated; empty = `*`) |
| `Where` | `WHERE` |
| `GroupBy` | `GROUP BY` |
| `Having` | `HAVING` (typically with `GroupBy`) |
| `OrderBy` | `ORDER BY` |
| `SQL` | the final composed/custom SQL text |

You can set `SQL` directly with a raw query string instead of using the builders.

### Execute() — for write commands (no return)

```vb
q.SQL = "DELETE FROM teste WHERE cod > 10"
q.Execute                ' ImmediateExecute defaults to TRUE → direct to DB
q.Execute False          ' goes through .e3i / .e3o queues
```

**`Execute([ImmediateExecute])`** — for `DELETE`, `UPDATE`, `INSERT`. Param:
- `True` (default) — sent directly to the DB.
- `False` — queued through the `.e3i` / `.e3o` operation files first.

---

## Mode 1 — `qtStorage` (archived Tags via function)

```vb
Sub TelaTrend_OnPreShow(arg)
    Dim q
    Set q = Screen.Item("Consulta1")

    q.QueryType  = 1                  ' qtStorage
    q.DataSource = "Storage1"
    q.FunctionType = 5                ' ftSampledData (1 row per interval)

    ' Add tags to query — 2nd param is the FieldType:
    q.AddStorageTag "Dados.Nivel1", 0     ' 0 = Double
    q.AddStorageTag "Dados.Nivel2", 0
    q.AddStorageTag "Dados.MotorOn", 1    ' 1 = Bit

    q.SetVariableValue "StartTime",    DateAdd("h", -1, Now)
    q.SetVariableValue "EndTime",      Now
    q.SetVariableValue "TimeInterval", 60       ' seconds

    q.IgnoreQuality = False
    Set rec = q.GetADORecordset()
End Sub
```

### `FunctionType` enum (Storage only)

| Value | Constant | Returns | SubType? |
|-------|----------|---------|----------|
| `-1` | `ftNoFunction` | n/a (**default** but NOT allowed in qtStorage) | — |
| `0` | `ftLastValue` | Last archived value | — |
| `1` | `ftArchivedValue` | Value at a given `TimeStamp` | ✓ (see below) |
| `2` | `ftTagAttribute` | A Tag attribute (description, EU, limits, etc.) | ✓ (see below) |
| `3` | `ftCompressedDataNValues` | `NumVals` rows starting at `StartTime` | — |
| `4` | `ftCompressedDataStartEndTime` | Raw values between `StartTime` and `EndTime` | — |
| `5` | `ftSampledData` | Interpolated values at every `TimeInterval` between `StartTime`/`EndTime` | — |
| `6` | `ftCalculatedData` | Math aggregate between `StartTime`/`EndTime` per `TimeInterval` | ✓ (see below) |

### `FunctionSubType` (depends on `FunctionType`)

For `FunctionType = 1 (ftArchivedValue)`:
| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `fsPreviousArchivedValue` | Value just before the timestamp |
| `1` | `fsInterpolatedArchivedValue` | Interpolated from neighbors |
| `2` | `fsNextArchivedValue` | Value just after |
| `3` | `fsExactArchivedValue` | Only if exact match exists |

For `FunctionType = 2 (ftTagAttribute)`:
| Value | Constant | Attribute |
|-------|----------|-----------|
| `0` | `fsTagAttributeDescription` | Description / DocString |
| `1` | `fsTagAttributeSource` | Source path |
| `2` | `fsTagAttributeType` | Data type (`Double`/`Boolean`/`String`) |
| `3` | `fsTagAttributeEU` | Engineering unit |
| `4` | `fsTagAttributeLowEng` | Low limit |
| `5` | `fsTagAttributeHighEng` | High limit |
| `6` | `fsTagAttributeDeadBand` | Recording deadband |
| `7` | `fsTagAttributeDeadBandUnit` | Deadband unit (absolute or %) |
| `8` | `fsTagAttributeMinRecTime` | Min recording time |
| `9` | `fsTagAttributeMaxRecTime` | Max recording time |
| `10` | `fsTagAttributeSize` | Field size |
| `11` | `fsTagAttributeVARTYPE` | VARTYPE do valor |
| `12` | `fsTagAttributeScanTime` | Scan time |

For `FunctionType = 6 (ftCalculatedData)`:
| Value | Constant | Aggregate |
|-------|----------|-----------|
| `0` | `fsTotalCalculatedData` | Sum |
| `1` | `fsMinimumCalculatedData` | Minimum |
| `2` | `fsMaximumCalculatedData` | Maximum |
| `3` | `fsStandardCalculatedData` | Standard deviation |
| `4` | `fsRangeCalculatedData` | Range (max − min) |
| `5` | `fsAverageCalculatedData` | Average (média) |
| `6` | `fsMeanCalculatedData` | Mean |

Other `FunctionType` values → `FunctionSubType = -1 (fsNoSubType)`.

### `AddStorageTag.FieldType` enum

| Value | Type |
|-------|------|
| `0` | Double |
| `1` | Bit |
| `2` | String |
| `3` | Integer |

### Storage **variables** — set via `SetVariableValue(Name, Value)`

| Variable | Used by `FunctionType` |
|----------|-----------------------|
| `TimeStamp` | 1 (ArchivedValue) |
| `NumVals` | 3 (CompressedDataNValues) |
| `StartTime` | 3, 4, 5, 6 |
| `EndTime` | 4, 5, 6 |
| `TimeInterval` | 5, 6 |

Variables are configured at design-time and can be overridden at runtime via `SetVariableValue`.

### `IgnoreQuality`

Only effective in `qtStorage` mode. When True, rows with bad quality are excluded.

> **Default (objeto novo) = `True`** — por padrão, linhas de qualidade ruim **são excluídas**. Internamente é o **inverso** do flag de qualidade persistido, então um E3Query recém-criado já nasce ignorando qualidade ruim. Setar `IgnoreQuality = False` para **INCLUIR** linhas de qualidade ruim.

---

## Mode 2 — `qtOpcUa` (historical OPC UA)

```vb
Sub BtnConsulta_Click()
    Dim q
    Set q = Screen.Item("Consulta1")

    q.QueryType   = 2                       ' qtOpcUa
    q.DataSource  = "DriverUA1"
    q.UaQueryType = 1                       ' uqtProcessed (default) — 0 = uqtRaw

    ' AddUaField(Name, [Alias], [Aggregate]) — Aggregate defaults to "Interpolative"
    q.AddUaField "ns=2;s=Boiler.Temp", "Temperatura", "Interpolative"
    q.AddUaField "ns=2;s=Boiler.Pressao", "Pressao",     "Average"

    q.GetE3QueryFields().RefreshUaNodeIds   ' resolve NodeIDs (coleção via GetE3QueryFields, não q.Fields)

    Set rec = q.GetADORecordset()
End Sub
```

### `UaQueryType` enum

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `uqtRaw` | Raw data — only one field allowed |
| `1` | `uqtProcessed` | Aggregated/processed (**default**) |

In Studio this property is **read-only**; at runtime it's writable, but only if `QueryType = 2 (qtOpcUa)`.

**Constraints on raw mode (`UaQueryType = 0`):** `AddUaField` fails if a field already exists.

### `RefreshUaNodeIds()`

Refreshes every field's `UaNodeId` by querying the live OPC UA server. **Returns a `VARIANT_BOOL` (`True`/`False`) — it is NOT void** (confirmado via typelib); check the return to know whether the resolution succeeded. Requires:
1. `QueryType = 2 (qtOpcUa)`
2. `DataSource` points to a valid OPC UA driver
3. The driver is active and connected

```vb
If Not q.GetE3QueryFields().RefreshUaNodeIds() Then
    MsgBox "Falha ao resolver NodeIDs — driver UA conectado?"
End If
```

---

## Async pattern — `GetAsyncADORecordset` + `OnAsyncQueryFinish`

For long-running queries, don't block the UI:

```vb
Sub BtnConsultar_Click()
    Screen.Item("Consulta1").GetAsyncADORecordset
End Sub

Sub Consulta1_OnAsyncQueryFinish(Recordset, Error)
    If Error Then
        MsgBox "Falha na consulta"
        Exit Sub
    End If
    MsgBox "Recebidos " & Recordset.RecordCount & " registros"
End Sub
```

- `OnAsyncQueryFinish(Recordset, Error)` — fires when the queued query completes.
- `CancelAsyncADORecordset()` — cancels every pending async query in the queue. Returns `True` if at least one was cancelled.
- 🔴 **Cada objeto E3Query segura UMA assíncrona pendente** (medido no 7.0.649). Chamar
  `GetAsyncADORecordset` de novo na mesma consulta antes da anterior terminar **não cria outra consulta no
  E3DBEngine**: o E3Run conta a chamada e a descarta. 400 disparos em 20 E3Query geraram só 20 rowsets no motor
  (log do E3Run na parada: `AsyncQuery: Queued=400 Created=20 … Dropped=390 STOPPED`). Para N consultas em paralelo,
  use N objetos E3Query.
- 🔴 **Mudou uma propriedade do DBServer (ex. `TimeoutCommand`) logo antes de disparar a assíncrona?** Chame
  `db.FlushDBReconfig` antes do `GetAsyncADORecordset`. Sem isso, a reconfiguração pendente é aplicada ~1 s depois
  com a consulta em voo e a **cancela** (`Error = True`, `E3_E_DB_OPERATION_CANCELED` no log). Ver
  `elipse-dbserver` → `FlushDBReconfig`.
- 🔑 **Banco fora do ar: a consulta falha na hora (a partir do 7.0.708).** Com a conexão perdida, as síncronas voltam
  com `0x80041113`, `Execute` devolve `False` sem levantar erro e as assíncronas terminam com `Error = True`, sem esperar
  o `TimeoutConnection`. A primeira depois da queda ainda pode demorar. Quando o banco volta, a consulta seguinte funciona
  sem mais nada; o que falhou não é refeito sozinho. Até o 7.0.707 cada consulta espera o timeout e as esperas se somam.
  Ver [`elipse-dbserver`](../elipse-dbserver/SKILL.md), "Banco fora do ar".
- 🔑 **E3DBEngine encerrado com a assíncrona pendente: o evento chega com `Error = True` (≥7.0.700).**
  Quando o motor termina inesperadamente (watchdog, `taskkill`, queda) com consultas assíncronas pendentes, o DBServer
  sobe outro E3DBEngine e **cada** consulta pendente termina com `OnAsyncQueryFinish(Recordset, Error = True)` em cerca
  de 0,2 s a 1 s: a que estava executando, as que ainda esperavam na fila do motor (sem Recordset) e a E3Query de
  **Storage** do servidor. Desativar o DBServer com uma consulta pendente também termina essa consulta com
  `Error = True`. Uma nova `GetAsyncADORecordset` na mesma E3Query funciona normalmente. Trate sempre o `Error` antes
  de usar o `Recordset`.
  - **Continua sem evento:** parar o Domínio com consulta pendente descarta a consulta **sem evento**;
    `CancelAsyncADORecordset` não dispara evento da cancelada.
  - **Até o 7.0.699, na E3Query de servidor (E3Run)**, não conte só com o evento: a consulta pendente pode ficar sem
    `OnAsyncQueryFinish` quando o motor termina (até o 7.0.690, também a que estava em execução; do 7.0.691 ao 7.0.699,
    as da fila e as de Storage). Use um timeout próprio no script e dispare de novo na mesma E3Query. A E3Query de Tela
    (Viewer) já recebia `Error = True` para a consulta que executava, mas não para as da fila.
  - **Log:** `DBENGINECLIENT … Releasing N rowset callback(s) held by the E3DBEngine` (só quando havia consultas
    com o motor), `Query died on the server while queued...` e `Storage query died on the server...`. A estatística
    do E3Run na parada fica `Failed=N Dropped=0` para as N interrompidas.
- 🔑 **Liberar uma assíncrona LENTA em voo retorna na hora (≥7.0.641).** Fechar ou trocar a Tela
  da consulta, desativar a pasta (`Deactivate`), `CancelAsyncADORecordset` ou `Requery` com a consulta ainda rodando
  no banco: o E3DBEngine **não espera** mais o banco fechar o resultado. O fechamento roda em segundo plano, na
  thread da própria consulta. Consultas **síncronas** não mudaram.
  - **Até o 7.0.640**, liberar uma assíncrona lenta em voo deixa o E3Run/Viewer esperando o banco por 13 a 20 s
    (medido no 7.0.638; sinais: `Destroying AdoRowset` e `E00501 … stalled` no log, `RPC_E_SERVER_UNAVAILABLE` no Viewer).
  - **Limitação (mesma conexão):** no PostgreSQL, no MySQL e no Oracle, uma consulta nova aberta logo depois de liberar
    uma lenta só termina quando a lenta termina no banco. A tela responde, mas os dados demoram. No SQL Server
    isso não acontece.
  - **Mudança visível:** parar o Domínio com uma lenta em voo passa a **esperar o fim dela no banco** (PG: de ~2 s
    para ~17 s), porque o E3DBEngine aguarda as consultas em segundo plano antes de desligar.
  - **Proteção nova:** se 20 consultas liberadas ficarem presas além do watchdog, o E3DBEngine se encerra para
    forçar o reinício (`E00204 … detached rowset workers stuck … terminating E3DBEngine`). Para ler o log:
    `eeLogExport -s <arquivo.etl> -d <saida> -qn`.
  - 🔑 **MySQL e Oracle: a consulta seguinte espera as que foram soltas (≥7.0.688).** Antes de abrir, dar `Requery` ou
    `Sort` num cursor do servidor, a consulta **espera fechar** as que já tinham sido soltas na mesma conexão. Efeito
    visível: soltar uma lenta e abrir outra logo depois não dá erro, mas uma **síncrona** fica esperando a solta
    terminar no banco (medido: ~8 s com uma solta, ~16 s com duas). PostgreSQL, SQL Server e Access não têm essa espera.
    - **Regra de uso:** a espera só cobre a ordem *soltar → abrir*. Não solte uma consulta enquanto outra ainda está
      abrindo ou buscando linhas na mesma conexão.
    - **Do 7.0.641 ao 7.0.687**, em MySQL e Oracle, depois de soltar uma consulta lenta espere ela terminar no banco
      antes de abrir outra (ou dar `Requery`/`Sort`) no mesmo DBServer.

---

## Cursor / database type properties

### `CursorLocation`

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `clServer` | Query runs on the DBMS — **no effect for Access** (always server-side) |
| `1` | `clClient` | Query runs on the E3 Server (**default**) |
| `2` | `clCached` | Like `clClient`, but results cached on the **final client** (E3Run / Viewer) — best for frequent/fast queries |

### `CursorType`

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `ctKeyset` | Initial-record changes visible (**default**) |
| `1` | `ctStatic` | No changes visible |
| `2` | `ctDynamic` | All new records + initial changes visible |

### `DatabaseType`

| Value | Constant | DBMS |
|-------|----------|------|
| `-1` | `stUnknown` | Undefined (**default**) |
| `0` | `stAccess` | Microsoft Access |
| `1` | `stOracle` | Oracle |
| `2` | `stSqlServer` | SQL Server |
| `3` | `stPostgreSQL` | PostgreSQL |
| `4` | `stMySQL` | MySQL |

---

## Cache properties

| Property | Default | Meaning |
|----------|---------|---------|
| `QueryCacheOverrideDomainConfig` | False | When False, query obeys Domain-wide cache config. When True, uses the two properties below. |
| `QueryCacheMaxKBytes` | 256 | Cache size in KB. Range 64..10000. Only used if `QueryCacheOverrideDomainConfig = True`. |
| `QueryCacheMaxRows` | 0 (unlimited) | Max rows in cache. Max value 20000. Same precondition. |

Cache only kicks in when `CursorLocation = 2 (clCached)` or the Domain has "Use cached queries" globally enabled.

### Navegação no recordset `clCached` (≥ 7.0.657)

Com `clCached`, o resultado chega ao cliente em **blocos** (janelas de cache, tamanho por `QueryCacheMaxRows` /
`QueryCacheMaxKBytes`). Desde o **7.0.657** a navegação dá o mesmo resultado da mesma consulta em `clClient` (ADO),
inclusive quando o movimento cruza blocos:

- `MoveFirst` / `MoveLast` depois de `Move n, adBookmarkFirst` (ou `adBookmarkLast`) voltam à 1ª/última linha do
  **resultado**. 🔴 **Até o 7.0.656** voltam à 1ª linha da **janela de cache**, sem erro, e o `MovePrevious` a partir
  dali não pagina (a linha anterior fica inalcançável e o `BOF` liga no meio do resultado; o mesmo do lado do
  `EOF`): nesses builds, com resultado maior que um bloco, use `clClient` se precisar de `Move` relativo às bordas.
- `MovePrevious` / `MoveNext` paginam para a janela vizinha; `BOF` / `EOF` só ligam nas pontas reais do resultado.
- `AbsolutePosition` dá a posição real também depois de pousar no `EOF` por salto (por exemplo, `MoveFirst` +
  `Move RecordCount`) e voltar com `MovePrevious` por vários blocos. No resultado **vazio** dá **-1**
  (`adPosUnknown`), igual ao ADO.
- Salto além da borda deixa o recordset utilizável. A partir de uma borda (`BOF` ou `EOF`), continuar na mesma
  direção (por exemplo, `BOF` → `Move -1, adBookmarkFirst`) dá o erro **3021**, igual ao ADO.

Conferido no 7.0.659 comparando cada passo com `clClient` (PostgreSQL; 3000 linhas em blocos de 50, 137 linhas em
blocos de 12/136/137/500, 144 em blocos de 12 e 25 em blocos de 1; também na consulta assíncrona).

---

## E3QueryField — column-level config

```vb
For Each f In q.GetE3QueryFields()   ' a coleção é GetE3QueryFields(); q.Fields é uma STRING (SELECT list)
    Debug.Print f.TableName & "." & f.ColumnName & _
                " AS " & f.Alias & _
                " | OrderBy=" & f.OrderBy & "(" & f.OrderNumber & ")"
Next
```

| Property | Meaning |
|----------|---------|
| `ColumnName` | DB column name (must exist in the added tables) |
| `Alias` | Field alias (SQL `AS`) |
| `TableName` | The table this field belongs to |
| `Criteria` | Per-field filter (becomes part of `WHERE`) |
| `Function` | A function applied to the field (e.g., `AVG`, `SUM`) |
| `GroupBy` | Boolean — include this field in the `GROUP BY` clause |
| `OrderBy` | `"ASC"` / `"DESC"` / `""` (none). Any other value = no order. |
| `OrderNumber` | Priority in multi-column sort. Must be `> 0` only if `OrderBy` is set, and ≤ total ordered fields. |
| `Visible` | Show in the consumer (e.g., E3Browser) |
| `UaNodeId` | **Read-only** — OPC UA node identifier (only meaningful when `QueryType = 2`) |

---

## E3QueryCollection — managing the field list

A coleção é obtida por **`q.GetE3QueryFields()`** (NÃO `q.Fields`, que é uma string com a lista SELECT). Métodos:

| Method | Effect |
|--------|--------|
| `Item(Index)` | By numeric index or by name (string) |
| `Remove(Index)` | By numeric index or name |
| `Count` | Read-only |
| `RefreshUaNodeIds()` | Re-resolve all `UaNodeId`s from the live OPC UA server (qtOpcUa only). Returns `VARIANT_BOOL` (True/False), não void. |

> ⚠️ **Não existe `Add`** nesta coleção. Campos entram pela query: `AddField`/`AddStorageTag`/`AddUaField`. E **`q.Fields` é uma `BSTR`** (lista SELECT separada por vírgula), não a coleção — para iterar/`Remove`/`RefreshUaNodeIds`, use `q.GetE3QueryFields()`.

---

## `GetE3QueryFields()` — design-time field iteration

> ⚠️ **`GetE3QueryFields()` exige uma Consulta criada em DESIGN-TIME** — uma query montada do zero em runtime (`_Click`/`_OnPreShow`) NÃO popula a coleção e retorna vazia SEM erro. Ver pré-requisito ao fim desta seção.

```vb
Sub Botao_Click()
    Dim browser, q, fields, f
    Set browser = Screen.Item("E3Browser1")
    Set q = browser.Item("Consulta")
    Set fields = q.GetE3QueryFields()

    For Each f In fields
        MsgBox f.TableName & "." & f.ColumnName
        f.Visible = True
    Next

    ' After modifying fields, push schema to the browser:
    browser.RetrieveE3QueryFields
    browser.Requery
End Sub
```

> **Pre-requisite:** the query must have been created at **design time**. This method does not work on queries fully built at runtime.

---

## Complete method reference

| Method | Mode | Effect |
|--------|------|--------|
| `AddField(Name, [Table])` | qtDBServer / qtUndefined | Add field; if `Table` omitted, picks first table. **Fails in qtStorage.** |
| `AddTable(Name)` | qtDBServer / qtUndefined | Add a `FROM` table. **Fails in qtStorage.** |
| `RemoveField(FieldName, [Table])` | qtDBServer / qtUndefined | Remove a field. |
| `RemoveTable(TableName)` | qtDBServer / qtUndefined | Remove a table. **Fails in qtStorage.** |
| `AddStorageTag(Name, FieldType)` | qtStorage | Add a Tag to query. FieldType 0=Double/1=Bit/2=String/3=Integer. **Fails in qtDBServer.** |
| `RemoveStorageTag(Name)` | qtStorage | Remove tag. **Fails in qtDBServer.** |
| `AddUaField(Name, [Alias], [Aggregate])` | qtOpcUa | Add OPC UA field. Aggregate defaults to `"Interpolative"`. Returns `False` otherwise. |
| `RemoveUaField(Name)` | qtOpcUa | Remove. Returns False otherwise. |
| `Execute([ImmediateExecute])` | any | Run a non-returning SQL (`DELETE`/`UPDATE`/`INSERT`). |
| `GetADORecordset()` | any | Synchronous — returns an ADO Recordset. |
| `GetAsyncADORecordset()` | any | Asynchronous — fires `OnAsyncQueryFinish` when done. |
| `CancelAsyncADORecordset()` | any | Cancel all pending async queries. |
| `GetE3QueryFields()` | any | Return the design-time field collection. |
| `SetVariableValue(VarName, Value)` | any | Set a SQL variable / Storage variable. |

---

## Complete event reference

### `OnAsyncQueryFinish(Recordset, Error)`

Fires after `GetAsyncADORecordset` completes.
- `Recordset` — ADO Recordset with the result.
- `Error` — `True` if the query failed (Recordset may be invalid).

---

## Putting it all together — historic chart query

```vb
Sub Tela_OnPreShow(arg)
    Dim q
    Set q = Screen.Item("ConsultaTrend")

    q.QueryType    = 1                     ' qtStorage
    q.DataSource   = "Storage1"
    q.FunctionType = 5                     ' ftSampledData

    q.GetE3QueryFields().Remove "0"         ' coleção via GetE3QueryFields() (não q.Fields, que é string)
    q.AddStorageTag "Dados.Nivel1", 0
    q.AddStorageTag "Dados.Nivel2", 0
    q.AddStorageTag "Dados.Nivel3", 0
    q.AddStorageTag "Dados.Nivel4", 0

    q.SetVariableValue "StartTime",    DateAdd("h", -2, Now)
    q.SetVariableValue "EndTime",      Now
    q.SetVariableValue "TimeInterval", 30        ' seconds

    ' Push to E3Chart:
    Set chart = Screen.Item("E3Chart1")
    chart.Queries.UpdateData
    chart.LoadData
End Sub
```

---

## Notes & gotchas

- **`QueryType` first** — when manipulating a query at runtime, always set `QueryType` before any other configuration. Many methods fail or silently change behavior based on it.
- **`GetE3QueryFields()` needs a design-time query** — you can't fully build a query from scratch at runtime and expect the field collection.
- **`Execute` is for non-returning SQL** — for `SELECT` use `GetADORecordset` / `GetAsyncADORecordset`.
- **`ImmediateExecute` queue behavior** — `Execute False` routes through `.e3i`/`.e3o` files; useful when DB connection may be unstable. `Execute` (or `Execute True`) sends directly and fails if disconnected.
- **OPC UA raw mode is single-field** — `UaQueryType = 0 (uqtRaw)` allows only one `AddUaField`.
- **`clServer` cursor doesn't apply to Access** — Access always runs server-side. For other DBs, prefer `clClient` (default), and `clCached` for very frequent queries.
- **Cache properties are inert by default** — `QueryCacheMaxKBytes`/`MaxRows` only matter if `QueryCacheOverrideDomainConfig = True` **and** `CursorLocation = clCached` (or Domain has cached-queries enabled globally).
- **`clCached` + `Move` relativo às bordas até o 7.0.656** — `MoveFirst` depois de `Move n, adBookmarkFirst` volta à 1ª linha do bloco de cache, não do resultado; a partir do 7.0.657, à do resultado. Ver "Navegação no recordset `clCached`".

