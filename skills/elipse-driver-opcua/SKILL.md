---
name: elipse-driver-opcua
description: >
  Elipse E3/Power UaDriver — CLIENTE OPC UA (servidor: elipse-ua-server). CreateFile
  "IODrv.UaDriver"; UaSubscription/UaTag/UaTagBlock. 🔴 `UaNodeId` e OBJETO dispatch, NAO
  string: `tag.UaNodeId="ns=2;s=x"` = 0xD Type mismatch — use as sub-props
  (`.String`, `.Numeric`...) + `.NamespaceIndex` no fim. 🔴 `UaNodeId` (NodeID) e
  DISTINTO de `ItemID` (browse path); so `ItemID` NAO registra o tag e NAO da erro (Quality 28,
  DataType -1). Conserta com `RefreshUaNodeIds()` (driver
  CONECTADO; ≥7.0.654 só runtime, NAO persiste). 🔴 Retorno: ate 7.0.668 inteiro 1 (sucesso ate
  sem ItemID); ≥7.0.669 True/False. Use `If ok Then`, NUNCA `= True`; True NAO
  garante que resolveu e caminho que nao resolve grava ns=0 sobre NodeId bom. Use 127.0.0.1,
  NAO localhost. OnTagRead/Write só com EnableDriverEvent=True.
  usmNone=1 (NAO 0). Log do importador: UABROWSE (≥7.0.644). Triggers: "OPC UA", "UaDriver", "EndpointURL",
  "Selecao Multipla de Tags", "RefreshUaNodeIds", "ItemID sozinho nao registra", "retorno 1 ou True",
  "UABROWSE".
metadata:
  type: reference
---

# Elipse E3 / Power — Driver OPC UA Cliente (`UaDriver`)

Driver que faz o E3/Power se conectar como **CLIENTE** a um servidor OPC UA externo (CLP, gateway, simulador, outro SCADA) e consumir seus nós (tags). Família **IODriver** (IOKit).

> **Companion skills:**
> - [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) — **fundação** `IODriver`/`IOTag`/`IOBlock` + scaling + `AdviseType` + `WriteFeedbackMode` + `OnCommErrorEx` + Pool/ShareServer. **Leia primeiro.** A seção genérica de UaDriver vive lá; esta skill aprofunda o **fluxo de browse/import** e os enums específicos.
> - [`elipse-ua-server`](../elipse-ua-server/SKILL.md) — **lado OPOSTO**: o E3 como SERVIDOR OPC UA expondo SUAS tags p/ clientes externos. `ExposeToOpc` faz a ponte. Cross-link bidirecional.
> - [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) — linkar os UaTags importados a DrawString/DrawRect/etc. em Tela (`Links.CreateLink`).
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — `CreateFile` + `AddObject` + Path C híbrido (o browse/import é checkpoint GUI).
> - [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) — Quality/TimeStamp/WriteEx dos tags resultantes.

---

## 🎯 WORKFLOW CANÔNICO (a ordem importa!)

O ponto que confunde: **você não consegue browsear os tags do servidor sem o driver estar CONECTADO**. A ordem correta é:

```
1. [SCRIPT/GUI]  Criar o UaDriver (CreateFile "IODrv.UaDriver")
2. [GUI/SCRIPT]  Configurar EndpointURL + segurança + (opcional) UserName/Password
3. ► [GUI] ◄     ATIVAR / RODAR o driver  → ele estabelece a sessão OPC UA
                 (no Studio: o driver conecta; ServerState deve ir p/ ussRunning)
4. ► [GUI] ◄     BROWSE: botão direito no driver/Subscription → "Importar Tags"
                 → abre "Seleção Múltipla de Tags OPC UA" (navega o address space)
5. ► [GUI] ◄     Multi-selecionar os nós desejados → OK → viram UaTags sob a Subscription
6. [SCRIPT/GUI]  Linkar os UaTags em Tela (Associações / Links.CreateLink)
```

> 🔴 **Por que "rodar primeiro":** o browse lê o **address space ao vivo** do servidor (a árvore `Objects/Types/Views`). Sem sessão ativa, a janela de seleção vem vazia ou dá erro de conexão. É um **checkpoint GUI-only** (Path C híbrido) — não há método VBScript que faça o browse+import automaticamente; o que o script faz é criar `UaTag` setando as **sub-propriedades de `UaNodeId`** (o `ItemID` sozinho **não registra nada** — gotcha abaixo).

> 💡 **Atalho quando você JÁ tem os NodeIDs** (ex: documentados pelo fornecedor do CLP): pule o browse e crie os UaTags direto via script, setando as **sub-propriedades de `UaNodeId`** (ver "Criação programática"). O browse é a conveniência p/ descobrir os NodeIDs.

> 🔴 **Setar só o `ItemID` NÃO cria o tag no servidor — e não dá erro nenhum.** Com o `UaNodeId` vazio o driver simplesmente pula o item, então não há `CreateItems`, não há assinatura e nada aponta para o tag. Sintomas no log: **nenhuma** linha `ADD <driver>.<assinatura>` no IOData, `ActiveSubscriptions=0` e `Publish failed! ... 'There is no subscription available for this session.'`. Se você só tem o **caminho de browse**, sete o `ItemID` e chame **`RefreshUaNodeIds()` com o driver conectado** (seção própria abaixo) — é ele que resolve caminho → NodeID. **É comportamento de projeto (desde o E3 5.6):** quem identifica o item é o `UaNodeId`; o `ItemID` é rótulo/caminho de browse e só o `RefreshUaNodeIds()` (ou *Atualizar os Ids* no Studio) o converte em NodeID.

> 🔴 **Bulk via CSV: o NodeID só vai a partir do 7.0.87.** Desde esse build o export/import do driver (Studio → Exportar/Importar) leva a coluna **`UaNodeId`** na notação XML da norma (`ns=2;s=MinhaTag`, `i=2045`, `ns=1;g=<guid>`, `ns=1;b=<base64>`). **Até o 7.0.86** o `UaNodeId`, por ser campo dispatch, **não era exportado no `.csv`** — a migração por CSV perdia o NodeID (ficava só o `ItemID`); nesses builds crie as tags em massa por **VBScript** (sub-propriedades de `UaNodeId`) — detalhe na "Criação programática" abaixo.

---

## Estrutura de objetos

```
UaDriver                       EndpointURL, SecurityMode, SecurityPolicy, UserName/Password,
  │                            Timeouts, PublishLimit, MaxNodesPerClientCall, ServerState (R/O)
  └── UaSubscription           "Assinatura1" — Scan (varredura, ex 1000 ms), RealScan, Enable
        ├── UaFolder           organizador (espelha Objects/Memoria/... do servidor)
        ├── UaTag              UaNodeId = NodeID (é ele que registra o tag no servidor),
        │                      ItemID = caminho de browse, DataType, AllowRead/Write,
        │                      Write()/WriteEx(), EnableDriverEvent
        └── UaTagBlock
              └── UaElementBlock
```

Exemplo real (simulador de CLP em FreeOpcUa): `DriverUA1 → Assinatura1 (Scan 1000) → Objects/Memoria → {setpoint, alarme_geral, bomba_DWord, temperatura, vazao, bomba_ligada, contador_pecas}`, cada um com NodeID `ns=2;s=<nome>`.

---

## A janela "Seleção Múltipla de Tags OPC UA" (o browse)

Aberta via botão direito no driver (ou Subscription) → **Importar Tags** (com o driver ativo). Mostra a árvore do **address space** do servidor:

| Nó raiz | Conteúdo |
|---------|----------|
| **Objects** | onde ficam as tags de processo (ex: `Objects/Memoria/temperatura`). É daqui que você importa |
| **Types** | definições de tipos do servidor (geralmente não se importa) |
| **Views** | views configuradas no servidor (se houver) |
| **Server** | nós de diagnóstico padrão OPC UA (ServerStatus, etc.) |

**Multi-seleção:** marque a pasta (ex `Memoria`) ou nós individuais → **OK** → cada nó vira um `UaTag` sob a Subscription, com o `ItemID` já preenchido com o NodeID correto. ✅ Sem digitação manual = sem erro de NodeID.

🩺 **"A variável não aparece" / "não deixa selecionar" → leia o log do diálogo (a partir do 7.0.644).** O diálogo (o mesmo do **Importar Tags**, filtro **Read|Write 0x03**, e da inclusão de campos UA no **E3Query**, filtro **HistoryRead 0x04**) grava no `.etl`, módulo **`UABROWSE`**:
- a cada nó expandido, um **resumo** com o pai (nome exibido + NodeId) e as contagens `Nodes` / `Objects` / `Variables` / `OtherClass` / `NotSelectable` — `OtherClass` = nós que o servidor devolveu e a árvore **não mostra** (Method, ObjectType…);
- ao clicar numa variável que não passa no filtro, **uma** linha `Browse '<pai>' : variable not selectable: '<nome>' Access=HistoryRead (0x04) DialogFilter=Read|Write (0x03)` — o `Access` é o **UserAccessLevel** recebido.

Assim dá para separar "o servidor não devolveu o nó" (`Nodes` menor que o esperado) de "o nó veio, mas o usuário só tem acesso histórico" (ícone de histórico + `Access=HistoryRead`) sem precisar de outro cliente UA. Só diagnóstico: árvore, OK e importação não mudaram. Até o 7.0.643 o diálogo não registra nada. Para ler, exporte o log com `eeLogExport -s <arquivo.etl> -d <pasta> -qn`. Validado no E3 7.0.669 x64/x86.

---

## `UaNodeId` (NodeID) — a propriedade-chave do UaTag

A propriedade **`UaNodeId`** do UaTag/UaTagBlock carrega o **NodeID OPC UA** — é o que identifica o nó no servidor. Formato `ns=<namespace>;<tipo>=<identificador>`:

| Forma | Exemplo | Tipo de identificador |
|-------|---------|----------------------|
| **`s`** (string) | `ns=2;s=setpoint` | string — **mais comum** (FreeOpcUa, Unified Automation) |
| `i` (numeric) | `ns=2;i=1037` | inteiro — comum em CLPs Siemens/B&R |
| `g` (guid) | `ns=3;g=09087e75-8e5e-499b-954f-f2a9603db28a` | GUID |
| `b` (opaque) | `ns=4;b=M/RbKBsRVkePCePcx24oRA==` | base64/byte string |

- **`ns=<n>`** = índice do namespace no servidor. ⚠️ Pode **mudar** entre servidores (e até entre restarts) — ver `RefreshUaNodeIds()` e o gotcha de redundância.
- O identificador `s=` pode ser **hierárquico com pontos** (ex: `ns=2;s=Demo.History.DoubleWithHistory`) — o ponto é parte da string, não separador.

### 🛠️ Editor estruturado do NodeID (botão `...` no `UaNodeId`)

No painel de Propriedades, clicar no `...` ao lado de `UaNodeId` abre o diálogo **"NodeID"** com **3 campos** — a forma GUI de montar/editar o NodeID sem digitar a string crua:

| Campo do diálogo | Mapeia para | Exemplo |
|------------------|-------------|---------|
| **Namespace** (spinner numérico) | o `ns=<n>` | `2` |
| **Tipo** (dropdown) | a letra do identificador | **String** (`s`) · Numeric (`i`) · GUID (`g`) · ByteString/Opaque (`b`) |
| **Valor** | o identificador | `Demo.History.DataLoggerActive` |

→ monta `ns=2;s=Demo.History.DataLoggerActive`. **Trocar o Tipo p/ Numeric** muda a montagem p/ `ns=2;i=<valor>`, etc. Útil quando o fornecedor te dá o NodeID em partes (namespace + identificador) em vez da string pronta.

> ❌ **NÃO existe "colar a string montada" por script:** `tag.UaNodeId = "ns=2;s=Demo.History.DataLoggerActive"` levanta **`0xD` "Type mismatch"** (medido no 7.0.594) e o NodeID fica **vazio** — a propriedade recebe um objeto `IE3UaNodeId`, não uma string. ⚠️ Não é um erro *silencioso*: é o `On Error Resume Next` dos installers que o engole — capture `Err.Number` na MESMA linha e você o vê. O diálogo dos 3 campos é a conveniência **GUI**; por script use as **sub-propriedades** (`.String`/`.Numeric`/`.GUID`/`.Opaque` + `.NamespaceIndex` no fim) — ver §"`UaNodeId` é um OBJETO dispatch".

> 🔑 Lembre da distinção (confirmada por screenshot): **`UaNodeId`** = o NodeID (`ns=2;s=...`) · **`ItemID`** = o caminho de browse (`/Objects/2:Demo/2:History/2:DataLoggerActive`). Importar via browse preenche AMBOS; ao criar/editar via script ou diálogo, o que importa pra resolução é o `UaNodeId`.

### `ItemID` (path de browse) — browse names namespace-qualified

O **`ItemID`** (caminho de browse, ≠ `UaNodeId`) usa `/` como separador e cada browse name pode vir **prefixado pelo índice de namespace** `<ns>:`:

```text
DriverUA2 (Unified Automation C++ Demo Server):
  ItemID    = /Objects/2:Demo/2:History/2:DoubleWithHistory
  UaNodeId  = ns=2;s=Demo.History.DoubleWithHistory

DriverUA1 (FreeOpcUa, simulador de CLP):
  ItemID    = /Objects/Memoria/setpoint      (browse names sem prefixo ns)
  UaNodeId  = ns=2;s=setpoint
```

O `2:` antes de cada nó (`2:Demo`) indica que aquele BrowseName pertence ao namespace 2. Servidores diferentes formatam isso de formas distintas — **deixe o browse preencher**; não monte o ItemID na mão. ⚠️ Vale também para o caminho "`ItemID` + `RefreshUaNodeIds()`": o Refresh só resolve se o path estiver **exatamente** no formato que AQUELE servidor espera — se o fornecedor documentou o caminho, confira o prefixo `<ns>:` de cada nó antes de confiar.

### ✅ Server-agnostic — validado em 2 servidores distintos (2026-06-11)

Mesmo driver/workflow/enums funcionam idênticos em servidores OPC UA diferentes:

| Driver | Servidor | EndpointURL |
|--------|----------|-------------|
| DriverUA1 | **FreeOpcUa Python Server** (simulador de CLP) | `opc.tcp://servidor-plc:4840` |
| DriverUA2 | **Unified Automation C++ SDK Demo Server** v1.7.7 | `opc.tcp://servidor-ua:48010` |

Os 8 enums (SecurityMode, SecurityPolicy, ExposeToOpc, ServerState, WriteFeedbackMode, WriteValueMode, AdviseType, DataType) deram **os mesmos valores** nos dois — são do **driver E3**, não do servidor. A porta padrão varia por servidor (20501, 48010, 4840…); confirme no fornecedor.

---

## Propriedades do `UaDriver` (confirmadas via screenshot 2026-06-11)

| Propriedade | Exemplo / valor | Notas |
|-------------|-----------------|-------|
| `EndpointURL` | `opc.tcp://servidor-plc:4840` | endpoint do servidor (`opc.tcp://host:porta/caminho`); 🔴 use `127.0.0.1` ou o nome/IP real, **não `localhost`** (ver Troubleshooting) |
| `EndpointURL2` | (vazio) | servidor alternativo p/ redundância (v7.0+) — ver io-drivers |
| `ActiveServer` (R/O) | mostra qual endpoint está em uso | |
| `UserName` / `Password` | (vazio = Anonymous) | autenticação por usuário |
| `TimeoutCall` | `10000` ms | timeout de chamada RPC |
| `TimeoutConnection` | `10000` ms | timeout de estabelecimento de conexão |
| `TimeoutSession` | `600000` ms | keep-alive da sessão |
| `PublishLimit` | `5` | limite de publish da subscription |
| `MaxNodesPerClientCall` | `0` (= sem limite) | batching de nós por chamada OPC UA |
| `OverrideEndpointURLHost` | `False` | força o host do EndpointURL (útil quando o servidor anuncia um hostname interno inacessível) |
| `Count` | nº de filhos | |
| `IsObjectActive` (R/O) | `True` | driver ativo |
| `ServerState` (R/O) | `0 - ussRunning` | estado reportado pelo servidor (enum `uss...` — ver abaixo) |
| `IsAlarmArea` | `False` | |
| `WriteFeedbackMode` | `1 - wfImmediateReadAfterWrite` | herda da família IODriver (ver io-drivers) |
| `WriteValueMode` | `1 - wvmValueOnly` | |
| `ExposeToOpc` | `0 - eeUseParentConfig` | expõe via Servidor OPC UA do E3 — ver elipse-ua-server |

> **`OverrideEndpointURLHost`** é gotcha comum: servidores que anunciam o próprio hostname (ex: `opc.tcp://DESKTOP-XYZ:4840`) quebram quando você conecta por IP. Marque `True` p/ forçar o host que você digitou no `EndpointURL`.

---

## Enums — ✅ confirmados via dropdowns do Studio (2026-06-11)

Todos lidos diretamente dos dropdowns do painel de Propriedades. Prefixos incluídos.

### `SecurityMode` (prefixo `usm`) — começa em **1** (não há 0!)
| Valor | Constante | Significado |
|-------|-----------|-------------|
| `1` | `usmNone` | sem segurança |
| `2` | `usmSign` | mensagens assinadas |
| `3` | `usmSignAndEncrypt` | assinadas + criptografadas (produção) |

> 🔴 **Refuta `elipse-io-drivers`:** o exemplo de lá usava `SecurityMode = 0 ' None` — **ERRADO**. None = **1**. Corrigido.

### `SecurityPolicy` (prefixo `usp`) — começa em **1**
| Valor | Constante |
|-------|-----------|
| `1` | `uspNone` |
| `2` | `uspBasic128Rsa15` (deprecated) |
| `3` | `uspBasic256` (deprecated) |
| `4` | `uspBasic256Sha256` |
| `5` | `uspAes128_Sha256_RsaOaep` |
| `6` | `uspAes256_Sha256_RsaPss` |

### `ExposeToOpc` (prefixo `ee`)
| Valor | Constante | Significado |
|-------|-----------|-------------|
| `0` | `eeUseParentConfig` | herda do pai (default) |
| `1` | `eeExpose` | expõe via Servidor OPC UA do E3 |
| `2` | `eeExposeAsReadOnly` | expõe somente leitura |
| `3` | `eeDontExpose` | não expõe |

> 🔴 **Refuta DUAS skills:** `elipse-io-drivers` E `elipse-ua-server` diziam `UseParentConfig=-1` / `DontExpose=0`. **ERRADO** — real: `eeUseParentConfig=0` / `eeDontExpose=3`. Corrigido em ambas.

### `ServerState` (R/O, prefixo `uss`)
| Valor | Constante | | Valor | Constante |
|-------|-----------|-|-------|-----------|
| `-1` | `ussNotConnected` | | `3` | `ussSuspended` |
| `0` | `ussRunning` | | `4` | `ussShutdown` |
| `1` | `ussFailed` | | `5` | `ussTest` |
| `2` | `ussNoConfig` | | `6` | `ussCommunicationFault` |
| | | | `7` | `ussUnknown` |

### `WriteFeedbackMode` (prefixo `wf`)
| Valor | Constante |
|-------|-----------|
| `0` | `wfWaitNextRead` |
| `1` | `wfImmediateReadAfterWrite` |
| `2` | `wfTrustWriteSuccess` |

### `WriteValueMode` (prefixo `wvm`) — existe no UaDriver E no UaTag
| Valor | Constante |
|-------|-----------|
| `0` | `wvmDefault` (no UaTag = herda do driver) |
| `1` | `wvmValueOnly` |
| `2` | `wvmValueQualityTimestamp` |

---

## Propriedades + enums do `UaTag` (filho da Subscription)

Confirmado via screenshot do UaTag `setpoint`:

| Propriedade | Valor exemplo | Notas |
|-------------|---------------|-------|
| `ItemID` | `/Objects/Memoria/setpoint` | **caminho de browse** (path no address space) |
| `UaNodeId` | `ns=2;s=setpoint` | **o NodeID real** — distinto do ItemID! |
| `DataType` | `10 - udtFloat` | enum `udt...` abaixo |
| `Value`/`RawValue`/`Quality`/`TimeStamp` | 75 / 75 / 192 / ... | Quality 192 = Good |
| `AllowRead`/`AllowWrite` | True / True | |
| `AdviseType` | `1 - AdviseWhenLinked` (Domínio antigo) · `-1 - atDefault` (Domínio novo, ≥7.0.644) | enum abaixo; o valor de nascimento depende do Domínio |
| `SyncWrite` | False | escrita síncrona |
| `EnableDriverEvent` | False | se `True`, disparos de leitura/escrita desta tag acionam os eventos `OnTagRead`/`OnTagWrite` do **UaDriver** (ver abaixo). Default False — habilitar por tag |
| `EnableScaling`+`DeviceLow/High`+`EULow/High`+`EU` | scaling linear | igual io-drivers |

> 🔑 **Gotcha — `ItemID` ≠ `UaNodeId`:** no UaTag, **`ItemID`** = caminho de browse (`/Objects/Memoria/setpoint`) e **`UaNodeId`** = NodeID OPC UA real (`ns=2;s=setpoint`). **Propriedades distintas.** Importar via browse preenche as duas; ao criar via script setar o `UaNodeId` (NodeID) — ver "Criação programática".

### `AdviseType` (UaTag) — confirma io-drivers ✓
| Valor | Constante |
|-------|-----------|
| `-1` | `atDefault` — segue o `DefaultAdviseType` do `UaDriver` (≥7.0.644) |
| `0` | `atAlwaysInAdvise` (antes do 7.0.644: `AlwaysInAdvise`) |
| `1` | `atAdviseWhenLinked` (antes do 7.0.644: `AdviseWhenLinked`) |

- `UaDriver.DefaultAdviseType` (padrão `0`) aceita só `0`/`1`; recusa `-1` (erro 5). Mudá-lo em runtime reavalia em lote só as tags em `-1`, numa chamada fatiada pelo `MaxNodesPerClientCall`.
- A tag recusa `3` por script. Internamente o advise da UaTag ocupa 2 bits e `3` é o padrão de bits do `atDefault`, mas não é valor aceito pela propriedade.
- Até o 7.0.643, mudar o `DefaultAdviseType` com o **servidor UA fora** se perdia na reconexão (as tags em `-1` voltavam no padrão anterior). Corrigido no 7.0.644. A mudança **por tag** com o servidor fora sempre valeu.
- **Falha da chamada de advise com a sessão no ar (a partir do 7.0.657):** se o servidor recusa ou não responde a mudança de advise de uma tag ou o `Enable` da `UaSubscription` (*Bad*, ServiceFault, timeout), o pedido **continua valendo**. O driver guarda separado o que o E3 pediu e o que o servidor confirmou, e reenvia o que ficou pendente: começa em 10 s, dobra enquanto o conjunto pendente não muda, até o teto de 5 min, e volta a 10 s quando nada fica pendente ou um pedido novo é aceito. Um timeout de advise é tratado como sessão morta, e a reconexão recria assinatura e itens **no estado pedido**. **Até o 7.0.656** o pedido não é refeito: o `Enable` lê `False` com a assinatura ainda publicando, e repetir a mesma mudança não envia nada. **Regra nesses builds:** repita o comando depois que o servidor voltar; para tags, desative e ative o driver. Ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) §`AdviseType`.
- Com que valor a tag nasce (Domínio novo × antigo), a opção de compatibilidade do E3Admin e o renomeio das constantes: ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) §`AdviseType`.

### `DataType` (UaTag/UaTagBlock, prefixo `udt`) — escalares (0-25) + arrays (1000-1024)

**Regra-mãe:** `udtArray<Tipo> = 1000 + udt<Tipo>`. Validado exato em **1010-1024 ↔ 10-24** (ambos os lados vistos no dropdown), o que confirma por espelho os escalares `0`-`9`.

| Escalar | Constante | | Array (+1000) | Constante |
|---------|-----------|-|---------------|-----------|
| `0` | `udtUnknown` 🔵 | | `1000` | `udtArrayUnknown` |
| `1` | `udtBoolean` ✅ | | `1001` | `udtArrayBoolean` |
| `2` | `udtSByte` 🔵 | | `1002` | `udtArraySByte` |
| `3` | `udtByte` 🔵 | | `1003` | `udtArrayByte` |
| `4` | `udtInt16` 🔵 | | `1004` | `udtArrayInt16` |
| `5` | `udtUInt16` 🔵 | | `1005` | `udtArrayUInt16` |
| `6` | `udtInt32` 🔵 | | `1006` | `udtArrayInt32` |
| `7` | `udtUInt32` 🔵 | | `1007` | `udtArrayUInt32` |
| `8` | `udtInt64` 🔵 | | `1008` | `udtArrayInt64` |
| `9` | `udtUInt64` 🔵 | | `1009` | `udtArrayUInt64` |
| `10` | `udtFloat` ✅ | | `1010` | `udtArrayFloat` |
| `11` | `udtDouble` ✅ | | `1011` | `udtArrayDouble` |
| `12` | `udtString` ✅ | | `1012` | `udtArrayString` |
| `13` | `udtDateTime` ✅ | | `1013` | `udtArrayDateTime` |
| `14` | `udtGuid` ✅ | | `1014` | `udtArrayGuid` |
| `15` | `udtByteString` ✅ | | `1015` | `udtArrayByteString` |
| `16` | `udtXmlElement` ✅ | | `1016` | `udtArrayXmlElement` |
| `17` | `udtNodeId` ✅ | | `1017` | `udtArrayNodeId` |
| `18` | `udtExpandedNodeId` ✅ | | `1018` | `udtArrayExpandedNodeId` |
| `19` | `udtStatusCode` ✅ | | `1019` | `udtArrayStatusCode` |
| `20` | `udtQualifiedName` ✅ | | `1020` | `udtArrayQualifiedName` |
| `21` | `udtLocalizedText` ✅ | | `1021` | `udtArrayLocalizedText` |
| `22` | `udtStructure` ✅ | | `1022` | `udtArrayStructure` |
| `23` | `udtDataValue` ✅ | | `1023` | `udtArrayDataValue` |
| `24` | `udtVariant` ✅ | | `1024` | `udtArrayVariant` |
| `25` | `udtDiagnosticInfo` ✅ | | — | (sem array p/ DiagnosticInfo) |

✅ = visto direto no dropdown ou no DataType de um tag real · 🔵 = deduzido pelo espelho (o array `1000+N` correspondente está visível). A seção de arrays vai **1000-1024**. Confirmado via screenshots: UaTag `setpoint` (escalar `10 udtFloat`), UaTag `DataLoggerActive` (escalar **`1 udtBoolean`** — confirma o escalar 1 direto!) e UaTagBlock `Boolean` (array `1001 udtArrayBoolean` + dropdown completo).

---

## Criação programática (quando você já tem os NodeIDs)

> Contexto: CustomConfig de XControl carrier ou `Setup_Studio.vbs` (Studio design-time). Case A inline.

> 🔀 **Dois caminhos programáticos:** **(a)** você tem os **NodeIDs** → sub-propriedades de `UaNodeId`, é o desta seção; **(b)** você tem só o **caminho de browse** → sete o `ItemID` e chame `RefreshUaNodeIds()` **com o driver conectado** — a partir do **7.0.654** isso é em **runtime** (não persiste) ou pela GUI do Studio (*Atualizar os Ids* + salvar), porque `Activate` em script do Studio é recusado (seção própria, mais abaixo).

```vbs
Const PRJ = "MeuProjeto"

' 1. Criar o UaDriver
Application.CreateFile PRJ, "IODrv.UaDriver", "DriverUA1", , False, False
Dim ua : Set ua = Application.GetObject("DriverUA1")
ua.EndpointURL = "opc.tcp://servidor-plc:4840"
ua.SecurityMode = 1     ' 1 = usmNone (confirmado; produção: 3 = usmSignAndEncrypt)
' ua.UserName = "" : ua.Password = ""   ' vazio = Anonymous

' 2. Subscription (varredura)
Dim sub_ : Set sub_ = ua.AddObject("UaSubscription", True, "Assinatura1")
sub_.Scan = 1000

' 3. UaTags — preencher o UaNodeId (que é um OBJETO, não string! ver seção abaixo)
Dim t, nid
Set t = sub_.AddObject("UaTag", True, "setpoint")
Set nid = t.UaNodeId
nid.String = "setpoint"      ' setar .String força Type=1 (nitString)
nid.NamespaceIndex = 2       ' o ns=  (setar DEPOIS do identificador)
t.AllowRead = True : t.AllowWrite = True

Set t = sub_.AddObject("UaTag", True, "temperatura")
Set nid = t.UaNodeId
nid.String = "temperatura" : nid.NamespaceIndex = 2
t.AllowRead = True

' NodeID numérico (ns=2;i=1037): use .Numeric em vez de .String
Set t = sub_.AddObject("UaTag", True, "contador")
Set nid = t.UaNodeId
nid.Numeric = 1037 : nid.NamespaceIndex = 2   ' .Numeric força Type=0 (nitNumeric)
t.AllowRead = True

' 4. UaTagBlock — nó ARRAY do servidor (um NodeID que é um vetor de N elementos)
Dim blk : Set blk = sub_.AddObject("UaTagBlock", True, "BooleanArray")
Set nid = blk.UaNodeId
nid.String = "Demo.Dynamic.Arrays.Boolean" : nid.NamespaceIndex = 2
blk.DataType = 1001          ' udtArrayBoolean (= 1000 + 1 udtBoolean)
blk.Size = 10                ' nº de elementos do array → cria Elemento1..Elemento10
blk.AllowRead = True
' Acesso aos elementos: blk.Item(1).Value ... blk.Item(10).Value (UaElementBlock)
```

### 🔴 `UaNodeId` é um OBJETO "dispatch" — NÃO uma string

Erro clássico (e que esta skill cometia até 2026-06-11): `tag.UaNodeId = "ns=2;s=setpoint"`. **Não funciona — `0xD` "Type mismatch"** (medido no 7.0.594; parece silencioso só porque `On Error Resume Next` o engole) — `UaNodeId` é um **sub-objeto** (dispatch) com estas propriedades:

| Sub-propriedade | Tipo | Quando usar |
|-----------------|------|-------------|
| `Type` | `0` nitNumeric / `1` nitString / `2` nitGUID / `3` nitOpaque | setado **automaticamente** ao escrever o identificador |
| `NamespaceIndex` | número | o `ns=` |
| `Numeric` | LONG | identificador quando `i=` → força `Type=0` |
| `String` | String | identificador quando `s=` → força `Type=1` |
| `GUID` | String `"{...}"` | identificador quando `g=` → força `Type=2` |
| `Opaque` | base64 | identificador quando `b=` → força `Type=3` |

**Receita oficial — parser de string `ns=N;t=id` → sub-propriedades:**

```vbs
Dim a, ns, idf
Set nid = tag.UaNodeId
a   = Split(nodeStr, ";")        ' "ns=2;s=total_dosado" → ["ns=2","s=total_dosado"]
ns  = Split(a(0), "=")           ' ["ns","2"]
idf = Split(a(1), "=")           ' ["s","total_dosado"]
Select Case idf(0)
  Case "i" : nid.Numeric = CLng(idf(1))
  Case "s" : nid.String  = CStr(idf(1))
  Case "g" : nid.GUID    = "{" & idf(1) & "}"     ' GUID exige chaves!
  Case "b" : nid.Opaque  = idf(1)
End Select
nid.NamespaceIndex = CLng(ns(1))  ' setar o ns POR ÚLTIMO
```

> 🔑 **Regras de ouro:**
> - Escrever um identificador (`.String`/`.Numeric`/`.GUID`/`.Opaque`) **força o `Type` correspondente** e zera os outros. Por isso: identificador **primeiro**, `NamespaceIndex` **depois**.
> - **GUID exige chaves**: `nid.GUID = "{09087e75-...}"`.
> - ⚠️ **Opaque/base64 contém `=`** (ex: `b=M/Rb...==`) → o `Split(a(1),"=")` ingênuo quebra. Para opaque, separe só no **primeiro** `=` (ex: `Mid`/`InStr`).
> - O método direto **`AddUaNodeId("ns=...")` foi proposto mas NÃO implementado** — não existe atalho; use as sub-propriedades.

> 📦 **CSV e `UaNodeId`:** a partir do **7.0.87** o `.csv` do driver (Studio → Exportar/Importar) leva a coluna **`UaNodeId`**, gravada e lida na mesma notação XML `ns=N;t=id` do **editor GUI** (botão `...`, da v6.8). **Até o 7.0.86**, por ser campo **dispatch**, o `UaNodeId` **não era exportado** — a migração via CSV carregava só `ItemID`/browse path e o NodeID tinha de ser preenchido por script ou pelo editor.

> 🛠️ **Sintoma de quando se erra (string no objeto):** UaTags criados mas com `UaNodeId = NULL` e `DataType = -1 (udtUnknown)` → displays mostram `???` e Quality Bad.

> 📦 **UaTagBlock = nó array do servidor.** Quando um NodeID OPC UA é um **vetor** (ex: `Demo.Dynamic.Arrays.Boolean`), use um **`UaTagBlock`** (não `UaTag`): `DataType` = um `udtArray*` (1000-1024), `Size` = nº de elementos, e os filhos `Elemento1..ElementoN` (`UaElementBlock`) carregam cada posição. Confirmado via screenshot: Boolean[10], DataType `1001 - udtArrayBoolean`, 10 elementos todos `True`.

### `UaElementBlock` — cada posição do array (filho do UaTagBlock)

Propriedades confirmadas via screenshot do `Elemento1`:

| Propriedade | Notas |
|-------------|-------|
| **`Index`** | 🔑 **0-based!** `Elemento1` → `Index = 0`, `Elemento2` → `1`… (nome é 1-based, índice é 0-based — pegadinha clássica de coleção Elipse) |
| `Value` / `RawValue` / `Quality` | valor daquela posição (Quality 192 = Good); **sem `DataType` próprio** — herda o tipo-base do array no UaTagBlock |
| `EnableScaling` + `DeviceLow/High` + `EULow/High` + `EU` | **scaling POR ELEMENTO** — cada posição do array pode ter conversão linear independente (igual `IOBlockElement` em io-drivers) |
| `UseBitFields` | acesso a bits individuais do elemento |
| `IsObjectActive` (R/O) / `IsAlarmArea` | comuns |

> ⚠️ **No nível do elemento NÃO existem** `AdviseType`/`AllowRead`/`AllowWrite`/`DataType`/`UaNodeId` — essas ficam no **UaTagBlock pai**. O elemento só expõe valor + scaling + bits.
> 💡 **Acesso:** `blk.Item(1)` retorna o `Elemento1` (coleção 1-based) cujo `.Index` é `0`. Para ler: `blk.Item(n).Value`.

> ⚠️ **O browse/import (descobrir NodeIDs no servidor vivo) NÃO é scriptável** — é o checkpoint GUI. O script acima só serve quando os NodeIDs já são conhecidos. Fluxo realista: **browse uma vez na GUI** p/ descobrir os `ns=...;s=...`, depois (se quiser reproduzir noutro projeto) script com os NodeIDs colados.

---

## Linkar UaTag em Tela

Igual a qualquer tag — Associação simples no objeto de Tela:

```vbs
' Em CustomConfig / via GUI (aba Associações):
tela.Item("DispTemperatura").Links.CreateLink "Value", "DriverUA1.Assinatura1.temperatura.Value", 0
```

Ou apontar a fonte da Associação para `DriverUA1.Assinatura1.<tag>.Value`. Para cor/animação por faixa, ver TableBind em [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) (lembrar: alvo `TextColor`, não `ForegroundColor`).

---

## `RefreshUaNodeIds()` — resolver / re-resolver NodeIds a partir do caminho

Duas situações: (a) o índice de namespace (`ns=`) mudou (restart do servidor, mudança de schema); (b) você tem o **caminho de browse** nos tags (`ItemID`) e precisa dos **NodeIDs**. Nos dois casos é o `RefreshUaNodeIds()` que resolve — é a razão de existirem as duas propriedades: um NodeID pode ser numérico, GUID ou opaco/binário, ilegível para quem configura, então o caminho é o que a pessoa mantém e o NodeID é a identidade que a máquina usa.

```vbs
' o retorno MUDOU no 7.0.669: ate o 668 e o inteiro 1/0, do 669 em diante e True/False.
' "If ok Then" (ou ok <> 0) e a UNICA forma que vale nas duas; "ok = True" quebra no <= 668.
ok = Application.GetObject("DriverUA1").RefreshUaNodeIds()
If ok Then ' ...
```

- Percorre **todos** os tags descendentes e resolve em **uma** chamada ao servidor (TranslateBrowsePathsToNodeIds), depois grava o NodeID em cada tag.
- 🔴 **Exige o driver CONECTADO** (sem cliente conectado o método sai com `E_FAIL` → devolve `False`). Driver recém-criado/inativo: **`False`** sempre.
- 🔴 **A partir do 7.0.654 NÃO dá para resolver por script em design-time:** `driver.Activate`/`Deactivate` num script do Studio (CustomConfig, `/runscript`) dá **`8004F018`** ("Este método não pode ser usado em scripts executados no Studio"), e sem o driver ativo o Refresh devolve falso sempre, mesmo com o editor do driver aberto. **Rode o Refresh em RUNTIME** — ex.: no `OnTagRead` do driver (tag com `EnableDriverEvent=True`, guardado por uma flag para disparar uma vez) ou num script do Domínio rodando —, sabendo que **não persiste** (bullet abaixo); para gravar no projeto, use a GUI do Studio (*Atualizar os Ids* no menu do driver) e salve.
- *(Até o 7.0.653: chamar `driver.Activate` antes do Refresh no Studio funcionava, e o NodeID resolvido persistia com `SaveAll`. Essa receita não vale a partir do 7.0.654.)*
- 🔴 **`ServerState` NÃO serve de gate em design-time** (até o 7.0.653): depois do `Activate` que faz o `Refresh` funcionar, `ServerState` continua **`-1 ussNotConnected`**. Use o **retorno do `Refresh`** + conferir um `UaNodeId`, nunca o `ServerState`.
- 🔴 **Em RUNTIME o Refresh resolve mas NÃO persiste:** rodando no `OnStartRunning` ele preencheu o NodeID e o tag passou a valer, mas depois de `E3Admin /Stop` os tags voltaram a `UaNodeId` vazio / `DataType=-1` (configuração de runtime é volátil). Para valer de verdade, resolva em **design-time e salve** — a partir do 7.0.654 só pela GUI do Studio (*Atualizar os Ids*); por script (`Activate` + Refresh + `SaveAll`) só até o 7.0.653.
- 🔴🔴 **O RETORNO MUDOU NO 7.0.669 — confira a build antes de confiar em qualquer receita:**

  | | **≤ 7.0.668** | **≥ 7.0.669** |
  |---|---|---|
  | sucesso | inteiro **`1`** (não `True`) | **`True`** de verdade (`-1`) |
  | `If ok = True Then` | **falso mesmo no sucesso** (1 ≠ -1) | verdadeiro |
  | driver conectado **sem nenhum tag com `ItemID`** | **sucesso** | **`False`** |
  | driver inativo / chamada falhou | `False` | `False` |

  **Escreva `If ok Then`** (ou `ok <> 0`): é a única forma que vale nas duas builds. `ok = True` quebra no ≤ 668; `ok = 1` quebra no ≥ 669. Medido: retorno `1` em todos os casos no Power 7.0.659; com a mudança do 7.0.669, `CLng(ok) = -1` com tags e `0` sem tag com `ItemID`.

  ✅ **Validado no Power x64 7.0.675:** com tags com `ItemID` o retorno é `True` (`VarType 11`, `CLng -1`), e `= True`, `If r` e `If Not r` funcionam — também com tag dentro de pastas, só bloco, caminho escapado e requisição fatiada. Devolve **`False` sem erro de script** em: driver conectado sem tags, driver só com `UaNodeId` (tags intocados), **servidor inalcançável (o `UaNodeId` é preservado)**, servidor congelado (volta em ~10 s) e driver inativo. Chamado de uma Tela no Viewer dá o mesmo retorno, e o `RefreshUaNodeIds` do E3Query devolve na mesma forma.
- 🔴 **`True` ainda NÃO significa "resolveu" (nem no 7.0.669):** a mudança do 669 cobre só o caso "nenhum tag elegível". Com tags elegíveis, o método devolve sucesso **mesmo que nenhum caminho resolva** (só loga por item), então `True` cobre 2 de 2, 1 de 2 e 0 de 2 igualmente. E o método **nunca levanta erro**, então `On Error` não acusa nada. **Confira o `UaNodeId` de cada tag depois**, sempre.
- ℹ️ **Nem no 669 dá para distinguir os desfechos:** "driver parado", "sem tag com `ItemID`" e "a chamada falhou" chegam ao script como o **mesmo `False`**, sem log e sem `Err`. Se precisar saber qual foi, teste antes (`ServerState`, existência de tags).
- 🔴 **Só entra na lista o tag com `ItemID` NÃO-vazio** — tag configurado apenas pelas sub-propriedades de `UaNodeId` é **ignorado em silêncio** pelo Refresh (e não precisa dele). O Refresh é a ferramenta do **caminho→NodeID**, não um "reparo geral de tags".
- 🔴 **Caminho que não resolve APAGA o NodeId que a tag já tinha** (não só "não resolve"): o item que o servidor não acha recebe NodeId **nulo** (só uma linha `MapNodeIds failed for '…'` no log), a tag que comunicava cai para `ns=0`/Q28, o método ainda devolve sucesso, e o `SaveAll` persiste o nulo. **Regra:** antes de um Refresh em lote, **guarde os `UaNodeId` atuais** (ou rode só em tags sem NodeId); depois, **confira o NodeId de cada tag** e restaure os que viraram `ns=0`.
- Também disponível **na interface** (menu do driver no Studio) e por **`IE3Query`/`IE3QueryCollection.RefreshUaNodeIds`** (Viewer/AdHocQuery) — ⚠️ **alvo DIFERENTE**: no `IE3QueryCollection` ele resolve os NodeIds dos **campos da Consulta** (`qtOpcUa`), não os tags do driver → [`elipse-e3query`](../elipse-e3query/SKILL.md).
- 🛠️ **Conserto de UM tag só, pela GUI:** clicar no botão do `ItemID` na grade de propriedades refaz o browse daquele nó e **revincula** o tag sem tocar nos demais.

> 🧪 **Medido (7.0.594, servidor UaCPP): só o formato COM prefixo de namespace resolve.** Três tags, mesmo nó, `Refresh` na mesma chamada: `/Objects/2:Demo/2:Static/2:Scalar/2:Double` → **resolveu** (`ns=2;s=Demo.Static.Scalar.Double`, `DataType=11`); `/Objects/Demo/Static/Scalar/Double` → **não**; `Demo/Static/Scalar/Double` → **não**. E o `Refresh` devolveu **`True`** nas três — 2 de 3 falharam em silêncio. É a prova prática do bullet acima: **confira tag por tag**, não confie no Boolean.

> 🧪 **Sintoma medido em runtime (`AdviseType=0`):** tag só com `UaNodeId` → `Quality=192` (Good), valor lendo, `DataType` resolvido; tag só com `ItemID` → **`Quality=28`**, leitura de `Value` dá erro, `DataType=-1`. ⚠️ Com o **default `AdviseType=1`** (AdviseWhenLinked) e o tag sem link, **TODOS** ficam `Quality=28` — ao reproduzir isso, ponha `AdviseType=0` primeiro, senão o bom e o ruim ficam idênticos.

> 🔎 **Como saber qual das duas o tag tem:** o nome do item no log traz `[ns=2;s=Demo.X]` quando existe `ItemID` gravado e `[2:'Demo.X']` quando só existe o `UaNodeId`. E `ItemID` lê **vazio** num tag configurado apenas pelas sub-propriedades de `UaNodeId` — são valores independentes. Os dois viajam até o **E3UaClient**, mas lá o path é guardado **só como rótulo de log**: quem registra o monitored item no servidor UA é **só o NodeID**.

---

## Escrita — `Write` / `WriteEx` no UaTag (confirmado via typelib)

O `UaTag` (e `UaTagBlock`) expõe:

```vbs
ok = uaTag.Write                                              ' escreve o Value atual; retorna Boolean
ok = uaTag.WriteEx([Value], [NewTimestamp], [NewQuality], [SyncWrite])   ' retorna Boolean
```

| Parâmetro | Notas |
|-----------|-------|
| `Value` | valor a escrever (omitido = usa o `Value` atual da tag) |
| `NewTimestamp` | timestamp a propagar (opcional) |
| `NewQuality` | quality a propagar (opcional; ex. `192` = Good) |
| `SyncWrite` | `True` = síncrono (aguarda confirmação) / `False` = assíncrono. Equivale à propriedade `SyncWrite` da tag |

> ⚠️ **Difere do `OPCTag.WriteEx`** (OPC DA, só `Value`+`SyncWrite`) e do `IOTag.WriteEx` genérico (que tem também `WriteStatus`+`eWriteSyncMode`) — ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md). Aqui a ordem é `Value, NewTimestamp, NewQuality, SyncWrite`.

```vbs
' escreve 75.0 com quality Good, de forma síncrona:
Application.GetObject("DriverUA1.Assinatura1.setpoint").WriteEx 75.0, , 192, True
```

> 🧭 **Qual `ns=` a escrita usa (desde 7.0.576):** a escrita **não** usa cegamente o índice gravado no `UaNodeId` da tag (que veio da base offline — do servidor onde você importou). Ela ancora pela **URI do namespace** e re-resolve o índice no servidor **de destino**: para tag subscrita o índice resolvido fica em cache; para tag somente-escrita o remap é feito na hora. Na prática, uma tag importada de um servidor continua escrevendo corretamente em outro que exponha a mesma URI em outro índice — failover por `EndpointURL2`, ou simples reconexão a um servidor que reordenou o namespace array.
>
> ⚠️ **Em build < 7.0.576 não era assim:** a escrita saía com o índice antigo e era rejeitada pelo servidor, enquanto a **leitura** da mesma tag seguia normal (Q192) — a leitura já remapeava. Ver a assimetria em "Troubleshooting" e o quadro dos dois fenômenos em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md).
>
> ✅ **Verificado no 7.0.614 (2026-09-11):** dois servidores expondo a mesma URI em `ns=2` e `ns=3`; tag gravada com `ns=2` escreveu corretamente no nó `ns=3` do destino (conferido lendo o servidor por fora, não a grade do E3) e leu Q192 lá. Funciona **com e sem `ItemID`**, em runtime e design-time, e **sobrevive a desativar/reativar o driver** — ou seja, a correspondência índice→URI vem da base offline persistida no projeto. ⚠️ **Ao conferir, escreva primeiro com o índice casando e confirme que o valor chega:** sem isso, uma escrita que falha depois do chaveamento não distingue remapeamento de problema de conexão.

---

## Eventos do `UaDriver` — `OnTagRead` / `OnTagWrite` (confirmado via typelib)

O `UaDriver` dispara eventos por tag (mesma família IODriver — ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)):

| Evento | Assinatura | Quando |
|--------|-----------|--------|
| `OnTagRead(Tag)` | `Tag` = a tag lida | após um novo valor ser lido |
| `OnTagWrite(Tag, Succeeded, User)` | `Tag` = a tag, `Succeeded` (Bool), `User` (String) | após uma escrita |

> 🔑 Só disparam para tags com **`EnableDriverEvent = True`** (propriedade do `UaTag`/`UaTagBlock`, default False). Habilitar por tag evita sobrecarga de eventos.

```vbs
Sub DriverUA1_OnTagWrite(Tag, Succeeded, User)
    If Not Succeeded Then _
        Application.Trace "Falha ao escrever " & Tag.PathName & " (user: " & User & ")"
End Sub
```

---

## Redundância de servidor (v7.0+)

`EndpointURL2` + `ActiveServer` (R/O) + método `SwitchServers()` — documentado em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) (seção "Redundância de servidor OPC UA").

Gotchas com **namespace arrays diferentes** — são **dois**, não um: **(a)** uma tag de **namespace (URI) ausente** no servidor atual deixa a **`UaSubscription` inteira** sem assinar nele (Q28 em todas, até nas tags que o servidor tem); `AdviseType` **não** ajuda — regra: isole essas tags numa assinatura própria (medido no 7.0.627 — a tag exclusiva do backup, em si, assina normalmente); **(b)** a **mesma** tag exposta em `ns=` diferente nos dois servidores: a leitura remapeia sozinha (Q192) e a **ESCRITA** remapeia a partir do **7.0.576** (antes saía com o índice antigo e era rejeitada com `BadUserAccessDenied` / `BadNodeIdUnknown`, também em reconexão simples a um servidor que reordenasse o namespace array); `AdviseType` não tem efeito nesse caso. Detalhe dos dois em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md).

---

## Certificados

- Auto-gerado na instalação: `CertificateStore/certs/Elipse E3 UA Client [xxx].der`
- **Cada instalação tem certificado único** — NÃO copiar entre máquinas
- Apagar o certificado força regeneração na próxima conexão (pode quebrar trust com servidores já configurados — precisam re-confiar no novo cert)
- Para `SecurityMode` ≠ None, o servidor precisa **confiar** (trust) no certificado do cliente E3, e vice-versa
- 🟢 **OpenSSL 3.5.9 (LTS) desde o 7.0.648 (antes 3.0.19).** A troca não pede nova confiança: o certificado do
  cliente gerado com a 3.0.19 é reaproveitado, e o cliente E3 conecta e lê nas **5 políticas**
  (`SecurityPolicy` 2…6) em Sign e SignAndEncrypt, inclusive as *deprecated* Basic128Rsa15 e Basic256. Validado no
  E3/Power x64 7.0.675 contra um servidor UaCPP e o E3UaServer.

---

## Troubleshooting

| Sintoma | Causa provável |
|---------|----------------|
| Janela "Seleção Múltipla de Tags" vem vazia ou erro | Driver não está conectado — **ative/rode o driver primeiro**; confira EndpointURL e se o servidor está no ar |
| `ServerState` ≠ `ussRunning` | Servidor parado, em manutenção, ou falha de comunicação |
| Conecta por IP mas servidor anuncia hostname interno | Marque `OverrideEndpointURLHost = True` |
| Tag sem valor + `ActiveSubscriptions=0` + `Publish failed! … 'There is no subscription available for this session.'` | **`UaNodeId` vazio** (só o `ItemID` foi setado) — o driver pula o item **sem erro** e não sai linha `ADD` no IOData; resolva com `RefreshUaNodeIds()` (driver conectado) ou setando as sub-propriedades |
| Tags com Quality Bad após restart do servidor | Schema mudou — rode `RefreshUaNodeIds()`. ⚠️ **Não é o caso quando só o índice de namespace mudou:** medido no 7.0.614, tag com `ns=` divergente do servidor atual segue lendo **Q192** sem Refresh nenhum (o índice é remapeado pela URI). Se a tag caiu e a URI é a mesma, o `ns=` **não** é a explicação |
| **Driver não conecta e não há erro óbvio** (`ServerState = -1`, `ActiveServer` vazio, tags q=28, `RefreshUaNodeIds` = falso) | Endpoint com **`localhost`**: no Windows ele resolve para **`::1` (IPv6) antes** do IPv4, e o UaDriver não alcança um servidor que escuta só em IPv4 — no log aparece só um erro genérico de comunicação (`E3_E_OPCUA_COMMERROR` / `E3_E_OPC_CONNECTING`), sem o endereço tentado. **Regra: use `127.0.0.1` ou o nome/IP real da máquina, nunca `localhost`** (+ `OverrideEndpointURLHost = True` se o servidor anunciar outro host). Com `127.0.0.1` o mesmo driver conecta de primeira |
| Após failover, `RefreshUaNodeIds()` devolve `True` mas o NodeId vira `ns=0` / a tag piora | O **`ItemID` não é portável entre servidores**: o path de browse carrega o prefixo de namespace da origem (`/Objects/2:setpoint`), e no destino o mesmo nó é `3:setpoint` — o Refresh não acha e degrada o NodeId. Medido no 7.0.614. Em redundância, **não** rode Refresh às cegas depois do chaveamento: o remap por URI já resolve o índice sozinho |
| Driver com `EndpointURL2` inicia (ou volta, após `Deactivate`/`Activate`) no **backup** com o primário no ar | **Não é falha** — é o desenho da redundância: a 1ª conexão sai em **paralelo** e quem responder primeiro vence, sem preferência pelo primário (medido no 7.0.675). Para forçar o primário: `ActiveServer` ≠ `EndpointURL` → `SwitchServers()`. Detalhe em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) §Redundância |
| Depois de uma **queda do servidor**, centenas de `Subscription(<n>): keep-alive expired!` por segundo no log e `E3UaClient` em ~50% de um núcleo, até reiniciar driver ou Domínio | **`UaSubscription` vazia** (sem tags, ou só com tags sem `UaNodeId`) — **até o 7.0.671** ela entra em loop de recriação na reconexão: apague a assinatura vazia ou ponha nela uma tag válida (assinaturas com tags não entram no loop). **A partir do 7.0.672** não há o loop: 0 expirações e 0 recriações após 5 quedas, inclusive com assinatura vazia e cheia no mesmo driver (validado no 7.0.681) |
| Falha de conexão com SecurityMode ≠ None | Certificados não confiados mutuamente (trust) entre cliente E3 e servidor |
| Várias tags de uma mesma assinatura em Q28 num só dos servidores, inclusive tags que existem nele | Uma tag da assinatura usa um **namespace (URI) que esse servidor não tem** — o lote inteiro fica sem assinar. `AdviseType = 0` **não** resolve: isole essas tags numa `UaSubscription` própria (medido no 7.0.627). `.etl`: `NamespaceIndex <n> '<uri>' not found!` |
| Leitura OK (Q192) mas a **escrita** falha com `BadUserAccessDenied` / `BadNodeIdUnknown` | O `ns=` da tag no servidor atual difere do gravado na tag (failover para `EndpointURL2`, ou o servidor reordenou o namespace array). Em build **< 7.0.576** a escrita não remapeava o índice. 🩺 **A assimetria é o diagnóstico:** se a leitura está boa e só a escrita falha, é este caso (e não o da linha acima). Corrigido a partir do 7.0.576 |
| Login recusado | Servidor exige UserName/Password e está como Anonymous (ou vice-versa) |
| Escrita não reflete no servidor | `AllowWrite = False` no UaTag, ou nó é read-only no servidor |

---

## 🧪 Validação empírica (2026-08-26, Elipse Power **7.0.594** x86, servidor **UaCPP** `opc.tcp://servidor-ua:48010`)

Bateria por `/runscript` headless + runtime (`E3Admin /Start`), tudo com `Err` capturado na mesma linha:

| # | O que foi medido | Resultado |
|---|------------------|-----------|
| 1 | `tag.UaNodeId = "ns=2;s=..."` (string) | **`0xD` Type mismatch**; NodeID fica vazio, `ns=0` |
| 2 | tag com **só `ItemID`** | `UaNodeId` vazio, **`DataType=-1`** |
| 3 | tag com **só sub-props de `UaNodeId`** | **`ItemID` lê vazio** (`Len=0`) — valores independentes |
| 4 | `RefreshUaNodeIds` em driver inativo | **`False`**, `Err=0` (não levanta erro) |
| 5 | `RefreshUaNodeIds` em driver conectado **sem nenhum tag com `ItemID`** | **sucesso** (não-zero) — resolveu zero. ⚠️ **só até o 7.0.668**; a partir do 7.0.669 devolve **`False`** |
| 6 | 3 formatos de `ItemID` no mesmo nó, um `Refresh` | só `/Objects/2:Demo/…/2:Double` resolveu; os outros 2 não — **`Refresh` devolveu `True` nas três**. Vale **também no 7.0.669+** |
| 7 | Runtime, `AdviseType=0` | só-`UaNodeId` → **`Quality=192`** + valor; só-`ItemID` → **`Quality=28`**, `Value` dá erro, `DataType=-1` |
| 8 | `Refresh` **sem** vs **com** `driver.Activate` (design-time, `/runscript`) | **`False`** → **`True`** + NodeID gravado; **persiste** após `SaveAll` — ⚠️ só até o 7.0.653; a partir do 7.0.654 o `Activate` no Studio dá `8004F018` |
| 9 | `ServerState` após o `Activate` que fez o `Refresh` funcionar | continua **`-1 ussNotConnected`** — não serve de gate |
| 10 | `Refresh` rodado em **runtime** (`OnStartRunning`) | resolve, mas **não persiste** após `/Stop` |

---

## Cross-reference

- Fundação IODriver (scaling, AdviseType, Pool, WriteFeedbackMode, OnCommErrorEx) → [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)
- E3 como SERVIDOR OPC UA (expor tags) → [`elipse-ua-server`](../elipse-ua-server/SKILL.md)
- Outros drivers (Modbus/MProt/BACnet…) → [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) (integração, `ExtraConfig` e gotchas)
- Linkar/animar em Tela → [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)
- Redundância UA (EndpointURL2/SwitchServers) → [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)
