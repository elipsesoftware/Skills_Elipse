---
name: elipse-highperformance
description: >
  Elipse E3/Power — Biblioteca HighPerformance (lib OFICIAL; 2.5.x ou 2.6, confira
  a versao no manual da distribuicao) p/ telas HP-HMI / ISA-101. NAO e default
  (so se pedido explicito; tela comum usa elipse-screen-objects). **Regra no1: use
  os objetos hp* PRONTOS** (hpFaceplate/hpTreeView/hpNavPublisher/hpdisplaymedia/
  hpXMLCatalog); build manual (DrawScale/DrawRect/E3Chart) e so FALLBACK.
  **MANTENHA o Viewer do hpMain** (tema/pop-up/Faceplate dependem dele) e crie o
  perfil de navegacao por script. **MAI** e o objeto-chave: nunca numero cru.
  **Cor NUNCA sozinha** (brilho+forma+texto); verde/vermelho de status PROIBIDO;
  cores em **decimal BGR**. **4 niveis L1-L4**, P&ID so no L4; PlantModel e a
  FONTE do hpXMLCatalog. v2.6 e breaking: objetos da v2.5 REMOVIDOS. Triggers:
  "biblioteca HighPerformance", "hpFaceplate", "hpTreeView", "hpXMLCatalog",
  "MAI", "4 niveis", "BGR", "verde e vermelho proibido", "daltonismo", "Setup.vbs",
  "v2.6 breaking change", "hpNavProfile", "hpPopupOpen", "Viewer hpMain".
---

# Elipse E3 / Power — High Performance HMI (HP-HMI / ISA-101)

No Elipse, **"HighPerformance" = a Biblioteca HighPerformance Template**, um **produto oficial da Elipse** (**2.6** é a mais recente vista; ainda há instalações **2.5.x** — confira a versão, §0): bibliotecas + projeto-modelo + telas + objetos `hp*` prontos que já implementam o padrão ISA-101/HP-HMI. Esta skill cobre **(1) a biblioteca e seus objetos** (a forma certa de fazer — §0), **(2) os fundamentos ISA-101** (o porquê — §1-2), **(3) a paleta de cores já convertida para o decimal BGR** (§3) e **(4) o build manual com objetos nativos** (`DrawScale`/`DrawRect`/`E3Chart`) como **fallback** quando a biblioteca não está disponível (§4-9).

> 🟢 **Comece pela §0.** Quando o usuário pede "telas em high performance", o caminho correto é **usar os objetos `hp*` da biblioteca** — não montar tudo na unha. O build manual (§5, §9) é fallback / "o que está por baixo".

> **Companion skills (use junto):**
> - [`elipse-plantmodel`](../elipse-plantmodel/SKILL.md) — modela equipamentos/medidas/comandos; é a **fonte** que alimenta `hpXMLCatalog` → navegação/TreeView/Faceplate.
> - [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) — DrawString/DrawScale/DrawRect/DrawTank/DynamicMove (build manual / fallback), gotchas `FillStyle=11`, `Value`+`TextColor`.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — encoding BGR, unidades Himetric, conversão RGB→decimal.
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — FrameSet/Frame/OpenScreen (a navegação que a lib publica via `hpNavPublisher`).
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md) — tendência **histórica** (o `hpLineChart` não lê Hist — §0.2).
> - [`elipse-alarms`](../elipse-alarms/SKILL.md) — AlarmServer/E3Alarm/AlarmFilter (por baixo dos indicadores de alarme).
> - [`elipse-water`](../elipse-water/SKILL.md) — Water Explorer/temas (compatível com a lib desde a v2.6).
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — padrão `Setup_*.vbs` (CustomConfig) p/ gerar telas por script.

---

## 🚦 QUANDO USAR (e quando NÃO usar)

**HP-HMI NÃO é o estilo default.** É uma escolha de projeto deliberada. Como na skill `elipse-e2controls`, **só aplique este padrão quando o usuário pedir explicitamente.**

| Situação | O que fazer |
|----------|-------------|
| Usuário diz "crie as telas em **high performance**", "use a **biblioteca HighPerformance**", "padrão **HP-HMI** / **ISA-101**", "telas com **consciência situacional**" | ✅ **Aplique esta skill** — comece pela **Biblioteca HighPerformance (§0)**: objetos `hp*` prontos, navegação, Faceplate, temas. (Sem a lib instalada → build manual §4-9 com a paleta da §3.) |
| Usuário pede uma tela/sinótico **sem qualificar o estilo** | ❌ **NÃO** imponha HP-HMI. Use [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) (estilo livre/colorido). Se fizer sentido, **ofereça** HP-HMI como opção — não force. |
| Projeto já tem um Style Guide / padrão visual definido | Respeite o padrão existente; HP-HMI só se o Style Guide for HP-HMI. |

> 💡 **Regra de ouro:** HP-HMI é "feio de propósito". Uma tela HP-HMI normal **parece sem graça** — cinza, sem 3D, sem cor. Se o usuário quer um sinótico bonito/colorido, **não é** isso que ele está pedindo. Confirme antes de entregar telas cinzas.

---

## 0. A Biblioteca HighPerformance (a lib OFICIAL da Elipse) — comece por aqui

No Elipse, **"HighPerformance" = a Biblioteca HighPerformance Template**, produto oficial da Elipse (última versão vista **2.6**): um conjunto de **bibliotecas + projeto-modelo + telas + objetos `hp*` prontos** que já implementam o padrão ISA-101/HP-HMI.

> ✅ **Regra nº1 — USE OS OBJETOS DA BIBLIOTECA, não reinvente.** Quando o usuário pede "telas em high performance", parta da **distribuição do HighPerformance** (aplicação **Blank**, ou instale `hpMain` + pacotes numa aplicação existente — §0.1 ①) e **insira os objetos `hp*`**.

> 🔴 **Confira a VERSÃO antes de usar nome de lib/objeto:** capa do manual e capítulo **"Novidades de Versão"** em `…\HighPerformance\Help\`. Nomes de lib, de objetos e o conteúdo da distribuição mudam entre 2.5.x e 2.6 (ver tabela de libs abaixo e §0.1 ②). Montar MAIs na unha com `DrawScale`/`DrawRect` (§5, §9) é só **fallback** quando a lib não está disponível — ou para entender o que está por baixo.

**Documentação oficial (referência completa de cada objeto/propriedade — consulte sempre):**
- Manual: https://docs.elipse.com.br/products/hp/ (pt-br) · https://docs.elipse.com.br/products/hp/en-us/ (en)
- Extensions: https://docs.elipse.com.br/documents/en-us/hp/latest/manual/extensions/

### Distribuição / estrutura
A **distribuição 2.6** completa (`…\ElipseHighPerformance_ptb\HighPerformance\`) traz `Applications\{Blank,Demo,Repository}`, `Dictionaries`, `Extensions\{XLibraries,XProjects}`, `Help` (manuais HP e Extensions em **CHM e PDF**, ptb/enu), `Libraries\*.lib`, `Packages\{libraries,plantmodel,extensions}.e3pkg`, `PlantModel` e `Projects\{hpMain,hpRepository}.prj`. 🔴 **Nem toda distribuição vem assim:** uma **2.5.164** veio só com `Libraries` (`libraries.e3pkg`, `plantmodel.e3pkg`, `extensions.e3pkg`), `Projects` (`hpmain.prj`, `hpxmain.prj`, `hpframes_repository.prj`), `Help` (só **PDF**) e `Dictionaries` — **sem Blank nem Demo** (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026). Nesse caso use a instalação numa app existente (§0.1 ①).

Bibliotecas (manual 2.6, tópico "Arquivos da Biblioteca" — `hp_intro_file`):

| Lib | Conteúdo |
|-----|----------|
| **hpNavigation** | menus, navegação, Templates/FrameSets, perfis de monitor |
| **hpFaceplate** | tela e objetos de faceplate de equipamento |
| **hpTreeView** | árvore de navegação/seleção |
| **hpDisplayMedia** | barras, displays, gráficos (`hpBarGraph*`, `hpLineChart`/`hpLineChartData`, `hpScatterGraph`, `hpRadialBar*`, `hpDynamicText`/`hpDynamicValue`, `hpDigitalDisplay`, `hpWindRose`…) — token de `AddObject` **`hpdisplaymedia`** |
| **hpDataVisualization** | **só na 2.6** (o manual 2.5.164 não a lista). Na distribuição 2.6 o `.lib` contém apenas `hpRadarChart` (+ `hpRadarAxis`) — os demais gráficos **continuam em `hpdisplaymedia`** (nomes lidos nos binários `Libraries\*.lib` da 2.6) |
| **hpTexts** / **hpForms** / **hpMenus** / **hpE3Alarm** | rótulos `hpLabel*` / formulários / cards, links, pop-ups / botões da barra do E3Alarm |
| **HighPerformance Extensions** | objetos `hpX*` (integração PlantModel/FlexControl) |
| **hpIcons** | biblioteca de ícones vetoriais |
| **Themes** | temas claro/escuro (`hpThemePicker`) |

### Catálogo de objetos `hp*` (por área)

| Área | Objetos principais | Para quê |
|------|--------------------|----------|
| **Navegação / Menus** | `hpLyraMenu` (menu Lyra), `hpLyraData`, `hpAccordion`, `hpTabsBar`, `hpLinkIcon`/`hpLinkToggleIcon`, `hpScreenOpen`, `hpPopupOpen`, `hpNavPublisher` | Menu lateral/topo, abas, navegação entre telas. `hpNavPublisher` **publica** a navegação (Templates/FrameSets, gera XML, perfis de monitor). `hpScreenOpen`/`hpPopupOpen` abrem tela/popup (e até `.html`) por script. |
| **TreeView** | `hpTreeView` | Árvore de navegação/seleção a partir do PlantModel (via XML): filtros (restritivo, não-case / não-accent sensitive, ExactMatch/Flat), checkboxes, ícones custom, controle por teclado, DOM, `MaxVisibleElements`, SearchBox. |
| **Faceplate** | tela `hpFaceplate` + `~hpFpBtnCommand`, `~hpFpDspDigital`, `hpFpTabShortcut`, abas Analogs/Interlocks | Faceplate de equipamento gerado a partir do **PlantModel**: medidas analógicas, parâmetros, intertravamentos, comandos; em popup ou tela única. **Nova interface de configuração na 2.6.** |
| **Visualização** (`hpdisplaymedia`; radar novo em `hpDataVisualization` na 2.6) | `hpLineChart`, `hpScatterGraph`, `hpRadarChart` (multi-eixo + **zona de valor ideal**), `hpRadialBar`/`hpRadialBarPerc`/`hpRadialBarPercIcon`, `hpBarGraphAlarmLimVertical` e demais BarGraphs | Tendências, gráficos e **barras com limites de alarme + faixa normal embutidos** — o equivalente **pronto** do Moving Analog Indicator (§5). |
| **Formulários** | `hpTextBox` (botão limpar), `hpComboBox`, `hpDateTimeCombo`/DateTimePicker, `hpOptionButton` (estado **Null**), `hpSliderHorizontal` | Entrada de dados no estilo HP-HMI (flat, temável). |
| **Extensions** (`hpX*`) | `hpXContainer`, `hpXGridCalc`, `hpXManualValueIO`, `hpXCommandButton`, `hpXBlockIndicator` | Containers/grids auto-organizáveis (quebra de coluna), entrada manual de valor, botão de comando integrado ao **FlexControl**, indicador de bloco. |
| **XML / PlantModel** | `hpXMLCatalog` | Gera o XML (da estrutura do **PlantModel**) que alimenta navegação, TreeView e Faceplate. Diferencia tipos de alarme, exporta PID/DigitalPos p/ FlexControl, `RootFolder`/`RootFolderEffective`, grava XML em `xmlData` dos objetos do PlantModel. |
| **Temas / Ícones** | `hpThemePicker`, `hpIcons` | Troca de tema claro/escuro em runtime; ícones vetoriais consistentes. |
| **Alarmes** | `hpAlarmIndicatorDigital`/`Analog`/`Discrete`/`DeadBand`/`ROC`/`Generic` | Indicadores cor+forma por severidade, acesso a **domínio remoto** (`Domain`). Use `AlarmServerObject` — `AlarmServer` está **descontinuada** (manual 2.6, `hp_object_alarm_hpalarmindicatordigital_property`). |

### Fluxo típico para montar uma aplicação HP-HMI com a biblioteca
1. Parta da **aplicação Blank** (ou instale `hpMain` + pacotes na app existente) — já vem com libs, temas, FrameSets e Viewer configurados. 🔴 **Use o Viewer do `hpMain`, não o substitua**; sem **perfil de navegação** ele abre o assistente em vez da aplicação → crie o perfil por script (**§0.1 ④**).
2. Modele a planta no **PlantModel** (equipamentos/medidas/estados/comandos — skill [`elipse-plantmodel`](../elipse-plantmodel/SKILL.md)).
3. Configure **`hpXMLCatalog`** apontando para a raiz do PlantModel → ele gera o XML da estrutura.
4. **Navegação:** `hpNavPublisher` + Templates/FrameSets consomem o XML; `hpTreeView`/`hpLyraMenu` viram o menu navegável. Perfis podem escolher a **matriz de monitores** (novo na 2.6).
5. **Faceplate:** a tela `hpFaceplate` abre o faceplate do equipamento selecionado (analógicos/parâmetros/intertravamentos/comandos) — configurada pela **nova interface da 2.6**.
6. **Telas de operação:** insira gráficos/barras da `hpdisplaymedia` (faixa normal + limites) e formulários `hp*`, sobre o **fundo cinza e a paleta da §3**.
7. **Tema** (`hpThemePicker`), **comandos** (FlexControl), **agendamentos** (Scheduling).

### Novidades da v2.6
- **Nova interface de configuração da tela `hpFaceplate`** (mais simples) + duas colunas na janela normal + dimensões sem strings + separação de medidas analógicas e parâmetros.
- **Lib `hpDataVisualization`** criada (descrita como consolidação dos gráficos/barras/mapas, mas na distribuição 2.6 ela traz só o `hpRadarChart`; barras e demais gráficos seguem em **`hpdisplaymedia`** — tabela de libs acima); `hpRadarChart` ganhou **zona de valor ideal** e mais eixos; legibilidade de rótulos de limites de alarme.
- **Compatibilidade com Elipse Water** (acesso ao Water Explorer + cores dos temas do Water).
- **Perfis de navegação por matriz de monitores** — operador escolhe a matriz ao iniciar o Viewer (`hpNavPublisher`).
- **`hpXMLCatalog`:** diferenciação por tipo de alarme, exportação de PID/DigitalPos p/ **FlexControl**, `RootFolderEffective`, escrita do XML em `xmlData` de objetos do PlantModel, desempenho.
- **`hpTreeView`:** DOM direto, modo ExactMatch/Flat, controle por teclado, filtro restritivo / não-case / não-accent sensitive, filtragem por tipo, desempenho.
- **Formulários:** botão "limpar" no `hpTextBox`, estado **Null** no `hpOptionButton`, melhorias no `hpDateTimeCombo`.
- **`hpScreenOpen`/`hpPopupOpen`** abrem tela/arquivo (`.html`) por script.
- **Integração Scheduling 3.0**; **aplicação Blank** na distribuição.
- ⚠️ **Objetos descontinuados (deprecated) da v2.5 foram REMOVIDOS na 2.6** (junto com referências em scripts/associações/XML/config). **Não use objetos da 2.5 que sumiram** — migre para os equivalentes atuais. Libs de Extensions também foram removidas das aplicações Blank/Demo.

### Integrações
- **PlantModel** ([`elipse-plantmodel`](../elipse-plantmodel/SKILL.md)) — modelo de equipamentos que alimenta `hpXMLCatalog` → navegação/TreeView/Faceplate.
- **Elipse Water** ([`elipse-water`](../elipse-water/SKILL.md)) — Water Explorer + temas (compat. nova na 2.6).
- **FlexControl** — comandos/parâmetros (`hpXCommandButton`; PID/DigitalPos via `hpXMLCatalog`).
- **EPM / Scheduling** — historiador e agendamentos (Scheduling 3.0 na 2.6).

### 0.1 🟢 Montar uma app HP-HMI por script (HEADLESS)

Confirmado empírico: dá para construir uma app HP-HMI **100% por `/runscript`**, sem GUI, com objetos `hp*` renderizando em runtime com **valores vivos** (OPC-UA, 2026-07; e de novo em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026, incluindo navegação, pop-ups e Faceplate).

**① Bootstrap — dois caminhos.** 🔧 **Envelope `/runscript`** (ambos): `Application.CloseDomain -1` (defensivo, E3Server zumbi) → `OpenDomain` (cheque `0x0`) → build → `SaveAll` → `CloseDomain` (padrão em [`elipse-project-installer`](../elipse-project-installer/SKILL.md)).

- **(a) Parta da app Blank COPIADA** (quando a distribuição tem `Applications\Blank`). A Blank é **auto-contida**: a pasta traz `.dom` + `HighPerformance\Libraries\*.e3pkg` (todas as libs, ~14 MB) + `hpmain.prj`, com **referências relativas**. Fica em **`…\HighPerformance\Applications\Blank\HighPerformanceBlank.dom`** (a **Demo**, com um exemplo de cada objeto, em `…\Applications\Demo\HighPerformanceDemo.dom`). **Copie a pasta `Applications\Blank` inteira** e abra a cópia: `Application.OpenDomain "C:\...\Blank\HighPerformanceBlank.dom"` → **os `.e3pkg` resolvem SEM instalação** (retorno `0x0`; carrega as telas hp* + o Viewer).
- **(b) Instale numa aplicação existente** (distribuição sem Blank, ou app já pronta). `Application.OpenFile(arquivo, True)` abre o PRJ/LIB/PKG e, com `AddToDomain=True`, registra no Domínio aberto, retornando `True` se entrou (assinatura no typelib); `RegisterLibraries 1` salva e registra as libs/pacotes abertos:

```vb
' BASE = pasta que contem "HighPerformance\" ; caminhos da 2.5.164 (na 2.6 os .e3pkg ficam em Packages\)
For Each f In Array("HighPerformance\Libraries\libraries.e3pkg", _
    "HighPerformance\Libraries\plantmodel.e3pkg", "HighPerformance\Libraries\extensions.e3pkg", _
    "HighPerformance\Projects\hpmain.prj", "HighPerformance\Projects\hpxmain.prj")
  r = Application.OpenFile(BASE & f, True)          ' True = adiciona ao Dominio; confira r = True
Next
Application.RegisterLibraries 1
Application.DeleteFile "<prj da app>", "Viewer1"   ' remove o Viewer ANTIGO da app; fica o Viewer do hpMain
```
  O `hpframes_repository.prj` não precisa entrar: o `hpMain` já traz o quadro adaptativo `hpFrames.hpFrameSingle01` (`hpFSLevel-0-Top`, `hpFSLevel-1-Left`…) (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026). 🔴 No `DeleteFile`, o "nome do prj" é o **caminho relativo registrado no domínio** (ex.: `highperformance\projects\hpmain`), não o nome curto — nome errado → `0x80004005` (observado 2026-07). Para PRJ na raiz do Domínio o caminho relativo é só o nome sem extensão (ex.: `"apptaginfo"`, que funcionou em 7.0.633).

**② Instanciar objeto — `AddObject "Lib.Classe"`.** O token de lib é o **nome do `.lib`** (sem extensão, case-insensitive), **não** o agrupamento conceitual do catálogo §0. Pares **validados por `AddObject`** (2026-07 e E3 x64 7.0.633 + HP 2.5.164, 08/10/2026):

| Classe | Token | Para quê |
|--------|-------|----------|
| `hpBarGraphAlarmLimVertical`, `hpDynamicText`, `hpDynamicValue`, `hpLineChart` | **`hpdisplaymedia.`** | barra com faixa normal + limites (= **MAI pronto**, §5), texto/valor dinâmico, tendência de buffer |
| `hpLabelGeneric` | **`hptexts.`** | rótulo / título |
| `hpCard`, `hpLinkIcon`, `hpPopupOpen` | **`hpmenus.`** | cards, navegação, abrir pop-up |
| `hpLogicButton`, `hpTextBox`, `hpComboBox` | **`hpforms.`** | botões e entrada de dados |
| `hpAlarmIndicatorDigital` | **`hpE3Alarm.`** na 2.5.164 | 🟡 **na 2.6 não testado:** o nome aparece nas strings de `hpdisplaymedia.lib` e não nas de `hpe3alarm.lib` — se `hpE3Alarm.` der erro 5, tente `hpdisplaymedia.` |
| `hpXBarGraphAlarmLimVert`, `hpXDynValueAnalog`, `hpXDigitalDisplay`, `hpXDigitalDisplayPopUp` | **`hpXDisplayMedia.`** | Extensions (PlantModel) |
| `hpXCommandButton` | **`hpXForms.`** | comando FlexControl |
| `hpNavProfile`/`hpNavMonitor`/`hpNavTemplate`/`hpNavFrameSet`, `hpXMLCatalog`, `hpPopupTemplate`, `hpXFaceplateTemplate` | **nome curto** (sem lib) | objetos de servidor (perfis, XML, templates) |
| `hpDisplayText` (`hptexts.`), `hpE3AlarmBanner` (`hpE3Alarm.`) | — | **não existem** (erro 5) — não chute nomes |

```vb
Set b = tela.AddObject("hpdisplaymedia.hpBarGraphAlarmLimVertical", True, "Bar1")
b.BringToFront          ' 🔴 objeto novo entra ATRAS dos existentes (ver §0.2)
```
🔴 `Application.ListFiles("Panel.XControl")` e `GetElipseX` **não enxergam** classes de dentro dos `.e3pkg` ("não possui uma definição de ElipseX que possa ser editada") (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026). Nomes de classe saem do **manual** ou da **enumeração de uma tela existente** (`TypeName` dos filhos — ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)). Classes vistas na enumeração (2026-07): `hpThemePicker`, `hpCard`, `hpLinkIcon`, `hpLogicButton`, `hpDotPagination3Pages`… ⚠️ `HighPerformanceScreen` é uma **página de MENU**, não um sinótico com barras.

**③ Propriedades (XProperties) — 🔴 NÃO enumeráveis por script.** `obj.XProperties` retorna erro (`0x1B6`/`0x1C3`, observado 2026-07). **Não chute nomes**. **Fontes, nesta ordem:**
1. **Manual LOCAL da distribuição** (`…\HighPerformance\Help\`): a 2.6 traz `highperformancemanual_ptb.chm` **e** `.pdf` (+ `hpextensionsmanual_ptb.*`); a 2.5.164 trouxe **só PDF** (`highperformancemanual_ptb.pdf`, `hpextensionsmanual_ptb.pdf`) e o manual da PlantModel em HTML (`Help\plantmodelmanual_ptb\`). CHM: `hh.exe -decompile <pasta_saída> <chm.copiado>` — 🔴 **copie o CHM para um caminho SEM espaços** (senão extrai 0 arquivos). PDF: `pdftotext -layout -enc UTF-8` extrai, mas as **tabelas de propriedades saem desalinhadas** (descrição deslocada da propriedade) — confira pelo contexto. O manual **não** traz tipos de dados nem métodos dos `hp*`.
2. **Scripts das telas/objetos da própria biblioteca** — a melhor fonte de "como configurar" quando não há Demo: leia com `ObjectEvents(...).GetScript` (ex.: `Faceplate`, `hpScreens.hpNavConfig`, `hpFrames.hpInitialFrame`, `Viewer.OnStartRunning`). Mecânica de `GetScript` (1-based, `FullCode`) em [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md).

| Objeto | XProperties úteis (manual) |
|--------|----------------------------|
| `hpBarGraphAlarmLimVertical` | `Label` · `CurrentValue` (ligue à tag) · `MinimumValue`/`MaximumValue` · `DisplayUnit` · `DisplayFormat` · `SPValue` · `AlarmSource` (associa a uma **Fonte de Alarme Analógico** → limites Hi/Lo) |
| `hpLabelGeneric` | `TextValue` · `Level` (0–6 = hierarquia de fonte do tema) · `TextAlignment` |
| `hpDynamicValue` / `hpDynamicText` | `DisplayValue` + `DisplayFormat` + `DisplayUnit` + `QualityValue` / `DisplayText` + `QualityValue` |
| `hpAlarmIndicatorDigital` | `AlarmSourceDigital` · `AlarmServerObject` · `Behaviour` (1 = clique reconhece) · `ShowIconWhenNormal` · `Domain` (remoto, termina em `:`) |

```vb
b.Label = "MO-47" : b.MinimumValue = 0 : b.MaximumValue = 1800 : b.DisplayUnit = "RPM"
b.Links.CreateLink "CurrentValue", "Dados.MO47_RPM.Value", 0
```

**④ 🔴🔴 Viewer e startup — MANTENHA o Viewer do `hpMain` e crie o perfil de navegação.** O manual 2.6 recomenda "usar o objeto Viewer deste arquivo [`hpMain.prj`] para toda a aplicação" (`hp_intro_file`) com `CacheEnable=True`, `InitialScreen="hpFrames.hpInitialFrame"`, `WindowWidth=1920`/`WindowHeight=1080` (`hp_quick_config_guide_viewer`). Tema, pop-ups e Faceplate dependem de `Viewer.hpControls` (pasta `Template` com as tags de cor do tema, `Navigation.OpenPopup`, `Translator`). 🔴 **NÃO troque por um Viewer próprio** (receita antiga desta skill): as barras até renderizam, mas tema, pop-ups e Faceplate quebram (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026).

**Sem perfil de navegação o `hpFrames.hpInitialFrame` não abre a aplicação** (cai no assistente). O botão "Criar perfil padrão" da tela `hpScreens.hpNavConfig` só cria objetos — reproduza por script (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026; propriedades `MonitorsMatrix`/`ViewerWidth`/`ViewerHeight`/`StartupTemplateName`/`RawFrame`/`SplitLink`/`SplitValue` constam do manual 2.6; `PanelsConfig` não aparece na página do `hpNavTemplate` da 2.6):

```vb
Set prof = GetObject("hpObjects.Navigation.Profiles").AddObject("hpNavProfile", True, "Silos")
prof.MonitorsMatrix = "1x1" : prof.ViewerWidth = 1920 : prof.ViewerHeight = 1080
Set mon = prof.AddObject("hpNavMonitor", True, "Monitor01") : mon.StartupTemplateName = "hpFrameSingle"
Set tpl = mon.AddObject("hpNavTemplate", True, "hpFrameSingle") : tpl.PanelsConfig = 1
Set fs = tpl.AddObject("hpNavFrameSet", True, "hpFrameSetContent")
fs.RawFrame = "hpFSMain" : fs.SplitLink = "TelaSilos?1?0" : fs.SplitValue = 1000
Set fs = tpl.AddObject("hpNavFrameSet", True, "hpFrameSetMaster_Hidden")
fs.RawFrame = "hpFSMaster" : fs.SplitLink = "" : fs.SplitValue = 0
GetObject("Viewer").InitialScreen = "hpFrames.hpInitialFrame" : GetObject("Viewer").CacheEnable = True
```
O XML do perfil é gerado em runtime pelo `hpObjects.XML.hpXMLCatalog_Navigation` (já vem com `RunOnStart=True`). O Viewer da HP faz login automático como "Visitante" e acrescenta "HighPerformance Demo Application" ao título da janela (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026).

> 🟢 **A Demo que vem com o E3 usa a HP 2.6 desde o 7.0.718:** `ElipseE3Demo.dom`, baseada na HP **2.6.134**, com tema
> escuro e título "Elipse E3 Demo Application" (`Caption` do `hpInitialFrame`). Abre no Viewer e no E3Web. É um exemplo
> pronto da 2.6 para consultar. ⚠️ Ao trocar a HP 2.5 pela 2.6 numa aplicação, use a **2.6.134 ou mais nova**.

> ✅ **Pipeline ponta a ponta (2026-07):** copiar Blank → `OpenDomain` → PRJ+driver+tags → `hp*` por script (`Label`/`Min`/`Max`/`DisplayUnit` + `Links.CreateLink "CurrentValue"`) → `hpBarGraphAlarmLimVertical` renderiza com OPC-UA ao vivo (**barra preenchida** + faixa normal/limites de alarme + rótulo + unidade). É a forma **PRONTA** de "valor em contexto" (§5). *(É indicador de BARRA com bandas de limite embutidas, NÃO o ponteiro-móvel do MAI manual do §5.)* Esse build usou Viewer próprio — **hoje: mantenha o Viewer HP + perfil (④)**.

> 🟢 **Sinótico COMPLETO (2026-07):** 15 `hpBarGraphAlarmLimVertical` + 57 tags OPC-UA, renderiza ao vivo. Aprendizados:
> - 🔴 **Equipamento (silos/válvulas/esteiras/motores/misturador) = objetos NATIVOS flat cinza + status por brilho (§6/§8), NÃO objetos hp\*.** A lib hp* cobre **barras, rótulos, navegação, faceplate e forms** — **não** traz símbolos de equipamento de processo; a topologia é nativa.
> - As barras dão **"valor em contexto" só com `Min`/`Max` + `CurrentValue`** (link à tag); o `AlarmSource` (bandas de limite Hi/Lo embutidas) é **opcional** e **não foi exercido** no build.
> - ⚠️ **Dimensionamento (cosmético, mas pega fácil):** coords/tamanhos são **Himetric** (1000=1cm; ≈ **26,46 por pixel**). 🔴 **NÃO aplique conversão px→Himetric a um valor que já está em Himetric** — dupla-escala explode o objeto (exemplo: `3600/500` já-Himetric × 26,46 = 95250×13229, um rótulo até com Y negativo/fora da tela). `hpLabelGeneric`: **largura pelo TEXTO** (len×fonte), não valor fixo; centre pela **metade da largura** (não offset fixo). `hpBarGraphAlarmLimVertical`: dê **largura suficiente** — o valor **corta** em barra estreita (~≤2600 Himetric) → use **menos barras por linha**. Rótulos de topo podem colar nos equipamentos: empurre o processo abaixo do título. Ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) p/ Himetric.
>
> 🚧 **Ainda NÃO confirmado por script:** ligar `AlarmSource` do `hpBarGraphAlarmLimVertical` a uma Fonte de Alarme Analógico (bandas de limite — ver [`elipse-alarms`](../elipse-alarms/SKILL.md)); normalização de banco de barras (§5).
> ▶️ **Rodar/validar visual** (E3Admin `/Start`, exe **x64** de `Bin\`, `.dom` entre aspas): **só se solicitado** — não subo runtime sem pedido.

### 0.2 Receitas e armadilhas por script (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026, salvo indicação)

- 🔴 **Objeto novo entra ATRÁS dos existentes** — em tela e dentro da definição de XControl: um `hpCard` criado primeiro cobriu todo o conteúdo. Faça **`obj.BringToFront` logo após cada `AddObject`** (método do typelib; z-order geral em [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)).
- **Tema numa tela própria** — mesmo vínculo das telas da biblioteca:
  ```vb
  tela.FillStyle = 11
  tela.Links.CreateLink "BackgroundColor", "Viewer.hpControls.Template.ColorScreenBackground.Value", 0
  ```
  Com tema escuro, um `E3Chart` sem ajuste fica com a área de plotagem branca (destoa).
- **`hpDynamicValue`** em vez de expressão: associar `DisplayValue` + `DisplayFormat` (+ `QualityValue` à qualidade). Uma associação com expressão `Format(x,"0.00")` deu **NULL**. **`hpDynamicText`**: associar `DisplayText`.
- **`hpAlarmIndicatorDigital`**: `AlarmSourceDigital` = caminho da fonte, `AlarmServerObject = "ServidorAlarmes"` (nome em texto), `Behaviour = 1` (clique reconhece), `ShowIconWhenNormal = True`; pisca enquanto não reconhecido. Forma/cor vêm do objeto e do tema, **não** da tabela §3/§7: Crítica (`-2`) = **losango magenta "0"**, Alta (`0`) = **quadrado vermelho "1"**, sino quando normal.
- **`hpXBarGraphAlarmLimVert`** — três armadilhas:
  - **Tamanho/posição se reajustam** (nativo 6273 × 8822): ao mudar `Width`/`Height`/`Y` o objeto recalcula `Y` e o `Height` chega a dobrar; numa 2ª linha o `Y` ficou preso em 6148. Aplique W/H/X/Y **em laço até os quatro baterem** (convergiu em todas).
  - **`ShowTagObj` obrigatória na prática**: aponte para um Tag Interno (controle global de exibição do nome); vazia → "Objeto necessário: 'ShowTagObj'" no `OnStartRunning`.
  - **`ShowFaceplate=True`:** teste no Viewer antes de usar. Se aparecer "Could not find/read authentication property", confira no manual da biblioteca a configuração de autorização do faceplate. `AnalogInfo`/`PlantFolder` recebem o caminho **como texto**.
- **Pop-up (`hpPopupOpen` + `hpPopupTemplate`)** — nomes de propriedade conferidos no manual 2.6:
  ```vb
  Set o = tela.AddObject("hpmenus.hpPopupOpen", True, "PopFaceSilo01")   ' area de clique transparente
  o.popName = "Faceplate?100?0"
  o.popArg = "Dados.Armazem.Silo01;0"        ' Faceplate: PathName;Orientation (sem prefixo de dominio se local)
  o.popTemplate = "hpObjects.ScreenTemplates.Faceplate1"   ' caminho em TEXTO
  o.popTitle = "Silo 01"
  Set p = GetObject("hpObjects.ScreenTemplates").AddObject("hpPopupTemplate", True, "Tendencia")
  p.Width = 1000 : p.Height = 660 : p.ModalScreen = False : p.MarginMode = 2
  p.flagCenterWindow = True : p.flagShowWindowTitle = True : p.flagShowCloseButton = True
  ```
  Na tela aberta o parâmetro chega como **`Arg`** em `OnPreShow` (nome fixo do evento — ver tabela de eventos em `creating-scripts-by-scripts`); outro nome (ex.: `vArg`) fica vazio sem erro.
- **Faceplate com PlantModel — pipeline por script:**
  1. `xfPlantFolder.FaceplateTemplate = "hpXObjects.FaceplateTemplates.<tpl>"` (texto) e `StoreXML = True`.
  2. `hpXFaceplateTemplate` em `hpXObjects.FaceplateTemplates` com `PopUpCode = "*S;A"` e `DeviceControlGallery`/`DeviceControlName` vazios.
  3. `hpXMLCatalog` em `hpObjects.XML` com `RootFolder`, `OutputMode=1`, `XMLTemplate=3` (modelo da Tela `hpFaceplate`), `XRefMode=1`, `HideDataType="ScadaSource;OperatorSource;SimulationSource"`, `RunOnStart=False` (significados no manual 2.6, `hp_object_xml_hpxmlcatalog_property`, que também recomenda `RunOnStart=False`).
  4. **Gere o XML no Studio com `cat.RunEvent "CustomConfig"`** (`RunEvent` no typelib) e `SaveAll` → 10/10 silos com template no XML, persistindo após reabrir.

  🔴 **Não gere em runtime** (`RunOnStart=True` ou `Run=True`): o XML sai sem o atributo `F` → "No faceplate template found". Forçar `F` por `ExtraProperties` também falha (parâmetro reservado: aborta a geração inteira). Limites: sem aba para `xfStringInfo` nem de tendência; cabeçalho mostra `Name`, não `Caption`.
- **Tendência histórica: `hpLineChart` NÃO substitui o `E3Chart`.** O `hpLineChart` lê até 3 `hpLineChartData` (buffer próprio de `TimeInterval` segundos; nenhuma propriedade de Hist — manual 2.6, `hp_object_chart_hplinechart*`). Para histórico: `E3Chart` com pena automática (`DataSourceType = 3`) num pop-up HP, `YLink` = `Link` do campo do Hist (ver [`elipse-e3chart`](../elipse-e3chart/SKILL.md)).
- **Diagnóstico em runtime — leia o log primeiro:** erros da lib aparecem como janela **"hp Error"** no Viewer e como `EVENT: hp_ERROR - …` no `.etl`, já com o valor problemático (ex.: `Could not access faceplate template: ''`); o `hpXMLCatalog` registra início e erros da geração no mesmo log. Para verificar, prefira o `.etl` (`Application.Trace` no Viewer, `Application.TrackEvent` no servidor) a captura de tela/clique; **nunca clique sem confirmar que o Viewer está em primeiro plano** (com o usuário usando a máquina, captura e clique caíram em outra janela). Decodificação: `eeLogExport` (Elipse Event Log).
- **Script de instalação NÃO é idempotente por padrão:** rodar de novo duplica perfis, objetos e templates → cada iteração exigiu parar o domínio, restaurar backup e rodar de novo (~2 min). Teste se o objeto existe antes do `AddObject` ou use "restaurar backup + regenerar" — padrão de idempotência em [`elipse-project-installer`](../elipse-project-installer/SKILL.md).

> 📌 **Para detalhes de propriedades/métodos de cada objeto `hp*`, consulte o manual oficial** (links acima) — esta skill dá o mapa e o "quando usar o quê"; o manual dá a referência exaustiva.

---

## 1. O que é (e o problema que resolve)

**High Performance HMI** é uma filosofia de projeto de telas de operação cujo objetivo único é **maximizar a consciência situacional do operador**, para que situações anormais sejam detectadas e corrigidas **antes** de virarem alarme/trip/incidente.

É a rejeição deliberada do SCADA "graphics-rich" tradicional (equipamento 3D foto-realista, P&ID completo na tela de operação, cores saturadas vermelho/verde de status, grades densas de números). Esse estilo tem **muita densidade de dados e pouca informação**: tudo compete por atenção, então nada se destaca, e o operador precisa **ler e calcular** em vez de **perceber**. Como cor saturada é usada em todo lugar para status normal, o alarme de verdade **não salta aos olhos**.

HP-HMI inverte isso: a tela é uma **tela cinza de baixo contraste** para tudo que é normal; **cor, movimento e contraste forte ficam RESERVADOS quase que exclusivamente para o anormal/alarme**, então a planta normal "parece sem graça" e qualquer desvio salta. Valores são mostrados como elementos analógicos/tendência que **embutem contexto** (faixa normal, setpoint, limites de alarme) em vez de dígitos crus.

> **Lema:** *"If you don't need to see it to run the plant, get it off the screen."* Projete em torno de **informação** (dado em contexto), não de dado cru.

### As três fontes autoritativas

| Fonte | O que contribui |
|-------|-----------------|
| **ANSI/ISA-101.01-2015** *Human Machine Interfaces for Process Automation Systems* | Exige um **ciclo de vida gerenciado** + 2 documentos: **HMI Philosophy** (princípios independentes de plataforma) e **HMI Style Guide** (regras específicas da plataforma — cor, fontes, símbolos, layout, navegação — ex.: para Elipse E3/Power). **NÃO prescreve uma aparência nem uma paleta RGB fixa.** Relatórios de apoio: ISA-TR101.01-2022 (Philosophy), ISA-TR101.02-2019 (Usability & Performance). |
| **The High Performance HMI Handbook** — Hollifield, Habibi, Oliver, Nimmo (PAS, 2008; ISBN 9780977896912) | Texto fundacional. Origem do cinza-base, cor-no-anormal, do **Moving Analog Indicator** e da **hierarquia de 4 níveis** (a hierarquia vem daqui, não do texto da ISA-101). |
| **ASM Consortium** *Effective Console Operator HMI Design Practices* (2ª ed. 2013) | ~64 diretrizes de fatores humanos. Pesquisa ASM: **cinza é o melhor fundo**; contraste mínimo **3:1** símbolo↔fundo. "Vai além de escolher a cor da tela": exige hierarquia, navegação e layout consistentes. |

**Base cognitiva — 3 níveis de Consciência Situacional (Endsley, 1995):** Percepção → Compreensão → Projeção. HP-HMI mapeia direto: telas cinzas + cor-no-anormal = **percepção**; indicadores analógicos com faixa/limites = **compreensão**; tendências embutidas = **projeção**.

**Benefícios documentados** (estudo de simulador patrocinado pela EPRI, 2009 — números citados, não metas normativas): ~**5×** (≈500%) melhor detecção de anormalidade *antes* do alarme; ~**37%** maior taxa de sucesso ao tratá-las; ~**48%** de melhora na detecção pré-alarme **só** pelo uso correto de cor.

---

## 2. As 10 regras centrais (a "constituição" HP-HMI)

1. **Fundo cinza neutro** (claro/médio), nunca preto nem branco. Minimiza ofuscamento em sala de controle 24/7 e preserva faixa de luminância para que tanto elementos normais escuros quanto cores de alarme brilhantes se distingam. (ASM: 3:1 mín.)
2. **Elementos normais são dessaturados e 2D chapado.** Ênfase via **espessura de linha, posição, agrupamento — não cor**.
3. **Cor saturada é RESERVADA para alarme/anormal.** Uma cor de alarme usada em qualquer outra coisa **perde o significado**.
4. **Cor ≠ status.** Ligado/desligado é por **brilho** (§5), não verde/vermelho — usar verde/vermelho de status "rouba" as cores de alarme.
5. **Codificação redundante SEMPRE.** Cor nunca é o único diferenciador: combine **brilho + forma + texto**. (Daltonismo vermelho-verde ≈ 8% dos homens.)
6. **Sem 3D, gradiente, chanfro, sombra, brilho ou foto-realismo.** Consomem faixa de luminância e criam destaque falso.
7. **Pisca (blink) é EXCLUSIVO de alarme não-reconhecido.** Para no Ack; o indicador permanece visível enquanto a condição persistir. **Nunca pisque o texto** (legibilidade) — pisque uma **borda/objeto adjacente**.
8. **Dado vivo (dinâmico)** usa uma cor fria de menor intensidade (azul) para "ler como vivo" sem competir com o alarme.
9. **Valor sempre em contexto** (faixa normal + setpoint + limites). Número cru sozinho é prática **ruim** de HP-HMI.
10. **Limite ~7 códigos de cor distinguíveis** por tela e **≤4 níveis** de hierarquia. Padronize tudo num **Style Guide** do projeto.

---

## 3. Paleta de cores — decimais BGR Elipse prontos

> **A ISA-101.01 NÃO obriga uma paleta RGB.** Cada projeto define a sua no Style Guide. A tabela abaixo é a paleta **PlantPAx (Rockwell PROCES-WP023)**, alinhada à ISA-101 — o conjunto concreto mais autoritativo público. **Os decimais BGR já estão calculados e conferidos** (`elipse = R + G*256 + B*65536`). Trate-os como o **default do Style Guide do projeto**, ajustável.

| Papel | RGB | Hex | **Decimal BGR (Elipse)** |
|-------|-----|-----|--------------------------|
| **Fundo da tela** | 224,224,224 | `#E0E0E0` | **`14737632`** |
| Fundo atrás de abas (alt) | 192,192,192 | `#C0C0C0` | **`12632256`** |
| **Linhas de processo / tubulação / conectores** | 160,160,164 | `#A0A0A4` | **`10789024`** |
| **Borda de equipamento / títulos / rótulos / texto de dado** | 63,63,63 | `#3F3F3F` | **`4144959`** |
| Texto de unidade de engenharia (EU) | 145,145,145 | `#919191` | **`9539985`** |
| **Dado VIVO / dinâmico** (texto do valor) | 71,92,167 | `#475CA7` | **`10968135`** |
| Interior de equipamento estático | = fundo | `#E0E0E0` | **`14737632`** |
| Equipamento **Desligado/Parado** | 128,128,128 | `#808080` | **`8421504`** |
| Equipamento **Ligado/Rodando** (mais claro que o fundo) | 255,255,255 | `#FFFFFF` | **`16777215`** |
| Manual / Transição (jog, partindo/parando) | 147,194,228 | `#93C2E4` | **`14992019`** |
| **Alarme P1 — Urgente** | 226,32,40 | `#E22028` | **`2629858`** |
| **Alarme P2 — Alta** | 236,134,41 | `#EC8629` | **`2721516`** |
| **Alarme P3 — Média** | 245,225,27 | `#F5E11B` | **`1827317`** |
| **Alarme P4 — Baixa** | 145,106,173 | `#916AAD` | **`11365009`** |
| Suprimido/Shelved/Fora de serviço (OOS) | 79,195,247 | `#4FC3F7` | **`16237391`** |
| Texto de alarme sobre fundo vermelho/laranja/magenta | 255,255,255 | `#FFFFFF` | **`16777215`** |
| Texto de alarme sobre fundo amarelo | 63,63,63 | `#3F3F3F` | **`4144959`** |

> ⚠️ **Correções importantes (verificadas — muitos artigos secundários erram):**
> - **Linhas de processo = `#A0A0A4` (`10789024`), NÃO `#3F3F3F`.** O `#3F3F3F` é para **bordas de equipamento, títulos, rótulos e texto**.
> - **Ligado/Rodando = quase-branco (`16777215`), NÃO `#93C2E4`.** `#93C2E4` é o estado **Manual/Transição**.
> - **PlantPAx tem 4 prioridades de alarme** (vermelho/laranja/amarelo/magenta). O "5º nível azul" é outra convenção (Handbook, "Priority 0" diagnóstico — cor varia azul/roxo entre fontes).
> - Os hex `#D32F2F / #F57C00 / #FBC02D / #1976D2` que circulam em alguns guias são **Material Design, não HP-HMI** — não use.

### Como aplicar no Elipse (gotchas de cor)

- **Objetos de desenho nativos** (`DrawString`, `DrawRect`, `DrawScale`, `DrawTank`, `DrawLine`, `DrawPicture`) usam **BGR** → passe o decimal da tabela direto (`obj.BackgroundColor = 14737632`).
- **`CommandButton` e ActiveX (MSForms/E2)** usam **OLE_COLOR (RGB)** → **NÃO** passe o decimal BGR; use `RGB(224,224,224)`. Misturar inverte R↔B.
- Fundo da Tela: `tela.BackgroundColor = 14737632 : tela.FillStyle = 11` (`11`=bkBackground — **obrigatório** p/ a cor pintar; ver gotcha em `elipse-screen-objects`).
- `DrawString` colorido: `Value` (texto) + `TextColor` (cor do texto). Para o **fundo do texto** há 2 caminhos — escolha **um** (não misture): **(A)** `BackColor` + `BackgroundStyle = 1` (usado no exemplo §9, validado em produção); **(B)** `BackgroundColor` + `FillStyle = 11`. **Não** use `Caption`/`ForegroundColor`. Como o canvas já é cinza uniforme, `BackColor = C_BG` (= fundo) deixa o rótulo invisível como caixa.
- **Proibir 3D/gradiente/sombra** em cada objeto: `Effect3D = 0`, `Shadow = False`, `FillStyle` sólido (`0`/`11`) **nunca** `8` (gradiente), não setar `GradientStyle`.

---

## 4. Hierarquia de 4 níveis → FrameSet do Elipse

> 🟢 **Com a biblioteca (§0):** o `hpNavPublisher` + Templates/FrameSets **automatizam** esta hierarquia a partir do XML do PlantModel (`hpXMLCatalog`), com perfis de monitor. O que segue explica o modelo conceitual e o mapeamento manual.

Estruture a navegação por **análise de tarefa do operador**, não por P&IDs. Máx. 4 níveis; nem todo sistema precisa dos 4.

| Nível | Nome | Conteúdo | Controla? |
|-------|------|----------|-----------|
| **L1** | **Process Area Overview** | Visão geral de toda a área do operador: KPIs (produção, eficiência, qualidade, segurança), resumo de alarmes "de relance". Porta de entrada p/ L2. | Pouco — monitoração |
| **L2** | **Process Unit Control** | **Tela primária de operação** ("opere a partir do L2"). Informação + controles p/ a **maioria** das tarefas (liga/desliga, abre/fecha, setpoint, modo) sem drill-down. Layout segue o fluxo do processo — **abstração orientada a tarefa, NÃO cópia literal do P&ID**. | Sim — estação principal |
| **L3** | **Process Unit Detail** | Um único loop/equipamento: faceplates, comandado vs real, runtimes, detalhe de falha, intertravamento, tendências dedicadas. Sob demanda. | Sim — detalhado |
| **L4** | **Support & Diagnostic** | Máxima granularidade: sensores, saúde de PLC/IO, config de intertravamento, manutenção, guia de resposta a alarme, **e o P&ID**. Para *manter*, não *operar*. Raro. | Só diagnóstico |

> **O P&ID vive no L4, NUNCA na tela de operação** (confirmado). "Operar a partir do L2" é a tradição PAS/Handbook (algumas leituras ISA-101 põem a interação mais frequente no L3 — não é universal).

**Mapeamento Elipse** (ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)): um **FrameSet** com:
1. **Frame de header** (identidade da tela/unidade) — persistente.
2. **Frame de navegação** (botões de nível + "voltar/subir") — persistente.
3. **Frame de conteúdo** (troca L1→L2→L3→L4 via `OpenScreen`).
4. **Frame de banner de alarme** (E3Alarm) — **persistente em todos os níveis**.

Navegação = drill-down overview→detalhe, idealmente **1 clique por transição**. **Banner de alarme e navegação ficam visíveis em todos os níveis** — nunca se perde consciência situacional.

---

## 5. Representação de valores analógicos

> 🟢 **Com a biblioteca (§0):** use os gráficos/barras da **`hpdisplaymedia`** (`hpBarGraphAlarmLimVertical`, `hpRadialBar*`, `hpLineChart`, `hpRadarChart`) — já trazem faixa normal + limites prontos (tendência **histórica** continua no `E3Chart` — §0.2). O que segue é o **fundamento** (e o build manual de fallback, quando você não tem a lib).

**Um valor de processo é *dado*; o operador precisa de *informação* = dado em contexto.** Um "900 psi" cru força comparação lenta contra um mapa mental de "o que é bom". A regra: **nunca mostre o número sozinho — mostre com faixa normal, limites de alarme, unidade e tendência recente**, para que o desvio seja percebido pré-atentivamente.

### Moving Analog Indicator (MAI) — o cavalo de batalha

Uma escala fina vertical (ou horizontal) com um **ponteiro/seta** correndo nela, segmentada em **faixas coloridas**:
- **Faixa central "Desirable Operating Range"** (faixa desejável) — azul claro.
- **Faixas de alarme** (Lo/LoLo abaixo, Hi/HiHi acima).
- **Marcas de intertravamento** além das faixas de alarme.
- **Badge de prioridade** (forma+cor+número) piscando se não-reconhecido.
- **Valor numérico + unidade** ao lado.

> Bancos de MAIs relacionados lado a lado, **escalados para que todos os ponteiros formem uma linha horizontal reta quando tudo está normal** — qualquer desvio **quebra a linha** e é pego pré-atentivamente. Use **escala normalizada** e **um único rótulo de unidade compartilhado**.

**Ponteiro > barra preenchida:** *"conforme o valor cai, a barra some; o olho detecta melhor a presença do que a ausência de algo."* Prefira um ponteiro correndo numa escala fixa; se usar preenchimento, **mantenha a moldura da escala e as marcas de limite sempre visíveis**.

**Construção no Elipse:**
- **Escala/moldura:** `DrawScale` com `MinimumValue`/`MaximumValue` = faixa de engenharia, `Ticks` mínimos, `LineColor`/`TextColor` = `4144959`.
- **Faixas coloridas:** `DrawRect` empilhados ATRÁS da escala — faixa desejável `14992019` (azul claro), faixas de alarme nas cores de prioridade. (Use `SendToBack`/`BringToFront` p/ camadas.)
- **Ponteiro:** `DrawRect`/`DrawLine`/`DrawPicture` fino como filho de um **`DynamicMove`**, com `Value` linkado à tag. ⚠️ O **caminho** do `DynamicMove` (Y inicial/final) é configurado **visualmente** no Studio — o `AddObject` cria com caminho default; planeje ajustar visualmente OU criar AnalogBind em `Links.Y` espelhando `Value` (ver `elipse-screen-objects`).
- **Valor:** `DrawString` Display, `TextColor = 10968135` (azul vivo), `Format` com unidade; rótulo de identidade **acima**, valor **abaixo/ao lado**, EU em `9539985`.
- **Setpoint:** o mais simples é um `DrawLine` horizontal atravessando a escala; para um losango, use `DrawBezier` (4 pontos) **ou** um `DrawRect` girado por `DynamicRotate` (a rotação vem do `DynamicRotate`/design-time — o `DrawRect` **não** tem propriedade `Rotation` scriptável). Posicione por `DynamicMove`.

### Tendência embutida / sparkline

*"Trends embutidas com indicação da faixa desejável são usadas em TODAS as telas HP-HMI."* Use **`E3Chart`** (ver [`elipse-e3chart`](../elipse-e3chart/SKILL.md)):
- **Sparkline:** E3Chart pequeno com eixos/legenda ocultos, 1 pena do PV + região sombreada de faixa normal.
- **L2/L3:** E3Chart com pena do PV + penas de limite (Hi/HiHi/Lo/LoLo) + pena de setpoint.
- **Pré-carregue o histórico no `OnPreShow`** (trend-on-demand "funciona mal na prática" — popule a tendência na chamada da tela).

### Nível de vaso/tanque

**Não** use um "blob" saturado preenchendo o tanque inteiro. Use uma tira fina/depição analógica mostrando proximidade aos limites, ou tendência+analógico. Mantenha marcas de limite e escala **sempre visíveis**.

---

## 6. Equipamento e sinótico

- **Símbolos 2D chapados de baixo detalhe** (estilo P&ID), **nunca** 3D/foto-realista. **Banido:** vasos 3D coloridos, equipamento muito detalhado, bombas/correias girando, chamas animadas. Um símbolo consistente por classe de equipamento.
- **Equipamento normal/em serviço é cinza neutro com o interior na MESMA cor do fundo** (`14737632`) — só o contorno aparece, e o equipamento "some" na tela. Bordas em `4144959`; linhas de processo finas em `10789024`.
- **Status por BRILHO, não verde/vermelho:**
  - **Mais claro que o fundo** (`16777215` quase-branco) = **LIGADO / rodando / energizado / aberto** ("imagine uma lâmpada acesa dentro").
  - **Mais escuro que o fundo** (`8421504`) = **DESLIGADO / parado / fechado**.
  - **Igual ao fundo** (`14737632`) = existe mas **sem status sensoriado**.
- **Palavra de status redundante** ao lado do símbolo — `RODANDO / PARADO / ABERTO / FECHADO / AUTO` (`DrawString`). Status **nunca** depende só de cor.
- **De-enfatize tubulação/fundo:** linhas finas cinza-escuro, fluxo consistente (esq→dir / cima→baixo) p/ minimizar cruzamentos. **Sem** colorir tubulação por conteúdo. **Sem gradiente.**
- **Fluxo/sem-fluxo de forma sutil** (linha estática fina + brilho do equipamento a montante), **sem animação** exceto comportamento de alarme.

**Mapeamento Elipse:** `DrawRect`/`DrawTank`/`DrawCircle` com `BorderColor=4144959`, **`ForegroundColor=14737632` + `FillStyle=0`** (preenchimento sólido), `GradientStyle=0`, `Shadow=False`, `Effect3D=0`. Bind do **`ForegroundColor`** (ou `OverrideFillColor` num `DrawGroup`) a uma expressão de estado (TableBind: rodando→`16777215`, parado→`8421504`, sem-feedback→`14737632`) — **nunca** verde/vermelho. **Reutilize** via `DrawGroup` ou XControl (`elipse-elipsex-xcontrol`) com uma propriedade `Status` exposta, definindo o mapeamento brilho+texto uma vez.

---

## 7. Alarmes e condições anormais

A camada de alarme é o **lugar primário e quase exclusivo onde cor forte aparece**. Tela normal = cinza calmo; alarme "salta".

- **Codificação redundante: cor + FORMA geométrica distinta + NÚMERO de prioridade + texto**, perto do equipamento dono (às vezes ligado por linha-guia fina). Convenção (Ignition/Hollifield):
  - **P1 (mais alta)** = **quadrado vermelho** com **"1"** (ex.: trip).
  - **P2** = **triângulo amarelo/âmbar** com **"2"** (fora de limite).
  - **P3** = **triângulo invertido laranja/losango** com **"3"** (alarme de estado de baixa prioridade).
  - **P0 (diagnóstico, mais baixa)** = azul (ou roxo/magenta — varia por fonte).
  - 🔴 **Com a biblioteca, a convenção acima NÃO vale:** forma e cor vêm do próprio indicador `hp*` e do tema — no `hpAlarmIndicatorDigital`, Crítica (`-2`) = **losango magenta "0"** e Alta (`0`) = **quadrado vermelho "1"** (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026; §0.2). Esta lista e a paleta §3 são para o build manual.
- **Estado por animação, não por cores extras:**
  - **Ativo + NÃO-reconhecido →** indicador **PISCA** (borda estática, elemento interno pisca).
  - **Ativo + reconhecido →** **estático**, ainda colorido (opcional: mesma cor em meio-tom/dimmed).
  - **Voltou ao normal →** deixa de ser anormal (opcional flash "normalizado" breve).
  - **Inativo →** sem elemento.
- **Banner de alarme persistente** em toda tela (topo/rodapé): alarme(s) **ativo(s) não-reconhecido(s)** mais recente(s)/maior prioridade, com cor+forma, timestamp, tag, mensagem e Ack inline.
- **Barra de resumo/contagem sempre visível:** contagem de críticos ativos, altos ativos, total não-reconhecido e **taxa de alarmes**. Liga à ISA-18.2 / EEMUA-191 (alvo regime permanente ≈ **6 alarmes/h**).
- **Suprimido/shelved/fora de serviço (OOS)** ganham um **ícone neutro distinto** (azul claro `16237391`) — visivelmente "escondido de propósito", **nunca** ausente em silêncio.
- **Esquema de prioridades pequeno:** tipicamente **3–4 níveis** ativos (+ diagnóstico opcional). A maioria dos alarmes deve ser uma única prioridade "padrão".

**Mapeamento Elipse** (ver [`elipse-alarms`](../elipse-alarms/SKILL.md)):
- **Badge:** `DrawGroup` = forma por prioridade (`DrawRect` quadrado p/ P1; triângulo via `DrawBezier`/`DrawPicture` PNG p/ P2/P3) **+** `DrawString` com o dígito. Bind do `Visible` do grupo ao estado **Ativo** da `AlarmSource` → **a cor só aparece quando anormal**. Cor da forma = **`ForegroundColor` + `FillStyle=0`** (no `DrawGroup` use `OverrideFillColor`): P1 `2629858`, P2 `2721516`, P3 `1827317`, P4 `11365009`. Texto do alarme: branco `16777215` sobre vermelho/laranja/magenta, escuro `4144959` sobre amarelo.
- **Blink só não-reconhecido:** dirija `Visible`/`ForegroundColor` (ou a **borda**) do badge por script com chave num `TimerTag`/`DemoTag` enquanto `Acked = False`; estabilize no Ack. **Não pisque o `DrawString` do texto.**
- **Banner:** grade **`E3Alarm`** num Frame de header/rodapé de altura fixa do FrameSet (persiste na navegação). `AlarmFilter` = ativo + não-reconhecido, ordenado mais-recente-primeiro. O E3Alarm já traz coluna de Severidade/Prioridade em texto → prioridade legível **sem** depender da cor (colorblind-safe).
- **Barra de contagem:** `DrawString`s ligados a contadores do AlarmServer / `E3Query` sobre a grade (críticos ativos, altos ativos, total não-ack, taxa). Cada contagem na cor BGR da prioridade; cinza/zero-suprimido quando = 0.
- **Severity do Elipse** (ver `elipse-alarms`): `-2` Crítico / `0` Alta / `1` Média / `2` Baixa / `-1` inativo. Mapeie Severity→cor de prioridade da tabela §3.

---

## 8. Tabela-resumo: elemento HP-HMI → objeto Elipse (build manual / fallback)

> 🟢 Com a biblioteca (§0), cada elemento abaixo já tem um objeto `hp*` pronto (ver o **catálogo do §0**). Esta tabela é o mapeamento **na unha** com objetos nativos, para fallback ou compreensão.

| Elemento HP-HMI | Implementação Elipse |
|-----------------|----------------------|
| **Base cinza** | `Screen/Frame.BackgroundColor = 14737632` + `FillStyle = 11`. Global, p/ qualquer objeto colorido saltar. |
| **Linhas/tubulação** | `DrawLine`/`DrawConnector`, traço via `BorderColor = 10789024` + `BorderWidth` fino; ênfase por espessura, não cor; sem `GradientStyle`/sombra. |
| **Equipamento estático** | `DrawRect`/`DrawTank`/`DrawCircle`, `BorderColor = 4144959`, `ForegroundColor = 14737632` + `FillStyle = 0` (some no fundo). `GradientStyle = 0`, `Effect3D = 0`. Evite bitmap foto-realista. |
| **Status por brilho** | Bind `ForegroundColor` (`FillStyle=0`): rodando/aberto `16777215`; parado/fechado `8421504`; sem-feedback `14737632`. **Nunca** verde/vermelho. Sempre com `DrawString` de palavra-status. |
| **Valor numérico vivo** | `DrawString` Display, `TextColor = 10968135` (azul frio); valor abaixo do MAI, rótulo acima, EU em `9539985`. |
| **MAI (valor-em-contexto)** | `DrawScale` (faixa de eng., poucos ticks) + faixas `DrawRect` (desejável `14992019`, alarme por prioridade) + ponteiro em `DynamicMove` ligado à tag. Ponteiro > preenchimento. |
| **Setpoint/alvo** | Losango (`DrawRect` rotacionado/`DrawBezier`) por `DynamicMove`, ou `DrawLine` horizontal na escala. |
| **Tendência/sparkline** | `E3Chart` (eixos/legenda ocultos p/ sparkline; completos p/ L2/L3): pena PV + penas de limite + setpoint + região de faixa normal. Pré-carregar histórico no `OnPreShow`. |
| **Nível de tanque** | `DrawScale` + tira fina vs faixa normal marcada; marcas de limite sempre visíveis. Sem blob de cor cheia. |
| **Badge de alarme** | `DrawGroup` = forma/prioridade + `DrawString` dígito; `Visible` ligado ao Ativo da AlarmSource. Cores P1–P4 da §3. |
| **Blink (só não-ack)** | `TimerTag` dirige `Visible`/borda enquanto `Acked=False`; estável no Ack. Não piscar o texto. |
| **Banner de alarme** | `E3Alarm` em Frame fixo do FrameSet (persistente); `AlarmFilter` ativo+não-ack. |
| **Barra de contagem** | `DrawString`s ligados a contadores/`E3Query`; cor por prioridade; zero-suprimido. |
| **Shelved/OOS** | Glifo azul-claro `16237391` (`DrawPicture`/`DrawString`) com `Visible` ligado a Shelved/OutOfService. |
| **Navegação 4 níveis** | `FrameSet`: header + nav persistente + conteúdo (`OpenScreen` L1→L4) + banner. P&ID só no L4. |
| **Template consistente** | 1 Tela mestra com zonas X/Y/W/H fixas (Himetric); derive todas. Codifique paleta/fontes/símbolos como Style Guide. |
| **Símbolos reutilizáveis** | 1 `DrawGroup`/XControl por tipo de equipamento, propriedade `Status` exposta + override de Line/Fill. |
| **Botões** | `CommandButton` usa **OLE_COLOR (RGB)** — `RGB(224,224,224)`; flat/cinza, sem skin 3D. |

---

## 9. Esqueleto `Setup_*.vbs` — uma tela HP-HMI Nível 2

> ⚠️ **FALLBACK.** Este instalador monta uma tela HP **na unha** (sem a biblioteca), útil quando a Biblioteca HighPerformance não está instalada ou para entender o que está por baixo. **Com a lib (§0), você usa os objetos `hp*` prontos** (`hpFaceplate`, barras/gráficos da `hpdisplaymedia`, `hpLyraMenu`…) em vez deste código.

> 🔴 **Antes de copiar o código abaixo (falhas SILENCIOSAS — detalhe §3 / §11):** `DrawString` usa **`Value` + `TextColor`** (NÃO `Caption`/`ForegroundColor`, senão fica invisível); fundo da Tela exige `FillStyle = 11` (sem isso fica transparente); no `DrawString`, escolha **UM** caminho de fundo (`BackColor`+`BackgroundStyle=1` **OU** `BackgroundColor`+`FillStyle=11`, nunca os dois); e desligue 3D em CADA objeto (`Effect3D=0`, `Shadow=False`, `FillStyle` sólido — nunca `8`), pois o default de alguns objetos NÃO é flat.

Instalador idempotente no idioma da casa (ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md)): `On Error Resume Next`, paleta em constantes, FASES, log. Cola num `CustomConfig` de XControl carrier (modo Studio). Constrói: base cinza + 1 MAI (escala+faixas+valor) + 1 bomba com status por brilho + barra de contagem. (Banner E3Alarm e caminho do DynamicMove = passos com `elipse-alarms`/visual — ver notas.)

```vb
' ============================================================================
' Setup_TelaHP.vbs - Tela High Performance HMI (Nivel 2) - padrao ISA-101/PlantPAx
'   FASE 1  Tela cinza-base (L2)
'   FASE 2  MAI: DrawScale + faixas (DrawRect) + valor (DrawString azul)
'   FASE 3  Equipamento (bomba) com status por BRILHO + palavra
'   FASE 4  Barra de contagem de alarmes (DrawStrings)
' Restricoes: sem Option Explicit, sem Sub/Function helpers (Case A inline).
' ============================================================================
' OERN no topo porque CADA objeto abaixo e conferido: Err.Clear + Set x = Nothing antes
' de criar (falhando o AddObject, x NAO fica apontando o objeto da volta anterior) e o
' Err lido antes de contar OK. Sem isso o setup reconfigura o objeto errado e conta OK.
On Error Resume Next

' --- Paleta HP-HMI (decimal BGR) - PlantPAx/ISA-101 (ver skill secao 3) -----
Dim PRJ : PRJ = "Projeto1"
Dim C_BG, C_LINE, C_TEXT, C_EU, C_LIVE, C_RUN, C_STOP, C_BAND_OK
Dim C_P1, C_P2, C_P3, C_P4
C_BG      = 14737632   ' fundo cinza #E0E0E0
C_LINE    = 10789024   ' linhas de processo #A0A0A4
C_TEXT    = 4144959    ' texto/borda #3F3F3F
C_EU      = 9539985    ' unidade de engenharia #919191
C_LIVE    = 10968135   ' dado vivo (azul) #475CA7
C_RUN     = 16777215   ' rodando (quase-branco)
C_STOP    = 8421504    ' parado #808080
C_BAND_OK = 14992019   ' faixa desejavel (azul claro) #93C2E4
C_P1      = 2629858    ' alarme P1 vermelho #E22028
C_P2      = 2721516    ' alarme P2 laranja #EC8629
C_P3      = 1827317    ' alarme P3 amarelo #F5E11B
C_P4      = 11365009   ' alarme P4 magenta #916AAD

Dim g_log, g_ok, g_err : g_log = "" : g_ok = 0 : g_err = 0
Dim tela, obj, n

' ============================================================================
' FASE 1 - Tela cinza-base
' ============================================================================
Set tela = Nothing
Set tela = Application.GetObject("TelaHP_L2")
Err.Clear                  ' nao existir ainda e o caso normal
If tela Is Nothing Then
    Application.CreateFile PRJ, "Panel.Screen", "TelaHP_L2", , False, False
    Set tela = Nothing
    Set tela = Application.GetObject("TelaHP_L2")
    Err.Clear                  ' nao existir ainda e o caso normal
End If
If Not tela Is Nothing Then
    tela.Width  = 50800 : tela.Height = 26696
    tela.BackgroundColor = C_BG : tela.FillStyle = 11    ' 11 = pinta com BackgroundColor
    If Err.Number = 0 Then g_log = g_log & "[OK] Tela cinza-base" & vbCrLf : g_ok = g_ok + 1
Else
    g_log = g_log & "[ERRO] Tela: " & Err.Description & vbCrLf : g_err = g_err + 1 : Err.Clear
End If

If Not tela Is Nothing Then
    ' --- Titulo (texto escuro, sem 3D) -------------------------------------
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "Titulo")
    If Not obj Is Nothing Then
        obj.Value = "UNIDADE 100 - CONTROLE (L2)"
        obj.X = 600 : obj.Y = 300 : obj.Width = 30000 : obj.Height = 1600
        obj.Font.Name = "Arial" : obj.Font.Size = 14 : obj.Font.Bold = True
        obj.TextColor = C_TEXT : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.Effect3D = 0 : obj.Shadow = False
        obj.TextAlignment = 0 : obj.VertTextAlignment = 1
        If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] Titulo: " & Err.Description & vbCrLf : Err.Clear
    End If

    ' ========================================================================
    ' FASE 2 - MAI (Moving Analog Indicator) para "Pressao 100"
    '   Layout (Himetric): escala vertical em x~5000, y 4000..18000
    ' ========================================================================
    ' (a) Faixa de alarme ALTA (atras da escala) - topo
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawRect", True, "MAI_BandHi")
    If Not obj Is Nothing Then
        obj.X = 4700 : obj.Y = 4000 : obj.Width = 700 : obj.Height = 2500
        obj.ForegroundColor = C_P2 : obj.FillStyle = 0 : obj.BorderWidth = 0
        obj.Effect3D = 0 : obj.Shadow = False : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_BandHi: " & Err.Description & vbCrLf : Err.Clear
    End If
    ' (b) Faixa DESEJAVEL (centro) - azul claro
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawRect", True, "MAI_BandOk")
    If Not obj Is Nothing Then
        obj.X = 4700 : obj.Y = 6500 : obj.Width = 700 : obj.Height = 8000
        obj.ForegroundColor = C_BAND_OK : obj.FillStyle = 0 : obj.BorderWidth = 0
        obj.Effect3D = 0 : obj.Shadow = False : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_BandOk: " & Err.Description & vbCrLf : Err.Clear
    End If
    ' (c) Faixa de alarme BAIXA - base
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawRect", True, "MAI_BandLo")
    If Not obj Is Nothing Then
        obj.X = 4700 : obj.Y = 14500 : obj.Width = 700 : obj.Height = 3500
        obj.ForegroundColor = C_P2 : obj.FillStyle = 0 : obj.BorderWidth = 0
        obj.Effect3D = 0 : obj.Shadow = False : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_BandLo: " & Err.Description & vbCrLf : Err.Clear
    End If
    ' (d) Escala (DrawScale) - moldura sempre visivel
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawScale", True, "MAI_Escala")
    If Not obj Is Nothing Then
        obj.X = 5400 : obj.Y = 4000 : obj.Width = 1400 : obj.Height = 14000
        obj.MinimumValue = 0 : obj.MaximumValue = 100 : obj.Ticks = 5
        obj.LineColor = C_TEXT : obj.TextColor = C_TEXT : obj.Format = "0"
        obj.BorderStyle = 5 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_Escala: " & Err.Description & vbCrLf : Err.Clear
    End If
    ' (e) Ponteiro: DrawRect fino dentro de um DynamicMove ligado a tag
    Dim dyn, ptr
    Err.Clear : Set dyn = Nothing
    Set dyn = tela.AddObject("DynamicMove", True, "MAI_Mov")
    If Not dyn Is Nothing Then
        dyn.RangeMin = 0 : dyn.RangeMax = 100
        Err.Clear : Set ptr = Nothing
        Set ptr = dyn.AddObject("DrawRect", True, "MAI_Ponteiro")
        If Not ptr Is Nothing Then
            ptr.X = 4500 : ptr.Y = 11000 : ptr.Width = 1100 : ptr.Height = 250
            ptr.ForegroundColor = C_TEXT : ptr.FillStyle = 0 : ptr.BorderWidth = 0
            ptr.Effect3D = 0 : ptr.Shadow = False
        End If
        ' Liga o movimento ao valor da tag (faixa 0..100 -> caminho vertical):
        ' dyn.Links.CreateLink "Value", "Dados.Pressao100.Value", 0
        ' >>> O CAMINHO (Y inicial/final) do DynamicMove e' configurado VISUALMENTE
        '     no Studio (arraste as alcas). Ver skill elipse-screen-objects.
        g_log = g_log & "[!] Ajustar caminho do MAI_Mov visualmente no Studio" & vbCrLf
        If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_Mov/MAI_Ponteiro: " & Err.Description & vbCrLf : Err.Clear
    End If
    ' (f) Valor numerico (azul vivo) + rotulo + unidade
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "MAI_Valor")
    If Not obj Is Nothing Then
        obj.Value = "62.4"     ' em runtime: Links.CreateLink "Value","Dados.Pressao100.Value",0
        obj.X = 4200 : obj.Y = 18400 : obj.Width = 3200 : obj.Height = 1300
        obj.Font.Name = "Consolas" : obj.Font.Size = 16 : obj.Font.Bold = True
        obj.TextColor = C_LIVE : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.Format = "0.0" : obj.Effect3D = 0
        obj.TextAlignment = 2 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_Valor: " & Err.Description & vbCrLf : Err.Clear
    End If
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "MAI_Rotulo")
    If Not obj Is Nothing Then
        obj.Value = "Pressao 100" : obj.X = 3800 : obj.Y = 2800
        obj.Width = 4200 : obj.Height = 1100
        obj.Font.Name = "Arial" : obj.Font.Size = 9
        obj.TextColor = C_TEXT : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.TextAlignment = 2 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_Rotulo: " & Err.Description & vbCrLf : Err.Clear
    End If
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "MAI_EU")
    If Not obj Is Nothing Then
        obj.Value = "psi" : obj.X = 4200 : obj.Y = 19700
        obj.Width = 3200 : obj.Height = 900
        obj.Font.Name = "Arial" : obj.Font.Size = 8
        obj.TextColor = C_EU : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.TextAlignment = 2 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] MAI_EU: " & Err.Description & vbCrLf : Err.Clear
    End If

    ' ========================================================================
    ' FASE 3 - Bomba (status por BRILHO + palavra), NAO verde/vermelho
    ' ========================================================================
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawCircle", True, "Bomba1")
    If Not obj Is Nothing Then
        obj.X = 15000 : obj.Y = 9000 : obj.Width = 3000 : obj.Height = 3000
        obj.BorderColor = C_TEXT : obj.BorderStyle = 0 : obj.BorderWidth = 20
        obj.ForegroundColor = C_RUN    ' RODANDO = mais claro que o fundo (FillStyle=0)
        obj.FillStyle = 0 : obj.GradientStyle = 0 : obj.Effect3D = 0 : obj.Shadow = False
        ' Em runtime, bind via TableBind em ForegroundColor: rodando->C_RUN, parado->C_STOP, sem-fb->C_BG
        If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] Bomba1: " & Err.Description & vbCrLf : Err.Clear
    End If
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "Bomba1_Status")
    If Not obj Is Nothing Then
        obj.Value = "RODANDO" : obj.X = 14200 : obj.Y = 12300
        obj.Width = 4600 : obj.Height = 1000
        obj.Font.Name = "Arial" : obj.Font.Size = 9 : obj.Font.Bold = True
        obj.TextColor = C_TEXT : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.TextAlignment = 2 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] Bomba1_Status: " & Err.Description & vbCrLf : Err.Clear
    End If

    ' ========================================================================
    ' FASE 4 - Barra de contagem de alarmes (cor por prioridade; cinza se 0)
    ' ========================================================================
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "AlmCrit")
    If Not obj Is Nothing Then
        obj.Value = "CRIT: 0" : obj.X = 30000 : obj.Y = 25200
        obj.Width = 6000 : obj.Height = 1100
        obj.Font.Name = "Arial" : obj.Font.Size = 10 : obj.Font.Bold = True
        obj.TextColor = C_EU    ' cinza pq contagem = 0; em runtime vira C_P1 se >0
        obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.TextAlignment = 0 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] AlmCrit: " & Err.Description & vbCrLf : Err.Clear
    End If
    Err.Clear : Set obj = Nothing
    Set obj = tela.AddObject("DrawString", True, "AlmUnack")
    If Not obj Is Nothing Then
        obj.Value = "NAO-RECON: 0" : obj.X = 38000 : obj.Y = 25200
        obj.Width = 8000 : obj.Height = 1100
        obj.Font.Name = "Arial" : obj.Font.Size = 10 : obj.Font.Bold = True
        obj.TextColor = C_EU : obj.BackColor = C_BG : obj.BackgroundStyle = 1
        obj.TextAlignment = 0 : obj.VertTextAlignment = 1 : If Err.Number = 0 Then g_ok = g_ok + 1 Else g_err = g_err + 1 : g_log = g_log & "[ERRO] AlmUnack: " & Err.Description & vbCrLf : Err.Clear
    End If
End If

' ============================================================================
' Resumo + log
' ============================================================================
g_log = g_log & vbCrLf & "OK=" & g_ok & "  ERROS=" & g_err & vbCrLf
g_log = g_log & "Proximos passos (com companion skills):" & vbCrLf
g_log = g_log & " - Ligar links (Value) das tags reais (DrawString/DynamicMove)" & vbCrLf
g_log = g_log & " - Ajustar VISUALMENTE o caminho do DynamicMove (ponteiro do MAI)" & vbCrLf
g_log = g_log & " - Banner E3Alarm num Frame persistente (elipse-alarms + frame-viewer-setup)" & vbCrLf
g_log = g_log & " - TableBind de status/contagem por prioridade; blink so nao-recon" & vbCrLf

Dim fso, ts
Set fso = CreateObject("Scripting.FileSystemObject")
If Not fso.FolderExists("C:\Temp") Then fso.CreateFolder "C:\Temp"
Set ts = fso.CreateTextFile("C:\Temp\Setup_TelaHP.log", True)
ts.Write g_log : ts.Close
MsgBox "Setup_TelaHP: OK=" & g_ok & " ERROS=" & g_err & vbCrLf & _
       "Log: C:\Temp\Setup_TelaHP.log", vbInformation, "HP-HMI"
```

> **O que o script NÃO faz (de propósito) e por quê:**
> - **Caminho do `DynamicMove`** (ponteiro do MAI): o `AddObject` cria com caminho default; o trajeto Y é configurado **visualmente** no Studio (limitação real — ver `elipse-screen-objects`). Alternativa script-only: AnalogBind em `Ponteiro.Links.Y`.
> - **Banner de alarme:** é uma grade **E3Alarm** num **Frame persistente** do FrameSet → use [`elipse-alarms`](../elipse-alarms/SKILL.md) + [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).
> - **Binds de runtime** (`Links.CreateLink "Value", "Dados.X.Value", 0`), TableBind de status/contagem por prioridade e o **blink só-não-reconhecido** dependem das tags/AlarmSources do projeto.

---

## 10. Checklist Do / Don't

**DO ✅**
- Fundo cinza neutro (`14737632`), nunca preto/branco.
- Tudo normal dessaturado e **2D chapado**; ênfase por espessura/layout.
- **Vermelho e amarelo só para alarme/anormal.**
- Ligado vs parado por **brilho** + palavra + forma — não verde/vermelho.
- **Codifique redundante** (cor + brilho + forma + texto/número) — sobrevive a tons de cinza e daltonismo.
- Valor sempre **em contexto** (faixa + setpoint + limites); analógico p/ contexto + número p/ precisão.
- **Tendências/sparklines embutidas** nas variáveis-chave (projeção).
- **Uma paleta de prioridade fixa** aplicada igual em todo lugar; documente no Style Guide.
- **Blink só em alarme não-reconhecido**; para no Ack; pisque borda/objeto, não o texto.
- **Banner + barra de contagem persistentes** em toda tela; shelved/OOS com ícone neutro distinto.
- **Hierarquia de 4 níveis** por análise de tarefa, templates consistentes, profundidade mínima de clique.

**DON'T ❌**
- Não use verde-rodando / vermelho-parado — rouba cores de alarme e falha p/ daltônicos.
- Não encha telas normais de cor saturada, tubulação colorida por conteúdo, ou blob de nível cheio.
- Não use **3D, gradiente, chanfro, sombra ou foto-realismo**.
- Não mostre número cru sem contexto, nem empilhe dado cru ("all data, no information").
- Não dependa de **cor como único** indicador de status.
- Não reutilize cor de alarme em objeto não-alarme; não anime/gire equipamento nem pisque o texto do alarme.
- Não ponha **P&ID** nem detalhe de diagnóstico na tela de operação — é L4.
- Não passe de ~4 níveis nem ~7 cores distinguíveis por tela.

---

## 11. Armadilhas específicas do Elipse

1. **BGR × RGB:** objetos de desenho nativos = BGR (decimal da tabela §3); **`CommandButton`/ActiveX = RGB** (`RGB(r,g,b)`). Errar inverte vermelho↔azul.
2. **Fundo da Tela:** `BackgroundColor` + `FillStyle = 11` (sem o `11`, o fundo fica transparente). **Fundo de `DrawString`:** use `BackColor` + `BackgroundStyle = 1` (caminho do exemplo) **OU** `BackgroundColor` + `FillStyle = 11` — **um só**, não misture os dois no mesmo objeto (a mistura pinta o cinza-default em vez de `C_BG`).
3. **`DrawString` usa `Value` + `TextColor`**, não `Caption`/`ForegroundColor` (objeto fica invisível se errar).
4. **Não pisque o `DrawString` do texto** — pisque uma **borda/`DrawRect` adjacente** ou o `Visible` do badge. Texto piscando é ilegível e não-HP-HMI.
5. **Desligue 3D/sombra em CADA objeto:** `Effect3D = 0`, `Shadow = False`, `FillStyle` sólido (nunca `8`=gradiente), não setar `GradientStyle`. O default de alguns objetos NÃO é flat.
6. **Caminho do `DynamicMove` é visual** — o `AddObject` não acerta o trajeto; planeje ajuste no Studio ou AnalogBind em `Links.X/Y`.
7. **Ponteiro > preenchimento:** prefira ponteiro em escala fixa a `VerticalPercentFill` (barra "some" no valor baixo).
8. **Severity do Elipse** (`-2` Crít / `0` Alta / `1` Méd / `2` Baixa) → mapeie para a cor de prioridade da §3 (não confie só na cor; o E3Alarm tem coluna de texto).
9. **Objeto `hp*` por script = `AddObject "Lib.Classe"`** com o nome do **`.lib` real** (`hpdisplaymedia`, `hptexts`, `hpmenus`, `hpforms`, `hpXDisplayMedia`…), que **difere** do agrupamento conceitual do §0; confira a versão (2.5 × 2.6) — tabela §0.1 ②. Depois de cada `AddObject`, **`BringToFront`** (objeto novo entra atrás).
10. **`XProperties` do `hp*` NÃO são enumeráveis por script** (`0x1B6`/`0x1C3`) → nomes no **manual LOCAL** (`Help\`, CHM e/ou PDF conforme a versão) e nos **scripts da própria lib** (`GetScript`), nunca chute (§0.1 ③).
11. **NÃO substitua o Viewer do `hpMain`** — tema/pop-ups/Faceplate dependem de `Viewer.hpControls`. Sem **perfil de navegação** o startup cai no assistente → crie `hpNavProfile`/`hpNavMonitor`/`hpNavTemplate`/`hpNavFrameSet` por script (§0.1 ④).
12. **XML de Faceplate:** gere no **Studio** (`hpXMLCatalog.RunEvent "CustomConfig"` + `SaveAll`); gerado em runtime sai sem o atributo `F` → "No faceplate template found" (§0.2).
13. **Diagnóstico:** procure `hp_ERROR` no `.etl` / janela "hp Error" antes de qualquer verificação visual (§0.2).

---

## 12. Fontes e incertezas

**Biblioteca HighPerformance (produto Elipse) — fonte primária do §0**
- Manual oficial (pt-br): https://docs.elipse.com.br/products/hp/
- Manual oficial (en): https://docs.elipse.com.br/products/hp/en-us/
- Manual da HighPerformance Extensions: https://docs.elipse.com.br/documents/en-us/hp/latest/manual/extensions/
- **Manual local da distribuição 2.6** (`…\HighPerformance\Help\highperformancemanual_ptb.chm`; tópicos `hp_intro_file`, `hp_quick_config_guide_viewer`, `hp_object_*_property`) e nomes de classe lidos nos binários `Libraries\*.lib` / `Extensions\XLibraries\*.lib` da mesma distribuição.
- Assinaturas `OpenFile`/`RegisterLibraries`/`DeleteFile`/`ListFiles`/`GetElipseX`/`RunEvent`/`BringToFront`: typelib do E3.
- Receitas do §0.1 ①b/④ e §0.2: medidas em E3 x64 7.0.633 + HP 2.5.164 (08/10/2026), por `/runscript`.
- Catálogo de objetos e novidades da v2.6 derivados do levantamento das mudanças da **v2.6**. Para o detalhe de um objeto/propriedade, o manual oficial é a autoridade.

**Padrões e textos primários**
- ISA-101 (oficial): https://www.isa.org/standards-and-publications/isa-standards/isa-101-standards
- The High Performance HMI Handbook (Hollifield, Habibi, Oliver, Nimmo; PAS; ISBN 9780977896912)
- PAS/ISA — High Performance HMI Overview v2.01 (figuras do MAI, losango de setpoint): https://www.isa.org/getmedia/06130a38-f7af-4b35-8c9c-2c34f25c1977/The-High-Performance-HMI-Overview-v2-01.pdf
- Endsley (1995) Situation Awareness — Human Factors 37(1):32–64

**Paleta concreta autoritativa (alinhada ISA-101)**
- Rockwell PlantPAx Process HMI Style Guide, white paper **PROCES-WP023**: https://literature.rockwellautomation.com/idc/groups/literature/documents/wp/proces-wp023_-en-p.pdf

**ASM / fatores humanos**
- ASM — Why Gray Backgrounds? (cinza melhor; 3:1): https://process.honeywell.com (ASM Consortium white papers)
- Control Engineering — "ASM-compliant HMI goes deeper than screen color"

**Prática / implementações de fornecedor**
- Inductive Automation (Ignition) — High Performance HMI Techniques (formas/números de alarme, blink vs estático)
- RealPars — HP-HMI Colors / What is HP-HMI / 4 níveis
- Corso Systems — The HP HMI Handbook and You (Part 1 & 2)
- EEMUA-191 (alarmes; alvo ~6/h regime permanente)

**Incertezas a carregar (verificadas no levantamento):**
1. **Não existe paleta RGB obrigatória na ISA-101.01** — PlantPAx é o melhor conjunto concreto, mas trate como *default do Style Guide*, configurável por projeto.
2. **Linhas de processo = `#A0A0A4` (`10789024`)**, não `#3F3F3F` (este é borda/texto). Muitos artigos erram.
3. **Ligado = quase-branco**, não `#93C2E4` (que é Manual/Transição).
4. **PlantPAx = 4 prioridades**; o "5º nível azul" é convenção do Handbook (diagnóstico), e o tom do nível diagnóstico varia (azul vs roxo).
5. Os hex Material-Design (`#D32F2F` etc.) que circulam em alguns guias **não** são autoritativos — não use.
6. "**~1 s de load da tela**", "**janela de 1–24 h** do sparkline" e contagens de telas por nível são *defaults de prática*, não valores normativos.
