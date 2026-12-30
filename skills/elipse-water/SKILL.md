---
name: elipse-water
description: >
  Elipse Water - saneamento (SUPERSET do E3). **ORDEM ao construir app: 1) drivers e tags; 2)
  modelo hidraulico no CAD; 3) `SyncDataObjects` + `ImportToScreen`; 4) `fonte.Tag` das
  medidas.** Import + Water Explorer SEMPRE, mesmo com spec de popups: NAO pergunte, NAO redesenhe; valor na Tela = XWaterDisplay.
  Gotchas: Type EXIGE prefixo Water* ("WaterPump", NAO "Pump"=erro 5, inverso do Power).
  ModelFile ANTES de cfg.CAD, so com objeto INATIVO; catalogos editaveis SO inativo. Ligar 2
  redes: Connect "WaterConnector", NUNCA "WaterPipe". Terminais de tratamento: ordem FIXA
  Entrada-Saida-Escuma-Lodo-Biogas. >=7.0.552 Telas/dados POR SCRIPT; >=7.0.639 [out Count],
  cancelar=0x8004F001, Types sem bit 1/2=E_INVALIDARG; >=7.0.648 SyncOptions/ImportSettings. 🔴
  ImportToScreen exige slots Terminal1..4 por tipo e falha MUDA. Triggers: criar app Water,
  WaterConfig, WaterCAD, modelador hidraulico, AddItem, Connect, WaterPump, ETA, saneamento,
  Importar para Tela, Water Explorer, XWaterDisplay, ObjectColor.
---

# Elipse Water — vertical de saneamento

> 🔴🔴 **Nunca invente nada: sempre confira e utilize as skills de criação de aplicações e, se ainda assim tiver
> dúvidas, aí sim pergunte. O guia são as skills!**
>
> Antes de escrever um nome de objeto, propriedade, método ou valor, confira na skill. Antes de perguntar ao
> usuário, procure a resposta nas skills (hub → produto → especializada): o que elas já decidem não se pergunta.

> **Companion:** [`elipse-power`](../elipse-power/SKILL.md) (vertical irmão, mesma arquitetura). Fundação E3: [`elipse-project-installer`](../elipse-project-installer/SKILL.md), [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md), [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md).

## ⚠️ LEIA PRIMEIRO — os 3 produtos e por que isso importa

A linha SCADA da Elipse tem **3 produtos com instaladores separados e mutuamente exclusivos** (1 por máquina): **E3** (núcleo), **Water** (saneamento), **Power** (energia). **Water e Power são SUPERSETS do E3** — carregam tudo do E3 e abrem um Domínio criado no E3 sem problema. Além disso trazem novos objetos de Dados e, principalmente, um **objeto de configuração próprio**.

**Antes de criar um app por script, decida o produto.** Os objetos `Water.*` só existem num install Water. Detecção do produto instalado: hipótese `ProductString` (ainda a validar). Documentação oficial: Manual do Usuário e Manual de Scripts do Water (biblioteca COM `Water`).

## 🔵 FLUXO DEFAULT ao criar um app Water por script (a ORDEM NATURAL)

> Quando pedirem **"criar um app Water"**, siga esta ordem. A geração de Telas e o sincronismo de dados **fazem
> parte do fluxo por padrão**; não são opcionais.
>
> 1. **Drivers de comunicação primeiro** (se o pedido tiver CLP/RTU de campo: Modbus, DNP3, OPC UA…). Crie e
>    configure o driver e os tags dele ([`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)). Assim, quando as medidas
>    nascerem no passo 3, os caminhos dos tags já existem para ligar.
> 2. **Modelo hidráulico no CAD** — `CreateDomain(…, AddStdLibs:=True)` → `CreatePRJ` → `CreateFile
>    "Water.WaterConfig"` → `cfg.ModelFile = ".wdb"` → `cfg.CAD.AddItem` / `Connect` (redes, poços, bombas,
>    tanques, tubos, plantas de tratamento), **com layout legível** (contêineres espaçados, ligações em ângulo
>    reto, canvas ajustado; ver "🧭 Layout LEGÍVEL no CAD" abaixo).
> 3. **Importar dados e Telas** — `cfg.SyncDataObjects False, True` (cria os data objects) → `Application.SaveAll`
>    → `cfg.ImportToScreen -1, False, True, True` (gera as Telas de operação). Detalhes na seção "🟢 Geração de
>    Telas / sync de dados POR SCRIPT".
> 4. **Ligar as medidas ao driver** — nas fontes Scada geradas: `fonte.Tag = "Driver1.Tag"` (propriedade-link,
>    azul no Studio: atribua o texto, não crie associação com `Links.CreateLink`; ver "Medições e fontes"). Comandos e
>    setpoints entram nos objetos gerados.
> 5. **Complementos** — só agora o que o pedido trouxer a mais: alarmes, Hist, E3Chart, `Viewer` +
>    `InitialScreen`, ajustes nas Telas geradas.
>
> 🔴🔴 **REGRA FIXA — NÃO PERGUNTE.** Toda app Water criada por estas skills faz a **importação de
> dados e Telas** (passo 3) e opera comandos, medidas e intertravamentos pelo **Water Explorer** que vem no
> menu dos símbolos da **WaterControls.lib**. Vale **mesmo quando a especificação do projeto descreve popups, faceplates ou
> janelas de comando próprias** (Selecionar > Confirmar, timeout, motivo de intertravamento, partida/parada de
> bomba…): **não** abra pergunta do tipo *"popups da spec × Water Explorer"* nem ofereça as duas coisas como opção. Use
> o Water Explorer e registre na entrega os requisitos da spec que ele não cobre. Popup próprio, ou pular a
> importação, só se o **usuário pedir no chat** com essas palavras — um documento do projeto (spec, anexo, wireframe)
> **não** é esse pedido.
>
> 🔴 **NÃO reconstrua à mão o que a importação já entrega.** O `ImportToScreen` coloca nas Telas os símbolos da
> **WaterControls.lib**, ligados aos data objects. O menu de contexto desses símbolos já abre o **Water
> Explorer** (`Application.GetWaterExplorer`: medidas, comandos e intertravamentos).
> Antes de desenhar bomba, painel de comando ou janela de medidas, gere as Telas e veja o que veio. Configurar a
> janela: [`elipse-model-explorer`](../elipse-model-explorer/SKILL.md).
>
> 🔴🔴 **VALOR DE MEDIDA NA TELA = SEMPRE `XWaterDisplay` (WaterDisplay.lib) — NÃO PERGUNTE.** Para mostrar na Tela o
> valor de uma medida analógica (nível, vazão, pressão…), use o **`XWaterDisplay`** ao lado do equipamento, com
> `Measurement` = caminho da medida. **Não** use `DrawString`/Display com link para isso. O `ImportToScreen` **não**
> cria displays: acrescente-os depois do passo 3, um por medida analógica que a Tela deve mostrar. Ele já traz formato,
> unidade, cor da medida e o menu de fontes com entrada manual. Receita e posição: seção *Bibliotecas padrão do Water*
> → `XWaterDisplay`.
>
> **Por que essa ordem:** o passo 3 gera a espinha dorsal do app (data objects + Telas) a partir do modelo.
> Objetos feitos à mão antes disso trabalham sem essa base, e o import pode duplicá-los ou reorganizá-los. O
> driver vem antes do CAD porque é ele que dá os caminhos que as fontes Scada vão usar. **A ordem é o padrão, não uma
> regra rígida:** se o usuário pedir outra ordem no chat, atenda. A importação e o Water Explorer seguem a regra fixa
> acima. Mesmo racional no [`elipse-power`](../elipse-power/SKILL.md).

## O objeto Configuração do Water (`WaterConfig`)

Localização na árvore (confirmado por screenshot do DemoWater): **Objetos de Servidor → Water → Configuração → `ConfiguracaoWater`**, que nasce com um filho **`TopologyProcessor`** (um *Estudo Hidráulico* tipo `TopologyProcessorWaterStudy`, com props `ScanTime` + `Enabled` e a família `IExtItem` — análogo à base `IPowerStudy` do Power; confirmado via AppBrowser 2026-06-18). Irmãos sob Water: "Sistemas de Distribuição de Água" e "Plantas de Tratamento de Águas" (os objetos de dados gerados).

🔴 **Só o `TopologyProcessor` vem por padrão.** Qualquer outro estudo entra **só se a aplicação pedir**; não
acrescente estudo que a especificação não exige (mesma regra do Power).

> Papel (manual): *"essencial para o funcionamento das aplicações Water. Permite a modelagem hidráulica e ferramentas para geração automática de uma aplicação (objetos de dados e Telas), além de padronização de tipos de medidas/comandos, estados de válvulas/bombas e cores."*

### Membros de `IWaterConfig`

| Membro | Tipo | Papel |
|--------|------|-------|
| `ModelFile` | get/set (caminho) | Arquivo do modelo hidráulico |
| `ModelDriver` / `ModelDriver64` | get/set | Driver de simulação (32/64-bit) |
| `AnalogTypes` | coleção `IWaterAnalogTypes` | Catálogo de tipos de medida analógica |
| `DiscreteTypes` | coleção | Catálogo de tipos discretos (+ Semantics/Conversions) |
| `CommandTypes` | coleção | Catálogo de tipos de comando |
| `ValveStateColors` / `PumpStateColors` / `GateStateColors` / `MeasurementColors` | objetos | Cores por estado (**ECO_COLOR** = BGR Elipse, NÃO OLE_COLOR) |
| `CAD` | → `IWaterCADDisp` | **O modelador hidráulico** (ver abaixo) |
| `OnCommand(CommandInfo)` | evento (`DWaterConfigEvents`) | dispara após comando em CommandUnit configurada p/ eventos |

**Métodos do objeto Configuração** (confirmados via AppBrowser 2026-06-18; o `PowerConfig` expõe os mesmos — família `IExtItem` + `Save`):

| Método | Papel |
|--------|-------|
| `Save` | **persiste o modelo (WDB/EDB) em disco.** Chamar `cfg.Save` (ou `Application.GetObject(":ConfiguracaoWater").Save`) **antes de trocar `ModelFile`** evita o prompt "salvar/descartar o modelo" do Studio e grava o `.wdb`/`.edb`. |
| `Activate` / `Deactivate` | ativa/desativa o objeto (reflete em `IsObjectActive`) |
| `AddObject` / `DeleteObject` / `GetChildObject` / `Item` | gestão de filhos |
| `RunEvent` / `RunProcedure` | dispara evento / procedimento por nome |
| `Context` | contexto do objeto |

> Outras propriedades (AppBrowser): `Application`, `Parent`, `Name`, `DocString`, `Count`, `IsObjectActive`, `IsAlarmArea`, `ObjectEvents`, `Links`, `PathName`/`PathContainer`/`PathVolume`. O `ConfiguracaoWater` é um EcoFile file-level e herda esses membros comuns; **`Save` é o que faltava** para fluxos por script que trocam de modelo.

**Catálogos de tipos — estrutura (confirmada via AppBrowser 2026-06-18):** `AnalogTypes`/`DiscreteTypes`/`CommandTypes` são coleções de **tipos** (itens prefixados `*`). Acesso: `cfg.DiscreteTypes.Item("*GateState")`.
- Tipos discretos default: `*GateState`, `*PumpState`, `*TerminalState`, `*ValveState`, `*WaterLevelHi`, `*WaterLevelHiHi`, `*WaterLevelLo`, `*WaterLevelLoLo`, `*WaterLevelOverflow`. Tipos de comando default: `*GateState`, `*PumpState`, `*ValveState`.
- Cada **tipo** expõe: `Caption`, `CommandFunction`, `Conversions`, `MeasurementType`, `Name`, `Order`, `Semantics`.
- Subcoleções: **`Conversions`** (`Count` + `Item` + `AddConversion`/`DeleteConversion`) e **`Semantics`** (`Count` + `Item` + `AddSemantic`/`DeleteSemantic`). Semantics default: GateState → `Open`/`Closed`; PumpState → `TurnOn`/`TurnOff`. Em CommandTypes, `Conversions → (default) → CommandValue → TurnOn`/`TurnOff`.

> 🟢 **Tipo genérico EM USO não sai com `Force=False` (a partir do 7.0.666).** O catálogo de tipos do Item Genérico
> do modelo hidráulico é `cfg.CAD.GenericTypes`, e `RemoveType(item, Force)` aceita índice ou nome. Com
> `Force=False` e o tipo em uso por `WaterGenericItem.ItemType`, devolve **`False`**, sem erro, e o tipo e a
> associação ficam intactos. Sem uso, remove e devolve `True`. `Force=True` remove e zera a referência. **Até o
> 7.0.665**, `Force=False` não protegia o tipo em uso (o teste de uso dava sempre "não usado"): confira por script
> se algum `WaterGenericItem` usa o tipo antes de removê-lo. Na GUI, o Editor de Tipos do Modelador Hidráulico
> pergunta antes de excluir (padrão **Não**): **Não** mantém o tipo sem caixa de erro depois, e com seleção múltipla
> aparece **um aviso por tipo em uso**. O bloqueio vale para tipo usado por mais de um Item, para tipo **renomeado**
> depois de associado (o uso é pelo ID), para Item de **outra** Rede e **depois de salvar e recarregar o `.wdb`**.
> Tipo inexistente dá **erro 5**; apagar o Item (`cad.DeleteItem`) libera o tipo. Validado no Water 7.0.668
> x64/x86, por script e pela GUI. O contêiner do `WaterGenericItem` é a `WaterDistributionNetwork`.

> 🔴 **Editar os catálogos de tipos por SCRIPT exige a Configuração DESATIVADA** — **mesmo gate do `ModelFile`** (objeto inativo, ver abaixo). As coleções `AnalogTypes`/`DiscreteTypes`/`CommandTypes` e as sub-coleções `Semantics`/`Conversions`/`Units` são editáveis por script **só com o objeto INATIVO**; com a config ativa (`IsObjectActive=True`, runtime após F9) qualquer `Add*`/`Delete*` retorna **`E3_E_OBJECT_ACTIVE`**. Em design-time (antes do F9) está inativa → funciona; em runtime: `Deactivate()` → editar → `Activate()`. **Assinaturas (typelib — note que diferem das do Power):**
>   - `DiscreteTypes.AddType(Name, Caption, SortOrder, [Semantics], [Captions])` · `DeleteType(Index)`
>   - `CommandTypes.AddType(Name, Function, Caption, SortOrder)` · `DeleteType(Index)`
>   - `AnalogTypes.AddType(Name, Caption, SortOrder, [Units], [Captions])` · `DeleteType(Index)`
>   - sub-coleções: `…Semantics.AddSemantic(Name, Caption)` · `…Conversions.AddConversion(Name)` · `AnalogTypeUnits.AddUnit(Name, UnitAcronym, Caption)` (+ `Delete*`/`Item`/`Count`). (Water **não** tem `ProtectionTypes` — isso é Power.)

## ✅ Construir o modelo hidráulico por SCRIPT — `WaterConfig.CAD`

> ⚠️ **PRÉ-REQUISITO (validado empiricamente 2026-06-12):** antes de acessar `WaterConfig.CAD`, é OBRIGATÓRIO setar a propriedade **`ModelFile`** (ex.: `cfg.ModelFile = "AppWater.wdb"`) — ela cria/associa o modelo hidráulico (arquivo WDB). Sem isso, `cfg.CAD` retorna `Empty`/`0x80004005` com o aviso *"O arquivo de modelo hidráulico não foi informado"*. O `CAD` só funciona em **Studio (design-time)**; o WDB é criado/carregado sob demanda no 1º acesso. `ModelFile` só pode ser setado com o objeto **inativo** (design-time, antes de F9).

> 🔐 **O `.wdb` é gravado criptografado (a partir do 7.0.504).** Editor comum de SQLite não lê nem altera o arquivo. O
> modelo antigo abre normalmente e é criptografado **ao salvar**, com o mesmo nome e sem aviso. 🔴 Depois disso ele **não
> abre em versão anterior à criptografia**: guarde uma cópia antes de salvar no 7.0. A pasta corrente do Studio precisa
> aceitar gravação; se o log mostrar `E01500` (o `Save` devolve `True` mesmo assim), libere a gravação, reabra o Studio e
> salve o modelo de novo.

`WaterCADDisp` (acessível por `ConfiguracaoWater.CAD`). Métodos:

| Método | Assinatura | Retorno |
|--------|-----------|---------|
| `System` | propget | coleção raiz `IWDBChildrenCollection` (pai de todos os elementos) |
| `GenericTypes` | propget | `IWDBGenericTypesCollection` |
| `Item` | `Item(ID)` | elemento com o ID indicado |
| `AddItem` | `AddItem(ParentId, Type)` | **cria e retorna** um equipamento do `Type`, filho de `ParentId` |
| `Connect` | `Connect(Id1, Id2, [Side1=1], [Side2=1], [Type="WaterPipe"])` | cria/retorna conexão pelos **terminais** (1/2/3); Type default = tubulação |
| `AddToStation` | `AddToStation(idElement, [idStation=""])` | adiciona elemento a uma Estação (cria se idStation vazio) |
| `RemoveFrom` | `RemoveFrom(idElement, idFrom)` | remove elemento de uma Estação |
| `DuplicateChildren` | `DuplicateChildren(idElement, [NamePrefix=""])` | duplica filhos |
| `DeleteChildren` / `DeleteItem` | — | remoção |

- O **`ID`** (propriedade comum a todo equipamento) é o identificador usado em `ParentId`/`Id1`/`Id2`.
- **`Type`** = nome da **coclass** (string). Validado: o default de `Connect` é `"WaterPipe"`, que é uma coclass.
- Padrão de montagem: `AddItem` os nós → `Connect` entre eles → `AddToStation` p/ agrupar.
- 2ª via de popular: setar `ModelFile` + `ModelDriver` e usar um `ExternalReaderWaterStudy` (importa modelo de arquivo externo).

### `Type` válidos do `AddItem` (lista AUTORITATIVA)

O `Type` do AddItem no Water é **COM prefixo `Water*`** (≠ Power, sem prefixo).

A lista do `AddItem` é **plana** — todos os tipos aceitos, sem distinção de pai. O **containment** (qual contêiner aceita qual tipo) NÃO é documentado; foi **mapeado empiricamente** (build 7.0.542, 2026-06-18). Regras validadas:

| Pai | Aceita via `AddItem` |
|-----|----------------------|
| **System (raiz)** | só os 2 contêineres: `WaterDistributionNetwork`, `WaterTreatmentPlant` (não aninham) |
| **WaterDistributionNetwork** (17) | `WaterPump`, `WaterSubmersibleWellPump`, `WaterTank`, `WaterSupplyWell`, `WaterSupplyPoint`, `WaterConsumerEquivalent`, `WaterConsumerCluster`, `WaterMeasuringPoint1T`, `WaterMeasuringPoint2T`, `WaterGenericItem` + as 7 válvulas |
| **WaterTreatmentPlant** (55) | os da Rede **exceto** os 2 consumidores (`WaterConsumer*` são exclusivos da Rede) + os 8 equipamentos de tratamento + todas as unidades de tratamento (catálogo por etapa abaixo) |

> 🔁 **Re-validado no 7.0.612 com a matriz completa — 71 tipos × 5 pais.** Confirmado o que a
> tabela diz, mais: o **Grupo de Tratamento** aceita o mesmo conjunto da Planta (inclusive os 40 tipos de
> tratamento), e a **Estação** aceita o conjunto da Rede (inclusive os consumidores) e **rejeita os 40 de
> tratamento** — o agrupador herda a regra do contêiner-pai. **`WaterVertex` é rejeitado nos cinco pais**
> (`0x8004FB07`) — corrige a afirmação de que `WaterNode`/`WaterVertex` seriam ambos criáveis: só o `Node` é.
> `Pipe`/`Connector`/`LinkNode` seguem em `0x80070057` (correção do 7.0.542 mantida) e `System`/`Terminal`
> devolvem `0x80131500`.
>
> 🔑 **`WaterVertex` — o pai é a CONEXÃO, não o contêiner.** Ele é o vértice (quebra) de uma tubulação: no
> editor nasce dando **duplo clique no meio de um conector selecionado**; por script,
> `cad.AddItem(tubo.ID, "WaterVertex")` ou `cad.AddItem(conector.ID, "WaterVertex")` → `Err=0`,
> `IWDBWATERVERTEX` (`Vertice1`, `Vertice2`, …), com `X`/`Y`/`Index`/`Elevation` graváveis, vários por
> tubulação, e **persiste** no `.wdb`. Por isso ele é recusado (`0x8004FB07`) em System/Rede/Planta/Grupo/
> Estação — não é "não-criável", é **pai errado**. Já o `WaterNode` é filho de contêiner mesmo.

- **Válvulas** (aceitas em Rede **e** Planta): `WaterCheckValve`, `WaterShutoffValve`, `WaterThrottleControlValve`, `WaterFlowControlValve`, `WaterPressureSustainingValve`, `WaterPressureReducingValve`, `WaterLevelControlValve`.
- **Exclusivos da Planta de Tratamento** (a Rede rejeita com `0x8004FB07`): `WaterScrewPump`, `WaterMicrobubblePump`, `WaterGasStorageTank`, `WaterWasteContainer`, `WaterHeatExchanger`, `WaterSluiceGate`, `WaterConveyorBelt`, `WaterBlower` + as unidades de tratamento. ⚠️ Esses 8 **não** são equipamentos de distribuição.
- **Exclusivos da Rede** (a Planta rejeita): `WaterConsumerEquivalent`, `WaterConsumerCluster`.
- `WaterNode` / `WaterVertex` **SÃO** tipos válidos do `AddItem`, criados dentro dos seus pais corretos — **não** são tipos internos.

> 🔴 **NÃO criáveis via `AddItem`** (confirmado na 7.0.547 — `0x80070057` limpo): **`WaterPipe`/`WaterConnector`** → via `Connect`; **`WaterLinkNode`** (Nó Externo) → criado internamente ao conectar 2 contêineres.
>
> ⚠️ **`WaterStation`/`WaterTreatmentGroup` — comportamento MUDOU 7.0.542 → 7.0.547:** na 7.0.542 eram só por `AddToStation`; **na 7.0.547 TAMBÉM são criáveis via `AddItem`** — `net.AddItem("WaterStation")` → `IWDBWATERSTATION` (contêiner vazio) e `plant.AddItem("WaterTreatmentGroup")` → `IWDBWATERTREATMENTGROUP`. `AddToStation(idElem, "")` continua válido (cria a estação JÁ agrupando o elemento) — ambos coexistem (testado: `Estacao1` via AddItem + `Estacao2` via AddToStation na mesma rede). Provável mudança de build 542→547.
>
> ✅ **Conectores e `WaterLinkNode` nascem do `Connect`, não do `AddItem` (Water e Power; validado empiricamente 2026-06-18).** Até o 7.0.541 o `AddItem` aceitava esses tipos (`WaterPipe`/`WaterConnector`/`WaterLinkNode`); nesses builds, crie-os só pelo `Connect` — sinal de que um conector entrou por `AddItem`: `0x800A0005`/`0x80004003` e, daí em diante, também em AddItems válidos. **A partir do 7.0.542**, o `AddItem` desses tipos é **rejeitado limpo com `E_INVALIDARG` (`0x80070057`)** + mensagem em PTB, sem criar objeto. Tipos internos não-usuário (rejeitados, sem classe): `All`, `System`, `Terminal`. Água **ainda não tem tipos virtuais** (sem Visualizações Esquemáticas, ≠ Power).

### Planta de Tratamento (`WaterTreatmentPlant`) — catálogo de unidades por etapa
A Planta de Tratamento é um contêiner (file-level / `AddItem`); suas unidades internas entram por `cad.AddItem(plantaId, "Tipo")` e se ligam por **`WaterInfluentLine`** (afluente) / **`WaterEffluentLine`** (efluente) / `WaterPipe`. Tipos por etapa (ETA água potável / ETE esgoto):

| Etapa | Tipos `Water.*` |
|-------|-----------------|
| Chegada/preliminar | `WaterInletChamber` (câmara de chegada), `WaterBarScreen` (gradeamento), `WaterScreenUnit`, `WaterGritRemovalUnit` (desarenador), `WaterInfluentLine` |
| Físico-químico | `WaterDosingUnit` (dosagem), `WaterMechanicalFlocculator` / `WaterHydraulicFlocculator` (floculação), `WaterSedimentationTank` / `WaterSedimentationTankWithScumRemoval` (decantação), `WaterDissolvedAirFlotationUnit` (flotação DAF), `WaterEqualizationTank` |
| Biológico | `WaterAerationTank` (aeração), `WaterBlower` (soprador), `WaterAerobicReactor` / `WaterAnaerobicReactor`, lagoas (`WaterAeratedLagoon`/`WaterAnaerobicLagoon`/`WaterFacultativeLagoon`/`WaterMaturationLagoon`/`WaterSedimentationLagoon`) |
| Filtração | `WaterFilterUnit`, `WaterAeratedFilter` |
| Desinfecção | `WaterDisinfectionUnit`, `WaterUVDisinfectionUnit` (UV), `WaterO3DisinfectionUnit` (ozônio) |
| Linha de lodo | `WaterSludgeThickener` (adensador), `WaterAerobicDigester` / `WaterAnaerobicDigester`, `WaterDewateringPress` (prensa), `WaterDecanterCentrifuge` (centrífuga), `WaterScrewPump` / `WaterMicrobubblePump`, `WaterConveyorBelt` (esteira), `WaterScumBox`, `WaterGasStorageTank` (gasômetro), `WaterWasteContainer` |
| Efluente | `WaterEffluentLine` |

> ⚠️ **Terminais das unidades de tratamento — NÃO são "em série":** diferente dos equipamentos de distribuição (série = 2 terminais com `PositiveFlowIn`), as unidades de tratamento têm **contagem e semântica de terminal ESPECÍFICAS por tipo**, de acordo com os subprodutos que cada unidade gera (escuma, lodo, biogás).

**🔑 REGRA DE NUMERAÇÃO (validada):** o **número** de cada terminal (`Side` no `Connect`) é a **posição SEQUENCIAL** entre os terminais *presentes* na unidade, sempre nesta ordem fixa:

> **Entrada → Saída → Escuma → Lodo → Biogás**

Ou seja, a numeração pula os ausentes. Exemplos:
- unidade com Entrada+Saída → **Entrada=1, Saída=2**;
- Decantador (Entrada+Saída+Lodo, sem Escuma) → **Entrada=1, Saída=2, Lodo=3** (Lodo NÃO é 4!);
- Reator Anaeróbio (Entrada+Saída+Lodo+Biogás) → **Entrada=1, Saída=2, Lodo=3, Biogás=4**;
- Decantador c/ Remoção de Escuma (Entrada+Saída+Escuma+Lodo) → **Entrada=1, Saída=2, Escuma=3, Lodo=4**;
- Flotador DAF (Entrada+Saída+Escuma) → **Entrada=1, Saída=2, Escuma=3**.

**Tabela de referência — terminais por unidade de tratamento:**

| Terminais | Numeração | Unidades (`Water.*`) |
|-----------|-----------|----------------------|
| **2** | Entrada=1, Saída=2 | `WaterInletChamber`, `WaterBarScreen`, `WaterScreenUnit`, `WaterSluiceGate`, `WaterMechanicalFlocculator`, `WaterHydraulicFlocculator`, `WaterFilterUnit`, `WaterAeratedFilter`, `WaterDisinfectionUnit`, `WaterUVDisinfectionUnit`, `WaterO3DisinfectionUnit`, `WaterEqualizationTank`, `WaterAerationTank`, `WaterScrewPump`, `WaterConveyorBelt`, `WaterScumBox`, `WaterHeatExchanger`, lagoas (`WaterAeratedLagoon`/`WaterAnaerobicLagoon`/`WaterFacultativeLagoon`/`WaterMaturationLagoon`) |
| **3** (+ Lodo) | Entrada=1, Saída=2, **Lodo=3** | `WaterSedimentationTank` (Decantador), `WaterGritRemovalUnit` (desarenador), `WaterDecanterCentrifuge`, `WaterDewateringPress`, `WaterSludgeThickener`, `WaterAerobicDigester`, `WaterSedimentationLagoon` |
| **3** (+ Escuma) | Entrada=1, Saída=2, **Escuma=3** | `WaterDissolvedAirFlotationUnit` (flotação DAF) |
| **4** (+ Escuma+Lodo) | Entrada=1, Saída=2, **Escuma=3, Lodo=4** | `WaterSedimentationTankWithScumRemoval`, `WaterAerobicReactor` |
| **4** (+ Lodo+Biogás) | Entrada=1, Saída=2, **Lodo=3, Biogás=4** | `WaterAnaerobicReactor`, `WaterAnaerobicDigester` |
| **1** (só Saída) | Saída=1 | `WaterDosingUnit` (dosagem — *branch* que injeta), `WaterInfluentLine` (emissário de entrada) |
| **1** (só Entrada) | Entrada=1 | `WaterEffluentLine` (emissário de saída), `WaterGasStorageTank` (gasômetro), `WaterWasteContainer` |
| **0** (sem terminal) | — | `WaterBlower` (soprador), `WaterMicrobubblePump`, `WaterTreatmentPlant`/`WaterTreatmentGroup` (contêineres) |

**🧵 Roteamento ortogonal — use `WaterVertex` (o cano nasce em linha reta ponto-a-ponto).** O `Connect`
liga terminal a terminal com um segmento único: se origem e destino não estão alinhados, sai uma diagonal —
e num fluxograma com linha de lodo/biogás isso vira um emaranhado. Para desenhar em "L" ou "Z", insira
vértices na própria tubulação:

```vb
Dim tubo : Set tubo = cad.Connect(a.ID, b.ID, 3, 1, "WaterPipe")   ' lodo -> adensador
Dim v    : Set v    = cad.AddItem(tubo.ID, "WaterVertex")          ' pai = a TUBULACAO
v.X = a.X : v.Y = b.Y                                               ' cotovelo: desce e depois segue
```
Vários vértices por tubulação, `Index` define a ordem, e tudo persiste no `.wdb`. É o equivalente por
script do duplo clique no meio do conector no Modelador.

**Consequências práticas para o `Connect`:**
- **Fluxo principal** liga sempre **Saída(2) → Entrada(1)** entre unidades inline (de 2+ terminais). Com as unidades alinhadas no canvas (mesmo Y) as linhas saem **retas, sem cruzar**.
- O `WaterDosingUnit` tem **só 1 terminal (Saída=1)** — é um **ramo**, NÃO entra inline. Ligue `Connect(dose, alvo, 1, 1, "WaterPipe")` (a saída do dosador na entrada de uma unidade).
- Os terminais de **subproduto** (Lodo/Escuma/Biogás) são pontas para a **linha de lodo / tratamento de subproduto** — ex.: `Connect(decantador, adensador, 3, 1, "WaterPipe")` liga a saída de lodo (T3) do Decantador na entrada do Adensador. Deixá-los livres é aceitável num exemplo (saída de lodo aberta).
- 🔴 **Erro comum:** usar par fixo `(2,1)` para TODA unidade. Em unidades de 1 terminal (dosador/emissários) ou ao querer o terminal de subproduto, o par fixo gruda no terminal errado e **as linhas cruzam** ou o `Connect` liga ponto indevido.

**🧭 ONDE cada terminal fica no canvas, e como a `Rotation` os move** (medido no Modelador Hidráulico,
Water 7.0.612 — 32 combinações: 4 tipos de 4 terminais em 0/90/180/270 + os de 3 e de 1 terminal):

| `Rotation` | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| **0°** | direita | esquerda | **baixo** | **topo** |
| **90°** | topo | baixo | direita | esquerda |
| **180°** | esquerda | direita | **baixo** | **topo** |
| **270°** | baixo | topo | esquerda | direita |

> 🔴🔴 **São DUAS numerações, e elas só coincidem em 0°** (medido no Water x64 **7.0.622**,
> 2026-09-18, seis tipos de 3 e 4 terminais). A tabela acima é o **número DESENHADO** pelo Modelador
> no anel de seleção. Já o **`Side` do `Connect`** gira **rigidamente** com a `Rotation` — e por isso
> discorda do desenho fora de 0°:
>
> | `Rotation` | `Connect(Side=N)` manda o cano para | o Modelador **desenha** |
> |---|---|---|
> | 0° | T1 dir · T2 esq · T3 baixo · T4 topo | **idêntico** |
> | 90° | T1 baixo · T2 topo · T3 esq · T4 dir | T1 topo · T2 baixo · T3 dir · T4 esq (**1↔2, 3↔4**) |
> | 180° | T1 esq · T2 dir · T3 topo · T4 baixo | T1 esq · T2 dir · T3 baixo · T4 topo (**3↔4**) |
> | 270° | T1 topo · T2 baixo · T3 dir · T4 esq | T1 baixo · T2 topo · T3 esq · T4 dir (**1↔2, 3↔4**) |
>
> 🔑 **O desenho final fica CERTO nos dois casos** — o cano vai para o vizinho do terminal que você
> pediu, reto e sem cruzar. O que diverge é o **rótulo**: em 90°, `Connect(Side=1)` leva o cano para
> **baixo** e o círculo desenhado ali diz **2**. Então: **para posicionar vizinhos por script, use a
> coluna do `Side` (rotação rígida); para conferir visualmente no Modelador, use a coluna do desenho.**
> Cruzar as duas é o que faz parecer que há defeito de terminal quando não há.
>
> ⚠️ **Anomalia dentro disso:** entre **0° e 180° o desenho gira T1/T2 mas
> NÃO gira T3/T4** — em 180° os terminais 3 e 4 ficam onde estavam em 0° (3 baixo, 4 topo). Entre 90° e
> 270° todos giram. Por isso a linha de 180° desta tabela foi **corrigida em 2026-09-18**: dizia
> "T3 topo, T4 baixo" (o valor do `Side`, deduzido pela rotação rígida) e o desenho mostra o oposto.

> ⚠️ **A tabela acima foi medida nos tipos de 3 e 4 terminais** (Reator Anaeróbio/Aeróbio, Digestor
> Anaeróbio, Decantador c/ Remoção de Escuma, Decantador, Desarenador, Adensador, DAF…). 🔴 **Ela NÃO é
> universal: o lado de cada terminal é desenhado por TIPO.** Medido no 7.0.612: numa cadeia ligada da
> esquerda para a direita em `rot=0`, `WaterInletChamber` e `WaterSedimentationTank` recebem pela
> **esquerda** e entregam pela **direita** (o oposto do Reator Anaeróbio). Consequência prática: **antes de
> posicionar, confirme o lado no tipo que você vai usar** — o sintoma de errar é o cano sair pelo lado
> oposto e **atravessar o próprio símbolo**. Duas formas de confirmar: (a) o Modelador numera os terminais
> (zoom); (b) por script, ler os rótulos `Texto1..4` do grupo `TerminalNumbers` do XControl importado e
> comparar com o centro do controle.

Os quatro terminais giram **junto com o símbolo** (no XControl da Tela são dois `DynamicRotate` —
`DR_Connector` para T1/T2 e `DR_Connector2` para T4/T3 — ligados à mesma `Rotation`, ao lado do
`DR_Equipment` do símbolo). Isto é o que faz o desenho fechar: **posicione cada vizinho na direção que a
tabela dá para a rotação usada** e as tubulações saem retas, sem cruzar. Girar o equipamento e deixar os
vizinhos no layout de 0° é o que produz aquele emaranhado de linhas que parece defeito e não é.

🔴 **O grupo `TerminalNumbers` do XControl NÃO é oráculo:** ele existe (`Texto1..4` com os números) mas
**não está sob nenhum `DynamicRotate`** e nasce invisível — é rótulo de layout do autor da lib. Deixá-lo
visível mostra os números na posição de 0° independentemente da rotação real. Para conferir terminal ×
rotação use o **Modelador Hidráulico**, que numera os terminais de verdade ao redor do equipamento.

**Como descobrir/confirmar os terminais de um tipo não listado:**
1. **Visual no editor** — os terminais aparecem **numerados** e o símbolo mostra a **seta de fluxo**; o número segue a regra Entrada→Saída→Escuma→Lodo→Biogás.
2. **Por script, pós-Sincronização de Objetos de Dados** — cada data object expõe `Terminal1..N` como filhos (`obj.Terminal1`, `obj.Terminal2`, … cada um com `EstadoTerminal`) → dá p/ **contar/enumerar** os terminais de qualquer tipo.

### Planta de Tratamento — o que o modelo entrega por tipo (medido no 7.0.612)

**Nome default de cada tipo é em PTB** — útil porque logo após o `AddItem` você já pode logar/conferir o
objeto sem renomear (e é como o usuário vê no Modelador):

| `Type` | nome default | | `Type` | nome default |
|---|---|---|---|---|
| `WaterTreatmentPlant` | `PlantaTratamento1` | | `WaterTreatmentGroup` | `GrupoTratamento1` |
| `WaterInletChamber` | `Camara1` | | `WaterSluiceGate` | `Comporta1` |
| `WaterBarScreen` | `GradeMecanizada1` | | `WaterScreenUnit` | `Peneira1` |
| `WaterGritRemovalUnit` | `Desarenador1` | | `WaterInfluentLine` | `EmissarioEntrada1` |
| `WaterEffluentLine` | `EmissarioSaida1` | | `WaterDosingUnit` | `Dosador1` |
| `WaterEqualizationTank` | `TanqueEqualizacao1` | | `WaterMechanicalFlocculator` | `FloculadorMecanico1` |
| `WaterHydraulicFlocculator` | `FloculadorHidraulico1` | | `WaterSedimentationTank` | `TanqueDecantador1` |
| `WaterSedimentationTankWithScumRemoval` | `TanqueDecantadorComRemocaoEscuma1` | | `WaterDissolvedAirFlotationUnit` | `FlotadorArDissolvido1` |
| `WaterFilterUnit` | `Filtro1` | | `WaterAeratedFilter` | `FiltroAerado1` |
| `WaterDisinfectionUnit` | `UnidadeDesinfeccao1` | | `WaterUVDisinfectionUnit` | `UnidadeDesinfeccaoUV1` |
| `WaterO3DisinfectionUnit` | `UnidadeDesinfeccaoO31` | | `WaterAerationTank` | `TanqueAerador1` |
| `WaterAerobicReactor` | `ReatorAerobio1` | | `WaterAnaerobicReactor` | `ReatorAnaerobio1` |
| `WaterAeratedLagoon` | `LagoaAerada1` | | `WaterAnaerobicLagoon` | `LagoaAnaerobia1` |
| `WaterFacultativeLagoon` | `LagoaFacultativa1` | | `WaterMaturationLagoon` | `LagoaMaturacao1` |
| `WaterSedimentationLagoon` | `LagoaSedimentacao1` | | `WaterSludgeThickener` | `AdensadorLodo1` |
| `WaterAerobicDigester` | `DigestorAerobio1` | | `WaterAnaerobicDigester` | `DigestorAnaerobio1` |
| `WaterDewateringPress` | `PrensaDesaguadora1` | | `WaterDecanterCentrifuge` | `DecantadorCentrifugo1` |
| `WaterScumBox` | `CaixaEscuma1` | | `WaterGasStorageTank` | `TanqueBiogas1` |
| `WaterWasteContainer` | `ContainerResiduos1` | | `WaterConveyorBelt` | `CorreiaTransportadora1` |
| `WaterScrewPump` | `BombaParafuso1` | | `WaterMicrobubblePump` | `BombaMicroBolha1` |
| `WaterBlower` | `Soprador1` | | `WaterHeatExchanger` | `TrocadorCalor1` |

**Propriedades — duas camadas, e o nome importa:**
- No **item do modelo (CAD)** vivem as 11 da especificação: `X`, `Y`, `Size`, `Rotation`, `DisplayX`,
  `DisplayY`, `ComponentId`, `Elevation`, `DocString`, `Note`, `CustomData` (todas leitura **e** escrita;
  `Rotation` aceita 45° e outros valores fora dos múltiplos de 90).
- No **objeto de dados** (pós-sync) só sobram `ComponentId`, `Elevation`, `DocString` e `Note` — as
  geométricas são do modelo. Ler `X`/`Rotation` num data object dá **erro 438**; não é defeito.
- 🔴 **Posição de item do CAD é `.X`/`.Y`** — `Left`/`Top` **não existem** (438), e **`GetPropertyValue`
  também não funciona** nesses itens (erro): use acesso direto à propriedade.

**Estrutura interna dos objetos de dados gerados:** cada `Terminal<N>` traz um `EstadoTerminal`
(`WaterDiscreteMeasurement`, `MeasurementType = *TerminalState`). Dos 40 equipamentos, **só a Comporta
(`WaterSluiceGate`) nasce com `Measurements`** (`WaterMeasurementGroup`) — é o único com estado próprio na
especificação; os outros 39 têm apenas os terminais.

**Grupo de Tratamento (`WaterTreatmentGroup`) — agrupar e desagrupar:**
- `cad.AddToStation(idEquip, idGrupo)` move o equipamento **para dentro** do grupo (sai da Planta);
  `cad.AddToStation(idEquip, "")` cria o grupo já agrupando (nome `GrupoTratamento1`).
- `cad.RemoveFrom(idEquip, idGrupo)` devolve o equipamento à Planta — e 🔴 **quando o grupo esvazia, ele é
  DESCARTADO** (com 2 elementos, remover 1 mantém o grupo). Mesma regra da `WaterStation` da Rede — é
  histórico do modelo, não novidade.
- Depois disso, a referência que você guardou do grupo responde **`0x8004FB01`** em qualquer propriedade
  (rejeição limpa) e `cad.Item(idAntigo)` enumera com **erro 451**. Reobtenha por enumeração.
- 🔴 **Atribuição recusada no CAD — até o 7.0.669** (mesma DLL do CAD do Power): uma atribuição recusada com
  `0x8004FB01` (ex.: `ItemType` de um `WaterGenericItem` = GUID inexistente) faz **toda** escrita seguinte no modelo
  (`ShortName` da bomba, `FontSize` da Rede) falhar com o mesmo erro até fechar o `WaterConfig`. Nesses builds,
  valide o valor antes de atribuir; depois de uma recusa, feche e reabra o `WaterConfig` antes de continuar.
  **A partir do 7.0.670** a escrita válida seguinte grava, também depois de recusas seguidas, de reobter `cfg.CAD` e
  de salvar/reabrir (validado no Water x64 7.0.675). Detalhe em [`elipse-power`](../elipse-power/SKILL.md).
- `cad.DuplicateChildren(idPlanta, "Dup_")` duplica equipamentos e tubulações; um **grupo vazio não é
  duplicado** (nasceria vazio e seria descartado), um grupo populado é.

🔴 **`SyncDataObjects(False, True)` (AutoCreate) cria UM PRJ POR CONTÊINER** — uma Planta chamada `Pl` gera
`Pl.prj` ao lado do PRJ principal, e o `ImportToScreen` põe a Tela lá dentro. Consequência prática: **use
nome CURTO nos contêineres**. A Tela nasce como `Tela_<contêiner>` e, passando de ~32 caracteres, o nome é
truncado e `Application.GetObject("Tela_<contêiner>")` passa a falhar `0x80004005` — parece bug do import e
é só o limite de identificador (visto com `P_SedimentationTankWithScumRemoval`).

⚠️ A Tela gerada tem `Width`/`Height` proporcionais à extensão do modelo (ex. 40000×30000) e **o XControl
importado tem tamanho FIXO** (6070×3450 unidades), independente do `Size` do item no CAD. Para uma captura
legível de um único equipamento, encolha a Tela (`tela.Width`/`Height`) e mova o grupo `_Modelo`
(`grp.X`/`grp.Y`) — aí o zoom "Preencher" (`"Tela?4??"`) amplia de verdade.

### Criar por script — `CreateFile`
Objetos Water **file-level** (EcoFiles), além dos 14 do E3 (tabela completa em [`elipse-project-installer`](../elipse-project-installer/SKILL.md)):

| Objeto | `ClassName` |
|--------|-------------|
| Configuração do Water | `Water.WaterConfig` |
| Sistema/Rede de Distribuição de Água | `Water.WaterDistributionNetwork` |
| Planta de Tratamento de Águas | `Water.WaterTreatmentPlant` |
| ~~Estação~~ / ~~Grupo de Tratamento~~ | 🔴 **NÃO são file-level** — `CreateFile "Water.WaterTreatmentGroup"` responde `0x80070057` (medido 7.0.612). Só os **dois contêineres raiz** acima saem por `CreateFile`; agrupador nasce no modelo (`AddItem`/`AddToStation`) ou como filho de um contêiner de dados (`AddObject`). |

> Esses objetos Water são file-level (EcoFiles). A partir da documentação do 7.0.543, a tabela `ClassName` do `CreateFile` do Manual de Scripts do Water lista a Configuração do Water, a Rede de Distribuição e a Planta de Tratamento (antes faltavam).
>
> 🔑 **Duas camadas (resolve o `WDB` que aparece no painel):** (1) **data object file-level** = `Water.WaterDistributionNetwork` (criado por `CreateFile`); (2) **elemento do modelo/CAD** = prefixo `Water.WDBWater…` — é o que `CAD.AddItem` cria e o que o painel de Propriedades mostra ao selecionar um item no editor do modelo (ex. `Water.WDBWATERDISTRIBUTIONNETWORK`). Equipamentos internos (bombas/válvulas) = `CAD.AddItem`, NÃO `CreateFile`.

### Workflow VALIDADO — montar o modelo por script (design-time, 2026-06-12)
```vb
' 1) config + ModelFile (OBRIGATORIO) + CAD
' 🔴 HEADLESS /runscript: CreateDomain ANTES — senao GetObject de top-level FALHA domain-less (Empty/0x80004005)
Application.CreateDomain "C:\App\AppWater.dom"  ' (em CustomConfig/Studio com Dominio aberto, isso ja esta carregado)
Application.CreatePRJ "AppWater"
Dim cfg : Set cfg = Application.CreateFile("AppWater", "Water.WaterConfig", "ConfiguracaoWater", "", False, False)  ' capture o RETORNO (VarType=9 WaterConfig)
' equivalente COM Dominio carregado: Set cfg = Application.GetObject("ConfiguracaoWater")  -- so resolve apos CreateDomain/OpenDomain (validado no Water 7.0.550), NAO domain-less
cfg.ModelFile = "AppWater.wdb"                 ' cria/associa o WDB — antes do CAD!
Dim cad : Set cad = cfg.CAD
Dim sysId : sysId = cad.System.ID              ' raiz = {00000001-0000-0000-0000-000000000000}

' 2) rede + equipamentos POSICIONADOS (X/Y) — senao nascem todos em (0,0)
Dim net  : Set net  = cad.AddItem(sysId, "WaterDistributionNetwork") : net.Name = "Sistema1" : net.X=80 : net.Y=80  ' conteiner a nivel System: dar posicao VISIVEL, nao (0,0)
Dim well : Set well = cad.AddItem(net.ID, "WaterSupplyWell") : well.Name="Poco1"  : well.X=50  : well.Y=150
Dim pump : Set pump = cad.AddItem(net.ID, "WaterPump")       : pump.Name="Bomba1" : pump.X=200 : pump.Y=150
Dim tank : Set tank = cad.AddItem(net.ID, "WaterTank")       : tank.Name="Tanque1": tank.X=350 : tank.Y=150

' 3) conexoes (tubulacao) — usam o .ID (GUID) de cada elemento
cad.Connect well.ID, pump.ID, 1, 1, "WaterPipe"   ' Poco(T1) -> Bomba(T1 succao)
cad.Connect pump.ID, tank.ID, 2, 1, "WaterPipe"   ' Bomba(T2 recalque) -> Tanque(T1)
' 4) objetos de dados + Telas, por script (a partir do 7.0.552)
cfg.SyncDataObjects False, True
Application.SaveAll
cfg.ImportToScreen -1, False, True, True
Application.SaveAll
' (ate o 7.0.551 so pela interface: botao direito no ConfiguracaoWater > Modelo Hidraulico)
```

**Gotchas validados:**
- `cad.System.ID` = GUID-raiz fixo `{00000001-0000-0000-0000-000000000000}` — use-o como `ParentId` da 1ª `AddItem`.
- **`cad.System` é a coleção-raiz E a "view" do modelo** (confirmado via AppBrowser): além de `ID`/`Count` e dos métodos de coleção `AddItem`/`Item`/`RemoveItem`/`Parent`, é onde vivem as **propriedades de canvas/desenho**: `CanvasLeft`/`CanvasTop`/`CanvasRight`/`CanvasBottom`, `GridSize`, `FontSize`, `BackColorTop`/`BackColorBottom`, `BackgroundImage`, `StrokeColor`/`StrokeColorDepressurized`/`StrokeThickness`. (Não nos itens — corrige suposição anterior.)
- Cada elemento tem `.ID` (GUID próprio) — é o que se passa em `AddItem(ParentId,...)` e `Connect(Id1,Id2,...)`.
- **Posicione os itens** com `.X`/`.Y` (canvas default ~`0..400` × `0..300`, `CanvasRight`/`CanvasBottom`): sem isso, todos nascem em `(0,0)` sobrepostos. Há também `.Size` (default 20) e **`.Rotation`** (graus, double) p/ orientar o símbolo e os terminais — ex.: bomba horizontal com sucção(T1)→recalque(T2) na direção do fluxo.
- 🧭 **Layout LEGÍVEL no CAD é obrigatório:** contêineres espaçados e centralizados no
  System, nada sobreposto nem colado nas bordas; dentro de cada contêiner, equipamentos em posição legível com
  ligações em **ângulo reto**; e o **canvas** de cada contêiner ajustado ao conteúdo. O item nasce em `(0,0)`, no canto
  superior esquerdo e com o ícone cortado: dê sempre uma posição visível. O Modelador Hidráulico usa o **mesmo motor**
  do Elétrico, então valem as regras da seção *🧭 Layout LEGÍVEL no CAD* do [`elipse-power`](../elipse-power/SKILL.md) (medidas
  no Power 7.0.699):
  - `X`/`Y` = **centro** do símbolo. Os equipamentos de 2 terminais (bomba, válvulas, tanque, filtro…) têm T1 em
    `+Size/2` e T2 em `-Size/2` no eixo (`Rotation=0`: T1 à direita), e os de 1 terminal (poço, nó, ponto de
    abastecimento) têm o terminal no centro. O eixo Y cresce para **baixo**.
  - Ângulo reto: alinhe os terminais no mesmo X ou Y e, onde não alinhar, ponha um `WaterVertex` no canto com o
    **tubo/conector como pai** (ver acima).
  - Rótulo: `DisplayX`/`DisplayY` acompanham o `X`/`Y`, mas não a `Rotation`. Acerte-os depois de posicionar.
  - Canvas: `CanvasLeft/Top/Right/Bottom` de cada contêiner (padrão `0..400 × 0..300`) enquadrando itens e rótulos,
    com ~5% de margem (a regra do *Ajustar ao conteúdo* do Studio).
  - 🔴 **EXCEÇÃO:** ao reproduzir ou importar um modelo existente, mantenha as coordenadas originais.
- Idempotência: re-rodar adiciona DUPLICATAS — antes de criar, itere `For Each ch In cad.System` e `cad.DeleteItem ch.ID` da rede homônima.

### Terminais (parâmetros `Side1`/`Side2` do `Connect`)
> 🔴 **Esta tabela vale só p/ DISTRIBUIÇÃO (em série / 1-terminal).** Em **unidades de TRATAMENTO** a numeração NÃO é o par fixo `(2,1)` — segue a ordem `Entrada→Saída→Escuma→Lodo→Biogás` e varia por tipo (ver tabela de terminais por unidade na seção "Planta de Tratamento" acima). Aplicar `(2,1)` em unidade de tratamento gruda no terminal errado e cruza as linhas.

Terminais numerados **1 a 4**. `Connect(Id1, Id2, Side1, Side2, Type)` → `Side` = nº do terminal em cada elemento. Quantidade/semântica por tipo:

| Tipo | Terminais | Semântica |
|------|-----------|-----------|
| "Em série": `WaterPump`, `WaterTank`, `WaterSubmersibleWellPump`, válvulas (`Water*Valve`), `WaterMeasuringPoint2T` | **2** | **T1 = entrada/sucção**, **T2 = saída/recalque**. A prop `PositiveFlowIn` define o terminal de fluxo positivo de entrada (default T1). |
| 1-terminal: `WaterSupplyWell`, `WaterSupplyPoint`, `WaterMeasuringPoint1T`, consumidores (`WaterConsumer*`) | **1** | só T1 (ponto único de ligação). |
| `WaterPipe` | — | é a própria conexão criada pelo `Connect`. |

> 🔴 **`Connect` é PERMISSIVO com `Side` inválido — e isso não avisa nada** (medido 7.0.612, e
> **idêntico nos tipos legados** `WaterSupplyWell`/`WaterMeasuringPoint1T`, logo é histórico, não regressão):
> num elemento de **1 terminal**, `Side` 2, 9 ou qualquer outro é **aceito com `Err=0`** e a ligação gruda no
> **terminal 1** — quatro `Connect` em `Side` 1..4 num Dosador/Emissário/Gasômetro produzem quatro tubulações
> no mesmo ponto. Num elemento de **2+ terminais**, `Side` acima do máximo (ou 0) é rejeitado, mas com uma
> exceção .NET crua: **`0x80131509`**. E **conexão duplicada no mesmo par de terminais é aceita** (nasce
> `Tubulacao<n>` repetida). Conclusão prática: **o `Side` é responsabilidade do seu script** — confira a
> contagem de terminais do tipo na tabela acima antes de conectar; não espere erro do produto.
> O mesmo vale no Elipse Power: o `Connect` do CAD é comum aos dois produtos.
>
> 🔴 **Gotcha (erro comum):** numa bomba/válvula NÃO ligue entrada e saída no mesmo terminal. Fluxo típico: `Poço(T1) → Bomba(T1 sucção)`, depois `Bomba(T2 recalque) → Tanque(T1)`:
> ```vb
> cad.Connect well.ID, pump.ID, 1, 1, "WaterPipe"   ' Poço(T1) -> Bomba(T1 sucção)
> cad.Connect pump.ID, tank.ID, 2, 1, "WaterPipe"   ' Bomba(T2 recalque) -> Tanque(T1)
> ```
> Usar `(...,1,1)` nas duas gruda ambas as tubulações no T1 (sucção) da bomba.

> 🔵 **Tubulação inclinada na Tela importada = ponto de conexão fora da linha de centro do símbolo.** Até a
> **WaterControls.lib Update 15** (7.0.556), o terminal 1 do `WaterSupplyWell` ficava ~98 hm fora da
> linha de centro, e a tubulação do Poço saía inclinada na Tela mesmo com os equipamentos no mesmo `Y` do modelo.
> A correção moveu o ponto de conexão de `SupplyWell`, `SupplyPoint`, `Blower` e `MicrobubblePump` para o objeto
> interno `_ObjArea` (cujo centro é o centro do XControl) e alinhou os terminais de `DosingUnit`, `EffluentLine`,
> `EqualizationTank`, `FilterUnit`, `InfluentLine`, `ScreenUnit`, `ScrewPump` e `ScumBox`. **Para quem cria XControl
> próprio de display:** cole o ponto de conexão num objeto centrado no símbolo, senão a tubulação herda o desvio.
> **Diagnóstico por script:** depois do `ImportToScreen`, a `Height` do `DrawConnector` gerado para uma ligação
> horizontal entre equipamentos no mesmo `Y` deve ficar perto de 0 (≤ ~3 hm na lib corrigida). Os conectores ficam
> aninhados em grupos da Tela (ex.: `_Modelo`), então a busca precisa ser recursiva.

### Ligar duas redes de distribuição — objeto Conector (validado 2026-06-15)
Uma `WaterDistributionNetwork` nasce **vazia** (só o contêiner). Para **interligar duas redes**, NÃO se usa um `WaterPipe` entre elas (isso retorna **`0x8004FB07`**) — usa-se um **Conector**, criado pelo MESMO método `Connect`, mas com o **tipo `"WaterConnector"`**:

```vb
' net1Id / net2Id = .ID das duas WaterDistributionNetwork (filhas do System)
Dim conn : Set conn = cad.Connect(net1Id, net2Id, 1, 1, "WaterConnector")
' conn = objeto Conector (data object Water.WDBWATERCONNECTOR), com Terminal1 / Terminal2 (GUIDs)
```

O Conector:
- nasce como **filho do System** (ao lado das redes), nomeado `Conector1`, `Conector2`, …;
- tem **`Terminal1`** e **`Terminal2`** (GUIDs apontando para os dois extremos);
- **cria automaticamente um nó `NoExterno1` (um `WaterLinkNode`) DENTRO de cada rede** — é o ponto de fronteira que representa a ligação para a rede do outro lado (o `NoExterno` numa rede mostra o nome da rede oposta). Você NÃO cria esse nó manualmente.

> 🔴 **Gotcha — ligar redes:** com `"WaterPipe"` falha (`0x8004FB07`); use sempre `"WaterConnector"`.
>
> 🟢 **Histórico — até o 7.0.541 o `AddItem` aceitava `WaterLinkNode`; o Nó Externo válido é o que o Conector cria.** **A partir do 7.0.542** o `AddItem` de `WaterLinkNode` (e de `WaterPipe`/`WaterConnector`) é recusado com `E_INVALIDARG` (`0x80070057`) e mensagem em PTB (*"O Nó Externo não pode ser criado com AddItem; ele é criado automaticamente ao conectar redes."*), sem criar nada. Em qualquer build: o Nó Externo só nasce do Conector (fronteira entre redes); nó de junção interna é `WaterNode` por `AddItem` (ver acima). Em build ≤ 7.0.541, **nunca** `AddItem "WaterLinkNode"`.

Para enumerar o `NoExterno` criado (ex.: ligar um equipamento interno à fronteira): a própria rede é enumerável — `For Each x In netObj : if x.Name = "NoExterno1" ... : Next`.

> 🔒 **O modelo hidráulico se lê e se altera pelo produto:** o caminho suportado é o script do Studio, por
> `WaterConfig.CAD`. Um programa externo que cria o objeto COM da `XdbLib` recebe **`0x80070005`** ("O acesso aos dados
> do modelo não foi liberado para este programa.").
> **Diagnóstico:** `cfg.CAD` com `0x80070005` (no VBScript pode aparecer como `0x46`) **dentro** do Studio = a
> `XDBLib.dll` da instalação é de outro build que o `Water.e3`; reinstale o produto.

## Medições e fontes (runtime)

`WaterAnalogMeasurement` / `WaterDiscreteMeasurement`: `ActiveSource` (WaterSourceType), `StudyInputSource`, `MeasurementType`, `Value`/`Quality`/`TimeStamp`, `MeasurementColor` (ECO_COLOR), `Caption`, `Unit`/`UnitAcronym`. Fontes: `WaterAnalogSource` / `WaterDiscreteSource`. 🔴 **A origem da fonte é a PROPRIEDADE-LINK `Tag` (azul no Studio): `fonte.Tag = "Driver1.Nivel"`** (também `Driver1.Nivel.Value` ou `:Driver1.Nivel.Value`), não uma associação `Links.CreateLink "Value"`. O mesmo vale para os `*WriteTag`/`*FeedbackTag` das unidades de comando (o `CreateLink` é aceito sem erro na criação, mas em runtime a medida não recebe valor; ver [`elipse-power`](../elipse-power/SKILL.md)). Comandos: `WaterCommandUnit` (`Operate`/`Select`/`Cancel`/`Abort`, `AddOperateScript`...), `WaterSetpointCommandUnit`, intertravamentos `WaterInterlockGroup`/`Unit`.

> **A partir do 7.0.690:** `WaterCommandUnit` e `WaterSetpointCommandUnit` podem ser comandados por **cliente OPC UA externo**: `Operate`/`Select`/`Cancel`/`Abort` e, no Setpoint, `OperateValue(Double)` no lugar de `Operate` viram métodos do Servidor OPC UA do E3. Opção do Domínio "Expor operações dos comandos (Power/Water)" e objeto exposto **com escrita**. Detalhes em [`elipse-ua-server`](../elipse-ua-server/SKILL.md).

> **Select automático exige `OnSelect` (a partir do 7.0.685).**
> Numa conversão com Select automático antes do `Operate` (`AutoSelect`) e **sem** script `OnSelect`, todo `Operate`
> é recusado na hora com "O script do comando não foi definido.", sem rodar o `OnOperate` e sem deixar o comando em
> andamento; vale também para o `WaterSetpointCommandUnit` com atraso antes do Operate (`EventDelay`). Setpoint
> **desabilitado durante o atraso** volta ao estado livre (e opera de novo depois de reabilitado), e
> `Abort` na espera depois do Select automático (`DelayAfterAutoSelect`) faz o `Operate` seguinte passar pelo Select de
> novo. 🕰️ **Até o 7.0.684**, ao usar Select automático, defina sempre um `OnSelect` (mesmo que só aceite) ou desligue o
> Select automático: sem ele, o 2º `Operate` executa sem passar pelo Select e o setpoint com atraso fica em andamento
> ("Já existe um comando em andamento."). Nesses builds, também não desabilite o setpoint durante o atraso (ele fica em
> andamento) e leve em conta que, depois de um `Abort` no `DelayAfterAutoSelect`, o `Operate` seguinte sai sem Select. A
> regra equivalente do Power está em [`elipse-power`](../elipse-power/SKILL.md).

### Comandos Setpoint — montar por script (medido 7.0.622)

🔴 **O Water não traz NENHUM tipo de comando Setpoint de fábrica** — os três `CommandTypes` default
(`*GateState`, `*PumpState`, `*ValveState`) são **discretos**. Quem quiser Setpoint cria o tipo:

```vb
' 2 = wcfSetpointCommand (0 = wcfDiscreteCommand; o valor 1 e reservado, nao usado no Water)
Set spt = cfg.CommandTypes.AddType("SPPressao", 2, "Setpoint de Pressao", 2000)
spt.MeasurementType = "*Pressure"          ' tem de ser um tipo ANALOGICO
Set cv = spt.Conversions.Item(1)           ' o tipo ja nasce com UMA conversao, "(default)", Unit vazia
cv.Unit = "Bar"                            ' *Pressure: Bar/bar, mH2O/m.c.a., Psi/psi, Pascal/Pa

net.AddObject "Water.WaterPump", True, "B1"                ' rede de dados criada por CreateFile
eq.AddObject  "Water.WaterCommandGroup",    True, "Commands"   ' nome FIXO
grp.AddObject "Water.WaterSetpointCommand", True, "SP1"        ' o grupo aceita VARIOS
cmd.CommandType = "SPPressao" : cmd.Conversion = "(default)"
' a unidade "Setpoint" (WaterSetpointCommandUnit) nasce SOZINHA dentro do comando (instancia fixa)
```

- 🔑 **`UnitAcronym` da unidade só resolve em RUNTIME** — em design-time é **sempre vazio**, porque
  a configuração do comando só é resolvida no contexto de ativação.
  Ler no Studio e concluir "não resolveu" é o engano clássico aqui.
- 🔴 **A conversão `(default)` não é deletável** (`DeleteConversion` → **erro 5**); dá para acrescentar
  outras por `AddConversion`. Um comando que aponte para uma conversão **inexistente** fica mudo: o tipo
  conecta, mas a conversão não é resolvida e o acrônimo fica vazio, **sem erro**.
- ⚠️ **`For Each` na coleção `CommandTypes` dá erro 438** (em `AnalogTypes` enumera normal) — iterar por
  `Item(i)` com `Count`.
- Criar comandos é **barato**: 100.000 em ~1,8 s, bem diferente do `AddItem` no CAD.
- Até o **7.0.613** cada unidade Setpoint enumerava os arquivos do Domínio na ativação (0,11 ms por unidade);
  corrigido no **7.0.614**. ✅ Medido, Water x64, 100.000 comandos: **12.106 → 1.116 ms
  (10,8×)**, com controle de 0 comandos (58 ms) e teto de grafo idêntico sem lookup (1.164/1.104 ms). Era **só
  desempenho**: o acrônimo resolveu certo em 100.000/100.000 **nos dois builds**.

### Regras do `CommandTypes.AddType` e da conversão (iguais às do Power)

- 🔴 **Nome começando com `*` → `E_INVALIDARG` (erro 5):** o `*` é reservado aos tipos do produto. Nome vazio = nome
  padrão. `Function` fora de 0/2 → `E_INVALIDARG`. Configuração ativa → `E3_E_OBJECT_ACTIVE`.
- A conversão (`IWaterCommandTypeConversion`) tem o mesmo contrato do Power: `OperateScript` e
  `SelectScript` como **texto**, `CommandValue(Semântica)` com os valores por semântica, `AutoSelect`,
  `AutoSelectDelay` e `FeedbackTimeout` (ms). A unidade (`WaterCommandUnit`) tem `OperateWriteTag`
  (propriedade-link) e `StatusMessage` gravável. O script de fim de operação (`OperateFinishedScript`) também
  existe, como no Power.
- 🔴 **O `Operate` NÃO checa intertravamento** (igual ao Power). Ele só recusa: comando desabilitado, outro
  comando em andamento, unidade sem `OperateScript`, e `AutoSelect` ligado sem `SelectScript` (*"O script do
  comando não foi definido."*). Quem bloqueia por intertravamento é o Water Explorer
  (`CommandInterlockMode = 2`); regra que tem de valer por qualquer caminho vai **dentro do `OperateScript`**.

### Enum confirmado
- `EWaterType`: `wtRaw=0`, `wtTreated=1` (propriedade `WaterType` de redes/plantas; visto `wtTreated` no DemoWater).

## Data-objects nas Pastas via `AddObject` (baixo nível) — validado 2026-06-24

As 88 classes `Water.e3` (data-objects `Water*` prefixados, nas Pastas: redes/plantas/estações) podem ser criadas por **`AddObject`** nos contêineres. No Water, em builds **< 7.0.552** o sync GUI→data-objects NÃO era scriptável (ver seção abaixo) e `AddObject` era a **única via scriptável**; **≥7.0.552 o `cfg.SyncDataObjects` cobre o sync** (mas `AddObject` segue útil p/ popular data-objects diretamente). Validação empírica (install Water 7.0.547):
- **Equipamento/unidades multi-instância → `AddObject` OK** (63 das 88): unidades de ETA/ETE (`WaterSedimentationTank`, `WaterAeratedFilter`, `WaterAnaerobicReactor`, `WaterFilterUnit`, …), bombas (`WaterPump`/`WaterScrewPump`/`WaterSubmersibleWellPump`/`WaterMicrobubblePump`), as 7 válvulas, `WaterTank`, `WaterMeasuringPoint1T/2T`, `WaterStation`, `WaterTreatmentGroup`, `WaterSupplyWell/Point`, consumidores, `WaterGenericItem`, `WaterInfluentLine`/`WaterEffluentLine`, etc.
- **Sub-componentes → não passe ObjectName próprio (dá erro 5).** No Power (medido no 7.0.681) os sub-componentes de
  **nome fixo** entram por `AddObject(Classe, True)` **sem ObjectName**, um por pai (nome próprio = erro `0x5`; 2ª
  chamada = `0x80004005`), e só terminais, o `TopologyProcessor` e a fonte `Operator` nascem sozinhos. **No Water isso
  não foi revalidado:** espere o mesmo para `WaterAnalog*Source`/`WaterDiscrete*Source` e `WaterInterlockGroup` (nome
  fixo) e para `WaterTerminal`/`TopologyProcessorWaterStudy`/fonte `Operator` (automáticos), mas confirme com um teste
  antes de afirmar.
- 🔴 **Os GRUPOS e os COMANDOS saem por `AddObject` normalmente (medido 7.0.622)** — `WaterMeasurementGroup` (já medido no 7.0.612), **`WaterCommandGroup`** e **`WaterSetpointCommand`**/`WaterDiscreteCommand`. Use o **nome fixo** do grupo (`"Commands"` / `"Measurements"`) (sem ObjectName também deve servir, como no Power): é por esse nome que o produto o encontra.

> **WaterCAD re-validado (7.0.547):** `cfg.ModelFile=".wdb"` (pré-requisito) → `cfg.CAD` (`WaterCAD`) → `cad.System` (`IWDBSYS`, ID GUID `{00000001-…}`) → `cad.AddItem(parentId, "Water*")` → coclasses `IWDB*` (`IWDBWATERDISTRIBUTIONNETWORK`/`IWDBWATERPUMP`/`IWDBWATERTANK`). `AddItem` com Type **SEM** prefixo (`"Pump"`) → **erro 5** (confirma que o Water exige `Water*`, ao contrário do Power que é sem prefixo).

### 🔁 O sincronismo REAPROVEITA os data-objects que já existem (medido 7.0.612)

Criar os objetos de dados **antes** do modelo é um caminho legítimo: um data-object feito por `AddObject`
nasce com **`ID = {00000000-0000-0000-0000-000000000000}`** (o GUID é o vínculo com o item do modelo, e
ainda não há item). Ao montar o mesmo equipamento no CAD **com o mesmo nome** e rodar
`cfg.SyncDataObjects False, True`, o sync **casa pelo NOME e reaproveita**: nada é duplicado e cada objeto
recebe **exatamente o GUID do item do CAD**. O `ImportToScreen` em seguida gera uma instância por
equipamento, como no fluxo normal.

As três situações, todas resolvidas sem erro:

| situação | o que o sync faz |
|---|---|
| data-object e item do modelo com **mesmo nome e mesmo tipo** | **reaproveita** — preenche o `ID`, não duplica |
| data-object **sem** item correspondente ("órfão") | **mantém** intacto, com o `ID` zerado — não apaga nada |
| **mesmo nome, tipo diferente** do item do modelo | **renomeia o antigo** para `<Nome>_Renomeado` (segue com ID zerado) e **cria o novo** com o tipo e o `ID` do modelo |
| item no modelo **sem** data-object | cria o objeto normalmente |

Ou seja: o sync nunca sobrescreve nem descarta trabalho manual — no pior caso deixa um órfão renomeado ao
lado. Útil para quem popula dados por CSV/script antes de desenhar o modelo.

### Data-objects dos tipos de tratamento por `AddObject` (re-validado 7.0.612)

Os 40 tipos novos **+ o `WaterTreatmentGroup`** entram por `AddObject` num contêiner de dados criado por
`CreateFile "Water.WaterTreatmentPlant"` — **41/41 aceitos**, e cada um já nasce com os seus `Terminal<N>`
(3 tipos com 0 terminais, 5 com 1, 21 com 2, 8 com 3, 4 com 4 — a mesma distribuição que o sync produz).
Na **Rede de dados** (`Water.WaterDistributionNetwork`) os mesmos 41 são **rejeitados** (`E_FAIL`
`0x80004005`) — o containment dos data-objects espelha o do modelo.

🔴 **`AddObject` exige TRÊS argumentos** — `pai.AddObject Classe, True, "Nome"`. Com dois, VBScript devolve
**erro 13 (type mismatch)** e nada é criado; e como o retorno de folha não é confiável, confirme com
`pai.Item("Nome")` + `IsObject()`.

**O que cada objeto de dados traz dentro:** cada `Terminal<N>` contém um `EstadoTerminal`
(`WaterDiscreteMeasurement`, `MeasurementType = *TerminalState`); dos 40 equipamentos **só a Comporta**
(`WaterSluiceGate`) nasce com `Measurements` → `EstadoComporta` (`*GateState`, caption "Estado da
Comporta") — o mesmo padrão dos legados (`WaterPump`→`EstadoBomba`, `Water*Valve`→`EstadoValvula`,
`WaterTank`→`NivelAgua`). 🟢 **Desde o 7.0.617 a Bomba Parafuso também nasce com `Measurements` → `EstadoBomba`**
(`*PumpState`), com `PumpState`/`StateColor` — são **dois** os tipos novos com medida própria, não um.

> 🎨 **Cor da Bomba Parafuso na Tela (a partir do 7.0.705).** O XControl `ScrewPump` da
> `WaterControls.lib` segue o `StateColor` do objeto de dados, com as cores de `PumpStateColors` da Configuração do
> Water, como `Pump` e `SubmersibleWellPump`, sem configurar nada. Vale também para a Tela gerada pelo
> `ImportToScreen`. **Até o 7.0.704** o desenho não muda de cor com o estado.
> ⚠️ A propriedade **`ObjectColor` do `ScrewPump`** ficou privada e **sem efeito**: numa aplicação existente, a cor
> fixa que alguém definiu ali deixa de aparecer depois de atualizar a biblioteca. Nas outras classes ela continua valendo.
> A Comporta (`SluiceGate`) tem `StateColor` no objeto de dados, mas o XControl dela **não** o usa.

Em **runtime** os objetos sobem e são endereçáveis pelo caminho (`Planta.Equip.Terminal3.EstadoTerminal`),
e o `ConfiguracaoWater.TopologyProcessor` roda com Planta de Tratamento (`Enabled=True`, `ScanTime=1000`).
Sem fonte de campo a medida fica com qualidade ruim e **escrita direta é read-only** (`Err=450`) — alimente
pela fonte/comando. 🔑 **A via que funciona, medida em 7.0.622:** a fonte (`<medida>.Scada`) se liga ao dado pela
propriedade **`Tag`** — uma string com o caminho do tag (ex.: `fonte.Tag = "OPC1.Grupo1.TagOPC2"`). 🔴 Com
`Links.CreateLink` em `Value` a fonte fica **offscan** (`Quality=28`) e a medida **nunca enche**; escrever na fonte
`Operator` por script também não move a medida. Um tag OPC DA serve bem de fonte (`IODrv.OPCDriver` → **`OPCGroup`** →
`OPCTag` com `AdviseType=0`; `OPCTag` **não** é filho do driver — lá dá `0x80004005`). 🔴🔴 **E nada disso funciona sem
a HK do Water na máquina**: com a licença de outro produto a medição fica vazia em **todos** os equipamentos, inclusive
nos legados e na DemoWater, sem erro nenhum. ⚠️ Enumerar `WaterMeasurementGroup` com `For Each` em runtime volta vazio; acesse a
medida **pelo caminho**.

## 🟢 Geração de Telas / sync de dados POR SCRIPT no Water (≥7.0.552; era GUI-only até 7.0.551)

A ferramenta **"Importador de Objetos para Telas"** (gera a 1ª versão das Telas de operação a partir do modelo, associando aos objetos de dados, usando as classes da `WaterControls.lib`; a `WaterDisplay.lib` não entra na importação) tem **caminho GUI** (*botão direito no objeto Configuração do Water → Modelo Hidráulico → Importar para Tela(s)*) **e, desde 7.0.552, equivalente por SCRIPT** (`cfg.SyncDataObjects` + `cfg.ImportToScreen` — ver abaixo).

🟢 **ATUALIZADO — desde o build 552 (≥7.0.552):** o `WaterConfig` passou a EXPOR por script **`SyncDataObjects`** e **`ImportToScreen`** (paridade PARCIAL com o `PowerConfig`). Validado empiricamente (Water **7.0.552**, 2026-06-30 — `ConfiguracaoWater` criado por script com modelo mínimo rede+poço+bomba+tanque):
> - ✅ **`cfg.SyncDataObjects(vbOnlyExisting, vbQuiet)`** — **VALIDADO criando os data objects (Water 7.0.552):** `SyncDataObjects(False, True)` → `Err 0` e gerou a rede `Sistema1` (`WaterDistributionNetwork`) **+ 5 data objects filhos** (`WaterTank`/`WaterPump`/`WaterSupplyWell`/2×`WaterPipe`), enumeráveis via `GetObject("Sistema1")`→`For Each` (a rede é top-level; os equipamentos são FILHOS dela). 🔴 **`vbOnlyExisting=FALSE` é a CHAVE p/ CRIAR** — `vbOnlyExisting=True` (o DEFAULT!) só ATUALIZA os data objects já existentes e **NÃO cria nenhum** (testado: `Err 0` mas **0/4** objetos). 🔴 **`vbQuiet=True` = `AutoCreate`** → cria **sem a janela modal "Criação do Contêiner — Projeto/Pasta destino"**; `vbQuiet=False` ou o **menu GUI** ("Sincronizar Objetos de Dados") abre essa janela e a automação fica esperando. **Headless = `cfg.SyncDataObjects False, True`.**
> - ✅ **`cfg.ImportToScreen(lTypes, vbOnlyExisting, vbQuiet, vbUseScreenProp)`** — **VALIDADO:** `ImportToScreen(15, False, True, True)` → **`Err 0`** (gera as Telas), rodando **DEPOIS** de `SyncDataObjects(False,True)` ter criado os data objects. `lTypes` bitmask (espelha PowerConfig): `0x1`=Redes, `0x2`=Plantas, `-1`=todas; **`vbOnlyExisting=FALSE`** p/ criar telas novas. 🔴 **SÓ no Studio/design-time** (no Viewer → `E3_E_NOT_ALLOWED`). 🔴 **E há um 2º gate: o `ConfiguracaoWater` tem de fazer PARTE DO DOMÍNIO CARREGADO** — fora do Domínio, Sync e Import devolvem `E3_E_NODOMAIN` = **`0x8004F01A`**. É o **gêmeo do mesmo comportamento no Power** (já documentado em [`elipse-power`](../elipse-power/SKILL.md)); pela GUI o estado nem é alcançável, porque nessa condição os itens do menu *Modelo Hidráulico* ficam desabilitados. ⚠️ **Rodar SEM os data objects (pular o Sync, ou Sync com `vbOnlyExisting=True`) FAZ o ImportToScreen falhar:** medido `0x8004F001` numa execução e **janela modal deixando o headless esperando** noutra. 🔴 **Correção (2026-09-01): `0x8004F001` NÃO é “classe ausente”** — é `E3_E_OPERATION_CANCELED`, tipicamente uma modal **auto-respondida _Cancelar_** sob `/SILENT`. **Classe AUSENTE devolve `E_FAIL` (`0x80004005`)**, igual à classe inválida. **ORDEM OBRIGATÓRIA: `SyncDataObjects(False,True)` → `SaveAll` → `ImportToScreen(-1,False,True,True)`.** Com `AddStdLibs=True` no `CreateDomain` as libs de display bastaram (NÃO precisou de `waterdisplay.lib` extra).
> - 🔴 **A CLASSE DE DISPLAY PRECISA TER OS PONTOS DE CONEXÃO (slots)** — antes de criar objeto, o importador valida cada classe de display e exige dela, **por tipo hidráulico**: as XProperties `SourceObject`+`Orientation` (base) e `ShowTerminals` (quem tem terminal de rede), **mais os slots `Terminal1..Terminal4`** — **2 terminais**: `WaterTank`, `WaterPump`, `SubmersibleWellPump`, **todas as válvulas**, `MeasuringPoint2T`, unidades UV/O3/desinfecção/filtro, floculadores, tanques de equalização/aeração, comportas/gradeamentos/transportadores, lagoas, `ScumBox`, `HeatExchanger`; **3**: `SedimentationTank`, `DewateringPress`, `DecanterCentrifuge`, `DissolvedAirFlotationUnit`, `GritRemovalUnit`, `SedimentationLagoon`, `SludgeThickener`, `AerobicDigester`; **4**: `SedimentationTankWithScumRemoval`, `AnaerobicReactor`, `AerobicReactor`, `AnaerobicDigester`; **1**: `MeasuringPoint1T`, `ConsumerCluster`, `ConsumerEquivalent`, `GasStorageTank`, `WasteContainer`, `DosingUnit`, `InfluentLine`, `EffluentLine`; **nenhum**: `Blower` e `MicrobubblePump`. `WaterNode` pede `ObjectColor`+`Terminal1`; `LinkNode`/`SupplyPoint`/`SupplyWell`, `ObjectColor`+`SourceObject`+`Terminal1`. 🔴 **O Water usa `ObjectColor`, NÃO o `ColorMode` do Power**, e vai até **`Terminal4`** (o Power para no 3). O slot é procurado pelo nome. 🔴 O Water tem implementação **PRÓPRIA**, duplicada do Power, **não** compartilhada — a nota da [`elipse-power`](../elipse-power/SKILL.md) **não** vale por tabela aqui.
> - 🔴 **Faltar terminal é erro CRÍTICO e, por script, SILENCIOSO.** A validação da classe falha, o método retorna **`E_FAIL` (`0x80004005`)** e a importação **nem começa**. Como **`Quiet` tem default `VARIANT_TRUE`**, a mensagem não é exibida: **o script recebe só o `0x80004005`, sem dizer QUAL terminal faltou** — e é **o mesmo `0x80004005` da classe AUSENTE**: por script, **ausente e inválida são indistinguíveis** pelo código de retorno. No Studio (`Quiet=False`) sai *“O ponto de conexão '%s' não foi encontrado”* e a classe inválida fica **em VERMELHO** (`RGB(255,0,0)`) em *Preferências de Importação para Telas → Bibliotecas*. Também são críticos `SourceObject`/`Orientation`/`ObjectColor`/`ShowNeighbor`; `NeighborName` e `ShowTerminals` só avisam.
> - 🟢 **DESDE O `7.0.614` os slots saem por script** — `def.Slots.AddSlot(Objeto, NomeOuÍndiceDoSlot, [Nome])` + `IsAnchorPoint`/`ConnectTo`. Logo **uma classe de display substituta com terminais passa a nascer 100% por script**, também no Water. ⚠️ **Escopo da medição:** a coleção é do **NÚCLEO** (DISPID 3110) e não do vertical, então vale igualmente aqui — mas **a verificação foi feita num install de `Elipse Power x64 7.0.618`** (291 checagens, 0 falhas) e **não foi repetida num install de Water**. O piso é **7.0.614** (com o undo do `ConnectTo`), não um build anterior. Detalhe: [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md).<br>🕰️ **Builds `< 7.0.614`** *(nota histórica)*: os slots eram GUI-only — ✅ medido no **Elipse Water 7.0.579**: `def.Slots` → **`438`**, inclusive sobre `WaterControls.Pump`/`.Tank`/`.Pipe` (libs padrão, que **têm** terminais de verdade). Nesses builds, duplique pela GUI uma classe da `WaterControls.lib` (já vem com os slots) e só então edite o resto por script.
> - ❌ **`cfg.SyncSchematicViews`** continua **AUSENTE no Water** (`Err 438`) — o 7.0.552 cobriu só `SyncDataObjects`+`ImportToScreen`; `SyncSchematicViews` segue Power-only.
> - **Builds < 7.0.552** (ex.: 550/551): os métodos davam `438` (gap de exposição, agora fechado). O Power já tinha os equivalentes no `PowerConfig`.

### 🔑 ≥ 7.0.639: `[out Count]`, recusa de `Types` e um retorno que diz a verdade

✅ **Medido no Elipse Water x64 7.0.644** (15/10/2026; 128 + 9 itens sem falha). As duas mudanças entraram no
**7.0.639**. Assinaturas:

| Método | Assinatura |
|---|---|
| `SyncDataObjects` | `SyncDataObjects([OnlyExisting=True], [Quiet=True], [out Count])` |
| `ImportToScreen` | `ImportToScreen([Types=-1], [OnlyExisting=True], [Quiet=True], [UseScreenProp=True], [out Count])` |

O **contrato do `Count` é o mesmo do Power** (bullet *"A contagem `Count`"* da [`elipse-power`](../elipse-power/SKILL.md)):
conta **processados** (idempotente, igual com `OnlyExisting` True/False), conta o **feito** e não o pedido, a variável
ocupada sai **I4**, `(n)` entre parênteses **não** é escrito, e o parcial **chega junto com o erro**. O que é do Water:

- **O que conta:** no Sync, **contêineres** (redes de distribuição + plantas de tratamento) — **uma rede SEM
  equipamento também conta**; equipamentos e tubulações não. No Import, **Telas**. Import **sem Sync prévio** (o
  autocreate interno do Import) conta só as Telas: os objetos de dados que o sincronismo interno cria **não somam**.
- **`Types` = máscara de 2 bits:** `1` Redes, `2` Plantas, `-1`/`3` todos. **Sem nenhum desses bits → `0x80070057`**,
  `Err.Description` *"O parâmetro Types fornecido não especifica nenhum tipo válido de objeto. Use -1 para todos os
  tipos, ou a soma dos tipos desejados."*, `Count=0`, **nenhum trabalho e nenhuma janela** (vale com `Quiet=False` e
  sem passar o `Count`). Medido com `0, 4, 8, 16, 1024, -4, &H80000000, &H7FFFFFFC`. 🔴 **No Water o `16` é recusado**
  (no Power é o bit do BESS). Bit desconhecido **junto** de um válido é ignorado (`5`→Redes, `6`→Plantas, `255`,
  `&H80000001`). A validação vem **antes** do modelo (`WaterConfig` sem `ModelFile` + `Types=0` → `E_INVALIDARG`).
  🔴 **Mudança de contrato:** até 7.0.638 `Types=0`/`4` devolviam **sucesso sem fazer nada** — script que testava
  "nada a importar" assim passa a receber erro.
- **Modelo sem redes nem plantas → SEM erro** (`Err=0`, `Count=0`), não mais `0x8004F001`. No modo silencioso o
  motivo vai para o log: `Mod WATERSYNC … Couldn't find water distribution networks or water treatment plants to
  synchronize in the hydraulic model file.` (com e sem `/silent`). Com `Quiet=False` abre a caixa informativa
  **"Itens Não Encontrados"** e, ao OK, `Err=0`.
- **Cancelar → `0x8004F001` "A operação foi cancelada."** (antes: **sucesso** com o sincronismo pela metade) — na
  janela de **seleção** (nada criado, `Count=0`), na caixa de **progresso** com `Quiet=True`, `Quiet=False` ou sob
  `/silent` (parcial = objetos criados), e na **fase de existentes** de uma seleção parcial (antes era ignorado).
  Para saber se o cancelamento pegou, olhe o trabalho feito: retorno `0` com o modelo **inteiro** sincronizado é
  sucesso verdadeiro; até o 7.0.638, `0` podia vir com o trabalho **pela metade**.
- 🔴 **O `ImportToScreen` passa por TRÊS fases, todas canceláveis:** `Sincronizando 'X'…` (sincronismo interno) →
  `Buscando equipamentos do objeto 'X'` → `Importando 'X'…`. Cancelar nas duas primeiras dá `0x8004F001` com
  `Count=0` e **nenhuma Tela**; só na terceira há parcial (Telas = `Count` ou `Count+1`).
- **Erros com mensagem no `Err.Description`** (antes chegavam como "erro de automação" sem texto):
  `0x800700B7` *"…já existe um arquivo com o nome que seria usado. Nada foi sobrescrito."* (`.prj` homônimo de um
  contêiner, `Quiet=True`; o `Count` traz os contêineres criados antes da falha), `0x8004F022` *"…havia conflitos a
  resolver."* (Tela não vazia, `Quiet=True`), `0x8004F001` *"A operação foi cancelada."*. Em runtime segue
  `0x8004F018` *"Esse método só é disponível no Water Studio."* com `Count` I4 = 0.
- **`E3_E_CONTINUE` segue valendo:** com *Preferências de Sincronização → "Criar pastas para nomes de contêineres com
  pontos"* ligada (check id 2623, a opção fica no Domínio) e um contêiner de nome inválido para caminho (ex.
  `Rede..X`), `Quiet=False` pergunta *"Deseja ignorar esse erro e continuar a sincronização?"*: **Yes** segue e
  conclui `Err=0` com os demais criados; **No** para com `E_INVALIDARG`; `Quiet=True` dá `E_INVALIDARG` sem
  perguntar. ⚠️ Esse `E_INVALIDARG` **não** está entre os códigos com mensagem: chega ao VBScript como o **erro 5**
  *"Invalid procedure call or argument"*. E a pergunta sai com botões **Yes/No em inglês** no produto PTB.
- 🔴 **Nome de grupo ou de pasta com `[ ] / \ : ?` nas Preferências (corrigido no 7.0.649).** Até o
  7.0.648 o nome era aceito cru: cada reimportação para Telas criava **outro grupo** (`_x_`, `_x_2`, `_x_3`…) e as
  Telas iam para pastas duplicadas (`P_x`, `P_x2`). Como o sincronismo do Water **cria** a pasta configurada, cada
  sincronismo com contêiner novo também criava **outra pasta**. Não há queda para projeto por contêiner como no
  Power. Desde o 7.0.649 o nome é **ajustado** como o E3 faz com nome de objeto (`[x]` → `_x_`) e a reimportação
  reaproveita o grupo e a pasta. Por script o valor já é gravado ajustado (`GroupName="[x]"` lê `_x_`); só o valor gravado **antes** do 7.0.649 continua lido cru e é ajustado no uso. ✅ Medido no Water 7.0.656. O Power tem o ajuste
  equivalente, ver [`elipse-power`](../elipse-power/SKILL.md). Por script, as preferências do Water ficam em
  `SyncOptions`/`ImportSettings` a partir do 7.0.648 (bullet abaixo).
- 🟢 **Preferências de Sincronização e de Importação para Telas POR SCRIPT: `cfg.SyncOptions` /
  `cfg.ImportSettings` (a partir do 7.0.648; equivalente ao do Power, ver [`elipse-power`](../elipse-power/SKILL.md)).**
  Ficam no próprio `WaterConfig`, por Domínio, e `SyncDataObjects`/`ImportToScreen` usam o que está guardado.
  ✅ Medido no Water 7.0.658 x64 PTB; em build anterior (ex.: 7.0.622) `cfg.ImportSettings` dá `438`.
  - **`SyncOptions`**: `CreateFoldersFromDots`, `AskOnNewContainer`, `ContainerLocation` (**0** = um projeto por
    contêiner, **1** = mesmo projeto/pasta para todos, **2** = por tipo, com 2 tipos: Rede e Planta),
    `ProjectForAll`/`FolderForAll`, o par por tipo e a coleção **`CustomData`** (63 classes, vazias). `WaterConfig`
    **novo**: `AskOnNewContainer=False`, `ContainerLocation=0`, `CreateFoldersFromDots=False`. Domínio **antigo**
    (ex.: gravado no 7.0.622): `AskOnNewContainer=True`, ou seja, continua perguntando. Um `WaterConfig` novo
    criado nesse Domínio nasce com `False`.
  - **`ImportSettings`**, padrões de um `WaterConfig` novo: `ResizeOption=2`, `SynchronizeDataObjects=True`,
    `UseGroup=True`, `ExistingObjects=3`, `BackgroundColor=0`, `FitToFrame=False`, `ScreenFolderOption=0`,
    `ViewFolderOption=1` e **`UseStandardClasses=True`**, mais as coleções `Classes` e `GenericItems`. Diferenças
    para o Power: não há `ClassLibrary`; `UseStandardClasses=False` faz `Classes` valer; e `ViewFolderOption`,
    `ViewProject` e `ViewFolder` gravam, mas não têm efeito (o Water não importa Views).
  - **Recusas `0x80070057` com mensagem PT-BR**, mantendo o valor anterior e sem disparar acoplamento:
    `ContainerLocation` 3/-1, `ResizeOption=3`, `ScreenFolderOption=2`, `ViewFolderOption=0`, `ExistingObjects` 4/-1,
    `ScreenPrefix=""`, `ScreenFolder="x..y"` e `GroupName` `""`/`"true"`. Tipo errado dá *Type mismatch*. Projeto
    inexistente é **aceito** na gravação e julgado no uso.
  - **Acoplamento (`UseGroup`/`ExistingObjects`/`ResizeOption`): vale a última atribuição.** As outras opções se
    ajustam a uma combinação que a janela aceitaria. Desligar o grupo leva `ExistingObjects` a 0, e
    `ResizeOption=2` sem grupo leva `ExistingObjects` a 1, o que **remove os objetos avulsos** na reimportação. A
    ordem importa: sem grupo, `ExistingObjects=0` e depois `ResizeOption=2` dá (2, 1); na ordem inversa dá (1, 0).
    Cada ajuste gera **uma linha** no log do módulo `WATERCONFIG`, e atribuição repetida não gera nenhuma.
  - **Coleções:** `Classes` e `CustomData` aceitam `Item` por nome (sem distinção de caixa) ou índice base **1**; o
    nome é o `Type` do `CAD.AddItem`. A composição é fixa (`Add`/`Remove` dão `438`), e `Restore` volta ao padrão.
    Em `Classes`, `ClassName=""` é recusado; em `CustomData`, vazio é aceito. `GenericItems`: `Add` repetido dá
    `0x800700B7`, vazio dá `0x80070057`, `Add " Gen1 "` grava `Gen1`, e o `For Each` sai em ordem alfabética.
  - **`CustomData("<Type>").ClassName = "<XObject>"`** cria `<contêiner>.<objeto>.CustomData.Values` daquela classe
    no sincronismo. Sem classe, ou com classe inexistente, não cria nada e não falha.
  - **Configuração que não serve cai para um projeto por contêiner, sem erro**, e com log. A preferência gravada
    **não muda**. No modo 2, a partir do 7.0.648 **cada tipo vale por si**: tipo sem projeto vai para um
    projeto por contêiner (sem log); projeto inexistente cai só naquele tipo, com log *"Invalid project or folder
    for a container type"*; e a pasta do tipo é criada se faltar, inclusive aninhada. Um `.prj` **fora do Domínio**
    também é inválido; um projeto do Domínio fora da pasta do Domínio vale.
  - `CreateFoldersFromDots=True` cria pastas pelos pontos do nome (`Zona.Rede1` → pasta `Zona`) e ignora
    `FolderForAll`. Com tipo sem projeto, não dá `E3_E_INVALIDFOLDER` (a partir do 7.0.648).
  - `AskOnNewContainer=True` com `Quiet=True` **não pergunta**. Com `Quiet=False`, a pergunta *Criação do
    Contêiner* abre com o configurado: *"para todos"* no modo 1 e *"deste tipo"* no modo 2. A resposta **não** é
    gravada na preferência.
  - **Só no Studio:** no E3Run e no Viewer as duas propriedades dão `0x8004F018` *"Esse método só é disponível no
    Water Studio."*. Depois de `CloseDomain` ou de apagar o `WaterConfig`, o handle antigo dá `0x80010108`. Os handles
    são uma visão viva (sem cópia), e cada `WaterConfig` do Domínio tem as suas.
  - **Pela janela (a partir do 7.0.645):** a aba **Geral** das Preferências de Importação para Telas tem o botão
    **Preferências de Sincronização...** (Alt+E), habilitado só com *Sincronizar o objeto de dados correspondente*. O
    que se confirma nele vale **mesmo cancelando** a janela de fora e, se aberto no meio de uma importação, já vale
    para ela. Script e janela leem e gravam o mesmo valor.
  - 🟢 **Classes resolvidas só entre ElipseX e nome qualificado `<Lib>.<Classe>` (a partir do 7.0.690; igual ao
    Power).** A importação para Telas e o sincronismo procuram a classe **só nas libs de ElipseX** e aceitam
    `<Lib>.<Classe>` (sem distinção de caixa; lib com ponto no nome entre colchetes: `[Lib.Ponto].[Classe]`). Vale para
    `ImportSettings.Classes`, `GenericItems` e `SyncOptions.CustomData`, pela janela e por script.
    - **Mapa padrão** = `WaterControls.<Classe>` (o `WaterShutoffValve` é `WaterControls.ShutoffValve`); um
      `WaterConfig` novo nasce assim, com `UseStandardClasses=True`. Na janela, a caixa virou "Usar classes padrão",
      e marcada mostra as linhas qualificadas com os botões desabilitados. `Classes.Restore` volta ao qualificado.
    - **Nome curto** ainda funciona: resolve na **1ª lib de ElipseX da ordem de carga**, nunca numa classe nativa nem
      num ActiveX. A WaterControls é achada pelo nome interno, mesmo com o `.lib` renomeado no disco.
    - **Classe inválida** (nativa, inexistente ou sem a WaterControls no Domínio em modo padrão): fica em vermelho nas
      Preferências e o `ImportToScreen` recusa com `0x80004005`, sem criar Tela. Classe de CustomData inexistente: a
      janela "Edição de CustomData" avisa que não achou a classe.
    - **Domínio antigo:** a config em modo padrão migra para `WaterControls.<Classe>` ao abrir; a custom segue com os
      nomes curtos. Um Domínio gravado no 7.0.690+ ainda abre e importa num build anterior (testado no 7.0.686).
    - 🕰️ **Até o 7.0.689** a busca é **só pelo nome**: um ActiveX registrado com a classe `Node` (TreeView da
      MSComctlLib), uma classe nativa (`DemoTag`) ou um XControl de outra lib carregada antes toma o lugar da classe
      da WaterControls, e a classe aparece em vermelho. Nesses builds, renomeie a sua classe para não colidir.
  - 🔑 **Conferir o local criado:** `obj.PathVolume` (caminho do `.prj`) + `obj.PathContainer` (pasta).
- **`Quiet=False` não é só "mostrar opções":** abre *Sincronização de Objetos de Dados* com **"Sincronizar todos"
  DESMARCADO e o OK desabilitado** até marcar algo (lista = `SysListView32` id **2612**; no Power é 2194), depois
  *Criação do Contêiner '<nome>'* e, no fim, *"Sincronização completada com sucesso!"* — o script fica parado até
  alguém responder. A escolha persiste em `HKCU\Software\Elipse Software\E3\Water\Synchronize\SyncAll`. Seleção
  parcial: o `Count` é a **união** das fases (3 redes + 1 planta existentes, Rede_4 nova, só Rede_2 marcada →
  `n=4` e Rede_4 **não** criada), como no Power.
- **Objeto de dados apagado não volta com somente-existentes** (`SyncDataObjects True, True`); o completo o recria.
  Nome mexido no E3 volta ao do modelo. Para apagar o objeto de dados de um contêiner por script:
  **`Application.DeleteFile "<contêiner>", "<contêiner>"`** (ele vive num PRJ homônimo; com 1 argumento dá `0x1C2`,
  e o objeto não tem `.Parent`).
- 🔴 **HK de OUTRO produto deixa o modelador em DEMO sem avisar no `/runscript`:** o Water roda o script (o Studio
  está licenciado), mas o modelo hidráulico aceita só **20 elementos** (vale sem a feature Water na licença ou em
  DEMO). Acima disso o `SaveAll` devolve **`0x8004F008` (`E3_E_DEMOMODE`)** e o `.etl` registra *"Cannot save
  Hydraulic Model with more than 20 elements in demo mode"*. A caixa *"…no máximo 20 elementos no modelo
  hidráulico quando em modo demo"* só aparece **fora do `/SILENT`**; em `/SILENT` não há caixa, só o erro.
  Pré-checagem: a feature Water na HK, ou a sonda 11 redes × 2 equipamentos + `SaveAll`.
- 🔴 **Sem a licença do Water, o RUNTIME não cria o PslEngine, também sem avisar.** Medido no Water x64 7.0.675
  com a HK do Power: o Domínio sobe e fica `Running!`, mas na ativação do `WaterConfig` o log tem
  `WATERSERVERHUBIMPL Model license unavailable! PslEngine disabled - success(00000000) S_OK`. Nenhum `PslEngine.exe`
  nasce, então nenhum estudo hidráulico roda (Processador Topológico, medidas calculadas), sem caixa nem erro de script.
  Parece defeito, mas é licença. Com `ModelFile` vazio a mensagem é outra: `Model file not specified - PslEngine not started!`.
- 🔑 **PslEngine que reinicia sozinho com evento 1000 (a partir do 7.0.670):** desde a PSL 2.10.0.22 uma exceção
  dentro de uma chamada COM ao PslEngine encerra o `PslEngine.exe` (o chamador recebe `0x800706BE`), em vez de ser
  absorvida (`0x80010105` com o processo vivo, nos builds anteriores). O E3Run o recria em ~1 s no Water e os estudos
  voltam. O código da exceção está no evento 1000 do Log de Aplicativos do Windows. Detalhe em
  [`elipse-power`](../elipse-power/SKILL.md) (mesmo PslEngine); validado no Water x64 7.0.675.
- 🔴 **Trocar a HK com o E3Server no ar:** o serviço só relê a chave quando reinicia, e o `Restart-Service E3Server`
  foi recusado ("cannot be stopped") nas trocas medidas (Water e Power 7.0.675). O que funciona:
  1. encerrar o processo `E3Server` (o Run/Studio abertos fecham junto) e dar `Start-Service E3Server`;
  2. o E3Admin da bandeja pergunta *"O E3 Server foi parado. Deseja fechar o E3 Admin?"* (caixa `E3 Admin`, Yes/No).
     Responda **No**: sem a bandeja, o próximo `E3Admin /Stop` (ou `/Start`) vira a bandeja e não termina (ver
     [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)). Por script: `WM_COMMAND` com `IDNO` (7) para a caixa.
  3. Confira no log da ativação seguinte que a mensagem de licença sumiu.
- Em build **anterior** ao 7.0.639 o `Count` não existe no Water (não remedido aqui; no Power passar o parâmetro a
  mais dava `0x1C2`) — script que precise rodar nos dois lados chama sem o `Count`.

**Implicação prática (≥7.0.552) — instalador Water 100% por script, VALIDADO end-to-end (7.0.552, headless `/runscript /SILENT`, tudo `Err 0`, SEM janela):**
```vb
Application.CreateDomain "C:\App\AppW.dom", True, False   ' AddStdLibs=True (traz WaterControls/WaterDisplay)
Application.CreatePRJ "AppW"
Set cfg = Application.CreateFile("AppW","Water.WaterConfig","ConfiguracaoWater","",False,False)
cfg.ModelFile = "AppW.wdb"
' ... cad.AddItem / cad.Connect montam o modelo hidráulico ...
cfg.SyncDataObjects False, True, n       ' False=CRIA os data objects ; True=sem janela ; n = conteineres (>= 7.0.639)
If Err.Number <> 0 Or n = 0 Then ...    ' a politica e do script: 0 com Err=0 = modelo sem redes/plantas
Application.SaveAll
cfg.ImportToScreen -1, False, True, True, n  ' gera as Telas (rodar DEPOIS do Sync) ; n = Telas
Application.SaveAll
' falta só: CreateFile "Panel.Viewer" + InitialScreen
```
✔ **Confirmado empiricamente SEM `/SILENT`** (sem máscara de modais): **0 janelas de diálogo** (`#32770`) durante todo o fluxo `Sync→Import` — o `vbQuiet=True` evita a janela **por DESIGN** (`AutoCreate`), NÃO é o `/SILENT` suprimindo. A janela "Criação do Contêiner — Projeto/Pasta destino" só aparece no caminho **GUI / `vbQuiet=False`**.

Antes (`< 7.0.552`) o sync/import eram 100% GUI (Path C híbrido — ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md)).

### 📦 Bibliotecas padrão do Water — de onde vêm, como entram no Domínio, quem usa

| Biblioteca | Conteúdo | Quem usa |
|---|---|---|
| `WaterControls.lib` | XControls dos equipamentos + `XWaterMenuCreator` (`~Utils`) | O `ImportToScreen`; o menu do símbolo abre o **Water Explorer** |
| `WaterDisplay.lib` | **`XWaterDisplay`** (XControl de exibir medida) + `XWaterMeasurementVerify` (XObject interno: **não** deve ser usado pela aplicação) | **Ninguém automaticamente** — o integrador insere o `XWaterDisplay` na Tela |

**Instalação.** Só o instalador **Full** traz as libs, em **`<pasta do produto>\Libraries\`**; o instalador
**Viewer não traz** (o Viewer recebe as libs do servidor pelo cache `%LOCALAPPDATA%\Temp\E3Cache`). A `WaterControls.lib` é
**traduzida por idioma** (PTB/ENU/ESN: só muda o texto de categorias e nomes amigáveis; o nome interno da lib é o
mesmo); a `WaterDisplay.lib` é uma só. As mesmas libs vão também para a pasta da Demo. O Studio acha a pasta pelo valor
`Libraries` de `HKLM\Software\Elipse Software\Directories` (sem ele, o caminho padrão da instalação).

**Entrada no Domínio = CÓPIA, não referência.** As duas libs são **copiadas** e adicionadas ao
Domínio por (medido no Water 7.0.699; igual ao Power):
- **`Application.CreateDomain(caminho, AddStdLibs:=True)`** → para a **pasta do Domínio**; sobrescreve sem perguntar
  uma cópia que já esteja lá;
- **assistente Novo Projeto → Aplicação padrão**, com Domínio novo ou no Domínio ativo (não copia com *Não usar
  Domínio*, *Biblioteca* nem *Aplicação em branco*) → para a **pasta da APLICAÇÃO**. Como a pasta padrão é uma
  subpasta (`<Domínio>\Projeto1`), o Domínio fica com as libs **em dobro**. Se já houver cópia na pasta, abre **uma
  caixa por lib** (título = nome do arquivo) perguntando se substitui *"pela versão padrão atual"*; **Não** mantém
  a cópia, **Sim** sobrescreve.

🔴 **Com a mesma lib mais de uma vez no Domínio, vale SÓ a primeira adicionada** (em geral a da pasta do Domínio);
as outras são ignoradas **sem aviso** (medido no 7.0.699: nada falha no `OpenDomain`, no `ImportToScreen` nem no
`AddObject`).

🔴 Uma cópia **somente leitura** já presente (ex.: vinda de um controle de versão) **não é substituída** pelo
`CreateDomain`: ele volta OK, sem caixa e sem erro, e essa cópia (mesmo inválida) **entra no Domínio**. Zere os
atributos antes. Lib ausente na instalação ou cópia que falha: por script só vai para o log
(`STUDIO … standard library source '…' not found` / `could not copy standard library`), pela GUI abre caixa; se já houver cópia na pasta, ela é
usada. O `WaterConfig` e o CAD **não** inserem libs.

🔴 **Atualizar o produto NÃO atualiza a aplicação.** O Domínio fica com a cópia do dia em que foi criado. XControl
novo ou corrigido num build novo só chega a uma aplicação existente se a lib for recopiada **sobre a cópia que o
Domínio carrega primeiro** (cópia manual de `Libraries\`, Studio fechado). Responder **Sim** no assistente de uma
aplicação nova **não** resolve: grava uma cópia extra na pasta da aplicação, que é ignorada. Pelo mesmo motivo,
**não edite a `WaterControls.lib`**: a personalização se perde na substituição. O jeito recomendado pelo tutorial do
produto é uma **lib própria** com um XControl que **contém** o padrão (com o `SourceObject` repassado e os
`Terminal1..N` recriados); essa lib depende da `WaterControls.lib` no Domínio.

**`XWaterDisplay` — mostrar o valor de uma medida na Tela.** O `ImportToScreen` **não** cria displays (põe só os
símbolos, no grupo `_Modelo` da Tela). Para mostrar uma medida: `XWaterDisplay` na Tela, ao lado do equipamento —
pela GUI *Inserir → XWaterDisplay*; por script `tela.AddObject("waterdisplay.XWaterDisplay", False, "Disp1")` (o
prefixo da lib não diferencia maiúsculas) — com **`Measurement`** = caminho da **medida analógica** em texto (ex.:
`"Rede1.Tanque1.Measurements.NivelAgua"`). XProperties (7.0.699): `Measurement` (tipo `XWaterMeasurementVerify`,
o TIPO da propriedade: `Caption`, `UnitAcronym`, `Unit`, `Value`, `ActiveSource` e uma entrada por fonte),
`Format` (`"0.00"`), `BorderStyle` (0), `BorderColor` (65535) e `MeasurementSource` (Integer). Valores de
`MeasurementSource`: **0 = ActiveSource** (segue a fonte ativa; padrão), 1 Scada, 2 Operator,
3 CCLink, 4 Billing, 5 Calculated, 6 DataBase, 100 TopologyProcessor, 106 ExternalReader; valor inválido **não** é
recusado. Em runtime o clique no display abre o menu dessas fontes; com fonte Operator, também *Entrada manual de
valores*. 🔴 O Water **não tem** `AddDefaultMeasurements` (`0x1B6`): as medidas padrão (ex.: `NivelAgua` do
tanque) nascem com o `SyncDataObjects`.

### 🎨 `WaterControls.lib` — categorias, nomes amigáveis e ícones (7.0.565)

Os XControls que o importador instancia vivem na **`WaterControls.lib`** (vem com `AddStdLibs:=True`). Desde o
**7.0.565** estão **categorizados, nomeados e iconizados** (irmão do mesmo trabalho no Power). Sem isso o
menu Inserir estourava a tela: a Planta de Tratamento trouxe **40 objetos novos**.

✅ **Os 40 XControls desses objetos existem na lib desde o "update 13" da `WaterControls.lib`** (um por tipo de
equipamento, isto é, os 42 tipos da Planta de Tratamento menos o contêiner e o
agrupador). **Verificado no Elipse Water x64 7.0.612:** 40/40 resolvem por
`GetElipseX("WaterControls.<Classe>")` após `RegisterLibraries`; 40/40 com `Category`, `FriendlyName` em PTB e
**ícone próprio** (nenhuma sem ícone); 40/40 instanciáveis numa Tela por `AddObject` e persistidas, cada uma
renderizando o símbolo e os pontos de conexão; e `SyncDataObjects` + `ImportToScreen` geram **40/40**. Com as
libs padrão o Domínio enxerga **65** definições de XControl no total.

19 categorias (ordem do menu): **Aeração** (AerationTank, MicrobubblePump, Blower) · **Bombas** (Pump,
SubmersibleWellPump, ScrewPump) · **Conexões** (Pipe, SupplyPoint, Connector, Node, LinkNode, EffluentLine,
InfluentLine) · **Consumidores** (ConsumerCluster, ConsumerEquivalent) · **Contêineres** (DistributionNetwork,
WaterTreatmentPlant) · **Decantação e Flotação** (3) · **Desinfecção** (DisinfectionUnit, O3…, UV…) · **Filtros**
(AeratedFilter, FilterUnit) · **Floculadores** (Hidráulico, Mecânico) · **Lagoas** (5) · **Monitoramento**
(MeasuringPoint1T/2T) · **Outros** (GenericItem, DosingUnit, HeatExchanger) · **Reatores e Digestores** (4) ·
**Reservatórios e Tanques** (Tank, SupplyWell, GasStorageTank) · **Resíduos Sólidos** (WasteContainer,
ConveyorBelt) · **Tratamento de Lodo** (4) · **Tratamento Preliminar** (5) · **Válvulas e Comportas** (8) ·
**`~Utils`** (XWaterMenuCreator, por último).

- **Nenhum XControl fica sem categoria**: os dois contêineres foram para *Contêineres* e o `XWaterMenuCreator` para
  `~Utils` — alinhando com a `PowerControls`.
- Os ícones **reaproveitam os do modelador hidráulico** (identidade visual objeto-do-CAD ↔ XControl da lib); só o do
  **`LinkNode`** ("Nó Externo") foi criado do zero. `Connector`=**Conexão** e `Node`=**Nó**, conforme os Tips da
  toolbar do WaterCAD.
- 🔴 **Dois nomes da tabela original estavam errados** e foram corrigidos na verificação:
  **`FlowControlValve` = Válvula Reguladora de Vazão** (não "de Controle de Vazão") e
  **`PressureReducingValve` = Válvula Redutora de Pressão** (não "Reguladora de Pressão"). Use estes.
  ⚠️ Divergência **aceita** (não é defeito): o nome/`FriendlyName` do `FlowControlValve` remete a "controle"
  enquanto o Tip do modelador remete a "regulação".
- As categorias "Estação/Grupo de Água" e "Estação/Grupo de Tratamento" **não existem** na lib (sem objetos
  correspondentes), embora apareçam na categorização dos objetos de dados.
- 🔑 **As 40 classes novas já vêm com os slots `Terminal1..4` na ordem que o importador exige** (ver o
  gate *"a classe de display precisa ter os pontos de conexão"*, acima). A ordem **não nasceu certa**: os
  *Updates 12/13* da lib inverteram a **posição dos terminais 3 e 4** em `AerobicReactor`,
  `AnaerobicDigester`, `AnaerobicReactor` e `SedimentationTankScumRemoval`, e inverteram o **símbolo** de
  `EffluentLine`, `FacultativeLagoon`, `ScumBox`, `ScrewPump` e `ConveyorBelt`. Importa para quem for
  **substituir** uma classe de display: duplique da `WaterControls.lib` a classe do **mesmo tipo hidráulico** —
  senão os slots saem trocados e o importador rejeita (ou pior, importa com os terminais cruzados).
- Ler/validar por script: `GetElipseX("WaterControls.<Classe>")` → `.Category`/`.FriendlyName`/`.IconPath`
  (exige `RegisterLibraries` — ver [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)).

> ⚠️ **Estagiamento — NÃO adianta F9 num modelo só-no-WaterCAD:** depois de criar os itens por script, eles existem APENAS dentro do modelo hidráulico (WaterCAD). Ainda **não há** objetos de dados (Tags), **não há** Tela e **nenhum Viewer** — então rodar o aplicativo (F9) sobe vazio, não há o que validar. A inspeção do modelo é **em design-time**: abra o `ConfiguracaoWater` → aba **Modelador Hidráulico** e veja itens/ligações/terminais ali. **F9 só faz sentido DEPOIS** da cadeia completa: *Sincronizar Objetos de Dados* → *Importar para Tela(s)* (GUI) → configurar um `Viewer` com `InitialScreen`.

## design-time vs runtime
O modelo/`WaterConfig` é **configuração armazenada no projeto** → editável/scriptável em **design-time** (Studio/CustomConfig), análogo ao `PowerCAD` (o CAD do Power também é exposto em design-time). Isto é DIFERENTE de `[?Server]` (runtime-only — ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md)). ✅ **Confirmado empiricamente:** `WaterCAD.AddItem`/`Connect` rodam em CustomConfig de design-time (modelo de distribuição + planta de tratamento montados e ligados 100% por script, inspecionados na aba Modelador Hidráulico).
