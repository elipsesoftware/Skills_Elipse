---
name: elipse-elipsex-xcontrol
description: >
  Elipse E3/Power ElipseX em `.lib`: XControl (cliente), XObject/XFolder (servidor); XProperties = XMethod;
  eventos Constructor/CustomConfig/OnStartRunning. 🔴 Antes do 7.0.562 a DEFINIÇÃO era GUI-only (0x8004F018). 🟢
  ≥7.0.562: criar/modificar `.lib`+ElipseX POR SCRIPT no Studio — CreateLIB, CreateFile p/ .lib
  (Panel.XControl/XObject/XFolder), GetElipseX, def.Properties (Type/Public/DefaultValue/Persistable/OPC),
  RegisterLibraries. 🟢 ≥7.0.614: PONTOS DE CONEXÃO (slots) por script —
  def.Slots (AddSlot/ConnectTo/IsAnchorPoint; X/Y só leitura; base 1). INSTÂNCIAS:
  Tela.AddObject("Lib.XControl"); GetObject("Lib.XControl")=Empty. 🔴 TableBind de cor mira TextColor, NÃO
  ForegroundColor (bsTable 4, bsMultiSource 6). Triggers: ElipseX, XControl, XObject, XFolder, XProperty,
  CustomConfig, criar lib por script, CreateLIB, GetElipseX, RegisterLibraries, biblioteca .lib, pontos de conexão, slots,
  def.Slots, AddSlot, IsAnchorPoint, TableBind, EnableTagBehavior, TextColor gotcha, ponto no nome, colchetes.
---

# Elipse E3 / Power — ElipseX (XControl, XObject, XFolder) & XProperties

This skill documents the **ElipseX** umbrella — Elipse E3/Power's mechanism for **user-defined reusable components** stored in library files (`.lib`). ElipseX is what lets you build "a motor display I can drop on any Tela" or "a server-side data container shared by N screens".

> **Companion skills:**
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — script auto-wrap rules, `CustomConfig` event Sub naming, `AddScript`.
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — design-time API for project bootstrap (combines with ElipseX use).
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — for visual properties of XControl internals.

---

## ⚠️ LEIA PRIMEIRO — ElipseX é GUI-ONLY no Studio *(até 7.0 / builds sem a API por script, liberada no 7.0.562)*

> 🟢 **ATUALIZAÇÃO 7.0 (liberada a partir do 7.0.562; VALIDADO no 7.0.561, que já trazia a API):** criar/editar a **DEFINIÇÃO** ElipseX por script **DEIXOU de ser impossível** — há API nova no Application do Studio (`CreateLIB`, `CreateFile` estendido p/ `.lib`, `GetElipseX`, `def.Properties`, `RegisterLibraries`). Ver a seção **"🟢 NOVO … POR SCRIPT"** logo abaixo. Tudo nesta seção "LEIA PRIMEIRO" descreve o comportamento **de builds sem essa API** e segue valendo como fallback neles.

**Antes de prometer automação via script:** a **DEFINIÇÃO** de qualquer ElipseX (XControl/XObject/XFolder) — incluindo XProperties, código dos eventos da definição, drawings internos — só pode ser criada/editada via **GUI do Studio**. **Não há API para automatizar isso.**

| Operação | Via script? | Como fazer |
|----------|-------------|------------|
| Criar arquivo `.lib` | ❌ Não | Botão direito em **Bibliotecas de Objetos → XControls** → "Inserir XControl em: Nova Biblioteca" |
| Criar **definição** XControl/XObject/XFolder dentro da `.lib` | ❌ Não — `CreateFile "Panel.XControl"` retorna `0x8004F018` (reconhecido, rejeitado) | GUI: botão direito na lib → Inserir |
| Adicionar XProperty a uma definição (`AddXProperty`) | ❌ Não exposto | GUI: aba "XProperties" do XControl |
| Configurar Constructor/CustomConfig/OnStartRunning da **definição** | ❌ Não | GUI: aba "Scripts" do XControl |
| Configurar TableBind/MultiSourceBind (estrutura) | ❌ Não | GUI: editor visual de bindings |
| **Criar INSTÂNCIA** de XControl numa Tela | ✅ Sim | `tela.AddObject("LibName.XControlName")` |
| Ler/escrever XProperties de uma instância | ✅ Sim | `instance.MinhaProp` (acesso direto pelo nome) |
| AddScript em eventos da INSTÂNCIA | ✅ Sim | `instance.ObjectEvents.Item("Click").AddScript "..."` |

**Padrão híbrido recomendado:** crie a definição manualmente uma vez (~5 min), depois automatize tudo que envolve **instâncias** via script (centenas de motores na Tela, bindings dinâmicos, scripts de eventos das instâncias). Veja `elipse-project-installer` → "Path C — Hybrid" para o framework.

> Testes confirmaram empiricamente este limite em 2026-05-26. `Application.CreateFile` testou 7+ ClassNames p/ XControl/XObject/XFolder — todos reconhecidos mas rejeitados.

---

## 🟢 NOVO (Elipse 7.0, ≥7.0.562) — criar/modificar `.lib` e ElipseX POR SCRIPT

> 🟢 **VALIDADO empírico 7.0.561** (teste design-time `/runscript`). **Funcionam:** `CreateLIB` · `CreateFile` de `Panel.XControl/XObject/XFolder` em `.lib` · `def.Properties.AddObject "XMethod"` · `RegisterLibraries` · `GetElipseX`. 🔴 **2 pegadinhas CONFIRMADAS** (detalhe abaixo): **(1)** `GetElipseX` só resolve **DEPOIS** de `RegisterLibraries`; **(2)** `XMethod.Retentive`/`ExposableToOpc` só em **XObject/XFolder** (em XControl → `0x80004005`). Em builds **sem essa API** (liberada a partir do 7.0.562) vale o "LEIA PRIMEIRO" (GUI-only). *(A 3ª pegadinha do teste de 561 — "`Application.ListFiles` NÃO é scriptável (438)" — **foi RETIRADA: é falsa.** `ListFiles` funciona e ainda **enumera as definições ElipseX**; assinatura correta na tabela abaixo.)*
>
> 🟢 **Disponível a partir do 7.0.562** (validado nos builds 7.0.569 e 7.0.580/582). Correções sobre o texto acima,
> medidas no 7.0.569:
> **(a)** `Application.ListFiles` **FUNCIONA** (lista XObject/XControl/XFolder, `Err=0`, `Count>0`) — o `438` do
> teste de 561 **não reproduz**; ✅ **reconfirmado por teste no 7.0.579**, com a assinatura esclarecida:
> o parâmetro é **CLASSE, não volume** (ver a linha `ListFiles` na tabela de métodos);
> **(b)** nome **reservado** em `def.Properties.AddObject` **não gera erro** — a
> propriedade é criada com nome default **`PropriedadeN`** (nome inválido recusado, nada quebrado); nome
> **duplicado** vira auto-incremento (`dup`→`dup2`); **(c)** falha de gravação (`.lib` read-only) devolve
> `0x8004F020` com mensagem específica em `CloseDomain 1` e em `RegisterLibraries 1`.

**Fecha a maior lacuna do provisionamento:** um projeto **inclusive suas bibliotecas customizadas** passa a ser criado por script/CI — antes a definição ElipseX exigia etapa manual na GUI do Studio, quebrando a automação ponta-a-ponta. 🟢 **E desde o `7.0.614` a brecha dos PONTOS DE CONEXÃO (slots) também fechou** (`def.Slots`): **XControl COM terminais deixou de depender da GUI**. Ver o callout "🟢 PONTOS DE CONEXÃO (slots) POR SCRIPT" abaixo. 🕰️ Em builds **< 7.0.614** a definição expunha `def.Properties` mas **não** os slots, e o XControl com terminais ainda exigia o checkpoint GUI. Tudo **design-time** (exige Domínio aberto no Studio; combina com [`elipse-project-installer`](../elipse-project-installer/SKILL.md) Path D). Todas reportam erro claro ao script (sem MsgBox).

| Método (`Application` do Studio) | O que faz |
|----------------------------------|-----------|
| **`CreateLIB(LibName)`** | Cria uma **`.lib` nova** e a adiciona ao Domínio aberto (análogo a `CreatePRJ`). `.lib` auto-anexado; caminho relativo (pasta do Domínio) ou absoluto; **falha se já existe**. |
| **`CreateFile(Volume, ClassName, [Name], [Folder], [RunWizard], [OpenView])`** *(estendido p/ `.lib`)* | Agora aceita uma **`.lib`** como volume → cria a **definição** `Panel.XObject` / `Panel.XControl` / `Panel.XFolder` DENTRO da lib (informe o nome COM `.lib`). **Retorna a definição.** 🔴 Em `.prj` essas classes seguem rejeitadas (`E3_E_NOT_ALLOWED 0x8004F018`); e como **arquivo top-level** a `.lib` aceita **só ElipseX** (`CreateFile("x.lib","IODrv.IODriver")` → `0x8004F018`, confirmado 561). **MAS um `IODriver` PODE ser FILHO de uma definição** ("driver-in-a-box") — ver nota 🚗 abaixo. |
| **`GetElipseX(ClassName)`** | Obtém uma **definição ElipseX existente** p/ editar (a def volta **editável** — `def.Properties.AddObject`/etc. funcionam nela). Aceita `"Lib.Classe"` (qualificado) **ou** só `"Classe"` — ⚠️ **PREFIRA SEMPRE `"Lib.Classe"`**: a forma curta procura em TODAS as libs → **1ª correspondência**, ambígua se houver nomes iguais (idem ao instanciar `AddObject "Lib.Classe"`). A "1ª" segue a **ordem em que as libs foram carregadas no Domínio**: uma lib incluída **antes** de outra ganha dela no nome curto, inclusive de uma lib padrão (medido no Water 7.0.680: Domínio criado sem as libs padrão, lib do usuário criada primeiro e a `WaterControls.lib` incluída depois por `OpenFile(..., AddToDomain:=True)` → `GetElipseX("GenericItem")` devolveu a definição da lib do usuário). 🔴 **NÃO inclua a extensão `.lib`** (`"Lib.lib.Classe"` → devolve **Empty**, não erro). 🔴 **Exige `RegisterLibraries` ANTES**; e, até o 7.0.710, p/ def **recém-criada**, **`SaveAll` ANTES do `RegisterLibraries`** — senão `GetElipseX` devolve **Empty com `Err=0`** (não erro). Sem registrar → `0x80004005`. ✅ **VALIDADO 7.0.568** (`"Lib.Classe"` e `"Classe"` resolvem p/ `XObject`; `.lib` e sem-SaveAll → Empty). 🟢 **≥ 7.0.711:** a def é gravada na lib **já na criação**, por script ou pelo Organizer. `CreateFile` → `RegisterLibraries 1` → `GetElipseX`/`AddObject` resolve sem alteração nem `SaveAll` no meio, também com uma def só e depois de um `RenameFile`. O registro continua obrigatório para ela aparecer no menu Inserir. `.lib` somente leitura: o `CreateFile` falha com *Permission denied*; lib dentro de pacote: `0x8004F018`. 🕰️ **Do 7.0.519 ao 7.0.710**, a def recém-criada precisa de uma 2ª gravação da lib antes do registro: altere algo na def antes do `SaveAll`, ou faça `InsertResource` na mesma lib, ou crie outra def, e então `RegisterLibraries 1`. Sem isso, `GetElipseX` e `AddObject` dão `0x80004005`; `SaveAll` sozinho, repetir o registro ou reabrir o Domínio não bastam. |
| **`RegisterLibraries([SaveOption])`** | "**Registrar Bibliotecas**" **não-interativo** (torna as classes usáveis na mesma sessão do Studio). `SaveOption`: **`0`=falha se há pendências (default)** / `1`=salva tudo e registra / `-1`=registra o último estado salvo. **Sem MsgBox** (ok p/ `/SILENT`). 🔴 **Handle de instância de XControl obtido ANTES do registro:** depois do `RegisterLibraries` (e também do `DefragVolume` da lib, da desfragmentação de pacote ou de Fechar o volume da lib no Organizer), **obtenha de novo** as instâncias (`Item`/`GetObject`). **Até o 7.0.675**, não leia nenhum membro pelo handle antigo (nem `.Name`) depois de criada outra instância da mesma classe: o Studio é encerrado sem mensagem. **A partir do 7.0.676** o handle antigo só devolve **erro 438** ao script e a instância obtida de novo responde normalmente (validado no 7.0.681, Studio x64 e x86, E3/Power/Water). No Viewer o cenário não se forma: ele não descarrega biblioteca em execução. |
| **`ListFiles([FileClass], [Domain])`** | 🟢 **FUNCIONA e ENUMERA ElipseX** — ✅ **medido no 7.0.579** (corrige o teste de 561, que reportou `438` em todas as formas: **era falso**). 🔴 **O parâmetro é uma CLASSE, NÃO um volume.** `ListFiles("Panel.XControl")` devolve um `E3FileCollection` com **todas as definições de XControl visíveis no Domínio** (inclui as das libs padrão — 66 no Water com `AddStdLibs=True`); idem `"Panel.XObject"` e `"Panel.XFolder"`. Aceita a forma **qualificada** (`"Panel.XControl"`) **e a curta** (`"XControl"`) — resultado idêntico. **Sem argumento** (`ListFiles` ou `ListFiles()`) devolveu os arquivos dos **`.prj`** (Telas/Viewers/…) **sem** incluir as defs das `.lib`. ⚠️ **Medido com um `.prj` PRESENTE no Domínio.** Há registro em contrário para Domínio **recém-criado sem nenhum `.prj`** (Power 7.0.580: *"`ListFiles()` exige argumento (0x1B6)"*) — **cenário não reproduzido**; se você depende da forma sem argumento, teste no seu contexto. 🔴 Passar **nome de volume** em qualquer forma (`"MinhaLib.lib"`, `"MinhaLib"`, `.prj`, caminho absoluto) → **`0x80004005`** com a mensagem diagnóstica *"A classe 'X' é inválida ou não está disponível."* `RegisterLibraries` **não** altera nada disso. ⚙️ **Use para DESCOBRIR os nomes das classes antes do `GetElipseX`** (que exige o nome exato e devolve `0x80004005`/Empty se você chutar errado). ⚠️ Aceita **até 2** argumentos (com 3 → `450`). O 2º é o **nome de um Domínio** (remoto): vazio lista o Domínio local; preenchido, a listagem vai para o Domínio remoto (assinatura `ListFiles(FileClass, Domain)` no typelib). Não é volume/PRJ. |

> 🔴 **Classes de PACOTE (`.e3pkg`) ficam fora dessa API:** não são editáveis nem listáveis por `GetElipseX`/`ListFiles` (medido em E3 x64 7.0.633 + HighPerformance, 08/10/2026). Trabalhe na INSTÂNCIA — ex.: `inst.RunEvent "CustomConfig"` disparou o "Configurar" de uma instância `hpXMLCatalog` (ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) § RunEvent). O `GetElipseX` falha limpo quando a classe não tem definição editável.

> 🔴 **Lib padrão do produto (`PowerControls.lib`, `Powerdisplay.lib`, `WaterControls.lib`…) = SÓ LEITURA para a IA.**
> `GetElipseX` devolve a definição **editável** e o script consegue mudá-la (ex.: `StretchText` no texto interno do
> `XPowerDisplay`), mas **não altere** definição de lib padrão, **nem a cópia na pasta da aplicação**, sem pedido
> explícito do usuário — vale também para "só um ajuste visual". Use `GetElipseX` nelas apenas para **ler**. Se a
> lib não atende, registre como pendência e proponha uma **lib própria** com um XControl que contém o padrão.

**XProperties (XMethods) da definição = `def.Properties`** — a definição é um contêiner e expõe a coleção de XMethods; use a API padrão de coleção:

```vb
' design-time (Domínio aberto). Criar a definição na lib e dar-lhe XProperties:
Dim def : Set def = Application.CreateFile("MinhaLib.lib", "Panel.XControl", "Motor")  ' ou: GetElipseX("MinhaLib.Motor")
Dim p   : Set p   = def.Properties.AddObject("XMethod", False, "Estado")
p.Type = "Boolean"   ' STRING livre: Boolean/Double/String/Integer/Long/IOTag… OU nome de CLASSE (composição, ex. "Lib.DadosMotor") — validado 561
p.Public = True : p.DefaultValue = False : p.Persistable = True
' 🔴 Retentive/ExposableToOpc SÓ valem em XObject/XFolder (servidor) — em XControl dão 0x80004005:
'   p.Retentive = True : p.ExposableToOpc = 1   ' (só server-side) 0 eDontExpose/1 eExpose/2 eExposeAsReadOnly
' def.Properties.DeleteObject("Estado")  ·  .Count  ·  .Item(nome|idx)  ·  For Each
Application.RegisterLibraries 1          ' salva + registra p/ as instâncias aparecerem na sessão
```

- Nomes **duplicados/colidentes auto-incrementam** (dup→dup2), como na GUI; **reservados** (`application`/`true`/`false`/`null`/`nothing`/vazio) têm o **nome recusado SEM erro**: a propriedade nasce com o nome default `PropriedadeN` (medido no 7.0.569; ver (b) acima) — confira `p.Name` depois do `AddObject`.
- **Objetos filhos da definição** (via `AddObject` NA própria definição): p/ **XObject/XControl** são o **modelo herdado** por toda instância ao carregar (alterar na def reflete em TODAS as instâncias); p/ **XFolder** é o inverso — a def **não** tem filhos (só propriedades) e **cada instância** tem os seus (persistidos na instância). **Ciclos** (classe contendo a si mesma) são **rejeitados** (`E3_E_EFS_CREATERECURSION`).

> 🚗 **O que cabe DENTRO da definição de um XObject = um SUBSISTEMA de servidor reutilizável (menu Inserir, confirmado GUI 7.0.561).** A def de XObject (server-side) aceita como **filhos** — via `def.AddObject(ClassName,…)` — praticamente todo o conjunto de servidor:
> - **Drivers:** `IODriver` (Driver de Comunicação), `OPCDriver` (OPC), `UaDriver` (OPC UA) — + `IOTag`s como filhos do driver.
> - **Tags:** `InternalTag`, `DemoTag`, `CounterTag`, `TimerTag`.
> - **Estrutura:** `DataFolder` (Pasta de Dados), `DataServer` (Servidor de Dados) — pode aninhar.
> - **Dados/BD:** `DBServer` (Banco de Dados), `Hist` (Histórico), `Historian` (Storage), `Formula` (Fórmula).
> - **Alarmes:** `AlarmConfig` (Configuração de Alarmes) + fontes `AnalogAlarmSource`/`DeadBandAlarmSource`/`RateOfChangeAlarmSource`/`DigitalAlarmSource`/`DiscreteAlarmSource`; `AlarmFilter` (Filtro de Alarmes).
> - **Consultas/relatório:** `E3Query` (Consulta), `AppXQuery` (Consulta Hierarquia do Aplicativo/XML), Impressora de Linha.
> - 🔴 **NÃO** aninha a si mesmo (o próprio `MotorO` aparece **cinza** no menu — recursão bloqueada, `E3_E_EFS_CREATERECURSION`).
>
> Como os filhos da def são o **modelo herdado**, **cada instância** do XObject carrega seu **próprio subsistema**. Caso-estrela = **"driver-in-a-box"**: `def.AddObject("IODrv.IODriver", True, "Driver1")` + `IOTag`s → cada instância (`Dados1.MotorO1`) tem **driver+tags próprios**, um bloco de **aquisição reutilizável**. Fluxo: `CreateLIB` → `CreateFile` XObject na lib → `def.AddObject "IODrv.IODriver"` → `drv.DriverLocation`/`AddObject "IOTag"` → `RegisterLibraries` → instanciar (`DataServer.AddObject("Lib.XObj", True, "Nome")`). ✅ **VALIDADO por SCRIPT (7.0.561, teste design-time headless):** `xo.AddObject("IODrv.IODriver", True, "Driver1")` → `Err=0` (retorna `IODriver`); `drv.DriverLocation`/`drv.EnableReadGrouping`/`drv.AddObject("IOTag","hr101")`/`ParamDevice`/`ParamItem` → todos `Err=0`; `drv.DriverName` lido OK (Studio x86 + DLL x86); `RegisterLibraries 1` + `GetElipseX("Lib.MotorO")` **enumera `Driver1(IODriver)` como filho** da def. ✅ E na GUI: `hr101` Quality 192 ao vivo + `E3IoServer` x86 comunicando. ✅ **Instanciar por SCRIPT validado 561:** XObject → `CreateFile("prj","Panel.DataServer","Dados1")` + `ds.AddObject("Lib.MotorO", True, "Motor01")`; XControl → `CreateFile("prj","Panel.Screen","Tela1")` + `tela.AddObject("Lib.Visor", True, "Visor01")` — todos `Err=0`. (ClassName oficial do DataServer = **`Panel.DataServer`**; Tela = `Panel.Screen`.)

> 🎨 **O que cabe DENTRO de um XControl (CLIENTE/visual) — menu Inserir, confirmado GUI 7.0.561** *(conjunto bem diferente do XObject: aqui é a camada de visualização):* além dos **desenhos nativos** (`DrawRect`/`DrawString`/… no canvas do XControl), a def aceita como filhos:
> - **E2ControlsLib (7):** `E2Animation`, `E2Bitmap`, `E2Button`, `E2Display`, `E2Gauge`, `E2Setpoint`, `E2Text` — ver [`elipse-e2controls`](../elipse-e2controls/SKILL.md).
> - **MS Forms:** CheckBox, ComboBox, CommandButton, **Frame**, **Image**, Label, ListBox, **MultiPage**, OptionButton, ScrollBar, SpinButton, **TabStrip**, TextBox, ToggleButton, UserForm + a família **HTML*** (HTMLText/Checkbox/Image/Option/Password/Reset/Select/Submit/TextArea/Hidden). ✅ **`AddObject("MSForms.<Nome>")` instancia TODOS os 15 do menu — incl. `Frame`/`Image`/`MultiPage`/`TabStrip`/`UserForm` — na Tela E dentro do XControl (validado por script 7.0.561).** A [`elipse-msforms`](../elipse-msforms/SKILL.md) detalha os 10 núcleo; os demais existem, sem API detalhada.
> - **Controle nativo:** `CommandButton` (Panel, cor BGR — ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)).
> - **ActiveX E3:** `E3Alarm`, `E3Browser`, `E3Chart`.
> - **Standard:** `E3Query` (Consulta), `AppXQuery` (Consulta Hierarquia XML), `AlarmFilter` (Filtro de Alarmes), Impressora de Linha.
> - 🔴 NÃO aninha a si mesmo (recursão bloqueada — self cinza no menu).
>
> **Regra do split:** **XObject = subsistema de SERVIDOR** (drivers/tags/hist/DB/alarmes/queries — nota 🚗 acima); **XControl = camada CLIENTE/visual** (desenhos + E2 + MS Forms + ActiveX E3 + queries). Fluxo XControl: `CreateFile` XControl na lib → `def.AddObject`/desenhos + XProperties (`def.Properties`) + associações internas → `RegisterLibraries` → **instanciar na Tela** (`Tela.AddObject("Lib.XControl", True, "Nome")`). ✅ **Provado GUI 561:** `MotorC` com `BotaoComando1`+`Consulta1`+`Retangulo1` → instância `MotorC1` na `Tela1`.
- Erro novo: **`E3_E_SAVEFAILED 0x8004F020`** (falha ao salvar no `RegisterLibraries`; também passou a ser usado pelo `CloseDomain`). DISPIDs (ref.): `GetElipseX 0x18`, `CreateLIB 0x19`, `RegisterLibraries 0x1A`, `Properties` (definição) `3109`.

> ⚙️ **Fluxo headless 100%-script (7.0):** `CreateDomain`/`OpenDomain` → `CreateLIB "MinhaLib.lib"` → `CreateFile "MinhaLib.lib","Panel.XControl","Motor"` → `def.Properties.AddObject(...)` + `def.AddObject "DrawRect"/...` (drawings internos do template) → `RegisterLibraries 1` → criar as **INSTÂNCIAS** (`Tela.AddObject("MinhaLib.Motor")`) → `SaveAll` → `CloseDomain 1`. Isso **dispensa o "Path C híbrido"** (que existia só por causa da etapa manual da definição) quando o build é ≥ 7.0.562 — e, desde o **7.0.614**, **inclusive quando o XControl precisa de pontos de conexão (slots)**: o `def.Slots.AddSlot(objInterno, "<slot>", "Terminal1")` entra na sequência logo depois do `def.Properties` (callout abaixo). Em builds **< 7.0.614** os slots eram o único checkpoint GUI que sobrava.

> 🟢 **PONTOS DE CONEXÃO (slots) POR SCRIPT — LIBERADO (≥ `7.0.614`)**
> *(DISPID de `Slots` = 3110; interfaces `IXSlots`/`IXSlot`)*.
> 🔴 **Atenção ao build mínimo — a entrega veio em DUAS etapas:** primeiro a coleção e depois o ajuste de undo
> (o `ConnectTo` passou a registrar undo, e o undo de edição repõe **também** o objeto colado). Quem define o
> piso é a segunda etapa, logo **`7.0.614`**. Em build anterior que já tenha a coleção, o
> `ConnectTo` não registra undo.
> ✅ **Validado em `Elipse Power x64 7.0.618 PTB`** (15/09/2026): **291 checagens automatizadas, 0
> falhas**.
>
> **Só na definição de `XControl`** — XObject/XFolder não têm pontos de conexão.
>
> | Membro | Comportamento |
> |---|---|
> | `def.Slots` | a coleção de pontos de conexão da definição |
> | `Count` / `Item(NomeOuÍndice)` / `_NewEnum` | percorrer, **índice base 1** (`Item(0)` recusado) |
> | `AddSlot(Objeto, NomeOuÍndiceDoSlot, [Nome])` | cria o ponto **já colado** a um slot de um objeto interno da def; sem `Nome`, gera um automático. **Recusa objeto externo à definição.** |
> | `DeleteSlot(NomeOuÍndice)` · `Slot.Delete()` | remove |
> | `Slot.Name` | get **+ put** (renomear; nome duplicado é recusado) |
> | `Slot.X` / `Slot.Y` | **somente leitura** — a posição é derivada do objeto colado |
> | `Slot.IsAnchorPoint` | get + put; **1 âncora por XControl** — ligar numa desliga a anterior; o 1º slot já nasce âncora |
> | `Slot.ConnectedObject` / `Slot.ConnectedSlotName` | somente leitura: a que objeto interno e a que slot dele está colado |
> | `Slot.ConnectTo(Objeto, NomeOuÍndiceDoSlot)` | re-cola — **é assim que o ponto se move** (a GUI ainda não permite re-colar) |
>
> ```vb
> Set def = Application.GetElipseX("MinhaLib.Disjuntor")
> Set s   = def.Slots.AddSlot(def.Item("Equipment").Item("Conector"), "Center", "Terminal1")
> s.IsAnchorPoint = True
> For Each s In def.Slots
>   msg = msg & s.Name & " -> " & s.ConnectedSlotName & " em " & s.ConnectedObject.PathName & vbCrLf
> Next
> ```
>
🔴 **`RegisterLibraries` RECARREGA os projetos — e descarta em SILÊNCIO o que não foi salvo.**
✅ Medido no **7.0.618** (com controle), enquanto se testava a
família de slots. Não é novidade dos slots: vale para o fluxo de definição por script (≥ **7.0.562**) inteiro.

| cenário | resultado |
|---|---|
| instância **salva** + definição muda + `RegisterLibraries` | sobrevive; handles continuam válidos |
| instância **não salva** + definição muda + `RegisterLibraries` | **some** — e junto some até um `DrawRect` **nativo** não salvo, com `Err=0` |
| definição muda e **não** se registra (controle) | nada se perde |

Dois corolários práticos: **(1)** `SaveAll` **antes** de `RegisterLibraries`, sempre que houver trabalho novo
na Tela; **(2)** o registro **invalida todo handle obtido antes** — `oTela.AddObject(...)` num handle anterior
devolve **`438`**, e a Tela precisa ser **re-obtida** (`Application.GetObject("Tela1")`; note que
`GetObject("Prj.Tela1")` falha com `0x80004005` — o caminho é só o nome).

🔴 **`AddObject` DENTRO de uma instância de XControl é recusado (`0x80004005`).** O conteúdo da
instância vem da **definição** — medido em 7.0.618 com dois controles positivos (o mesmo `AddObject`
funciona na definição e na Tela, e só falha na instância). É por isso que um clonador genérico de árvore
tropeça em XControls aninhados: copie a **definição**, não o interior da instância.

🆕 **Valores próprios de cada tipo (`BorderColor`, `Value`, `ForegroundColor`…) num clonador genérico:** a partir do
**7.0.669**, `Application.EnumMembers(obj, 1, True, True)` lista as propriedades de qualquer objeto com o valor, e
`p.Value` lê e escreve: dispensa a lista fixa por tipo para copiar o estado. Copie só o que tem `Flags And 2`
(escrevível) e não tem `Flags And 32` (parâmetros), e não copie `Name` (recomendação: leitura e escrita por `p.Value`
foram medidas no 7.0.695; um clone completo, não). Detalhes, filtros e erros em
[`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) § *Application.EnumMembers*.

> 🔴 **4 pegadinhas que mudam o código:**
> **(1) Colar é OBRIGATÓRIO — slot solto não é estado alcançável**, por isso **não existem** `Disconnect`,
> `IsGlued` nem `IsConnected` nesta coleção; apagar o objeto interno (por script ou pela GUI) **destrói o slot
> junto**, e o Undo devolve os dois já colados.
> **(2) `X`/`Y` são derivados** — não há escrita; quem move o ponto é o `ConnectTo`.
> **(3) Undo:** as 5 operações (criar/apagar/renomear/re-colar/mudar âncora) entram no undo normal do Studio;
> para não sujar a pilha, `Application.BlockUndo()` — **não há parâmetro `bWithUndo`**.
> 🔑 **O undo do Studio é por DOCUMENTO:** sem o **editor do XControl aberto**, o `Ctrl+Z` não desfaz nada
> disso — e **não é falha da API**. ✅ Medido no **7.0.618**; foi a armadilha de método que quase
> fabricou um FAIL nos testes.
> **(4) Índice base 1**, ao contrário de várias coleções antigas do E3.
>
> 🔎 **Para saber em que slot colar** use a coleção somente-leitura `Obj.Slots` (≥ `7.0.623`) —
> `AddSlot(objInterno, objInterno.Slots.Item(i).Name, "Terminal1")`. Ver
> [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md).
>
> **Por que isso importa:** a validação de classes do `ImportToScreen` (Power/Water) exige, além das XProperties
> `SourceObject`/`Orientation`/`ColorMode`/`ShowTerminals`, os **pontos de conexão** — logo, com o `def.Slots`, uma
> classe de display substituta passa a **nascer 100% por script**. É o próprio teste de aceitação da funcionalidade:
> montar por script um XControl com `Terminal1`/`Terminal2`/`Terminal3` + as 4 XProperties e conferir que ele
> **não** aparece em vermelho em *Preferências de Importação para Telas > Bibliotecas*. Ver
> [`elipse-power`](../elipse-power/SKILL.md) — e, para o análogo hidráulico (que exige até `Terminal4` e usa
> `ObjectColor` no lugar do `ColorMode`), [`elipse-water`](../elipse-water/SKILL.md).
>
> 🕰️ **BUILDS `< 7.0.614`: OS SLOTS ERAM GUI-ONLY** *(nota histórica — o 7.0.614 fechou isto; mantida porque
> ainda se dá suporte a builds anteriores)* — ✅ medido em
> `Elipse Water 7.0.579` (com controle positivo e negativo). A definição de XControl
> **não expunha** a coleção: `def.Slots`, `def.ConnectionPoints` e mais 7 nomes plausíveis (`ConnectionPoint`,
> `Slot`, `Terminals`, `Points`, `SlotEditor`, `ConnectionInfos`, `Connections`) devolviam **`438`
> (`0x1B6`)** — o **mesmo** erro de um membro inventado (`def.ZZZNaoExiste`), enquanto `def.Properties`
> respondia `Err=0` na **mesma** definição. Idêntico em 4 objetos: XControl próprio recém-criado **e**
> `WaterControls.Pump`/`.Tank`/`.Pipe` (libs padrão, que **têm** terminais de verdade). **Nesses builds** (e só
> neles), um XControl **com** terminais só se faz **duplicando pela GUI** um que já os tenha; **sem** terminal
> era 100% scriptável. A partir do **7.0.614** nada disso vale — ver o callout `def.Slots` acima.

---

### 🧪 Receitas — biblioteca de símbolos por `/runscript` (E3 7.0.633–655)

Validadas no Power 7.0.652 (`/runscript /SILENT` + releitura após reabrir o Domínio, e runtime com Viewer).

- **XProperty tipada com XObject antes do registro:** `p.Type = "Lib.xoAC"` antes de `SaveAll` + `RegisterLibraries`
  dá **`0x80004005`**, e o `Type` **fica `"Variant"`** (sob `On Error Resume Next`, passa calado e a instância nasce
  com a propriedade errada). Ordem que funciona: **criar os XObjects → `SaveAll` → `RegisterLibraries 1` → só então
  tipar** as XProperties dos XControls.
- **Editar uma definição existente:** `RegisterLibraries -1` → `GetElipseX("Lib.xc…")` → alterar → `SaveAll` →
  `RegisterLibraries 1`. A propriedade nova persistiu. A definição **não tem `Width`/`Height`**: `def.Width` = **438**
  (`0x1B6`); o tamanho é das instâncias.
- **Script idempotente:** `def.Properties.Item("NaoExiste")` sob `On Error Resume Next` dá **erro 5** (existe = `Err 0`).
  Atenção: no erro o `Set` não acontece, e a variável **mantém o objeto anterior**. Teste `Err.Number`, não `TypeName`.
- **Associação dentro da definição a tag do Viewer** (`CreateLink "BackgroundColor", "Viewer1.CorA.Value"`) é aceita
  e persiste em design-time.
- **XProperty de caminho (XObject/IOTag/InternalTag) guarda String e resolve para o objeto em runtime** (medido no
  Viewer, 7.0.652): em design-time o valor é `String` e aceita o texto; no Viewer, `TypeName(fp.Alvo)` = `InternalTag`.
  Em runtime, atribuir o caminho como texto (`fp.Alvo = "Dados.T1"`) funciona (`Err 0`); **`Set fp.Alvo = GetObject(...)`
  = 438** e **`fp.Links.CreateLink "Alvo", ...` = 5**. Concatenar `fp.Alvo` numa String lê o `Value` do objeto resolvido.
  Mesmo padrão "string-path" da `xoScadaSource.Tag` do PlantModel (`creating-scripts-by-scripts`).
- **Mudar o `Width` de uma instância** estica o desenho interno: a instância reescala os filhos para caber no
  retângulo dela.
- **Não associe o `X` de um desenho interno para fazer barra:** os filhos da instância vivem em **coordenadas da
  Tela** (o reescalonamento os move para a posição da instância), então o valor vira posição e a barra "anda". Use
  **`HorizontalPercentFill`**/`VerticalPercentFill` (ver `elipse-screen-objects`).

## The 3 types of ElipseX

| Type | Side | Visual? | Instance lives in | Use case |
|------|------|---------|--------------------|----------|
| **`XControl`** | Client (Viewer/Studio) | ✅ Yes | Screens (`.prj`) | Reusable visual widget — motor display, gauge, custom button, alarm panel |
| **`XObject`** | Server (Data Server) | ❌ No | DataFolder (`.prj`) | Reusable data/logic structure — "Motor data" with Status, Speed, RunTime |
| **`XFolder`** | Server (Data Server) | ❌ No | DataFolder (`.prj`) | Like XObject but acts as a folder — can contain other objects |

> **DEFINITION vs INSTANCE:** The *definition* lives in a `.lib` file (added to the Domain, registered). The *instance* is what you drop into a Screen (for XControl) or DataServer (for XObject/XFolder) — it consumes the definition.

### Quick mental model

```
                                              .lib (library)
                                           ┌────────────────────┐
                                           │  XControl MotorA   │  ← DEFINITION
                                           │    (props: Estado, │
                                           │     Velocidade)    │
                                           │    + drawings      │
                                           └─────────┬──────────┘
                                                     │ registered
                                                     ▼
                                              .prj (project)
                                           ┌────────────────────┐
                                           │  TelaSinotico:     │
                                           │   MotorA1 ◄────────┼── INSTANCE
                                           │   MotorA2 ◄────────┼── INSTANCE
                                           │   MotorA3          │  (3 separate instances
                                           └────────────────────┘   of the same XControl)
```

---

## Definition-level properties (on the XControl/XObject/XFolder *definition*)

Besides the XProperties you add, the **definition object itself** (the XControl/XObject/XFolder class in the `.lib`) exposes its own class-level properties. These control how the class shows up in menus, naming of new instances, icon, and tag/alarm behavior of instances. Confirmados. Like everything on the definition, these are normally set in the Studio GUI (the definition is not reachable via script — see "LEIA PRIMEIRO"), but they're documented here for completeness and for reading the `.lib` model.

| Property | Type | Scope | Description |
|----------|------|-------|-------------|
| `FriendlyName` | String (BSTR) | all 3 | Nome amigável da classe exibido nos menus do Studio (em vez do nome interno) |
| `InstanceName` | String (BSTR) | all 3 | Nome-base default dado a novas instâncias criadas a partir desta classe (ex.: `Motor` → `Motor1`, `Motor2`, …) |
| `Category` | String (BSTR) | all 3 | Categoria usada para **agrupar** a classe nos menus/paleta do Studio |
| `IconPath` | Image (BSTR) | all 3 | Caminho/nome do arquivo de imagem usado como **ícone** das instâncias |
| `EnableTagBehavior` | Bool | all 3 | True → instâncias passam a se comportar **como um tag** (expõem `Value` / `Quality` / `TimeStamp`), podendo ser historiadas/linkadas como tag |
| `ValueMode` | enum `EValueMode` | all 3 | Modo do `Value` quando `EnableTagBehavior=True`: **`0`=vmUndefined / `1`=vmAnalog / `2`=vmDiscrete** |
| `Contexts` | String (BSTR) | **XControl só** | Variável de contexto usada em expressões de Link dentro da definição (não existe em XObject/XFolder) |
| `DefaultIsAlarmArea` | Bool | **XObject/XFolder só** | True → a propriedade `IsAlarmArea` já nasce habilitada nas instâncias (área de alarme por padrão; não existe em XControl) |

> **`EnableTagBehavior` + `ValueMode`** são o mecanismo pelo qual "qualquer ElipseX pode agir como tag" (Value/Quality/TimeStamp) — relevante para historização e links que tratam a instância como fonte de dado. `Contexts` é exclusivo de **XControl** (cliente/visual); `DefaultIsAlarmArea` é exclusivo de **XObject/XFolder** (server-side).

> **`IconPath` referencia um RECURSO do volume (`[~Nome]`), NÃO um caminho de disco** (infra desde 4.8). O ícone é um recurso embutido no PRJ/LIB, apontado como **`[~Nome]`**. ✅ **VALIDADO 100%-script no 7.0.568:** insira o recurso com **`Application.InsertResource(Volume, ArquivoImg, [Nome])`** (funciona em PRJ **e** LIB) e **sete `def.IconPath = "[~Nome]"`, `def.FriendlyName`, `def.InstanceName`** na definição (obtida por `CreateFile` ou `GetElipseX`) — os 3 são setáveis por script e **PERSISTEM** (relidos após `SaveAll`+`GetElipseX`, todos `Err=0`). A **`PowerControls.lib`** passou a trazer `FriendlyName`+`IconPath` nos seus XControls no **7.0** — ex.: `Breaker`→"Disjuntor/Religador" `[~PowerBreaker.ico]`; os 2 controles internos (`XPowerCurrentDirection`/`XPowerMenuCreator`) ficam sem ícone/nome.

### 🔬 Anatomia de um XControl de biblioteca comercial — o caso `WaterControls`

Dissecar um XControl pronto ajuda a escrever os seus. Os 40 controles de equipamento da `WaterControls.lib`
(7.0.612) seguem todos o mesmo esqueleto, e a mecânica é reaproveitável em qualquer lib de simbologia:

| filho | papel |
|---|---|
| `DR_Equipment` (`DynamicRotate`) → `Symbol` (`DrawGroup`) | o desenho do equipamento; o `DynamicRotate` é o que faz o símbolo girar |
| `DR_Connector` / `DR_Connector2` (`DynamicRotate`) → `Connector<n>` (`DrawGroup`) | os pontos de conexão, **em dois grupos** (T1/T2 num, T4/T3 no outro), cada um com seu `DynamicRotate` |
| `TerminalNumbers` (`DrawGroup`) → `Texto1..4` (`DrawString`) | os rótulos "1".."4" dos terminais |
| `DM_ShortName` (`DynamicMove`) → `AliasName` (`DrawString`) | o rótulo do objeto, que acompanha o controle |
| `_ObjArea` (`DrawRect`) | a área clicável |
| `XWaterMenuCreator1` | o menu de contexto do objeto |

Três lições da dissecação:
- **Símbolo e conectores giram por `DynamicRotate` separados ligados à MESMA fonte** (a `Rotation` do objeto
  de dados). É isso que mantém terminal e desenho coerentes em 0/90/180/270 — e, se um deles não estiver ligado
  à mesma fonte, aparece o sintoma clássico "o símbolo girou mas o terminal não".
- 🔴 **`TerminalNumbers` NÃO está sob `DynamicRotate` e nasce invisível.** É rótulo de layout do autor da
  lib: se você o tornar visível, os números aparecem sempre na posição de 0°, independentemente da rotação
  real. **Não sirva dele como oráculo de teste** — mas ele é ótimo para *ler por script de que lado cada
  terminal foi desenhado* (compare o `X`/`Y` de cada `Texto<n>` com o centro do controle).
- O tamanho do controle instanciado é **fixo** (6070×3450 unidades na `WaterControls`), independente do
  `Size` do item no modelo — quem dimensiona o desenho é a Tela, não o objeto.

### 🗂️ Como `Category` se traduz no menu Inserir (a regra é assimétrica)

O agrupamento por categoria existe desde o **7.0.569**. 🔴 **A regra de exibição DIFERE entre ElipseX e as outras
LIBs** — o design final ficou:

| LIB | Regra |
|---|---|
| **ElipseX** | A **LIB é SEMPRE submenu** → `LIB → Categoria → classe`, tenha ela 1 ou N classes/categorias. Antes do design final, uma LIB com **um único** XControl categorizado mostrava a categoria **direto na raiz** (sem a LIB) — inconsistente com 2+. |
| **não-ElipseX** | Critério = **contagem de categorias** (incluindo a raiz): **1** categoria → LIB **omitida** (categoria/classe direto no menu); **2+** → LIB vira submenu. |
| **sem categoria** | Vale a regra antiga: omite a LIB se houver só **1** classe inserível daquela LIB. |

- Prefixe com **`~`** para ordenar por último — convenção adotada nas libs padrão (`~Utils` agrupa os controles
  internos, de modo que **nenhuma classe fique sem categoria**).
- Referências reais de categorização para copiar: **`PowerControls`** (7 categorias + `~Utils` —
  espelha os objetos de dados do Power) e **`WaterControls`** (19 categorias + `~Utils`, ícones
  reaproveitados do modelador hidráulico). Ver [`elipse-power`](../elipse-power/SKILL.md) / [`elipse-water`](../elipse-water/SKILL.md).
- ⚠️ **Limite conhecido:** ainda pode haver conflito de nome quando o usuário tem um **ActiveX próprio**
  com uma única classe cujo nome colide com uma classe padrão do E3.
- O veredito é o **próprio menu** — os menus do Studio **não são UIA**, logo não há como dirigi-los headless; o que
  se verifica por script é a *fonte* (`GetElipseX(...).Category`/`.FriendlyName`/`.IconPath`).

---

## XMethod — the Property Definition object

Each XProperty defined on an ElipseX is internally represented by an object of type **`XMethod`** ("Definição de Propriedades"). Despite the name, **it is NOT a method** — it's the property-definition descriptor.

### XMethod properties

| Property | Type | Description |
|----------|------|-------------|
| `DefaultValue` | Variant | The initial value when an instance is created |
| `ExposableToOpc` | **enum `EExposableToOpc`: `0`=eDontExpose / `1`=eExpose / `2`=eExposeAsReadOnly** (NÃO é Bool!) | Se/como a XProperty é exposta via OPC UA |
| `HelpString` | String | Help text shown in the Studio Properties pane |
| `Persistable` | Bool | If True, the value is saved in the `.prj` (persists across project saves) |
| `Public` | Bool | If True, visible from outside the library; if False, the property is private/internal |
| `Retentive` | Bool | If True, the value survives server restarts |
| `Type` | **String (BSTR) read/write** | **Nome do tipo aceito pela XProperty — STRING livre, NÃO enum.** Primitivos confirmados 561: `Boolean`/`Double`/`String`/`Integer`/`Long`/`IOTag`. 🟢 **Pode ser o NOME DE UMA CLASSE** (composição — XProperty tipada como outro ElipseX/objeto: `p.Type = "Lib.DadosMotor"`); 🔴 mas o tipo é **gravado SEM a biblioteca** — o readback devolve só `DadosMotor`: se outra lib carregada (inclusive a de objetos nativos, que carrega primeiro) tiver classe com o mesmo nome, a XProperty passa a usar ESSA classe. **Regra:** dê à classe ElipseX um nome que não exista em nenhuma outra lib carregada. |

### XMethod event

| Event | When fires |
|-------|------------|
| `OnPropertyChanged` | When the XProperty's value changes — use to trigger logic on value changes |

---

## ElipseX events (common to XControl/XObject/XFolder)

| Event | When fires | Where runs |
|-------|------------|------------|
| `Constructor()` | When an instance is first activated/initialized | Runtime — Viewer or Server |
| `CustomConfig()` | When user right-clicks the instance → **"Configurar"** | ⚡ **Studio context** (NOT Viewer runtime). Used for design-time automation. |
| `OnStartRunning()` | When the instance starts running | Runtime |

> 🔴 **A DEFINIÇÃO de XControl não tem evento `Click`.** Para área clicável dentro do XControl: um `DrawRect` interno com **`FillStyle = 10`** (`MouseArea`) e, no `Click` dele, `Parent.<XProp>` para chegar às XProperties do XControl (medido em E3 x64 7.0.633, 08/10/2026).

### `CustomConfigText` property

A property of the **definition** that controls the menu label:

| If `CustomConfigText = ""` | If `CustomConfigText = "Setup do Motor"` |
|---|---|
| Menu shows **"Configurar"** | Menu shows **"Setup do Motor"** |

The "Configurar" menu only appears on instances whose definition has a script in `CustomConfig`.

### ⚡ `CustomConfig` is the Studio-context entry point

This event is **the** entry point for design-time scripts in the `[?Server]` ecosystem:
- Runs while you're in the Studio (project is open, but instances are NOT live)
- Has access to design-time APIs: `Application.CreateFile`, `Application.CreatePRJ`, `Application.CreateFolder`
- Has access to runtime APIs for objects that exist
- This is **why** the `Setup_Studio.vbs` pattern in `elipse-project-installer` skill works
- 🔴 **Até o 7.0.641, o script da CLASSE não deve destruir o objeto em que roda.** O CustomConfig (e o Constructor) da definição roda sobre a instância: nesses builds, não chame dali `Application.DeleteFile` na Tela que hospeda a instância, `Application.CloseDomain` nem `Application.DefragVolume` da própria lib — faça a operação destrutiva fora do script da classe (script da Tela ou `/runscript`). Vale também para XObject, XFolder, Constructor e para a instância que remove a si mesma (`Parent.DeleteObject Name`). Desde o **7.0.642** o chamador retoma (`RunEvent` volta `Err=0`) e a operação é feita.

See [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) for the editor's fixed `Sub <XControlName>_CustomConfig()` wrapper and naming rules.

---

## Accessing XProperties

### From INSIDE the ElipseX (in scripts of internal events)

XProperties of the OWNING ElipseX are accessible **by name directly**:

```vb
Sub XControl1_OnStartRunning()
    ' Set XProperty by direct name:
    Propriedade1 = True

    ' Or qualified with the ElipseX name:
    XControl1.Propriedade1 = True
End Sub
```

### Accessing INTERNAL objects of the ElipseX

Use the `Item(name)` method (NOT direct access):

```vb
Sub XControl1_OnStartRunning()
    Item("Texto1").Value = "motor"
    Item("Retangulo1").ForegroundColor = RGB(212, 208, 20)
End Sub
```

> Important: even from inside scripts, you go through `Item("name")` to reach internal drawings/objects. There's no implicit `with` context.

### From OUTSIDE the ElipseX (a Tela's script accessing an XControl instance)

For XControl instances on a Screen:

```vb
Sub CommandButton1_Click()
    Screen.Item("XControl11").Propriedade1 = True
    ' Or relative to current context:
    Parent.Item("XControl11").Propriedade1 = True
End Sub
```

For XObject/XFolder instances in a DataServer:

```vb
' Access via full path:
Application.GetObject("Dados.XObject11").Valor = 123

' Or with Item():
Application.GetObject("Dados").Item("XObject11").Valor = 123
```

### 🔒 Encapsulation: internal objects are NOT externally accessible

A critical design principle:

```vb
' DOES NOT WORK — internal objects (drawings, sub-objects) are not visible:
Screen.Item("XControl11").Texto1.Value = "motor"     ' ❌

' Correct way — expose intent via an XProperty:
'   1. Add XProperty "Texto" to the XControl definition
'   2. Internally link Texto1.Value to the XControl's Texto XProperty
'   3. From outside:
Screen.Item("XControl11").Texto = "motor"             ' ✅
```

This boundary makes ElipseX a real **encapsulated component**: only the contract (the XProperties) is exposed.

---

## Composition: XControl referencing an XObject

A powerful pattern for separating concerns: visual lives client-side, data lives server-side. **N visual instances share 1 data instance.**

### Pattern

```
XObject MotorADados            (defined in lib, instance in DataServer)
  ├── Estado (Bool)
  ├── Velocidade (Double)
  └── ... other properties ...

XControl MotorA                 (defined in lib, instance in Screen)
  └── MeusDados (Type = MotorADados)   ← XProperty whose type is another ElipseX
```

### Inside the XControl definition

Link drawings to the COMPOSED XObject's properties:

- `OverrideFillColor` ← `MotorA.MeusDados.Estado` (digital binding)
- Display `Value` ← `MotorA.MeusDados.Velocidade`

### When dropping instances on the Tela

- Drop `MotorA1`, `MotorA2`, `MotorA3` on the Tela
- For each instance, set the `MeusDados` XProperty to point to the corresponding `MotorADados` instance in DataServer:
  - `MotorA1.MeusDados` → `Dados.Motores.Motor01Dados`
  - `MotorA2.MeusDados` → `Dados.Motores.Motor02Dados`
  - …
- 🔴 **Por script, atribua o CAMINHO como TEXTO** (`inst.MeusDados = "Dados.Motores.Motor01Dados"`): `Links.CreateLink` nessa XProperty tipada como outro ElipseX **falha** (medido em E3 x64 7.0.633, 08/10/2026).

### Benefit

- The motor's **state** lives on the server (single source of truth, shared between all viewers)
- The **visual** is reused — change `MotorA` once, all N instances update
- You can build **multiple visual representations** of the same motor (`MotorA`, `MotorACompacto`, `MotorAListView`) all pointing to the same data

> 🔴 **Link indireto indexado por outro link indireto (`[F1.F2]`) — até o 7.0.632, prefira o caminho direto.**
> Quando uma propriedade-objeto (`F1`, ligada a `Dados.F1`) é usada como índice de outro link indireto
> (`[F1.F2]`, `[F1.F2].DocString`), nesses builds (desde a 6.8) atualizar a aplicação em execução (por exemplo,
> editar o objeto `Dados` e aplicar) faz o link não reconectar no Viewer aberto depois disso, e **todos os
> links da Tela** ficam Null com qualidade 0, inclusive os que não têm relação com o XObject. A partir do
> 7.0.633 o link reconecta. Em build anterior ao 7.0.633: reiniciar os objetos afetados, ou não criar link
> indireto só como atalho para filho de um objeto que já é alcançado por link indireto (use o caminho direto
> `F1.F2`). Diagnóstico: se a Tela inteira perde os valores depois de uma atualização a quente, procure `[X.Y]` indexado por
> propriedade-objeto antes de suspeitar do servidor.

> 🔵 **Cadeia de XProperties tipo objeto acompanha a troca do objeto em runtime — corrigido no
> 7.0.635.** Uma XProperty tipo objeto ligada a outra XProperty tipo objeto de outro ElipseX (`XObject22.P1` →
> `XObject21.P1` → …) passa a ser atualizada quando o objeto de origem muda com o Domínio rodando: projeto do
> objeto desativado/reativado, link da origem trocado, ou link inválido (todos os níveis vão para `Nothing`). O
> estado final é o mesmo de iniciar o Domínio já naquela situação. **Antes do 7.0.635** só o primeiro nível
> acompanhava; os seguintes continuavam com o objeto antigo e **qualidade boa** até reiniciar o Domínio. Mudar
> o `Value` de um tag interno ligado à XProperty (quando o `Value` contém um objeto) **não** é troca de objeto
> e não gera aviso.

### Canonical example from the official docs

```
XObject MotorADados:
  - Estado (Bool)
  - Velocidade (Double)

XControl MotorA:
  - MeusDados (Type = MotorADados)
  - Internal binding: OverrideFillColor ← MotorA.MeusDados.Estado
  - Internal binding: Display.Value ← MotorA.MeusDados.Velocidade
  - Internal: Button "Liga/Desliga" toggles MeusDados.Estado

In DataServer:
  Dados.Motores.Motor01Dados (MotorADados instance)
  Dados.Motores.Motor02Dados (MotorADados instance)

In Tela:
  MotorA1.MeusDados = "Dados.Motores.Motor01Dados"
  MotorA2.MeusDados = "Dados.Motores.Motor02Dados"
```

---

## Internal-binding format

When configuring associations **inside** the ElipseX definition (linking a drawing's property to an XProperty), use the format:

```
NomeDoControle.NomeDaPropriedade
```

Example:
- Inside the XControl `MotorA` definition, in the `OverrideFillColor` binding of the motor drawing:
  - Source: `MotorA.Estado` (not just `Estado` for the binding source)
- Or, for a composed type:
  - Source: `MotorA.MeusDados.Estado`

---

## When to choose XControl vs XObject vs XFolder

| Scenario | Best choice |
|----------|-------------|
| Reusable visual widget (motor display, gauge, valve icon) | **XControl** |
| Reusable server-side data structure (pump data, sensor reading + alarms) | **XObject** |
| Reusable server-side grouping with sub-objects (subsystem with tags + alarms) | **XFolder** |
| Visual that needs to share state across N displays | **XControl + XObject composition** (canonical pattern) |
| Need value to persist across project saves | XProperty with `Persistable = True` |
| Need value to survive server restart | XProperty with `Retentive = True` |
| Want to expose data via OPC | XProperty with `ExposableToOpc = True` |
| Internal helper property, not visible from outside | XProperty with `Public = False` |

---

## Naming and registration workflow

1. Open the Studio, create the library (`File → New → Library`)
2. Insert XControl/XObject/XFolder via right-click on the library
3. Define the XProperties (UI: XControl menu → Property Definitions)
4. Add internal objects (drawings for XControl, sub-objects for XFolder)
5. Wire internal associations (e.g., `OverrideFillColor ← MotorA.Estado`)
6. Save the library
7. Add library to Domain (`Domain → Add existing file`)
8. **Register the library** (`Domain → Register libraries`) — required for instances to appear in the palette
9. Drop instances on Screens (XControl) or DataServer (XObject/XFolder)
10. Configure each instance's XProperties (links to real tags or other objects)

---

## Creating XControl INSTANCES via script (confirmed)

While the **definition** of an ElipseX (in `.lib`) must be created in the Studio UI, you **can** create **instances** of XControls inside a Screen at design time using `AddObject` with the `<LibName>.<XControlName>` ClassName pattern:

> 🔴 **`AddObject` cria INSTÂNCIA numa Screen, mas NÃO adiciona drawings DENTRO de uma instância:** a estrutura interna da instância é **fechada** — `Me.AddObject "DrawString", ...` falha com `0x80004005` (sem aviso prévio). Adicionar/remover drawings internos só na **definição**, via GUI. Ver "Modificar estrutura da instância: BLOQUEADO" abaixo.

```vb
' From within a Screen's CustomConfig (Studio design-time context):
Sub TelaPrincipal_CustomConfig()
    Set tela = Application.GetObject("TelaPrincipal")
    Set obj = tela.AddObject("PowerControls.GenericItem")
    obj.X = 6588
    obj.Y = 7400
End Sub
```

Confirmed pattern:

| Aspect | Detail |
|--------|--------|
| Context | `CustomConfig` (Studio design-time) |
| Method | `Screen.AddObject(className)` |
| ClassName format | `"<LibName>.<XControlName>"` (e.g. `"PowerControls.GenericItem"`, `"LibMineracao.DisplayNivel"`) |
| What's created | One INSTANCE of the XControl inside the Screen |
| Configurable after creation | `obj.X`, `obj.Y`, plus any **public XProperty** of the definition (e.g., `obj.Estado = True`) |

> **⚠️ Known quirk:** instances created via script may render differently from instances added via the right-click "Insert" menu, until the project is saved, closed, and reopened. After the round-trip they render correctly. If you generate many XControls programmatically, plan for this save-and-reload step.

### Classe ou biblioteca com PONTO no nome — colchetes (a partir do 7.0.650)

O Studio sempre aceitou ponto no nome de um ElipseX (`X1.Test`), mas o `AddObject` trata cada ponto como separador
(`Lib.Classe` ou `Pacote.Lib.Classe`). A partir do **7.0.650**, a parte do nome que tem ponto, ou que começa com
espaço, vai **entre colchetes**, como nos caminhos de objetos. Vale para `Screen.AddObject`, para o `AddObject` do
servidor (XObject num DataServer) e para o `Type` das XProperties, no Studio e no Viewer.

| Nome no AddObject | Biblioteca | Classe |
|---|---|---|
| `[X1.Test]` | qualquer biblioteca | X1.Test |
| `MinhaLib.[X1.Test]` | MinhaLib | X1.Test |
| `[MinhaLib].[X1.Test]` | MinhaLib | X1.Test |
| `[Minha.Lib].Bomba` | Minha.Lib | Bomba |
| `[Minha.Lib].[X1.Test]` | Minha.Lib | X1.Test |
| `Pacote.[Minha.Lib].[X1.Test]` | Minha.Lib (o pacote é ignorado) | X1.Test |
| **Sem colchetes, cada ponto separa, como antes** | | |
| `X1.Test` | X1 | Test |
| `MinhaLib.X1.Test` | X1 (`MinhaLib` é lido como pacote) | Test |

- Nomes com espaço, hífen, til ou acento também funcionam entre colchetes: `MinhaLib.[Lava Louça]`,
  `[Lib Espaço].Motor2`, `[Minha.Lib].[Válvula.Gás]`.
- O Studio mostra a classe do mesmo jeito: a janela de Propriedades traz `MinhaLib.[X1.Test]`, e o menu de tipos
  da XProperty traz `[X1.Test]`. `XMethod.Type = "[Obj.A]"` é aceito e relido.
- Erros: colchete sem fechar (`MinhaLib.[X1.Test`) dá o erro **5** do VBScript (argumento inválido); nome
  inexistente continua dando `0x80004005`, sem descrição.
- 🔴 **Até o 7.0.649** nenhuma forma cria classe com ponto no nome, com ou sem colchetes. Nesses builds,
  renomeie o ElipseX para um nome sem ponto.
- No **Viewer**, o nome curto (`X1Test`, sem a biblioteca) só resolve depois que a biblioteca foi carregada; no
  Studio resolve sempre. Em runtime, prefira `Lib.Classe`.

---

## ✅ Acesso a instâncias e definições via script — CONFIRMADO EMPIRICAMENTE (2026-05-26)

Bateria de testes rodados em Studio design-time (CustomConfig de instância de XControl numa Tela). Resultados:

### Como acessar a INSTÂNCIA do XControl (de dentro do seu próprio CustomConfig)

| Estratégia | Resultado | Observação |
|-----------|-----------|------------|
| `Me` | ✅ **funciona** | retorna a instância. `TypeName(Me)` = nome do XControl; `Me.Name` = nome da instância (ex: `XProbe2_XControl1`) |
| `Screen.Item("NomeDaInstancia")` | ✅ **funciona** | ex: `Screen.Item("XProbe2_XControl1")` |
| `Me.Parent` | ✅ **funciona** | retorna a `Screen` que contém a instância |
| `Application.GetObject("LibName.XControlName")` | ❌ **retorna `Empty`** | **NÃO funciona em Studio context** (apesar do que outras docs sugerem) |
| `Application.GetObject("XControlName")` | ❌ **retorna `Empty`** | idem |
| `Application.GetObject("LibName")` | ❌ **retorna `Empty`** | a lib não é acessível como objeto via GetObject em Studio |
| `instance.Definition` / `.ClassDef` / `.Class` | ❌ **retorna `Empty`** | **não há propriedade para alcançar a definição a partir da instância** |

> ⚠️ **`Empty` ≠ `Nothing`.** `GetObject` para esses casos retorna um Variant `vbEmpty` (não `Nothing`). Cheque com `VarType(x) = 0` (vbEmpty), **não** apenas `Is Nothing`, senão você passa por engano. Erro comum de probe.

### Lendo XProperties de uma instância

| Estratégia | Resultado |
|-----------|-----------|
| `instance.NomeDaXProperty` (acesso direto) | ✅ **funciona** — ex: `Me.Probe1` retornou `12.5` |
| `instance.Methods` / `.XProperties` / `.XMethods` / `.Properties` (coleção p/ enumerar) | ❌ **não existem na instância** — não dá para iterar as XProperties via coleção |

→ Você lê/escreve uma XProperty **se souber o nome** (`instance.MinhaProp`), mas **não consegue ENUMERAR quais XProperties existem** a partir da instância (a coleção de XMethods não é exposta na instância). **Já o `XMethod.Type` (Open Question #4) está RESPONDIDO via API: é uma `String` (BSTR) read/write com o nome do tipo aceito (`"Boolean"`, `"Double"`, `"String"`, `"IOTag"`…), NÃO um enum numérico.** A limitação remanescente é só de *enumeração pela instância* — não do tipo do valor.

### Modificar estrutura da instância: BLOQUEADO

```vb
Me.AddObject "DrawString", True, "ProbeDS"
' ❌ ERRO 0x80004005:
'   "Não é permitido adicionar um objeto do tipo 'DrawString'
'    como filho de 'TelaProbe.XProbe2_XControl1' na função AddObject."
```

A **instância** de um XControl é estruturalmente **fechada** — não aceita `AddObject` de drawings internos. Modificar a estrutura interna (adicionar DrawString, XProperty, Links) só na **definição**, via GUI do Studio.

### Resumo das implicações para as Open Questions

| Pergunta | Veredito empírico |
|----------|-------------------|
| **#1 Criar definição ElipseX via script** | ❌ **IMPOSSÍVEL confirmado.** `CreateFile` só opera em `.prj` (sempre anexa `.prj` ao 1º arg); `Panel.XControl/XObject/XFolder` são ClassNames reconhecidos (erro `0x8004F018`, distinto de classe inválida `0x80004005`) mas rejeitados em `.prj` por serem objetos de `.lib`. Não há API para criar dentro de `.lib`. |
| **#2 AddXProperty via script** | ❌ Não testável pela instância (definição inacessível). Estrutura da instância é fechada (`AddObject` bloqueado). **GUI-only.** |
| **#4 XMethod.Type valores** | ✅ **RESPONDIDA: `Type` é uma `String` (BSTR) read/write** = nome do tipo aceito (`"Boolean"`/`"Double"`/`"String"`/`"IOTag"`/…), **não enum numérico**. (Continua valendo: a coleção de XMethods não é *enumerável* pela instância — mas isso é outra limitação, não o tipo do valor.) |

> 🟢 **(≥7.0.562 — ver seção "🟢 NOVO"): a DEFINIÇÃO já é scriptável** (`CreateLIB` / `CreateFile` em `.lib` / `GetElipseX` / `def.Properties` / `RegisterLibraries`). A regra abaixo vale p/ **builds sem essa API** (era verdade quando os testes rodaram, 2026-05-26):
>
> **Regra prática (builds sem essa API):** definições ElipseX (XControl/XObject/XFolder, suas XProperties e estrutura interna) são **100% GUI-only**. Via script você só: (a) cria **instâncias** com `Screen.AddObject("Lib.XControl")`; (b) lê/escreve **XProperties públicas conhecidas** pelo nome; (c) acessa a instância via `Me` ou `Screen.Item(...)`.

---

## TableBind and MultiSourceBind — confirmed structure

Both Table-based bind types are **collections of rows**. Confirmed structure:

### Collection interface (shared)

| Member | Type | Description |
|--------|------|-------------|
| `Count` | property (read-only) | Number of rows |
| `InsertRow` | method | Adds a new row |
| `RemoveRow(idx)` | method | Removes a row |
| `Item(idx)` | method | Returns the row at index (1-based) |
| `For Each` | iteration | Supported on the collection |

### Row of a **TableBind** (BindType for "by table" — value-driven)

The row has fixed values applied when the source value falls in the `[Min, Max]` range:

| Row property | Description |
|--------------|-------------|
| `Min` | Lower bound (inclusive) of the source-value range |
| `Max` | Upper bound (inclusive) of the source-value range |
| `Value` | Value applied to the target property when source ∈ [Min, Max] |
| `Blink` | Bool — whether the row triggers blinking |
| `BlinkValue` | Alternate value used while blinking |

> 🔴 **Gotcha crítica — escolha do ALVO da TableBind dentro de um XControl (validado empiricamente 2026-06-09):**
>
> Cenário comum: XControl `DisplayNivel` tem um DrawString interno cujo TableBind muda a **cor do texto** conforme o valor da XProperty.
>
> **Pegadinha:** mesmo que `ForegroundColor` apareça como opção na lista de propriedades alvo do DrawString, **bindar a TableBind em `ForegroundColor` NÃO muda a cor do texto** — fica branco/default em runtime. **O alvo correto é `TextColor`.**
>
> Mesma regra do **Gotcha #0 da skill `elipse-screen-objects`** (DrawString usa Value + TextColor, não Caption + ForegroundColor) — só que aplicada ao **alvo de uma Associação** ao invés da configuração estática.
>
> **Pattern correto:**
> - GUI: Propriedades → Associações → linha **`TextColor`** → Nova Associação por Tabela → Fonte = XProperty (ex: `Nivel`)
> - Script (instância da definição): `Me.Item("DisplayValor").Links.CreateLink "TextColor", "Nivel", 4`  ← `4 = bsTable`
>
> Sintoma quando se erra (binda em `ForegroundColor`): valor da XProperty muda corretamente, mas a cor do texto NÃO muda. Sem erro, sem aviso. Inspecionar painel de Associações → trocar alvo para `TextColor`.

### Row of a **MultiSourceBind** — `CreateLink(prop, source, 6)`

The row reads from a **different source per row** (confirmed BindType `6`):

| Row property | Description |
|--------------|-------------|
| `Min` | Lower bound (inclusive) for the "selector" source value |
| `Max` | Upper bound (inclusive) |
| `Source` | Path to the property whose value to read for this row |

### Recipe — MultiSource at runtime (confirmed)

```vb
' Pick the "active" source based on a status tag's value:
Dim mb : Set mb = Screen.Item("Display1").Links.CreateLink("Value", "Dados.ModoOperacao.Value", 6)

mb.InsertRow
mb.Item(1).Min = 0
mb.Item(1).Max = 0
mb.Item(1).Source = "Dados.ValorManual.Value"

mb.InsertRow
mb.Item(2).Min = 1
mb.Item(2).Max = 1
mb.Item(2).Source = "Dados.ValorAutomatico.Value"
```

> 🔴 **`RemoveRow` com o objeto em execução.** **A partir do 7.0.680**, a linha removida (ativa ou inativa, com
> `AdviseAll` ligado ou desligado) para de alimentar a propriedade e o tag dela sai de varredura; remover a linha
> ativa **sem** Link (`Source` inválido) é seguro, e a linha que sobra continua funcionando depois de desativar e
> reativar o objeto. **Até o 7.0.679**, antes do `RemoveRow` troque o `Source` da linha por um caminho vazio ou
> desative o objeto: sem isso o Link da linha continua escrevendo na propriedade e mantém em varredura o tag de
> comunicação, mesmo depois de desativar o objeto.
>
> 🔴 **Reentrada durante a criação do Link da linha (associação múltipla ou de tabela).** **Até o 7.0.679**, não
> desative/reative por script um objeto com essas associações, não troque de novo o `Source` nem remova a linha
> enquanto o objeto ainda está sendo ativado: o tag do `Source` antigo pode continuar em varredura. **A partir do
> 7.0.680** isso é permitido e a linha fica no `Source` mais recente.

---

## ❓ Open questions — status atualizado após testes 2026-05-26

As perguntas abaixo foram **investigadas empiricamente** (ver seção "Acesso a instâncias... CONFIRMADO EMPIRICAMENTE"). Quando ainda não resolvidas, default para a GUI do Studio.

### 1. Creating an ElipseX DEFINITION programmatically — ❌ até 7.0 · 🟢 SUPERADO na 7.0 (≥7.0.562)

> 🟢 **7.0 (VALIDADO 7.0.561):** agora HÁ API — `CreateLIB` + `CreateFile` em `.lib` + `GetElipseX` (após `RegisterLibraries`) + `def.Properties` + `RegisterLibraries` (ver seção **"🟢 NOVO … POR SCRIPT"**). O veredito "IMPOSSÍVEL" abaixo vale p/ **builds sem essa API** (liberada a partir do 7.0.562; era correto quando os testes rodaram, 2026-05-26).

**Evidência de probe (CustomConfig Studio design-time):**
- `Application.CreateFile` **sempre anexa `.prj` ao 1º argumento**, qualquer que seja: passar `"LibProbe.lib"` faz buscar `LibProbe.lib.prj`; passar `"LibProbe"` busca `LibProbe.prj`. → **CreateFile opera EXCLUSIVAMENTE em `.prj`, nunca em `.lib`.**
- ClassNames `Panel.XControl`, `Panel.XObject`, `Panel.XFolder`, `XControl`, `XObject`, `XFolder` retornam erro **`0x8004F018` (sem mensagem)** — distinto de classe desconhecida (`0x80004005` "classe inválida"). Ou seja: **o engine RECONHECE esses ClassNames**, mas os rejeita num `.prj` (são objetos de `.lib`).
- `Lib.XControl`, `Library.XControl`, `Power.XControl`, `Panel.ElipseX`, `Panel.Library` → todos `0x80004005` (nomes inexistentes).
- `Application.GetObject("LibProbe")` → `Empty` (não dá pra `AddObject` numa lib via script).

→ **Conclusão DEFINITIVA: criar/editar uma definição ElipseX (XControl/XObject/XFolder) via script é IMPOSSÍVEL. Use a GUI do Studio.** Apenas **instâncias** são criáveis via `Screen.AddObject("Lib.XControl")`.

Histórico (consistente): tabela de ClassNames sem ElipseX, export de definição GUI-only, libs em runtime — não possível.

### 2. Adding an XProperty programmatically — ❌ pela instância · 🟢 pela DEFINIÇÃO na 7.0 (≥7.0.562)

> 🟢 **7.0 (VALIDADO 7.0.561):** `def.Properties.AddObject("XMethod", False, Nome)` na **definição** (obtida por `CreateFile` em `.lib` ou `GetElipseX` após registrar) cria XProperties por script. O texto abaixo (só GUI) vale p/ **builds sem essa API** (liberada a partir do 7.0.562) e segue correto p/ a **INSTÂNCIA** (estrutura fechada — XProperties só na definição, nunca na instância).

A definição não é alcançável por script (ver #1 + seção empírica). A **instância** tem estrutura fechada: `Me.AddObject "DrawString", ...` → erro `0x80004005` "Não é permitido adicionar objeto como filho da instância". Coleções `Methods/XProperties/XMethods/Properties` **não existem** na instância. Logo, não há como adicionar XProperty via script. **Configure XProperties via a GUI do Studio** (XControl → Definições de Propriedade).

### 3. TableBind `BindType` numeric value — ✅ RESOLVIDO (2026-05-27)

O `Links.CreateLink(prop, source, bindType)` usa o enum **`BindStyle`** (default `bsSimple`). Valores **confirmados**:

| Value | Constante | Tipo de associação |
|-------|-----------|--------------------|
| `0` | `bsSimple` | Simples (**default**) |
| `1` | `bsSimpleBiDir` | Simples bidirecional |
| `2` | `bsAnalog` | **Analógica** (escala Min/Max → Min/Max) |
| `3` | `bsAnimation` | Animação (por faixas) |
| `4` | `bsTable` | **Por Tabela** (TableBind — rows Min/Max/Value/Blink) |
| `5` | `bsReverse` | Reversa |
| `6` | `bsMultiSource` | MultiSource (rows Min/Max/Source) |

> ⚠️ **Correção:** versões anteriores desta skill diziam "2 = Reverse" — **ERRADO**. `2 = bsAnalog`; **Reverse é 5**. TableBind regular é **`CreateLink(..., 4)`** (confirmado, pode usar em produção). MultiSource = `6` ✓.

### 4. `XMethod.Type` — ✅ RESPONDIDA: é uma `String` (BSTR) read/write (corrigido via API)

`IXMethod.Type` é uma **`String` (BSTR) read/write** cujo valor é o **nome do tipo** aceito pela XProperty: `"Boolean"`, `"Double"`, `"String"`, `"IOTag"`, etc. **NÃO existe enum numérico** — versões anteriores desta skill especulavam "enum cujos valores só sairiam por GUI"; estava errado. Você seta com `xmethod.Type = "Double"` (no objeto XMethod da DEFINIÇÃO). Tipo que é uma classe ElipseX com ponto no nome vai entre colchetes (`xmethod.Type = "[Obj.A]"`, a partir do 7.0.650 — ver "Classe ou biblioteca com PONTO no nome").

A limitação que **permanece** é só de *enumeração pela instância*: a coleção de XMethods não é exposta na instância em runtime (probe confirmou `.Methods/.XProperties/.XMethods/.Properties` inacessíveis), então você lê/escreve uma XProperty **pelo nome** (`instance.MinhaProp` → `12.5`) mas não itera a lista a partir da instância. Isso é independente do tipo de `XMethod.Type`.

---

## Practical recipe — accessing XProperties at runtime

This works today, fully confirmed:

```vb
' From a button on a Tela that contains an instance of MotorA:
Sub BtnLigar_Click()
    Screen.Item("MotorA1").Estado = True
End Sub

Sub BtnDesligar_Click()
    Screen.Item("MotorA1").Estado = False
End Sub

' Inside MotorA's Constructor (set initial state):
Sub MotorA_Constructor()
    Estado = False
    Velocidade = 0
End Sub

' Inside MotorA's OnStartRunning, read XObject data (composed pattern):
Sub MotorA_OnStartRunning()
    If Not MeusDados Is Nothing Then
        Item("DisplayVelocidade").Value = MeusDados.Velocidade
    End If
End Sub
```

---

## Cross-references

- [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) for the `Sub <Name>_CustomConfig()` editor convention and Sub naming rules.
- [`elipse-project-installer`](../elipse-project-installer/SKILL.md) for the `CustomConfig`-based installer pattern that uses Studio-side design-time API.
- [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) for color/unit values when designing XControl drawings.

