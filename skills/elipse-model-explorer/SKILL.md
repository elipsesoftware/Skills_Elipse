---
name: elipse-model-explorer
description: >
  Janela ModelExplorer do Elipse Power/Water — PowerExplorer e WaterExplorer. Os dois
  sao o MESMO objeto: IPowerExplorerObject e IWaterExplorerObject sao interfaces VAZIAS
  que herdam de IModelExplorerObject (API identica). Entrada RUNTIME-only pelo Viewer
  (coclass restricted, sem CreateObject): GetPowerExplorer(ObjectPath)/GetWaterExplorer(ObjectPath)
  devolvem o objeto para configurar (NAO mostram); ShowPowerExplorer/ShowWaterExplorer(...)
  criam E mostram. Janela MODELESS (Show nao bloqueia). Config por ActiveTab, TabsEnabled
  (mascara), ReadOnly, Title, ScreenObject, DisplayBkColor, InsertScreenTab (aba de Tela).
  Abas: Analogs/Discretes/Commands/Protections; a aba Comandos faz Selecionar/Operar/Cancelar
  + Intertravamentos. 🔴 Water NAO tem a aba Protections
  (ActiveTab='Protections' no Water = E_INVALIDARG / VBScript Err 5). Triggers: PowerExplorer,
  WaterExplorer, GetPowerExplorer, ShowPowerExplorer, GetWaterExplorer, ShowWaterExplorer,
  ModelExplorer, ActiveTab, TabsEnabled, InsertScreenTab, Unidade de Comando.
---

# Elipse Power/Water — ModelExplorer (PowerExplorer & WaterExplorer)

O **ModelExplorer** é a janela nativa que centraliza, para um equipamento do modelo (elétrico no Power, hidráulico no Water), as **Medidas**, os **Comandos** e — só no Power — as **Proteções**, facilitando a interação entre os objetos nativos do modelo e os objetos gráficos da Tela.

Ele aparece com dois nomes conforme o produto:
- **PowerExplorer** (Elipse Power)
- **WaterExplorer** (Elipse Water)

> 🟢 **DESCOBERTA CENTRAL:** os dois são o **MESMO objeto**. As interfaces `IPowerExplorerObject` e `IWaterExplorerObject` são **VAZIAS** e apenas herdam de **`IModelExplorerObject`** — onde vive 100% da API:
> ```idl
> interface IPowerExplorerObject : IModelExplorerObject { }   // vazia
> interface IWaterExplorerObject : IModelExplorerObject { }   // vazia
> ```
> **Documentar um documenta o outro.** As únicas diferenças são: (1) o método de entrada no Viewer (`Get/ShowPowerExplorer` × `Get/ShowWaterExplorer`), (2) o modelo apontado, e (3) o **Water não tem a aba Proteções**.

> 🔴🔴 **REGRA FIXA ao CRIAR app Power/Water — NÃO PERGUNTE.** Comandos, medidas e intertravamentos da app são operados por esta janela, que o menu dos símbolos importados (`ImportToScreen`) já abre. Mesmo que a especificação descreva popups ou faceplates próprios, **não pergunte "popups da especificação × Explorer"**: use o Explorer e registre na entrega o que a especificação pede e ele não cobre. Popup próprio só com pedido explícito do usuário no chat. Ver [`elipse-power`](../elipse-power/SKILL.md) / [`elipse-water`](../elipse-water/SKILL.md).

---

## 🔑 Pontos de entrada — no VIEWER, em RUNTIME

A janela **não** é criável por `CreateObject`: as coclasses `PowerExplorerObject`/`WaterExplorerObject` são marcadas `restricted`. Você **sempre** entra por um dos 4 métodos do **Viewer** (isto é, `Application` no contexto do Viewer / runtime — ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)):

| Método (Power / Water) | Assinatura | O que faz |
|---|---|---|
| `GetPowerExplorer` / `GetWaterExplorer` | `(BSTR ObjectPath)` → `IDispatch` (o objeto Explorer) | **Cria/obtém e devolve** o objeto para você configurar as propriedades. **NÃO mostra a janela** — você chama `.Show()` depois. |
| `ShowPowerExplorer` / `ShowWaterExplorer` | `(Title, RootObject, Left, Top, ReadOnly, ScreenObject, BKColor, ShowObjHierarchy)` → `IDispatch` | **Cria E mostra** de uma vez (atalho com as props principais já como argumentos). |

```vb
' Padrão recomendado: Get + configurar + Show (controle total) — POWER
Dim pe
Set pe = Application.GetPowerExplorer("SE1.Al_1")   ' caminho do objeto do modelo
pe.Title    = "Alimentador 1"
pe.ReadOnly = False
pe.ActiveTab = "Commands"
pe.Show                                             ' abre a janela (modeless)

' WATER — MESMA API, só troca o método de entrada
Dim we
Set we = Application.GetWaterExplorer("Rede1.Bomba_1")
we.ActiveTab = "Analogs"       ' "Protections" NÃO existe no Water (ver abaixo)
we.Show

' Atalho: cria e mostra num método só
Application.ShowPowerExplorer "Alimentador 1", "SE1.Al_1", 100, 100, False, Nothing, 0, True
```

> 🔴 **RUNTIME-only.** `GetPowerExplorer`/`GetWaterExplorer` são métodos do **`IViewer`** (Viewer rodando). Em design-time (Studio/`Setup_Studio.vbs`, CustomConfig de XControl) não há Viewer → não use lá. Dispare de um **Click de botão**, `OnStartRunning`, ou script de Tela em runtime. (Mesma fronteira do `[?Server]` — ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md).)

> 🟢 **A janela é MODELESS (não bloqueia).** `Show()` abre a janela sem modal (a referência fica viva enquanto a janela existe) e retorna na hora. Logo `pe.Show` **não bloqueia** o script (validado empiricamente no PowerExplorer, 7.0.569). Para popup bloqueante de verdade, o mecanismo é outro (`DoModal` de Tela — ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)). A janela é capturável por título (screenshot).

---

## Propriedades do objeto Explorer (`IModelExplorerObject`)

Valem **igualmente** para PowerExplorer e WaterExplorer. Defaults confirmados.

| Propriedade | Tipo | Default | Descrição |
|---|---|---|---|
| `ActiveTab` | String (BSTR) | `"Analogs"` | Aba ativa. Aceita nome de aba padrão (case-insensitive) ou nome de aba de Tela criada por `InsertScreenTab`. Valor inválido/aba desabilitada → **`E_INVALIDARG`** (§Abas). |
| `TabsEnabled` | LONG (máscara) | `~0` (todas) | Bits das abas visíveis (§Abas). |
| `ReadOnly` | Boolean | (do método) | `True` = a janela não permite escrever valores. |
| `Title` | String | nome do objeto | Título da janela. |
| `ScreenObject` | IDispatch (Screen) | — | Tela associada ao Explorer (`propputref`). |
| `DisplayBkColor` | ECO_COLOR (**BGR**) | — | Cor de fundo dos displays. Cor é **BGR**, não RGB — ver [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md). |
| `SelectionColor` | ECO_COLOR (BGR) | — | Cor de fundo dos displays selecionados. |
| `SelectionColorInactive` | ECO_COLOR (BGR) | — | Cor dos selecionados inativos. |
| `CommandInterlockMode` | enum | — | Comportamento com intertravamento: `0`=DoNothing, `1`=Warning, `2`=BlockCommand. |
| `CommandConfirm` | enum | `0` (Always) | Confirmação do comando: `-1`=Never, `0`=Always. |
| `AnalogInputMode` | enum | `0` (GuessType) | Entrada de medidas analógicas: `0`=GuessType, `1`=KeepType. |
| `SortMode` | enum | `0` (Alphabetic) | Ordenação nas abas: `-1`=NoSort, `0`=Alphabetic, `1`=TypeSorting. |
| `ShowObjectHierarchy` | Boolean | `False` | Mostra a árvore de objetos à esquerda. |
| `ShowMeasurementTimestamp` | Boolean | — | Mostra a coluna de timestamp nas abas de medidas. |
| `IsOpened` | Boolean | — | **Somente-leitura.** `True` se a janela está aberta. |

### Métodos

| Método | Assinatura | Descrição |
|---|---|---|
| `Show()` | — | Abre a janela (modeless). |
| `Close()` | — | Fecha a janela. |
| `CenterWindow()` | — | Centraliza. |
| `SetWindowPlacement` | `([PosX], [PosY], [SizeX], [SizeY])` (todos opcionais) | Posição e tamanho. |
| `InsertScreenTab` | `(TabName, TabTitle, ScreenPath, [Arg])` → Boolean | Insere (ou sobrescreve) uma **aba customizada** vinculada a uma Tela. |
| `RemoveScreenTab` | `(TabName)` → Boolean | Remove uma aba de Tela. |
| `GetScreenTabFrame` | `(TabName)` → IDispatch (Frame) | Devolve o Frame da aba de Tela (para manipular a Tela embutida — ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)). |

---

## 🗂️ Abas — o ponto onde Power e Water DIVERGEM

Abas padrão, com o índice e o **nome exato do `ActiveTab`** (case-insensitive):

| Índice | Nome (`ActiveTab`) | Bit em `TabsEnabled` | Power | Water |
|---|---|---|---|---|
| `0` | `"Analogs"` (Analógicas) | `1` | ✅ | ✅ |
| `1` | `"Discretes"` (Discretas) | `2` | ✅ | ✅ |
| `2` | `"Commands"` (Comandos) | `4` | ✅ | ✅ |
| `3` | `"Protections"` (Proteções) | `8` | ✅ | ❌ **não existe** |

- **`TabsEnabled` é uma máscara de bits** (bit = `1 << índice`): Analógicas=1, Discretas=2, Comandos=4, Proteções=8. Default `~0` (**todas** as abas existentes visíveis). Ex.: só Analógicas + Comandos → `pe.TabsEnabled = 1 Or 4` (=5). Uma aba está habilitada quando `(TabsEnabled And (1<<índice)) <> 0`.
- **`ActiveTab` default = `"Analogs"`.** Setar para uma aba **desabilitada** (fora do `TabsEnabled`) ou **inexistente** → `E_INVALIDARG`. Setar para o mesmo valor atual = no-op (`S_OK`).

### 🔴 Water NÃO tem a aba Proteções

Proteções é elétrico. O WaterExplorer tem só **3** abas padrão (Power = 4): a última aba (Protections) é excluída, e na resolução do nome do `ActiveTab` o valor `"Protections"` nunca casa no Water.

**Consequência prática:** no WaterExplorer, `we.ActiveTab = "Protections"` → `E_INVALIDARG`, que o **VBScript reporta como `Err.Number = 5`** ("Invalid procedure call or argument"). Trate com `On Error Resume Next` + checagem de `Err`, ou simplesmente **não use "Protections" no Water**.

```vb
' Robusto para código que atende os dois produtos:
On Error Resume Next
ex.ActiveTab = "Protections"      ' no Water levanta Err 5
If Err.Number <> 0 Then
    Err.Clear
    ex.ActiveTab = "Commands"     ' fallback
End If
On Error Goto 0
```

### Abas customizadas de Tela

Além das padrão, `InsertScreenTab(TabName, TabTitle, ScreenPath, [Arg])` adiciona uma aba que hospeda uma **Tela** sua — bom para embutir um sinóptico/faceplate junto das medidas. `ActiveTab` também aceita o `TabName` dessas abas. `GetScreenTabFrame(TabName)` devolve o Frame para você comandar a Tela embutida.

---

## 🧭 Comportamento da janela (do manual oficial)

- **Aba Comandos:** lista todos os Comandos cadastrados no equipamento (descrição padrão + Semânticas do objeto de configuração), validando cada um (só mostra os corretamente configurados, já considerando intertravamentos). Botões **Selecionar / Operar / Cancelar** enviam comandos **Select / Operate / Cancel** à Unidade de Comando selecionada. Botão **Intertravamentos** abre janela com estado/condição/valor dos intertravamentos da Unidade de Comando.
- **Abas Analógicas / Discretas (/ Proteções no Power):** montam a lista de Medidas de cada Terminal + da pasta `Measurements`, com descrição, Unidade e Semântica. Informam a **Fonte** ativa; quando a Fonte é do tipo **`Operator`**, o valor é **editável** (selecionar + **F2**, ou duplo-clique; confirmar com **ENTER** — ESC/perda de foco descartam). Botão **Legenda** mostra as cores dos estados das Medidas.

---

## Power × Water — resumo das diferenças

| | PowerExplorer | WaterExplorer |
|---|---|---|
| Entrada no Viewer | `GetPowerExplorer` / `ShowPowerExplorer` | `GetWaterExplorer` / `ShowWaterExplorer` |
| Interface | `IPowerExplorerObject` (= base) | `IWaterExplorerObject` (= base) |
| Abas padrão | Analógicas, Discretas, Comandos, **Proteções** (4) | Analógicas, Discretas, Comandos (3) |
| `ActiveTab="Protections"` | OK | **Err 5 / E_INVALIDARG** |
| Modelo apontado | equipamento/proteção elétricos | equipamento hidráulico |
| API (props/métodos) | **idêntica** | **idêntica** |

---

## 🧪 Provas empíricas (7.0)

- Coclasses/interfaces existem nas libs do produto: `Power.e3` → `IPowerExplorer`/`PowerExplorer`; `Water.e3` → `IWaterExplorer`/`WaterExplorer` (simétricos, incl. `*ExplorerItem`).
- Os 4 métodos do Viewer existem para os dois produtos (`IViewer`: `GetPowerExplorer`/`ShowPowerExplorer`/`GetWaterExplorer`/`ShowWaterExplorer`).
- Comportamento de UI: manual oficial (tópicos PowerExplorer e WaterExplorer).
- Runtime PowerExplorer já validado antes (7.0.569): `ActiveTab` {Analogs/Discretes/Commands/Protections}; `Show` não bloqueia; janela capturável por título `"<objeto> - PowerExplorer"`; base de teste `ElipsePowerDemo`, alvo `SE1.Al_1`.

---

## Cross-references

- [`elipse-power`](../elipse-power/SKILL.md) — modelo elétrico (Terminais, Unidades de Comando, Proteções, Medidas) que o PowerExplorer explora.
- [`elipse-water`](../elipse-water/SKILL.md) — modelo hidráulico que o WaterExplorer explora.
- [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — Viewer/`Application` em runtime, Frames, `DoModal` (a janela do Explorer é modeless).
- [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) e [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — Telas de aba customizada e cores BGR.
- [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — Case A inline em Click/eventos de runtime.
