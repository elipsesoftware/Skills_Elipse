---
name: elipse-hub
description: >
  INDICE/ROTEADOR das skills Elipse E3/Power/Water — COMECE POR AQUI quando o pedido
  for amplo, ambiguo, cross-cutting, ou voce nao souber qual skill usar. Mapeia
  "preciso de X -> use a skill Y" e traz as decisoes de alto nivel: MAXIMA automacao
  primeiro — /runscript headless (o PROPRIO script cria o Dominio, CreateDomain 7.0.548+,
  NAO pedir Dominio ao usuario) 1a escolha, depois VBS no CustomConfig, CSV por ultimo;
  escolher o produto (E3/Power/Water sao mutuamente exclusivos) ANTES; varios
  objetos de banco/relatorio/ElipseX/FrameSet tem checkpoint manual GUI (ex.: "Gerar
  tabela"). Para a tarefa em si, carregue TAMBEM a skill especializada que este indice
  aponta. NUNCA invente: confira as skills; so pergunte a duvida que elas nao
  resolvem. Triggers: "qual skill Elipse", "por onde comeco", "indice de skills", "visao
  geral E3 Power Water", "nao sei qual skill", "roteiro Elipse", "skills disponiveis",
  "ajuda Elipse", "comecar projeto Elipse", "que skill uso para".
---

# Elipse — Hub / Índice das Skills

> 🔴🔴 **Nunca invente nada: sempre confira e utilize as skills de criação de aplicações. Se ainda assim houver
> dúvida, aí sim pergunte. O guia são as skills!**
>
> Antes de escrever um nome de objeto, propriedade, método ou valor, confira na skill. Antes de perguntar ao
> usuário, procure a resposta nas skills (hub → produto → especializada): o que elas já decidem não se pergunta.

Roteador das skills Elipse **E3 / Power / Water**. Use para **escolher a(s) skill(s) certa(s)** quando o pedido é amplo, ambíguo ou cross-cutting. Para a tarefa em si, **carregue a skill especializada** apontada aqui (este índice não substitui as outras — roteia para elas).

## 🧭 Decisões de alto nível (antes de escolher a skill)

- **Produto primeiro.** E3, Power e Water são instaladores **mutuamente exclusivos** (1 por máquina); Power/Water são superset do E3 + objeto de config próprio (`PowerConfig`/`WaterConfig`). Decida o produto antes de criar app por script. → `elipse-power`, `elipse-water`.
- **Fluxo p/ app Power/Water por script (ORDEM NATURAL = o DEFAULT).** Nesses produtos, **gerar Telas + sincronizar dados FAZ PARTE do fluxo por default** (não é passo opcional que se pula): **1º** montar o modelo no **CAD** (`cfg.ModelFile` + `cfg.CAD.AddItem`/`Connect`); **2º** `cfg.SyncDataObjects False, True` → 🔴 **no Power, `raiz.AddDefaultMeasurements <estudo>`** (≥7.0.611 — **sem ele as medidas nascem com `StudyInputSource=-1` e os estudos ficam SEM ENTRADA**) → `SaveAll` → `cfg.ImportToScreen -1, False, True, True` (🔴 **`OnlyExisting=False` p/ CRIAR**; `Quiet=True` = sem janela); 🔴 **comandos/medidas/intertravamentos SEMPRE pelo Power/Water Explorer que o import entrega — mesmo que a especificação do projeto peça popups próprios, NÃO pergunte** (popup próprio só com pedido do usuário no chat); 🔁 **construa em ITERAÇÕES por etapa, verificando entre as rodadas (dump + captura), sem sondas de API que a skill já responde** → `elipse-project-installer` §*Construir em ITERAÇÕES*; **3º** só então criar os demais objetos solicitados (tags/drivers/alarmes/Hist/telas extras). É o mais natural — mas **nada impede outra ordem** se o usuário pedir. → `elipse-power`, `elipse-water`.
- **🟢 MÁXIMA AUTOMAÇÃO PRIMEIRO — ordem de preferência p/ criar app/objetos por script** (sempre prefira o que faz MAIS coisa automaticamente, do topo p/ baixo):
  1. **`/runscript` headless (1ª ESCOLHA).** O **PRÓPRIO script cria o Domínio** (`Application.CreateDomain`, novo, ≥7.0.548 — ou `OpenDomain` p/ existente), monta TODOS os objetos e `SaveAll`/`CloseDomain` — **sem abrir o Studio, zero passo manual**. É o que mais automatiza. 🟢 **Recurso liberado** (versão liberada a partir do **7.0.560**; presente nos builds desde o 7.0.545) — não é experimental. **NÃO peça um Domínio ao usuário** (E3Admin/E3Server subirem junto é normal e NÃO bloqueia o `CreateDomain`). → `elipse-project-installer` (Path D).
  2. **VBS no `CustomConfig`** (quando já se está num projeto/XControl aberto): mesmo VBS (`CreateFile`/`AddObject`/`CreateLink`/`AddScript`) disparado por um carrier. → `creating-scripts-by-scripts` + `elipse-project-installer` (Path A/C).
  3. **CSV** só como **último recurso** → `import-and-export-e3objects`.
- **Checkpoints manuais GUI (não saem 100% por script):** "Gerar tabela" do Hist/DBServer (senão consultas falham mudas); **apenas o `SplitDockPosition`** de um Divisor e **só até o 7.0.651** (o Quadro, o Divisor e os painéis saem por script; desde o 7.0.652 há `Divisor.Split`/`Unsplit`, com recusa de `AddObject`/`DeleteObject` de Divisor → `elipse-frame-viewer-setup`); 1º admin do Security **até o 7.0.697** (desde o 7.0.698 sai por script de runtime); Sections/Controles do E3SectionReport **antes do 7.0.654** (desde o 7.0.654 saem por script, `LoadReport` + `Sections.Item(...).AddItem` → `elipse-e3report`). Em geral use o **Path C híbrido** (script + checkpoint manual). 🟢 O menu **Configurar** de uma instância tem versão por script — `inst.RunEvent "CustomConfig"` (validado só em `hpXMLCatalog`, 7.0.633; teste na sua classe antes de dispensar o checkpoint) → `creating-scripts-by-scripts` § RunEvent.
- **Discriminador de objeto Elipse:** nunca teste "objeto usável" com `VarType=9` (folha tem prop default `Value` → engana). Use `IsObject()`+`TypeName()` e tente a operação.
- **Telas: objeto NATIVO primeiro.** Cada forma tem um objeto pronto (retângulo arredondado = `DrawTank`; elipse = `DrawCircle`; nível = `VerticalPercentFill`; medidor = `DrawScale`; ligação = `DrawConnector`; símbolo = Galeria/bibliotecas). **Não** monte uma forma combinando primitivos (ex.: retângulo + círculos nos cantos). Tabela completa em [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md).
- **Cor/estado de um objeto por um VALOR** (ex.: lâmpada verde quando `True`, cinza quando `False`) → **Conexão Digital** (`BindType=3`; `bind.OnValue`/`bind.OffValue`; source **booleano**) via `Links.CreateLink` → `creating-scripts-by-scripts`. **NÃO** use `TableBind` para booleano (não funciona). Para a cor/objeto nativo em si → `elipse-screen-objects` + `elipse-color-units-reference`.

## 📂 Mapa "preciso de X → skill"

### Criar aplicação / orquestração / scripts
- `elipse-project-installer` — **padrão de orquestração** do installer VBS (Paths A/B/C/D, idempotência, `/runscript` headless + ciclo de Domínio). Comece aqui para "criar um app/projeto".
- `creating-scripts-by-scripts` — **estrutura de VBScript em eventos** (Case A inline vs Case B; `AddScript`/`ObjectEvents`; tipos de associação `CreateLink`/BindType incl. Conexão Digital). Também **listar, ler e escrever as propriedades de qualquer objeto pelo nome** — `Application.EnumMembers` (≥ 7.0.669), para ferramenta genérica de copiar, comparar ou auditar objetos.
- `import-and-export-e3objects` — import/export CSV em massa (**último recurso**; limitações e formato).
- `elipse-debug-scripts` — depurar VBS, `Application.Trace`, eeLogs, heurísticas e anti-patterns (OERN); **script que não termina no Studio → abortar pela janela de Scripts em Execução**.
- `elipse-studio` — dirigir o **Studio em design-time**: 4 switches da linha de comando, superfície do `Application` (`CreateFile`/`Exit`/`SaveAll`), volumes `.prj`/`.lib` e automação de GUI. Seção 8 = janela de "Scripts em Execução", botão **Abortar** e `SetScriptProgress`/`BlockScriptWindow`.

### Tags, dados, histórico, banco, consultas, alarmes
- `elipse-tags-dataserver` — DataServer + InternalTag/DemoTag/CounterTag/TimerTag.
- `elipse-dbserver` — DBServer (Access/Oracle/SQL/Postgres/MySQL), conexão, Deactivate/Activate.
- `elipse-historian-hist` — Hist (SQL) e Historian (Storage), HistField/Index, "Gerar tabela".
- `elipse-e3query` — E3Query (SQL/Storage/OPC-UA), QueryType, IgnoreQuality.
- `elipse-e3browser` — grid E3Browser acoplado a E3Query.
- `elipse-alarms` — AlarmConfig/Area/*AlarmSource, AlarmServer, E3Alarm.

### Telas, objetos gráficos, UI
- `elipse-screen-objects` — Screen + DrawRect/String/Line/Tank/Scale… (Himetric, DrawString=Value/TextColor).
- `elipse-frame-viewer-setup` — Viewer/Quadros (construíveis por script; até o 7.0.651 só o `SplitDockPosition` fica na GUI; `Split`/`Unsplit` desde o 7.0.652), `DoModal`, Zoom.
- `elipse-color-units-reference` — cores (BGR, não RGB), unidades (0,01mm), fontes.
- `elipse-msforms` — controles MS Forms (ActiveX); cuidado `CommandButton` nativo vs MSForms.
- `elipse-e2controls` — família E2 (ActiveX); **2ª escolha** (preferir nativo/MS Forms).
- `elipse-e3chart` — gráfico de tendência (Pens/Axes/Legend; histórico exige LoadData).
- `elipse-e3report` — E3SectionReport (banded; ≥ 7.0.654 estrutura por script e `LoadReport` também no Studio, até 7.0.580 GUI-only e `LoadReport` só no Viewer; script VB.NET).
- `elipse-elipsex-xcontrol` — ElipseX (XControl/XObject/XFolder); **definição scriptável** (`CreateLIB`/`CreateFile` em `.lib`/`def.Properties`, ≥7.0.562) e os **pontos de conexão (slots)** (`def.Slots.AddSlot`, ≥**7.0.614**) — ou seja, **a definição sai 100% por script, terminais inclusive**. Instância sempre scriptável.

### Comunicação / drivers
- `elipse-io-drivers` — base de IODriver/OPCDriver/UaDriver (IOTag/IOBlock, scaling, offline).
- `elipse-io-drivers` — camada de integração no E3 de TODOS os drivers IO + gotchas de Modbus/MProt.
- `elipse-driver-opcua` — UaDriver (OPC UA cliente), objeto INTERNO do E3 (não driver de catálogo): `UaNodeId` dispatch, browse, enums, redundância `SwitchServers`.
- `elipse-ua-server` — Servidor OPC UA do E3 (expõe tags; E3 64-bits; licença por tag; 7.0.690+: comandos Power/Water como métodos OPC UA).

### Servidor, runtime, redundância, segurança
- `elipse-server-runtime-info` — introspecção de runtime `[?Server]` (Domain/Servers/Clients/License).
- `elipse-hotstandby-remote-domains` — redundância Hot-Standby + Domínios Remotos.
- `elipse-security-users-groups` — usuários/grupos (`[?Server].Security` **runtime-only**; 1º admin E3 por script de runtime desde o 7.0.698; até o 7.0.697, manual).

### Modelos de domínio (Power/Water/PlantModel)
- `elipse-power` — modelo elétrico (CAD/EDB `ModelFile`, AddItem sem prefixo, SyncDataObjects).
- `elipse-water` — modelo hidráulico (WaterCAD/`.wdb`, AddItem **com** prefixo `Water*`).
- `elipse-plantmodel` — biblioteca PlantModel (`xf*`/`xo*`; Tag=string; DataServer obrigatório; por script o `xf*` não se liga ao `Scada` filho sozinho; `xoLogger` obrigatório).
- `elipse-model-explorer` — janela **PowerExplorer / WaterExplorer** (Viewer, **runtime**): Medidas/Comandos/Proteções de um equipamento; `Get/Show{Power,Water}Explorer`, `ActiveTab`/`TabsEnabled`; API idêntica entre os dois, **Water sem aba Proteções**.

### Diagnóstico, performance, consulta hierárquica
- `elipse-highperformance` — Biblioteca HighPerformance (`hp*`/`hpX*`) e ISA-101: instalar a lib numa app, manter o Viewer do `hpMain` + perfil de navegação, pop-ups, Faceplate com PlantModel; build manual como fallback.
- `elipse-xquery` — Consulta Hierárquica (`XQuery`/AppXQuery; `@foreach`/`@recurse`).

> Regra de ouro: este hub **roteia**; a autoridade de cada tema é a skill especializada. Em dúvida entre duas, carregue as duas. Não duplique conteúdo aqui — se um trigger/gotcha estiver faltando, conserte no `description`/corpo da skill dona, não neste índice.
