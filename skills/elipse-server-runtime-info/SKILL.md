---
name: elipse-server-runtime-info
description: >
  Introspecção runtime do Server E3/Power via `[?Server]`: domain, hot-standby, client
  sessions, license counters, remote domains, projetos/libs. READ-ONLY (criar projetos =
  elipse-project-installer). **`Domain.Refresh`/`Domain.Stop` SÃO scriptáveis, exigem
  E3 V6.1 Build 046+** (antigo falha silencioso); `Stop` em **Viewer R/O** (`/READONLY`)
  dá **Err 8004F601** e o Domínio segue (OERN esconde: cheque `Err.Number`); checa permissão. **Cross-domain `DOMINIO:[?Server].Prop`** atinge
  domínio remoto. **`ExpireDate=0.0` = SEM expiração** (cheque maior que 0.0). Sessões:
  use `Machine`, NÃO `Name`; **`StudioSessionNode` NÃO tem `ReadOnly`** (só Viewer).
  `Clients.RemoteDomains` (entrada) ≠ `Domain.RemoteDomains` (saída).
  Triggers: "[?Server]", "HotStandby", "quantos viewers conectados", "monitorar licenca",
  "Refresh Domain", "Domain.Refresh", "Domain.Stop", "dominio remoto", "DOMINIO:[?Server]",
  "ProductString", "IsDemo", "ExpireDate", "E3 V6.1 Build 046", "Machine vs Name",
  "ReadOnly Studio".
---

# Elipse E3 / Power — Server Runtime Introspection (`[?Server]`)

This skill covers the **runtime API to inspect the E3 Server state**: connected clients, license info, domain configuration, hot-standby topology, remote domain connections, and the inventory of project/library files. All exposed via the `[?Server]` runtime object.

> **Companion skills:**
> - [`elipse-hotstandby-remote-domains`](../elipse-hotstandby-remote-domains/SKILL.md) — o lado **OPERACIONAL/CONFIG** do que esta skill monitora: como configurar Hot-Standby (abas Servidores/Hot-Standby do E3 Admin, perfis de pré-ativação, EnableSynchronization, ReportFailure) e Domínios Remotos (aliases, sintaxe `DOMINIO:CAMINHO`, timeouts, licenças, permissões). **Esta skill = monitorar via `[?Server]`; aquela = configurar e operar.**
> - [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) — `[?Server].Security` subtree (Users, Groups, AddToGroup, etc.). Shares the same `[?Server]` root.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — script auto-wrap rules, MsgBox limits, and `Application.Trace` for diagnostic output.
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — design-time API to *create* projects (complements this read-only runtime API).

---

## The `[?Server]` entry point

`[?Server]` is a **real runtime object** of type `ServerNode` exposed by the E3 Server (not a macro or placeholder). The brackets are **mandatory** because `?` is not a valid identifier character.

```vb
' Correct:
Application.GetObject(":[?Server]").ProductString

' Wrong - parse error:
Application.GetObject("?Server.ProductString")
```

### `ServerNode` root

| Member | Type | Description |
|--------|------|-------------|
| `ProductString` | String (read-only) | `"E3 5.5.157"` (product name + version + build) |
| `Count`, `Name`, `Parent`, `Item` | (standard) | inherited from base class |

Supports `For Each ... In` for child enumeration. Same convention applies to all descendants.

### Full subtree map

```
[?Server]                                      ServerNode
  ├── ProductString
  │
  ├── Clients                                  ClientNode
  │     ├── RemoteDomains                      RemoteDomainsNode  (INBOUND connections)
  │     │     └── [machine]                    RemoteDomainSessionNode
  │     ├── Viewers                            ViewersNode
  │     │     └── [machine]                    ViewerSessionNode
  │     └── Studios                            StudiosNode
  │           └── [machine]                    StudioSessionNode  (no ReadOnly!)
  │
  ├── Domain                                   DomainNode
  │     ├── Files                              AppFilesNode
  │     │     ├── Lib  → [name] → LibFileNode    (FileVersionMaj/Min, PathVolume)
  │     │     ├── Pkg  → [name] → PkgFileNode    (FileVersionMaj/Min, PathVolume)
  │     │     └── Prj  → [name] → PrjFileNode    (DocString, Enabled, Version, PathVolume)
  │     ├── Servers                            ServersNode
  │     │     ├── LocalServer                  LocalServerNode    (hot-standby pair)
  │     │     └── RemoteServer (if HotStandby) RemoteServerNode
  │     └── RemoteDomains                      RemoteDomainServerNode (OUTBOUND)
  │           └── [alias]                      RemoteDomainNode
  │
  ├── License                                  LicenseNode
  │     └── 9 to ~22 LicenseCounterNode children (always exist):
  │         ViewersControl, ViewersOnly, Studios, IoPoints, StorageTags,
  │         RemoteServers, RemoteClients, OpcServer, IoDrivers,
  │         IoDriversId<nnn> (on-demand), + 13 Power-specific
  │
  └── Security                                 (see elipse-security-users-groups skill)
```

> **⚠️ The two RemoteDomains:** `[?Server].Clients.RemoteDomains` (inbound — who's connecting to me) is DIFFERENT from `[?Server].Domain.RemoteDomains` (outbound — connections I make to other domains). Different types, different properties. **Always ask which one** when a user mentions "remote domains".

---

## `[?Server].Domain` — DomainNode

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Domain` | String | Friendly name of the Domain (the alias, not the file path) |
| `FullPath` | String | Full filesystem path of the `.dom` file (folder + extension) |
| `HotStandby` | Bool | `True` if hot-standby is enabled on this Domain |
| `State` | Long | Domain state enum (see below) |

#### `State` enum values

| Value | Constant | Meaning |
|-------|----------|---------|
| `-1` | Closed | No Domain loaded |
| `0` | Stopped | Loaded but not running |
| `1` | Standby | In standby (hot-standby secondary, waiting) |
| `2` | Running | Active execution |

> **Practical note:** in runtime contexts (Viewer/RemoteDomain accessing), `Domain.State = 2` is almost always the only state you'll observe, because Viewers/RemoteDomains only connect to **actively running** servers.

### Methods

> 🔴 **ANTES de usar `Refresh`/`Stop`:** exigem **E3 V6.1 Build 046+** — em builds antigos NÃO existem e falham silencioso. **`Stop` num Viewer somente leitura é RECUSADO com `Err.Number = &H8004F601`** ("Essa operação não pode ser feita no modo Viewer Only...") e o Domínio continua rodando (`State` = 2). Não é silencioso: quem esconde a recusa é o `On Error Resume Next` — cheque `Err.Number` logo depois da chamada (como no exemplo abaixo). Viewer R/O = `Bin32\E3Viewer.exe <servidor> /READONLY`; nele `Application.IsReadOnly` = -1 e a sessão em `[?Server].Clients.Viewers` tem `ReadOnly` = -1. Cheque a versão e o contexto antes de confiar no método. Ver tabela de Limitações no fim.

> 🔑 **`Err.Description` quando o script usa o retorno (a partir do 7.0.700).** Vale para todos os métodos do `[?Server]` (`Domain`, `Security.Users`, `Security.Groups`): numa falha, `x = obj.Metodo(...)` traz o mesmo `Err.Number` e o mesmo texto de `obj.Metodo ...`. **Do 6.5.47 ao 7.0.699**, a forma `x = ...` deixa o `Err.Description` **vazio** (o `Err.Number` vem certo): nesses builds, chame sem usar o retorno ou decida pelo `Err.Number`. Só têm texto a falta de permissão (`8004F601` no `Domain`, `8004F605` em usuários e grupos: "Essa operação não é permitida com o usuário '<login>'.") e o 1º usuário que não é admin E3 (`8004F415`). Os demais erros do `[?Server]` vêm só com o número. 🔴 `x = dom.Stop()` não é uma consulta: com permissão, **para o Domínio**.

| Method | What it does | Restrictions |
|--------|--------------|--------------|
| `Refresh` | Reload the Domain (picks up latest version of `.prj` files). Same as E3Admin menu or command line. | None documented |
| `Stop` | Stop the running Domain. Same as E3Admin command. | ❌ Refused in **Viewer R/O** (`Err` 8004F601, Domain keeps running). In normal Viewer or RemoteDomain context, checks user permission |

```vb
' Reload domain to pick up new project versions:
Application.GetObject(":[?Server].Domain").Refresh

' Stop the domain (requires permission — wrap with error handling):
On Error Resume Next
Application.GetObject(":[?Server].Domain").Stop
If Err.Number <> 0 Then
    MsgBox "Falha ao parar Dominio: " & Err.Description, vbCritical
End If
```

> **Implemented in:** E3 V6.1 Build 046 (Set/2022). Older versions don't expose these methods.

---

## `[?Server].Domain.Servers` — hot-standby pair

`ServersNode` container with **1 or 2** children:

- **`LocalServer`** (always present) — the server currently being accessed by the Viewer or RemoteDomain client.
- **`RemoteServer`** (only if `HotStandby = True`) — the paired secondary server.

### Properties shared by both `LocalServerNode` and `RemoteServerNode`

| Property | Type | Description |
|----------|------|-------------|
| `ServerName` | String | The alias defined in the Domain config |
| `NetworkAddress` | String | Network hostname (NOT the IP) |
| `Disabled` | Bool | `True` if the server is config-marked as disabled (under maintenance) |
| `State` | Long | Same enum as `Domain.State` (-1/0/1/2) — but reflects state at THIS server |
| `FailuresWeight` | Long | Total weight of active failures. `> 0` triggers `ACTFAIL` flag in the hot-standby log |
| `IsCandidate` | Bool | `True` if this server is ready to take over Domain execution |
| `IsIoActive` | Bool | `True` if this server has IOServers running. Drives the `NOSRVIO` flag |
| `IsPrioritySet` | Bool | `True` if execution priority was requested. Drives `REMNOPRI` flag |

> `LocalServer.Disabled` is practically always `False` (Viewer only connects to active servers).

### Properties ONLY on `RemoteServerNode`

| Property | Type | Description |
|----------|------|-------------|
| `DomainState` | Long | Same enum (-1/0/1/2). State of the *Domain* on the remote server. Normally equals `Domain.State` if both servers carry the same Domain |
| `Ping` | Bool | LocalServer is pinging RemoteServer successfully. Drives `REMPING` flag |
| `Online` | Bool | TCP connection with RemoteServer is healthy. Drives `REMONLINE` flag |
| `Connection` | String | Diagnostic message identical to the **Monitor window in E3Admin** |

### How this relates to the hot-standby log

The properties above are **raw, instantaneous states**. The actual hot-standby log processes them with **timing windows** — a flag only matters after the state persists for the configured failover time. Use these properties for instantaneous diagnostics, not for replicating the hot-standby switching algorithm.

| Property → log flag |
|---------------------|
| `FailuresWeight > 0` → `ACTFAIL` |
| `NOT IsIoActive` → `NOSRVIO` |
| `IsPrioritySet` → `REMNOPRI` |
| `RemoteServer.Ping` → `REMPING` |
| `RemoteServer.Online` → `REMONLINE` |

### Recipe — hot-standby dashboard tag values

```vb
Dim local, remote
Set local = Application.GetObject(":[?Server].Domain.Servers.LocalServer")

Application.GetObject("Dados.HSLocal_State").Value         = local.State
Application.GetObject("Dados.HSLocal_Candidate").Value     = local.IsCandidate
Application.GetObject("Dados.HSLocal_IoActive").Value      = local.IsIoActive
Application.GetObject("Dados.HSLocal_FailWeight").Value    = local.FailuresWeight

If Application.GetObject(":[?Server].Domain").HotStandby Then
    Set remote = Application.GetObject(":[?Server].Domain.Servers.RemoteServer")
    Application.GetObject("Dados.HSRemote_Online").Value   = remote.Online
    Application.GetObject("Dados.HSRemote_Ping").Value     = remote.Ping
    Application.GetObject("Dados.HSRemote_DomainState").Value = remote.DomainState
    Application.GetObject("Dados.HSRemote_Diagnostic").Value  = remote.Connection
End If
```

---

## `[?Server].Domain.Files` — project/library inventory

Top-level type: `AppFilesNode` (only standard properties). Contains 3 sub-collections:

### `Files.Lib` — libraries

`LibFilesNode` → `LibFileNode` children, one per `.lib` in the Domain.

| Property | Type | Description |
|----------|------|-------------|
| `FileVersionMaj` | Long | Major version of the file |
| `FileVersionMin` | Long | Minor version |
| `PathVolume` | String | Full filesystem path |

### `Files.Pkg` — library packages

`PkgFilesNode` → `PkgFileNode` children (same properties as LibFileNode).

### `Files.Prj` — projects

`PrjFilesNode` → `PrjFileNode` children.

| Property | Type | Description |
|----------|------|-------------|
| `DocString` | String | Description from the project metadata |
| `Enabled` | Bool | `True` if the project is enabled in the Domain |
| `FileVersionMaj` / `FileVersionMin` | Long | Versions |
| `PathVolume` | String | Full filesystem path |

### Recipe — list all projects

```vb
Dim prjs, p
Set prjs = Application.GetObject(":[?Server].Domain.Files.Prj")
Application.Trace "Projetos no Dominio: " & prjs.Count

For Each p In prjs
    Application.Trace p.Name & " | v" & p.FileVersionMaj & "." & p.FileVersionMin & _
                     " | Enabled=" & p.Enabled & " | " & p.PathVolume
Next
```

---

## `[?Server].Domain.RemoteDomains` — OUTBOUND connections

These are remote domains **this server connects to**. Type: `RemoteDomainServerNode` (only standard properties) containing `RemoteDomainNode` children, one per remote domain configured in the Domain.

### `RemoteDomainNode` properties

| Property | Type | Description |
|----------|------|-------------|
| `Connected` | Bool | `True` if connected to either primary or backup server right now |
| `ActiveServer` | String | Name of the server currently serving the connection (empty if disconnected) |
| `DomainFile` | String | The `.dom` file configured for this remote domain (as in E3Admin) |
| `ServerAddress` | String | Primary server address (as in E3Admin) |
| `BackupAddress` | String | Backup server address (empty if disabled) |
| `LastError` | String | Diagnostic message about the **primary** connection failure. **Empty when connected** |
| `LastErrorBackup` | String | Diagnostic message about the **backup** connection failure. **Empty when connected** |

> **Important behavior:** when a connection is established (primary OR backup), the system **stops trying** the other server, and **both** `LastError` and `LastErrorBackup` go empty. To diagnose retry failures, look at `LastError` only when `Connected = False`.

### Naming convention

The child name = the alias as configured in the Domain. If the alias conflicts with `Count`, `Name`, or `Parent`, it's auto-incremented as `(1)`, `(2)`, etc.

### Recipe — alarm when a remote domain disconnects

```vb
Dim drs, dr, falhas
falhas = ""
Set drs = Application.GetObject(":[?Server].Domain.RemoteDomains")
For Each dr In drs
    If Not dr.Connected Then
        falhas = falhas & dr.Name & ": " & dr.LastError & vbCrLf
    End If
Next
If Len(falhas) > 0 Then
    Application.GetObject("Dados.AlarmeDRs").Value = True
    Application.GetObject("Dados.DiagnosticoDRs").Value = falhas
End If
```

---

## `[?Server].Clients` — INBOUND connections

These are clients connected **to** this server. Different from `Domain.RemoteDomains` (outbound).

> **Naming note:** the `Clients` root interface is `IClientsNode` (helpstring "ClientsNode"), confirmado via typelib — the shorthand `ClientNode` used in the maps here is informal.

```
[?Server].Clients                    ClientNode
  ├── RemoteDomains   → [machine] → RemoteDomainSessionNode   (incoming RD client)
  ├── Viewers         → [machine] → ViewerSessionNode
  └── Studios         → [machine] → StudioSessionNode
```

The three subcollections (`RemoteDomainsNode`, `ViewersNode`, `StudiosNode`) only have standard properties (`Count`, `Name`, `Parent`, `Item`, + `For Each`).

### Session properties (shared)

Each session — `ViewerSessionNode`, `StudioSessionNode`, `RemoteDomainSessionNode` — exposes:

| Property | Type | Description |
|----------|------|-------------|
| `Machine` | String | Client machine name (usually equals `Name`, but `Name` may have collision suffixes — `Machine` is authoritative) |
| `Address` | String | Client IPv4 (`"nnn.ooo.ppp.qqq"`) — useful to disambiguate same-name machines on different networks |
| `User` | String | Logged-in user's login (empty if anonymous) |
| `Version` | String | Client product version (e.g., `"5.5.157"`) |
| `StartTime` | Date | When the connection was established |
| `ReadOnly` | Bool | `True` if client is in R/O mode (no commands or writes). **Does NOT exist on `StudioSessionNode`** — only on Viewer and RemoteDomain sessions |

### Naming convention (sessions)

- Default name = machine name (e.g., `Machine.Viewers.[PC-OPERADOR-01]`)
- If two machines share a name OR a machine name conflicts with `Count`/`Name`/`Parent`, the second gets `(1)` appended, third `(2)`, etc.
- For deterministic links, you need to know machine names ahead of time. For dynamic discovery, use `For Each` or `Count`/`Item`.

### Recipe — dashboard of connected viewers

```vb
Dim viewers, v, lista
Set viewers = Application.GetObject(":[?Server].Clients.Viewers")
lista = "Viewers conectados (" & viewers.Count & "):" & vbCrLf
For Each v In viewers
    lista = lista & "  " & v.Machine & " (" & v.Address & ")"
    lista = lista & " - " & v.User & " - v" & v.Version
    lista = lista & " - desde " & FormatDateTime(v.StartTime) & vbCrLf
Next
Application.GetObject("Dados.RelatorioViewers").Value = lista
```

### Recipe — find a specific viewer by machine name

```vb
Dim v, e
On Error Resume Next
Set v = Nothing                  ' falhando o GetObject, v fica Nothing (e nao Empty, onde o Is Nothing da erro)
Set v = Application.GetObject(":[?Server].Clients.Viewers.[PC-OPERADOR-01]")
e = Err.Number : Err.Clear
On Error GoTo 0
If e = 0 And Not (v Is Nothing) Then
    MsgBox "Operador 01 conectado desde " & v.StartTime & " com user " & v.User
End If
```

---

## `[?Server].License` — license info

`LicenseNode` exposes the same info shown in **E3Admin → Licenças window** — but accessible via script and **including counters that show 0** (the window hides those).

### `LicenseNode` properties

| Property | Type | Description |
|----------|------|-------------|
| `ID` | String | Unique device ID (hardkey/softkey). Empty when in Demo mode |
| `IsDemo` | Bool | `True` if no valid license was found (running in Demo mode) |
| `MaxRuntime` | Long | Maximum domain execution time in **minutes** |
| `ExpireDate` | Date | License expiration date. **`0.0` (= 30/12/1899) if no expiration** — check explicitly |
| `DeviceType` | Long | `0`=not found, `1`=HASP, `2`=TimeHasp, `3`=Softkey |
| `VersionRange` | String | Allowed version ranges (e.g., `"4.7, 4.8-4.9, 5.0"`) |
| `DbAvailable` | Bool | Database features allowed |
| `ReportsAvailable` | Bool | Report features allowed |
| `OpcClientAvailable` | Bool | OPC DA client allowed |
| `UaClientAvailable` | Bool | OPC UA client allowed |
| `TrendAnalysisAvailable` | Bool | TrendAnalysis feature allowed (5th feature flag — confirmado via typelib) |
| `ErrorMessage` | String | License error message — empty when the license is valid (confirmado via typelib) |

### `LicenseCounterNode` children — feature counters

Each counter exposes:

| Property | Type | Description |
|----------|------|-------------|
| `Limit` | Long | Maximum allowed. **`-1` if unlimited** |
| `Used` | Long | Currently consumed |
| `IsUnlimited` | Bool | If `True`, ignore `Limit` (use `IsUnlimited` as the source of truth) |

### Always-present counters (E3 + Power)

| Counter | What it counts |
|---------|----------------|
| `ViewersControl` | Power Viewer (with control) licenses |
| `ViewersOnly` | Power Viewer Only licenses |
| `Studios` | Power Studio licenses |
| `IoPoints` | I/O point licenses |
| `StorageTags` | Storage tag licenses |
| `RemoteServers` | Remote-server licenses |
| `RemoteClients` | Remote-client licenses |
| `OpcServer` | OPC DA Server licenses |
| `IoDrivers` | Generic driver licenses (unlimited when no specific IDs are licensed) |

> 🔴 **A free `ViewersControl`/`ViewersOnly` license does NOT mean a Viewer can connect.** There is a *second*,
> independent gate: the **Viewer Group** limit stored in the domain (E3Admin → domain configuration → *Groups of
> Viewers*), which caps simultaneous Viewer licenses **per source-address group**. When it's hit, the client gets
> `RequestLicense` → *connection closed* while these counters still show licenses available. So "spare license but
> the Viewer won't connect" is a domain-configuration symptom, not a licensing one.
> - **Changed in E3 v7.0.586:** a **NEW** domain (`CreateDomain`) is now born with the **`Local`**
>   group (`127.0.0.1`) **unlimited** — `MaxViewerFull = MaxViewerOnly = -1`, i.e. *"Limit simultaneous license
>   usage"* **unchecked**. Before that build the default was `1`, so only ~1 local Viewer connected. The `Padrão`
>   group is unchanged, and **existing domains are NOT migrated** (the setting lives in the `.dom`), so an old
>   fixture keeps whatever was saved.
> - **Not scriptable:** the group limit is not exposed by `Application` (design-time) nor by `[?Server]` — writing
>   it is GUI-only, and applying it requires restarting the domain (`Using new ViewerGroups config` in the log).
>   **Reading it headless IS possible**: it lives in the `.dom` OLE stream `Config\ViewerGroups` as a property bag
>   (`MaxViewerFull` / `MaxViewerOnly` per group; `-1` = unlimited).

### On-demand counters

`IoDriversId<nnn>` — created only if there's a license for a specific driver ID `nnn` (1–65535). If your license is "unlimited drivers", you'll see only `IoDrivers` with `IsUnlimited = True`. If your license is for "Modbus ID 1 + DNP3 ID 2", you'll see `IoDriversId1` and `IoDriversId2`.

### Power-only counters

Only created when the Elipse Power product is licensed:

| Counter | What it counts |
|---------|----------------|
| `PowerSubstations` | Substations |
| `PowerFeeders` | Feeders |
| `PowerMeasurements` | Measurements |
| `WindTurbines` | Wind turbines |
| `PowerPvArrays` | PV arrays (photovoltaic) |
| `PowerInverters` | Inverters |
| `PowerFlowInputs` | Power-flow inputs |
| `LoadShedBrakers` | Load-shedding breakers |
| `PowerLoads` | Modeled loads |
| `PwrViewGeneratorLoads` | Loads for schematic-view generation |
| `StateEstimatorLoads` | State estimator loads |
| `DistLoadModellingLoads` | Distribution loads |
| `SelfHealingBreakers` | Self-healing breakers/reclosers |

### Recipe — license-usage dashboard with thresholds

```vb
' Calcula % de uso de cada licenca e alerta os que estao perto do limite

Dim counters, c, percent, alerta
alerta = ""
Set counters = Application.GetObject(":[?Server].License")

Dim isCounter, ul, lim, usados
For Each c In counters
    ' Pula os filhos que nao sao LicenseCounterNode (ID, IsDemo, etc. - props nao iteraveis).
    ' OERN SO na sondagem: o VBScript NAO faz curto-circuito no And, e sob OERN um If cuja
    ' condicao da erro ENTRA no Then -- um "If isCounter And c.Limit > 0" poria no alerta
    ' nos que nem sao contador. Por isso: ler tudo em variaveis e decidir com Ifs aninhados.
    On Error Resume Next
    ul = c.IsUnlimited              ' so existe em LicenseCounterNode
    lim = c.Limit
    usados = c.Used
    isCounter = (Err.Number = 0)
    Err.Clear
    On Error GoTo 0

    If isCounter Then
        If Not ul And lim > 0 Then
            percent = (usados * 100) / lim
            If percent > 80 Then
                alerta = alerta & c.Name & ": " & usados & "/" & lim & _
                         " (" & Int(percent) & "%)" & vbCrLf
            End If
        End If
    End If
Next

If Len(alerta) > 0 Then
    Application.GetObject("Dados.AlarmeLicenca").Value = True
    Application.GetObject("Dados.DiagnosticoLicenca").Value = alerta
End If
```

### Recipe — show license info in a Display

```vb
' Em OnPreShow da Tela de "Sobre":
Dim lic : Set lic = Application.GetObject(":[?Server].License")

Screen.Item("LblID").Caption       = "ID: " & lic.ID
Screen.Item("LblDemo").Caption     = "Modo Demo: " & lic.IsDemo
Screen.Item("LblType").Caption     = "Tipo: " & Array("nao encontrado","HASP","TimeHasp","Softkey")(lic.DeviceType)
Screen.Item("LblVersion").Caption  = "Versoes: " & lic.VersionRange

If lic.ExpireDate = 0.0 Then
    Screen.Item("LblExpira").Caption = "Sem expiracao"
Else
    Screen.Item("LblExpira").Caption = "Expira: " & FormatDateTime(lic.ExpireDate)
End If
```

### Recipe — alarm 30 days before expiration

```vb
Dim lic, diasRestantes
Set lic = Application.GetObject(":[?Server].License")

If lic.ExpireDate > 0.0 Then    ' 0.0 = sem expiracao (1899)
    diasRestantes = DateDiff("d", Now(), lic.ExpireDate)
    If diasRestantes <= 30 And diasRestantes > 0 Then
        Application.GetObject("Dados.AlertaExpiracao").Value = True
        Application.GetObject("Dados.DiasParaExpirar").Value = diasRestantes
    End If
End If
```

---

## Discovery — list children of any node

Since each node supports `For Each`, you can introspect the tree dynamically:

```vb
' Lista tudo dentro de [?Server]:
Dim child
For Each child In Application.GetObject(":[?Server]")
    Application.Trace child.Name
Next

' Lista contadores de licenca disponiveis (depende do produto E3 vs Power):
Dim lim, eLim
For Each child In Application.GetObject(":[?Server].License")
    On Error Resume Next
    lim = child.Limit             ' so LicenseCounterNode tem .Limit
    eLim = Err.Number
    Err.Clear
    On Error GoTo 0               ' a partir daqui, erro estoura (nao vira no-op calado)
    If eLim = 0 Then
        Application.Trace child.Name & ": " & child.Used & "/" & lim
    End If
Next
```

---

## Cross-domain queries

You can address another connected remote domain by prefixing the path:

```vb
' Local:
Application.GetObject(":[?Server].License.ID")

' Remote domain "USINA1":
Application.GetObject("USINA1:[?Server].License.ID")
```

This works because `[?Server]` is resolved by the **target server**, not the local one. Same for any property under it.

---

## Limitations and gotchas

| Gotcha | Workaround |
|--------|------------|
| `[?Server].Domain.State` is almost always `2` in runtime contexts | Don't expect to see transitions in a connected Viewer |
| `LocalServer.Disabled` is practically always `False` | Same reason |
| `ExpireDate = 0.0` (= 30/12/1899) means "no expiration" | Always check `If lic.ExpireDate > 0.0` before calculating days remaining |
| `LastError` / `LastErrorBackup` go empty when connected | Only use when `Connected = False` |
| `Domain.Refresh()` and `.Stop()` require E3 V6.1 Build 046+ | Wrap with `On Error Resume Next` for older versions |
| `Domain.Stop()` in Viewer R/O fails with `Err` 8004F601 ("modo Viewer Only"); the Domain keeps running. It only looks silent under `On Error Resume Next` | Check `Err.Number` right after the call; test `Application.IsReadOnly` (-1 = R/O) before offering the command |
| `StudioSessionNode` has NO `ReadOnly` property | Handle separately when iterating `Clients.Studios` |
| Sessions with same machine name → auto-suffix `(1)` | Use `Machine` (authoritative) instead of `Name` for filtering |

---

## When to use this skill vs others

| Need | Skill |
|------|-------|
| **Inspect runtime server state** (this skill) | `elipse-server-runtime-info` |
| Create/manage users and groups | [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) |
| Create projects from scratch (`.prj`, screens, tags) | [`elipse-project-installer`](../elipse-project-installer/SKILL.md) |
| Bulk-import objects via CSV | [`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md) |
| Inject scripts into events programmatically | [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) |
| Configure Viewer caption / initial screen / navigation | [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) |

---

## Confirmação

| Topic | Confirmed | E3 version |
|-------|-----------|------------|
| `Domain.Refresh` / `Domain.Stop` | E3 V6.1 Build 046 | Set/2022 |
| `Err.Description` com o retorno usado (`x = obj.Metodo(...)`) | E3 7.0.702 (vale a partir do 7.0.700) | Dez/2026 |
| `Clients` (inbound sessions) | E3 v5.5 Build 179 | Aug/2020 |
| `License` + counters | V 5.5 Build 166 | Aug/2020 |
| `Domain.RemoteDomains` (outbound) | E3 v5.5 Build 179 | Aug/2020 |
