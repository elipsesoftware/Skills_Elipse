---
name: elipse-power
description: >
  Elipse Power - energia (SUPERSET do E3; 1 produto/maquina). **ORDEM ao construir app: 1)
  drivers e tags; 2) modelo eletrico no CAD; 3) `SyncDataObjects` + `AddDefaultMeasurements` +
  `ImportToScreen`; 4) `fonte.Tag` das medidas.** CAD legivel: Vertex no conector. Import + Power Explorer SEMPRE, mesmo
  com spec de popups: NAO pergunte, NAO redesenhe; valor na Tela = XPowerDisplay. PowerConfig/CAD so design-time;
  `cfg.ModelFile=".edb"` ANTES de `cfg.CAD`; `CAD.AddItem` usa Type SEM prefixo ("Breaker");
  conectores via `Connect`. 🔴 `fonte.Tag` e PROPRIEDADE-LINK (azul no Studio): atribua o texto;
  a ASSOCIACAO `Links.CreateLink "Value"` passa no build e fica Quality 8. Calculated aceita
  EXPRESSAO; discreta exige `MeasurementType`. Intertravamento: unidades em OU, 1 grupo por
  equipamento; condicao composta = medida analogica Calculated. VoltageColors.Item base 1.
  Triggers: criar app Power, subestacao, IEC 61850, fonte Scada, Power Explorer,
  intertravamento, Calculated, VoltageColors, Self-Healing, Medidas Padrao.
---

# Elipse Power — vertical de energia/elétrico

> 🔴🔴 **Nunca invente nada: sempre confira e use as skills de criação de aplicações e, se ainda assim houver
> dúvida, aí sim pergunte. O guia são as skills.**
>
> Antes de escrever um nome de objeto, propriedade, método ou valor, confira na skill. Antes de perguntar ao
> usuário, procure a resposta nas skills (hub → produto → especializada): o que elas já decidem não se pergunta.

> **Companion:** [`elipse-water`](../elipse-water/SKILL.md) (vertical irmão, MESMA arquitetura de objeto de configuração). Fundação E3: [`elipse-project-installer`](../elipse-project-installer/SKILL.md), [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md), [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md).
>
> ✅ **Validada via Manual de Scripts do Power.** Documentação oficial do Power: Manual de Scripts, Manual do Usuário, Manual de Load Shedding e tutoriais (Self-Healing / Gateway / HMI). Mesma arquitetura do [`elipse-water`](../elipse-water/SKILL.md) (PowerConfig ↔ WaterConfig).

## ⚠️ Os 3 produtos
Instaladores **mutuamente exclusivos** (1 por máquina): E3 / Water / Power. **Power é SUPERSET do E3** (carrega tudo do E3, abre Domínio do E3). **Decida o produto antes de criar app por script** — `Power.*` só existe num install Power. Ver [`elipse-water`](../elipse-water/SKILL.md) "LEIA PRIMEIRO".

## 🔵 FLUXO DEFAULT ao criar um app Power por script (a ORDEM NATURAL)

> Quando pedirem **"criar um app Power"**, siga esta ordem. A geração de Telas e o sincronismo de dados **fazem
> parte do fluxo por padrão**; não são opcionais.
>
> 1. **Drivers de comunicação primeiro** (se o pedido tiver equipamento de campo: IEC 61850, DNP3, IEC 104,
>    Modbus…). Crie e configure o driver e os tags dele ([`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)). Assim, quando
>    as medidas nascerem no passo 3, os caminhos dos tags já existem para ligar.
> 2. **Modelo elétrico no CAD** — `CreateDomain(…, AddStdLibs:=True)` → `CreatePRJ` → `CreateFile
>    "Power.PowerConfig"` → **`cfg.ModelFile = ".edb"` (ANTES de tocar em `cfg.CAD`)** → `cfg.CAD.AddItem` /
>    `Connect` (subestações, barras, disjuntores, seccionadoras, trafos, alimentadores), **com layout legível**:
>    contêineres espaçados no System, equipamentos em coluna, ligações em ângulo reto (vértice no conector) e
>    canvas ajustado. Ver "🧭 Layout LEGÍVEL no CAD".
> 3. **Importar dados e Telas** — `cfg.SyncDataObjects` → **`AddDefaultMeasurements`** nos data objects →
>    `Application.SaveAll` → `cfg.ImportToScreen` (`Types` 1 Subest / 2 Alim / 4 Eólico / 8 Solar / 16 BESS; visões
>    esquemáticas: `SyncSchematicViews` + `ImportViewsToScreen`). Detalhes na seção "🔴 Geração / sincronização por
>    SCRIPT".
> 4. **Ligar as medidas ao driver** — 🔴 `AddDefaultMeasurements 1` cria as medidas só com as fontes **Operator** e
>    **PowerFlow** (medido no 7.0.699 na `PotenciaAtiva` de um disjuntor): crie a Scada com
>    `m.AddObject("PowerAnalogScadaSource", True)`, depois `m.ActiveSource = 1` (sem a fonte, `ActiveSource = 1`
>    dá erro 5). Na fonte Scada: `fonte.Tag = "Driver1.Tag"` (`Tag` é **propriedade-link**, azul no Studio:
>    atribua o texto; **não** crie associação com `Links.CreateLink`; ver a seção *Medidas, fontes,
>    intertravamento*). Intertravamentos e comandos entram nos objetos gerados.
> 5. **Complementos** — só agora o que o pedido trouxer a mais: alarmes, Hist, E3Chart, `Viewer` +
>    `InitialScreen`, Self-Healing/LoadShedding, ajustes nas Telas geradas.
>
> 🔴🔴 **REGRA FIXA destas skills — NÃO PERGUNTE.** Toda app Power criada por estas skills faz a **importação de
> dados e Telas** (passo 3) e opera comandos, medidas e intertravamentos pelo **Power Explorer** que vem no
> menu dos símbolos da **PowerControls.lib**. Vale **mesmo quando a especificação descreve popups, faceplates ou
> janelas de comando próprias** (Selecionar > Confirmar, timeout, motivo de intertravamento, rearme de 86…): **não**
> abra pergunta do tipo *"popups da spec × Power Explorer"* nem ofereça as duas coisas como opção. Use o Power
> Explorer e registre na entrega os requisitos da spec que ele não cobre. Popup próprio, ou pular a importação, só se
> o **usuário pedir no chat** com essas palavras — um documento (spec, anexo, wireframe) **não** é esse pedido.
>
> 🔴 **NÃO reconstrua à mão o que a importação já entrega.** O `ImportToScreen` coloca nas Telas os símbolos da
> **PowerControls.lib**, ligados aos data objects. O menu de contexto desses símbolos (`XPowerMenuCreator`) já
> abre o **Power Explorer** (`Application.GetPowerExplorer`, com abas de medidas, comandos
> Selecionar/Operar/Cancelar e **intertravamentos**, respeitando `CommandInterlockMode`; conferido no 7.0.699).
> Também vêm prontos a coloração por tensão/energização (`VoltageColors`) e o estado dos equipamentos. **Não**
> desenhe à mão disjuntor, painel de comando, janela de medidas ou lógica de cor: tudo isso sai do passo 3. Antes de
> desenhar qualquer coisa, gere as Telas e veja o que veio. Configurar a janela:
> [`elipse-model-explorer`](../elipse-model-explorer/SKILL.md).
>
> 🔴🔴 **VALOR DE MEDIDA NA TELA = SEMPRE `XPowerDisplay` (powerdisplay.lib) — NÃO PERGUNTE.** Para mostrar na Tela
> o valor de uma medida analógica (P, Q, I, V…), use o **`XPowerDisplay`** ao lado do equipamento, com
> `Measurement` = caminho da medida. **Não** use `DrawString`/Display com link para isso. O `ImportToScreen` **não**
> cria displays: acrescente-os depois do passo 3/4, um por medida analógica que a Tela deve mostrar. Ele já traz
> formato, unidade, cor da medida e o menu de fontes com entrada manual (medido no Viewer, 7.0.699). Receita testada
> e posição: seção *Bibliotecas padrão do Power* → `XPowerDisplay`.
>
> **Por que essa ordem:** o passo 3 gera a espinha dorsal do app (data objects + Telas) a partir do modelo.
> Objetos feitos à mão antes disso trabalham sem essa base, e o import pode duplicá-los ou reorganizá-los. O
> driver vem antes do CAD porque é ele que dá os caminhos que as fontes Scada vão usar. **A ordem é o padrão, não
> uma regra rígida:** se o usuário pedir outra ordem no chat, atenda. A importação e o Power Explorer seguem a regra
> fixa acima. Mesmo racional no [`elipse-water`](../elipse-water/SKILL.md).

## O objeto `PowerConfig` (análogo do WaterConfig)
Membros do `IPowerConfig`:

| Membro | Papel |
|--------|-------|
| `ModelFile` / `ModelDriver` / `ModelDriver64` | modelo elétrico (EDB) + driver de simulação 32/64-bit |
| `AnalogTypes` / `DiscreteTypes` / `CommandTypes` | catálogos de tipos |
| `ProtectionTypes` | tipos de proteção (específico Power) |
| `MeasurementColors` / `SwitchGearColors` / `VoltageColors` | cores por estado (**ECO_COLOR** = BGR Elipse) |
| `CAD` → `IPowerCADDisp` | **modelador elétrico** |
| `OnCommand(CommandUnit, CommandAction, ActorID)` / `OnCommandEx(CommandInfo)` | eventos (`DPowerConfigEvents`) |

**Métodos do objeto Configuração** (mesma família do `WaterConfig`, confirmada via AppBrowser 2026-06-18 — `IExtItem` + `Save`):

| Método | Papel |
|--------|-------|
| `Save` | **persiste o modelo (EDB) em disco.** Chamar `cfg.Save` (ou `Application.GetObject(":ConfiguracaoPower").Save`) **antes de trocar `ModelFile`** evita o prompt "salvar/descartar o modelo" do Studio e grava o `.edb`. |
| `Activate` / `Deactivate` | ativa/desativa (reflete em `IsObjectActive`) |
| `AddObject` / `DeleteObject` / `GetChildObject` / `Item` | gestão de filhos |
| `RunEvent` / `RunProcedure` / `Context` | dispara evento/procedimento; contexto |

> Demais propriedades comuns (EcoFile file-level): `Application`, `Parent`, `Name`, `DocString`, `Count`, `IsObjectActive`, `IsAlarmArea`, `ObjectEvents`, `Links`, `PathName`/`PathContainer`/`PathVolume`.

> 🔴 **Editar os catálogos de tipos por SCRIPT exige a Configuração DESATIVADA.** As coleções `AnalogTypes` / `DiscreteTypes` / `CommandTypes` / `ProtectionTypes` (e as sub-coleções `Semantics`/`Conversions`) são editáveis por script **só com o objeto INATIVO**. Com a config ativa (`IsObjectActive=True`, ex.: runtime após F9), qualquer `Add*`/`Delete*` retorna **`E3_E_OBJECT_ACTIVE`** (a ativação carrega os tipos e bloqueia a edição; `Deactivate` libera). São `[nonbrowsable]` na typelib (não editáveis pela UI) — a via é **script com a config inativa**.
> - **Em design-time (Studio, antes do F9) a config está inativa → editar tipos FUNCIONA** (caminho normal por `CustomConfig`/`/runscript`). Em runtime: `Deactivate()` → editar → `Activate()`.
> - **Métodos de edição (assinaturas da typelib):**
>   - `ProtectionTypes.AddProtection(Name, Acronym, Caption, Order)` · `DeleteProtection(Index)`
>   - `AnalogTypes.AddType(Name, Phase, Caption, Unit, Order, EuLow, EuHigh)` · `DeleteType(Index)`
>   - `DiscreteTypes.AddType(Name, Caption, ElectricalPhase, SortOrder, [Semantics], [Captions])` · `DeleteType(Index)`
>   - `CommandTypes.AddType(Name, Function, Caption, ElectricalPhase, SortOrder)` · `DeleteType(Index)`
>   - sub-coleções: `…Semantics.AddSemantic(Name, Caption)` · `…Conversions.AddConversion(Name)` (+ `Delete*`/`Item`/`Count`/`_NewEnum`).

## 🔴 Geração / sincronização por SCRIPT — o conjunto COMPLETO é do Power
Métodos do `PowerConfig` (**todos disponíveis**). 🔴 **NÃO é mais "Power tem, Water não":** desde **7.0.552** o `WaterConfig` tem `SyncDataObjects` e `ImportToScreen` — o que segue medido como **ausente no Water é o `SyncSchematicViews`** (`Err 438`); do `ImportViewsToScreen` não há medição no Water. 🟢 **O `[out Count]` e a recusa de `Types` chegaram ao Water no 7.0.639** (medido no Water 7.0.644) com o **mesmo contrato** — mas a máscara do Water tem só 2 bits (`1` Redes, `2` Plantas), então lá o `Types=16` é **recusado**. Diferenças em [`elipse-water`](../elipse-water/SKILL.md) (que também traz o requisito de **pontos de conexão** da classe de display, com faixas de `Terminal1..4` e `ObjectColor` no lugar do `ColorMode`).

| Método | Assinatura |
|--------|-----------------|
| `SyncDataObjects` | `SyncDataObjects([OnlyExisting=True], [Quiet=True], [out Count])` |
| `ImportToScreen` | `ImportToScreen([Types=-1], [OnlyExisting=True], [Quiet=True], [UseScreenProp=True], [out Count])` |
| `ImportViewsToScreen` | `ImportViewsToScreen([OnlyExisting=True], [Quiet=True], [UseScreenProp=False], [out Count])` |

> 🔑 O `[out Count]` dos três métodos existe **desde 7.0.594**. ✅ Em build
> **anterior** (medido no 7.0.551) passar o `Count` dá **`0x1C2`** (erro 450, número de argumentos errado)
> e a chamada **não roda** — script que precise rodar nos dois lados chama sem o `Count` quando der 450. É sempre o
> **último** parâmetro: `cfg.SyncDataObjects False, True, n` · `cfg.ImportToScreen -1, False, True, True, n` ·
> `cfg.ImportViewsToScreen False, True, False, n`. Contrato completo no bullet *"A contagem `Count`"* abaixo.
| `SyncSchematicViews` | `SyncSchematicViews([Quiet=True])` |

- 🔑 **`SyncSchematicViews` — comportamento medido (≥ 7.0.611).** ✅ Medido em Elipse Power x64
  **7.0.622** PTB:
  - **Mostra barra de progresso com Cancelar mesmo com `Quiet=True`.** O `Quiet` cala a janela de *opções*, não a
    de progresso.
  - **Cancelado**, retorna **`0x8004F001`** com `Err.Description` **preenchida** (*"A sincronização de
    Visualizações Esquemáticas foi cancelada pelo usuário."*) e **não deixa alteração parcial**: a view fica igual
    ao estado anterior. ⚠️ É o contrário do `AddDefaultMeasurements`, onde o mesmo HRESULT vem com
    descrição **vazia** e o modelo fica com a inserção pela metade.
  - É **idempotente**: dois sincronismos seguidos dão o mesmo resultado.
  - Só age sobre view que **já existe**. Com o modelo sem views, não há o que sincronizar.
  - As Visualizações Esquemáticas **são enumeráveis por script**: são filhas de `cfg.CAD.System` com
    `TypeName = "IEDBSCHEMATICVIEW"`, e cada elemento virtual (`IEDBVIRTUAL*`) tem `X`/`Y`. A ponta de um conector
    (`cad.Item(jumper.Terminal1).Parent`) só se lê com licença específica; sem ela, o erro `0x8004F002` é esperado. Ver
    "Ler as conexões do modelo".
  - **Várias chamadas seguidas no mesmo Studio:** a partir do **7.0.718**, pode encadear sincronismos sem pausa (medido com
    20, x64 e x86). Até o 7.0.717, salve o modelo antes de encadear *Organizar Diagrama*, *Gerar* e *Sincronizar*.
  - `cad.DeleteItem(<id da view>)` apaga a view, e **só `cfg.Save` grava o `.edb`**. Matar o processo descarta a
    mudança, e *Salvar Tudo* (WM_COMMAND 9807) não gravou o modelo.

- **`Types`** (bitmask de `ImportToScreen`): `1`=Subestações, `2`=Alimentadores, `4`=Parques Eólicos, `8`=Parques Solares, `16`=Plantas BESS (somável; `-1`=tudo). 🔴 **O bit `16` NÃO é "Visões Esquemáticas"** — `ImportToScreen` **não cria Telas de Views**; elas vão por `ImportViewsToScreen`/`SyncSchematicViews` (sem `Types`).
  ⚠️ **A máscara mudou no 7.0.604:** até ali só `&1/&2/&4/&8` eram tratados e a máscara era `0x0F`; desde então ela é **31** e o `Types=16` é **aceito**. ✅ Medido no **Power 7.0.626 x64**: `Types=16` num modelo sem nada correspondente dá `Err=0` e `Count=0` (zero legítimo, não recusa), e `-1` = `31`. Plantas BESS com os equipamentos próprios importam a partir do **7.0.686** (ver *Planta BESS nos data objects*).
  🔴 **Desde 7.0.594 `Types` sem NENHUM bit conhecido é RECUSADO**: **`0x80070057`** (`E_INVALIDARG`), `Err.Description` = *"O parâmetro Types fornecido não especifica nenhum tipo válido de objeto. Use -1 para todos os tipos, ou a soma dos tipos desejados."*, `Count=0`, **nenhuma janela** (vale também com `Quiet=False`) e **nenhum trabalho**. ✅ Medido no 7.0.626 com `0`, `32`, `64`, `-32`, `&H80000000`, `&H7FFFFFE0` e `1024`; uma SE sem Tela **não** ganhou Tela em nenhuma recusa e ganhou no controle positivo logo depois. Um bit desconhecido **junto** de um válido é ignorado (`33` vale como `1`). A validação vem **antes** de olhar o modelo: `Types=0` num `PowerConfig` sem `ModelFile` já dá `E_INVALIDARG`. Antes do 7.0.594, `Types=0` devolvia sucesso sem fazer nada (não remedido em build antigo).
- **`OnlyExisting`**: `True` (o **default**) só sincroniza/atualiza os data objects **já existentes** e NÃO cria nada. 🔴 **Para CRIAR os data objects + Telas de uma app NOVA use `OnlyExisting=FALSE`** (validado empiricamente no Water 7.0.552 — mesma assinatura/arquitetura; e a própria semântica "só existentes" do Power confirma que `False` é o que materializa).
- **`Quiet=False`** abre a janela GUI p/ escolher opções; **`Quiet=True` roda com uma configuração default, sem a janela — obrigatório p/ headless** (medido no Water: 0 janelas modais).
  🔴 **`Quiet=True` NÃO é `AutoCreate`** — quem liga a **criação** é o **`OnlyExisting=False`**, tanto no `ImportToScreen` quanto no `SyncDataObjects`. O `Quiet` só decide se a configuração default é **pré-montada** para não precisar perguntar. **Com `Quiet=True` + `OnlyExisting=True` (o default) nada é criado.** ⚠️ E a janela, no Power, chama-se **“Criação do objeto ‘…’”**, grupo *Projeto/Pasta destino* — “Criação do Contêiner” é o rótulo do **Water**.
- 🔑 **A contagem `Count` (último parâmetro, `[out, optional]`, ≥ 7.0.594) vale como asserção.**
  ✅ Medido no **Power 7.0.626 x64 PTB**; contrato igual nos três métodos:
  - **O que conta:** contêineres (EcoFiles) **processados**, deduplicados por POWERID. **Filhos não entram**
    (barra, disjuntores, Baia, Segmento dentro de LT); o Segmento **solto** conta porque ganha a sua **própria**
    LT sintética, que é um contêiner — por isso dois Segmentos soltos dão **5** (3 SE + 2 LT), não 4.
    No `ImportToScreen`/`ImportViewsToScreen`, `n` = Telas processadas; a LT não vai para Tela e as Views **não**
    contam no sync nem no `ImportToScreen`.
  - **Conta os processados, não só os que mudaram:** é **idempotente** e dá o **mesmo número** com
    `OnlyExisting` True ou False (também medido no 7.0.614: `n=8` nos dois modos num modelo de teste).
  - **Conta o que foi FEITO, não o que foi pedido:** com somente-existentes, SE nova no modelo sem objeto de
    dados/Tela **não** entra (9, não 11); elemento removido do modelo sai da conta mesmo que o objeto de dados
    sobre.
  - **Zero legítimo:** modelo vazio dá `Err=0` e `Count=0` nos três. Com a recusa de `Types` (bullet acima), o
    zero com `Err=0` significa só *"não havia o que fazer"*.
  - **Cancelado ou com falha, o parcial CHEGA:** cancelar a barra de progresso dá **`0x8004F001`** com
    *"A operação foi cancelada."* e `Count` = o que foi efetivamente feito (objetos de dados / Telas criados;
    na importação a Tela da vez pode nascer sem ser contada). A chamada seguinte **recomeça do zero**. O mesmo
    vale para erro (ex.: sem modelo, o `Count` volta o zero semeado). Por isso é parâmetro e não `retval`: com
    `n = cfg.Sync(...)` o VBScript levanta o erro antes da atribuição e o parcial se perderia. ⚠️ Numa exceção
    interna inesperada fica valendo o zero inicial.
  - 🔴 **A lista é percorrida em ordem ALFABÉTICA de nome** (`SE_1`, `SE_10`, `SE_100`, `SE_101`…): cancelar
    quando a barra está em `SE_101` dá `Count=5`, e está **certo**. Compare o parcial com o que foi criado, não
    com a posição "numérica".
  - **Forma do parâmetro:** variável já ocupada (String, Double, Null, Empty, Objeto, Array, Boolean) sai sempre
    **`VarType 3`** (I4); literal no lugar da variável não dá erro; **`(n)` entre parênteses NÃO é escrito**
    (passagem por valor do VBScript, não defeito). Chamadas antigas, sem `Count` ou sem nenhum argumento,
    continuam valendo.
  - **`Quiet=False` com seleção parcial: o `Count` é a UNIÃO das fases, não a seleção.** Com "Sincronizar todos"
    desmarcado, roda antes uma fase de **existentes** sobre o modelo inteiro e depois a
    principal sobre a seleção, no mesmo conjunto. ✅ Medido no **Power 7.0.627 x64** (SE_1..3 + AL já
    sincronizados, SE_4 nova no modelo, **só SE_2** marcada): `Err=0`, **`n=4`**, e a SE_4 **não** é criada — a
    seleção restringe o que se **cria**, não o que se **conta**. Controle com "todos" marcado: `n=5` e SE_4 criada.
    ⚠️ **`Quiet=False` não é só "mostrar opções":** abre o diálogo *Sincronização de Objetos de Dados*, uma
    *Criação do Objeto '<nome>'* (projeto/pasta destino) para cada objeto novo e, no fim, a caixa
    **"Sincronização completada com sucesso!"** — o script **fica parado** até alguém dar OK. E a escolha do
    diálogo é **persistida** em `HKCU\Software\Elipse Software\E3\Power\Synchronize\SyncAll` (a próxima chamada
    abre com o último estado). Para dirigir o diálogo só por
    mensagem: `BM_CLICK` no check id 2221; na lista id 2194, `VK_HOME` + `WM_CHAR '+'` expande a categoria,
    `VK_DOWN` até a linha e `WM_CHAR ' '` marca; o **OK só habilita com um item marcado**.
  - 🔴 **`ImportViewsToScreen` com `OnlyExisting=True`: crie antes as Telas de TODAS as Views** (vale desde o
    6.6): se **alguma** View não tem Tela a chamada devolve **`0x80004005`** —
    a View sem Tela faz o laço devolver `E_FAIL` em vez de pular, como faz o `ImportToScreen`. O parcial
    chega junto com o erro; View sem Tela no **início** da lista → `n=0` e nenhuma View existente processada; a
    chamada default, sem argumentos, também falha (sondado no 7.0.626).
    Para criar as Telas das Views: `OnlyExisting=False`.
- 🟢 **Desde 7.0.594 o sincronismo cobre o `LineSegment` solto no System**. Um
  Segmento de Linha que está **direto sob o System**, sem `TransmissionLine` em volta, passa a produzir uma
  `PowerTransmissionLine` **de mesmo nome contendo** o `PowerLineSegment` (com `Terminal1`/`Terminal2`). Antes, o
  caminho **com criação** simplesmente **não listava** `T_LINESEGMENT` e o segmento era **ignorado em silêncio** —
  sem erro, sem aviso, só um objeto de dados a menos. A correção uniu as listas de tipos dos dois caminhos numa
  só, então **"com criação" e "só existentes" passaram a enxergar o mesmo conjunto** (era uma regressão).
  ✅ Validado **9/9** no **Power 7.0.614 x64 PTB**: a LT sintética é **idempotente** (2ª passada
  não duplica — ela não existe no modelo e não tem POWERID próprio; é reencontrada porque recebe
  o POWERID do **segmento**), e a lista unificada fecha os **6 tipos** do System (Subestação, Alimentador,
  Linha de Transmissão, Parque Eólico, Usina Fotovoltaica e o Segmento solto), 8/8 nos dois modos.
  ⚠️ **Dois comportamentos que NÃO são defeito, ambos com controle natural:** o `PowerLineSegment` criado tem os
  dois terminais mas **não** `Measurements` — e o `LineSegment2` **nativo**, dentro de uma LT, também não; e o
  `ImportToScreen` **não gera Tela** para Linha de Transmissão — nem para a sintética nem para a nativa
  (Subestação e Alimentador geram). O que vale é a **simetria** entre sintética e nativa, não a existência da Tela.
- 🔴 **O 7.0.559 fechou UM modal — NÃO tornou o `Quiet=True` totalmente headless** (ver a ressalva no fim deste bullet). Antes dele, se o modelo usasse uma
  classe cujo **XControl não atende aos requisitos mínimos**, a janela de erro/aviso de importação abria como
  modal **mesmo com `Quiet=True`** → o `/runscript` ficava parado esperando alguém fechar a caixa.
  A correção fez essa janela respeitar o `Quiet`, como a de classes faltando já fazia.
  **Os retornos NÃO mudaram:** erro **crítico** → `E_FAIL` (`0x80004005`, aborta o import) · **aviso** → `Err=0`
  (prossegue). Ou seja, **em headless `0x80004005` do `ImportToScreen` costuma ser classe inválida ou faltando**,
  não falha de I/O — o `ValidateClasses` bloqueou (props exigidas: `SourceObject`/`Orientation`/`ColorMode`/
  `ShowTerminals` + pontos de conexão). Em modo interativo as janelas **continuam** aparecendo (é o esperado).
  🔴 **Mas, até o 7.0.593, sobrava pelo menos UM modal sem gate de `Quiet`:** a caixa *"Tela Não Vazia"* (botões Excluir/Renomear/Cancelar), que aparece quando a **Tela de destino já tem objetos**, a opção configurada é *Avisar* (o default) e não se escolheu criar dentro do Grupo. Nesses builds, **reimportar sobre uma Tela já populada NÃO é headless** — sem `/SILENT` o Studio fica parado esperando a caixa; com `/SILENT` o auto-Cancelar aborta. ✅ **Corrigido no 7.0.594:** com `Quiet=True` a chamada devolve **`0x8004F022`** (*"…havia conflitos a resolver."*) sem abrir janela, com ou sem `/SILENT`; com `Quiet=False` a caixa continua aparecendo. Em qualquer build, **`ImportToScreen` não é idempotente** nessa configuração (sem operador, a reimportação é recusada ou abortada): para reimportar, mantenha *criar objetos dentro do Grupo* MARCADO ou troque a opção para *Remover*/*Renomear*. Até o 7.0.647 isso era **GUI-only** (checkpoint de operador); **desde o 7.0.648 é por script**: `cfg.ImportSettings.ExistingObjects` / `UseGroup` (ver o bullet *"Preferências … POR SCRIPT"* abaixo).
  🟢 **DESDE O `7.0.614` uma classe de display substituta nasce 100% POR SCRIPT, terminais
  inclusive** — `def.Slots.AddSlot(Objeto, NomeOuÍndiceDoSlot, [Nome])` + `IsAnchorPoint`/`ConnectTo` criam os
  pontos de conexão, fechando o último requisito do `ValidateClasses` que faltava. ✅ **Verificado em
  `Elipse Power x64 7.0.618`**: o teste de aceitação é exatamente esta validação — montar por script
  `XcDisjuntor` (`Terminal1`/`2`) e `XcTrafo3` (`Terminal1`/`2`/`3`) + as 4 XProperties e conferir que **não**
  ficam em vermelho em *Preferências de Importação para Telas > Bibliotecas*. **PASS**. ⚠️ O piso é o
  **`7.0.614`** por causa da correção do undo do `ConnectTo`, não o primeiro build com `def.Slots`.
  🕰️ **Builds `< 7.0.614`** *(nota histórica — ainda se dá suporte a eles)*: os slots eram o **ÚNICO** requisito
  não-scriptável — ✅ teste em **7.0.579**, a definição expunha `def.Properties` mas **não** os slots
  (`def.Slots`/`def.ConnectionPoints` e 7 outros nomes → `438`). Nesses builds os terminais têm de ser herdados
  **duplicando pela GUI** um XControl que já os tenha; classes **sem** terminal sempre foram scriptáveis.
  Detalhe e escopo da medição: [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) → callout "PONTOS DE CONEXÃO
  (slots) POR SCRIPT".
- 🔴 **`Quiet=True` ≠ `/SILENT`.** Se a `.lib` das classes de display estiver **ausente**, a carga dos arquivos
  abre caixas de **carga de biblioteca** por um caminho que não é o do importador. Desde o **7.0.550** a caixa
  **"Erro Carregando a Biblioteca"** é suprimida em `/SILENT`. A irmã **"O objeto não pôde ser carregado
  corretamente porque algumas classes de objetos não puderam ser encontradas…"** também não aparece mais em `/SILENT`
  a partir do **7.0.701** (medido sem caixa no 7.0.702); até o 7.0.700 ela esperava operador mesmo em `/SILENT`.
  🔴 **Sem caixa não quer dizer que deu certo:** os objetos entram com classe substituta e o aviso fica só no log
  (`… not found; dummy class created`). Garanta que `PowerControls.lib`/`Powerdisplay.lib` existam antes de
  automatizar.
  🔴 **E vale o inverso: há caixas CEGAS ao `Quiet`, que só o `/SILENT` cobre.** Elas aparecem no Studio sempre que não está em modo silencioso — são as caixas de I/O do `.edb` (carga e fechamento do modelo), e o caminho silencioso passa por elas, porque o EDB é carregado sob demanda. **Regra de bolso: `Quiet` cobre o sincronismo/importação; `/SILENT` cobre o EDB e as caixas de carga de biblioteca (acima) — headless de verdade quer os dois.**
  🔴 **O que o `/SILENT` responde importa: ele NUNCA diz “Sim”.** A resposta automática escolhe pela preferência **Cancelar › Não › Abortar** (honrando um `MB_DEFBUTTON2/3/4` explícito, quando a caixa define um). Consequência prática: uma caixa alcançada sob `/SILENT` **não fica esperando — aborta**, tipicamente com **`0x8004F001` (`E3_E_OPERATION_CANCELED`)** e possivelmente com trabalho pela metade. Logo, **trate `0x8004F001` como “faltou uma decisão”, não como “o usuário cancelou”**.
  🟢 **Mas desde 7.0.592 o Sync/Import silencioso NÃO ALCANÇA mais essas caixas — e `0x8004F001` deixou de ser o código do conflito**. Com `Quiet=True`, `SyncDataObjects`/`ImportToScreen` **retornam** um código em vez de abrir a caixa:

  | Condição | Código | Mensagem (PT-BR, chega ao script) |
  |---|---|---|
  | PRJ homônimo **fora** do Domínio (caixa *"Arquivo Existente"*) | **`0x800700B7`** (`E_ALREADY_EXISTS`) | "…já existe um arquivo com o nome que seria usado. **Nada foi sobrescrito**." |
  | Sem projeto/pasta onde criar (caixa de escolha de projeto) | **`0x8004FA08`** (`E3_E_INVALIDFOLDER`) | "…não há um projeto ou pasta válido para criar os objetos." |

  🔴 **O silêncio passou a vir do parâmetro `Quiet`, não do `/SILENT`:** o **mesmo** `0x800700B7` sai com e sem o switch. **Antes** da correção, sob `/SILENT` a caixa era auto-cancelada e o sync abortava com `0x8004F001` **com trabalho pela metade** (0 data objects) — se você tem código que trata `0x8004F001` como "conflito de arquivo", ele está lendo o sintoma da versão antiga. O `E3_E_OPERATION_CANCELED` foi descartado de propósito (afirmaria uma desistência do usuário que não houve), assim como o auto-sobrescrever (destrutivo justamente no modo em que ninguém está olhando) — mesmo critério adotado no Water. ✅ O reuso *in-domain* continua vivo: 2º sync com o PRJ **dentro** do Domínio = `Err=0`, sem janela. Medido no **7.0.610** (Power x64 PTB).
  ⚠️ **Isto é do Power; o Water teve uma correção própria.** No Water, a caixa de arquivo existente do sincronismo e a de Tela não vazia passaram a respeitar o `Quiet` a partir do 7.0.591 (`Quiet=True` → `0x800700B7` e `0x8004F022`, respectivamente) — ver [`elipse-water`](../elipse-water/SKILL.md). As correções em volta desses gates (cancelar a janela de progresso devolvia sucesso; modelo vazio devolvia `0x8004F001`; sem log no modo silencioso; erros sem mensagem para o script) faltaram no Water até o 7.0.638: a partir do **7.0.639** o Water se comporta como o Power nesses pontos (cancelar = `0x8004F001` *"A operação foi cancelada."*; modelo vazio = `Err=0` com o motivo no log). Fora isso, não presuma que o restante desta seção vale igual no Water sem medir.
- 🔴 **O `PowerConfig` tem de fazer parte do Domínio aberto.** Chamar `SyncDataObjects`/`ImportToScreen` num
  `PowerConfig` de fora do Domínio dá `0x8004F01A`.
- 🔴 **`SyncDataObjects` é SÓ do Studio — em runtime ele RECUSA, não trabalha.** Fora do Studio a chamada volta
  **`0x8004F018`** (`E3_E_NOT_ALLOWED`) com a mensagem *"Esse método só é disponível no Power Studio."*, nas duas
  formas de chamada, e o **`Count` volta 0** (a recusa acontece **depois** de o `Count` ser zerado).
  ✅ Medido no **Power 7.0.614 x64 PTB**, pelo **par design-time × runtime**: em design-time o controle
  positivo dá `Err=0`/`count=2`; em runtime (`E3Admin /Start`, chamada de dentro de um
  `InternalTag.OnStartRunning`) sai a recusa acima — com a **guarda** de que o `GetObject("ConfiguracaoPower")`
  devolve um `PowerConfig` **vivo** em runtime, para que "o objeto nem existe fora do Studio" não passe por
  "gate funcionando". **Consequência prática: o fluxo canônico do Power (CAD → `SyncDataObjects` →
  `ImportToScreen`) é design-time POR CONTRATO**, não por convenção — `/runscript` sobre o Studio ou
  `CustomConfig`, nunca do Viewer/E3Run.
- 🟢 **Preferências de Sincronização e de Importação para Telas POR SCRIPT — `cfg.SyncOptions` /
  `cfg.ImportSettings` (≥ 7.0.648).** O `PowerConfig` passou a **guardar** as Preferências de
  Sincronização (antes eram uma pergunta no meio da operação), e `SyncDataObjects`, `ImportToScreen` e
  `ImportViewsToScreen` usam o que está guardado. Acabou a dependência de "o script herda o último ajuste do
  diálogo". ✅ Medido no **Power 7.0.656 x64**:
  - **`SyncOptions`** (`PowerSyncOptions`): `AskOnNewContainer`, `ContainerLocation` (**0** = um projeto por
    contêiner, **1** = mesmo projeto/pasta para todos, **2** = por tipo), `ProjectForAll`/`FolderForAll` e um par
    projeto/pasta por tipo (Subestação, Alimentador, Linha de Transmissão, Eólica, Fotovoltaica e BESS, ex.:
    `SubstationProject`, `BessPlantProject`). `PowerConfig` **novo**: `AskOnNewContainer=False`,
    `ContainerLocation=0`. Domínio **antigo**: `AskOnNewContainer=True` (continua perguntando).
  - **`ImportSettings`** (`PowerImportSettings`), padrões de um `PowerConfig` novo: `ScreenPrefix="Tela_"`,
    `GroupName="_Modelo"`, `UseGroup=True`, `ExistingObjects=3`, `ResizeOption=0`, `ClassLibrary=2`,
    `ScreenFolderOption=0`, `ViewFolderOption=1`, `BackgroundColor=0`, `FitToFrame=False`, `BlinkTransfer=False`,
    `SynchronizeDataObjects=True`, `IncludeGenericItems=True`, mais as coleções `Classes` e `GenericItems`.
  - **Recusas `0x80070057` com mensagem PT-BR** e valor anterior mantido: `ContainerLocation=5`, `ClassLibrary=1`
    (a biblioteca antiga só se **mantém**), `ScreenPrefix=""`, `ScreenFolder="x..y"`, `GroupName=""`. Projeto que
    ainda não existe é **aceito** na gravação; a validade é julgada no uso.
  - 🔑 **Escala do unifilar importado:**
    - **fator** = largura da Tela (himetric) ÷ largura do **canvas** do contêiner (`CanvasRight − CanvasLeft`).
      Se a altura não couber, o fator passa a ser altura da Tela ÷ altura do canvas. A posição na Tela é
      `(X − CanvasLeft) × fator` e `(Y − CanvasTop) × fator`.
    - **caixa** de cada equipamento: altura = `1,725 × Size × fator` e largura ≈ `1,76 ×` altura. A barra tem
      largura `Size × fator`. A caixa é bem maior que o símbolo, porque inclui o rótulo.
    - Consequência: **quem manda é o canvas**. Canvas folgado demais deixa o desenho pequeno num canto; canvas na
      medida do conteúdo (ver "🧭 Layout LEGÍVEL no CAD") enche a Tela. Para encher sem distorcer, deixe a
      **proporção do canvas igual à do quadro** onde a Tela abre **e crie a Tela com essa proporção ANTES do
      import** (ver `ResizeOption`).
  - **`ResizeOption`** (`PowerResizeOption`): **0** = mantém o tamanho da Tela e encaixa o modelo nela (padrão);
    **1** = só aumenta a Tela; **2** = aumenta ou diminui a Tela. Com 1 e 2 a Tela passa a
    `canvas × 2000 ÷ maior Size` dos equipamentos, o que mantém os símbolos no tamanho original da biblioteca. Por
    script: `cfg.ImportSettings.ResizeOption = 2` antes do `ImportToScreen` (medido: `Err=0`, padrão 0).
    🔴 **A Tela redimensionada MANTÉM A PROPORÇÃO QUE JÁ TINHA:** ela cresce ou encolhe até caber o tamanho
    calculado, sem mudar a razão largura/altura. Medido no Power x86 7.0.699, canvas 480 × 200 (2,4:1), `Size` 20:
    Tela criada com 1920 × 800 px antes do import → **48000 × 20000 (2,4:1)**; Tela criada sem tamanho (nasce
    **20000 × 15000**, 4:3) → **48000 × 36000 (4:3)**, com sobra embaixo; `se.Screen` apontando para Tela
    inexistente → o import cria a Tela e ela também sai **4:3**. **Crie a Tela por script com a proporção do quadro
    ANTES do `ImportToScreen`.**
    - O símbolo tem **sempre o mesmo tamanho na Tela** (instância 6070 × 3450 HM, área interna 2000 × 2000): o
      `Size` do CAD só muda a escala da Tela. Medido: mesmo canvas com `Size` 40 → Tela **24000 × 10000** (metade),
      ou seja, cada símbolo ocupa o dobro da Tela.
  - **Acoplamento — vale a última atribuição:** `UseGroup=True` → `ExistingObjects=3`; `ExistingObjects=1` →
    `UseGroup=False`; `ExistingObjects=2` com `ResizeOption=2` → `ResizeOption=1`.
  - **`ExistingObjects` na reimportação:** **3** refaz o grupo e mantém o avulso; **2** não remove nada e os
    importados entram fora do grupo; **1** deixa só os importados; **0** (avisar) com `Quiet` → **`0x8004F022`**,
    `Count=0`, Tela intacta.
  - **Configuração que não serve cai para um projeto por contêiner, sem erro** (`Err=0`) e com log no `.etl`:
    *"Invalid project or folder for all containers (…): configuration changed to one project per container"*. No
    modo 2, a partir do 7.0.648, **cada tipo vale por si**: só o tipo sem projeto válido vira projeto por contêiner. A preferência
    guardada **não muda**.
  - `AskOnNewContainer=True` com `Quiet=True` **não pergunta**. Com `OnlyExisting=True` o `ImportToScreen` não cria
    Tela, mas **cria o objeto de dados que falta** no local configurado.
  - **Só no Studio:** em runtime as duas propriedades dão **`0x8004F018`**. Depois de `CloseDomain`, um objeto
    antigo responde `0x80010108`; reaberto o Domínio, tudo volta como gravado.
  - 🔑 **Oráculo do local criado:** `obj.PathVolume` (caminho do `.prj`) + `obj.PathContainer` (pasta).
  - 🔴 **Nomes com `[ ] / \ : ?` em `GroupName`, `ScreenPrefix` e nas pastas (corrigido a partir do 7.0.649).**
    Até o 7.0.648 eram aceitos crus: cada reimportação com `ExistingObjects=3` criava **outro grupo** (`_x_`,
    `_x_2`, `_x_3`…), a pasta de Telas `[P:x]` duplicava (`P_x`, `P_x2`) e `FolderForAll` com esses caracteres
    caía para um projeto por contêiner. Desde o 7.0.649 o nome é **ajustado** como o E3 faz com nome de objeto
    (`[x]` → `_x_`, `a/b` → `a_b`), no setter, na janela e no uso; numa **pasta**, colchetes continuam sendo a
    sintaxe de delimitar nome (`[a]` é a pasta `a`). Preferências gravadas antes com nome cru são ajustadas no
    uso (log *"Invalid characters in the group/folder name"*), e três importações deixam **um** grupo. Nomes
    reservados e nível vazio continuam recusados. Grupos excedentes já criados precisam ser apagados à mão.
    Water: [`elipse-water`](../elipse-water/SKILL.md).
- 🟢 **Mapeamento classe→XControl por script (≥ 7.0.648):** `cfg.ImportSettings.Classes` (base **1**,
  `Count=37`): `Classes.Item("Breaker").ClassName = "Switch"` grava; vazio é recusado (*"Este tipo precisa ter
  uma classe associada…"*); `Restore` volta ao padrão; tipo inexistente → `0x80070057`. `GenericItems.Add "<tipo>"`
  (repetido → `0x800700B7`) e `Remove`. ✅ Medido no 7.0.656. 🕰️ **Até o 7.0.647** esse mapa era
  GUI-only (*Importar para Tela(s)* → **Preferências…** → aba **Bibliotecas**), e a GUI só **seleciona** classes
  existentes.
- 🔴 **De qual biblioteca vem a classe do mapa (a partir do 7.0.686; mudança incompatível).** A classe configurada
  é resolvida **só nas libs de ElipseX carregadas** — nunca em ActiveX, classe nativa ou classe de dados — e pode
  ser qualificada como **`<Lib>.<Classe>`**:
  - **Modo padrão** (`ClassLibrary=2`, *Usar classes padrão da biblioteca PowerControls.lib*): procura **só na
    `PowerControls`**, e o `<Lib>` é o **nome interno** da biblioteca, não o nome do arquivo (uma cópia gravada como
    `minhacontrols.lib` continua valendo). Num Domínio sem a PowerControls, com uma lib própria que tenha `Breaker`, a
    importação **falha** com `Couldn't find the following XControl classes: 'PowerControls.Breaker'` no log — use o
    modo custom para apontar a lib própria.
  - **Modo custom** (`ClassLibrary=0`): a janela de Preferências (abas **Bibliotecas** e **Itens Genéricos**) grava a
    escolha como `<Lib>.<Classe>`; por script `Classes("Breaker").ClassName` aceita o nome qualificado ou solto (o
    solto resolve na 1ª lib de ElipseX na ordem de carga), sem diferenciar maiúsculas. Lib ou classe com ponto no nome
    vai **entre colchetes** (`[Minha.Lib].[Dis.juntor]`); sem colchetes cada ponto separa e a importação recusa com
    `0x80004005`, sem tocar a Tela.
  - Os tipos virtuais das Views (Nó de Fronteira, Subestação virtual) seguem o mapa, e o `VirtualTieNode` pode ser
    customizado à parte.
  - **Espessura da conexão nos objetos virtuais (a partir do 7.0.689; medido no Power x64 7.0.691).** Na importação
    de Views para Telas, a Subestação Virtual e o Nó Externo Virtual recebem a espessura (`BorderWidth`) da conexão em
    **qualquer lado** do conector, e a reimportação (só existentes) reaplica a espessura sobre um valor alterado.
    🕰️ **Até o 7.0.688**, ajuste o `BorderWidth` do objeto na Tela depois de importar: a Subestação Virtual ligada
    pelo **lado 2** fica com a espessura padrão do XControl e, com uma biblioteca própria cujo Disjuntor também tem
    `BorderWidth`, o Disjuntor/Religador do outro lado pode receber a espessura quando a Subestação Virtual está no
    lado 1.
  - O mapa por **tipo** de Item Genérico (`ImportSettings.GenericItems`) vale **nos dois modos** (com classes padrão,
    o item tipado vem da classe desse mapa, sem prefixo forçado) e tem **precedência** sobre
    `Classes("GenericItem")`. Terminais (Barramento, Caixa de Junção) viram `Node` e seguem a classe do Node.
    Medido no Power 7.0.680.
  - **Migração ao abrir Domínio antigo:** modo padrão vira `PowerControls.<Classe>` nos 37 tipos; custom com nomes
    soltos fica como está; mapa sem `VirtualTieNode` (anterior ao 5.1.133) e o padrão antigo com LinkNode = `Node`
    passam para custom com prefixo `PowerControls.`. Um Domínio gravado no 7.0.686 ainda abre e importa num build
    anterior (conferido no 7.0.640).
  - 🕰️ **Até o 7.0.663** a busca era **só pelo nome**: uma classe de outro tipo com o mesmo nome tomava o lugar do
    XControl. Com a PowerControls padrão isso acontecia em **qualquer instalação** com as classes de dados do BESS e
    do CC sem prefixo (`BatteryBank`, `HvacUnit` e, até o 7.0.659, `Converter`...): as classes
    apareciam em vermelho nas Preferências ("Classe Não Adequada") e o `ImportToScreen` dava `0x80004005`. Também um
    ActiveX registrado com classe `Node` (TreeView da MSComctlLib) tomava o lugar do `Node` da PowerControls. Nesses
    builds, evite classes com nomes que colidam com ActiveX ou classes de dados. A resolução só em libs de ElipseX
    vale a partir do 7.0.664; a gravação de `<Lib>.<Classe>` pela janela, a partir do 7.0.686.
  - **Water:** a janela de escolha é compartilhada. Até o 7.0.689 a escolha no Water grava só o nome curto e a busca
    é só pelo nome (nesses builds, renomeie a classe se ela colidir com um ActiveX ou com outra lib); a partir do
    7.0.690 o Water também resolve só entre ElipseX e usa `WaterControls.<Classe>` — ver
    [`elipse-water`](../elipse-water/SKILL.md).
- Uso típico: projetos **Self-Healing**. Roda em **CustomConfig (design-time)**.

```vb
' Em CustomConfig (Case A inline), design-time:
Dim cfg : Set cfg = Application.GetObject("...PowerConfig...")   ' caminho exato a confirmar
' >= 7.0.648: onde criar os conteineres, sem depender do ultimo ajuste do dialogo
cfg.SyncOptions.ContainerLocation = 1           ' 1 = mesmo projeto/pasta para todos
cfg.SyncOptions.ProjectForAll = "PrjAll.prj"
cfg.SyncDataObjects False, True                ' False=CRIA os data objects (True só atualiza existentes); True=silencioso
cfg.ImportToScreen 1+2, False, True, True      ' importa Subestações+Alimentadores p/ Telas (False=cria)
cfg.SyncSchematicViews True                     ' sincroniza Visualizações Esquemáticas

' >= 7.0.594: conferir quanto foi feito, inclusive se cancelou/falhou no meio
Dim n
On Error Resume Next
cfg.SyncDataObjects False, True, n
If Err.Number <> 0 Then
  ' 0x8004F001 = cancelado; n diz ate onde chegou
ElseIf n = 0 Then
  ' nada a fazer (modelo vazio) -- a politica e do script: abortar, avisar ou seguir
End If
On Error GoTo 0
```

> 🔴 **Das três linhas acima, só a última é exclusiva do Power.** As duas primeiras o Water tem desde 7.0.552; o `SyncSchematicViews` é que foi medido **ausente** lá (`Err 438`) — ver [`elipse-water`](../elipse-water/SKILL.md).

### 📦 Bibliotecas padrão do Power — de onde vêm, como entram no Domínio, quem usa

| Biblioteca | Conteúdo | Quem usa |
|---|---|---|
| `PowerControls.lib` | XControls dos equipamentos + `XPowerMenuCreator` (`~Utils`) | O `ImportToScreen`; o menu do símbolo abre o **Power Explorer** |
| `powerdisplay.lib` | **`XPowerDisplay`** (XControl de exibir medida) + `XPowerMeasurementVerify` (XObject interno: **não** deve ser usado pela aplicação) | **Ninguém automaticamente** — o integrador insere o `XPowerDisplay` na Tela |

**Instalação.** Só o instalador **Full** traz as libs, em **`<pasta do produto>\Libraries\`**; o instalador
**Viewer não traz** (o Viewer recebe as libs do servidor pelo cache `%LOCALAPPDATA%\Temp\E3Cache`). A `PowerControls.lib` é
**traduzida por idioma** (PTB/ENU/ESN: só muda o texto de categorias e nomes amigáveis; o nome interno da lib é o
mesmo); a `powerdisplay.lib` é uma só. As mesmas libs vão também para a pasta da Demo. O Studio acha a pasta pelo valor
`Libraries` de `HKLM\Software\Elipse Software\Directories` (sem ele, o caminho padrão da instalação).

**Entrada no Domínio = CÓPIA, não referência.** As duas libs (`PowerControls.lib` e `Powerdisplay.lib`) são
**copiadas** e adicionadas ao Domínio por:
- **`Application.CreateDomain(caminho, AddStdLibs:=True)`** → para a **pasta do Domínio**; sobrescreve sem perguntar
  uma cópia que já esteja lá;
- **assistente Novo Projeto → Aplicação padrão**, com Domínio novo ou no Domínio ativo (não copia com *Não usar
  Domínio*, *Biblioteca* nem *Aplicação em branco*) → para a **pasta da APLICAÇÃO**. Como a pasta padrão é uma
  subpasta (`<Domínio>\Projeto1`), o Domínio fica com **duas** `PowerControls.lib` e **duas** `Powerdisplay.lib`.
  Se já houver cópia na pasta, abre **uma caixa por lib** (título = nome do arquivo) perguntando se substitui
  *"pela versão padrão atual"*; **Não** mantém a cópia, **Sim** sobrescreve.

🔴 **Com a mesma lib mais de uma vez no Domínio, vale SÓ a primeira adicionada** (em geral a da pasta do Domínio);
as outras são ignoradas **sem aviso** (medido no 7.0.699: nada falha no `OpenDomain`, no `ImportToScreen` nem no
`AddObject`).

🔴 Uma cópia **somente leitura** já presente (ex.: vinda de um controle de versão) **não é substituída** pelo
`CreateDomain`: ele volta OK, sem caixa e sem erro, e essa cópia (mesmo inválida) **entra no Domínio**. Zere os
atributos antes. Lib ausente na instalação ou cópia que falha: por script só vai para o log (`STUDIO … standard library
source '…' not found` / `could not copy standard library`), pela GUI abre caixa; se já houver cópia na pasta, ela é
usada. O `PowerConfig` e o CAD **não** inserem libs.

🔴 **Atualizar o produto NÃO atualiza a aplicação.** O Domínio fica com a cópia do dia em que foi criado. XControl
novo ou corrigido num build novo só chega a uma aplicação existente se a lib for recopiada **sobre a cópia que o
Domínio carrega primeiro** (cópia manual de `Libraries\`, Studio fechado). Responder **Sim** no assistente de uma
aplicação nova **não** resolve: grava uma cópia extra na pasta da aplicação, que é ignorada. Pelo mesmo motivo, **não
edite a `PowerControls.lib`**: a personalização se perde na substituição. O jeito recomendado pelo tutorial do produto
é uma **lib própria** com um XControl que **contém** o padrão (ex.: `BreakerCustom` com um `Breaker` dentro,
`SourceObject` repassado e `Terminal1..N` recriados); essa lib depende da `PowerControls.lib` no Domínio.

**`XPowerDisplay` — mostrar o valor de uma medida na Tela.** O `ImportToScreen` **não** cria displays (ele põe só os
símbolos, no grupo `_Modelo` da Tela). Para mostrar uma medida: `XPowerDisplay` na Tela, ao lado do equipamento —
pela GUI *Inserir → XPowerDisplay*; por script
`tela.AddObject("powerdisplay.XPowerDisplay", False, "Disp1")` (o prefixo da lib não diferencia maiúsculas) — com
**`Measurement`** = caminho da **medida analógica** em texto (ex.: `"SE1.DJ1.Terminal1.PotenciaAtiva"`).
XProperties (7.0.699): `Measurement` (tipo `XPowerMeasurementVerify`: é o TIPO da propriedade, com `Caption`,
`Unit`, `Value`, `ActiveSource` e uma entrada por fonte), `Format` (`"0.00"`), `BorderStyle` (0), `BorderColor`
(65535) e `MeasurementSource` (Integer). Valores de `MeasurementSource`: **0 = ActiveSource** (segue a fonte ativa;
padrão), 1 Scada, 2 Operator, 3 CCLink, 4 Billing, 5 Calculated, 6 DataBase, 100 TopologyProcessor, 101 PowerFlow,
102 StateEstimator, 103 LoadShedding, 104 DistLoadModeling, 105 SelfHealing, 106 ExternalReader; valor inválido
**não** é recusado. Em runtime (medido no Viewer, 7.0.699) o clique no display abre *Fontes de Medida* com a fonte
efetiva marcada (ex.: `ActiveSource (Scada)`); só ficam habilitadas as fontes que **existem** na medida, e *Entrada
Manual de Valores* só com fonte Operator.

**Receita testada (7.0.699: o Viewer mostrou `123.40 MW` e acompanhou o tag para `77.70 MW`):**

```vb
' depois do Sync + AddDefaultMeasurements + ImportToScreen
Set m = Application.GetObject("SE1.DJ1.Terminal2.PotenciaAtiva")
Set s = m.AddObject("PowerAnalogScadaSource", True)   ' a medida padrao so nasce com Operator e PowerFlow
s.Tag = "Dados.P" : m.ActiveSource = 1
Set tela = Application.GetObject("Tela_SE1")
Set dj = tela.Item("_Modelo").Item("_DJ1")
Set xd = tela.AddObject("powerdisplay.XPowerDisplay", False, "DispPotDJ1")   ' nasce 2749,5 x 506 HM
xd.X = dj.X + dj.Width + 150                          ' filhos de _Modelo ja estao em coordenadas da TELA:
xd.Y = dj.Y + (dj.Height - xd.Height) / 2             ' NAO some o X/Y do grupo
xd.Measurement = "SE1.DJ1.Terminal2.PotenciaAtiva"
```

O display mostra valor, `Format` e a unidade da medida (`MW`). Na
DemoPower os PowerDisplays ficam abaixo de disjuntores, cargas e religadores.

🔴 **Aparência do `XPowerDisplay` — feito para FUNDO ESCURO** (definição lida por `GetElipseX` e conferida no Viewer,
Power x86 7.0.699):

- A **cor do valor não é configurável**: o `TextColor` do texto interno (`DisplayCtrl.dspValue`) segue o
  `MeasurementSource`, e para fonte Scada o valor sai **amarelo**. Em Tela clara (cinza ISA-101) fica ilegível.
  Saídas que funcionaram: **Tela do unifilar com fundo escuro** (ex.: RGB 28,31,34) e, em Telas claras, um
  **`DrawRect` escuro do tamanho do display, criado ANTES dele** (ver z-order em `elipse-screen-objects`), com
  `BorderColor` do display na mesma cor (a `BorderColor` também pinta a área do ícone).
- `BorderStyle` 0 (padrão) **desenha** a borda amarela; para tirar a moldura, `BorderColor` = cor do fundo.
- 🔴 **O valor NÃO cresce com o display.** Aumentar `Width`/`Height` estica o conteúdo (o ícone vai para a nova
  ponta direita), mas o `dspValue` tem `StretchText = False` e mantém a fonte. Em unifilar com zoom Ajustar ≈ 60 %
  o número fica pequeno. Ligar `StretchText` exigiria **alterar a definição da `Powerdisplay.lib` padrão**: não faça
  (ver a regra de não editar libs padrão, acima). Leia os valores na Tela do bay ou no Power Explorer.
- Os **rótulos dos equipamentos** importados (`DisplayX/DisplayY`) saem **claros**: somem em fundo claro e ficam
  nítidos em fundo escuro. É mais um motivo para o unifilar em fundo escuro.
- Display de **tensão de barra**: ponha **abaixo** da barra, na ponta direita; acima ele cobre o rótulo do
  disjuntor vizinho.

### 🎨 `PowerControls.lib` — categorias, nomes amigáveis e ícones (7.0.565; nova identidade visual 7.0.631)

Os XControls que o importador instancia nas Telas vivem na **`PowerControls.lib`** (vem com
`CreateDomain(…, AddStdLibs:=True)`). Desde o **7.0.565** eles estão **categorizados e iconizados** (categorias,
ícones e `FriendlyName`); o agrupamento por categoria no menu Inserir, na forma final, está em versão liberada
a partir do 7.0.569.

| Categoria | XControls |
|---|---|
| Compensadores | Cap, Reactor |
| Conexões | EquivLine, BusBar, Ground, Node, LinkNode, JunctionBox, VirtualTieNode |
| Geração e Eletrônica de Potência | Generator, Turbine, Inverter, PVArray |
| Manobráveis | Breaker, Switch |
| Monitoramento | MeasuringPoint1T, MeasuringPoint2T |
| Outros | WeatherStation, GenericItem |
| Transformadores e Cargas | Transf2W, Transf3W, Load, DistributionLoad, VoltageReg, DistTransformer |
| `~Utils` | XPowerCurrentDirection, XPowerMenuCreator (internos; **sem** ícone/nome amigável, por decisão) |

- A categorização **espelha os objetos de dados** do Power e **nenhum XControl fica sem categoria** —
  o `~` de `~Utils` serve para ordenar por último.
- 🔴 **`IconPath` aponta um RECURSO embutido na LIB (`[~Nome.ico]`), não um caminho de disco**. Dá para montar
  recurso + `IconPath` 100% por script com o `InsertResource`
  (ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md)).
- `FriendlyName` dos que representam **dois tipos** é composto: Breaker = **Disjuntor/Religador**,
  Switch = **Chave/Chave Fusível**.
- Ler/validar por script: `GetElipseX("PowerControls.<Classe>")` → `.Category` / `.FriendlyName` / `.IconPath`
  (exige `RegisterLibraries`; ver [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)).
- Traduções ENU/ESN dessas strings vieram à parte — num build PTB recém-saído os rótulos podem estar
  só em português.

> 🎨 **Nova identidade visual (≥ 7.0.631).** A lib foi reorganizada; quem automatiza ou faz script
> sobre a **estrutura interna** dos XControls precisa saber:
> - **Nomes internos padronizados:** o símbolo se chama **`Symbol`** e os terminais **`Terminals`/`Terminal`**.
>   Sumiram `Equip`, `EquipmentBreaker`, `EquipamentGroup`, `Term` e `rec_Equipament` (agora `rec_Equipment`).
>   Script que acha um nó interno pelo nome antigo para de achar. BusBar, EquivLine, Node e VirtualTieNode não
>   têm `Symbol`. `TerminalNumbers` e as animações de tipo de ligação/tap (Transf2W, Transf3W, VoltageReg)
>   ficam fora de `Equipment`.
> - **Propriedades removidas/fixas:** sem `FlatMode` (Breaker, LinkNode, Generator, Turbine); Breaker nasce com
>   `RoundedCorners = False`; `RoundAspect`/`BorderWidth` do LinkNode e `BorderWidth` do WeatherStation não
>   aparecem mais; Cap e Reactor sem o arraste do texto.
> - **Cor padrão** (`ObjectColor`) de GenericItem, Ground, LinkNode e Load: **230,125,190** (a antiga 255,87,255 saiu).
> - **Nome do equipamento** (`AliasName`) com quebra automática pelo evento **`AdjustLayout`** (até 2 linhas
>   acima/abaixo, 5 nas laterais; Transf3W acima/abaixo, 1 linha). Exceções: BusBar, JunctionBox e
>   VirtualTieNode. O texto vem de **`<obj>.SourceObject.ShortName`** na instância: sem objeto de dados fica
>   vazio. A fonte escala com a área do objeto, então os nomes ficam menores que na lib anterior.
>   🔴 **O limite de caracteres por linha NÃO depende do `Size`**: a lib calcula a caixa e a fonte em proporção à
>   área do símbolo (`maxChars = Int(largura ÷ (fonte × 32) + 0,5)`). Medido (7.0.699): chave na vertical quebra
>   depois de **8 caracteres** (`SC_1001_1` → `SC_1001_` + `1`) com `Size` 20 e com `Size` 40; disjuntor com 7
>   (`DJ_1001`) fica em uma linha. **Nome com espaço nunca é quebrado.** Para evitar a quebra, encurte o
>   **`ShortName`** no CAD: o nome do objeto de dados não muda, e tags, medidas e intertravamentos continuam valendo.
> - **Pontos de conexão:** `Terminal1` novo em Generator, Transf2W e LinkNode, e `Terminal2` no Transf2W. Os pontos
>   da lib anterior continuam (Turbine/PVArray `Terminal1`, LinkNode `Terminal1`..`Terminal9`). 🔴 Se um ponto
>   some da lib, `ImportToScreen` do Parque Eólico (4) e da Planta Solar (8) falha com **`0x80004005` mudo**
>   (sem nada no `.etl`), e com `-1` aborta tudo. Isso ocorreu só no 7.0.627. Primeira suspeita
>   quando a importação falha só nesses tipos.
> - **DemoPower (≥ 7.0.641):** a aplicação de demonstração da instalação já foi revisada para a lib nova
>   e usa a mesma `PowerControls.lib` da pasta `Libraries\`. Os únicos ajustes foram de **posição**: PowerDisplays
>   abaixo de disjuntores e cargas em `System`/`SystemWide` (e as cargas AL1/AL2) e abaixo dos religadores em
>   `Distribution_Screen`/`Distribution_ScreenWide`. Propriedades, associações e scripts dos XControls não precisaram
>   mudar: nenhum cita nomes removidos (`Equip`, `Term`, `FlatMode`…). O `CustomBreaker` vem da `customlib.lib` da
>   própria Demo e **não** recebe a identidade nova. Em builds anteriores ao 7.0.641 a Demo ainda mostra o
>   posicionamento antigo. A importação do modelo da Demo com a lib nova gera as mesmas Telas, objetos, posições e
>   pontas de conector que a lib anterior; muda só a aparência.

> 🟢 **Ícone do LinkNode (Nó Externo) por `IconType` (a partir do 7.0.684).**
> Cada valor mostra **um único** ícone dentro da moldura do LinkNode:
>
> | `IconType` | Ícone | Grupo no símbolo |
> |---|---|---|
> | 0 | Subestação | `Substation` |
> | 1 | Alimentador (padrão) | — |
> | 2 | Parque Eólico | `WindPower` |
> | 3 | Planta Fotovoltaica | `Solar` |
> | 4 | Planta BESS (a partir do 7.0.686) | — |
> | outro valor | Alimentador | — |
>
> - **Até o 7.0.683** não existia o ícone da Planta Fotovoltaica: `IconType = 3` mostra a seta do Alimentador, e os
>   ícones de Subestação e Parque Eólico são maiores que a moldura do LinkNode. A partir do 7.0.684 todos cabem na
>   moldura (conferido em zoom 50, 100 e 200% no Viewer).
> - A regra de visibilidade de Subestação e Parque Eólico **não mudou** (mesmos valores de `IconType`); script que
>   lê ou grava `IconType` continua igual.
> - **Importação para Telas:** o Nó Externo que aponta uma Subestação sai com `IconType = 0`, um Parque Eólico com
>   `2` e uma Planta Fotovoltaica com `3`, tanto na ligação CA (Tela da Subestação) quanto na CC.
> - A ajuda da propriedade `IconType` cita os valores (`0-Substation; 1-Feeder (default); …; 3-Photovoltaic`). As
>   libs ENU e ESN têm os mesmos ícones e regras da PTB.

## Construir o modelo por script — `PowerConfig.CAD` (`PowerCADDisp`)

> 🔴 **PRÉ-REQUISITO + escopo (leia ANTES de tocar no `CAD`):** sete `cfg.ModelFile = "x.edb"` **ANTES** de acessar `cfg.CAD` — sem ele `cfg.CAD` falha com E_FAIL (*"Modelo Elétrico Não Informado"*). E `PowerConfig.CAD` é **DESIGN-TIME ONLY (nunca runtime)**. (Detalhes no workflow validado e na seção "Duas camadas" abaixo.)

> 🔒 **O modelo elétrico se lê e se altera pelo produto.** O caminho suportado é o script do Studio, por
> `PowerConfig.CAD`; programa externo não abre o modelo e recebe **`0x80070005`**. **Diagnóstico:** `cfg.CAD` com
> `0x80070005` (no VBScript pode aparecer como `0x46`) **dentro** do Studio = os módulos da instalação são de builds
> diferentes; reinstale o produto.

> 🔒 **Ler as conexões do modelo por script só é suportado com licença específica.** Sem ela, `Terminal1` e `Terminal2` dos conectores e `Connections` dos terminais devolvem **`0x8004F002`**, com a mensagem *"A leitura das conexões do modelo elétrico exige uma licença específica, que não está disponível."*
> - **O erro ali é esperado**, não é defeito do script nem do modelo. Trate-o como "não disponível" e siga; com
>   `On Error Resume Next`, teste o `Err.Number`, porque a variável fica com o valor anterior.
> - Adicionar, conectar, editar e remover elementos, sincronizar, importar para Telas e executar **não** precisam dela.
> - **Guarde o que você mesmo conectou:** ao montar o modelo por script, mantenha num `Dictionary` os IDs passados ao
>   `Connect` em vez de reler as pontas depois.

> 🔐 **O `.edb` é gravado criptografado (a partir do 7.0.504).** Editor comum de SQLite não lê nem altera o arquivo.
> - Modelo novo já nasce criptografado. O antigo abre normalmente e é criptografado **ao salvar**, com o mesmo nome e sem
>   aviso.
> - 🔴 **Depois de salvo, o modelo não abre em versão do produto anterior à criptografia:** guarde uma cópia antes de
>   salvar no 7.0.
> - A conversão usa um arquivo temporário na **pasta corrente do Studio**, que precisa aceitar gravação. Se o log mostrar
>   `E01500` (o `Save` devolve `True` mesmo assim), libere a gravação na pasta, reabra o Studio e salve o modelo de novo.

Mesma base do WaterCAD + extras elétricos:

| Método | Assinatura |
|--------|-----------|
| `AddItem` | `AddItem(ParentId, Type)` → equipamento |
| `Connect` | `Connect(Id1, Id2, [Side1], [Side2], [Type])` → conexão (terminais) |
| `AddToBay` | `AddToBay(idElement, idBay)` → agrupa em **Bay** (vão de subestação) |
| `AddToTransLine` | `AddToTransLine(idElement, idTransLine)` → agrupa em linha de transmissão |
| `ReplaceByNode` | `ReplaceByNode(idElement)` (**`Sub` void**) → substitui elemento por nó · ⚠️ até o 7.0.545, ver nota |
| `RemoveFrom` / `DuplicateChildren` / `Item` / `DeleteItem` | — |
| `DeleteChildren` | `DeleteChildren(id)` → remove TODOS os filhos (ex.: `cad.DeleteChildren sys.ID` zera o modelo) ✅ empírico |
| `Cables` (coleção) | `cad.Cables.Count`; `cad.Cables.RemoveCable(item, Force)` (item = índice 1-based **ou** nome) ✅ empírico — ver nota abaixo |
| `GenericTypes` (coleção) | `cad.GenericTypes.RemoveType(item, Force)` — tipos do Item Genérico, mesma regra do `RemoveCable` |

> 🟢 **Cabo ou tipo genérico EM USO não sai com `Force=False` (a partir do 7.0.666).** Até o 7.0.665 o teste de uso
> de cabo e tipo dava sempre "não usado": `RemoveCable`/`RemoveType` com `Force=False` removiam o item mesmo em uso, e
> a referência no Trecho / Item Genérico ficava órfã — nesses builds, confira o uso antes de remover. Agora:
> - `Force=False` com o item **em uso** (por `Branch.Cable` ou `GenericItem.ItemType`) → devolve **`False`**, sem
>   erro, e o item e a associação ficam intactos. Vale por índice e por nome.
> - `Force=False` com o item **sem uso** → remove e devolve `True` (inclusive cabo da biblioteca padrão).
> - `Force=True` → remove mesmo em uso e **zera a referência** (o Trecho fica com `Cable` = GUID zero).
> - `Branch.Cable` e `GenericItem.ItemType` se atribuem pelo **ID** do cabo/tipo; por nome dá `0x80004005`.
>   Desassociar = GUID zero. Domínio novo já vem com 182 cabos padrão.
> - Na GUI, o Editor de Cabos e o Editor de Tipos avisam *"O cabo 'X' está sendo usado. Deseja excluí-lo
>   mesmo assim?"* (padrão **Não**). Responder **Não** mantém o item, sem caixa de erro depois; com **seleção
>   múltipla** aparece **um aviso para cada item em uso**, e os livres saem sem aviso.
> - O bloqueio vale para cabo usado por **mais de um** Trecho (só libera quando o último uso sai), para item
>   **renomeado** depois de associado (o uso é pelo ID), para Trecho/Item dentro de Alimentador e **depois de salvar e
>   recarregar o `.edb`** em outro Domínio. Item **inexistente** (índice ou nome) dá **erro 5**. Apagar o elemento
>   (`cad.DeleteItem`) libera o cabo/tipo.
>
> Medido no Power 7.0.668 x64/x86, por script e pela GUI. No Water vale o mesmo para
> `WaterConfig.CAD.GenericTypes.RemoveType` (ver `elipse-water`).

> 🔴 **`ReplaceByNode` é `Sub` void** — não retorna o nó (`Set x = cad.ReplaceByNode(id)` → **Err 424**); chame como statement.
>
> ⚠️ **Até o 7.0.545, não faça `cfg.Save` logo após `ReplaceByNode` com o Modelador Elétrico ABERTO** (ex.: CustomConfig de XControl); em headless (`/runscript`) a sequência roda com `Err=0` em qualquer build. A partir do 7.0.546 (conferido na 7.0.556) a sequência vale também com o Modelador aberto.

> **`AddItem` na coleção-filha (`IEDBChildrenCollection.AddItem(Type)`):** confirmado via typelib que uma **coleção de filhos** (ex.: `cad.System`, ou o resultado de `cad.Item(idPai)`) gera filhos **diretamente** — `Set obj = colecao.AddItem("Breaker")` (um único arg `Type`, sem ParentId). É distinto de `PowerCAD.AddItem(ParentId, Type)` (chamado no CAD com o ID do pai). As coleções ainda expõem `Parent`/`Count`/`Item`/`RemoveItem`.

### `Type` válidos do `AddItem` (lista AUTORITATIVA)

🔴 **No PowerCAD o `Type` do `AddItem` é SEM o prefixo "Power"** (≠ Water, que usa `Water*`). Estes são os valores aceitos pelo parâmetro `Type`; qualquer nome fora da lista (ou `"All"`) retorna `E_INVALIDARG`. **Não confundir com a coclasse/data-object** (`Power.PowerSubstation`, prefixada, usada no `CreateFile` file-level — tabela mais abaixo).

| Objeto | `Type` | Objeto | `Type` |
|--------|--------|--------|--------|
| Subestação | `Substation` | Alimentador | `Feeder` |
| Linha de Transmissão | `TransmissionLine` | Segmento de Linha | `LineSegment` |
| Barramento | `Busbar` | Nó | `Node` |
| Disjuntor | `Breaker` | Chave | `Switch` |
| Chave Fusível | `Fuse` | Religador | `Recloser` |
| Transformador 2 Enrol. | `Transformer2W` | Transformador 3 Enrol. | `Transformer3W` |
| Transf. de Distribuição | `DistributionTransformer` | Regulador de Tensão | `VoltageRegulator` |
| Gerador | `Generator` | Carga | `Load` |
| Carga da Distribuição | `DistributionLoad` | Capacitor | `Capacitor` |
| Reator | `Reactor` | Cabo | `Cable` |
| Caixa de Junção | `JunctionBox` | Item Genérico | `GenericItem` |
| Ponto de Medição 1T | `MeasuringPoint1T` | Ponto de Medição 2T | `MeasuringPoint2T` |
| Parque Eólico | `WindPowerPlant` | Turbina Eólica | `WindTurbine` |
| Planta Fotovoltaica | `PhotovoltaicPowerPlant` | Arranjo Fotovoltaico | `PhotovoltaicArray` |
| Inversor | `Inverter` | Estação Meteorológica | `WeatherStation` |
| Vértice Gráfico | `Vertex` | | |

> **Elementos de corrente contínua (CC)** — `Type` em inglês com prefixo `Dc`, nome padrão PTB com sufixo **`CC`**
> (≥ **7.0.605**; antes era `DC`). ✅ Medido em Power x64 **7.0.618** PTB (40/40):
>
> | caminho | `Type` → nome com que nasce |
> |---|---|
> | `AddItem` | `DcBreaker`→`DisjuntorCC1` · `DcSwitch`→`ChaveCC1` · `DcFuse`→`ChaveFusivelCC1` · `DcBusbar`→`BarramentoCC1` (aceita também `DcBusBar`) · `DcMeasuringPoint1T`→`PontoMedicaoCC1T1` · `DcMeasuringPoint2T`→`PontoMedicaoCC2T1` |
> | `Connect` (conector CC **não** é `AddItem`-ável, `0x80070057`) | `"DcJumper"`→`ConectorCC1` · `"DcBranch"`→`TrechoCC1` |
> | `ReplaceByNode` sobre elemento CC | `NoCC1` (`IEDBDCNODE`) |
> | auto-criado | `TerminalBarramentoCC1` só **depois da 1ª conexão na barra** (o `DcBusbar` nasce sem filhos) |
>
> 🔴 **Só o `.Name` mudou; os `Type` continuam os mesmos.** Script que procura elemento CC **pelo nome padrão**
> precisa saber o build: antes de 7.0.605 o sufixo era `DC`.

> **Planta BESS (sistema de armazenamento em baterias)** — a partir do **7.0.668**. ✅ Medido no Power x64 e x86
> **7.0.695** PTB:
>
> | `Type` do `AddItem` | coclasse | nasce como |
> |---|---|---|
> | `BessPowerPlant` (filho do `System`) | `IEDBBESSPOWERPLANT` | `PlantaBESS1` |
> | `BessPowerBay` | `IEDBBESSPOWERBAY` | `Bay1` |
> | `BatteryBank` | `IEDBBATTERYBANK` | `BancoBaterias1` |
> | `PowerConversionSystem` | `IEDBPOWERCONVERSIONSYSTEM` | `PCS1` |
> | `Converter` | `IEDBCONVERTER` | `Conversor1` |
> | `HvacUnit` | `IEDBHVACUNIT` | `HVAC1` |
> | `FireSuppressionUnit` | `IEDBFIRESUPPRESSIONUNIT` | `SupressaoIncendio1` |
> | `DcBreaker` · `DcSwitch` · `DcFuse` · `DcBusbar` · `DcMeasuringPoint1T` · `DcMeasuringPoint2T` | `IEDBDC*` | `DisjuntorCC1` · `ChaveCC1` · `ChaveFusivelCC1` · `BarramentoCC1` · `PontoMedicaoCC1T1` · `PontoMedicaoCC2T1` |
>
> - **Defaults no modelo:** Banco 0,24 kV / `RoundtripEfficiency` 100 / capacidades 0, com `BaseVoltage` **somente
>   leitura**; PCS 0,24 / 0,24 kV, `Efficiency` 100, fase 0; Conversor 0,24 / 0,24 kV, 100 %. Eficiência fora de
>   0..100 é recusada já no modelo.
> - **PCS:** terminal 1 = lado **CC**, terminal 2 = lado **CA**. Os elementos CC **não têm `ElectricalPhase`**.
> - **Conectores:** `DcJumper` liga CC com CC e `Jumper` liga o lado CA do PCS; `Jumper` em terminal CC e `DcJumper`
>   em terminal CA são recusados.
> - **Tensão de manobrável é calculada pela topologia ao recarregar** (isolado = 0, em CA e CC; ligado herda), não
>   é default.

> **Tipos virtuais (Visualizações Esquemáticas):** cada tipo tem variante `Virtual*` (ex.: `VirtualSubstation`, `VirtualBreaker`) — nome amigável = base + "(Virtual)", exceto `VirtualTieNode` ("Nó de Fronteira"). O `VirtualLinkNode` ("Nó Externo (Virtual)") PODE ser criado via AddItem.
>
> **NÃO criáveis via `AddItem`** (rejeitam limpo com `0x80070057` na 7.0.548 — correção confirmada): **Conectores** (`Jumper`/`Branch`/`DcJumper`/`DcBranch`) → use `Connect`; **`LinkNode`** → nasce do `Connect`. Tipos internos não-usuário: `System`, `Terminal`, `BusbarTerminal`, `DcNode`, `Region`, `SchematicView`, etc.
>
> ⚠️ **Bays via `AddItem` — DIVERGÊNCIA CONFIRMADA (7.0.541 → 7.0.548; probe + validação visual na GUI 2026-06-25):** na 541 os Bays eram só por `AddToBay`; **na 7.0.548 os 4 (`Bay`/`FeederBay`/`WindPowerBay`/`PhotovoltaicPowerBay`) SÃO criáveis via `AddItem`** → `Substation.AddItem("Bay")`=`IEDBBAY`, etc. **Confirmado VÁLIDO abrindo o Modelador Elétrico:** o Bay — mesmo **VAZIO** (sem equipamento) — renderiza como `Power.EDBBAY` (selecionável, com `ID`/`Name`/`DisplayX`/`DisplayY`), **sem erro**. Persiste no `.edb` (sobrevive a `Save`+reload). É um comportamento **NOVO** (não constava na lista original de tipos). `AddToBay(idElement, idBay)` continua o caminho **natural para AGRUPAR um equipamento** num bay (cria o bay em torno do elemento); `AddItem("Bay")` adiciona a capacidade de criar o bay **diretamente** (inclusive vazio). **Espelha a divergência do Water** (`WaterStation`/`WaterTreatmentGroup` via `AddItem`).
>
> ⚠️ **`LinkNode` ("Nó Externo") — caso especial:** nasce **automaticamente** ao `Connect`ar dois contêineres (achá-lo por `cad.Item(conector.Terminal1).Parent` exige a licença de leitura das conexões; sem ela, erro `0x8004F002`). **Até o 7.0.541** `objSystem.AddItem("LinkNode")` era aceito e criava o nó (no Water e no Power) — nesses builds, **nunca** crie `LinkNode` por `AddItem`. **A partir do 7.0.542** o `AddItem` recusa com `E_INVALIDARG` (`0x80070057`, *"O Nó Externo não pode ser criado com AddItem; ele é criado automaticamente ao conectar redes."*) sem criar nada. Deixe o `Connect` criá-lo.
>
> ⚠️ **Histórico — até o 7.0.541 o `AddItem` aceitava conectores (`Jumper`/`Branch`/`DcJumper`/`DcBranch`) e `LinkNode` (no Power e no Water); nesses builds, crie-os só pelo `Connect`.** Sinal de que um conector entrou por `AddItem`: `0x800A0005`/`0x80004003` e, daí em diante, `0x800A0005` também em AddItems válidos. **A partir do 7.0.542** conectores e `LinkNode` são recusados limpo com `E_INVALIDARG` (`0x80070057`; conector: *"Conectores não podem ser criados com AddItem. Use o método Connect para conectar dois elementos."*), sem criar objeto — confirmado no 7.0.548 e no 7.0.556. Em build ≤ 7.0.541, **nunca** crie esses tipos por `AddItem`.

### Containment — qual container aceita qual equipamento via `AddItem`
Validado empiricamente (2026-06-18, build 7.0.541; **re-confirmado INTEGRALMENTE na 7.0.548, 2026-06-25** — containment de equipamento idêntico, 0 divergências; a regra independe da correção de conectores/`LinkNode`). Rejeição = `0x8004FB07`.

| Container | Aceita via `AddItem` |
|-----------|----------------------|
| **System (raiz)** | só os contêineres (`Substation`/`Feeder`/`TransmissionLine`/`WindPowerPlant`/`PhotovoltaicPowerPlant` e, a partir do 7.0.668, `BessPowerPlant`) **+ `Node`** |
| **Substation** (16) | comuns⁹ + `Busbar`, `Transformer3W`, `VoltageRegulator`, `Generator`, `Load`, `Capacitor`, `Reactor` |
| **Feeder** (15) | comuns⁹ + `DistributionTransformer`, `DistributionLoad`, `VoltageRegulator`, `Generator`, `Capacitor`, `Reactor` |
| **WindPowerPlant** (11) | comuns⁹ + `WindTurbine`, `WeatherStation` |
| **PhotovoltaicPowerPlant** (14 em 7.0.548; **+6** depois — ver abaixo) | comuns⁹ + `Transformer3W`, `JunctionBox`, `PhotovoltaicArray`, `Inverter`, `WeatherStation` + **`DcBreaker`, `DcSwitch`, `DcFuse`, `DcMeasuringPoint1T`, `DcMeasuringPoint2T`** (≥ 7.0.605) + **`Converter`** (≥ 7.0.611) — o mesmo vale para o bay **`PhotovoltaicPowerBay`** |
| **BessPowerPlant** (✅ 7.0.695) | `BessPowerBay` + os 11 equipamentos do BESS (`BatteryBank`, `PowerConversionSystem`, `Converter`, `HvacUnit`, `FireSuppressionUnit` e os 6 `Dc*`, **inclusive `DcBusbar`**) e o `Breaker` CA; recusa `Busbar`, `Load` e `Generator` CA (`0x8004FB07`). O `BessPowerBay` aceita os mesmos 11. Nenhum tipo do BESS entra em Subestação ou Alimentador |
| **TransmissionLine** | **NADA via `AddItem`** (segmentos entram por `Connect`/`AddToTransLine`) |

**⁹Comuns aos 4 contêineres de equipamento:** `Node`, `Breaker`, `Switch`, `Fuse`, `Recloser`, `Transformer2W`, `GenericItem`, `MeasuringPoint1T`, `MeasuringPoint2T`.
**Exclusivos:** `Busbar`/`Load`→só Subestação; `DistributionTransformer`/`DistributionLoad`→só Alimentador; `WindTurbine`→só Eólico; `JunctionBox`/`PhotovoltaicArray`/`Inverter`→só Solar; `Transformer3W`→Subest+Solar; `WeatherStation`→Eólico+Solar; `VoltageRegulator`/`Generator`/`Capacitor`/`Reactor`→Subest+Feeder.
**Tipos CC e `Converter` no solar:** ✅ medido em 7.0.618/622 — aceitos em `PhotovoltaicPowerPlant` e `PhotovoltaicPowerBay`, e **seguem recusados** (`0x8004FB07`) em Subestação, Alimentador, Parque Eólico e Bay eólico. 🔴 **`DcBusbar` é recusado no solar de propósito**: ali o papel de barramento CC é da `JunctionBox`. ⚠️ A contagem total do contêiner solar **não foi reenumerada** depois dessas duas mudanças — confira por probe se precisar do número.
**NÃO criáveis via `AddItem` em nenhum container:** `LineSegment` (`0x80004003`), `Cable` e `Vertex` (`0x8004FB07`). O **`Vertex`** é criado com o **conector** como pai: `cad.AddItem(conector.ID, "Vertex")` → `IEDBVERTEX` (medido no 7.0.699; ver "🧭 Layout LEGÍVEL no CAD").

> ✅ **Bay como PAI de equipamento → modelo 100% via `AddItem` (`AddToBay` é OPCIONAL).** Confirmado empírico + **GUI 2026-06-25**: um Bay criado por `AddItem` aceita equipamento **direto** via `cad.AddItem(bayId, Tipo)` — testados OK e **renderizados no Modelador** dentro da subestação: `Breaker`, `Switch`, `Fuse`, `Recloser`, `Transformer2W`, `Transformer3W`, `MeasuringPoint1T/2T`, `GenericItem`, `Node`, `Load`, `VoltageRegulator`, `Generator`, `Capacitor`, `Reactor`. **O containment continua valendo dentro do bay:** `Busbar` (nível subestação) e `DistributionTransformer` (nível alimentador) são rejeitados num bay de subestação (`0x8004FB07`) — é o conjunto certo de equipamento de vão, não "vale tudo". Então a estrutura inteira é construível **só com `AddItem`**: `System → Substation → Bay → equipamento`; **`AddToBay` vira opcional** (conveniência de criar o bay JÁ agrupando um elemento existente, em 1 chamada). Ressalvas: **terminais são auto-criados** no equipamento (`Breaker` nasce com 2 `IEDBTERMINAL`; `Terminal`/`BusbarTerminal` são internos — `AddItem("Terminal")` → `0x80131500`); **conexões ainda exigem `Connect`** (conectores não são AddItem-áveis).

Fontes (de dado): `PowerAnalogSource`, `PowerDiscreteSource`.

> O modelo elétrico usa o formato **EDB** (coclasses `EDB*`: `EDBSYS`/`EDBNODE`/`EDBSUB`/`EDBFEEDER`/`EDBTRANSLINE`/`EDBDISTTRANSFORMER`/`EDBCABLE`). O CAD é exposto p/ **modificar e inspecionar o modelo (EDB) por script em design-time (Studio)**.

### Workflow por script (✅ VALIDADO num install Power 7.0.547 — 2026-06-24)
> ✅ **Workflow canônico confirmado empiricamente** (build 7.0.547, via `/runscript`): `cfg.ModelFile=".edb"` → `cfg.CAD` (TypeName **`PowerCad`**) → `cad.System` (TypeName **`IEDBSYS`**, `ID` = **GUID**, ex. `{00000001-0000-0000-0000-000000000000}`) → `cad.AddItem(parentId, Tipo SEM prefixo)` devolve a coclasse EDB: `Substation`→**`IEDBSUB`**, `Breaker`→**`IEDBBREAKER`**, `Busbar`→**`IEDBBUSBAR`**; `Connect(bus,brk,1,1,"Jumper")`=Err 0. **`AddItem` com Type PREFIXADO (`"PowerBreaker"`) é REJEITADO (erro 5)** — confirma que o `Type` do CAD é sem prefixo (a coclasse `Power*` prefixada é a do `CreateFile`/data-object — coisa distinta). `cad.RootItem` NÃO existe (erro 438); a raiz é `cad.System`.
>
> A arquitetura é **idêntica à do Water** (ver [`elipse-water`](../elipse-water/SKILL.md), workflow validado empiricamente). Adaptações do Power:
- **`ModelFile` é pré-requisito do `CAD`** — mas aponta para um arquivo **EDB** (ex.: `cfg.ModelFile = "AppPower.edb"`). Sem ele, `cfg.CAD` falha ("modelo não informado"). `CAD` só em Studio (design-time).
- Raiz do modelo: `cad.System.ID` — ✅ **confirmado empiricamente** (script de teste Power usa `objSystem.ID` direto, e `filho.Parent.ID == System.ID`). O `System` é coleção: `Count`, `Item`, `AddItem(Type)` (form de 1 arg) e iterável (`For Each child In objSystem`). 🔴 **Itens do modelo que NÃO enumeram (por projeto):** quase todo item do modelo expõe a coleção de filhos (até barramento e item genérico, sem filhos, dão `Count = 0`), mas a **Estação Meteorológica** (`WeatherStation`) não: `For Each`, `.Count` e `.Item` dão erro **438 (`0x1B6`)**, e ela não tem `Rotation` (medido no Power 7.0.664). **O mesmo vale para o `HvacUnit` e o `FireSuppressionUnit` do BESS.** Sob `On Error Resume Next` esse `For Each` **entra no laço com `Empty`**; num percurso recursivo do modelo, trate esses itens como folha (`If Err.Number <> 0 Then Exit For`), senão a recursão não termina e estoura a pilha do VBScript — ver `elipse-debug-scripts` §3. Props do System confirmadas: `DisplayX`, `GridSize`, `StrokeColor`, `BackColorTop`, `FlowTolerance`, `FlowInitMethod`, `FontSize`, `CanvasTop/Bottom/Left/Right`.
- `Connect(Id1, Id2, Side1, Side2, Type)` — **`Type` default = `"Jumper"`** (confirmado na typelib; no Water é `"WaterPipe"`). Outros tipos: `Branch`, `LineSegment`, `DcJumper`, `DcBranch` (todos via `Connect`, **não** `AddItem`). Retorna o conector (`.ID`/`.Name`/`.Terminal1`/`.Terminal2`/`.Parent`/`.DisplayX`/`.DisplayY`; ler `.Terminal1`/`.Terminal2` exige a licença de leitura das conexões). **`Side1`/`Side2` (`double`, default `1.0`) — semântica DEPENDE do alvo (✅ empírico):**
    - **Equipamento de N terminais** (Breaker/Switch/Trafo…) → Side = **nº do terminal** (1/2/3…).
    - **Busbar** → Side = **fração 0..1 = posição ao longo da barra** (ex.: `Connect Busbar.ID, Breaker.ID, 0.2, 2, "Jumper"` = 20% da barra ↔ terminal 2 do disjuntor; valores vistos: 0.2/0.5/0.7/0.8).
    - **Posicionar o LinkNode auto-criado** de um terminal: `Set ln = cad.Item(conector.Terminal1).Parent` → `ln.X/.Y/.Size = …`. 🔒 Só com a licença de leitura das conexões; sem ela, o erro `0x8004F002` é esperado.
- `AddToBay(idElem, idBay)` agrupa equipamentos num **vão (Bay)** de subestação — ✅ confirmado: **1 arg** `AddToBay(idElem)` cria um vão NOVO e o retorna; **2 args** `AddToBay(idElem, idBay)` adiciona ao vão existente. `AddToTransLine(idElem, idTransLine)` p/ linhas de transmissão.

```vb
Application.CreatePRJ "AppPower"
Application.CreateFile "AppPower", "Power.PowerConfig", "ConfiguracaoPower", , False, False
Dim cfg : Set cfg = Application.GetObject("ConfiguracaoPower")
cfg.ModelFile = "AppPower.edb"                 ' EDB — antes do CAD!
Dim cad : Set cad = cfg.CAD
Dim sysId : sysId = cad.System.ID
Dim se   : Set se   = cad.AddItem(sysId, "Substation") : se.Name = "SE1" : se.X=80 : se.Y=80  ' conteiner a nivel System: dar posicao VISIVEL, nao (0,0)
Dim bus  : Set bus  = cad.AddItem(se.ID, "Busbar")     : bus.Name = "Barra1"
Dim brk  : Set brk  = cad.AddItem(se.ID, "Breaker")    : brk.Name = "Disj1" : brk.X=200 : brk.Y=150
cad.Connect bus.ID, brk.ID, 1, 1, "Jumper"     ' liga barra ao terminal 1 do disjuntor
' AddToBay p/ organizar em vãos; .X/.Y/.Rotation/.Size/.DisplayX/.DisplayY/.Name/.FontSize ✅ confirmados empiricamente (script de teste Power)
```

### 🧭 Layout LEGÍVEL no CAD por script (obrigatório ao criar modelo)

Tudo que se cria no CAD tem de **ficar visível e legível**. No nível System, os contêineres ficam espaçados e
centralizados, sem sobreposição e sem nada colado nas bordas. Dentro de cada contêiner, os equipamentos também ficam em
posição legível, e as ligações saem em **ângulo reto**. Por fim, o **canvas** é ajustado ao conteúdo. A referência é o
`DemoPower`, que é o padrão visual do produto. Tudo abaixo vale para o Power e para o Water e foi medido no Power x64
7.0.699: o layout do Demo foi lido por script e uma SE montada por script com estas regras foi aberta no Modelador.

**Geometria:**

| Item | O que `X`/`Y`/`Size` significam | Terminais |
|---|---|---|
| Equipamento de 2 terminais (Breaker, Switch, Fuse, Recloser, Transformer2W, VoltageRegulator…) | `X`/`Y` = **centro** do símbolo; `Size` = tamanho | T1 em `+Size/2` e T2 em `-Size/2` ao longo do eixo do símbolo. `Rotation=0`: T1 à **direita**, T2 à esquerda. **`Rotation=90`: T1 em CIMA, T2 EMBAIXO** (a vertical do Demo). `Rotation=180`: T1 à esquerda. |
| Transformer3W | centro | T1 `(+0,5;0)`, T2 `(-0,5;+0,25)`, T3 `(-0,5;-0,25)` × `Size`, girados pela `Rotation` |
| 1 terminal (Generator, Capacitor, Reactor, Load, DistLoad, LinkNode, Node) e os contêineres (Substation, Feeder…) | centro | o terminal fica **no centro** |
| `Busbar` | `X`/`Y` = **ponta inicial**; `Size` = **comprimento** (a barra vai de `X` até `X+Size` com `Rotation=0`) | o `Side` do `Connect` é a **fração 0..1** ao longo da barra: ponto = `X + fração*Size` |

O eixo **Y cresce para BAIXO** (`CanvasTop=0` < `CanvasBottom`). Os defaults medidos ao nascer são: equipamento
`Size=20` (no Demo, 22,5), `Busbar Size=10` (curta: **sempre dê o comprimento**), `System.FontSize=4` num Domínio
novo (no Demo, 5) e tudo em `X=0,Y=0`.

**Regras de layout:**

1. **Nível System:** espalhe os contêineres pelo **meio** do canvas (padrão `0..400 × 0..300`), em grade e com
   espaço entre eles. O Demo usa SE1 `(105,80)` e SE2 `(225,80)`, com os alimentadores logo abaixo, em `(105,130)` e
   `(225,130)`: ~120 de distância na horizontal e ~50 na vertical. Nunca `(0,0)` nem perto da borda. Com muitos
   contêineres, aumente o canvas do System em vez de apertá-los.
2. **Dentro do contêiner:** monte o unifilar **em coluna**, com equipamento de 2 terminais em **`Rotation=90`**
   (T1 em cima). Use passo múltiplo de 5 (`GridSize=5`): ~30 a 35 entre equipamentos da mesma coluna e ~30 a 60 entre
   colunas. Barras horizontais (`Rotation=0`) atravessam as colunas, e cada coluna entra na barra na fração do seu
   `X` (`(Xcoluna - Xbarra) / Size`). Deixe **pelo menos ~20 de margem** das bordas: um equipamento em `Y=12` fica
   colado no topo.
3. **Ângulo reto:** alinhe os terminais ligados no **mesmo X** (vertical) ou no **mesmo Y** (horizontal). Quando
   os dois pontos não estão alinhados, ponha um **vértice no canto**: `Set v = cad.AddItem(conector.ID, "Vertex")`
   seguido de `v.X`/`v.Y`. O pai do vértice é o **conector** devolvido pelo `Connect`; num contêiner o
   `AddItem("Vertex")` é recusado com `0x8004FB07`. É assim que o Demo liga o gerador ao disjuntor: G1 `(164,20)` →
   vértice `(194,20)` → T1 do disjuntor `(194; 33,75)`. Com vários cantos, os vértices seguem o `Index` de
   criação (0, 1, …).
4. **Rótulos (`DisplayX`/`DisplayY`, coordenada absoluta do texto):** o rótulo nasce com um deslocamento calculado
   para `(0,0)` e `Rotation=0`. Mudar `X`/`Y` **arrasta o rótulo junto, mantendo esse deslocamento**, mas a
   `Rotation` **não o reposiciona** (medido: `DJ1` em `(100,80)` com `Rotation=90` ficou com o rótulo em `(106,76)`,
   em cima do símbolo). **Ajuste o rótulo DEPOIS de posicionar e girar**, como no Demo:
   - equipamento vertical: `DisplayX = X + 10`, `DisplayY = Y` (à direita);
   - contêiner no System: `DisplayX = X - 5`, `DisplayY = Y - 15` (acima);
   - barra: `DisplayX = X`, `DisplayY = Y - 5` (acima, na ponta inicial);
   - gerador ou carga: `DisplayX = X - 20`, `DisplayY = Y + 15` (abaixo).

   O texto ocupa ≈ `0,67 × nº de letras × FontSize` de largura. Use isso para não encavalar rótulos vizinhos.
   🔴 **Isto é o rótulo do CAD.** Na Tela importada o nome que aparece é o `AliasName` do símbolo da
   `PowerControls.lib`, e o lado dele é fixo pela lib: medido no Viewer (7.0.699, equipamentos na vertical,
   `Rotation` 90): **disjuntor com o nome à direita; chave e chave fusível à esquerda**; gerador, carga e capacitor
   com `Rotation` 0 com o nome **abaixo**. Num bay com by-pass, ponha a chave de by-pass **à esquerda** do bay: à
   direita, o nome dela encavala com o do disjuntor. Leve o nome em conta no canvas (item 5): o lado depende do tipo
   e da rotação, então confira na captura.
   - **Nó (`Node`) aceita só `X`, `Y` e `Name`**: `DisplayX`, `DisplayY`, `FontSize` e `Size` dão `0x1B6` (medido).
5. **Canvas de CADA contêiner** (`CanvasLeft/Top/Right/Bottom`, graváveis por script; cada contêiner tem o seu, e o
   padrão ao nascer é `0..400 × 0..300`): depois de posicionar tudo, **enquadre o conteúdo**. A regra é a mesma do
   comando *Ajustar ao conteúdo* do Studio: retângulo que cobre todos os itens (`X±Size`) e rótulos, **+5% de
   margem** de cada lado e valores arredondados. Esse comando só existe na GUI e não se aplica a subestação nem a
   alimentador, então faça a conta no script. Canvas muito maior que o conteúdo deixa o desenho pequeno num canto;
   canvas menor corta o desenho.
   - 🔴 **O zoom Ajustar no Viewer é decidido pela ALTURA do desenho**, não pela largura (medido no Power x86
     7.0.699, numa subestação de exemplo, `ResizeOption = 2`): a Tela fica com **2000 ÷ maior `Size` HM por unidade
     do CAD** (100 com `Size` 20, 50 com `Size` 40) e 1 px ≈ 26,5 HM; o símbolo tem ≈ 75 px a 100 % em qualquer
     `Size`. Zoom Ajustar ≈ altura útil do quadro em px × maior `Size` ÷ (altura do canvas × 75,6) — com `Size` 20,
     altura útil ÷ (altura do canvas × 3,78). **O que decide a legibilidade é o espaçamento medido em `Size`**:
     arranjos que ficaram legíveis foram `Size` 20 com passo de 25 a 28 (≈ 1,3 × `Size`) e `Size` 40 com passo de
     ≈ 24 (≈ 0,6 × `Size`). Num arranjo com fontes, barra de AT, trafo, barra de BT e alimentador com by-pass, o
     passo vertical de 30 a 35 unidades deu altura 415 e zoom ≈ 47 %; com passo de **25 a 28** unidades entre
     símbolos de `Size` 20 (sem mudar o arranjo) deu 330 e ≈ 60 %. Compactar o espaçamento é permitido; mudar o
     arranjo, não (ver "Antes de gerar").
6. 🔴 **EXCEÇÃO:** ao **reproduzir ou importar um modelo existente**, mantenha as coordenadas originais.

```vb
' SE em coluna, angulo reto e canvas ajustado (padrao medido no 7.0.699; G1 e DJ_G com margem no topo)
Set se = cad.AddItem(cad.System.ID, "Substation")
se.Name = "SE1" : se.X = 140 : se.Y = 150 : se.DisplayX = se.X - 5 : se.DisplayY = se.Y - 15
Set bar = cad.AddItem(se.ID, "Busbar") : bar.Name = "Barra1" : bar.X = 40 : bar.Y = 60 : bar.Size = 120
Set dj  = cad.AddItem(se.ID, "Breaker") : dj.Name = "DJ1" : dj.X = 100 : dj.Y = 80 : dj.Rotation = 90
dj.DisplayX = dj.X + 10 : dj.DisplayY = dj.Y            ' rotulo depois de posicionar e girar
cad.Connect bar.ID, dj.ID, 0.5, 1, "Jumper"            ' (100-40)/120 = 0.5 -> T1 (topo) do DJ1: vertical
Set g  = cad.AddItem(se.ID, "Generator") : g.Name = "G1" : g.X = 60 : g.Y = 25
Set dg = cad.AddItem(se.ID, "Breaker") : dg.Name = "DJ_G" : dg.X = 100 : dg.Y = 45 : dg.Rotation = 90
cad.Connect dg.ID, bar.ID, 2, 0.5, "Jumper"
Set j = cad.Connect(g.ID, dg.ID, 1, 1, "Jumper")       ' G1 (60,25) e T1 do DJ_G (100,35) nao alinham...
Set v = cad.AddItem(j.ID, "Vertex") : v.X = 100 : v.Y = 25   ' ...vertice no canto: angulo reto
se.CanvasLeft = 0 : se.CanvasTop = 0 : se.CanvasRight = 200 : se.CanvasBottom = 260
```

### Terminais (`Side1`/`Side2` do `Connect`)
Enum `PowerTerminalSide`: **1/2/3** (0 = None). Modelo elétrico (gira em torno de **busbars/nós** — equipamentos conectam seus terminais às barras):

| Tipo | Terminais |
|------|-----------|
| 2 terminais (T1/T2): `Breaker`, `Switch`, `Fuse`, `Recloser`, `LineSegment`, `Transformer2W` (primário/secundário) | 2 |
| `Transformer3W` (3 enrolamentos) | 3 (T1/T2/T3) |
| `Busbar` | nó de conexão (várias ligações) |
| `Load`, `Generator`, `Capacitor`, `Reactor` | conectam a uma busbar (1 ponto) |

> Props de terminal usam `PowerTerminalSide` (ex.: `TapTerminal`/`LoadTerminal` do trafo, `SourceBreakerTerminal` do feeder). Posicionamento/rotação: `.X`/`.Y`/`.Rotation`/`.Size`/`.DisplayX`/`.DisplayY`, canvas (`CanvasRight`/`CanvasBottom`/`CanvasLeft`/`CanvasTop`) — ✅ **confirmados empiricamente** (script de teste Power).

> 🟢 **Sincronizar de Base de Dados Externa preserva o `Feeder.SourceBreaker`** preenchido à mão quando os dados do ModelDriver não o trazem (nenhum ModelDriver em produção o preenche). Até a correção (≥ 7.0.616) o sync zerava o campo para "(Não definido)" sempre que alterava qualquer outra propriedade do Feeder.

> 🔴 **Atribuição RECUSADA no CAD — até o 7.0.669, feche o `PowerConfig` depois de uma recusa.** Ex.:
> `Feeder.SourceBreaker = "<GUID de item que não existe>"` é recusado com **`0x8004FB01`** (certo), mas até o 7.0.669
> o pedido recusado ficava pendente na instância do CAD e era reexecutado a cada escrita seguinte: **toda**
> atribuição posterior no EDB (`ShortName`, `System.FontSize`, até o próprio `SourceBreaker` com ID válido) falhava
> com o mesmo `0x8004FB01`, também na grade de propriedades e no *Editar Visualização Esquemática*. Nesses builds,
> fechar o `PowerConfig` (descarta o CAD) limpa o estado. **A partir do 7.0.670** a recusa não deixa resíduo: a
> escrita válida seguinte grava, inclusive depois de recusas seguidas, de reobter `cfg.CAD` e de salvar/reabrir o
> Domínio. Valores barrados **antes** do CAD (GUID malformado, `""`, `SourceBreakerTerminal = 0`, `Name = ""`, erro
> `0x80004005`/5) nunca tiveram esse efeito. Mesmo comportamento no Water → [`elipse-water`](../elipse-water/SKILL.md).
>
> ⚠️ **Valide o ID antes de atribuir** (medido no 7.0.669 e no 7.0.675): `Feeder.SourceBreaker` **aceita** o ID de
> um Transformador de Distribuição, e `Feeder.Substation` com GUID inexistente é recusado (`0x8004FB01`) mas **zera
> o `SourceBreaker`**, e isso persiste.

### `IPowerModelItem` — props comuns dos itens do modelo
A base `IPowerModelItem` (herdada pela maioria dos equipamentos do CAD) expõe, confirmado via typelib:

| Propriedade | Papel |
|-------------|-------|
| `ID` | identificador único (GUID), atribuído pelo sistema |
| `Note` | nota de operação do item |
| `ShortName` | nome abreviado |
| `StrokeColor` / `StrokeColorDeEnergized` | cor de traço energizado / des-energizado (**ECO_COLOR**); `StrokeColorDeEnergizedUserDefined` desacopla as duas |

- ✅ **`.X`/`.Y`/`.Rotation`/`.Size`/`.DisplayX`/`.DisplayY`/`.Name`/`.FontSize`/`.Comment` CONFIRMADOS via script de teste Power** — mesmo NÃO aparecendo em `IPowerModelItem` na typelib (a base só tem ID/Note/ShortName/StrokeColor*); vivem na camada EDB (ex.: `IEDBTypeBase.Name`). Funcionam para Substation/Feeder/Busbar/Breaker/Switch/Transformer/Generator/Capacitor/Fuse/etc.
- **`PowerProtectionDevice` NÃO é item de modelo** — `IPowerProtectionDevice : IDispatch` (sem base `IPowerModelItem`): **não tem `ID`/`Note`/posicionamento**. Seus membros são `ProtectionType`, `ElectricalPhase` (enum `PowerElectricalPhase`), `Acronym`, `Caption`, `ProtectionMode`/`ProtectionOperate` (R/O), `Config`, `GetMeasurement`.

### Props de equipamento confirmadas via script de teste (✅ empírico)
- **Comuns** (Substation/Feeder/Busbar/Breaker/Switch/Trafo/Gerador/Capacitor/Fuse…): `Name`, `Size`, `X`, `Y`, `Rotation`, `DisplayX`, `DisplayY`, `FontSize`, `Comment`, `CanvasTop/Bottom/Left/Right`. **Feeder** também tem `ShortName`.
- **Busbar:** `Size` = comprimento da barra (escala a barra).
- **Switch/Breaker/Recloser:** `NormalState` (`EdbSwitchState` 0=Open/1=Closed), `State` (0/1), `RemoteControlType` (`EdbRemoteControlType` 0/1/2).
- **Fuse:** `RemoteControlType` (0=None/1=Monitored/2=Controlled — confirmado pelos asserts do teste).
- 🔴 **Quem DEFINE a tensão nominal:** `EDBGEN`, `EDBTRANSF2W`, `EDBTRANSF3W` e o `EDBINVERTER` (≥ 7.0.604; ver **Inverter** abaixo) têm `BaseVoltage*` **gravável**. **Todos os outros equipamentos HERDAM** a tensão do circuito em que estão conectados (Recloser/Switch/Fuse/Breaker…): a propriedade **aparece**, mas é somente-leitura. Não generalize “tem a propriedade ⇒ é gravável” — e o `DISTTRANSFORMER` é o **híbrido** (define só o terminal de baixa; ver abaixo).
- **Generator:** `BaseVoltage` (>0).
- **Transformer2W:** `BaseVoltage1`, `BaseVoltage2`, `TapTerminal`, `NominalApparentPower`, `TapLowPosition`,
  `TapHighPosition`, `TapNeutralPosition`, `TapPosition` (medido no 7.0.699; nomes fora desses dão `0x1B6`).
- **Transformer3W:** `BaseVoltage1/2/3`, `TapOnTerminal1/2/3` (bool), `TapHighPosition1/2/3`, `TapLowPosition1/2/3`, `TapNeutralPosition1/2/3`, `TapPosition1/2/3`, `TapStepVoltageIncrement1/2/3`.
- **Inverter** (≥ 7.0.604; em versão liberada a partir do 7.0.627): `BaseVoltage1` (terminal **CC** = Terminal1), `BaseVoltage2` (terminal **CA** = Terminal2) e `Efficiency`, todas get+put. A `BaseVoltage` antiga continua existindo como alias `nonbrowsable` de `BaseVoltage2`. No **modelo** o `0` é aceito (= terminal ainda não conectado); no objeto de dados o mesmo `0` é recusado (ver `PowerInverter` na seção dos data objects). ✅ Medido no Power x64 7.0.640 (24/24).
- **DistributionTransformer** (dentro de Feeder): cria filhos automaticamente ao ser adicionado (ex.: `.Count = 8`).
  🔴 **`BaseVoltage1` é SOMENTE-LEITURA** — a tensão nominal do terminal de **ALTA** é **herdada do circuito** (mesmo design de Recloser/Switch/Fuse). Escrita por script é **rejeitada (erro `1B6`/438) e o valor NÃO persiste**; na Lista de Propriedades do CAD aparece como **display cinza** (≥ **7.0.517** — antes era uma Combobox que aceitava o valor e o **revertia ao clicar fora**, dando a impressão de ter gravado). **`BaseVoltage2`** (terminal de **BAIXA**) **é editável e persiste**; **`BaseVoltage3`/`ConnectionType3` NÃO existem** neste equipamento de 2 terminais (leitura → **`1B6`**).
- 🔑 **A helpstring passou a discriminar a direção (≥ 7.0.586).** Propriedade **get-only** começa por `Returns …`; **read-write**, por `Returns/sets …`. Antes do fix as 21 EDB somente-leitura anunciavam `Returns/sets` e **mentiam** para quem lia a Lista de Propriedades ou a documentação de scripts (regressão da padronização em massa de helpstrings). ✅ **Verificado no Elipse Power x64 7.0.614, por typelib** (`LoadTypeLibEx` + `ITypeInfo::GetDocumentation` sobre o `Power.e3` do `Bin\` instalado — a **mesma fonte** que a Lista de Propriedades consome): **0 de 503** get-only com `Returns/sets`, contra **1.492 de 1.537** read-write que o mantêm, inclusive o próprio `BaseVoltage` de `IEDBGEN`/`IEDBWINDTURBINE`/`IEDBINVERTER`/`IEDBPHOTOVOLTAICARRAY`. ⚠️ **É indício, não contrato:** *get* e *put* **compartilham o memid** e a helpstring vem idêntica nos dois — quem discrimina o par é a **ausência de `propput`**, nunca o texto. Para saber se dá para escrever, o teste continua sendo escrever (e ver o `1B6`/438).
- **WindPowerPlant / PhotovoltaicPowerPlant:** podem ser criados via `objSystem.AddItem(...)` (além de file-level `CreateFile`) e recebem `Fuse`/`Inverter`/etc. como filhos via `cad.AddItem(ppId, "Fuse")`.

## Estudos elétricos (`IPowerStudy`)
Base `IPowerStudy` expõe **só `ScanTime` e `Enabled`** (corrigido via typelib — `DriverFile` **NÃO** está na base; ele vive no estudo **`ExternalReader`**/`IExternalReaderStudy`). Tipos de estudo (todos `: IPowerStudy`):

| Estudo | Coclass | Papel |
|--------|---------|-------|
| `TopologyProcessor` | `TopologyProcessorStudy` | processamento de topologia |
| `ExternalReader` | `ExternalReaderStudy` | lê modelo externo — é quem tem `DriverFile` |
| `LoadShedding` | `LoadSheddingStudy` | corte seletivo de carga (subsistema dedicado abaixo) |
| `PowerFlow` | `PowerFlowStudy` | fluxo de potência |
| `StateEstimator` | `StateEstimatorStudy` | estimador de estado |
| `SelfHealing` | `SelfHealingStudy` | restauração automática (Self-Healing) |
| `DistLoadModelling` | `DistLoadModellingStudy` | modelagem de carga distribuída |

> 🔑 **Erro do PslEngine no log com nome (≥ 7.0.650):** `PslEngine startup failed - error(80040207)
> PSL_E_LICENSELIMIT`. Os 35 códigos próprios do PslEngine saem com o nome simbólico `PSL_E_*` ao lado do hex
> (os 6 que reaproveitam HRESULT padrão, como `E_FAIL`/`E_INVALIDARG`, saem com o nome padrão). Medidos:
> `PSL_E_LICENSELIMIT` (licença insuficiente), `PSL_E_DATAACCESSNOTEDB` (arquivo que não é modelo),
> `PSL_E_DATAACCESSDATABASECORRUPT` (modelo truncado), `PSL_E_ELEMENTNOTFOUND` (modelo ausente ou em uso por outro
> processo). ⚠️ Um `Err.Raise vbObjectError+n` de usuário na mesma faixa também aparece como `PSL_E_*` (ex.:
> `vbObjectError + 519` → `PSL_E_LICENSELIMIT`). Para ler o log: `eeLogExport -s <arquivo.etl> -d <saida> -qn`.
> Em modo **demo** o limite é de **20 elementos**: um EDB maior não sobe e dá `PSL_E_LICENSELIMIT`
> (*"needed (83) but (20) present"*).

> ℹ️ **Self-Healing com pausa no meio da rodada de diagnóstico:** até o 7.0.658, um gatilho que pausava a
> simulação no meio de uma rodada (ex.: religamento de um alimentador indo a lockout) podia deixar o estudo sem
> retomar (sem *End of simulations*) e a parada do Domínio sem concluir; o contorno era encerrar o `PslEngine.exe`.
> A partir do 7.0.659, cada pausa sai com *Scheduling to unpause*, a rodada fecha com *End of simulations* e a
> parada do Domínio é limpa.

> 🔴 **Estimador de Estados com várias cargas no mesmo nó.** A partir do **7.0.682**, cada carga estimada fica igual
> à própria medida (P, Q e V, qualidade 192), também com três cargas no nó, com as proporções invertidas e com
> `DistLoad`. O gerador fornece −(soma das cargas) − perdas, e mudar uma carga e voltar ao valor original reproduz o
> resultado inicial (medido no Power x64 7.0.689). **Até o 7.0.681**, não ligue mais de uma carga ao mesmo nó, porque
> a potência estimada de cada uma não acompanha a sua medida de entrada: crie vários `DistTransformer`/`DistLoad` no
> terminal de maior carregamento.

> 🔑 **Falha interna numa chamada COM encerra o PslEngine, e o E3Run o recria (a partir do 7.0.670, PSL
> 2.10.0.22).** O PslEngine não captura mais exceções dentro de chamadas COM. Uma falha lá dentro (access violation,
> divisão por zero, exceção C++, stack overflow…) **termina o processo**: o chamador recebe **`0x800706BE`**
> (*RPC_S_CALL_FAILED*), o Windows registra o **evento 1000** (*Application Error*) de `PslEngine.exe` com o código
> real da exceção, e o **E3Run recria o PslEngine** (~22 s no Power, ~1 s no Water) e os estudos voltam a calcular;
> o `/Stop` do Domínio segue limpo. Exceção tratada dentro do PslEngine não encerra nada. Até a PSL 2.10.0.21 a
> mesma falha voltava como **`0x80010105`** (*RPC_E_SERVERFAULT*) com o processo vivo. O `PslEngineLib.dll`
> carregado no E3Studio (PowerCAD/WaterCAD) segue a mesma regra. **Diagnóstico:** PslEngine que reinicia sozinho +
> evento 1000 é a falha real aparecendo, não um problema do watchdog; o código do evento é o ponto de partida.
> Medido no Power x64/x86 e no Water x64 7.0.675.

> 🟢 **Desativar o `PowerConfig` com uma chamada do PslEngine em andamento (a partir do 7.0.691).** Se o
> `PowerConfig` é desativado (`Deactivate`, ou o Domínio parado) enquanto o PslEngine está numa chamada de saída para
> o E3 (`OnMeaChanged`/`OnSelfHealingEvent`), o log registra *"COM subscriber disconnected (-2147417848)"*
> (`RPC_E_DISCONNECTED`, `0x80010108`), o motor segue rodando e a parada do Domínio é limpa: é uma mensagem
> informativa. Até o 7.0.690, na mesma situação o motor podia encerrar, com *"Disconnecting... critical failure
> (-2147417848)"* no log.

> 🟢 **Desarme descoordenado a montante do gatilho (a partir do 7.0.655).** Se um equipamento a montante do
> religador do gatilho também abre pela mesma falta, até então a análise falhava com
> `SelfHealingResultStateChangeJustBeforeContigency` (resultado **-19**). Agora essa abertura é tratada como
> **possivelmente causada pela mesma falta**, e a análise segue, quando ela atende a **três** condições:
> 1. vem com disparo de `*ProtectionOperate` de uma proteção `*Overcurrent` ou `*TimeOvercurrent` **do próprio
>    equipamento** (o tipo e a fase da medida não importam);
> 2. 🔴 a medida **`*ProtectionMode` dessa proteção está em 1** durante a atuação, o que exige **fonte configurada**
>    na medida `ModoProtecao` do modelo. Proteção sem essa fonte é ignorada, mesmo com o `*ProtectionOperate = 1`
>    chegando ao PslEngine no mesmo instante da abertura;
> 3. é simultânea, dentro de **`UncoordinatedTripToleranceMs`**, a uma abertura do ciclo de religamento do gatilho.
>
> `UncoordinatedTripToleranceMs` é propriedade do `SelfHealingStudy` (LONG, default **0 = detecção desligada**).
> Valor negativo dá `E_INVALIDARG` (erro 5 no VBS), e escrever com o estudo ativo dá `E3_E_OBJECT_ACTIVE`
> (`0x8004F014`). O log do PslEngine registra a tolerância vigente (*Uncoordinated trip tolerance is (…ms)*) e
> classifica a abertura a montante:
>
> | linha no log | resultado |
> |---|---|
> | *possibly due to protection miscoordination; measurements from their first trip onwards will be ignored* | análise segue |
> | *possibly due to a different fault* (fora da janela) | -19 |
> | *opened without protection operation* (sem proteção, ou `*ProtectionMode` diferente de 1) | -19 |
>
> Com a tolerância em 0, os mesmos cenários dão -19 ou -29 e nenhuma classificação aparece. Medido no Power x64
> 7.0.668 (PslEngineLib 2.10.0.21).

> 🟢 **Tolerância para corrente a jusante maior que a montante (a partir do 7.0.697, PslEngineLib 2.10.0.26).** Na
> análise de um gatilho o Self-Healing exige que a corrente de cada equipamento não seja menor que a soma das
> correntes a jusante (distribuição radial); senão a análise falha com `SelfHealingResultInvalidPreFaultState`
> (resultado **-7**). Medidas atualizadas em ritmos diferentes (ex.: disjuntor da SE atualizado com frequência e
> religadores a jusante só de hora em hora) produzem esse excesso sem haver geração distribuída. A propriedade
> **`AllowedExcessDownstreamCurrentAmps`** do `SelfHealingStudy` (em A) define quanto excesso é ignorado.
> - default **0** = comportamento anterior, e Domínio antigo lê 0; aceita de 1 a 2147483647; valor negativo dá
>   `E_INVALIDARG`; escrever com o estudo ativo dá `E3_E_OBJECT_ACTIVE`; persiste ao salvar e reabrir;
> - 🔴 **limite estrito:** só é tolerado excesso **menor** que a tolerância. Com 8 A de excesso, as tolerâncias
>   0 A, 7 A **e 8 A** dão -7; 9 A e 20 A deixam a análise seguir e manobrar;
> - dentro da tolerância, o log do PslEngine registra *"Replacing demand ... by 0W due to negative demand within
>   tolerance"*.
>
> Medido no Power x64 7.0.700.

- **`SelfHealing.CurrentEventID`** (a partir do 7.0.708): somente leitura, em execução. Devolve o GUID do evento em
  andamento como texto, com chaves (`{XXXXXXXX-...}`), o mesmo gravado na tabela de Eventos; **sem evento, devolve `""`** (não
  0). Serve para o script de comando saber a que evento o comando pertence.
  - Vale do disparo até o fim do evento, inclusive na estabilização e na análise, com ou sem solução. Eventos simultâneos
    ficam em fila, um por vez. É limpo se o estudo parar ou o motor cair, e funciona sem gravação em banco.
  - 🔴 No fim do evento, a medida `*SelfHealing` do comando volta a **3** (neutro) **depois** da troca do id: o script deve
    tratar só 0 (abrir) e 1 (fechar), senão associa o 3 ao evento seguinte.
  - Medido no Power x64 7.0.721.
- **`SelfHealing` (`ISelfHealingStudy`)** tem ~20 props de config (confirmado via typelib): `Logging`, `DBServer` (BSTRDBLINK p/ o DBServer), descarte (`EnableDiscard`/`DiscardInterval`/`DiscardTimeUnit`/`VerificationInterval`/`VerificationUnit`/`EnableBackupTable`/`BackupDiscardInterval`/`BackupDiscardTimeUnit`), `TableName` (prefixo das tabelas de Eventos/Triggers), diagnóstico (`DiagnosticsEnable`/`DiagnosticsInterval`), `TriggerTimeTolerance` (s), `StabilizationInterval` (ms — estabilização após mudança topológica), `TriggerAnalysisTimeout`/`FeedbackTimeout`/`MaximumReclosingInterval` (s), `CandidatesStrategy` (enum `PowerCandidatesStrategy`), `ProtectionStartWindow` (s), `OutputTimestampSource` (enum `PowerOutputTimestampSource`), `CheckCableOverloadEnabled`. `DiscardTimeUnit`/`VerificationUnit`/`BackupDiscardTimeUnit` usam `DBTimeUnit` (0=Hora/1=Dia/2=Mês/3=Minuto).

- 🟢 **Desde 7.0.584 o descarte do Self-Healing é de DOIS GRUPOS** — a lista acima, sozinha,
  sugere um descarte único, e não é mais. Três props novas: `DiagnosticDiscardInterval`,
  `DiagnosticDiscardTimeUnit` (`DBTimeUnit`) e `DiagnosticEnableBackupTable`.

  | grupo | tabelas | idade | mover p/ backup |
  |---|---|---|---|
  | **eventos** (atuações reais) | `<Prefixo>_Events`, `_Steps` | `DiscardInterval`/`DiscardTimeUnit` | `EnableBackupTable` |
  | **diagnósticos** (simulações) | `<Prefixo>_Simulations`, `_ClosedLoops`, `_ClosedLoopItems` | `DiagnosticDiscardInterval`/`DiagnosticDiscardTimeUnit` | `DiagnosticEnableBackupTable` |

  **Continuam COMPARTILHADOS** pelos dois grupos: `EnableDiscard` (liga/desliga tudo),
  `VerificationInterval`/`VerificationUnit` (com que frequência o descarte roda) e
  `BackupDiscardInterval`/`BackupDiscardTimeUnit` (retenção do backup). ⚠️ Não confunda o grupo de
  diagnósticos com `DiagnosticsEnable`/`DiagnosticsInterval`, que são outra coisa (ligar as sessões de
  diagnóstico e o intervalo entre elas).
  - **Compatibilidade:** estudo novo nasce com os diagnósticos herdando os defaults dos eventos
    (`Interval=1`, `Unit=2` Mês, backup desligado) ⇒ projeto antigo **não muda** de comportamento.
  - 🔴 **A validação da retenção do backup é POR GRUPO EM BACKUP:** `BackupDiscardInterval` tem de
    **exceder** o descarte do **grupo que está indo para backup**. Com eventos em 12 meses e backup de
    eventos ligado, 5 meses é **recusado (`Err 0x5`)** e 24 meses é aceito; com só os diagnósticos em
    backup, a exigência passa a ser sobre a idade **dos diagnósticos** (é por isso que, no cenário
    eventos=3 h / diagnósticos=1 mês, um backup de 6 h passou a ser válido).
  - ⚠️ **Pré-requisito para exercitar em runtime:** hardkey com licença de Power **e** de "Disjuntores e
    Religadores da Autorrecuperação". Sem ela o estudo é desabilitado na ativação do Domínio
    (`Self-Healing license unavailable! Self-Healing study disabled`) e não há descarte nem geração de
    sessões — **parece falha, é ausência de licença**.
  - 🔴 **Trocar a hardkey com o E3Server no ar:** o serviço só relê a chave quando reinicia, e o
    `Restart-Service E3Server` pode ser recusado ("cannot be stopped") (medido no Power e no Water 7.0.675). O que
    funciona: encerrar o processo `E3Server`, dar `Start-Service E3Server` e responder **Não** à caixa da bandeja
    *"O E3 Server foi parado. Deseja fechar o E3 Admin?"*. Sem isso, o próximo `E3Admin /Stop`/`/Start` vira a
    bandeja e não termina (ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)). Por script:
    `WM_COMMAND` com `IDNO` (7) para a caixa. Com a hardkey de outro produto (ex.: Water), o Power fica em modo demo:
    o `/runscript` é recusado e o PslEngine não sobe.
  - 🔎 A política **efetiva de cada tabela** sai no log na geração/abertura — ver
    [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) → *Retention*.

  > ✅ **Verificado no 7.0.610** (Power x64 PTB): as três props existem e respondem (`Err 0x0`); as
  > idades e as flags persistem **independentes** após Salvar/fechar/reabrir; e num run de ~3,5 min com
  > diagnósticos em 5 min as duas tabelas de eventos ficaram **intactas** (2 e 23 linhas) enquanto as três de
  > diagnóstico foram descartadas (556→10, 175→24, 837→247).

## ⚡ LoadShedding / Self-Healing (subsistema Power-específico)
Power tem um subsistema dedicado de **corte seletivo de carga** (load shedding) usado em automação de energia/Self-Healing — com documentação própria (Manual de Load Shedding + tutorial Self-Healing). 14+ interfaces:
- `ILoadSheddingStudy : IPowerStudy` — `SpinReserveMode` (enum `PowerSpinReserveMode`), `UsePositiveFlowIn`.
- `ILoadSheddingScenarioConfig` — `Enabled`, `ValidOutput` (cenários).
- `ILoadSheddingLoadReliefEvent` — `AmountToShed`, `AmountType` (`PowerAmountType`), `UnitPrefix` (`PowerUnitPrefix`).
- `ILoadSheddingEvents` / `Force` / `ForcedLoad` / `SwitchEvent` / `Data` / `ScenarioData` / `LoadData` / `CommonData` (+ variantes Scenario).

> Os métodos `ImportToScreen` (Types bitmask 1 Subest/2 Alim/4 Eólico/8 Solar/16 BESS — o bit 16 **não** é Views; Visões Esquemáticas vão por `ImportViewsToScreen`/`SyncSchematicViews`) e `SyncDataObjects` foram criados justamente p/ projetos Self-Healing.

## Enums confirmados
- **`PowerCommandAction`**: `0`=caNone, `1`=Operate, `2`=Select, `3`=Cancel (usado em `OnCommand` e `PowerCommandUnit.ActionInProgress`).
  - **A partir do 7.0.690** o `PowerCommandUnit` pode ser comandado por **cliente OPC UA externo**: `Operate`/`Select`/`Cancel`/`Abort` viram métodos do Servidor OPC UA do E3. Opção do Domínio "Expor operações dos comandos (Power/Water)" e objeto exposto **com escrita**. Detalhes em [`elipse-ua-server`](../elipse-ua-server/SKILL.md).
  - **Select automático exige `OnSelect` (a partir do 7.0.685; medido no Power x64 7.0.691).** Numa conversão com
    Select automático antes do `Operate` e **sem** script `OnSelect`, todo `Operate` é recusado com "O script do
    comando não foi definido.", sem rodar o `OnOperate` e sem deixar o comando em andamento. Vale para o método por
    script, para o botão Operar da janela de comandos do Model Explorer e para o método OPC UA. **Até o 7.0.684**,
    com Select automático, defina sempre um `OnSelect` (mesmo que só aceite) ou desligue o Select automático na
    conversão. No Water vale o mesmo, com as mesmas versões: ver [`elipse-water`](../elipse-water/SKILL.md).
- Comparação (genérica): `coEqualTo=0`/`coNotEqualTo=1`/`coLessThan=2`/`coGreaterThan=3`/`coLessThanOrEqualTo=4`/`coGreaterThanOrEqualTo=5`.
- **`PowerConnectionType`** (enrolamento de transformador): `ctDelta=0`/`ctWyeGrounded=1`/`ctWye=2`. Usado também por `ConnectionType1/2` do `EDBDISTTRANSFORMER` — lá o `ConnectionType3` devolve **`1B6`** (não existe em equipamento de 2 terminais).
- **`EdbSwitchState`** (`NormalState` de Switch/Breaker/Recloser/SwitchFuse): `ssOpen=0`/`ssClosed=1`.
- **`EdbRemoteControlType`**: `rctNone=0`/`rctMonitored=1`/`rctControlled=2`.
- **`PowerSpinReserveMode`** (`LoadSheddingStudy.SpinReserveMode`): `srmMostPowerfulGenerator=0`/`srmIslandGenerators=1`.
- **`PowerAmountType`**: `atPercent=0`/`atAbsolute=1`.
- **`PowerUnitPrefix`** (⚠️ **valores NÃO contíguos**): `upNone=0`/`upKilo=3`/`upMega=6`/`upGiga=9`.
- **`PowerElectricalPhase`**: `epNone=-1`/`epABC=0`/`epA=1`/`epB=2`/`epC=3`/`epNeutral=4`/`epAB=5`/`epBC=6`/`epCA=7`/`epDevice=8`.
- **`PowerCandidatesStrategy`** (Self-Healing): `csOriginal=0`/`csOptimized=1`.
- **`PowerOutputTimestampSource`** (Self-Healing/StateEstimator): `otsMostRecentInput=0`/`otsLocalDateTime=1`.
- Tipos de proteção: nomes confirmados; valores numéricos a extrair sob demanda do Manual de Scripts.

## design-time vs runtime
`PowerConfig`/`PowerCAD` são **config no projeto** → scriptáveis em **design-time** (para modificar e inspecionar o modelo EDB por script em tempo de configuração). Diferente de `[?Server]` (runtime-only).

## Criar por script — `CreateFile` (✅ Manual de Scripts do Power)
Objetos Power file-level (EcoFiles), além dos 14 do E3 (tabela completa em [`elipse-project-installer`](../elipse-project-installer/SKILL.md)):

| Objeto | `ClassName` |
|--------|-------------|
| Configuração do Power | `Power.PowerConfig` |
| Alimentador | `Power.PowerFeeder` |
| Subestação | `Power.PowerSubstation` |
| Linha de Transmissão | `Power.PowerTransmissionLine` |
| Parque Eólico | `Power.WindPowerPlant` |
| Planta Fotovoltaica | `Power.PhotovoltaicPowerPlant` |

```vb
Application.CreatePRJ "AppPower"
Application.CreateFile "AppPower", "Power.PowerConfig",    "ConfiguracaoPower", , False, False
Application.CreateFile "AppPower", "Power.PowerSubstation","SE_Principal",      , False, False
' equipamentos INTERNOS (breakers/trafos/etc.) -> PowerConfig.CAD.AddItem(idSE, "Breaker") [Type SEM prefixo]
```
> **Contêineres** (Alimentador/Subestação/Linha/Parque/Planta) + `PowerConfig` = file-level (`CreateFile`). **Equipamentos internos** = `CAD.AddItem`.

## Duas camadas: modelo EDB (CAD) × data-objects nas Pastas do Power

O equipamento existe em **duas camadas**:
1. **Modelo elétrico EDB** — via `PowerConfig.CAD` (seção acima). **Pré-requisito: `cfg.ModelFile` setado ANTES de tocar no `CAD`** — `"x.edb"` no Power (`Water` usa `"x.wdb"` no `WaterConfig`). Sem ModelFile, `cfg.CAD`=E_FAIL com o diálogo *"Modelo Elétrico Não Informado — informe o nome do arquivo na propriedade ModelFile"*. É a **fonte da verdade** do modelo (`IEDB*`, IDs GUID, `Type` sem prefixo).
2. **Data-objects nas Pastas do Power** (Subestações, Alimentadores, Linhas de Transmissão, Parques Eólicos, Parques Solares) — a estrutura de dados do lado servidor, com as coclasses **prefixadas** `Power*` (`PowerSubstation`/`PowerBreaker`/`PowerAnalogMeasurement`/…) = as **103 classes do `Power.e3`**.

**🟢 Caminho feliz (≈90% das aplicações):** modela-se no **CAD** (ou importa-se de um sistema externo para o CAD), e então **`PowerConfig.SyncDataObjects([OnlyExisting],[Quiet])`** gera/sincroniza os data-objects nas Pastas. É o fluxo **canônico** (ver seção "🔴 Geração / sincronização por SCRIPT" acima; `SyncDataObjects` também é scriptável). Em seguida `ImportToScreen` leva às Telas.

### 🔑 `SyncDataObjects` NÃO basta — as medidas nascem SEM entrada de estudo

🔴 **Medida criada por `AddObject` ou pelo Sync vem com `StudyInputSource = -1` (`stNone`)** e sem o conjunto de
fontes correto: o **PowerEngine não recebe nada** e a aplicação fica com todos os estudos **vazios**, parecendo
completa. Medido numa app com 1.000.000 de medidas: **todas** as de `AddObject` com
`StudyInputSource = -1`; só as ~55.113 de posição auto-criadas nasciam corretas. **É a diferença entre instalar
um Power por script e instalar um Power que funciona.**

**A peça que fecha o fluxo — `AddDefaultMeasurements` (≥ `7.0.611`)**, o *Adicionar Medidas Padrão*
do menu de contexto do Organizer, agora por script:

| item | valor — ✅ medido na **typelib do `Power.e3` instalado** (7.0.617/618) |
|---|---|
| assinatura | `obj.AddDefaultMeasurements(StudyType)` — **1 parâmetro, 0 opcionais**, memid **`0x20D`** |
| onde vive | `IPowerModelItem`, a base comum dos data objects — presente em **53 interfaces** (contêineres **e** equipamentos) |
| **ausente em** | 🔴 **o `PowerConfig` NÃO tem o método** — não existe chamada única para o modelo inteiro; entre por um contêiner do topo |
| enum | `PowerStudyType`: `pstTopologyProcessor`=0 … `pstExternalReader`=6 (os 7 estudos) |
| recursividade | aplica-se ao objeto **e, recursivamente, aos filhos** — chamar no contêiner cobre a árvore abaixo; a chamada direta em cada equipamento **depois** não adiciona mais nada |
| idempotência | reexecutar **não** duplica medidas |
| gate de contexto | 🔴 **só no Power Studio** — fora dele `E3_E_NOT_ALLOWED` (**`0x8004F018`**), `Err.Description` = *"Esse método só é disponível no Power Studio."* É o **mesmo gate `IsConfigVM()` do `SyncDataObjects`** (seção acima) |
| cancelamento | a janela de progresso tem *Cancelar* → o script recebe `E3_E_OPERATION_CANCELED` (**`0x8004F001`**) e **o modelo fica com o que já foi inserido** (parcial — não desfaz). ⚠️ Aqui o `Err.Description` vem **VAZIO**, diferente do gate |
| entrada inválida | tipo de estudo `99` e `-1` são recusados sem adicionar nada |

```vb
' fluxo canônico COMPLETO (design-time, Power Studio)
cfg.SyncDataObjects False, True            ' False = CRIA os data objects
Set raiz = Application.GetObject("SE1")    ' um contêiner do topo
raiz.AddDefaultMeasurements 1              ' 1 = pstPowerFlow — recursivo na árvore abaixo
Application.SaveAll
cfg.ImportToScreen -1, False, True, True
```

⚠️ **A barra de progresso deste comando nasce ATRÁS da janela de *Scripts em Execução*** — um clique real cairia
na janela de cima. Vale saber para quem for reproduzir à mão: a barra pode simplesmente não estar visível.

✅ **Validado em `Elipse Power x64 7.0.618`: 32 verificações, 0 falhas.**
📌 Até o 7.0.706, o **Water** não tem `AddDefaultMeasurements` (`0x1B6`).

### Estação Meteorológica nos data objects: Área e contextos próprios (a partir do 7.0.663; mudança incompatível)

O data object da Estação Meteorológica (`WindWeatherStation`, nos parques eólico e solar) mudou no **7.0.663**:

| | até 7.0.662 | a partir do 7.0.663 |
|---|---|---|
| `IsAlarmArea` | Falso, sem opção | nasce **Verdadeiro** (estação é Área, como a Turbina Eólica) |
| `Context("Device")` de um filho (medida, pasta, tag) | **pulava a estação** e devolvia o **parque** | devolve a **estação** |
| contextos atendidos pela estação | nenhum | `WindWeatherStation`, `WeatherStation`, `Device` e `Area` (este só com `IsAlarmArea = Verdadeiro`); o nome não diferencia maiúsculas |
| Pasta de Dados (`DataFolder`) dentro dela | recusada | **aceita** (também pelo menu *Inserir* do Organizer) |

- O que a estação não atende sobe ao pai: `Context("WindPowerPlant")` dá o parque, e um contexto inexistente
  (`"Breaker"`) dá `0x80004005`. Com `IsAlarmArea = Falso`, `Area` sobe ao parque e `Device` continua na estação.
- Nos links vale o mesmo: `@(Device).ShortName`, `@(WeatherStation)` e `@(WindWeatherStation)` resolvem para a
  estação, também dentro de XObject instanciado na pasta dela.
- Como Área, a estação conta os próprios alarmes (`ActiveAlarms`, `ActiveNACKAlarms`, `Alarm`). Estação não-Área não
  tem contador (`ActiveAlarms` nulo, qualidade 0) e o alarme sobe ao parque.
- `IsAlarmArea` **não muda com o Domínio rodando**: `WriteValue` devolve `False` e o valor fica.
- *Containment* (igual à Turbina): o grupo de Medidas é **no máximo 1, nasce 1, e pode ser apagado**; fonte de alarme
  direto na estação é aceita; tags, outros grupos e equipamentos direto nela continuam recusados.
- `SyncDataObjects` já cria a estação como Área, preserva a pasta do usuário nos re-sincronismos (`OnlyExisting`
  True e False) e respeita um `IsAlarmArea = Falso` escolhido.
- 🔴 **Aplicação gravada antes do 7.0.663:** a estação gravada **sem a chave** abre como **Área**, e um link
  `@(Device)` num filho que antes lia o **parque** passa a ler a **estação**. Revise links por contexto dentro das
  estações ao migrar.

Medido no Power 7.0.668 PTB, em design-time (x64 e x86), em runtime e na GUI.

**🟠 Caminho de baixo nível — `AddObject` direto nos data-objects** (capacidade que **existe e deve funcionar**). Validação empírica no build 7.0.547, revisada no 7.0.681:
- **Equipamento multi-instância → `AddObject` OK** (Err=0, persiste): `PowerBreaker`, `PowerSwitch`, `PowerSwitchFuse`, `PowerTransformer2/3`, `PowerGenerator`, `PowerCapacitor`, `PowerReactor`, `PowerRecloser`, `PowerBay`, `PowerBranch`, `PowerBusBar`, `PowerLineSegment`, `PowerFeederBay`, `PowerMeasuringPoint1T/2T`, `PowerLoad`, `PowerDistributionLoad`, `PowerDistTransformer`, `PowerInverter`, `PowerJunctionBox`, `PowerDcBranch`, `PowerGenericItem`, `PhotovoltaicArray/Bay`, `WindTurbine`, `WindBay`, `WindWeatherStation`.
- 🔑 **Equipamento CC / BESS nos data objects** (a partir do 7.0.605/611): **a partir do 7.0.660 o ClassName leva o
  prefixo `Power*`**, como os demais equipamentos — `PowerDCBreaker`, `PowerDCSwitch`, `PowerDCFuse`, `PowerDCBusbar`,
  `PowerDCMeasuringPoint1T`, `PowerDCMeasuringPoint2T`, `PowerConverter` (✅ confirmado no Power 7.0.681). **Sem
  alias:** o nome antigo falha. 🕰️ Do 7.0.605 ao 7.0.659 eram **sem prefixo** (`DCBreaker`, `DCSwitch`, `DCFuse`,
  `DCBusbar`, `DCMeasuringPoint1T/2T`, `Converter`). `DCConverter` e `Inverter` nunca existiram como classe de dados.
  - O **bay de DADOS é `PhotovoltaicBay`**; o do CAD é `PhotovoltaicPowerBay`.
  - O 2º argumento do `AddObject` é o **Boolean** `Activate`: use `AddObject(Classe, True)` ou
    `AddObject(Classe, True, Nome)`. Um texto no 2º argumento (`AddObject(Classe, "Nome")`) dá `Err=0xD` (Type
    mismatch) em qualquer classe, inclusive no `PowerBreaker`.
  - No **modelo (CAD)** o Type do `AddItem` continua **sem prefixo** (`"Converter"`, `"DCBreaker"`): a troca de nome
    foi só na camada de dados.
  - O par de nomes do Converter engana: no CAD nasce **`Conversor1`** (`IEDBCONVERTER`), nos dados **`ConversorCC1`**.
  - A recusa de containment **muda de código por camada**: `0x8004FB07` no modelo, `0x80004005` no objeto de dados.
  - ⚠️ **Planta Solar com qualquer um desses 6 tipos importa para Tela a partir do 7.0.686.** Em builds anteriores a
    `PowerControls.lib` não tem XControl para eles (`GetElipseX` = `0x80004005`): `ImportToScreen(8)` devolve
    `0x80004005` e não cria nenhuma Tela, e com `-1` nada é importado — importe os outros tipos separadamente. Aplicação
    criada antes precisa da `PowerControls.lib` nova no Domínio.
- 🔑 **Planta BESS nos data objects** (a partir do 7.0.668; ✅ medido no Power x64 e x86 **7.0.695** PTB, em design-time
  e em runtime):
  - **Contêiner:** `Application.CreateFile(Projeto, "Power.BessPowerPlant", Nome, ...)` → nasce **vazio**. Filhos
    por `AddObject`: `BessPowerBay`, `BatteryBank`, `PowerConversionSystem`, `PowerConverter`, `HvacUnit`,
    `FireSuppressionUnit` e os 6 `PowerDC*`. A Planta aceita também `PowerBreaker` (CA) e recusa `PowerBusBar`,
    `PowerLoad` e geração de outras plantas; o Bay BESS recusa outro Bay BESS.
  - **Como nascem:** Banco com `Terminal1`; PCS e Conversor com `Terminal1`/`Terminal2`; HVAC e Supressão só com
    `Measurements`; Disjuntor/Chave/Chave-Fusível CC com T1, T2 e a posição em `Measurements`
    (`PosicaoDisjuntor`/`PosicaoChave`); Barramento CC e PM 1T só T1; PM 2T T1+T2. Todo terminal traz
    `EstadoTerminal`.
  - **Banco de baterias:** `Modules` (`BatteryBankModules`, 0-1, nome fixo) recebe N `BatteryModule`; `Cells`
    (`BatteryBankCells`, 0-1) fica **dentro do módulo** (o banco recusa `Cells` direto) e recebe N `BatteryCell`.
  - **Pastas:** Banco, PCS, Conversor, os 6 CC e o Módulo aceitam `Measurements`, `Commands`, `Interlocks` e
    `Protections` (uma de cada); a Célula aceita `Measurements` e `Protections`; HVAC e Supressão aceitam
    `Measurements`, `Commands` e `Interlocks`, além de N `DataFolder`. Os CC **recusam** as pastas de Descarte de
    Cargas (`LoadSheddingData` e `LoadSheddingCommonData`) e não têm `HasLoadSheddingControl`/`HasSelfHealingControl`.
  - **Defaults:** 0,24 kV nos CC e no banco; PCS/Conversor 0,24 / 0,24 kV e 100 %; PCS com os 8 ratings em 0.
    Tensão 0 ou negativa e eficiência fora de 0..100 são recusadas e o valor não muda. `BaseVoltage` (oculta) é
    alias do terminal 2, como no Inversor. Atenção ao `RemoteControlType` dos manobráveis CC: o valor de nascimento
    pode ser `2`, enquanto o Disjuntor CA nasce com `0`; confira e ajuste.
  - **Catálogo do `PowerConfig`:** medidas analógicas `*BatteryInEnergyAvailable`, `*BatteryOutEnergyAvailable`,
    `*BatteryStateOfCharge` (Wh), `*DCCurrent` (A), `*DCVoltage` (V), e `*DCPower` com o rótulo *"Potência CC"*;
    discretas `*BatteryChargingStatus`/`*BatteryDischargingStatus`. Numa aplicação criada antes do BESS os tipos
    novos aparecem, mas o `*DCPower` mantém o rótulo que estava gravado.
  - ***Adicionar Medidas Padrão*** não acrescenta nada nos CC, banco, conversor, HVAC e supressão; no PCS, o Fluxo
    de Potência cria medidas **só no terminal 2 (CA)**.
  - **Sincronismo** leva do modelo as eficiências, as capacidades do banco, os ratings e tensões do PCS, as tensões
    do Conversor e o estado normal; nós e conectores não viram objeto de dados.
  - **Importação para Telas** (`ImportToScreen 16`) funciona com os equipamentos do BESS a partir do **7.0.686**. A
    `PowerControls.lib` traz os XControls `BatteryBank`, `Converter`, `PCS`, `HVACUnit` e `FireSuppressionUnit`; os
    equipamentos CC usam os mesmos símbolos dos CA (`Breaker`, `Switch`, `BusBar`, `MeasuringPoint1T/2T`,
    `LinkNode`), e a Chave Fusível CC sai com `IsFuse = True`. Medido no 7.0.695 PTB x64 e x86: conectores CC ligados
    aos XControls certos (PCS e Conversor com os dois terminais); Nó Externo CC com o objeto de origem, o ícone e a
    espessura do conector certos; importar **só a Planta BESS, sem sincronizar antes**, cria também a Planta Solar do
    outro lado do Nó CC; reimportar não duplica e um equipamento novo no modelo aparece na Tela; Domínio gravado no
    7.0.659 importa com os XControls certos usando a biblioteca nova. Para o XControl do **PCS**, use a
    `PowerControls.lib` do **7.0.695 ou posterior** (PTB, ENU e ESN): é nela que nome curto, cor e `Orientation` têm
    efeito.
  - 🔴 **Mudança incompatível no `DcBranch` (a partir do 7.0.668):** o Trecho CC declara o contexto **`DCBranch`**
    (antes `Branch`), como os demais equipamentos CC. Revise links e `Context("Branch")` dentro dele.
  - **Runtime:** só o **Processador Topológico** atua nos objetos do BESS. Ele energiza a cadeia
    CA → PCS → CC → banco, respeita as manobras CC e trata o Banco de Baterias como **fonte**. As medidas do Fluxo de
    Potência do PCS ficam sem valor.
- 🔑 **`PowerInverter`: tensão-base por terminal + eficiência** (≥ 7.0.604, helpstrings CC/CA ≥ 7.0.610;
  em versão liberada a partir do 7.0.627 — ✅ medido no Power x64 7.0.640, 24/24):
  - `BaseVoltage1` = terminal **CC**, `BaseVoltage2` = terminal **CA**, `Efficiency` em %. Defaults **0,24 / 0,24 / 100**
    (o 240 do construtor antigo era o erro corrigido).
  - `BaseVoltage` (legada) = **alias de leitura e escrita de `BaseVoltage2`**; não toca o terminal CC. Some da Lista de
    Propriedades (oculta, como já era no Converter e no PCS), mas scripts antigos continuam funcionando.
  - As tensões **recusam `0` e negativos** com **Err 5** (igual a Converter, PCS e `PowerBreaker` — não é novidade desta
    mudança). `Efficiency` aceita 0..100; fora da faixa dá Err 5 e o valor não muda.
  - `SyncDataObjects` leva as **duas** tensões e a eficiência do modelo para os dados, e uma 2ª sincronização atualiza
    o objeto já existente.
  - **Projeto gravado antes do 7.0.604** abre com a tensão CA preservada em `BaseVoltage2`, `Efficiency = 100` e o
    terminal **CC em 0,24 kV** (antes era 0 fixo) — a **cor do terminal CC muda**, sem exigir intervenção.
- 🟢 **Lista de níveis de tensão do PowerConfig na tensão-base (a partir do 7.0.692).** `BaseVoltage1`/`BaseVoltage2`
  de **PCS**, **Conversor CC** e **Inversor** (no Modelador Elétrico e nos objetos de dados) e `BaseVoltage` do
  **Arranjo FV** (no Modelador) são `DBLBASEVOLTAGE` na typelib: a janela de Propriedades do Studio e a do Modelador
  mostram a **lista suspensa** dos níveis do PowerConfig, igual à do Disjuntor e do Gerador. Até o 7.0.691 eram
  `double` (campo numérico sem lista: digite um valor cadastrado no PowerConfig). `DBLBASEVOLTAGE` é um `double`:
  **script não muda** (valor `Double`; valores fora da lista continuam aceitos, sincronizados e persistidos). A
  `Efficiency` do Conversor continua sem lista, e o `BaseVoltage` **somente leitura** (Banco de Baterias, Pontos de
  Medição, Barramentos e manobráveis CC) não tem lista, porque é calculado pela topologia. Medido no Power 7.0.695 PTB
  x64 e x86.
- 🔴 **Sub-componentes de NOME FIXO → `AddObject` SEM ObjectName, uma vez por pai** (medido no Power 7.0.681):
  - **Regra:** `pai.AddObject(Classe, True)` **sem o 3º argumento** → entra com o **nome fixo** do produto. Um
    ObjectName diferente do fixo dá **erro `0x5`**; uma 2ª chamada no mesmo pai dá **`0x80004005`** ("Não é permitido
    adicionar um objeto do tipo … como filho de …"). Passar o próprio nome fixo também funciona.
  - **Valem por essa regra:** os 6 `*Study` que não nascem sozinhos (`PowerFlow`, `StateEstimator`, `SelfHealing`,
    `LoadShedding`, `DistLoadModelling`, `ExternalReader`); as fontes `PowerAnalog*Source`/`PowerDiscrete*Source`
    (`"Scada"`, `"Calculated"`, `"Database"`, `"CCLink"`, `"Billing"`, `"PowerFlow"`…); `PowerMeasurementGroup`
    (`"Measurements"`), `PowerCommandGroup` (`"Commands"`), `PowerProtectionGroup` (`"Protections"`),
    `PowerInterlockGroup` (`"Interlocks"`), `PhotovoltaicStringGroup` (`"Strings"`), `BatteryBankModules`/
    `BatteryBankCells` (`"Modules"`/`"Cells"`), `LoadSheddingData`/`CommonData`/`LoadData` e `LoadSheddingForce`;
    internos da turbina (`WindRotor`, `WindNacelle`, `WindTower`, `WindHub`, `WindTransformer`, `WindYawing`…).
  - **Exceções dentro da regra:** `PowerInterlockGroup` entra **várias vezes** em Comando Discreto / Comando de
    Passo; `WindBlade`/`WindConverter` entram várias vezes, mas só com nome automático; `WindGenerator`: a turbina já
    traz `Generator1` e aceita **mais um** (`Generator2`); `LoadSheddingLoadReliefEvent` aceita nome próprio, mas só
    um por Eventos de Descarte. Pais que **já nascem** com o grupo (ex.: o `Measurements` de um `PowerBreaker`,
    `Recloser`, `Switch`, `Inverter`, `WindTurbine`) recusam um segundo.
- **Criados AUTOMATICAMENTE com o pai → nunca por `AddObject`** (acesse com `pai.Item("Nome")`): `PowerTerminal`
  (`Terminal1`/`Terminal2`), `WindTerminal`, `TopologyProcessorStudy` (`TopologyProcessor` no PowerConfig), as fontes
  `PowerAnalogOperatorSource`/`PowerDiscreteOperatorSource` (`Operator`, nasce com toda medida),
  `PowerScenarioCommandGroup` (`Commands`) e `LoadSheddingEvents` (`Events`).
- **Funcionam sem restrição** (multi-instância, aceitam nome): medidas (`PowerAnalogMeasurement`/
  `PowerDiscreteMeasurement`), comandos (`PowerDiscreteCommand`, `PowerStepCommand`, `PowerCommandUnit`,
  `PowerInterlockUnit`), `PowerProtectionDevice`, `PhotovoltaicString` e a cadeia de cenário de descarte
  (`LoadSheddingScenarioConfig`/`ScenarioData`/`ScenarioCommonData`/`ScenarioLoadData`, `LoadSheddingForcedLoad`,
  `LoadSheddingSwitchEvent`).
- **TypeName de runtime das fontes é genérico:** os 27 `PowerAnalog*Source`/`PowerDiscrete*Source` instanciam `PowerAnalogSource`/`PowerDiscreteSource` (como os alarmes → `AlarmSource`).

> ⚠️ **Nota:** classe de nome fixo testada com um ObjectName próprio parece "não funcionar", mas funciona sem o 3º
> argumento: use a classificação acima. O caminho recomendado p/ popular as Pastas continua sendo
> **`SyncDataObjects`**; o `AddObject` manual é o baixo nível.

> 🔑 **Carga lenta de app Power grande? Conte as medidas ANALÓGICAS.** Até **7.0.613**, cada
> `PowerAnalogMeasurement` pagava na carga, **inclusive em runtime**, duas enumerações dos arquivos do Domínio
> (com carga automática do PowerConfig de design-time, uma para `EULOW` e outra para `EUHIGH`). O custo cresce com
> o número de **EcoFiles** (cada Subestação é um), não com o de equipamentos. Corrigido em **7.0.614**.
> ✅ Medido, Power x64, 300 Subestações × 10 Disjuntores (18.000 analógicas), matriz estado × build:
> **5.688 → 1.143 ms (4,98×)**, com o controle de 0 analógicas parado (777 → 779 ms); **0,273 → 0,020 ms por medida**.
> O valor **não** estava errado (`EUHigh`/`Unit` idênticos nos dois builds): era só desempenho.
> ⚠️ Para montar essa massa por script, passe **`Application.CreateFile(prj, classe, nome, "", False, False)`**.
> `RunWizard` e `OpenView` valem **True** por padrão: omitidos, cada `CreateFile` abre a vista (janela MDI) do
> arquivo, que só é liberada ao fechar o Domínio, e as vistas esgotam os recursos USER/GDI do Studio — com os dois
> argumentos omitidos, por volta da 171ª Subestação o Studio fica sem recursos (*"A required resource was unavailable"*). Não é defeito:
> é o que o script pediu. Cada vista aberta soma ~47 objetos GDI ao Studio, e o teto do Windows é 10.000 GDI por
> processo — daí o limite por volta da 170ª. Com `False, False` nenhuma vista é aberta: 300 Subestações saem em
> segundos, sem crescimento de GDI. Fechar e reabrir o Domínio a cada ~60 fica só como contorno para quem precisa
> das vistas abertas.

## 🔌 Medidas, fontes, intertravamento e cores de tensão por script (medido no Power x64 7.0.699)

> Antes de escrever tela ou script próprio, lembre que **o produto já entrega** o símbolo (PowerControls.lib, que abre
> o Power Explorer — ver [`elipse-model-explorer`](../elipse-model-explorer/SKILL.md)), os comandos e os intertravamentos: não
> os reimplemente.

### Fonte de uma medida: a origem é a PROPRIEDADE-LINK `Tag`, não uma ASSOCIAÇÃO `Links.CreateLink "Value"`

🔑 **Dois mecanismos diferentes, que é preciso saber distinguir:**

| | **Propriedade-link** (tipo `BSTRSIMPLELINK` na typelib) | **Associação** (aba *Links* do objeto) |
|---|---|---|
| Exemplos | `Tag` das fontes de medida; `SelectWriteTag`, `OperateWriteTag`, `CancelWriteTag` e os `*FeedbackTag` das unidades de comando (Power e Water) | `Value` de um DrawString, `Visible`, `TextColor`… de qualquer objeto |
| No Studio | o texto aparece **em azul** na coluna *Tag* da Tela da Subestação e na janela de Propriedades, com botão `…` que abre o AppBrowser | aba *Links* / *Associações* do objeto |
| Por script | **atribuir o texto**: `fonte.Tag = "Dados.P"`, o mesmo que digitar no Studio | `obj.Links.CreateLink "Propriedade", "origem", tipo` |
| Formas aceitas | `Dados.P`, `Dados.P.Value` e `:Dados.P.Value` (raiz) dão o mesmo link: o texto é interpretado como numa associação, com o contexto do container. A Calculated aceita expressão. | idem para a origem |

🔴 **Atribuir o texto ao `Tag` cria um link VIVO, não copia o valor.** A fonte acompanha cada mudança do tag, e a
perda da conexão põe a qualidade em 8. Medido com o Domínio rodando: `Dados.P` 250 → 77,7 → 123,4 e a medida acompanhou
nas três (q=192), com o `Tag` em `Dados.P`, `Dados.P.Value` ou `:Dados.P.Value`. **Isso vale SÓ para
propriedade-link.** Em uma propriedade comum, `obj.Prop = algo` grava apenas o valor daquele instante e não cria link:
para ligar, use `obj.Links.CreateLink "Prop", "origem"`. Medido no mesmo Domínio com dois InternalTag:
`Copia.Value = <valor de Dados.P>` ficou em 123,4 (`Links.Count=0`) enquanto `Dados.P` ia a 250 e 77,7;
`Ligado.Links.CreateLink "Value", "Dados.P"` acompanhou as duas mudanças.

🔴 **No `Tag` vai o CAMINHO entre aspas, não o valor.** `fonte.Tag = Application.GetObject("Dados.P").Value` não dá
erro e não deixa a medida em qualidade ruim: o `Tag` fica com o texto `123.4`, que é aceito como **constante**. A
medida mostra 123,4 com **Quality 192** e não muda mais (medido: `Dados.P` foi a 250 e 77,7 e a medida ficou em 123,4,
q=192). Parece certo no Viewer e está congelado. Para conferir, leia `fonte.Tag`: tem de ser um caminho, nunca um
número.

**Por que a associação no `Value` da fonte falha:** só a fonte **Operator** aceita escrita no `Value`; nas demais a
escrita devolve **`E_FAIL`**. A associação é criada sem erro, mas em runtime não consegue escrever o valor na fonte
Scada. Como o `Tag` ficou vazio, a fonte fica `OPC_QUALITY_NOT_CONNECTED` (**8**). O `Value` da fonte é saída, não
entrada.

```vb
Set m = Application.GetObject("SE1.DJ1.Measurements").AddObject("PowerAnalogMeasurement", True, "P")
Set s = m.AddObject("PowerAnalogScadaSource", True)   ' nome fixo: entra como "Scada" (sem 3o argumento)
s.Tag = "Driver1.P"                                   ' propriedade-link: atribui o texto (ou ":Driver1.P.Value")
m.ActiveSource = 1                                    ' 1 = stScada, 2 = stOperator, 5 = stCalculated
```

| Forma (Power x64 7.0.699, tag `Dados.P` = 123,4) | Design-time | Runtime (medido no Viewer) |
|---|---|---|
| `s.Tag = "Dados.P"` (propriedade-link) | `Err=0`, azul no Studio | `Value=123,4`, `Quality=192` ✅ |
| `s.Links.CreateLink "Value", "Dados.P.Value"` (associação) | **`Err=0`**, `Tag` vazio | `Value` mostra `???`, **`Quality=8`**; o Power Explorer mostra a medida em branco ❌ |
| `s.Tag = "Dados.P.Value"` ou `s.Tag = ":Dados.P.Value"` | `Err=0` | acompanha o tag (250, 77,7), `Quality=192` ✅ |
| `s.Tag = Application.GetObject("Dados.P").Value` (o número, sem aspas) | **`Err=0`**, `Tag=[123.4]` | **congela** em 123,4 com `Quality=192`: vira constante ❌ |

🔴 **Armadilha silenciosa:** a associação "funciona" no build e só falha em runtime. Valide sempre lendo
`medida.Quality` com o Domínio rodando. É o mesmo padrão do `xoScadaSource.Tag` e do `xfCommandUnit.WriteTag` do
PlantModel (ver `creating-scripts-by-scripts`).

### Fonte `Calculated`: `Tag` aceita EXPRESSÃO

A fonte Calculated (`PowerAnalogCalculatedSource` / `PowerDiscreteCalculatedSource`, `SourceType=5`) usa o mesmo
`Tag`, que pode ser uma expressão de link. Medido em runtime:

| Medida | `Tag` | Resultado |
|---|---|---|
| analógica | `Dados.P * 2` | 246,8 com P = 123,4 ✅ |
| analógica | `IIf((Dados.DJ = 1 And Dados.SW = 1) Or Dados.Bus < 1, 1, 0)` | 1 → 0 → 1 acompanhando os tags ✅ |
| analógica | `(Dados.DJ = 1 And Dados.SW = 1) Or Dados.Bus < 1` | `True`/`False` ✅ |
| discreta **sem** `MeasurementType` | qualquer uma, até `Dados.DJ` | **`Quality=4`** (`OPC_QUALITY_CONFIG_ERROR`) ❌ |
| discreta com `MeasurementType = "*BreakerPosition"` | `IIf(Dados.DJ = 1 And Dados.SW = 1, 2, 1)` | 2 "Intermediário" / 1 "Fechado", `Quality=192` ✅ |

🔴 **Medida discreta exige `MeasurementType`** (um dos `PowerConfig.DiscreteTypes`, ex.: `*BreakerPosition`,
`*SwitchPosition`, `*TapPosition`; 41 no 7.0.699) e uma `Conversion` válida na fonte (`(default)` serve): sem tipo, a
conversão do valor falha e a fonte vira `OPC_QUALITY_CONFIG_ERROR`. O valor é o **código do tipo** (o `ValueCaption`
traz o texto). Para uma condição booleana genérica, use **medida analógica** Calculated.

### Intertravamento (`PowerInterlockGroup` + `PowerInterlockUnit`)

```vb
Set ig = Application.GetObject("SE1.DJ1").AddObject("PowerInterlockGroup", True)   ' nome fixo "Interlocks"
Set iu = ig.AddObject("PowerInterlockUnit", True, "IU1")
iu.Measurement = "SE1.DJ1.Measurements.Libera"   ' caminho da MEDIDA (string), nao do tag
iu.ComparisonOperator = 0                         ' 0 =, 1 <>, 2 <, 3 >, 4 <=, 5 >=  (PowerComparisonOperator)
iu.ComparisonValue = 1
' Interlocked (somente leitura) = True quando  Measurement <op> ComparisonValue
```

- **Unidades de um grupo combinam por OU:** o grupo fica intertravado se **pelo menos uma** unidade estiver
  intertravada. Confirmado em runtime: uma só unidade verdadeira → grupo `Interlocked=True`.
- **Um `Interlocks` por equipamento:** o 2º `AddObject("PowerInterlockGroup")` no mesmo disjuntor dá `0x80004005`
  ("Não é permitido adicionar…"). A exceção são Comando Discreto / Comando de Passo (ver a regra de nomes fixos acima).
- 🟢 **Condição composta (E / OU misturados) É expressável:** monte uma medida **analógica** Calculated com a
  expressão inteira e intertrave sobre ela. Ex. de uma seccionadora ("DJ, 89-1 e 89-2 fechados, OU barra < 1 kV"):
  `Tag = "IIf((DJ = 1 And S1 = 1 And S2 = 1) Or Barra < 1, 1, 0)"` + unidade `= 1`. Medido: o grupo seguiu as 4
  combinações corretamente. As unidades fazerem só OU não impede a condição composta.

### Cores por nível de tensão (`PowerConfig.VoltageColors`)

Coleção `IVoltageColors`: `Count`, `Item(Índice)`, `For Each`, `AddVoltage(kV, [CorEnerg], [Follow=True],
[CorDesenerg])`, `DeleteVoltage(kV)`. Cada `IVoltageColor` tem `NominalVoltage`, `ColorEnergized`, `FollowEnergized`,
`ColorDeEnergized` (ECO_COLOR), todos leitura/escrita.

- 🔴 **`Item` começa em 1** (`Item(0)` = erro 5). O 7.0.699 nasce com 10–11 níveis (0; 0,22; 0,24; 13,8; 23; 34,5;
  44; 69; 138; 230; 500 kV).
- **Editar um nível existente = mexer no item**: `vc.Item(4).ColorEnergized = RGB(255,0,0)` funciona e persiste no
  `SaveAll` (para `ColorDeEnergized` valer, `FollowEnergized = False`).
- `AddVoltage` de um kV **que já existe** dá **erro 5**; `DeleteVoltage kV` + `AddVoltage` também funciona, mas não é
  necessário.

### Pasta `Measurements`: onde já nasce e onde criar

Medido no Power x64 7.0.699:

- **Já nasce** em Breaker, Switch, SwitchFuse, Recloser, GenericItem, Inverter, `PowerProtectionDevice`, nos
  disjuntores, chaves e fusíveis CC e em vários itens de eólica e de bateria.
- **Não nasce** em Generator, Feeder, Busbar, Transformer2W/3W, Load, Capacitor, Reactor, Substation e Bay: lá
  `eq.Item("Measurements")` dá **erro 5**. Crie a pasta com `eq.AddObject("Power.PowerMeasurementGroup", True)`.
  Ela entra com o nome fixo `Measurements` (medido: G1 sem a pasta, `AddObject` → `Err=0`, `Name=Measurements`).
- **Medida de barra** vai no **terminal**: `SE1.Barra1.Terminal1` (`PowerTerminal`) aceita `PowerAnalogMeasurement`
  e `PowerDiscreteMeasurement`. A tensão de barra fica ali, não numa pasta da barra.

### Proteções (`Protections` + `PowerProtectionDevice`)

```vb
Set pg = Application.GetObject("SE1.DJ1").AddObject("Power.PowerProtectionGroup", True)  ' nome fixo "Protections"
Set pd = pg.AddObject("Power.PowerProtectionDevice", True, "F51")
pd.ProtectionType = "*TimeOvercurrent"      ' nome do catalogo cfg.ProtectionTypes
```

- A pasta **não nasce sozinha** e só aceita o nome fixo `Protections`: com outro nome, ou se já existir uma, dá
  **erro 5** (medido).
- O dispositivo **já nasce** com `Measurements.ModoProtecao` (`*ProtectionMode`) e `Measurements.OperacaoProtecao`
  (`*ProtectionOperate`), as duas discretas com fonte `Scada` (medido). Basta dar o `Tag` das fontes. A partida da
  proteção é outra medida discreta, com `MeasurementType = "*ProtectionStart"`.
- 🔴 **`ProtectionType` aceita qualquer texto sem erro.** Só o vazio é recusado: `"*NaoExiste"` foi gravado com
  `Err=0`. O nome errado só aparece na verificação do Studio. Use um nome do catálogo (`cfg.ProtectionTypes`, 23
  no 7.0.699): `*AutomaticVoltageControl`, `*AutoReclosing`, `*BreakerFailure`, `*BuchholzProtection`,
  `*DensitySensor`, `*DifferentialProtection`, `*DirectionalOvercurrent`, `*DirectionalOverpower`,
  `*DirectionalUnderpower`, `*DistanceProtection`, `*GroundDetector`, `*LevelDetection`, `*LockoutProtection` (86),
  `*ManualTransferDevice`, `*Overcurrent` (50), `*Overfrequency`, `*Overvoltage` (59), `*SynchronismCheck`,
  `*ThermalDevice`, `*ThermalOverload`, `*TimeOvercurrent` (51), `*Underfrequency`, `*Undervoltage` (27).

### Catálogos de tipos de medida (`DiscreteTypes`, `AnalogTypes`, `ProtectionTypes`)

- `Item(i)` é **base 1**: `Item(0)` dá **erro 5** (medido). Também aceita o nome (`Item("*BreakerPosition")`).
  `For Each t In cfg.DiscreteTypes` → `t.Name` / `t.Caption` funciona.
- No 7.0.699 são **41** discretos, **42** analógicos e **23** de proteção. `cfg.DiscreteMeasurementTypes` **não
  existe** (438): use `cfg.DiscreteTypes`.
- Discretos: `*BreakerPosition`, `*SwitchPosition`, `*BreakerRackPosition`, `*Bypass`, `*OperationStatus`,
  `*ProtectionOperate`, `*ProtectionMode`, `*ProtectionStart`… Analógicos: `*ActivePower`, `*ActivePowerA`…,
  `*ApparentPower`, `*CurrentA`, `*VoltageAB`… Liste no próprio Domínio com `For Each` antes de escolher.

### Alarme DENTRO da medida (em vez de na tag do driver)

Para o alarme seguir o equipamento, crie a fonte de alarme **dentro da medida**, com o `Source` apontando para o
`Value` da medida. Na `AlarmConfig` ficam só os alarmes sem medida (falha de comando, comunicação). Medido no Power
x64 7.0.699: o DJ foi a 0 e `Pos.SOE.Alarm` passou a `True`; voltou a 1 e o alarme saiu.

```vb
Set mp = Application.GetObject("SE1.DJ1.Measurements.Pos")       ' PowerDiscreteMeasurement
Set a = mp.AddObject("DigitalAlarmSource", True, "SOE")           ' nome de FUNCAO, sem numero no fim
a.Source = "SE1.DJ1.Measurements.Pos.Value"   ' Source e PROPRIEDADE-LINK: atribua o caminho
a.DigitalLimit = 0 : a.Digital = True : a.DigitalMessageText = "DJ1 aberto"
a.AreaNameOverride = "SE1.Bay1"               ' OPCIONAL: so para trocar a area
```

- **Sem `AreaNameOverride` a área já é o equipamento**: os objetos do Power (Breaker, Bay, Substation, Busbar,
  Switch, Generator, Load, Capacitor, Transformer2, SwitchFuse…) são Áreas por padrão. Medido no Viewer
  (7.0.699): um alarme "DJ1 aberto", dentro da medida, entrou na área **`SE1.Bay1.DJ1`**. Como o
  `AreaFilter` do E3Alarm casa por prefixo, o filtro `SE1.Bay1` pega o bay inteiro.

🔴 **O nome pode mudar sem erro.** Uma fonte de alarme recém-criada **fora de uma `Area`** perde o **`1` final**
quando o caractere anterior não é dígito. É uma regra do produto, que só não se aplica quando o pai é uma Área. Medido:
no DataServer, na raiz da `AlarmConfig`, na pasta `Measurements` e na medida, `cf_cap1` virou `cf_cap` e `Alarme_1`
virou `Alarme_`. Já `z11`, `z01`, `z2`, `z10` e `cf_cap7` ficam como estão. Nome repetido também não dá erro: ganha
outro número (`SOE` → `SOE2`). Por isso um `GetObject(".../cf_cap1")` logo depois dá *Object required*. **Use o
objeto devolvido pelo `AddObject`** (ou leia `.Name`) e prefira nomes de função (`SOE`, `Alarme`, `Trip`).

### Comandos por script: tipo, conversão, unidades e scripts (medido no 7.0.699)

- **Tipo novo:** `cfg.CommandTypes.AddType(Name, Function, Caption, ElectricalPhase, SortOrder)`; `Function` 0 =
  discreto (cria 1 semântica), 1 = passo (cria 2). 🔴 **Nome começando com `*` → `E_INVALIDARG` (erro 5)**: o `*` é
  reservado aos tipos do produto. Nome vazio = nome padrão; nome repetido é ajustado.
  Exige a configuração **inativa** (design-time serve; ativa → `E3_E_OBJECT_ACTIVE`).
  - Leitura: **`ct.CommandFunction`** (0 discreto, 1 passo; o enum `PowerCommandFunction` só tem esses dois).
  - 🔴 **O Power NÃO tem comando de setpoint (analógico)**: o Power Explorer só opera comandos discretos e de
    passo; comando de setpoint existe apenas no Water (`IWaterSetpointCommand`). Ajuste analógico vai num campo
    da Tela ligado ao tag (registre como desvio se a especificação pedir pelo Explorer).
  - 🔴 **O tipo discreto nasce com UMA semântica `Comando1`** (caption "Semântica 1", sem valor). Renomeie
    (`ct.Semantics.Item(1).Name = "Partir"`, `.Caption`) e crie as demais com `ct.Semantics.AddSemantic "Parar",
    "Parar"`; a última semântica não pode ser apagada (`DeleteSemantic` → `0x80004005`). Medido no 7.0.699.
- **Conversão** (`IPowerCommandTypeConversion`): `ct.Conversions.AddConversion("IEC61850")`. Scripts graváveis
  **como texto**: `OperateScript`, `SelectScript`, `CancelScript`, `OperateFinishedScript`, `SelectFinishedScript`,
  `CancelFinishedScript`; `AddOperateScript(Reset)` (e irmãos) gera o padrão. Valores por semântica:
  `cv.CommandValue("Close").OperateValue` / `OperateFeedbackValue` / `SelectValue` / `CancelValue`. Também
  `AutoSelect`, `FeedbackTimeout` (ms), `MaxRetries`, `RetryPeriod`.
- **Script padrão:** `Sub OnOperate(ActorID, WriteValue, FeedbackValue, Failed)` → `Set Tag =
  Application.GetObject(OperateWriteTag)` → `Failed = Not Tag.WriteEx(WriteValue)`. O script roda no contexto da
  **unidade**: `OperateWriteTag`, `StatusMessage` (gravável, aparece no Explorer), `Caption`, `CommandName` e
  `Parent` sem qualificar. `OnOperateFinished(ActorID, Failed, Canceled, FeedbackError, ScriptError, Aborted,
  Retries)` é o lugar de registrar o comando (`LogTrackingEvent`) e sinalizar falha de confirmação.
- **Execução do `Operate`:** sem `OperateScript` → erro; `AutoSelect` sem `SelectScript` → erro.
  Com `Failed = False`, espera o `OperateFeedbackTag` igualar `OperateFeedbackValue` até `FeedbackTimeout`; timeout
  → `FeedbackError`. `FeedbackTimeout = 0` ou feedback vazio = sucesso imediato.
- 🔴 **O intertravamento é aplicado pelo Power Explorer (`CommandInterlockMode = 2`), não pelo método `Operate`.**
  O menu dos símbolos importados **já nasce bloqueando**: a definição `XPowerMenuCreator` da `PowerControls.lib`
  tem `InterlockMode` padrão **2** (lido por `GetElipseX`, 7.0.699). Não é preciso configurar; na instância a
  propriedade não aparece (`0x1B6`), não tente ler por ali.
  Regra que tem de valer por qualquer caminho vai **no `OperateScript`** (ex.: `IsUserMemberOfGroup`).
- **Unidades:** `PowerDiscreteCommand` já nasce com `UnidadeComando1`; renomeie, ajuste `CommandName` (= nome da
  semântica) e crie as demais com `AddObject("Power.PowerCommandUnit", True, "Fechar")`. `PowerStepCommand` tem 2
  unidades fixas e `HighPosition`/`LowPosition`. `OperateWriteTag`/`OperateFeedbackTag` são **propriedade-link**
  (texto do caminho).
- 🔴 **Tipo de passo (`Function` 1): as 2 semânticas têm nome FIXO `StepDown` e `StepUp`** — renomear dá
  `0x80004005`; só a `Caption` é gravável (ex.: "Descer tap"/"Subir tap"). `UnidadeComando1` = `StepDown`,
  `UnidadeComando2` = `StepUp`. Para tap com faixa, a conversão recebe −1/+1 e o `OperateScript` lê o retorno,
  soma, valida a faixa (`StatusMessage = "Tap fora da faixa"`, `Failed = True`) e grava a posição (medido no 7.0.699).
- **Intertravamento de UMA unidade** (ex.: só o Fechar bloqueado pelo 86): `Interlocks` dentro da unidade
  (`unidade.AddObject("PowerInterlockGroup", True)`); no comando inteiro, dentro do comando.

### Estudos: o `PowerConfig` nasce só com o Processador Topológico

- Um `PowerConfig` novo tem **só o `TopologyProcessor`**. Os demais estudos (PowerFlow, StateEstimator,
  LoadShedding, SelfHealing, DistLoadModelling, ExternalReader; no Studio, botão direito → **Adicionar**) entram
  **só quando a aplicação pede**. Não crie estudo que a especificação não exige.
- Atenção ao pedir medidas de um estudo: medida que `AddDefaultMeasurements` deixou com fonte `stPowerFlow` (101)
  fica em **0,00** no Power Explorer enquanto o PowerFlow não existir. Se a aplicação precisa de valores calculados
  (fluxo de P/Q/I nos trechos), o PowerFlow é requisito.
- Criar: `Set pf = cfg.AddObject("Power.PowerFlowStudy", True)` (nome fixo `PowerFlow`; medido: `Enabled=True`,
  `ScanTime=1000`). Em runtime, `ConfiguracaoPower.PowerFlow.Converged` diz se o fluxo convergiu.
- **Entradas do estudo:** ao ligar uma fonte Scada numa medida que `AddDefaultMeasurements` marcou como entrada
  (`StudyInputSource <> -1`), troque para `StudyInputSource = 1` (`stScada`). Enum `PowerSourceType`:
  -1 None, 0 ActiveSource, 1 Scada, 2 Operator, 3 CCLink, 4 Billing, 5 Calculated, 6 Database,
  100 TopologyProcessor, 101 PowerFlow, 102 StateEstimator… Medido com 18 entradas: valores do fluxo coerentes com as
  medidas de campo.
- 🟡 **Saídas do fluxo com qualidade 0** (branco na legenda do Explorer) mesmo com `Converged = True` e todas as
  entradas em qualidade 192 (medido no 7.0.699): a medida repassa a qualidade que vem do motor. Confira primeiro se
  ficou alguma medida de entrada com `StudyInputSource = -1` (no caso medido, a P do gerador e a Q do capacitor) e
  leia o log do PslEngine antes de afirmar a causa.

### `Caption` e `Unit` da medida são SOMENTE LEITURA

- Vêm do `MeasurementType`. Escrever dá erro **1C2** (*Wrong number of arguments or invalid property assignment*).
  Medida sem tipo aparece **sem nome** no Power Explorer.
- Para dar nome e unidade: crie um tipo — `cfg.AnalogTypes.AddType("SE_CorrenteMaxima", , "Corrente máxima",
  "A", 2000, 0, 1000)` (`Name, [Phase], Caption, Unit, Order, EuLow, EuHigh`; config inativa) — e atribua
  `m.MeasurementType = "SE_CorrenteMaxima"` só na medida **nova** (não sobrescreva o tipo de uma que já existe).
- **Prefixo:** `UnitPrefix` é gravável (`0` none, `3` kilo, `6` mega, `9` giga). Tensão em kV = tipo com unidade
  `V` + `UnitPrefix = 3`; sem isso o Explorer mostra `39,76 V` para 39,76 kV.

### Depois do `ImportToScreen`: grupo `_Modelo`, `Fuse` e o slot da carga

- Com `ImportSettings.UseGroup = True` (padrão), **todos os símbolos ficam dentro do `DrawGroup` `_Modelo`**:
  procurar objetos na Tela exige entrar no grupo (`tela.Item("_Modelo")`).
- `Fuse` no CAD vira o data object `PowerSwitchFuse`.
- Equipamento dentro de **Bay** muda o caminho (`SE1.Bay1.DJ1`): localize por nome (busca recursiva)
  em vez de montar `SE.Equip`.
- 🔴 **Ligação de carga inclinada na Tela:** no CAD o terminal de equipamento de 1 terminal fica no **centro** do
  símbolo; no XControl `Load` da PowerControls o slot `Terminal1` fica a ~59 % da largura (medido: 1804 de 3059 HM).
  Um conector reto no CAD sai inclinado na Tela. Não tente alinhar por `DrawConnector.Points(i).X/Y`: eles não estão
  no mesmo referencial de `Obj.Slots`. Não há contorno medido; avise o usuário.

### IEC 61850 num app Power (medido no Power 7.0.699)

- 🔴 **Não use `ServerStatus <> 7` do driver como alarme de comunicação:** o `ServerStatus` pode ficar em 5
  (processando) com os dados chegando com qualidade 192, e o alarme dispara falso. Critério que funciona: a
  **qualidade de um ponto reportado** (`IIf(Drv.Pasta.Ponto.Quality <> 192, 1, 0)` numa fonte de alarme, com `Delay`).
- 🔴 **Pontos FC=SP** (ajustes, setpoints, posição de tap gravável) não têm `q`/`t`: lidos por poll chegam com
  **qualidade 16** e o Display mostra `???`. Contorno (ver também `elipse-io-drivers`): tag interna espelho
  atualizada no `OnTagRead` do driver (`EnableDriverEvent = True` nos tags SP), e as medidas apontando para o
  espelho. A **escrita** continua no tag do IED (`OperateWriteTag`, `WriteEx`).

### Antes de gerar: decisões para fixar com o usuário

Cada uma destas muda muito o que será gerado. Pergunte antes de montar (menos o item 3, que já está decidido):

1. **Banco de dados**: com ou sem? Sem banco não há histórico nem `LogTrackingEvent`.
2. **Fonte externa** (rede da concessionária, SE vizinha): o Nó Externo (`LinkNode`) **não** é criado por
   `AddItem` (`0x80070057`, "criado automaticamente ao conectar redes"; medido no 7.0.699, na SE e no System). Para
   uma fonte externa avulsa, use um **Gerador equivalente** dentro da SE: ele energiza a barra na coloração e
   recebe as medidas.
3. **Comandos**: **não pergunte** — é o Power Explorer, que já vem pronto (ver a regra fixa no fluxo). Não crie
   hotspot sobre os símbolos importados, que já abrem o Explorer.
4. **Arranjo do unifilar**: siga o da especificação (fontes acima da barra de AT, trafo entre as barras,
   alimentadores abaixo da barra de BT). Não invente um arranjo "mais compacto".
5. **Alarme**: na tag do driver ou dentro da medida?
6. **Tendências**: um gráfico por grandeza ou um só, com várias penas?
7. **Termos da interface** que o cliente usa (ex.: "Detalhes" ou "Faceplate").

## 🟡 Pendente (empírico)
- Caminho exato do objeto na árvore (análogo a Objetos de Servidor / Water / Configuração / ConfiguracaoWater).
- Valores numéricos dos enums de LoadShedding/proteção (mineração dos PDFs sob demanda).

## Histórico
CAD do PowerConfig por script (design-time) · `SyncDataObjects` · `ImportToScreen`/`ImportViewsToScreen` · `SyncSchematicViews` · `AddDefaultMeasurements` nos data objects (≥ 7.0.611) · pontos de conexão (slots) da definição de XControl por script (≥ 7.0.614). `BaseVoltage1` do `EDBDISTTRANSFORMER` passa a ser somente-leitura no CAD (+ descrições de `BaseVoltage[1,2,3]`/`ConnectionType[1,2,3]` melhoradas) — E3 v7.0.517. Helpstring das 21 propriedades EDB *get-only* passa de `Returns/sets` para `Returns` (19 `BaseVoltage` + `IEDBDISTTRANSFORMER::BaseVoltage1` + `IPowerVoltageReg::TapTerminal`) — E3 v7.0.586 (regressão desde o 7.0.536). A sincronização **com criação** passa a cobrir o `LineSegment` filho direto do System, criando em volta dele a `PowerTransmissionLine` que o contém (uniu as duas listas de tipos numa só) — E3 v7.0.594 (regressão desde o 6.6.180). Inversor com `BaseVoltage1`/`BaseVoltage2`/`Efficiency` nos dados e no modelo, `BaseVoltage` vira alias oculto de `BaseVoltage2` — E3 v7.0.627. Atribuição recusada no CAD (ex.: `SourceBreaker` inexistente, `0x8004FB01`) não afeta mais as escritas seguintes — E3 v7.0.670.
