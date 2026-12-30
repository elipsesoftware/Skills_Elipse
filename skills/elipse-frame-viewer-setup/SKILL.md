---
name: elipse-frame-viewer-setup
description: >
  Viewer, Quadros e navegacao de Telas (E3/Power): OpenScreen
  (`Tela?zoom?scroll?align`), GetFrame, popups.
  🔴 **Viewer por comando:** `E3Viewer.exe localhost -noping`; Full x64:
  Bin32 (x86) e, >=7.0.701, Bin (x64); Full x86: Bin.
  **CRITICOS:** Viewer, Quadro e Divisor SAO criaveis por script (CreateFile
  Panel.Viewer/Panel.Frame). Desde 7.0.652: Divisor.Split(Dock,[Value])/Unsplit so Studio;
  AddObject/DeleteObject de Divisor RECUSADOS. Ate 7.0.651: Divisor.AddObject "FrameSet"
  nasce 2x Restante. **DoModal** e o UNICO popup modal (OpenScreen/ShowScreen NAO
  bloqueiam). **Zoom HIBRIDO:** enum 1-4 + percentual 10-800; default 4 Preencher.
  **Screen.OpenScreen NAO existe** — use GetFrame().OpenScreen; Logon/SignIn inventados
  (use Login/Logout). **Application.Exit()** desde 7.0.545 ABORTA o script chamador.
  Triggers: Viewer1, _top, SplitLink, OnPreShow, NavigateBack, DownloadResource,
  InitialScreen vazio F9, screenshot E3Admin CopyFromScreen, CACHEPATH,
  dividir Quadro, Viewer linha de comando.
---

# Elipse Power — Viewer, FrameSets & Screen Navigation

> 🇧🇷 **Mapeamento Studio UI ↔ classe interna (validado via 5 screenshots em teste 2026-06-08):**
> - "**Quadro**" (no menu **Inserir → Quadro**) é o que a typelib chama de **`Panel.FrameSet`**
> - Quadro raiz nasce com **`Divisor1`** filho (também `Panel.FrameSet`!) — você não cria Frames separados
> - Para dividir: **botão direito** num Divisor OU em qualquer frame → **"Dividir Horizontalmente" / "Dividir Verticalmente"** gera 2 sub-frames como **filhos diretos** (só o Quadro raiz tem Divisor1 explícito; frames internos splittam direto sem Divisor intermediário)
> - Nomes default — split horizontal: `Superior` + `Inferior`; split vertical: `Esquerdo` + `Direito` (renomeie depois conforme convenção)
> - **`SplitDockPosition` enum COMPLETO (combo do Studio):** `0`=dockRemaining, `1`=dockTop, `2`=dockBottom, `3`=dockLeft, `4`=dockRight. **Editável pós-criação** — combo no painel de Propriedades
> - **Splits são binários** (sempre criam 2 filhos); para layouts 3+ colunas/linhas, **splita recursivamente** um dos filhos. Testado em 6 níveis de profundidade sem problema
> - **`SplitLink`** = propriedade do frame que define qual Tela ele carrega (NÃO confundir com "ScreenName" do `OpenScreen` — coisas diferentes!)
> - Não existe propriedade `FrameOrientation` — a orientação vem do tipo de split escolhido no menu
>
> **`Divisor.Split` / `Divisor.Unsplit` e bloqueio de `AddObject`/`DeleteObject` de Divisor — a partir do 7.0.652**
> (mudança incompatível, *breaking change*). Medido no 7.0.656. **Até o 7.0.651 vale o bloco seguinte
> (AddObject + Path C)**; o que muda desde o 7.0.652:
>
> - **`Divisor.Split(DockPosition, [Value])`** — só no **Studio**. Divide um Divisor **sem filhos** em um par
>   **principal + secundário**, pelo mesmo código do editor de Quadros. `DockPosition` = posição do
>   **principal**: `1`=Top, `2`=Bottom, `3`=Left, `4`=Right (aceita Bottom/Right, que o editor não oferece).
>   `Value` opcional, no formato de `SplitValue` (`"30%"`, `"200px"`, `"5000hm"` ou número em himetric);
>   padrão `"50%"`. Retorna o **Divisor principal** (objeto com `Name`/`Item`/`Parent`), para encadear.
>   Nomes padrão do editor: Superior/Inferior, Esquerdo/Direito. Com `%` o secundário fica com o complemento
>   (25% → 75%).
> - **Chamar no Divisor raiz do Quadro**, não no Quadro: `q.Item(1).Split(...)`.
> - **Erros:** `DockPosition` 0 ou fora da faixa e `Value` inválido → `E_INVALIDARG`, sem deixar filho;
>   Divisor que já tem filhos → `E3_E_CHILD_NUM_EXCEEDED` (`0x8004F00E`) — divida um dos filhos; em runtime
>   ou no `_top` do Viewer → `E3_E_NOT_ALLOWED` (`0x8004F018`).
> - **`Divisor.Unsplit()`** — só no Studio. Remove os dois filhos com tudo o que houver dentro (inclusive
>   divisões aninhadas). Num Divisor sem filhos não faz nada; em runtime ou no `_top` → `0x8004F018`.
> - 🔴 **Breaking change (desde o 7.0.652):** `AddObject("FrameSet")` num Divisor é **recusado** com `0x8004F018`
>   (Studio **e** Viewer; vale para colar/importar/arrastar na árvore). **`DeleteObject` de um Divisor
>   retorna `False` SEM erro e não exclui nada** — script que não testa o retorno passa a falhar em silêncio.
>   A exclusão pela GUI do Studio continua removendo o par. Quadros já montados com `AddObject` **abrem
>   normalmente**; a **Verificação de Domínio** acusa o par inválido (ou o Divisor com um filho só) e oferece
>   a correção: o primeiro vira o principal e o secundário fica com o complemento (ou 50/50).
>
>   ```vbscript
>   ' (>= 7.0.652) Quadro Menu | Conteudo, montado por script no Studio
>   Application.CreateFile "Prj", "Panel.Frame", "QuadroPrincipal", "", False, False
>   Dim raiz: Set raiz = Application.GetObject("QuadroPrincipal").Item(1)   ' Divisor1
>   Dim menu: Set menu = raiz.Split(3, "25%")      ' Esquerdo (principal, Left, 25%) + Direito (75%)
>   menu.SplitLink = "TelaMenu"
>   menu.Parent.Item("Direito").SplitLink = "TelaPrincipal"
>   ```
> - 🔴 **CORRIGIDO em 2026-09-02 (medido no 7.0.604): Quadro/Divisor NÃO são "100% GUI-only".** A skill
>   afirmava isso desde 2026-06-24 com base em duas medições que estavam certas mas **não testavam o que a
>   conclusão dizia**: `CreateFile "Panel.FrameSet"` falha (`0x80070057`) porque **o Divisor não nasce
>   solto** — ele vem dentro do Quadro; e `Viewer.AddObject("FrameSet")` é rejeitado (`0x8004FFF9`) porque
>   **o Viewer já tem o seu Divisor raiz** (`_top`, singleton auto-criado). Nenhuma das duas tentou a classe
>   e o pai certos. O que funciona:
>
>   ```vbscript
>   ' Quadro (Frame) é criável no PRJ e JÁ NASCE com o seu Divisor como único filho
>   Application.CreateFile "Prj", "Panel.Frame", "QuadroPrincipal", "", False, False   ' -> 0x0
>   Dim q  : Set q  = Application.GetObject("QuadroPrincipal")
>   Dim div: Set div = q.Item(1)                        ' Divisor1 [FrameSet], 0 filhos
>   Dim p1 : Set p1 = div.AddObject("FrameSet")         ' -> 0x0   (a classe filha de um
>   Dim p2 : Set p2 = div.AddObject("FrameSet")         ' -> 0x0    Divisor é FrameSet!)
>   p1.SplitLink = "TelaEsq" : p1.SplitValue = "50%"   ' -> 0x0 (readback confere)
>   p2.SplitLink = "TelaDir"                            ' -> 0x0
>   Application.GetObject("Viewer1").InitialScreen = "QuadroPrincipal"   ' aceita QUADRO
>   ```
>   Verificado **em runtime**, não só na árvore: o Viewer sobe com o Quadro como janela inicial (título
>   *"… - Título do Quadro"*) e renderiza a Tela do painel.
>   ⚠️ Os dois painéis desse exemplo ficam **ambos Restante** (par inválido): os tamanhos saem dessa
>   configuração inválida (motivo da mudança acima). **Desde o 7.0.652 esse `AddObject` é recusado**
>   (`0x8004F018`) — use `Split`.
>
> - 🔴 **Até o 7.0.651 (antes do `Divisor.Split`, acima), o que REALMENTE não sai por script é o
>   `SplitDockPosition`** — e é **por design**, não por
>   limitação de superfície. A propriedade `SplitDockPosition` recusa com **`E_FAIL` (`0x80004005`)**
>   qualquer transição **de ou para** `dockRemaining` (0), e **todo painel criado por `AddObject` nasce em
>   `dockRemaining`** — então por script ele nunca sai de lá. A propriedade só permite trocar **entre**
>   Top/Bottom/Left/Right num painel que **já é mandante**, e quem torna um painel mandante é o comando de
>   divisão da GUI. Em **runtime** ela falha **quieta** (`S_FALSE`), e fora da faixa dá `E_INVALIDARG`.
>   **Consequência prática:** dois painéis criados por script ficam ambos em *Remaining* e **só um
>   aparece** — o layout dividido de verdade continua sendo **checkpoint manual Path C**, mas por esse
>   motivo específico, e não porque "FrameSet é GUI-only".
>
> - Para apenas **abrir uma Tela** sem montar split, use `Viewer1.InitialScreen` (aceita Tela **ou**
>   Quadro; sem ele o runtime aborta com *"não foi definida a Tela ou Quadro inicial"*) ou
>   `Application.GetFrame("").OpenScreen "Tela", 0` (runtime) — ver seções abaixo.
>
> - 🔑 **A lição de método, que vale para qualquer containment:** `AddObject`/`CreateFile` têm **dois
>   portões, com códigos diferentes** — o de **classe/pai** (`0x80004005`, `0x8004FFF9`, `0x80070057`)
>   vem **antes** do de **quantidade** (`0x8004F00E`). Um código do primeiro grupo diz
>   *"pedi a classe ou o pai errado"*, **não** *"o produto não expõe isso por script"*. Antes de declarar
>   algo GUI-only, esgote as combinações de classe × pai.

This skill covers everything about getting screens onto the Viewer and navigating between them: the object hierarchy, the `OpenScreen` magic-string format, named vs unnamed frames, split layouts, modal popups, and the common pitfalls.

> **Companion skills:** [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) for `AddScript` on button Click events that drive navigation, [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) for screen positioning.

---

## 🚨 APIs INVENTADAS (não use!) — armadilhas comuns de IA

Estas APIs **NÃO EXISTEM** no Elipse E3/Power mas modelos IA frequentemente inventam:

| ❌ Inventada (NÃO USE) | ✅ Correta |
|------------------------|-----------|
| `Screen.OpenScreen "TelaX"` | `Application.GetFrame("_top").OpenScreen "TelaX", 0` |
| `Screen.OpenScreen "TelaX", arg` | `Application.GetFrame("").OpenScreen "TelaX", arg` |
| `Viewer.OpenScreen "TelaX"` | `Application.GetFrame("_top").OpenScreen "TelaX", 0` |
| `Screen.Navigate(...)` | `Application.GetFrame(...).OpenScreen(...)` |
| `Screen.LoadScreen(...)` | só `Application.LoadReport` existe (para Relatórios, não Telas) |
| `Screen.GoTo(...)` | `OpenScreen` é a API |
| `Application.OpenScreen(...)` | `Application.GetFrame(...)` primeiro, **depois** `.OpenScreen` |
| `Application.Logon(...)` (com 'o') | **`Application.Login([Mode],[PosX],[PosY],[WinShowLastCred])`** — ver skill `elipse-security-users-groups` |
| `Application.LogonUser(...)` (com 'o') | `Application.LoginUser(user, password)` (com 'i' — **esse existe!**) |
| `Application.Logoff()` / `LogOff()` | **`Application.Logout()`** |
| `Application.SignIn(...)` / `Application.SignOut()` | `Application.Login` / `Application.Logout` |
| `Viewer.Logon(...)` | `Viewer.Login(...)` (Login existe no Viewer/Application — via typelib IViewer) |

> ✅ **Correção (via typelib):** `Viewer.Login` e `Application.LoginUser` **EXISTEM** (`IViewer` herda `IApplicationBase`). Só `Logon`/`Logoff`/`SignIn`/`SignOut` são inventados.

> 🔴 **`OpenScreen` tem DOIS argumentos obrigatórios:** `OpenScreen(ScreenName, Arg)`. Com um só, o clique dá *"Erro
> de Script … Wrong number of arguments or invalid property assignment"* (**800A01C2**) no Viewer; o Studio **não**
> acusa ao gravar o script. Sem argumento útil, passe `0`. Medido no Power 7.0.699.

**Regra fundamental:** o objeto `Screen` representa a **própria Tela**, não o frame que a contém. **`Screen` NÃO tem método `OpenScreen`** — quem tem é o `Frame`. Para acessar o Frame da Tela atual, use:

```vb
' Frame que contém a Tela atual (= Screen.Parent na maioria dos casos):
Application.GetFrame("")        ' frame atual onde o botão está

' Frame raiz da janela inteira:
Application.GetFrame("_top")    ' útil pra trocar TUDO de uma vez

' Frame nomeado (em layout split):
Application.GetFrame("Conteudo")
```

### Métodos QUE EXISTEM no objeto `Screen`

| Método | Para que serve |
|--------|----------------|
| `Screen.Close(Code)` | Fecha a Tela (dispara `OnHide`). `Code` retorna pro `DoModal`. |
| `Screen.FromPixelX/Y(px)` | Converte pixel → Himetric |
| `Screen.ToPixelX/Y(hm)` | Converte Himetric → pixel |
| `Screen.Item("NomeObjeto")` | Acessa um objeto filho da Tela |

(Ver skill [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) pra lista completa.)

---

## The Viewer object hierarchy

```
Viewer1                          ← root Viewer object
  └── FrameSet "[_top]"          ← reserved root FrameSet (auto-created)
        └── Frame                ← actual window/panel
              └── (Screen)       ← whatever Screen is currently displayed
```

For more complex layouts, FrameSets nest:

```
Viewer1
  └── FrameSet "[_top]"
        └── FrameSet "Divisor1"  (split vertical or horizontal)
              ├── Frame "Header"       → header screen
              ├── Frame "Main"         → main screen
              └── Frame "Footer"       → footer screen
```

### Key objects and their role

| Object | Role |
|--------|------|
| `Viewer1` | The Viewer window. Has `User`, `InitialScreen`, `WindowWidth`, `WindowHeight`, theme. |
| `FrameSet` | A container that divides into Frames. Can host one Screen at a time per Frame slot, OR split into nested FrameSets. |
| `Frame` | A single rendering slot inside a FrameSet. Shows one Screen at a time. |
| `[_top]` | The **reserved** root FrameSet at the top of the Viewer. Always exists. Reference it with `Application.GetFrame("_top")` or `Application.GetFrame("")`. |
| Screen | The actual content (your designed UI) — lives in the project, not in the Viewer hierarchy. |

> **`[_top]`** is the reserved name for the topmost FrameSet. Brackets indicate a special name starting with underscore. You can reference it as `"_top"` or as `""` (empty string) — both mean "the current Viewer's top frame".

---

## The `OpenScreen` magic string format

The `ScreenName` parameter of `OpenScreen` is not just a name — it's a **mini-DSL** with optional suffixes separated by `?`:

```
ScreenName?Zoom?Scroll?Align
```

| Component | Required | Values | Meaning |
|-----------|----------|--------|---------|
| `ScreenName` | ✅ | string | Name of the Screen object in the project |
| `Zoom` | optional | **enum** (NÃO percentual!) — ver tabela abaixo | Modo de escala da Tela na janela |
| `Scroll` | optional | `0` = no scroll bars, `1` = scrollbars when needed, `2` = always | Scrollbar mode |
| `Align` | optional | `0` = default, `1` = top-left, `2` = center, `3` = stretch | Alignment within frame |

#### `Zoom` é HÍBRIDO — modos nomeados OU percentual literal (confirmado empiricamente via Studio GUI 2026-06-09)

A propriedade `Zoom` do `Viewer.InitialScreen` (e do `OpenScreen` em runtime) **não é puro enum nem puro percentual** — é um **híbrido**. O dropdown do Studio (Viewer > Propriedades > aba "Visualizador" > campo Zoom) mostra **17 opções** divididas em 2 grupos:

**Grupo A — 4 modos NOMEADOS (TODOS validados empiricamente 2026-06-09):**

| Opção dropdown | Valor encodado `?Zoom?` | Comportamento |
|----------------|-------------------------|---------------|
| **Preencher** ✅ | **`4`** → `"TelaPrincipal?4??"` | **Fill — escala pra encher TODA a área do Viewer, pode distorcer aspect ratio. PATTERN SCADA PADRÃO.** |
| **Toda Tela** | **`1`** → `"TelaPrincipal?1??"` | Fit — Tela inteira visível, mantém proporção (pode sobrar bordas) |
| **Toda Largura** | **`2`** → `"TelaPrincipal?2??"` | Ajusta para a largura caber 100%, altura pode ter scroll |
| **Toda Altura** | **`3`** → `"TelaPrincipal?3??"` | Ajusta para a altura caber 100%, largura pode ter scroll |

> ⚠️ **Gotcha COUNTER-INTUITIVE — Altura=3 e Largura=2 (ordem trocada vs intuição):**
>
> A ordem do dropdown no Studio é **Preencher, Toda Tela, Toda Altura, Toda Largura** mas os códigos numéricos NÃO seguem essa ordem. Especificamente:
> - "Toda **Altura**" (Height) = **`3`**, NÃO `2`
> - "Toda **Largura**" (Width) = **`2`**, NÃO `3`
>
> Chutar pela ordem do dropdown leva a misturar Altura/Largura. **Sempre referenciar a tabela acima.**

**Grupo B — valores PERCENTUAIS literais (passa direto ao atributo):**

`10`, `20`, `30`, `40`, `50`, `60`, `70`, `80`, `90`, `100`, `150`, `200`, `400`, `800`

Ex: `100` no dropdown → `"TelaPrincipal?100??"` (zoom 100%, sem rescale, Tela mostrada em tamanho nativo).

> 📝 **Conflito Grupo A vs Grupo B (1-4 vs 10+):** o valor `4` é "Preencher" (modo), não 4% (percentual). Por isso o percentual literal mais baixo no dropdown é `10` — abaixo disso (`1`-`9`) os números colidiriam com os modos nomeados. Engine resolve por: `1-4 = enum modo`, `10-800 = percentual`. Valores ≥5 e ≤9 não estão no dropdown e provavelmente são tratados como percentuais minúsculos (ou rejeitados).

> ⚠️ **Refuta versões anteriores desta skill:**
> - V1 (mais antiga): "Zoom é percentual: 0 = fit / auto, 100 = 100%, 50, 200" — **parcial**: percentuais funcionam (Grupo B), mas perdia completamente os 4 modos nomeados do Grupo A
> - V2 (também incorreta): "0=Não usar, 1=Ajustar, 2=Mostrar tudo, 3=Ajustar largura, 4=Preencher" — nomes deduzidos pela ordem do dropdown; **só `4 = Preencher` estava certo**. Toda Altura ≠ "Ajustar largura"; mapeamento real validado via screenshot.
> - V3 (atual): híbrido completo, validado empiricamente para os 4 modos nomeados (teste completo do dropdown).

#### 🧭 Passo-a-passo manual no Studio (confirmado 2026-06-09)

1. **Botão direito** no objeto `Viewer1` no Organizer → **Propriedades**
2. Diálogo "Propriedades de 'Viewer1' (Panel.Viewer)" abre
3. Aba **"Visualizador"** (segunda aba)
4. Campo **"Zoom"** (dropdown) → selecionar **"Preencher"** (ou outro modo da lista)
5. **OK** → **Ctrl+Shift+S** → **F9** para testar

### Examples

```vb
' Simplest — só nome (Tela em tamanho fixo, scroll se Tela > janela)
Application.GetFrame("").OpenScreen "TelaPrincipal", 0

' Preencher (escala pra encher janela — DEFAULT SCADA recomendado)
Application.GetFrame("").OpenScreen "TelaPrincipal?4??", 0

' Setado design-time no Viewer:
viewer1.InitialScreen = "TelaPrincipal?4??"   ' Zoom=4=Preencher

' Zoom 100% literal (mostra Tela em tamanho natural)
viewer1.InitialScreen = "TelaPrincipal?100??"

' Multi-frame com Zoom=Preencher, scroll desabilitado, align=center
Application.GetFrame("Main").OpenScreen "TelaGrafico?4?0?2", "FromBtnGrafico"
```

> 💡 **Recomendação por caso de uso:**
> - **Preencher (`?4??`):** SCADA full-screen onde Tela > janela — **default recomendado** ✅
> - **Toda Tela (`?1??`):** quando aspect ratio da Tela importa (gráficos técnicos, plantas) — Tela inteira sempre visível
> - **Toda Largura (`?2??`):** Tela panorâmica wide (timelines, alarmes em banner) — largura ocupada, altura pode rolar
> - **Toda Altura (`?3??`):** Tela tipo "torre" alta (lista vertical, dashboard) — altura ocupada, largura pode rolar
> - **`100` (`?100??`):** debug / Telas pequenas que cabem na janela sem scroll
> - **`200`, `400`, `800`:** zoom de inspeção (usuário pode mudar via menu se `AllowZoomChange=True`)

---

## Common navigation patterns

### Pattern 1: Simple navigation (single-frame Viewer)

Most projects have a single `Frame` showing one Screen at a time. To navigate:

```vb
' Em qualquer botao da Tela atual:
Application.GetFrame("").OpenScreen "TelaDestino", 0
```

`""` = empty string = the top-level frame of the current Viewer. Works regardless of frame names.

### Pattern 2: Multi-frame layout (header + main)

Setup in Studio:
1. `Viewer1` → `FrameSet [_top]` → divide horizontalmente em 2.
2. Crie 2 Frames: `FrameHeader` (top, height=2500 units) e `FrameMain` (bottom, height=24196).

Navegação no botão "Gráfico":
```vb
' Mantém o header, troca só o main:
Application.GetFrame("FrameMain").OpenScreen "TelaGrafico", 0
```

### Pattern 3: Modal popup (sobreposição)

Use **`DoModal`** para abrir uma Tela como **popup modal de verdade** — **NÃO `ShowScreen`** (que mostra uma Tela já carregada num frame e **NÃO bloqueia**; ver tabela de métodos). `DoModal` carrega a Tela, abre modal e **retorna o `Code`** passado a `Screen.Close(Code)`:

```vb
' DoModal(Screen, Title, Left, Top, W, H, Arg, [Flags]) -> retorna o Code de Screen.Close
Dim ret
ret = Application.DoModal("TelaPopupConfig", "Configuração", 100, 100, 400, 300, "params-aqui", 2051)
' dentro da TelaPopupConfig: Screen.Close(algumCodigo) fecha e devolve algumCodigo em ret
```

- **`Screen` é o NOME da Tela (String)**, não o objeto. Aceita os parâmetros do mini-DSL (`"Tela?100?0?0"`).
- 🔴 **Só em script do Viewer.** Chamado de script do **Studio** (CustomConfig, `/runscript`), por
  `Application.GetObject("Viewer1").DoModal(...)`, dá `0x8004F018` ("Este método só pode ser usado em scripts
  executados no Viewer.") a partir do **7.0.660**. O mesmo vale para `DoModalOp`, `GetFrame`, `Exit`,
  `IsWebViewer` e os demais métodos de runtime do Viewer. Até o 7.0.659 não há esse erro, e por isso não chame
  esses métodos no Studio: `DoModal`/`DoModalOp` retornam **2 sem abrir janela** (parece sucesso), `Exit` fecha o
  Studio e `GetFrame` abre janela dentro dele.
- **`Title` só vale se o `Caption` da Tela estiver vazio**; com `Caption` preenchido ele é ignorado (manual).
  Não é bug.
- **`Arg` chega no `OnPreShow` da Tela.** 🔴 No script inline (Case A) o parâmetro do evento se chama **`Arg`** —
  o Studio gera `Sub Tela_OnPreShow(Arg)`. Escrever `vArg` no corpo lê uma variável **não declarada = Empty**, e
  parece que o `Arg` "chegou vazio". Não precisa de tag de apoio.
- **`Flags`** (soma): 1 barra de título · 2 botão Fechar · 4 Minimizar · 8 Maximizar · 16 borda · 32 redimensionável ·
  64 móvel · 256 sempre no topo · 512 estilo barra de ferramentas · 1024 desabilita botões de objeto · 2048
  centraliza no Quadro. `-1` (omitido) = configuração do Viewer. **`2051` = título + Fechar + centralizada.**
- **Trava de mover/redimensionar (a partir do 7.0.653):** sem a **64** a janela não é arrastada; sem a **32** não
  é redimensionada pela borda, pelo canto nem pelo duplo clique na borda. Vale igual em `DoModal`,
  `SetFrameOptions` e na janela principal (`WindowMovable`/`WindowResizable`, pela aba Configuração ou por script).
  Trocar as Flags com `SetFrameOptions`, com a janela aberta, liga e desliga a trava.
  🔴 **Até o 7.0.652 a trava não vale** em três situações:
  - com a flag **1024**;
  - com o **`DisableTaskSwitching`** ligado;
  - com a janela **maximizada**: um arraste ou um duplo clique a restaura e libera.

  A partir do 7.0.653, a janela maximizada **sem** o botão Maximizar (8) e com a trava continua maximizada ao
  arrastar o título, com duplo clique, pelo Restaurar e com Win+Baixo. Com o botão Maximizar ela pode ser
  restaurada.

  🔴 **Atalhos do Windows (Aero Snap), a partir do 7.0.661:** até o 7.0.660, **Win+Seta**, **Win+Shift+Seta**
  e **Win+Z** (Snap Layouts do Windows 11) **não respeitam a trava**: encaixam, redimensionam e levam a janela a
  outro monitor mesmo sem as Flags 64/32. A partir do 7.0.661, na janela principal, em `GetFrame` e em `DoModal`:
  - sem a **32** (redimensionar), o encaixe (Win+Esquerda/Direita/Cima, Win+Z) é barrado **inteiro**, inclusive a posição;
  - Win+Shift+Esquerda/Direita (outro monitor) segue a **64**: só move, sem mudar o tamanho;
  - a janela maximizada com a trava continua maximizada com Win+Esquerda. Maximizar, minimizar e restaurar seguem
    as regras normais (botões e janela maximizada, acima);
  - depois de um encaixe barrado, a posição de restauração continua a da janela (até o 7.0.660, um duplo clique no
    título levava a janela para o lugar do encaixe, até em outro monitor).

  ⚠️ **Limites conhecidos:** não cobre a miniatura do Snap Assist nem organizadores de terceiros (PowerToys
  FancyZones). No **Windows 10 com 2 monitores**, um Win+Shift+Direita **injetado** (`SendInput`, teclas no mesmo
  instante) ainda leva a janela ao outro monitor; pelo teclado real (≥ 5 ms entre as teclas) a janela fica no
  lugar. Em automação de teclado, espace as teclas.
- Tamanhos: número = pixels; String com `"hm"` = himetric.

(`OpenScreen` abre a Tela num frame e adiciona ao histórico — também não é modal.)

### Pattern 4: Voltar para Tela anterior (histórico)

```vb
' Volta uma Tela no histórico do Frame
Application.GetFrame("").NavigateBack

' Avança
Application.GetFrame("").NavigateForward

' Limpa histórico
Application.GetFrame("").NavigateHistReset
```

Útil para botões "Voltar" / "Avançar" tipo navegador. Note que o Elipse mantém histórico automaticamente quando você usa `OpenScreen`.

### Pattern 5: Passar argumentos para a Tela destino

> 🔴 **Erro dentro de `OnPreShow` NÃO impede a Tela de abrir:** o erro aparece no Viewer como caixa de erro de script (*"Erro de Script — <Tela>_OnPreShow  Erro na linha N: …"*) e, depois do OK, a Tela abre normalmente (o `OnShow` dela dispara). Se a Tela depende do que o `OnPreShow` prepara (ex.: preencher campos a partir do `Arg`), **trate os erros dentro do `OnPreShow`** — senão ela abre com o estado incompleto.

```vb
' Botao: abre TelaDetalhe passando o ID
Application.GetFrame("").OpenScreen "TelaDetalhe", "Tanque-3"

' Na TelaDetalhe, evento OnPreShow (Case A inline: só o corpo; o Studio gera "Sub ..._OnPreShow(Arg)"):
Screen.Item("LblTitulo").Value = "Detalhes do " & Arg
```

`Arg` recebe o segundo parâmetro do `OpenScreen` (ou o `Arg` do `DoModal`). Pode ser string, número, ou até Array
(usando `Array(...)`). 🔴 O nome é **`Arg`**; `vArg` no corpo inline é variável não declarada = Empty.

> 🔴 **`OpenScreen` da MESMA Tela com o MESMO `Arg` não recarrega e NÃO dispara `OnPreShow`.** Mesma Tela +
> `Arg` igual + Tela sem mudança no servidor → só reaplica zoom/scroll. **Com `Arg` diferente a Tela é recarregada**
> e o `OnPreShow` roda. Para reagir a uma mudança com a Tela aberta, use um **evento de usuário da Tela** ligado a
> um tag (`ObjectEvents.AddUserEvent`, ver `creating-scripts-by-scripts`) ou passe um `Arg` diferente.

---

## Configurando a Tela inicial

A Tela que aparece quando o Viewer abre é definida pela propriedade `InitialScreen` do `Viewer1`:

**No Studio:**
1. Domínio → Viewer1 → painel Propriedades → `InitialScreen` = `"TelaPrincipal"`.

**Via script (design-time E runtime):**
```vb
Application.GetObject("Viewer1").InitialScreen = "TelaPrincipal"   ' nome simples do objeto Tela
```

Aceita o mesmo formato do `OpenScreen`: `"TelaPrincipal?100?0?2"` (zoom opcional).

> 🔴 **OBRIGATÓRIO ao criar um app por script:** se você cria o `Viewer` (`CreateFile Panel.Viewer`) e **NÃO** seta `InitialScreen`, o **Viewer NÃO abre a aplicação**: o F9 mostra a caixa de erro *"Não foi possível iniciar a aplicação pois não foi definida a Tela ou Quadro inicial"* — modal que deixa a automação esperando um operador. O Verificar do Studio também acusa *"Tela ou Quadro inicial não encontrado"*. Funciona em **design-time** (`/runscript` com `CreateDomain`/`OpenDomain`) e **PERSISTE** após `SaveAll` — validado 7.0.551: `Viewer1.InitialScreen = "Tela_Processo"` → reabrindo lê `"Tela_Processo"`. Valor = **nome do objeto Tela + sufixo de Zoom (use SEMPRE)**: `"Tela?1??"`=Toda tela / `?2??`=Largura / `?3??`=Altura / `?4??`=Preencher / `?100??`=100% (ver enum Zoom acima). Sem Zoom a tela abre em tamanho nativo (pequena no Viewer).

---

## Setup completo: FrameSet com FrameMain (no Studio)

Passo-a-passo após o `Aplicação Padrão` wizard:

1. No Domínio, expanda **Viewer1** → expanda **FrameSet `[_top]`**.
2. O FrameSet inicial vem com um Frame default — basta renomear:
   - Selecione o Frame → propriedade `Name` = `"FrameMain"`.
3. Configure `FrameMain` para iniciar com a Tela:
   - Propriedade `SplitLink` = `"TelaPrincipal"` (ou `"TelaPrincipal?100?0?2"` para opções).
4. Salve.

Pronto — agora os botões podem fazer `Application.GetFrame("FrameMain").OpenScreen "...", 0` ou `Application.GetFrame("").OpenScreen "...", 0`.

---

## Layout split (header + main + footer)

Para uma estrutura clássica com header fixo:

```
+----------------------------+
| Header (TelaHeader)        |   ← FrameHeader, sempre visível
+----------------------------+
|                            |
| Main (TelaPrincipal/etc)   |   ← FrameMain, muda com navegação
|                            |
+----------------------------+
| Footer (TelaFooter)        |   ← FrameFooter, sempre visível
+----------------------------+
```

**No Studio:**

1. Clique com o botão direito no Divisor → **Dividir Horizontalmente** (gera `Superior` + `Inferior`).
   O `SplitDockPosition` **não escolhe a orientação**: ele diz onde o painel **principal** está ancorado
   (`0`=Restante, `1`=Top, `2`=Bottom, `3`=Left, `4`=Right); o texto
   antigo desta seção dizia "0 = horizontal, 1 = vertical", errado.
2. Configure `SplitValue` do principal (`Superior`) = `"2500hm"` (altura do header em himetric).
   - **`SplitValue` em String carrega a unidade:** `"9%"` grava `9` com `SplitUnit = 0`. `SplitUnit` (propriedade
     oculta) é `0`=Percent, `1`=Pixel, `2`=Himetric.
   - **Número sem unidade fica na unidade ATUAL** do principal (`SplitUnit`), não em himetric: em px,
     `SplitValue = "750"` (ou `1234`) fica em px; na Lista de Propriedades, `25` num principal em % fica `25 %`
     (medido no 7.0.656). Para fixar a unidade, escreva-a.
   - 🔴 **Desde o 7.0.652, valor inválido dá erro 5 e o valor anterior fica:** texto sem número
     (`"abc"`, `""`, `"10xx"`, `"10 cm"`), negativo (`"-5%"`, `-1`), `"1e999"`/`"inf"`/`"nan"`/`"0x10"`, `True`,
     `Null`, `Array(...)` e decimal com o separador que não é o regional. **Até o 7.0.651** o texto inválido
     zerava o tamanho e o negativo era ignorado **em silêncio**. Na Lista de Propriedades a recusa é **sem
     mensagem** (a célula volta ao valor antigo). `Empty`, `False`, `"-0"` e `"0%"` valem 0, e o setter não tem
     faixa (`"150%"` passa); a faixa > 0 e < 100 % é regra só do `Split`. Em runtime vale o mesmo (erro 5).
   - **`SplitBorder = False`** tira a faixa de borda entre o principal e o secundário em runtime. Só vale no
     Divisor **principal** (sem efeito no restante); default `True` (manual). Funciona por script.
   - **Operador arrastar o divisor em execução** exige `SplitResizable` **e** `SplitBorder` em `True`; com um deles em
     `False` o divisor não se move. O novo tamanho é aplicado ao soltar o botão e aparece no `SplitValue` do principal.
     `Esc` não cancela o arraste (medido no 7.0.714). Desde o **7.0.706** o marcador do arraste acompanha o mouse em
     qualquer monitor, em popup (`GetFrame`) e em `DoModal`, inclusive com a flag 256 (sempre no topo). Em build
     anterior com vários monitores, deixe o **principal como o mais à esquerda** no Windows.
3. Divida o `Inferior` de novo para o footer. (≥ 7.0.652, por script: `raiz.Split(1, 2500)` e
   depois `Split` no secundário.)

**SplitLink em cada Frame:**
- `FrameHeader.SplitLink = "TelaHeader?100?0?3"` (zoom 100, no scroll, stretch align)
- `FrameMain.SplitLink = "TelaPrincipal?100?1?2"` (zoom 100, scroll auto, center)
- `FrameFooter.SplitLink = "TelaFooter?100?0?3"`

**Nos botões da TelaHeader:**
```vb
' Botão "Gráfico" troca só o FrameMain:
Application.GetFrame("FrameMain").OpenScreen "TelaGrafico", 0
```

Header e Footer permanecem visíveis.

---

## API rápida — Frame/Viewer

### Métodos mais usados

| Método | Em | Função |
|--------|-----|--------|
| `Application.GetFrame(name)` | `Application` | Obtém um Frame/FrameSet por nome. `""` ou `"_top"` para o root. |
| `.OpenScreen(name, arg)` | Frame/FrameSet | Abre Tela no frame. Adiciona ao histórico. |
| `.ShowScreen(Screen, [Zoom], [Scroll], [Arg], [Align])` | Frame/FrameSet | Mostra uma Tela **já carregada** (via `Viewer.GetScreen`) no frame — **não é modal**. |
| `.NavigateBack` / `.NavigateForward` / `.NavigateHistReset` | FrameSet | Histórico de navegação |
| `.Refresh [Force]` | FrameSet | Força redesenho. Use em loops longos. |
| `.Close(code)` | FrameSet | Fecha janela (popup). |
| `.CaptureScreen(file)` | FrameSet | Screenshot pro BMP. |
| `.MoveFrame(x, y, w, h)` | FrameSet | Move/redimensiona frame popup. |
| `.SetFrameOptions(Title, [Flags])` | FrameSet | Título + estilo da janela. Flags = `FrameSetOptionFlags` (foTitleBar=1, foClose=2, foResize=32, foStayOnTop=256, foCenter=2048...). Chamado de uma Tela dentro de um **painel** do Quadro, age na janela inteira (≥ 7.0.715; até o 7.0.704 dava erro `0x80004005`) |
| `Caption` do Quadro (propriedade) | Quadro aberto na janela | O título da janela é `<título> - <Caption>` e **acompanha a troca em execução**, por script (`Me.Caption`) ou Associação, em `GetFrame`, `DoModal` e na Tela inicial (≥ **7.0.715**; antes ficava o texto da abertura). Só vale o Quadro **externo**: o `Caption` de um Quadro ou Tela dentro de um painel não muda o título |
| `.MaximizeFrame` / `.MinimizeFrame` / `.RestoreFrame` | FrameSet | Estado da janela do frame popup |
| `.BringToFront` / `.SetForegroundWnd` | FrameSet | Traz pra frente / ativa a janela do frame |
| `.FlashWindow(Number, Time)` | FrameSet | Pisca a janela (chamar atenção) |
| `.SetDisableTaskSwitching(Disable)` | FrameSet | Habilita/desabilita troca de tarefa (Alt+Tab) nesse frame. A partir do 7.0.653: as Flags 64/32 continuam valendo com ele ligado; as janelas de `GetFrame`/`DoModal` **mantêm** a barra de título |
| `.NavigateHistCount` / `.NavigateCanGoBack` / `.NavigateCanGoForward` | FrameSet (R-O) | Estado do histórico — use p/ habilitar/desabilitar botões de navegação |
| `.Split(DockPosition, [Value])` / `.Unsplit()` | Divisor de Quadro (Studio) | **Desde o 7.0.652.** Divide em par principal+secundário / desfaz. Ver o bloco do `Divisor.Split` no topo. |

### Auto-verificação visual headless (subir → screenshot → parar, sem olho humano)

> 🔴 **AÇÃO QUE EXIGE AUTORIZAÇÃO EXPLÍCITA — NÃO execute por conta própria.** Subir o runtime (E3Admin `/Start /Viewer`) liga a aplicação de verdade. O padrão correto: **diga ao usuário que você TEM esta capacidade** (rodar a app e capturar a tela para validar visualmente) e **PEÇA autorização**; só execute após um "sim" explícito. Build/edição por `/runscript` **design-time** NÃO precisa disso — só a captura visual, que envolve runtime, exige a autorização.

Para um agente/CI validar o resultado visual de uma Tela há dois caminhos:

- **Interno (precisa do Viewer rodando + script no app):** `Application.GetFrame("_top").CaptureScreen("C:\Temp\tela.bmp")`.
- **Externo (recomendado p/ headless — não injeta script no app):** orquestrar via **E3Admin** + captura do Windows (`System.Drawing.CopyFromScreen`):

```powershell
$bin = '<Install>\Bin'   # E3Admin é x64, em \Bin ; ver App Paths p/ achar o Install
# 1. sobe a app (RODAR SÓ SE SOLICITADO) e espera o Viewer abrir
& "$bin\E3Admin.exe" /Start /Viewer '"C:\caminho\app.dom"'; Start-Sleep 32
# 2. acha a janela do runtime: processo E3Viewer (x64 a partir do 7.0.701 pelo E3Admin x64; antes, x86), título contém "Viewer"
$vp = Get-Process | ?{ $_.MainWindowHandle -ne 0 -and $_.MainWindowTitle -match 'Viewer' } | select -First 1
$h = $vp.MainWindowHandle
# 3. ShowWindow(h,3)=maximize ; força foreground: SetForegroundWindow sozinho é BLOQUEADO
#    (foreground lock) -> envie ALT (keybd_event 0x12 down/up) ANTES, e SetWindowPos HWND_TOPMOST(-1)
# 4. CopyFromScreen no rect da janela -> PNG ; depois SetWindowPos HWND_NOTOPMOST(-2)
# 5. para: /Stop encerra E3Run + E3IoServer ; /Close fecha projeto/Studio.
#    Garanta a BANDEJA antes (ver abaixo) e julgue pela saida do E3Run, nao pela do E3Admin.
if(-not (Get-Process E3Admin -EA SilentlyContinue)){ Start-Process "$bin\E3Admin.exe"; Start-Sleep 3 }  # bandeja
$p = Start-Process "$bin\E3Admin.exe" -ArgumentList '/Stop' -PassThru
if(-not $p.WaitForExit(30000)){ throw 'E3Admin /Stop nao saiu (virou bandeja? usuario no Dominio?)' }
$lim = (Get-Date).AddSeconds(60); while((Get-Process E3Run -EA SilentlyContinue) -and (Get-Date) -lt $lim){ Start-Sleep 1 }
```

> 🔴🔴 **`E3Admin /Stop` (e `/Close`, `/Start`...) que "não volta" = ele VIROU A BANDEJA.** Depois de executar o
> comando, o E3Admin verifica se já há outro E3Admin rodando na sessão; **se não houver nenhum**, ele fica rodando
> como o ícone da bandeja, mesmo tendo recebido parâmetros de linha de comando, e **nunca termina**. O comando em si
> é executado: o log mostra `Requesting E3Server to stop Domain` e, logo depois,
> `TRAYMANAGER ... Registrando a conexão do E3 Admin`. Medido no Power x64 7.0.675: com a bandeja viva o `/Stop` sai
> na hora. Sem ela, o `/Stop` fica vivo, e um segundo `/Stop` sai na hora, porque o primeiro já é a bandeja.
> - **Causa típica numa automação: encerrar a bandeja** com `Get-Process E3Admin | Stop-Process`. O próximo comando
>   vira a bandeja, e um `& E3Admin.exe /Stop` "cru" (o PowerShell espera o fim) deixa o script esperando para
>   sempre. **Não encerre o E3Admin**. Se precisar, suba a bandeja antes (`E3Admin.exe` sem argumento) e use
>   `-PassThru` + `WaitForExit(ms)`.
> - Reiniciar o serviço `E3Server` "resolve" só porque a partida do serviço sobe um E3Admin novo na sessão
>   (E3Admin nascido no mesmo segundo do `Start-Service`), e não porque o E3Server estivesse parado.
> - Outro motivo real para o `/Stop` não voltar: **usuário cadastrado no Domínio**. A ação restrita recebe
>   `E3_E_FORBIDDEN` e abre a caixa "Acesso Restrito" (login). Vale também para `/Start` e `/Close`: cada comando
>   abre a sua caixa e só termina quando ela é respondida. Em automação desassistida, não use o CLI nesse Domínio.
>   Detalhe em `elipse-security-users-groups`.
> - `/Stop` sair **não** garante que o Domínio parou: a chamada é assíncrona (o E3Run some segundos depois).
>   Confirme pela saída do `E3Run`.
> - Encerrar o `E3Run` à força registra a falha de sistema `E3Run.exe` "O processo E3Run (id=...) foi terminado de
>   maneira inesperada" com **peso 10000** (log `FAILURELIST__ Failure reported`), que aparece em *E3 Admin →
>   Falhas*. Ela **não** impede o `/Stop` (medido: E3Run encerrado → `/Stop` sai em 0,1 s).

> 🔴 **Rebuild com Viewer aberto = Telas ANTIGAS.** Um Viewer que fica aberto durante `E3Admin /Stop`, rebuild e
> `/Start` reconecta, mas segue mostrando as Telas da versão anterior (medido no 7.0.699). Depois de rebuild, **feche
> o Viewer e abra um novo**. O `E3Viewer.exe` pede elevação (`requireAdministrator`); com UAC ligado, um processo sem
> elevação não consegue clicar nele (ver `elipse-project-installer`, verificação em runtime).

> 🔴 **Domínio JÁ RODANDO → abra o Viewer pelo `E3Viewer.exe` COM o servidor, nunca sem argumento.**
> `"<produto>\Bin32\E3Viewer.exe" localhost -noping` (x86; o x64 é `\Bin`, ver item 1 abaixo; no lugar de `localhost`: nome da máquina ou `\\.\`;
> vários servidores separados por `,` ou `;`). O servidor é o argumento **solto** (sem `/`). **Sem ele o Viewer
> abre a caixa de conexão e PARA nela** — a janela aparece, mas não conecta e nenhum script de Tela roda; numa
> automação isso parece "abriu mas não conectou". `E3Admin /Viewer` **não** serve aqui: ele só sobe o Viewer
> junto com `/Start <dom>` (sem `/Start` avisa e ignora o Viewer; sem `.dom` dá erro).
>
> 🔑 **Três tropeços ao subir uma app por linha de comando:**
> 1. **Onde mora o `E3Viewer.exe` depende do instalador e do build:**
>    - **Full x64 a partir do 7.0.701:** os dois Viewers. **x64 em `\Bin`** (com `ElipseChart.dll` e
>      `ElipseKeyPad.dll` x64) e **x86 em `\Bin32`**. Atalho novo "Elipse <Produto> Viewer (x64)" só no menu Iniciar.
>      O Viewer x64 roda sem o MSForms (`FM20.DLL`).
>    - **Full x64 até o 7.0.700:** só o x86, em **`\Bin32`** (`E3Admin.exe` e `E3Run.exe` x64 ficam em `\Bin`). Chamar
>      `\Bin\E3Viewer.exe` dá *"The system cannot find the file specified"*.
>    - **Full x86** (em `Program Files (x86)`): não existe `\Bin32`; tudo fica em `\Bin` (medido no Power x86 7.0.699).
>
>    Num script que roda em vários builds, teste se `Bin32\E3Viewer.exe` existe para saber onde está o x86. (Mesmo
>    padrão do `App Paths\E3Studio.exe`, que aponta para `Bin32` num produto x64: prefira `<InstallLocation>\Bin`
>    quando quiser o binário x64.)
>    🔴 **Ao atualizar para o 7.0.701+ muda o Viewer aberto por padrão:** o E3Admin x64 (`/Start <dom> /Viewer`) e o
>    Studio x64 passam a abrir o Viewer **x64**; antes abriam o x86. Uma aplicação com ActiveX só de 32 bits passa a
>    abrir em branco (item 3): chame `Bin32\E3Viewer.exe` direto ou, no Studio, marque "Sempre executar o Viewer
>    x86" (`elipse-studio`, §1). O E3Admin não segue essa opção; no menu Atalhos da bandeja dele (x64),
>    **Ctrl+clique** em Studio ou Viewer abre a versão x86.
> 2. **Sem um objeto `Panel.Viewer` no projeto, o `E3Viewer` recusa a conexão** com a caixa *"A configuração
>    do Viewer não foi encontrada no servidor. Verifique se o objeto Viewer existe na aplicação"*. O Domínio
>    sobe normalmente (E3Run vivo) — só o cliente não entra. Ao montar a app por script, criar o Viewer
>    (`CreateFile ... "Panel.Viewer"`) **e** setar o `InitialScreen` é parte do mínimo, não um extra.
> 3. **ActiveX só de 32 bits não carrega no Viewer x64:** uma Tela com um deles (ex.: `MSComctlLib.ProgCtrl.2`, do
>    `MSCOMCTL.OCX`) **não abre inteira** — o Viewer x64 fica em branco, sem caixa de aviso na tela. Um objeto sem
>    suporte a x64 devolve `E3_E_NOX64` e a Tela não carrega. A mesma Tela abre no Viewer x86 (`Bin32`).
>    Tela em branco num Viewer x64: confira a arquitetura do processo antes de procurar erro na Tela
>    (medido no 7.0.702).
>
> 🔑 **Viewer SOMENTE LEITURA (sem comandos nem escrita):** `"<produto>\Bin32\E3Viewer.exe" <servidor> /READONLY`
> (ex.: `E3Viewer.exe localhost /READONLY`), ou na caixa de conexão do Viewer (aberta quando não se passa servidor)
> marcar *"Iniciar o Viewer no modo apenas de leitura"*. Outras opções da linha de comando: `/SCREEN <Tela>` (Tela
> inicial), `/CACHEPATH <pasta>`, `/PARAMS ...`, `/NOPING`, `/USESERVERS`, `-LEGACYACTIVEX` (mantém os ActiveX do MSForms e o TreeView/ListView/ImageList do MSComctlLib em vez dos nativos, ver [`elipse-msforms`](../elipse-msforms/SKILL.md); até o 7.0.690 se chamava `/KEEPMSFORMS`), `/HELP`. Para conferir em
> runtime, a sessão do Viewer em `[?Server]` tem `ReadOnly = True` (ver `elipse-server-runtime-info`).
>
> 🔴 **`-CACHEPATH` do `E3Viewer` só aceita DISCO LOCAL (a partir do 7.0.600; testado no 7.0.647).**
> Qualquer caminho de rede é recusado **já na 1ª execução**: UNC (por nome ou IP), raiz de compartilhamento,
> `\\?\UNC\...`, `\\host\C$\...`, **unidade mapeada** e SUBST que aponta para rede. Aparece a caixa *"Erro
> Criando Diretório"* (a mensagem cita também "pasta sincronizada na nuvem"), o Viewer sai e nada é criado.
> 🔴 **Mudança de comportamento:** unidade mapeada e SUBST para rede **funcionavam** antes do 600 — script de
> implantação que usava `Z:\...` passa a falhar. Antes do 600, UNC criava a pasta na 1ª execução e falhava da
> 2ª em diante (e mesmo quando "conectava", o cache em share gravava 0 arquivos). Caminho local inexistente
> continua sendo criado; sem `-CACHEPATH` vale o `%TEMP%`. O "Novo Viewer" da reconexão mantém o `/CACHEPATH`.
> Limitação conhecida: um **symlink** local (`mklink /D`) apontando para um share é aceito.
>
> ✅ **Medir a geometria do runtime sem screenshot:** um script no `OnShow` da Tela gravando num arquivo
> (`FileSystemObject`) dá números comparáveis com os de projeto — foi assim que se confirmou que os
> conectores desenham exatamente sobre os pontos de conexão: `ponta=(7000,7000)` em runtime,
> idêntico ao projeto. Mais barato e mais determinístico que comparar pixels.

🔴 **Pegadinhas:** (1) sem o **topmost + truque ALT**, a captura pega a janela que estiver na frente (ex.: navegador), não o Viewer. (2) **path do `.dom` com espaço → entre aspas** no `/Start`. (3) **Não suba o runtime sem pedido explícito** — editar/montar a app por `/runscript` design-time NÃO precisa de runtime.

### Métodos do Viewer (`Application.*` em runtime — via typelib `IViewer`)

> 🔴 Os métodos desta tabela que dependem do ambiente de execução **não rodam em script do Studio**. Chamados por
> `Application.GetObject("Viewer1").<Método>` num CustomConfig ou `/runscript`, dão `0x8004F018` ("Este método só
> pode ser usado em scripts executados no Viewer.") a partir do **7.0.660**. Até o 7.0.659 cada método se comporta
> de um jeito diferente no Studio (`DoModal` retorna como se tivesse aberto, `Exit` fecha o Studio, outros dão
> erro genérico) — não os chame lá.

| Método | Função |
|--------|--------|
| `DoModal(Screen, Title, Left, Top, W, H, Arg, [Flags])` | **Abre Tela modal de verdade** (retorna o `Code` do `Screen.Close`). `Screen` = nome (String); `Title` só se o `Caption` da Tela for vazio; `Arg` → parâmetro `Arg` do `OnPreShow`. Ver Pattern 3. |
| `GetScreen([Name])` | Carrega uma Tela (objeto) para usar com `ShowScreen` |
| `Exit()` | Fecha o Viewer (não é `Close`; **sem parâmetros** — ≠ do `Application.Exit` do Studio, que tem 3). 🆕 **A partir do 7.0.545 ABORTA o script chamador** (e aninhados): nenhuma linha após `Application.Exit` roda, nem com `On Error Resume Next` — alinhado ao Exit do Studio. Antes (desde a v1.0) o script **continuava** executando após o `Exit`. O trabalho feito ANTES do `Exit` persiste. |
| `SetValue(Tag, Val)` / `GetValue(Tag)` / `ToggleValue(Tag, A, B)` | Atalhos de leitura/escrita por path |
| `TrackEvent(Msg, [Comment], [Timestamp])` | Loga evento de rastreamento no DB |
| `ShowFilePicker` / `ShowDatePicker` / `ShowPickColor` | Diálogos de arquivo/data/cor |
| `Playsound(file)` / `Stopsound()` | Som |
| `ExecuteExternalApp(path, args, dir, cmdShow)` | Roda app externo |
| `GetMouseX()` / `GetMouseY()` | Posição do mouse |
| `ESign(ObjName, ...)` | Assinatura eletrônica |
| `SelectMenu(Menu, [Left], [Top])` | Mostra menu de contexto e retorna a seleção |
| `GetKeyPad()` | Referência ao objeto KeyPad (teclado virtual) |
| `DownloadResource(Nome, [ForceRefresh])` | Baixa um recurso do Servidor para o **`E3Cache` da máquina do Viewer** e devolve o caminho local. Aceita arquivo no disco do Servidor **ou Recurso do projeto na forma `[nome.ext]`**. 🆕 **7.0.546:** 2º parâmetro **opcional `ForceRefresh`** — com `True` o recurso é **reconferido no Servidor** (ignora a versão em cache do REC) e rebaixado **só se mudou**; omitido/`False` = comportamento antigo (usa o cache). Ver as pegadinhas abaixo. |

🔴 **`DownloadResource` — pegadinhas (validadas em teste, E3 7.0.580):**
1. **O nome do parâmetro é `ForceRefresh`.** Um nome preliminar ("Revalidate") chegou a circular antes de fixar — o nome antigo **não** existe na assinatura final.
2. **A chamada é pelo OBJETO** (`Viewer.DownloadResource(...)` / `Application.DownloadResource(...)` em runtime). A forma **global** (`DownloadResource "x"`) **não compila** — erro 13.
3. **Máximo 2 argumentos** — o 3º dá **erro 450**.
4. **Recurso inexistente NÃO dá erro**: com `ForceRefresh=True` o método devolve **o próprio parâmetro** (a string que você passou). Não use "retornou algo" como prova de que o download deu certo — confira o arquivo.
5. 🔴 **O cache atualiza por ACESSO — não há refresh em segundo plano.** Medido: 60 min sem nenhuma atualização espontânea (cópia em cache velha, Servidor já na versão nova). É exatamente por isso que o parâmetro existe: sem `ForceRefresh`, uma alteração no Servidor pode ficar invisível indefinidamente.
6. 🔴 **`ForceRefresh` NÃO repinta uma Figura (`DrawPicture`) já carregada.** A afirmação de que "o cache de imagens do DrawPicture é separado" **procede no efeito**, mas com ressalva: o cache **em disco** é o MESMO para os dois caminhos (mesma pasta, mesma convenção de nome) — o que é separado é a **imagem já carregada em memória**. 🔴 **Reatribuir o MESMO `Filename` NÃO repinta** — é no-op (só age se o nome mudou). E enquanto a Figura exibe a imagem, a cópia em cache fica **bloqueada**: `DownloadResource(..., True)` não atualiza e devolve o próprio parâmetro com `Err=0`. Para trocar a imagem (sequência medida no 7.0.614): `Figura.Filename = ""` (a Figura fica em branco) → repetir o `DownloadResource` até ele devolver o caminho do cache (a cópia libera 60–90 s depois) → reatribuir o `Filename`. Compare o retorno com o parâmetro e trate a igualdade como falha. Apontar a Figura para o caminho devolvido NÃO resolve (cria 2ª entrada no cache e quebra em Viewer remoto). Ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md).
7. **Sem mudança no Servidor, `ForceRefresh=True` não rebaixa** — reaproveita a cópia local (comprovável por mtime inalterado e pelo tempo da chamada: 64 MB → 402 ms no download frio contra 128 ms na revalidação).
8. **Viewer remoto funciona** — o arquivo cai no `E3Cache` **da máquina do Viewer**, não do Servidor.

> ⚠️ **Não testados:** Hot-Standby / domínio redundante, **WebViewer**, rede lenta/WAN e queda de conexão no meio do download, múltiplos Viewers simultâneos.

🆕 **TrendAnalysis aberto a partir de Tela janelada — opção "TrendAnalysis no modo janelado" (a partir do 7.0.695).**
Opção do Domínio em E3 Admin › Opções do Domínio › Compatibilidade (**GUI-only**):
- **Habilitada** (padrão de Domínio **novo**): o Trend tem janela própria, independente da janela que o abriu. A Tela
  janelada fica à frente ao abrir e ao fechar o Trend (por `ShowTrendAnalysis` ou por `GetTrendAnalysis` + `Show`),
  também com duas janeladas, Tela modal e Tela principal não maximizada; minimizar ou fechar a janelada (ou a
  principal) não afeta o Trend, que só fecha junto com o Viewer. Posição e tamanho pedidos com a janela ainda fechada
  valem na abertura: `ShowTrendAnalysis` com Left/Top (ex.: `"T", 300, 120` abre em 300,120) e
  `SetWindowPlacement`/`CenterWindow` antes de abrir; pedir só a posição abre no tamanho mínimo, igual ao modo antigo.
- **Desabilitada** (padrão de Domínio **existente**): o comportamento antigo (modo diálogo, o Trend minimiza e fecha
  junto com a janela pai).
- A troca só vale nos **próximos** E3Viewer abertos.
- Até o 7.0.694 a opção não existe: `ShowTrendAnalysis` a partir de uma Tela janelada a manda para **trás** da Tela
  principal; use `GetTrendAnalysis` e depois `Show`.
- A opção vale só para o TrendAnalysis. O visualizador do Relatório de Seção e o Power/Water Explorer abertos de uma
  Tela janelada ficam à frente dela nos dois modos e a Tela vai para trás da principal (até o 7.0.706): abra-os da
  Tela principal quando a ordem das janelas importar.

> **Demais membros de `IViewer` (por grupo — referência, não exaustivo no corpo):** **defaults de Tela no Viewer** — `RenderQuality` (0=Default/1=Normal/2=HighQuality), `ScreenAlignment` (0-2), `AllowContextMenu`, `AllowZoomChange`, `ShowKeyPadOnEdit`; **resolução-alvo / escala** — `TargetResolutionX/Y`, `TargetMarginX/Y`, `TargetDPIX/Y`; **erros de comunicação** — `EnableCommError`, `CommErrorText`, `CommErrorTextColor`, `CommErrorBkColor`; **conexão** — `EnableHeartbeat`, `HeartbeatPeriodMs`, `HeartbeatTimeoutMs`, `ReconnectDialogDelaySec`; **diversos** — `CacheEnable`, `DisableTaskSwitching`, `BlinkTime`, `IsWebViewer` / `IsReadOnly` (R-O), `Params(nome)`. **Segurança** (`Login`/`LoginUser`/`Logout`/`PasswordConfirm`/`ChangePassword`/`ChangeUserPassword`/`UserAdministration`/`IsUserMemberOfGroup`/`GetFullUserName`) → ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md). **Relatório** (`LoadReport`) → [`elipse-e3report`](../elipse-e3report/SKILL.md). **Fórmulas** (`LoadFormulaValues`/`LoadFormulaDlg`/`GetFormulaUnitDataObj`/`GetFormulaValueDataObj`).

### Propriedades do Viewer relevantes

| Propriedade | Tipo | Default | Uso |
|-------------|------|---------|-----|
| `User` | String (RO) | `""` | Login do usuário logado — bom para `DispUsuario` |
| `InitialScreen` | String | `""` | Tela inicial quando Viewer abre |
| `Caption` | String | `"Elipse Viewer"` | Título da janela |
| `WindowWidth` / `WindowHeight` | Integer (px) | `400 × 300` | Tamanho da **janela** do Viewer em **pixels** (confirmado empírico 7.0.551). ⚠️ NÃO é a resolução do monitor (essa prop NÃO existe no Viewer) nem o tamanho da **Tela** (que é Himetric). P/ dimensionar a Tela pela resolução-alvo, use a tabela **px→Himetric** (`Himetric = px × 26,4583`) em [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) §📐 — a Tela nasce só `20000×15000`. |
| `WindowStayOnTop` | Boolean | `False` | Sempre no topo |
| `WindowResizable` | Boolean | `True` | Permite redimensionar |
| `EnableInactivity` | Boolean | `False` | Detecta inatividade |
| `InactivityTime` | Integer | `300` | Segundos para inatividade |

### Eventos do Viewer

| Evento | Quando dispara |
|--------|----------------|
| `OnLogin` | Após `Application.Login(True)` com sucesso |
| `OnLogout` | Após logout |
| `OnInactive` | Quando `InactivityTime` é atingido |

**Exemplo: troca de Tela ao fazer login:**
```vb
' Em Viewer1.OnLogin:
Application.GetFrame("").OpenScreen "TelaOperacao", 0
```

---

## Pitfalls comuns

### 1. "GetFrame retorna Nothing"
- Verifique se o nome do frame está **exato** (case-sensitive).
- Use `""` em vez de `"_top"` se estiver confuso — ambos funcionam para o root.
- Se o frame está aninhado, pode precisar do path: `"FrameSet1.FrameMain"`.

### 2. "OpenScreen executa mas Tela não muda"
- Confirme que `ScreenName` está **exato** (sem extensão, sem path).
- Verifique se a Tela está realmente no projeto (Organizer → projeto → Telas).
- Erro no `OnPreShow` **não** é causa disto: sai a caixa "Erro de Script" no Viewer e, depois do OK, a Tela abre. Se a Tela abre com dados errados, trate/logue os erros dentro do `OnPreShow`.

### 3. "Navegação funciona no Viewer mas falha após login"
- Após `Application.Login(True)`, o frame pode resetar. Re-chame `OpenScreen` no evento `OnLogin` do Viewer.

### 4. "InitialScreen não aparece"
- Salvou no Studio? Re-execute o projeto.
- `InitialScreen` é só uma propriedade — verifique se o `[_top]` tem `SplitLink` apontando para a Tela, OU se você está fazendo `OpenScreen` no `OnStartRunning` do Viewer.

### 5. "Tela popup não fica modal"
- Use **`DoModal`** — nem `ShowScreen` nem `OpenScreen` são modais. `Application.DoModal("X", Titulo, L, T, W, H, Arg, Flags)` (nome da Tela, String) bloqueia até `Screen.Close(Code)` e retorna esse `Code`.
- Para fechar: `Screen.Close 0` (de dentro da Tela popup).

### 6. "Refresh deixando o Viewer lento"
- Não chame `Refresh True` em loops de UI sem necessidade. Use `Refresh` (sem `Force`) — é otimizado.

---

## Padrão "voltar para principal" em apps simples

Setup recomendado pra apps com 3-5 Telas, sem header fixo:

```vb
' Em TODOS os botões "Voltar" das Telas secundárias:
Application.GetFrame("").OpenScreen "TelaPrincipal", 0

' Em TODOS os botões "X" da Tela principal:
Application.GetFrame("").OpenScreen "TelaX", 0
```

Sem split, sem `_top` named — `""` resolve para o frame root e funciona universalmente.

---

## ⭐ Configurar o Viewer via script (design-time)

Quando você roda um instalador `Application.CreateFile`/`AddObject` no Studio editor (ver skill [`elipse-project-installer`](../elipse-project-installer/SKILL.md)), você pode criar o Viewer e configurar **todas** suas propriedades programaticamente. Confirmado em produção (2026-05-22).

### Criar o Viewer via `Application.CreateFile`

```vb
' Em CustomConfig de XControl disparado pelo Studio editor:
Application.CreateFile "MeuProjeto", "Panel.Viewer", "Viewer1", , False, False
```

A `ClassName` para Viewer é **`Panel.Viewer`**. O nome `Viewer1` é o convencional (e o que outros scripts esperam — ex: `Application.GetObject("Viewer1.User")` em links).

### Configurar propriedades do Viewer

Após o CreateFile, recupere a instância e configure:

```vb
Dim viewer1
Set viewer1 = Application.GetObject("Viewer1")
If Not viewer1 Is Nothing Then

    ' --- Titulo e aparencia ---
    viewer1.Caption        = "Minha Aplicacao - Painel Principal"
    viewer1.TitleBar       = True

    ' --- Botoes da janela ---
    viewer1.CloseButton    = True
    viewer1.MaximizeButton = True
    viewer1.MinimizeButton = True

    ' --- Comportamento da janela ---
    viewer1.WindowResizable = True
    viewer1.WindowMovable   = True
    viewer1.WindowStayOnTop = False
    viewer1.CenterWindow    = True

    ' --- Dimensoes iniciais (pixels) ---
    viewer1.WindowWidth     = 1024
    viewer1.WindowHeight    = 768

    ' --- Tela inicial ao abrir o Viewer ---
    viewer1.InitialScreen = "TelaPrincipal"

    ' --- Outras opcoes ---
    viewer1.EnableInactivity = False    ' True habilita evento OnInactive
    viewer1.InactivityTime   = 10       ' minutos (so se EnableInactivity = True)
    viewer1.LoginRetries     = 3        ' tentativas de senha
    viewer1.ShowKeyPadOnEdit = False    ' teclado virtual em SetPoints

End If
```

### Tabela de propriedades comuns do Viewer

| Propriedade | Tipo | Default | Descrição |
|-------------|------|---------|-----------|
| `Caption` | String | "" | Título exibido na barra de título |
| `TitleBar` | Bool | True | Mostra/oculta a barra de título |
| `CloseButton` | Bool | True | Botão X (fechar) |
| `MaximizeButton` | Bool | True | Botão de maximizar |
| `MinimizeButton` | Bool | True | Botão de minimizar |
| `WindowResizable` | Bool | True | Usuário pode redimensionar |
| `WindowMovable` | Bool | True | Usuário pode arrastar |
| `WindowStayOnTop` | Bool | False | Janela sempre acima |
| `CenterWindow` | Bool | True | Centraliza ao abrir |
| `WindowWidth` | Int | (auto) | Largura inicial em pixels |
| `WindowHeight` | Int | (auto) | Altura inicial em pixels |
| `WindowStyle` | Int | 0 | **0=Maximizado (default), 1=Janela (Windowed), 2=Minimizado** — ⚠ corrigido via API `IViewer` (NÃO "0=Normal") |
| `WindowBorder` | **Bool** | True | **`True` = borda da janela visível** (é booleano, NÃO enum Int). `WindowResizable`/`WindowMovable` só valem com borda |
| `WindowSmallTitle` | Bool | False | Barra de título pequena |
| `InitialScreen` | String | "TelaInicial" | Nome da Tela mostrada ao abrir |
| `EnableInactivity` | Bool | False | Dispara `OnInactive` após `InactivityTime` |
| `InactivityTime` | Int | 5 | Minutos de inatividade |
| `LoginRetries` | Int | 3 | Tentativas antes de bloquear login |
| `ShowKeyPadOnEdit` | Bool | False | Teclado virtual em SetPoints |
| `User` | String (R-O) | "" | Login do usuário atualmente logado (read-only) |
| `AllowZoomChange` | Bool | True | Permite ctrl+scroll para zoom |
| `BlinkTime` | Int | 500 | Intervalo de piscar (ms) |
| `RenderQuality` | Int | 0 | Qualidade de renderização |
| `DisableTaskSwitching` | Bool | False | Bloqueia Alt+Tab. Ligado pela propriedade, as janelas de `GetFrame`/`DoModal` abrem **sem** barra de título. A partir do 7.0.653 não libera mais mover/redimensionar sem as Flags 64/32; até o 7.0.652, libera |

### Configurar o `_top` FrameSet via SplitLink (tentativa)

A propriedade `SplitLink` do FrameSet reservado `[_top]` aponta para qual Tela aparece. Em prática, **`Viewer.InitialScreen`** já cobre o caso comum:

```vb
' SUFICIENTE para a maioria dos casos:
viewer1.InitialScreen = "TelaPrincipal"
```

**Tentativa de configurar `SplitLink` diretamente** (pode falhar dependendo da versão — o path com colchetes é sensível):

```vb
Dim topFrameSet
Err.Clear
Set topFrameSet = Application.GetObject("Viewer1.[_top]")
If Not topFrameSet Is Nothing Then
    Err.Clear
    topFrameSet.SplitLink = "TelaPrincipal"
    If Err.Number <> 0 Then
        ' Cai no fallback - InitialScreen ja resolve
        Err.Clear
    End If
End If
```

**Recomendação:** use apenas `Viewer.InitialScreen`. Mexa em `SplitLink` apenas se precisar de layout split (header + main + footer) — ver seção "Split layouts" acima.

### Padrão completo: Viewer1 + Telas em script único

```vb
' Roda em CustomConfig de XControl no Studio editor:

' 1. Cria as Telas
Application.CreateFile "MeuProjeto", "Panel.Screen", "TelaPrincipal", , False, False
Application.CreateFile "MeuProjeto", "Panel.Screen", "TelaConfig",   , False, False
Application.CreateFile "MeuProjeto", "Panel.Screen", "TelaAlarmes",  , False, False

' 2. Cria o Viewer
Application.CreateFile "MeuProjeto", "Panel.Viewer", "Viewer1",      , False, False

' 3. Configura o Viewer
Dim viewer1 : Set viewer1 = Application.GetObject("Viewer1")
viewer1.Caption = "Minha App"
viewer1.WindowWidth = 1280 : viewer1.WindowHeight = 720
viewer1.CenterWindow = True
viewer1.InitialScreen = "TelaPrincipal"

' 4. Cria botoes nas Telas (AddObject) e injeta scripts de navegacao (AddScript)
'    com Application.GetFrame("").OpenScreen "TelaXXX", 0
```

---

## Referências cruzadas

- Para criar a Tela em si: ver [`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md) (CSV de Screen).
- Para injetar os scripts de navegação nos botões: ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) (AddScript).
- Para automatizar tudo num único setup: ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md).
