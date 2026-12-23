---
name: elipse-io-drivers
description: >
  E3/Power IO drivers — IODriver (DLL), OPCDriver (OPC DA), UaDriver (cliente
  UA; servidor: elipse-ua-server). **AdviseType (≥7.0.644): Domínio novo nasce -1
  atDefault (segue DefaultAdviseType do driver); antigo nasce 1.**
  **WriteEx: Timestamp ANTES de Quality; assinatura MUDA por tipo de tag.**
  OnTagRead/Write só com EnableDriverEvent=True. **Deadband:
  DESLIGUE em tags de evento/SOE.** DisableIOServerPool tira driver do Pool. **Criar por script EXIGE Domínio carregado**
  (CreateFile + AddObject 3 args; gate IsObject NÃO VarType); def XControl/XObject
  NÃO via CreateFile. **Físico via `ExtraConfig`** (clonar; vetor COMPLETO ~80 chaves, mínimo dá `Driver start failed!`). Triggers: "IODriver", "IOTag", "OPCDriver", "UaDriver", "Modbus",
  "ExtraConfig", "OPC UA", "EndPointURL2", "SwitchServers",
  "redundancia UA", "ParamItem", "AdviseType", "DefaultAdviseType",
  "ExposeToOpc", "DisableIOServerPool", "EnableDeadband", "EnableDriverEvent",
  "RefreshUaNodeIds", "driver x86 E3IoServer x64", "Driver start failed".
---

# Elipse E3 / Power — IO Drivers (IODriver, OPCDriver, UaDriver)

Complete reference for the 3 communication driver families in Elipse E3/Power: generic IO drivers (DLL-based), OPC DA, and OPC UA. Covers configuration, tag addressing, scaling, write modes, error handling, server pooling, and programmatic creation.

> **Companion skills:**
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — `Application.CreateFile` for driver creation; broader installer pattern.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — script structure for `OnCommErrorEx`, `OnRead`, etc.
> - [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md) — `[?Server].License.IoDrivers`/`IoDriversId<n>` counters; `[?Server].Domain.Servers` for IOServer status.
> - [`elipse-ua-server`](../elipse-ua-server/SKILL.md) — **lado OPOSTO**: servidor OPC UA do E3 que EXPÕE tags para clientes externos (diferente do UaDriver aqui, que CONSOME tags de servidores externos). Cross-link bidirecional.
>
> 🟢 **Esta skill é a camada de INTEGRAÇÃO no E3** (criar/instanciar, `AdviseType`, `WriteEx`, `ExtraConfig` apply, bitness, Pool) **+ os gotchas por protocolo** (ver §"Gotchas de integração por driver" abaixo — Modbus/MProt/S7CommPlus/IEC 61850). *(**OPC UA (`UaDriver`) e OPC DA (`OPCDriver`) NÃO são drivers de catálogo — são objetos INTERNOS do E3; o OPC UA aprofundado fica em [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md).**)*

---

## The 3 driver families

| Family | `ClassName` for `CreateFile` | When to use |
|--------|------------------------------|-------------|
| **IODriver** (generic) | `IODrv.IODriver` | Proprietary protocols (Modbus, DNP3, S7, Profibus, …) — DLL-based |
| **OPCDriver** (OPC DA classic) | `IODrv.OPCDriver` | Legacy OPC DA servers via DCOM (Windows-only) |
| **UaDriver** (OPC UA modern) | `IODrv.UaDriver` | Modern, multi-platform, encrypted/authenticated |

---

## Hierarchy diagrams

### `IODriver` (generic)

```
IODriver                              DriverName, DriverLocation, P1..P4, Param*
  ├── IOFolder                        ParamDevice (organizer)
  ├── IOTag                           N1..N4, ParamItem, scaling, Bit access
  └── IOBlock                         B1..B4, Size
        └── IOBlockElement            Index, Bit00..Bit31, individual scaling
```

### `OPCDriver` (OPC DA)

```
OPCDriver                             ServerId, ServerName, ServerMachine, ServerMachine2,
  │                                   ActiveServer, ServerStatus, Reconnect/Connection/CallTimeout
  └── OPCGroup                        Scan, DeadBand, Enable, Refresh(Source)
        ├── OPCFolder                 organizer of OPCTags (child of OPCGroup, NOT of OPCDriver)
        ├── OPCTag                    ItemID, Write(), WriteEx(Value, SyncWrite)
        └── OPCTagBlock
              └── OPCElementBlock     Index
```

### `UaDriver` (OPC UA)

```
UaDriver                              EndPointURL, SecurityMode, SecurityPolicy,
  └── UaSubscription                  UserName, Password, timeouts
        ├── UaFolder                  Scan, Enable
        ├── UaTag                     ItemID, DataType, SyncWrite
        └── UaTagBlock
              └── UaElementBlock
```

---

## IOTag addressing — `N1..N4` (and `B1..B4` for blocks, `P1..P4` for driver)

The semantics of these parameters are **defined per driver** (see each driver's manual). For Modbus (canonical example):

| Param | Modbus meaning |
|-------|----------------|
| `N1` | Slave ID (PLC address) |
| `N2` | Operation number from the driver's "Operations" tab (`ModiconModbus.ConfigFile`), NOT the Modbus function code. Default table: 1=word, 2=dword, 3=int16, 4=int32, 5=float (all FC3/FC16), 6=bit/coil (FC1/FC15), 7=bit/discrete input (FC2, read-only) |
| `N3` | Additional parameter (typically 0) |
| `N4` | Register address (offset) |

> 📖 Tabelas N1-N4 **completas e validadas** por protocolo: **Modbus** → §"Gotchas de integração por driver" (Modbus) (N2 = código de Operação, 7 operações padrão); **Siemens S7/MProt** → §"Gotchas de integração por driver" (MProt) (N2 = Tipo×100 + Área, ex. REAL em DB = `709`).

**Example (Modbus, reading registers 1-8 of slave 1):**
```
N1=1, N2=1, N3=0, N4=1     →  Tag "Temperatura_T1"
N1=1, N2=1, N3=0, N4=2     →  Tag "Temperatura_T2"
...
```

### `ParamDevice` and `ParamItem` — string addressing (modern)

For drivers built with **IOKit 1.09+**, an alternative string-based addressing is available:

- **`IODriver.ParamDevice`** (String): the device address. **Inherited** by child tags (override possible).
- **`IOTag.ParamDevice` / `IOBlock.ParamDevice`** (String): inherits from driver; can override.
- **`IOTag.ParamItem` / `IOBlock.ParamItem`** (String): identifies the **specific data point** within the device.

**Behavior is auto-detected:**
- If both `ParamDevice` and `ParamItem` are empty → driver receives **only** `Nx`/`Bx` (legacy mode).
- If either is set → driver receives **both** (String + Nx/Bx) — driver chooses what to use.

`IOFolder.ParamDevice` exists to set a default `ParamDevice` for all tags inside a folder.

---

## Scaling — automatic linear conversion

When `EnableScaling = True` on the tag, the Elipse applies linear scaling automatically:

```
Value = (RawValue - DeviceLow) × (EUHigh - EULow) / (DeviceHigh - DeviceLow) + EULow
```

| Property | Meaning |
|----------|---------|
| `RawValue` | Raw value from device (e.g., 0..65535 from a 16-bit ADC) |
| `Value` | Scaled value in engineering units |
| `DeviceLow` / `DeviceHigh` | Device-side range (e.g., 0 / 65535) |
| `EULow` / `EUHigh` | Engineering-unit range (e.g., 0 / 100) |
| `EU` (String) | Unit name (e.g., `"°C"`, `"%"`, `"bar"`) |

**Example — Modbus register simulating temperature 20-200°C:**
```
DeviceLow=0, DeviceHigh=65535, EULow=20, EUHigh=200, EU="°C"
```
`RawValue=32767` → `Value≈110°C`.

### `PercentDeadband` — deadband filtering (confirmado via typelib)

`IOTag.PercentDeadband` (Double) is the deadband expressed as a **percentage of the device range** (`DeviceHigh - DeviceLow`). A new read only updates the tag if the value changed by more than this percentage. Tied to `EnableDeadband` — it only takes effect when `EnableDeadband = True`. Set `EnableDeadband = False` (or `PercentDeadband = 0`) on event-reported tags so no close values are filtered out (see "Event-reported tags" / gotchas).

---

## `AdviseType` enum — when does the tag actually update?

| Value | Constant | Behavior |
|-------|----------|----------|
| `-1` | `atDefault` | **(≥7.0.644)** A tag segue o `DefaultAdviseType` do driver que a contém. Só existe na **tag**: o driver recusa `-1` (`E_INVALIDARG`, erro 5 no script) e o combo do driver nem oferece o valor |
| `0` | `atAlwaysInAdvise` | Tag is always kept updated, provided `AllowRead=True` (OPC also requires `OPCGroup.Enable=True`) |
| `1` | `atAdviseWhenLinked` | Tag only updates when ALSO linked to an active object (a Display on an open Screen, an enabled Alarm, a Historian, etc.) |

> 🔑 **Nomes renomeados na 7.0 (7.0.644):** antes as constantes eram `AlwaysInAdvise` / `AdviseWhenLinked`. Toda tag passa a exibir `atAlwaysInAdvise` / `atAdviseWhenLinked`, inclusive na saída de XQuery/InfoNode — consulta salva que filtre pelo texto antigo deixa de casar. É intencional. Os **valores numéricos** não mudaram, então `tag.AdviseType = 0` continua valendo.

### Com que valor a tag NASCE — depende do Domínio (≥7.0.644)

| Domínio | Tag nova nasce em | Efeito |
|---|---|---|
| **Novo** (criado no 7.0.644+; tem a opção `DomainIOTagsAdviseFromDriver` ligada) | `-1 atDefault` | Com o driver no padrão (`DefaultAdviseType = 0`), a tag fica **sempre em scan**, sem configurar tag a tag |
| **Antigo** (sem a chave `DomainIOTagsAdviseFromDriver`) | `1 atAdviseWhenLinked` | Exatamente como antes — inclusive tags e drivers criados por `AddObject` em runtime |

- Vale para as **6 classes** com `AdviseType`: `IOTag`, `IOBlock`, `OPCTag`, `OPCTagBlock`, `UaTag`, `UaTagBlock`. O valor de nascimento só se aplica a objeto **novo**; objeto carregado do disco mantém o que tinha.
- **`DefaultAdviseType`** existe nos **três** drivers (`IODriver`, `OPCDriver`, `UaDriver`), padrão `0 atAlwaysInAdvise`, aceita só `0`/`1`. Mudá-lo **em runtime** reavalia **em lote** o scan só das tags descendentes em `-1`; as que têm valor próprio não são tocadas.
- A opção do Domínio fica em **E3Admin › Opções do Domínio › Compatibilidade** ("Novas tags seguem o AdviseType do driver") — **GUI-only**. Ligá-la num Domínio antigo o migra (tags novas passam a nascer `-1`); desligá-la num novo volta a `1`.
- Motivação: com tags em `-1` e driver em `0`, criar ou desfazer link **não** liga/desliga scan no servidor — é o que acelera Domínios Remotos com muitos links.

`AdviseWhenLinked` (=1) saves comm bandwidth — tags only poll when something actually displays them. Use `AlwaysInAdvise` (=0) quando a tag precisa atualizar mesmo sem estar linkada (ex.: lida só por script/redundância). Em app nova (Domínio novo), isso já é o efeito do padrão; para voltar ao comportamento antigo num driver inteiro, `drv.DefaultAdviseType = 1`.

> 🔴 **OPC DA — até o 7.0.643, faça mudanças de advise com o servidor CONECTADO.** Nesses builds (desde o E3 4.6.46), qualquer mudança de advise feita com o servidor OPC DA **desconectado** — `AdviseType` da tag (0↔1, -1↔valor), `DefaultAdviseType` do driver, `OPCTagBlock`, criar/remover link de tag em `AdviseWhenLinked` — **se perde na reconexão**: os itens voltam ao último estado enviado antes da queda. Se a mudança foi feita com o servidor fora, refaça-a com ele conectado. A partir do 7.0.644 a mudança vale também com o servidor fora. No OPC UA a mudança **por tag** sempre valeu; o lote do `DefaultAdviseType` com o servidor UA fora segue a mesma regra (até o 7.0.643, refaça com o servidor no ar).
> **OPC UA, falha da chamada de advise com a sessão no ar (a partir do 7.0.657, o pedido não se perde):** se o servidor recusa ou não responde a mudança de advise (resposta *Bad*, ServiceFault ou timeout), o pedido **continua valendo**. Isso vale para a tag e para o `Enable` da **`UaSubscription`**. O driver reenvia o pendente em 10 s, dobrando até 5 min, e volta a 10 s quando nada fica pendente. Um timeout de advise encerra a sessão, e a reconexão recria tudo no estado pedido. 🔴 **Até o 7.0.656, repita a chamada:** nesses builds o pedido não é refeito sozinho, nem na reconexão — o `Enable` passa a ler `False` com a assinatura **ainda atualizando**. **Regra nesses builds:** para a assinatura, repita o comando depois que o servidor voltar a responder; para as tags, desative e ative o driver (força o reenvio do advise de todos os itens).
> A **escrita** (`WriteEx` síncrono ou assíncrono) com o servidor OPC DA fora continua devolvendo `False` e **não é adiada** para a reconexão — igual antes e depois da correção.

---

## Bit access — `Bit00`..`Bit31`

Both `IOTag` and `IOBlockElement` expose individual bits as properties. Use `UseBitFields = True` to enable bit-level access.

```vb
If Application.GetObject("Driver1.Estado_B1").Bit00 Then
    ' bit 0 = 1
End If
```

---

## `IODriver`-level properties (confirmado via typelib)

Beyond `DriverName`/`DriverLocation`/`P1..P4`/`Param*`, the `IODriver` exposes:

| Property | Type | Meaning |
|----------|------|---------|
| `ReadRetries` / `WriteRetries` | Long | Number of retries for read / write operations before reporting a comm error |
| `EnableReadGrouping` | Bool | Automatic **read optimization** (superblocks) — groups adjacent tags into a single device read. Requires driver support (e.g., Modbus — see §"Gotchas de integração por driver" (Modbus)) |
| `AsyncBatchSize` | Long | Max async operations grouped into one batch. **`-1`** = use domain configuration, **`0`** = disable batching |
| `AsyncBatchFlushTimeMs` | Long | Max time (ms) to wait before flushing a batch of async operations. **`-1`** = use domain configuration |
| `WriteNullAsEmpty` | Bool | Convert `Null` values to `Empty` when writing |
| `ShareMaximum` | Long | Max number of drivers per share (used with `ShareServer`). **`0`** = unlimited |

> 🔎 **Diagnóstico da escrita em lote (a partir do 7.0.658):** escrita só passa pelo lote (`AsyncBatch`) com
> `WriteSyncMode = 2`; o default é síncrono. Lote preso no E3IoServer gera `W00453` (*Reentrant FlushAsyncOps*), os
> frames `FlushAsyncOps` trazem `[IODriver(nome;PID)]` e a estatística do E3IoServer ganha a seção
> `AsyncBatch: batches= ops= lastAgeMs=` (só para driver com lote). Para ler os avisos (`W00452`, `W00453`,
> `W00554`, `W00555`), exporte o log com `eeLogExport -s <arquivo.etl> -d <pasta> -qn`.

### `DriverLocation` relativo — app que muda de pasta continua achando a DLL (desde o E3 4.0)

- `DriverLocation` aceita **caminho relativo**, por exemplo só `Modbus.dll` ou `drivers\Modbus.dll`. Ele resolve a partir
  da **pasta do `.dom`**. Sem Domínio carregado, resolve a partir da pasta do `.prj`/`.lib` que contém o driver (a
  ajuda da propriedade diz "relative to the project", mas a base é a pasta do Domínio).
- O IOServer **sempre recebe o caminho completo**, e muda o diretório corrente para a pasta da DLL. Os arquivos de
  configuração do driver ficam relativos à DLL, não ao Domínio.
- 🔴 **Atribuição por script NÃO converte:** `drv.DriverLocation = "C:\App\Modbus.dll"` grava o absoluto como veio. Só a
  janela "procurar DLL" do Studio (menu de contexto ou botão "..." da lista de propriedades) troca para relativo
  sozinha, e só quando a DLL está na pasta do Domínio ou numa subpasta. Em script, **escreva já o relativo**.
- 🟢 **Prefira relativo** em todo `Setup`/`/runscript` que cria driver e em app que será copiada ou distribuída, com a
  DLL ao lado do `.dom`. Assim a pasta inteira roda em qualquer lugar sem reapontar driver por driver. Um caminho
  absoluto que deixou de existir dá, no Gerenciador de Drivers do E3Admin, "Erro ao carregar o driver (A DLL não foi
  encontrada, código de erro 8007007E)" em todos os drivers. Validado no 7.0.676: 8 drivers com `DriverLocation`
  só com o nome da DLL, e a DLL ao lado do `.dom`, carregaram normalmente.

### `ExtraConfig` — ler/escrever a config "Configuração..." do driver por SCRIPT (E3 4.8+)

Propriedade **VARIANT escondida e NÃO documentada** (não aparece no AppBrowser nem na Lista de Propriedades) que expõe a configuração **"Extra"** do driver — o conteúdo do diálogo **botão-direito no Driver → "Configuração..."** (protocolo/porta/parâmetros físicos). É a **via scriptável daquela config** (que, por propriedade nomeada, é GUI-only).

- **Conteúdo é ESPECÍFICO DE CADA DRIVER** (cada protocolo tem suas variáveis), mas **NÃO necessariamente opaco**: no Modbus é um **`VT_ARRAY|VT_VARIANT` (`VarType=8204`, ~161 elem) = pares chave/valor LEGÍVEIS** (header `"Generic Config Data v1.00"`, depois `"IO.Ethernet.MainIP"`,`"192.168.0.10"`, `"IO.Ethernet.MainPort"`,`20506`, `"IO.Ethernet.Transport"`,`"TCP"`, `"ModiconModbus.ModbusMode"`,`2`, … + `"ModiconModbus.ConfigFile"`=bloco `[Functions]` com as Operações). Num driver SEM DLL de protocolo carregada é **`Empty`** (Power 7.0.551: `IODrv.IODriver` recém-criado → `ExtraConfig`=`Empty`; **`DriverLocation`** é o caminho da DLL do protocolo).
- **Leitura:** `v = drv.ExtraConfig`. **Escrita:** `drv.ExtraConfig = v` — **só vale em DESIGN-TIME** (contexto de configuração: Studio / `CustomConfig` / `/runscript`+`CreateDomain`). ⚠️ Não há bloqueio: em runtime a escrita também devolve sucesso, mas o efeito não é garantido — configure em design-time. ⚠️ **`put` SEMPRE retorna sucesso — NÃO dá erro mesmo se o driver não aplicar** → confirme RELENDO e/ou olhando o diálogo "Configuração...". **Persiste com `drv.Save()`** (+ `SaveAll`) — validado: set → `Save` → `CloseDomain` → `OpenDomain`, o valor sobreviveu.
- **Padrão de uso — CLONE VALIDADO:** ler `ExtraConfig` de um driver JÁ configurado e escrevê-lo em outro driver igual = **transfere a config física inteira por script**. Verificado 7.0.551: clonado de um Modbus configurado p/ `192.168.0.10:20506` → reabrindo o destino, `MainIP=192.168.0.10`/`MainPort=20506`/`ModbusMode=2`/`slave=1`/`from 0` **persistiram**. Faça num **ÚNICO `/runscript`** (o VARIANT sobrevive na memória entre `CloseDomain`/`CreateDomain`): `OpenDomain fonte` → `cfg=drv.ExtraConfig` → `CloseDomain 0` → `CreateDomain novo`+cria driver → `drvNovo.ExtraConfig=cfg` → `SaveAll`. Requer a MESMA DLL no destino (o formato pertence ao driver).
- 🔴 **Refina o "config física = GUI-only/Path C":** com `ExtraConfig` dá p/ **SETAR o físico por script** — por **CLONE** (bloco inteiro) **ou editando campo a campo por CHAVE** (ache `"IO.Ethernet.MainIP"` no array e troque o elemento `i+1`; é key/value, não opaco). O `WriteEx(-1,0,0,3)` é que **não** aplica em design-time — `ExtraConfig` é a via que FUNCIONA. Limite real: sem uma fonte p/ clonar, montar o array de ~161 pares do zero é trabalhoso (mas possível, já que é legível). Ver §"Gotchas de integração por driver" (Modbus).
- ⚠️ **Tamanho de UMA propriedade de configuração:** **até o 7.0.625**, mantenha cada propriedade abaixo de ~1,5 milhão de caracteres (Studio x86 e E3IoServer; Studio x64 ~3 milhões; E3Run 8 milhões) — vale **ao gravar e ao abrir** o projeto; para mais que isso, quebre em várias propriedades pequenas (40 × 200 mil passa) — o limite é por propriedade, não pelo total. **≥ 7.0.626** propriedades de 1 mil a 8 milhões de caracteres gravam e relêem idênticas (inclusive com acentos e vetor de 30 mil chaves; confirmado no 7.0.644).
- ⚠️ **Valor de tag grande em driver IOKit** (vale para **todo** driver IOKit): **até o 7.0.625**, não leia array de
  65.535 elementos nem escreva string de ~1,5 milhão de caracteres num tag de E/S — o E3IoServer não suporta esse
  porte (estouro de pilha, MiniDump StackOverflow) e, com o tag em scan, o processo reinicia a cada 30 s. **A partir
  do 7.0.626** strings de até 8 milhões de caracteres e arrays de 65.535 elementos (string, data, número, aninhado e
  `IOBlock`) são lidos e escritos íntegros (validado no 7.0.649). Array de **65.536** elementos ou mais continua
  **recusado** na escrita (o driver não recebe nada), em qualquer build. Em `IOBlock`, o Studio recusa `Size` de
  16.384 (erro 5); o maior bloco exercitado foi de 10.000 elementos.

> 🟢 **RECEITA PADRÃO — ao criar um driver por script, configure o FÍSICO via `ExtraConfig` (NÃO deixe manual/GUI):**
> ```vbs
> ' 1) Cria o driver SEM abrir o wizard — os 2 False finais sao OBRIGATORIOS:
> '    em dominio CARREGADO (OpenDomain) o CreateFile default ABRE o dialogo
> '    "Configuracao..." (modal) e o /runscript /SILENT fica esperando.
> Set drv = Application.CreateFile(PRJ, "IODrv.IODriver", "Driver1", , False, False)
> drv.DriverLocation = "C:\App\Modbus.dll"          ' DLL x86 (E3Studio do install e x86)
> ' 2) ExtraConfig -- 🔴 ESTE MINIMO NAO COMUNICA (persiste, mas Driver start failed!);
> '    o array PRECISA ser COMPLETO (~80 chaves). Abaixo so o FORMATO (pares "chave",valor; [0]=header):
> drv.ExtraConfig = Array("Generic Config Data v1.00", _
>     "IO.Type","Ethernet", "IO.Ethernet.Transport","TCP", _
>     "IO.Ethernet.MainIP","192.168.0.10", "IO.Ethernet.MainPort",CLng(502), _
>     "ModiconModbus.ModbusMode",CLng(2), "ModiconModbus.Olderaddr",CLng(0), _
>     "ModiconModbus.DefaultSlaveAddress",CLng(1))
> Application.SaveAll
> ```
> - 🔴 **CORREÇÃO (empírico 7.0.561):** o exemplo mínimo acima **PERSISTE mas NÃO comunica** — o driver carrega e dá **`Driver start failed!`**. A factory da IOKit exige o **vetor COMPLETO (~80 chaves com defaults)**; foi a **AUSÊNCIA** de chaves (não valor errado) que quebrou. **NÃO** monte "só as chaves que quer": monte o **template COMPLETO** e sobrescreva só o alvo (IP/porta/modo/addressing). Template pronto (Modbus) + `ConfigFile` default + sinais de log de diagnóstico em §"Gotchas de integração por driver" (Modbus). *(A "validação 7.0.551" provou só PERSISTÊNCIA; comunicação confirmada na 7.0.561: 2 drivers com clone COMPLETO → ESTABLISHED; mínimo → start failed.)* `CLng` (VT_I4) é aceito onde o clone tinha VT_UI4 (a DLL converte).

> 🔴 **Bitness = o `E3IoServer` CASA com a DLL do driver (host x86 ↔ DLL x86; host x64 ↔ DLL x64):** um processo não carrega DLL de outra arquitetura, então o `E3IoServer` **pode ser x64** — o que decide é a DLL. Os IODrivers **clássicos** (`Modbus.dll`, `MProt.dll`…) são DLLs **x86**, então rodam num **`E3IoServer` x86** (out-of-process) mesmo com **E3Server/E3Run x64** (`\Bin`) — essa é a **ponte x64→x86**; comunica normal. ✅ **Confirmado (retail E3, 2026-07): o único `E3IoServer.exe` é x86, em `\Bin32`** — não há x64 no retail (o x64 existe em builds de DEV e hospedaria DLLs de driver x64). `E3Studio` e `E3Viewer` existem em `\Bin32` (x86) e o `E3Studio` também em `\Bin` (x64); os dois configuram driver x86 pelo `Bin32\E3IoServer.exe`. Por isso a `Modbus.dll` que você copia pra pasta da app é a **x86**. (`/Stop` do E3Admin encerra E3Run **e** E3IoServer.)
> - 🔴 **Modo de FALHA de bitness:** o `E3IoServer` é resolvido por **CLSID COM**. Um **registro residual** apontando um `E3IoServer` **x64** (ex.: de um build de dev) faz o server carregar esse x64, que **não carrega a DLL x86** → **`Driver load failed!`** (≠ `Driver start failed!`, que é config incompleta). Confira `HKCR\CLSID\{110034E6-…}`/`{FDBDE62F-…}` → `LocalServer32`. ✅ **Confirmado (retail E3, 2026-07):** ambos só na visão **32-bit (`WOW6432Node`)** → `Bin32\E3IoServer.exe` (x86, out-of-process), **sem** entrada na visão 64-bit = limpo. 📁 **`E3IoServer.exe` só em `Bin32` (x86)**; `Bin\` (x64) tem só o **proxy/stub `E3IoServerPS.dll`** (existe nas 2 bitness → é a ponte de marshaling COM x64↔x86 out-of-process). (O sequestro seria um `LocalServer32` residual na visão 64-bit ou apontando um exe **x64 de DEV**.) 🩺 **`800700C1 ERROR_BAD_EXE_FORMAT` ao ler `DriverName` de DLL x86 = diagnóstico de AMBIENTE, não do Studio x64:** com o registro do instalador, o `E3Studio` x64 (`Bin\E3Studio.exe`) e o x86 (`Bin32`) usam o **mesmo `Bin32\E3IoServer.exe`** (x86) para configurar o driver e o `DriverName` sai correto (verificado no 7.0.659). O 800700C1 só aparece se houver um **`E3IoServer` x64 registrado indevidamente** (`LocalServer32` residual na visão 64-bit, item acima): confira o registro e remova o resíduo, em vez de trocar de Studio.
> - **3 modos:** sem fonte → **construir o vetor COMPLETO** (~80 chaves, template completo — **NÃO** um subconjunto, senão `Driver start failed!`); com fonte já configurada p/ o MESMO destino → **clonar** (`drvNovo.ExtraConfig = drvFonte.ExtraConfig`); fonte com IP/porta diferente → **editar** (ache a chave no array e troque o elemento `i+1`).
> - ⚠️ **Sempre confirme RELENDO** após `SaveAll`+reabrir (`put` retorna sucesso mesmo sem aplicar). Outros protocolos têm chaves próprias (MProt: `IO.Ethernet.MainIP`/`MainPort` + `SiemensTCP.*`; serial: `IO.Type=Serial`+`IO.Serial.*`) — descubra-as lendo o `ExtraConfig` de um driver configurado uma vez.

---

## `IODriver` events — lifecycle + per-tag read/write

In addition to `OnCommError`/`OnCommErrorEx` (below), the `IODriver` (and `OPCDriver`) fire:

| Event | Signature | When |
|-------|-----------|------|
| `BeforeStart` | `()` | Right before the driver starts |
| `AfterStart` | `()` | Right after the driver starts |
| `BeforeStop` | `()` | Right before the driver stops |
| `AfterStop` | `()` | Right after the driver stops |
| `OnTagRead(Tag)` | `Tag` = the tag object just read | After a new value is read for a tag |
| `OnTagWrite(Tag, Succeeded, User)` | `Tag` = tag object, `Succeeded` (Bool), `User` (String) | After a value is written for a tag |

> `OnTagRead`/`OnTagWrite` only fire for a tag when that tag has **`EnableDriverEvent = True`** (default False — these events can be heavy if enabled for every tag).

```vb
Sub Driver1_OnTagWrite(Tag, Succeeded, User)
    If Not Succeeded Then
        Application.Trace "Falha ao escrever " & Tag.PathName & " (user: " & User & ")"
    End If
End Sub
```

---

## `OnCommError` vs `OnCommErrorEx` — error handling

### Legacy: `OnCommError`
Separate positional parameters (no string params, no ParamDevice/ParamItem).

### Modern: `OnCommErrorEx(ErrorInfo)`

Fires **right after** `OnCommError`. Receives one `ErrorInfo` object:

| `ErrorInfo` property | Meaning |
|---------------------|---------|
| `EvtType` (Long) | `0`=read tag, `1`=write tag, `2`=read block, `3`=write block |
| `Size` (Long) | Block size (1 for single tag) |
| `Element` (Long) | Index of the element that errored (within a block) |
| `N1`, `N2`, `N3`, `N4` | The numeric params of the failed operation |
| `ParamDevice` (String) | The string device parameter |
| `ParamItem` (String) | The string item parameter |

```vb
Sub Driver1_OnCommErrorEx(ErrorInfo)
    Dim op
    op = Array("ReadTag","WriteTag","ReadBlock","WriteBlock")(ErrorInfo.EvtType)
    Application.Trace "Erro " & op & " em " & ErrorInfo.ParamItem & _
                      " (N1=" & ErrorInfo.N1 & ", N4=" & ErrorInfo.N4 & ")"
End Sub
```

---

## `Write` and `WriteEx` methods

Available on `IOTag`, `IOBlock`, `IOBlockElement`, and `IODriver`. All return `Boolean`.

```vb
' Tag/Block/BlockElement — uses the tag's current value (Write) or the passed value (WriteEx):
IOTag.Write [eWriteSyncMode]
IOTag.WriteEx [vValue], [vTimestamp], [vQuality], [vWriteStatus], [eWriteSyncMode]

' IODriver — uses positional Nx/Bx params directly:
IODriver.Write   N1, N2, N3, N4, Value, [eWriteSyncMode]
IODriver.WriteEx N1, N2, N3, N4, Value, [vTimestamp], [vQuality], [vWriteStatus], [eWriteSyncMode]
```

> 🔴 **ORDEM DOS PARÂMETROS — a pegadinha mais comum (validado na typelib):** para `IOTag`/`IOBlock`/`InternalTag` é **`Value, Timestamp, Quality, WriteStatus, eWriteSyncMode`** — **`Timestamp` vem ANTES de `Quality`** (2º vs 3º). O erro clássico é inverter para `Value, Quality, Timestamp` → grava o timestamp no campo de qualidade e vice-versa, **sem erro aparente**. Cada parâmetro:
> - **`Value`** — valor (VARIANT). `Write` (sem `Ex`) usa o `Value` atual do tag.
> - **`Timestamp`** — carimbo (VARIANT, ex.: `Now`); omitido = agora.
> - **`Quality`** — **DWORD** OPC, default **`192`** (`0xC0` = Good); `0` = Bad (é inteiro, NÃO VARIANT).
> - **`WriteStatus`** — parâmetro de **SAÍDA** (`[in,out]`): recebe o status da escrita. **≠ `SyncWrite`/sync-mode** (que é de entrada — não confunda os dois).
> - **`eWriteSyncMode`** — modo sync/async (enum abaixo), default `wsmDefault`.
>
> 🔴 **A assinatura MUDA por tipo de tag — NÃO copie a do `IOTag` para OPC/UA:**
>
> | Tag | Assinatura (ordem REAL da typelib) | Timestamp/Quality? |
> |---|---|---|
> | **`IOTag`** (e `InternalTag`, mesma ordem dos 3 primeiros) | `WriteEx(Value, Timestamp, Quality=192, WriteStatus, eWriteSyncMode)` | **sim** — Timestamp→Quality |
> | **`IODriver`** | `WriteEx(N1, N2, N3, N4, Value, Timestamp, Quality=192, WriteStatus, eWriteSyncMode)` | sim (após os 4 `Nx`) |
> | **`OPCTag`** (OPC DA) | `WriteEx(Value, SyncWrite)` | **NÃO** — só `Value` + `SyncWrite` |
> | **`UaTag`** (OPC UA) | `WriteEx(Value, NewTimestamp, NewQuality, SyncWrite)` | sim, mas **sem `WriteStatus`** e o 4º é `SyncWrite` (não o enum) |

### `eWriteSyncMode` enum

| Value | Behavior |
|-------|----------|
| `0` (default) | Use the `IODriver.WriteSyncMode` global config |
| `1` | **Synchronous** — wait for confirmation |
| `2` | **Asynchronous without confirmation** (fire-and-forget) |

### `WriteFeedbackMode` enum — IODriver / OPCDriver

Controls what the system does **after** a successful write:

| Value | Constant | Behavior |
|-------|----------|----------|
| `0` | `wfWaitNextRead` | Wait for the next natural read (legacy/compatibility default) |
| `1` | `wfImmediateReadAfterWrite` | Force async read from device immediately after write (recommended; default for new drivers) |
| `2` | `wfTrustWriteSuccess` | Assume the written value is correct immediately (NOT recommended) |

> **OPCDriver caveat:** `WriteFeedbackMode` cannot be changed while the driver is active.

### `IOQUALITY` enum — quality codes (confirmado via typelib)

The `vQuality` parameter of `WriteEx` and the `Tag.Quality` property use OPC-style quality codes. The named driver-level values:

| Value | Hex | Bits | Constant | Meaning |
|-------|-----|------|----------|---------|
| `192` | `0xC0` | `11000000` | `IQ_GOOD` | Value is good |
| `28` | `0x1C` | `00011100` | `IQ_BAD_OFFSCAN` | Block/tag is offscan |
| `24` | `0x18` | `00011000` | `IQ_BAD_INITIAL` | Comm failed, no last value available |
| `20` | `0x14` | `00010100` | `IQ_BAD_COMMERROR` | Comm failed, last known value is available |

(`192`/`64`/`0` = Good/Uncertain/Bad are the coarse OPC buckets; the `IQ_BAD_*` codes above are the specific bad sub-states the driver reports.)

---

## Offline mode — `driver.Write` magic addresses

Special addresses on `IODriver.Write` control the driver itself rather than tags:

```vb
driver.Write -1, 0, 0, 4, 0   ' Switch to OFFLINE mode
driver.Write -1, 0, 0, 4, 1   ' Switch to ONLINE mode
```

In Offline mode, all tag reads/writes **fail** except those with `N1/B1 = -1` and `N2/B2 = 0` (the "general" IOKit tags).

Configurable via the driver's **Extras → Start driver Offline** option to start in offline state. Useful when tag configuration depends on runtime values (e.g., dynamic IP).

---

## `ShareServer` — sharing one IOServer between multiple drivers

When set to `True`, multiple `IODriver` objects share the **same** IOServer process. Useful when:

- The hardware/connection accepts only **one** connection (serial port, USB modem, etc.)
- Multiple drivers need to talk through the same physical interface

**Rules:**
- First driver to start initializes the IOServer; others reuse it
- **Configurations of shared drivers must be IDENTICAL** (driver name, P-params, etc.)
- Verified in the "Driver Manager" (E3 Admin) — column "Compartilhado"

---

## Pool de IOServer — running thousands of drivers

Configured at the **Domain level** (not on individual drivers). Two settings interact:

- **`Drivers por Processo (N)`** — max drivers per IOServer process
- **`Número Máximo de Processos (M)`** — max IOServer processes total

| `N` | `M` | Behavior |
|-----|-----|----------|
| `0` | `0` | Pool **disabled** (legacy: 1 IOServer per driver) |
| `0` | `M>0` | Create 1 process/driver up to `M`; after, group new drivers into the IOServer with fewest drivers |
| `N>0` | `0` or `M` | Group up to `N` drivers per process; if all full, create new process up to `M` |

**Requirements:**
- Drivers must be compiled with **IOKit 2.0.6+**. Older drivers fail in the Pool.
- Practical limit: **~100 drivers per IOServer** (memory pressure)
- Pool **breaks isolation** — a failure in one driver affects all drivers in that IOServer

### `DisableIOServerPool` (per-driver override)

Setting `True` on an `IODriver` forces it to run in its **own process**, outside the Pool. Use for:

- Drivers that don't support Pool (IOKit < 2.0.6)
- Critical drivers that you want isolated from others

### Watchdog de thread parada do E3IoServer — UM por processo (a partir do 7.0.595)

> Validado no Power x64 7.0.675 com 105 drivers Modbus (102 no pool, 3 fora).

- **Um watchdog por processo E3IoServer**, compartilhado por todos os drivers do pool. Até o 7.0.594 cada driver do
  pool subia a sua própria thread de watchdog (N drivers = N threads iguais). Processo fora do pool
  (`DisableIOServerPool=True`) continua com o seu, um por processo.
- **Timeout pelo registro:** `HKLM\SOFTWARE\Elipse Software\E3\IOServer\StallTimeoutSec` (DWORD, segundos; o E3IoServer
  x86 lê a visão `WOW6432Node`). Relido a cada **60 s**, vale a quente. Sem a chave = **60 s**. **`0` desliga** o
  watchdog; 1 a 9 vira **10**; acima de 3600 vira **3600**.
- **Log da configuração** (sessão ETW `E3`, módulo `WatchDog`): `Watchdog timeout overriden by registry to X seconds`
  / `restored to default (60 seconds)` sai **1x por processo**, e não 1x por driver. Contar essas linhas dá o número
  de processos E3IoServer, não de drivers.
- **Thread parada além do timeout:** o processo é encerrado com **0x10C** (cerca de 1 s depois do timeout) e sai um
  **E00501** em várias linhas — `Process E3IoServer {PID} thread <nome> {TID} appears to be stalled and will be terminated. Info:` /
  `- Operation: <op>` / `- Driver: <dll>` / `- Object: <driver>`. O `Object` cita **o driver que parou** (também o
  1º, o último do pool e um fora do pool). Só o processo desse driver é encerrado; o servidor recria o pool.
  - A escrita síncrona vinda de fora (E3DataAccess `WriteValue`) aparece como `Operation: SyncWriteEx`, e a thread
    citada é a **IOServer** (a chamadora), não a IOThread do driver.
  - Sem MiniDump quando a configuração desliga o dump de exceção tratada: o log traz
    `Caught Stalled exception (E3000006) -- dump file disabled for handled exceptions` no mesmo PID.
- **Ciclo de vida:** desligar e religar drivers do pool (`Deactivate`/`Activate`) mantém o mesmo processo e o mesmo
  watchdog; um driver religado continua monitorado. Desligar **todos** os drivers do pool faz o E3IoServer **sair com
  código 0**, sem E00501; religá-los sobe um processo novo, com watchdog novo. Parar o Domínio ou encerrar o E3Run:
  todo E3IoServer sai com código 0, sem E00501.
- **`Deactivate`/`Activate` com scripts das tags no ar:** **até o 7.0.679**, não desative nem reative um IODriver
  (ex.: em laço, pelo Viewer) enquanto o evento das tags dele reescreve o `N4` da própria tag — pare esses scripts
  antes de desativar o driver. **A partir do
  7.0.680**, se o driver for desativado no meio de uma operação com o IOServer (adicionar, remover ou escrever em
  tags), essa operação **falha como driver offline** e o E3Run segue no ar.
- **Desativar Tag de E/S enquanto o driver dela ativa ou desativa:** **até o 7.0.680**, não desative Tags por script
  logo depois de um `Activate`/`Deactivate` do driver nem em paralelo com ele (ex.: scripts que reiniciam o driver e
  desativam Tags). **A partir do 7.0.681** a
  combinação é aceita, inclusive repetida por milhares de reinícios do driver.
- **`Activate`/`Deactivate` por script podem ser RECUSADOS — confira `Err.Number`:**
  - **A partir do 7.0.681**, o `Deactivate` por script é recusado enquanto um objeto abaixo dele ainda está ativando.
    Reativar o driver durante a ativação de uma Tag dele encontra a ativação em andamento e segue adiante.
  - **A partir do 7.0.687**, o `Activate` de uma Tag cujo pai está sendo desativado (ex.: chamado no `OnStopRunning`
    de uma Tag irmã) é recusado com *"O objeto '%s' não pode ser ativado enquanto o objeto pai está sendo
    desativado."*, e a Tag fica inativa junto com o pai.
  - 🔴 A partir do 7.0.681, todas as recusas de `Activate`/`Deactivate` por script devolvem **`0x8004F018`**
    (`E3_E_NOT_ALLOWED`; antes, `E_FAIL`) com uma mensagem que diz o motivo (ex.: *"O objeto '%s' não pode ser ativado
    porque o objeto pai não está ativo."*) e registram uma linha `CONTAINER` no log. Script que reinicia driver em laço
    com `On Error Resume Next` não vê a recusa: confira `Err.Number` logo depois da chamada, ou o log.
  - **Até o 7.0.680**, não desative e reative um IODriver enquanto uma Tag dele ainda está ativando (ex.: `Deactivate`/
    `Activate` do driver no evento da própria Tag): a Tag pode ativar duas vezes e os scripts de evento dela rodam
    duplicados.
  - **Até o 7.0.686**, não reative Tags nos eventos de parada das irmãs: a Tag pode ficar ativa com o pai inativo e, na
    reativação seguinte do pai, não voltar a comunicar (vale para Pasta de Tags internas e para IODriver, com
    `AdviseType` 0 e 1).
- **Reiniciar driver em laço (`Deactivate`/`Activate` frequentes):** **até o 7.0.679**, evite; cada ativação de um
  IODriver mantém memória no E3Run até ele parar, e com o lote de escrita (`AsyncBatch`) habilitado também um timer.
  🔴 O lote não é só de quem o ligou: **Domínio novo já nasce com o `AsyncBatch` habilitado** (1000 operações, flush de
  50 ms); o padrão `0` vale só para Domínios antigos. Nesses builds, use `AsyncBatchSize = 0` nos drivers que são
  desativados e reativados com frequência, ou reinicie o Domínio periodicamente. **A partir do 7.0.680** a memória e o
  timer são liberados ao desativar o driver, e a memória fica estável no mesmo uso (também com `WriteSyncMode = 2`). O
  log mostra `IOAsyncBatch enabled for '<driver>'` quando o lote está em uso.
- **Regras de uso:**
  - escrita síncrona num escravo lento que passa do timeout encerra o processo do **pool inteiro** — use
    `StallTimeoutSec` maior que o pior tempo de resposta, ou isole o driver lento com `DisableIOServerPool=True`;
  - para diagnosticar a parada, leia o `Object` do E00501 (driver) e o `Operation` (o que estava em curso);
  - o E3DBEngine tem watchdog próprio, que não mudou.
- **Para testar o pool:** Domínio novo nasce com o pool **desligado**, e essa opção só muda pela interface
  (E3Admin → Domínio → Opções); parta de um `.dom` que já tenha o pool ligado. No 7.0 o número de drivers por
  processo é limitado a **200**.

---

## OPC DA — `OPCDriver`

### Configuring
1. Right-click `OPCDriver` → **Selecionar Servidor**
2. Pick OPC DA server (local or network via DCOM)
3. Click **Ativar Comunicação** to test

### Importing tags
1. Right-click `OPCDriver` → **Importar Tags**
2. Wizard opens with tags from the server (right side); drag them into an `OPCGroup` (left side)
3. Or create `OPCTag` manually if you know the `ItemID`

### `OPCGroup` — tag container with shared settings

| Property | Meaning |
|----------|---------|
| `Scan` | Polling interval |
| `DeadBand` | Min change to trigger update |
| `Enable` | Disable group without removing it |
| `BlockMode` | Block reading optimization |
| `RealScan` | Actual scan being used (read-only diagnostic) |

### `OPCGroup.Refresh(Source)` — force resend

`Refresh(Source)` forces the server to resend values from all enabled OPC Tags in the group. `Source` is the enum `OPCRefreshSource` (confirmado via typelib):

| Value | Constant | Behavior |
|-------|----------|----------|
| `1` | `RefreshFromCache` | Resend from the server's cache (fast) |
| `2` | `RefreshFromDevice` | Force the server to re-read from the physical device |

```vb
Application.GetObject("OPCDriver1.Grupo1").Refresh 2   ' RefreshFromDevice
```

### `OPCDriver` redundancy & diagnostics (confirmado via typelib)

Beyond `ServerId`/`ServerName`/`ServerMachine`/`Compatibility`:

| Property | Type | Meaning |
|----------|------|---------|
| `ServerMachine2` | String | **Alternate machine address** for OPC DA server redundancy |
| `ActiveServer` (R/O) | — | Which server (primary / `ServerMachine2`) is currently in use |
| `ServerStatus` (R/O) | enum `OPCStatus` | Current OPC server status (see below) |
| `ReconnectPeriod` | Long | Reconnection period in ms (`0` to disable auto-reconnect) |
| `ConnectionTimeout` | Long | Connection setup time-out in ms (`0` to disable) |
| `CallTimeout` | Long | OPC call time-out in ms (`0` to disable) |

**`OPCStatus` enum** (mirrors the OPC DA standard server state, confirmado via typelib):

| Value | Constant |
|-------|----------|
| `-1` | `Unknown` |
| `0` | `NotConnected` |
| `1` | `Running` |
| `2` | `Failed` |
| `3` | `NoConfig` |
| `4` | `Suspended` |
| `5` | `Test` |

### `OPCTag.WriteEx(Value, SyncWrite)`

⚠️ **Different from `IOTag.WriteEx`** — the OPC DA `OPCTag` has a **simpler** signature with **no timestamp/quality/status** params, and `Write()` returns Boolean:

```vb
OPCTag.Write                          ' writes current Value; returns Boolean
OPCTag.WriteEx [Value], [SyncWrite]   ' Value = value or current; SyncWrite=True sync / False async; returns Boolean
```

### `OPCDriver.Compatibility`

Enum `OPCCompatibilityModes` (confirmado via typelib): **`0`=AnyVersion, `1`=Version10A, `2`=Version20**. Modo de compatibilidade do cliente OPC DA com a versão do servidor.

---

## OPC UA — `UaDriver`

### Configuring
1. Right-click `UaDriver` → **Selecionar Servidor**
2. Pick endpoint (Elipse E3 only supports **TCP Binário**)
3. Set authentication: `Anonymous` or `UserName + Password`
4. `EndPointURL`, `SecurityMode`, and `SecurityPolicy` auto-fill

### `SecurityMode` (✅ confirmado via Studio 2026-06-11 — começa em 1):
- `1` `usmNone` — no security
- `2` `usmSign` — message signing
- `3` `usmSignAndEncrypt` — signing + encryption

> 📖 Enums OPC UA completos (SecurityMode, SecurityPolicy, ExposeToOpc, ServerState, WriteFeedbackMode, WriteValueMode, DataType, AdviseType) + workflow browse→importar → [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md).

### Certificates
- Auto-generated at install in `CertificateStore/certs/Elipse E3 UA Client [xxx].der`
- **Each installation has a unique certificate** — do NOT copy between machines
- Deleting the certificate forces auto-regeneration on next connection (may break trust with already-configured OPC UA servers — they'd need to re-trust the new cert)

### `UaDriver` properties
| Property | Meaning |
|----------|---------|
| `EndPointURL` | OPC UA server endpoint (e.g., `opc.tcp://host:4840`) |
| **`EndPointURL2`** | **Servidor alternativo (redundância)** — vazio = sem redundância. Adicionado v7.0 |
| **`ActiveServer`** (R/O) | Qual servidor está em uso no momento (mostra `EndPointURL` ou `EndPointURL2`) |
| `SecurityMode` | Encryption/signing mode |
| `SecurityPolicy` | Specific algorithms |
| `UserName`, `Password` | Authentication |
| `TimeoutCall` | RPC call timeout |
| `TimeoutConnection` | Connection setup timeout |
| `TimeoutSession` | Session keep-alive timeout |
| `MaxNodesPerClientCall` | Batching limit per OPC UA call |
| `PublishLimit` | Subscription publish limit |
| `WriteFeedbackMode`, `WriteValueMode` | Write behavior (see above) |
| `OverrideEndpointURLHost` | Override hostname in endpoint URL |
| `ExposeToOpc` | Se o IODriver/UaDriver/OPCDriver (EcoFile) é exposto pelo **Servidor OPC UA do E3** — ver [`elipse-ua-server`](../elipse-ua-server/SKILL.md). Enum (✅ confirmado via Studio 2026-06-11): `eeUseParentConfig=0` / `eeExpose=1` / `eeExposeAsReadOnly=2` / `eeDontExpose=3`. **Tabela completa de enums OPC UA em [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md).** |

### 🔁 Redundância de servidor OPC UA — desde v7.0

O `UaDriver` suporta **servidor alternativo** para failover automático:

> 🔴 **ANTES de implementar o failover:** se os 2 servidores não forem clones, há **dois** problemas distintos — **(a)** tag cuja **URI de namespace** não existe no servidor atual deixa a **`UaSubscription` inteira** sem assinar nesse servidor — isole essas tags numa `UaSubscription` própria; **(b)** até o 7.0.575 a escrita não remapeava o índice `ns=` (a partir do 7.0.576 remapeia). `AdviseType` **não** resolve nenhum dos dois. Ver o bloco "Dois fenômenos diferentes" logo após o código.

```vb
ua.EndPointURL  = "opc.tcp://server-principal:4840"
ua.EndPointURL2 = "opc.tcp://server-backup:4840"   ' vazio = sem redundância
' Verificar qual está ativo:
Application.Trace "Servidor ativo: " & ua.ActiveServer
```

**Comportamento:**
- Na **primeira conexão**, o driver tenta ambos os endpoints **em paralelo** — quem responder primeiro vence (fix v7.0 — antes era sequencial e demorava)
  - 🔴 **Não há preferência pelo primário.** Com os **dois servidores no ar**, o driver pode iniciar no `EndPointURL2` — na mesma rede o vencedor é questão de milissegundos. Medido no 7.0.675: com A e B locais, o mesmo arranjo iniciou no A num dia e **sempre** no B em outro.
  - **`Deactivate`/`Activate` refaz a disputa:** 1,6 s depois do `Activate` o driver já estava no B, com o A no ar (7.0.675).
  - **Precisa garantir o primário?** Depois de conectar, confira `ActiveServer` e, se não for o `EndPointURL`, chame `SwitchServers()`. Para **testar** a aplicação a partir do primário, ative o driver com o backup **fora** e suba o backup depois.
- O driver **chaveia automaticamente** para `EndPointURL2` quando:
  - a conexão ativa cai, OU
  - o status do servidor ativo passa para diferente de "Running" (ref: [OPC UA Part 5, sec 12.6](https://reference.opcfoundation.org/Core/Part5/v104/docs/12.6))
- Método **`SwitchServers()`** — comutação manual entre `EndPointURL` e `EndPointURL2`:
  ```vb
  Sub BtnAlternarServidor_Click()
      Application.GetObject("DrvOpcUa").SwitchServers
  End Sub
  ```
- **Modo antigo** (só `EndPointURL`, `EndPointURL2` vazio): `ActiveServer` informa o servidor em uso, e **`SwitchServers` devolve o erro VBScript 5** (*"Invalid procedure call or argument"*) — a comunicação continua. Trate o erro com `On Error Resume Next` se o mesmo script servir aos dois modos.
- **Servidor MUDO** (partição de rede: o TCP aceita e nada responde) chaveia bem mais devagar que uma queda limpa: ≈ **26,5 s com `TimeoutCall` = 10 s**, ≈ **10,6 s com 2 s**. Durante a transição, Quality 28 e `ServerState = -1`. **Não há failback** para um servidor mudo (há para um que voltou de desconexão limpa). Com o servidor 1 mudo, **fechar o Domínio leva ~9 s** em vez de ~2 s (espera a conexão pendente expirar).

> ✅ Os fatos desta lista — conexão em paralelo, modo antigo, servidor mudo — vêm de **teste** (E3 7.0.627 x64, 2026-09-24): com o servidor 1 recusando **ou** mudo, a 1ª assinatura saiu em ~1,3 s, igual ao tempo com os dois no ar.

> 🧭 **Dois fenômenos diferentes quando os namespace arrays divergem — não confunda:**
>
> **(a) Namespace (URI) que só existe num dos servidores** — medido em **teste** (E3 7.0.627 x64, 2026-09-24). A tag **exclusiva do backup assina normalmente** (Q192) ao ir para o backup, por `SwitchServers` ou por queda do primário, também em `AdviseWhenLinked`. O problema aparece **no servidor que NÃO tem a URI**: se uma `UaSubscription` contém **uma** tag de namespace ausente, **nenhuma** tag dessa assinatura é assinada ali — nem as que existem nos dois servidores (todas **Q28**, sem outro aviso no E3). Acontece na partida só com o primário, no `SwitchServers` de volta e no failover para ele.
> - Vale com `AdviseWhenLinked` **e** com `AlwaysInAdvise` ⟹ **`AdviseType = 0` NÃO contorna** (era o workaround que esta skill ensinava antes do teste).
> - Um **nó** inexistente com URI comum (`BadNodeIdUnknown`) afeta **só a si**; é o **namespace** inexistente que afeta o lote.
> - Assinatura no `.etl`: `Connect: NamespaceIndex <n> '<uri>' not found! id(<n>:'<tag>')` (e o mesmo com `AddItems:`).
> - Vale desde 2013 e independe da redundância — ela só o torna provável em campo. **Regra:** as tags de namespace exclusivo numa **`UaSubscription` só delas**.
>
> 🔑 Isto é outro mecanismo que o (b): no (a) a **URI** falta na base do servidor; no (b) a URI existe, só com outro índice, e o remap funciona.
>
> **(b) MESMA tag, MESMA URI de namespace, índice `ns=` diferente** nos dois servidores (ex.: `ns=2;s=setpoint` no primário e `ns=3;s=setpoint` no backup, porque o backup tem um namespace a mais antes na lista): a **LEITURA** funciona — o cliente remapeia o índice pela URI na (re)conexão e a tag segue com Quality 192. Quem **não** remapeava era a **ESCRITA**: ela saía com o índice da base offline e o servidor rejeitava com `BadUserAccessDenied` ou `BadNodeIdUnknown`. **Corrigido a partir do build 7.0.576** — a escrita passou a ancorar pela URI e re-resolver o índice no servidor de destino. `AdviseType` **não** tem efeito aqui: não é problema de assinatura.
>
> ✅ **Verificado (Elipse Power 7.0.614, 2026-09-11)** — dois servidores OPC UA expondo a URI `http://empresa/plc/` em índices diferentes (`ns=2` e `ns=3`), conferindo o **servidor lido por fora** (não a grade do E3): tag gravada `ns=2;s=setpoint` escreveu em `ns=3;s=setpoint` no destino (valores 222, 333, 802, 902 conferidos no servidor), e leu Q192 contra o servidor de índice divergente. Vale em **runtime e em design-time**, com e sem `ItemID`, e **sobrevive a desativar/reativar o driver** — a correspondência índice→URI é persistida no projeto, não aprendida na conexão. O remap **não altera** o `UaNodeId` exibido (só o browse de importação o reescreve).
>
> 🔴 **(b) independe da redundância.** Até o 7.0.575 a escrita não remapeia o índice `ns=` (desde a v4.8.92) — a redundância só torna isso mais provável. Nesses builds o mesmo efeito aparece **sem nenhuma redundância**, bastando que o servidor reordene o namespace array entre reconexões; a partir do 7.0.576 a escrita remapeia.
>
> 🩺 **A assimetria é o diagnóstico:** leitura boa (Q192) + escrita rejeitada ⟹ é o (b). **Várias tags da MESMA assinatura em Q28 num só dos servidores, inclusive tags que existem nele** ⟹ é o (a): procure naquela `UaSubscription` a tag de namespace exclusivo.

> 📋 **Testar nos 2 modos:** ao validar uma aplicação com redundância, lembre de testar também no **modo antigo** (só `EndPointURL`, deixando `EndPointURL2` vazio) — comportamento muda entre os modos.

### `UaSubscription` (groups under UaDriver)
Just `Scan`, `RealScan`, `Enable`.

### Method `RefreshUaNodeIds()`
Re-resolves NodeIds (after server restart or schema change). Exige o driver **conectado**; a partir do **7.0.654** `Activate`/`Deactivate` em script do Studio dá `8004F018`, então rode o Refresh em **runtime** (ex.: `OnTagRead` do driver), que não persiste. O retorno mudou no **7.0.669**: até o 7.0.668 é o inteiro **`1`** (não `True`) e driver sem tag com `ItemID` devolvia sucesso; a partir do 7.0.669 é **`True`/`False`** de verdade, e sem tag com `ItemID` dá `False`. Teste com `If ok Then` (ou `<> 0`), que vale nas duas. `True` não garante que todos os caminhos resolveram. Caminho que não resolve grava `ns=0` por cima de um NodeId válido — guarde os NodeIds antes e confira cada tag depois. Detalhes em [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md).

---

## Programmatic creation — full pattern

> 🔴 **CRÍTICO — este padrão exige DOMÍNIO CARREGADO** (Studio/CustomConfig Path A/B, **ou `/runscript` Path D COM `CreateDomain`/`OpenDomain`**). ✅ **TAGS-FOLHA SÃO configuráveis com Domínio carregado** (corrige claim antiga errada; refutada empírico 2026-06-26 Water 550). O engano era o **discriminador**: `VarType(tag)` devolve o tipo da propriedade DEFAULT (`Value`), **NÃO 9** — `IOTag`→1, `DemoTag`→5, `InternalTag`→0/2 — então o retorno do `AddObject`/`For Each`/`.Item` PARECE "não-objeto" mas é objeto VÁLIDO. **Padrão CERTO:** `drv.AddObject "IOTag",True,"T1"` → **`Set t = drv.Item("T1")`** (ou `GetObject` com Domínio carregado) → **gate `IsObject(t)`** (NUNCA `VarType=9`) → setar `N1..N4`/`ParamItem`/`Scan` → `Err=0` e **PERSISTE** após `SaveAll`+reabrir. Contêineres (`IODriver`/`IOFolder`/`IOBlock`/`DataServer`) = `VarType=9` direto. 🔴 **O que NÃO serve é DOMAIN-LESS** (sem CreateDomain → `CreateFile`/`GetObject` falham pelo "último Domínio ativo"). Alternativa tag-heavy: **import CSV** ([`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md)). Detalhe: [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) + [`elipse-project-installer`](../elipse-project-installer/SKILL.md).
>
> **O 2º argumento do `AddObject` é o Boolean `Activate`:** use `AddObject(Classe, True, Nome)` (ou `AddObject(Classe, True)`, que dá nome automático). Pular o bool e pôr o nome no lugar dele (`AddObject("IOTag","X")`) → **erro 13 (Type mismatch)**, não assume default.

```vb
' === STUDIO design-time context (CustomConfig of an XSetup XControl) ===
Const PRJ = "MeuProjeto"

' Create the IODriver
Application.CreateFile PRJ, "IODrv.IODriver", "DrvModbus", , False, False

Dim drv : Set drv = Application.GetObject("DrvModbus")
drv.DriverName = "Modbus.dll"
drv.DriverLocation = "C:\Drivers\Modbus.dll"
drv.WriteFeedbackMode = 1   ' wfImmediateReadAfterWrite

' Add an organizing folder
Dim pasta : Set pasta = drv.AddObject("IOFolder", True, "Analogicas")

' Add a Tag inside the folder
Dim tag : Set tag = pasta.AddObject("IOTag", True, "Temperatura_T1")
tag.N1 = 1            ' Slave ID
tag.N2 = 1            ' Operation: Register
tag.N3 = 0
tag.N4 = 1            ' Register address
tag.Scan = 1000       ' Poll every 1s
tag.AllowRead = True
tag.AllowWrite = True
tag.AdviseType = 0    ' AlwaysInAdvise

' Configure scaling: 0-65535 (Modbus 16-bit) → 20-200°C
tag.EnableScaling = True
tag.DeviceLow  = 0
tag.DeviceHigh = 65535
tag.EULow      = 20
tag.EUHigh     = 200
tag.EU         = "°C"

' Add an OPC UA driver
Application.CreateFile PRJ, "IODrv.UaDriver", "DrvOpcUa", , False, False
Dim ua : Set ua = Application.GetObject("DrvOpcUa")
ua.EndPointURL = "opc.tcp://server.example.com:4840"
ua.SecurityMode = 1   ' 1 = usmNone (confirmado 2026-06-11; produção: 3 = usmSignAndEncrypt). Enums completos em elipse-driver-opcua
ua.UserName = "operator"
ua.Password = "senhaInicial"

Dim sub_ : Set sub_ = ua.AddObject("UaSubscription", True, "Sub01")
sub_.Scan = 1000

Dim uaTag : Set uaTag = sub_.AddObject("UaTag", True, "Pressao01")
' ⚠️ UaNodeId é um OBJETO (dispatch), NÃO string — setar sub-propriedades:
Dim nid : Set nid = uaTag.UaNodeId
nid.String = "PressaoTanque01"   ' .String força Type=1 (nitString)
nid.NamespaceIndex = 2           ' o ns= (depois do identificador)
uaTag.AllowRead = True
' Detalhes (Numeric/GUID/Opaque, parser de "ns=N;t=id", gotcha CSV) → [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md)
```

---

## 🔌 Gotchas de integração por driver

> Quirks de integração no E3 e armadilhas de sintoma silencioso, por driver.

### Modbus (`Modbus.dll` master / `ModbusSlave.dll`)
- 🔴 **Addressing `from 1` (default) = CAUSA #1 de valores-LIXO com Quality BOA (192).** Comunica OK mas TODOS os valores errados ⇒ quase sempre é addressing, **NÃO byte-order** (`ModiconModbus.Olderaddr=0` p/ devices 0-based). ⚠️ **Byte-order é red-herring:** só aplique swap se os 32-bit continuarem trocados DEPOIS de acertar o addressing (`.b2` pode "falsamente" resolver, mascarando o off-by-one).
- ⚠️ **Clamp no endereço 0:** item `hr0`/`di0` criado com o driver em `from 1` é clampado p/ 1 → continua errado MESMO após trocar p/ `from 0`. **Re-digite os itens de endereço 0** (itens ≥1 auto-corrigem).
- 🔴 **`N2` (Config Numérica) é uma OPERAÇÃO (template), NÃO a função Modbus** — não escreva `N2=03`. A numeração N2↔tipo NÃO é universal (vem do `ConfigFile`; o CLONE importa a da FONTE). Descasamento ⇒ dado errado com Quality BOA; sintoma clássico: **float lido como Word** (só a palavra alta). Fix: editar `ModiconModbus.ConfigFile` (bloco `[Functions]`) dentro do `ExtraConfig`.
- 🔴 **Driver criado 100%-script (`CreateFile`+`DriverLocation`, sem GUI) tem `ExtraConfig` VAZIO e continua vazio após `SaveAll`** ⇒ a **FONTE do clone tem de estar configurada** (GUI OU um `ExtraConfig` atribuído); **não dá p/ clonar de driver recém-criado**. (Ver §`ExtraConfig` acima p/ o padrão clone/vetor-completo.)
- ⚠️ **Evite RTU/ASCII encapsulado em TCP;** se inevitável, habilite "Reconnect after Timeout" (RTU não tem controle de transação → confunde frames atrasados). **Auto-Demotion** isola slaves que não respondem (não atrasam a varredura dos demais).
- **ModbusSlave (app = Escravo):** leitura por **callback** — modo string `Item="CB:R<end>"`, modo numérico `Item="CB"` com `N1`=Slave ID (o N1 **não** recebe `CB`) = retorno imediato quando o Mestre escreve, tratado no `OnRead` do Tag. `UseMemBase1` = base 0 (hardware) vs 1 (usuário). Buffer perde eventos → "Hold latest data" + coletar no `OnRead` + desabilitar DeadBand/ScanTime do Hist.
  - Chaves `ModbusSlave.*` (ModbusSlave v3.1.7): `UseModbusTCP` (MBAP x RTU/ASCII sobre Ethernet), `MB_Protocol` (RTU/ASCII serial), `UseSlaveID` (lista de IDs atendidos; vazio = todos), `UseMemBase1`, `UseBuffMemory`+`DataPerRegister` (FIFO por registrador) e `HoldLatestData`. Endereço no modo string: `Device="<SlaveID>"`, `Item="[CB:]R<1..65535>[.tipo][.swap]"` com N1..N4 = 0; no numérico `N2` = ByteOrder×100 + DataType. 🔴 Framing e lista de Slave IDs são fixados na criação: mudar por tag em runtime **não** aplica — recarregue o driver.
- Log `.etl` (`IOSERVER`): `Driver load failed!` = bitness/DLL errada; `instance created`+`Driver start failed!` = config INCOMPLETA (faltam chaves `IO.*`); `Driver Running!` = OK.

### Siemens MProt (`MProt.dll` — S7-200/300/400/1200/1500, VIPA)
- 🔴 **ISOTCP/ISOTCP243: TODO Tag exige `N1`(ou `B1`)=0 E `Default Slave Address=0`** — senão Quality=Bad SILENCIOSO em TODOS os tags (vale p/ `ParamItem` e numérico).
- ⚠️ **`ExtraConfig` do MProt é OPACO** (por-driver, ≠ do Modbus que é legível) → serve p/ CLONAR de um MProt já configurado ou backup/restore, NÃO p/ setar campos por nome. Props MProt-específicas (Protocol/SourceTSAP/Rack/Slot) **não estão no manual → não são scriptáveis por nome de forma confiável**: GUI primeiro (Path C) OU pares (nome,valor) via `IO.SetConfigurationParameters` (única via de reconfig de IP/serial em RUNTIME; exige Offline; bloco inteiro). Ciclo: `Write -1,0,0,4,0` (Offline) → `Write -1,0,0,3,arr` → `Write -1,0,0,4,1` (Online).
- ⚠️ **Online OK ≠ camada física pronta** → cheque `IO.PhysicalLayerStatus=2` antes de comunicar.
- **`LSB First`** (tipo 33/`RW`) = ordem dos BITS invertida ≠ **byte less-sig first** (tipo 43/`SW`) = ordem dos BYTES. REAL não tem variante LSB First.
- **Redundância CPU (Hot-Standby):** Backup 1/2/3 (IP+Rack+Slot+TSAP); tenta Main→Backup 1→2→3; switchover manual `IO.Ethernet.IPSelect`=0/1/2/3; por watchdog (tag BIT que muda; parado > período → troca IP). 🔴 Até a MProt v4.0.8, no switchover o driver podia mandar o pedido de conexão ao IP novo com o **TSAP de destino do IP antigo** (buffer da conexão anterior) → desconexão intermitente; a partir da **v4.0.9** ele confere o TSAP de destino contra o IP novo antes de conectar. Para o Backup usar o próprio Rack/Slot, **`N1`/`Default Slave Address` têm de ser 0** — diferente de 0, o driver usa esse valor como Rack/Slot fixo no Principal e no Backup. Tags de Extra Connections (`MProt.IO.PhysicalLayerStatus`/`IPSelect`/`IPSwitch`, N2=-2) só quando `Extra Connections>0`.
- **TIA Portal Importer (V16–V20) = checkpoint GUI-only;** cada tag entra `ParamDevice=0`; `LReal`/`ArrayDB`/`InstanceDB` são IGNORADOS. Strings-lixo após upgrade de <v2.10 → "Keep support for legacy strings".
- Limites: NÃO suporta USB PPI/MPI nem placas CP5611 (use S7Functions ou OPC do SIMATIC.NET); `EnableReadGrouping` com AI+AQ combinados falha pré-v2.4.1. MPI com o conversor RS232-MPI da Tecnatron só comunica a partir da MProt **v2.04**: antes o driver usava o endereço do nó como SAP local e o adaptador rejeitava os frames (os adaptadores Siemens não conferem esses bytes).
- **SOE:** todos os valores de um evento do MESMO tipo (1 DB = 1 tipo); áreas 90(Coleta)/91(Controle) só no nível lógico (protocolo = DA_V=9); coletar no `OnRead` do bloco → Historian com o TimeStamp do bloco.

### Siemens S7CommPlus
- 🟢 **`ExtraConfig` montado DO ZERO comunicou** — com as chaves extraídas da DLL do driver.
- 🔴 **Senha = chave `*S7CommPlus.Password` (COM asterisco).** A chave sem asterisco (`S7CommPlus.Password`) é **ignorada** em silêncio.

### IEC 61850 (`IEC61850.dll`, cliente MMS)
Referência: manual do driver **v3.0.59** e o PIXIT que o acompanha.
- 🔴 **Endereço:** `ParamDevice = "Servidor:LD"` (ex.: `"SIM:SIMLD0"`) e `ParamItem = "LN$FC$Data$Atributo"` (ex.: `"GGIO1$MX$AnIn1$mag$f"`, `"GGIO1$ST$Ind15$stVal"`). Medido no Power x64 7.0.699 com o driver 3.0.59: o formato `SIMLD0/GGIO1.AnIn1.mag.f[MX]` (ParamDevice vazio) é recusado na partida com `IOParseTag failed - error(8004E007) IO_E_INVALIDITEM` no `.etl`, e a tag fica com Quality 28. Esse erro não some reiniciando o driver.
- **Cache do modelo:** informe uma pasta em `IEC61850.LDPath`. Na 1ª partida o driver lê o modelo do IED e grava `SERVIDOR_LD.LD` lá (ex.: `SIM_SIMLD0.LD`, com cada atributo e o seu FC). Nas partidas seguintes ele lê esse arquivo. Para saber em que fase está, crie uma tag com `ParamDevice = "SIM"` e `ParamItem = "ServerStatus"`: 5 = processando LDs, 7 = finalizado OK.
- 🔴 **O timestamp chega em UTC** (medido: MX lido às 14:14 locais veio com 17:14 em UTC-3). O padrão IEC 61850 sempre usa UTC. Para aplicar o fuso e o horário de verão do computador, marque **Apply Local Offset to Timestamps** (aba Geral) ou, por `ExtraConfig`, use a chave **`IEC61850.ApplyLocalTime`** (BYTE; `1` = horário local). Medido: com `1`, o MX passou a vir com a hora local e o ST também recuou 3 h. Sem essa opção, um E3Chart em tempo real com `UseTimeStamp = True` fica em branco: os pontos caem 3 h no futuro. Veja [`elipse-e3chart`](../elipse-e3chart/SKILL.md).
- **Qualidade = byte OPC (`QQSSSSLL`) montado a partir do `q` do IEC 61850** (PIXIT, item Sr6):

  | Quality | `q` do IEC 61850 |
  |---|---|
  | 192 | Good |
  | 196 | Good + Substituted ou OperatorBlocked |
  | 0 | Invalid; Invalid + Overflow |
  | 4 | Invalid + OutOfRange ou BadReference |
  | 12 | Invalid + Failure |
  | 16 | Invalid + Oscillatory |
  | 20 | Invalid + OldData |
  | 64 / 68 / 80 / 84 | Questionable: sem detalhe / OldData / OutOfRange, Oscillatory, Inaccurate ou Inconsistent / Overflow |

  A partir do driver **v3.0.45**, a `TimeQuality` do `t` também entra: estampa inválida = **216**, Clock Failure = **220**, Clock not Synchronized = **224**. Polling sem resposta por timeout = qualidade ruim.
- **Escrita** = `SetDataValues`: atribuir a uma tag mapeada num item do IED grava direto. Pontos **FC=SP** (`SPG.setVal`, `ASG.setMag.f`) não são de controle (`Operate`/CO): são ajustes.
- 🔴 **Pontos FC=SP (ajustes) não têm `q`/`t`** e não entram em dataset: no `.LD`, `GGIO1$SP$AnSet15$setMag$f` aparece sem `$q`/`$t`, ao contrário do `GGIO1$MX$AnIn1`. Como estão fora de qualquer report, **só são lidos com `IEC61850.PollTags = 1`** (opção *Poll Tags not found in any Report*, aba Reports). Sem essa opção, a tag fica em **Quality 28** (`IQ_BAD_OFFSCAN`) e sem valor. Medido no driver 3.0.59 com o Power x64 7.0.699:
  - com `PollTags = 1`, `GGIO1$SP$AnSet15$setMag$f` e `GGIO1$SP$SetInd1$setVal` chegam com o **valor certo e Quality 16**, com e sem `AllowWrite`;
  - o timestamp fica no instante da 1ª leitura e não anda;
  - MX e ST do mesmo IED ficam em 192;
  - o endereço sem FC (`GGIO1$AnSet15$setMag$f`) continua em 28.

  Com Quality 16, um Display ligado ao ponto mostra "???". Para exibir o ajuste ou ligar uma medida do Power, leia uma tag interna que guarda o valor (por exemplo, copiada por script).
- **Licença:** sem o driver IEC 61850 na hardkey, o `E3IoServer` registra `E00103 ... E3_E_NO_FREE_LICENSES` e `Driver load failed!`, e as tags ficam com Quality **28**. Isso não é erro de configuração.

### OPC UA (`UaDriver`) / OPC DA (`OPCDriver`) — objetos INTERNOS do E3 (NÃO drivers de catálogo)
> 🔵 **São nativos do E3, não DLLs externas.** O genérico está na §"OPC UA — `UaDriver`" acima; o **aprofundado fica na skill [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md)**: 🔴 `UaNodeId` é OBJETO dispatch (NÃO string) — sub-props `.Type`/`.NamespaceIndex`/`.String`…; `UaNodeId` ≠ `ItemID`; CSV NÃO carrega o NodeID (use VBScript); browse GUI-only (driver conectado); `UaElementBlock.Index` 0-based; enums; redundância `EndpointURL2`/`SwitchServers`.

---

## Common gotchas

| Symptom | Cause | Fix |
|---------|-------|-----|
| Tag shown in **red** in the Driver Manager | Communication error | Check Driver Manager "Estado" column; ensure server is responding |
| All tags return error in one IOServer | One driver in the Pool failed (Pool grouped them) | Set `DisableIOServerPool=True` on critical drivers OR reduce Drivers/Processo |
| Tags work in Studio test but not in runtime | Driver not Pool-compatible (IOKit < 2.0.6) | Update driver DLL OR set `DisableIOServerPool=True` |
| `WriteFeedbackMode` change has no effect on OPCDriver | Cannot be changed while driver is active | Deactivate driver, change, reactivate |
| E3Run ends unexpectedly when a driver is deactivated/reactivated while tag events rewrite `N4` (builds up to 7.0.679) | The tag scripts were still running | Up to 7.0.679: stop the tag scripts before deactivating the driver; from 7.0.680 the operation fails as driver offline |
| E3Run ends unexpectedly when a script deactivates I/O Tags while their driver is being activated/deactivated (builds up to 7.0.680) | Tags and driver deactivated at the same time | Up to 7.0.680: do not deactivate the driver's Tags right after an `Activate` of the driver; from 7.0.681 the combination is accepted |
| `Activate`/`Deactivate` from script "does nothing" | The call was refused (`0x8004F018`, 7.0.681+) and `On Error Resume Next` hid it | Check `Err.Number` right after the call; see "Watchdog de thread parada" section, item on refusals |
| Shared drivers don't connect together | Configurations differ between shared drivers | Make ALL P-params and base configs identical |
| Scaling gives weird values | `EnableScaling=False`, or limits inverted | Confirm `EnableScaling=True`; check `DeviceHigh > DeviceLow` and `EUHigh > EULow` |
| Event-reported tags miss events | `EnableDeadband=True` filters close values | Set `EnableDeadband=False` on event-reported tags |
| Trying to `CreateFile` a XControl/XObject definition | Not in the ClassName table — not supported via design-time API | Create ElipseX definitions via Studio UI (see [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)) |

---

## Event-reported tags

For event-driven data (SOE — Sequence of Events, mass-memory dumps, alarms from the device):

1. Set `EnableDeadband = False` on the tag
2. Use the `OnRead` event of the tag/block to accumulate values
3. To log every event: associate with a `Hist` object (with `ScanTime=0` and `DeadBand=0`) and call `WriteRecord` in `OnRead`

```vb
Sub Tag1_OnRead()
    ' Cada evento dispara este script com Value/TimeStamp/Quality preenchidos
    Application.GetObject("Hist1").WriteRecord
End Sub
```

---

## Notas

### `OPCDriver.Compatibility` numeric enum — ✅ confirmado

`OPCCompatibilityModes`: **`0`=AnyVersion, `1`=Version10A, `2`=Version20** (modo de compatibilidade OPC DA). Versões anteriores desta skill marcavam como "não confirmado" — agora validado.

---

## Histórico

| Topic |
|-------|
| `UseStringAddressing` → `ParamDevice`/`ParamItem` |
| `OnCommErrorEx` event + `ErrorInfo` object |
| Write with string params (POSTPONED — not implemented) |
| `WriteSyncMode` parameter in `Write`/`WriteEx` |
| `WriteFeedbackMode` enum (`wfWaitNextRead`, `wfImmediateReadAfterWrite`, `wfTrustWriteSuccess`) |
| `AdviseType` enum (`AlwaysInAdvise`, `AdviseWhenLinked`) |
| `atDefault (-1)` + `DefaultAdviseType` nos drivers + opção de Domínio `DomainIOTagsAdviseFromDriver`; constantes renomeadas para `at*` (7.0.644) |
| OPC DA: mudança de advise com o servidor fora passa a valer na reconexão (7.0.644) |
| IOServer Pool doc + behavior table |
| Watchdog do E3IoServer: um por processo, `StallTimeoutSec`, E00501 cita o driver que parou (7.0.595) |
| `IODrv.UaDriver` in `CreateFile` ClassName table |
| Water classes in `CreateFile` ClassName table |
