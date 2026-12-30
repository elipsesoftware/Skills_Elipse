---
name: elipse-screen-objects
description: >
  Elipse E3/Power Screen Objects (controles visuais): Tela + eventos
  Click/Key*/Mouse*/OnPreShow/OnShow/OnHide; coords Himetric (1000=1cm); 11 controles
  (DrawArc/Bezier/Line/Connector/Group/Picture/Scale/String/Tank) + DynamicMove/Rotate. Gotchas:
  DrawString usa **`Value`** (NAO `Caption`) e **`TextColor`** (NAO `ForegroundColor`).
  **`FillStyle=11` + BackgroundStyle opaco OBRIGATORIOS** p/ o BackgroundColor aparecer.
  **Format de data SEM contexto: `MM` mes, `mm` minuto, `HH` 24 h** (`dd/mm/yyyy` mostra o
  minuto). Objeto novo entra ATRAS: `BringToFront`. DynamicMove/Rotate: o animado e FILHO do
  container. DrawLine.Points 1-BASED. CommandButton nativo (BGR) difere do MSForms (RGB).
  `Obj.Slots` (>=7.0.623) enumera os pontos de conexao. Triggers: "DrawString", "Format data
  hora", "dd/MM/yyyy", "OnPreShow", "FillStyle 11", "TextColor", "botao invisivel",
  "BringToFront", "DynamicMove hierarchy", "DrawLine Points 1-based", "Obj.Slots", "IIf em
  Link", "encher tanque Height+Y".
---

# Elipse E3 / Power — Screen Objects (controles visuais nativos)

The native screen-control catalog: 11 visual primitives that compose every Elipse E3/Power application screen. Coordinates use the **Himetric** system (`1000 units = 1 cm`).

> **Companion skills:**
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — navigation, OpenScreen, Viewer setup.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — decimal color values (BGR), Himetric units (1 unit = 1/100 mm).
> - [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) — reusable XControl components built on top of these primitives.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts in events (Click, Validate, OnPreShow).
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md), [`elipse-e3browser`](../elipse-e3browser/SKILL.md), [`elipse-alarms`](../elipse-alarms/SKILL.md) — ActiveX controls also placed on Screens.

---

## Screen (Tela) — the container

### Events

| Event | When |
|-------|------|
| `Click()`, `DblClick()` | Click / double-click anywhere on the screen |
| `KeyDown(KeyCode, Shift)`, `KeyUp(KeyCode, Shift)` | Key press |
| `MouseDown(Button, Shift, X, Y)`, `MouseUp(...)` | Mouse button (canceling sets `AllowContextMenu = False` indirectly) |
| `OnPreShow(arg)` | **Before** the screen is drawn — typical place to configure objects, receive arguments |
| `OnShow()` | **After** the screen is drawn |
| `OnHide()` | When the screen is closed (also fired by `Close`) |

### Properties da Tela

> 🟢 **Validado no Power 7.0.652:** `Screen.BackgroundColor` **aceita associação** (`CreateLink` persistiu; útil
> para tema via tag do Viewer). `Tip` é propriedade de **todo controle de Tela** (a Tela em si não a expõe), e
> mostra o texto pop-up em runtime (manual). **Não há método para COPIAR uma Tela por script.** Renomear a original
> (`tela.Name = "X_Original"`) e recriar com o nome antigo funciona, porque o Quadro guarda o **nome**: o
> `SplitLink` continuou `"X"` depois do rename e passou a abrir a Tela nova (medido).

A Tela (`Panel.Screen`) tem **tamanho (`Width`/`Height`)** + propriedades de aparência/comportamento:

| Propriedade | Valores | O que é |
|-------------|---------|---------|
| **`Width` / `Height`** | Himetric (`1000`=1 cm) | **Tamanho da Tela** (grupo "Medidas" do painel). Editáveis **e scriptáveis**: `tela.Width = 62000 : tela.Height = 34000`. ⚠️ **`CreateFile "Panel.Screen"` nasce 20000×15000 (PEQUENO!) — SEMPRE redimensione pela resolução-alvo** (ver seção *📐 Tamanho e Layout*). default do wizard ≈ `50800×26696`. |
| `Caption` | string | título da Tela |
| `BackgroundColor` / `ForegroundColor` | ECO_COLOR (BGR) | cores (use `BackgroundColor` com `FillStyle`) |
| `FillStyle` | ScreenStyleConstants (`11`=bkBackground p/ fundo sólido) | preenchimento do fundo |
| `GradientStyle` | GradientStyleConstants | gradiente |
| `PictureFile` / `PicturePosition` | PicturePosition **0-6** (Center/Tile/Stretch/TopLeft/BottomLeft/BottomRight/TopRight) | imagem de fundo (`2`=Stretch full-Tela) |
| `RenderQuality` | 0=Default/1=Normal/2=HighQuality | qualidade de render |
| `ScreenAlignment` | 0=Default/1=TopLeft/2=Center | alinhamento |
| `AllowZoomChange` / `AllowContextMenu` | 0=Default/1=Allow/2=Block | permissões de zoom / menu de contexto |

> ℹ️ **Por que `Width`/`Height` parecem "sumir" na typelib:** `X`/`Y`/`Width`/`Height` de **todo elemento do Panel** (a Tela e os objetos de desenho `DrawRect`/`DrawString`/…) vêm da **camada de elemento/automação compartilhada** — NÃO são redeclarados na interface dual por-objeto (`IScreen`, `IDrawRect`… só trazem o que é específico, ex. `BorderWidth`). Por isso a Tela TEM `Width`/`Height` mesmo não aparecendo no bloco `IScreen`: o painel de Propriedades os edita e o VBScript (late-binding via `IDispatch`) os alcança. **Confirmação empírica = painel de Propriedades** (não basta ler a interface dual da typelib).

### Methods

A interface de script `IScreen` define exatamente **5 métodos**: `Close`, `ToPixelX`, `ToPixelY`, `FromPixelX`, `FromPixelY`. O `Item(Name)` também funciona (acesso a filho por nome), mas vem da **camada de coleção/elemento compartilhada** — não da `IScreen` (mesmo padrão de `Width`/`Height`).

| Method | Effect |
|--------|--------|
| `Close(Code)` | Close the screen. **Fires `OnHide` before closing.** `Code` is the return value for `DoModal`. |
| `FromPixelX(XPixel)` / `FromPixelY(YPixel)` | Convert pixels → Himetric |
| `ToPixelX(XHimetric)` / `ToPixelY(YHimetric)` | Convert Himetric → pixels |
| `Item(Name)` | Access child object by name (via camada de coleção, não `IScreen`) |

### ❌ Métodos INVENTADOS que IA frequentemente sugere (NÃO EXISTEM)

| ❌ NÃO EXISTE | ✅ Use no lugar |
|---------------|-----------------|
| `Screen.OpenScreen(...)` | `Application.GetFrame("_top").OpenScreen(...)` ou `GetFrame("")` |
| `Screen.Navigate(...)` | mesma coisa |
| `Screen.GoTo(...)` | mesma coisa |
| `Screen.ShowScreen(...)` | mesma coisa |
| `Screen.LoadScreen(...)` | não existe; `Application.LoadReport` é só para relatórios |
| `Screen.OpenModal(...)` | `Application.GetFrame(...).OpenScreenModal(...)` |

**`Screen` é a Tela. `Frame` é o container que a contém. Quem navega entre Telas é o `Frame`** — ver skill [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) para detalhes completos de navegação.

```vb
Sub BtnFechar_Click()
    Screen.Close 0
End Sub
```

### Properties

| Property | Default | Meaning |
|----------|---------|---------|
| `Caption` | `""` | Title shown in Viewer's window title bar |
| `AllowContextMenu` | `0` (ppDefault) | **`EPropPermission`, NÃO bool!** ppDefault=0 / ppAllow=1 / ppBlock=2 (via typelib). No *Viewer* a mesma prop é bool — só no Screen é enum. |
| `AllowZoomChange` | `0` (ppDefault) | **`EPropPermission`** (0/1/2), não bool — idem acima |
| `BackgroundColor` | `RGB(192,192,192)` (gray) | Fill color when `FillStyle ≠ Picture` |
| `ForegroundColor` | `RGB(0,0,0)` (black) | Used in gradient/hatched fills |
| `FillStyle` | `0` (Solid) | See enum below |
| `GradientStyle` | `0` (LeftToRight) | Only when `FillStyle = 8` |
| `Layer` | — | Layer group |
| `PictureFile` | `""` | Background image path (only when `FillStyle = 12`) |
| `PicturePosition` | `0` (Center) | See enum below |
| `RenderQuality` | `0` (Default) | GDI vs GDI+ |
| `ScreenAlignment` | `0` (paDefault) | Alignment of screen within viewer |

### 🚨 `FillStyle`: SÃO DOIS ENUMS DIFERENTES (via typelib)

A confusão mais comum desta API. **O FillStyle de um objeto de tela ≠ FillStyle do fundo da Tela:**

| Contexto | Enum (typelib) | Valores |
|----------|-----------|---------|
| **Objeto de tela** (DrawRect, DrawString, DrawTank, DrawArc, DrawLine, etc.) | `FillStyleConstants` | **0-11 SEM gaps:** Solid0/Hollow1/Horizontal2/Vertical3/Downward4/Upward5/Cross6/DiagonalCross7/Gradient8/SemiTransparent9/MouseArea10/Background11. **Não tem Picture.** |
| **Fundo da Tela** (`Screen.FillStyle`) | `ScreenStyleConstants` | **subconjunto COM gaps:** 0/2-8/11/12 (1=Hollow, 9=SemiTransparent, 10=MouseArea **não permitidos** em fundo; + Picture=12) |

#### `Screen.FillStyle` (fundo da Tela) — `ScreenStyleConstants`, COM gaps (1/9/10 ausentes):

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `Solid` | Solid fill (**default**) |
| `2` | `Horizontal` | Horizontal stripes |
| `3` | `Vertical` | Vertical stripes |
| `4` | `Downward` | 45° down-right stripes |
| `5` | `Upward` | 45° up-right stripes |
| `6` | `Cross` | Horizontal + vertical hatch |
| `7` | `DiagonalCross` | Diagonal hatch |
| `8` | `Gradient` | Uses `GradientStyle` + Foreground/BackgroundColor |
| `11` | `Background` | Pinta a área com `BackgroundColor`. **Em `DrawString` é o valor REQUERIDO p/ `BackgroundColor` ter efeito visual** — ver Gotcha #1 na seção `DrawString`. |
| `12` | `Picture` | Background image from `PictureFile` (só na Tela) |

> **Objetos** aceitam adicionalmente `1` (Hollow — sem preenchimento), `9` (SemiTransparent) e `10` (MouseArea — área de clique invisível), que a Tela NÃO aceita. Objetos NÃO aceitam `12` (Picture é exclusivo da Tela; use `DrawPicture` para imagem).

### `Screen.GradientStyle` enum (22 values)

Only effective when `FillStyle = 8 (Gradient)`. Goes from `ForegroundColor` to `BackgroundColor`.

| Value | Constant |
|-------|----------|
| `0` | `LeftToRight` (default) |
| `1` | `RightToLeft` |
| `2` | `VertToCenter` |
| `3` | `VertFromCenter` |
| `4` | `TopDown` |
| `5` | `BottomUp` |
| `6` | `HorzToCenter` |
| `7` | `HorzFromCenter` |
| `8` | `DiagDownRight` |
| `9` | `DiagUpLeft` |
| `10` | `DiagUpToCenter` |
| `11` | `DiagUpFromCenter` |
| `12` | `DiagDownLeft` |
| `13` | `DiagUpRight` |
| `14` | `DiagDownToCenter` |
| `15` | `DiagDownFromCenter` |
| `16` | `SpotBottomRight` |
| `17` | `SpotBottomLeft` |
| `18` | `SpotTopLeft` |
| `19` | `SpotTopRight` |
| `20` | `SpotFromCenter` |
| `21` | `SpotToCenter` |

### `Screen.PicturePosition`

| Value | Effect | Quando usar |
|-------|--------|-------------|
| `0` | Center (**default**) | Logo/marca d'água centralizada em Tela maior que a imagem |
| `1` | Tile | Padrão repetível (textura sutil, grid) |
| **`2`** | **Stretch** ✅ | **Background completo da Tela** (foto/ilustração SCADA) — **recomendado p/ Telas com fundo gráfico** (validado empiricamente 2026-06-09 — Stretch faz a imagem preencher 100% da Tela em qualquer tamanho) |
| `3` | TopLeft | Logo de canto, posição fixa |
| `4` | BottomLeft | Watermark inferior-esquerdo |
| `5` | BottomRight | Watermark inferior-direito |
| `6` | TopRight | Logo superior-direito (canto institucional) |

> 💡 **Gotcha do default:** o default `0 = Center` **NÃO é o que você quer pra background**. Center mantém a imagem em tamanho original centralizada, deixando bordas vazias (cor de `BackgroundColor`) ao redor se a Tela for maior que a imagem. **Pra background SCADA full-Tela, sempre setar `PicturePosition = 2`** (Stretch).

### `Screen.RenderQuality`

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `rqDefault` | Inherits from Viewer (**default**) |
| `1` | `rqNormal` | Force GDI |
| `2` | `rqHighQuality` | Force GDI+ |

### `Screen.ScreenAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `paDefault` | Inherit from Viewer (**default**) |
| `1` | `paTopLeft` | Top-left |
| `2` | `paCenter` | Center |

---

## 📐 Tamanho da Tela e Layout determinístico (o agente é "cego" ao visual)

O agente não vê o resultado renderizado; precisa de regras DETERMINÍSTICAS para entregar a Tela no tamanho certo e sem sobreposição/corte — sem o usuário ter de pedir o ajuste. (Validado empírico 7.0.551.)

### 1. Tamanho da Tela pela resolução-alvo
- **`CreateFile "Panel.Screen"` nasce `20000×15000` Himetric (pequeno!)** — confirmado. SEMPRE redimensione: `scr.Width = … : scr.Height = …` (Himetric, scriptável).
- **Conversão px→Himetric @ 96 DPI: `Himetric = px × 26,4583`** (1 px = 1/96 pol = 0,2646 mm = 26,46 Himetric). Numa Tela já criada também há os métodos nativos `Screen.FromPixelX(px)`/`FromPixelY(px)`.
- 🔴 **A resolução-alvo é uma ESCOLHA, NÃO um read automático do Viewer.** O objeto `Viewer` tem `WindowWidth`/`WindowHeight` (tamanho da **janela** do Viewer em **px**, default `400×300` — você define), mas **NÃO há propriedade de resolução do monitor** (`ScreenWidth`/`ScreenHeight`/`Resolution`/`VideoWidth` todos ausentes — confirmado). `WindowWidth/Height` ≠ resolução-alvo ≠ tamanho da Tela (Himetric). Em runtime a resolução é a do cliente. Escolha o alvo (pergunte ao usuário ou use 1920×1080) e dimensione a **Tela** pela tabela px→Himetric; desconte a barra de título (~71 px) p/ caber sem rolagem.

| Resolução (px) | Tela cheia (Himetric) | Menos barra (~71px) |
|---|---|---|
| 1280×720 | 33866 × 19050 | 33866 × 17172 |
| 1366×768 | 36142 × 20320 | 36142 × 18442 |
| 1920×1080 | 50800 × 28575 | **50800 × 26696** (= default do wizard "Aplicação Padrão") |
| 3840×2160 | 101600 × 57150 | 101600 × 55272 |

### 2. Layout em grade/linha (evita sobreposição e texto cortado)
- **Cursor de layout:** posicione em sequência acumulando `X += larguraAnterior + gap` (gap fixo 300–600 Himetric); novas linhas com `Y += alturaLinha + gap`. Evita coordenada mágica e colisão.
- **Distribua por FRAÇÕES de `Screen.Width`/`Height`** (ex.: coluna esquerda ~5%, direita ~52%), não coordenadas fixas pensadas p/ tela pequena.
- **Largura/altura mínima pelo texto — HEURÍSTICA (@96DPI, NÃO fato de API; calibre olhando o resultado quando der):** `larguraMin ≈ nº_chars × tam_fonte × 20 + 600`; `alturaMin ≈ tam_fonte × 35 + 250`. Ex.: "Desligar" (8 chars) a 12pt → ~2520 → use ≥ 3000.
- **Defaults sugeridos (1920×1080):** botão ≥ `3000×900`; rótulo ≥ `4500×800`; título fonte 22–26; cabeçalho 16–18; corpo 12–14.

### 3. 🔴 NÃO existe recurso de AutoSize — dimensionamento de TEXTO/BOTÃO é SEMPRE manual
Não há auto-dimensionamento de objeto pelo texto em nenhum controle nativo. Dimensione `Width`/`Height` na mão (use a heurística do item 2).
- **`DrawString`**: a propriedade `AutoSize` **não existe** (erro 438); nasce **`1×1` Himetric** (minúsculo) → SEMPRE setar `Width`/`Height`. Fonte = objeto **`TextFont`** (`.Size`/`.Name`/`.Bold`) — `DrawString` **não** tem `.Font`. `StretchText` (bool, default False) faz o **texto** acompanhar o tamanho do objeto (mas NÃO redimensiona o objeto pelo texto).
- **`CommandButton`**: a propriedade `AutoSize` existe mas é **INÓCUA POR DESIGN — não é bug.** A escrita aceita qualquer valor mas não muda nada e a leitura retorna sempre `False`; a prop é **`hidden` na typelib** (também não serve para nada nos MSForms) e nunca funcionou no E3. Empírico bate: `btn.AutoSize = True` → lê `False`. **Não reportar; dimensione `Width`/`Height` na mão.** Fonte de texto = **`.Font`** (`.Size`) — CommandButton **não** tem `TextFont`. Default `2540×847`.
- **Sempre setar a fonte EXPLICITAMENTE** (`ds.TextFont.Size = 12`, `btn.Font.Size = 12`) — o default recorta o texto.

### 4. Auto-verificação pós-layout (compensa a "cegueira")
Depois de posicionar, calcule as *bounding boxes* (`X..X+Width`, `Y..Y+Height`) e cheque NO PRÓPRIO script (logue/avise ao violar): (1) nenhum par de objetos se sobrepõe; (2) tudo dentro de `0..Screen.Width` / `0..Screen.Height`; (3) cada texto tem largura ≥ a mínima estimada (item 2). Transforma "rodar → usuário vê cortado → corrigir" em "rodar → o script já avisa colisão/corte".

## 🔴 Use o objeto NATIVO — NÃO monte formas com primitivos

Ao criar Telas por script, **cada coisa desenhada tem um objeto nativo pronto**: use-o. Compor uma forma com vários
primitivos (ex.: um `DrawRect` com quatro `DrawCircle` nos cantos para "arredondar") dá mais objetos, links e camadas
para manter, desalinha ao redimensionar e não responde às propriedades da forma (preenchimento, borda, 3D, sombra).
As ferramentas da barra de desenho do Studio são exatamente estes objetos — o que se faz com um clique na barra se faz
com **um** `AddObject` no script.

| Preciso de… | Use (nativo) | NÃO faça |
|---|---|---|
| Retângulo de cantos arredondados (botão, painel, moldura, vaso) | **`DrawTank`** — é a ferramenta *Retângulo Arredondado* da barra; arredondamento em `RoundAspectX`/`RoundAspectY` (0,1 a 1,0) | `DrawRect` + `DrawCircle` nos cantos |
| Retângulo | `DrawRect` | quatro `DrawLine` |
| Círculo / elipse | `DrawCircle` | vários `DrawArc` |
| Arco, setor (pizza), corda | `DrawArc` + `ArcStyle` | `DrawCircle` com retângulos tapando |
| Polígono, seta, válvula, triângulo | `DrawLine` com `Points` + `PolygonFill` (curvas: `DrawBezier`) | várias linhas soltas ou retângulos girados |
| Nível / enchimento (tanque, barra de progresso) | `VerticalPercentFill` / `HorizontalPercentFill` **do próprio objeto** (`DrawTank`, `DrawRect`, `DrawCircle`, `DrawArc`, `DrawPicture`…) associado à tag | um segundo retângulo por cima, redimensionado por script |
| Degradê | `FillStyle = 8` (Gradient) + as cores do objeto | faixas de retângulos de cores vizinhas |
| Sombra / relevo | `Shadow`, `Effect3D` (e cores/deslocamentos) | cópia deslocada do objeto atrás dele |
| Escala de medidor | `DrawScale` | `DrawLine` + `DrawString` por marca |
| Texto, valor, setpoint | `DrawString` | — |
| Botão | `CommandButton` nativo (ou `DrawString` com `Click`) | `DrawRect` + `DrawString` empilhados |
| Linha que liga dois objetos | `DrawConnector` (pontos de conexão) | `DrawLine` com coordenadas calculadas |
| Movimento / rotação | `DynamicMove` / `DynamicRotate` | script mudando `X`/`Y`/ângulo num timer |
| Figura pronta (bomba, motor, válvula, disjuntor) | Galeria (`DrawPicture` / símbolos), bibliotecas do produto (XControls do Power/Water), `elipse-highperformance`, `elipse-plantmodel` | desenhar o símbolo com primitivos |
| Tendência, lista de alarmes, grade de consulta | `E3Chart`, `E3Alarm`, `E3Browser` | gráfico ou tabela montados com linhas e textos |

**Regra:** antes de combinar dois ou mais primitivos para representar **uma** coisa, procure-a nesta tabela, na barra
de desenho e na Galeria. Só componha quando não houver nativo — e então agrupe (`DrawGroup`) para mover e colorir junto.

## 🏭 Sinótico industrial — boas práticas (validado, 2026-06-29)

Ao montar um sinótico de processo por script (vasos, válvulas, tubos, medidores, estados):
1. **Use os PRIMITIVOS certos — NÃO `DrawRect` cinza p/ tudo.** Vasos = **`DrawTank`** (cilindro/fill; + barra de nível ligada à tag); medidores = **`DrawScale`** (`MinimumValue`/`MaximumValue`); válvulas/símbolos = **`DrawLine`** com `Points`(`AddPoint`)+`PolygonFill` (ex.: gravata-borboleta = 5 vértices em ampulheta); tubos/veio = **`DrawBezier`**/`DrawLine`. Preenchimento = **`ForegroundColor`**, contorno = `BorderColor`/`BorderWidth`, `FillStyle=0` Solid. ⚠️ Geradores ingênuos desenham TUDO como `DrawRect` → caixas cinzas feias; troque pelos primitivos.
2. **Camadas (z-order):** formas de processo (vasos/tubos) ao **FUNDO** (`SendToBack`); **rótulos/valores/estado à FRENTE** (`BringToFront` DEPOIS das formas). E **esconda caixas redundantes** (`Visible=False`) ao sobrepor uma forma nova a uma caixa antiga — senão a antiga reaparece na frente (não há `.Delete()`). Ver seção Z-order abaixo.
3. **Estados → TEXTO** (Ligado/Parado), não número cru: `Links.CreateLink "Value", "IIf(tag.Value=N, ""A"", ""B"")"` (ver Gotcha #0 do DrawString; IIf robusto a lixo/sem-comunicação).
4. **Viewer:** `InitialScreen` SEMPRE com sufixo de **Zoom** (`?1??` toda-tela / `?4??` preencher) — senão abre em tamanho nativo. Ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).
5. **Coords:** escale o layout-fonte → Himetric (ex.: mimic 1180×625 → tela 59000×31250 = **50×**); alinhe; sem sobreposição (ver seção de layout determinístico).
6. **Rodapé com trends + alarme:** os `E3Chart` de rodapé ficam pequenos/cortados se houver **`E3Alarm` SOBREPONDO** (ele costuma nascer largura-cheia no rodapé, ex. `Y=29450 H=1800`, cobrindo a base dos gráficos). Fix: **`Screen.Height` É editável por script** — aumente-a (ex.: 31250→38000) p/ ganhar espaço, deixe os `E3Chart` altos (H~7000) e mova o `E3Alarm` p/ **abaixo** deles (`Y` maior). Trend limpo (sparkline): **`chart.Legend.Visible=False`** + **`chart.Axes.HorAxis.GridStyle=0`**/`VerAxis.GridStyle=0` (ver `elipse-e3chart`).

## Z-order (camadas) — ordem de criação + `BringToFront`/`SendToBack`

- A **ordem dos objetos na coleção da Tela = ordem de criação** via `AddObject` (confirmado empiricamente: 3 `DrawRect` criados em sequência enumeram nessa ordem).
- **`BringToFront()` e `SendToBack()` EXISTEM** em qualquer objeto de tela (DrawRect/DrawString/DrawPicture/CommandButton/…) e retornam `Err=0` em design-time e `/runscript` (confirmado por teste 2026-06-24). Ou seja, **dá para reordenar a camada por script** — não se depende só da ordem de criação. (Não há propriedade `ZOrder` legível por script — acesso direto dá erro.)
- 🔴 **Direção visual: objeto criado por `AddObject` entra ATRÁS dos já existentes** — uma caixa de fundo criada primeiro **cobre** os displays criados depois. Visto em duas montagens independentes por script (2026-06 e E3 x64 7.0.633, 08/10/2026 — ali um `hpCard` criado primeiro cobriu todo o conteúdo; vale também dentro da definição de XControl). Corrija de um dos dois jeitos:

```vb
' (A) BringToFront logo apos cada AddObject (o ultimo criado fica na frente), OU
' (B) reordenar explicitamente:
Screen.Item("FundoTanque").SendToBack
Screen.Item("DisplayNivel").BringToFront
```

- ✅ **Em gerador por script, ponha o `BringToFront` no PRÓPRIO helper de criação** (`Set o = tela.AddObject(...)`
  → `o.BringToFront`), para valer "o último criado fica na frente" sem depender de lembrar a regra. Sem isso,
  as linhas de fundo (`DrawRect`) criadas antes cobrem os textos, e contar os objetos por script não acusa nada: só a
  imagem do Viewer mostra (medido no 7.0.699).

> ⚠️ `DrawString` **não tem** `AutoSize` (confirmado: acesso dá erro) — para o texto acompanhar o objeto use **`StretchText`** (que existe). Não confundir com `CommandButton`, que tem `AutoSize`.

---

## The 11 native screen objects

```
Screen
  ├── DrawArc           Elliptical arc/chord/pie segment
  ├── DrawBezier        Bezier polygon
  ├── DrawCircle        Ellipse / circle
  ├── DrawConnector     Connecting line with connection points
  ├── DrawGroup         Group of objects with color override
  ├── DrawLine          Polygon / polyline
  ├── DrawPicture       Image with shadow/transparency/percent-fill
  ├── DrawRect          Rectangle
  ├── DrawScale         Numeric scale (gauges)
  ├── DrawString        Text / Display / SetPoint (data binding + Validate event)
  ├── DrawTank          Rounded rectangle (tank-shaped fill)
  ├── CommandButton     Native push button (Caption/Picture/Accelerator)
  ├── DynamicMove       Translation animation
  └── DynamicRotate     Rotation animation
```

All objects inherit standard layout properties (`X`, `Y`, `Width`, `Height`, `Visible`, `Enabled`, `Name`) and common events (`Click`, `DblClick`, `MouseDown`, `MouseUp`, `MouseMove`, `KeyDown`, `KeyUp`).

> ⚠️ **Catálogo de coclasses nativas — nomes que NÃO existem (confirmado via typelib):** os objetos de desenho nativos são exatamente **DrawRect, DrawCircle, DrawArc, DrawLine, DrawBezier, DrawString, DrawTank, DrawPicture, DrawConnectorPoint, DrawScale, CommandButton, DrawGroup, DynamicMove, DynamicRotate**. Nomes que a IA costuma inventar **não são coclasses nativas** — use o equivalente real:
> - **`DrawEllipse` / `DrawPie` / `DrawChord`** → use **`DrawCircle`** (é a elipse/círculo) e **`DrawArc`** (cujo `ArcStyle` cobre arc/chord/pie).
> - **`DrawPolygon`** → use **`DrawLine`** (polígono/polilinha com `Points` + `PolygonFill`) ou **`DrawBezier`**.
> - **`DrawText`** → use **`DrawString`**.
> - **`DrawPin` / `DrawBitmap`** → use **`DrawPicture`** (BMP/GIF/JPG/PNG/etc.).

### Propriedades comuns de SOMBRA (Shadow) e EFEITO 3D

A maioria dos objetos de forma — **DrawRect, DrawCircle, DrawArc, DrawLine, DrawBezier, DrawString, DrawTank, DrawGroup, DrawPicture, DynamicMove, DynamicRotate** — expõe um conjunto de sombra e de efeito 3D (confirmado via typelib):

| Propriedade | Tipo | O que é |
|-------------|------|---------|
| `Shadow` | bool | Liga/desliga a sombra do objeto |
| `ShadowX` / `ShadowY` | double | Deslocamento horizontal/vertical da sombra |
| `ShadowColor` | ECO_COLOR (BGR) | Cor da sombra (usada quando `Shadow=True`) |
| `Effect3D` (`Effect3DStyleConstants`) | enum | `0`=No3D / `1`=Raised / `2`=Sunken |
| `Effect3D_X` / `Effect3D_Y` | double | Deslocamento do efeito 3D |
| `Effect3DColorBase` | ECO_COLOR (BGR) | Cor da base do 3D (**default preto**) |
| `Effect3DColorTop` | ECO_COLOR (BGR) | Cor do topo do 3D (**default branco**) |

> ℹ️ As cores de sombra/3D são **ECO_COLOR (BGR)** como as demais cores dos objetos nativos — diferente do `CommandButton`, cujas `BackColor`/`ForeColor` são **OLE_COLOR (RGB)** (ver subseção `CommandButton`).

---

## `DrawArc` — elliptical arc

Properties: `ArcBeginAngle`, `ArcEndAngle`, `ArcStyle`.

`ArcBeginAngle` e `ArcEndAngle` são **graus inteiros 0–359** (confirmado via typelib). Defaults: **`ArcBeginAngle = 0`**, **`ArcEndAngle = 270`** (varredura de três quartos). `ArcStyle` define se o resultado é arco aberto, corda ou fatia de pizza — cobrindo o que outras APIs chamariam de `DrawPie`/`DrawChord`.

> 🔴 **Leitura dos ângulos por script: mudou no 7.0.702.** A leitura
> devolve **sempre 0 a 359**, inclusive depois de `FlipHorizontal`/`FlipVertical` e de atribuir valores fora da faixa.
> **Até o 7.0.701** atribuir 0 lia **360**, e cada flip somava ou tirava voltas (300/60 com `FlipVertical` lia −60/60;
> 10 trocas de flip em 30/200 liam −1410/−1600). O desenho sempre esteve certo.
> - Script que compara a leitura com `360` ou com valor negativo muda de comportamento no 7.0.702.
> - Código que roda nos dois lados: `((v Mod 360) + 360) Mod 360`.
> - Depois de um flip, ler o ângulo e gravar o mesmo valor de volta **conta como mudança** (atualiza associações,
>   dispara o evento de mudança e, no Studio, cria passo de desfazer).
> - ⚠️ O flip em execução **não** atualiza textos e setpoints **associados** a `ArcBeginAngle`/`ArcEndAngle`: eles
>   seguem com o valor de antes, embora a leitura por script já mude (medido no 7.0.697 e no 7.0.702).

### `ArcStyle` enum

| Value | Constant | Drawing |
|-------|----------|---------|
| `0` | `arc` | Open arc |
| `1` | `chord` | Chord (closes arc with a straight line) |
| `2` | `pie` | Pie slice (**default**) |

> 🔴 **`ArcStyle = 0` dentro de instância de XControl girada ou refletida, até o 7.0.674: use `FillStyle = 1` (Hollow) no arco.** Nesses builds, depois de carregada a Tela (reabrir no Studio ou abrir no Viewer), o arco aberto aparecia **fechado pela corda e pintado** com a cor de preenchimento: na carga, a matriz da instância (girada/refletida, ela ou um grupo que a contém) converte o arco numa polyline, e o desenho da polyline preenchia sempre que o pincel tinha preenchimento. Logo depois de girar/refletir, antes de recarregar, ele aparecia certo; instância só movida/redimensionada e `ArcStyle` 1/2 não eram afetados; o E3Web sempre desenhou só a linha. A partir do **7.0.675** o arco aberto fica aberto sem o contorno.

---

## `DrawBezier` and `DrawLine` — polygons

Both expose `PolygonFill` (Bezier has only this; Line also has `Points`).

### `PolygonFill` enum (fill mode)

| Value | Constant | Algorithm |
|-------|----------|-----------|
| `0` | `Alternate` | Even-odd rule |
| `1` | `Winding` | Non-zero winding rule |

### `DrawLine.Points` — `DrawLinePoints` collection (validado empírico 2026-06-26, Water 7.0.550)

`Count`, **`AddPoint X, Y`**, `DeletePoint`, `Item(Index)`. Each `DrawLinePoint` has `X`, `Y` (Himetric), `Delete()`.
- 🔴 **`AddPoint` EXIGE `X, Y` (2 args, SEM parênteses)** — anexa um ponto JÁ posicionado em (X,Y). `AddPoint` sem args → `0x1C2`; `AddPoint(x, y)` com parênteses → **erro de compilação VBScript** (Sub não parenteja múltiplos args).
- 🔴 **`Item` é 1-BASED:** `Item(0)` → `0x5` (inválido); válidos `Item(1)..Item(Count)`. Para varrer sem índice: `For Each pt In dl.Points`.
- Um DrawLine **nasce com `Count=2`** (pontos default em (0,0) e (1,1)) = 1 segmento. Posicione os 2 primeiros via `Item(1)`/`Item(2)`; do 3º em diante use `AddPoint X,Y`. N pontos = N−1 segmentos (múltiplas linhas num MESMO objeto).
- Cores (confirmado via painel de Propriedades do Studio, 2026-06-26): **`BorderColor`** = cor da **LINHA/contorno**, **`BorderWidth`** = espessura; **`ForegroundColor`** = cor do **PREENCHIMENTO** (fill, quando `FillStyle`=Solid/padrão) — o azul "default" do fill é `ForegroundColor=RGB(0,0,255)`; `BackgroundColor`+`BackgroundStyle` (0=Transp/1=Opaque) = fundo do fill para padrões hachurados. **`LineColor`/`LineWidth`/`FillColor` NÃO existem** (`0x1B6`). `FillStyle` 0-11 (0 Solid/1 Hollow=só linhas/2-7 hachuras/8 Gradient/9 SemiTransp/11 Background). `PolygonFill` 0=Alternate/1=Winding.
- Tudo **persiste** após `SaveAll`+reabrir. Re-obtenha o DrawLine via `Screen.Item("nome")` + gate `IsObject` (é folha → `VarType=8`, NÃO 9).

```vb
' polilinha de 4 segmentos (5 vértices) num unico DrawLine — TESTADO
Screen.AddObject "DrawLine", True, "Polilinha1"
Dim dl : Set dl = Screen.Item("Polilinha1")
dl.Points.Item(1).X = 0    : dl.Points.Item(1).Y = 2000   ' posiciona os 2 default (1-based)
dl.Points.Item(2).X = 2000 : dl.Points.Item(2).Y = 0
dl.Points.AddPoint 4000, 2000        ' anexa 3o vertice (X,Y, sem parenteses)
dl.Points.AddPoint 6000, 0           ' 4o
dl.Points.AddPoint 8000, 2000        ' 5o
dl.BorderColor = 255 : dl.BorderWidth = 30   ' vermelho, espessura (ECO_COLOR/BGR)
```

---

## `DrawConnector` — anchorable connecting lines

`Points` returns a `DrawConnectorPoints` collection. Each `DrawConnectorPoint` can **physically connect** to another screen object's slot.

```vb
Set conn = Screen.Item("Conector1")
Set pt = conn.Points.Item(1)                     ' base 1: Item(1)=Begin, Item(2)=End; Item(0) dá err 5
pt.ConnectTo Screen.Item("Tanque1"), "Saida"     ' connect to slot by name
' ...
pt.Disconnect
```

| `DrawConnectorPoint` method | Effect |
|----------------------------|--------|
| `ConnectTo(Object, SlotNameIndex)` | Connect to an object's slot (name or numeric index). Disconnects any prior connection. |
| `Disconnect([X], [Y])` → Boolean | Drop the connection. Os args `X`/`Y` são **opcionais** (posição final onde o ponto fica após soltar); retorna um **Boolean** indicando se permanece conectado (confirmado via typelib). |
| `Delete()` | Remove the point from the collection |

Read-only props: `IsConnected`, `Name`, `X`, `Y`.

Collection methods: `AddPoint`, `DeletePoint`, `Item(Index)`, `Count`.

> 🟢 **Espelhar ou girar um conector ligado (≥ `7.0.702`):** as pontas ligadas ficam nos pontos de conexão e o
> `IsConnected` corresponde à posição delas. Vale para `FlipHorizontal`, `FlipVertical`, `Width`/`Height` negativo, o
> Espelhar do Studio, e para o conector dentro de um grupo ou `DynamicRotate` que gira. Os pontos do meio seguem a
> operação.
> - **Conector com uma ponta ligada só:** no Flip, a ponta solta não é espelhada em volta da ligada; vai para o mesmo
>   `X` (FlipH) ou `Y` (FlipV) dela. Com os dois Flips o conector fica com comprimento zero e some da Tela, e nenhum
>   Flip o traz de volta. É assim por design. Para inverter o lado, use `Width` ou `Height` negativo, que mantém o
>   tamanho, ou ligue as duas pontas.
> - **`DynamicRotate` com o conector dentro e o objeto ligado fora:** a ponta ligada fica parada no objeto enquanto os
>   pontos do meio giram.
> - Conector sem nenhuma ponta ligada espelha inteiro, em qualquer build.
> - 🕰️ **Até o 7.0.701**, mova o conector ou os objetos ligados depois de espelhar, para as pontas voltarem aos objetos;
>   não confie no `IsConnected` nesse intervalo.
> - Não dá para ligar conector a `DrawString`, `DrawPicture` nem `DrawScale`: não têm pontos (`Slots.Count = 0`) e o
>   `ConnectTo` dá err 5.

> 🟢 **Descobrir os slots de um objeto — `Obj.Slots` (somente leitura, ≥ `7.0.623`).**
> Em versão liberada a partir do **7.0.623**; ✅ testado e validado no Power x64 **7.0.640**. A coleção entrou no 7.0.605, mas entre o 605 e o 622
> `AlarmFilter`, `LinePrinter` e `AppXQuery` davam **430** no `Count` — o contrato "sem pontos = 0" só vale
> do **7.0.623** em diante. Em builds anteriores não há como enumerar slots por script (fixe o nome no código).
>
> Fecha uma assimetria da API já publicada: o `ConnectTo` sempre aceitou **nome ou índice** de slot, mas nada
> dizia quais existem nem onde estão. A propriedade mora em `IExtControl` (DISPID `0x1016`),
> logo **todo objeto de tela** ganha a coleção — primitivos de desenho, figuras (metarquivos), controles e
> **instâncias** de XControl.
>
> | Membro | O que faz |
> |---|---|
> | `Obj.Slots` | a coleção de pontos que o objeto oferece (somente leitura) |
> | `Count` | quantos são. **Objeto sem pontos devolve `0`, e não erro** (`CommandButton`, `E3Browser` → 0) |
> | `Item(NomeOuÍndice)` | um ponto, por nome ou por **índice base 1** |
> | `_NewEnum` | `For Each` |
> | `Slot.Name` | o nome do ponto |
> | `Slot.X` / `Slot.Y` | a posição, no mesmo espaço de `Obj.X`/`Obj.Y` (Himetric, relativo à Tela) |
>
> ```vb
> Set obj = Screen.Item("Retangulo1")
> For Each s In obj.Slots
>   msg = msg & s.Name & " (" & s.X & ", " & s.Y & ")" & vbCrLf
> Next
> Set centro = obj.Slots.Item("Center")   ' ou por índice base 1 — neste exemplo, Item(9)
> pt.ConnectTo obj, centro.Name           ' em vez de fixar "Center" no código
> ```
>
> 🔴 **Medido no 7.0.640:**
> - **Base do índice:** `Obj.Slots` é base **1**, mas `ConnectTo(obj, índice)` é base **0** (problema conhecido, ainda sem correção)
>   — `ConnectTo(obj, 1)` cai em outro ponto. **Cole pelo NOME** (`centro.Name`), nunca pelo índice.
> - **Recusas:** `Item("")`, `Item(0)`, `Item(Count+1)` e nome inexistente → **err 5**. A busca por nome não
>   distingue maiúsculas (`Item("cEnTeR")` = `Item("Center")`).
> - **A Tela não oferece pontos:** `Tela.Slots.Count = 0` e `ConnectTo(Tela, 1)` é recusado.
> - **Não anunciam a coleção** (não aparece no AppBrowser): ActiveX, `CommandButton` nativo, Tela, controles
>   dummy e os não-visuais. Mesmo assim `Count` responde `0` sem erro.
> - **Instantâneo:** guardar `obj.Slots` (ou um item) e apagar o objeto não dá erro — a coleção segue
>   devolvendo o estado anterior, enquanto o próprio objeto já devolve 438. Releia depois de apagar/recriar.
> - **Power:** nas classes do `PowerControls.lib` os pontos chamam `Terminal1..N`, e `Obj.Slots.Count` da
>   instância é igual a `def.Slots.Count` da definição (24/24 classes).
>
> **Criar / renomear / remover** slots existe só na **definição** de XControl (`def.Slots`,
> ≥ `7.0.614`) — ver [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md). O `Obj.Slots` deste callout
> é a contraparte somente leitura, em qualquer objeto de tela.

---

## `DrawGroup` — group with color override

Used for treating multiple objects as one + applying a uniform color.

| Property | Meaning |
|----------|---------|
| `EnableOverrideLineColor` | True: line color of children replaced by `OverrideLineColor` |
| `OverrideLineColor` | The override color (decimal/BGR) |
| `OverrideFillColor` | Fill color override |
| `OverrideFillMode` | How the override interacts with original fill |

---

## `DrawPicture` — image + effects

Loads `.bmp`, `.gif`, `.jpg`, `.cur`, `.ico`, `.emf`, `.wmf`, `.png`, `.tif`. Supports percent-fill (great for animated levels), color override, shadow, and transparency.

### Method
- `ScaleImage(PercX, PercY, AnchorType)` — redimensiona a imagem **proporcionalmente ao tamanho original** (PercX/PercY em %). `AnchorType` usa o enum `PicturePositionConstants` (mesmos valores de `PicturePosition` da Tela — Center/Tile/Stretch/cantos) para definir a âncora do redimensionamento. Confirmado via typelib.

### Property categories

| Group | Properties |
|-------|------------|
| Source | `Filename`, `Convert` |

> **`Convert`** (modo de conversão da imagem): **`0`** = conversão **visível** (default) / **`1`** = conversão **não visível** (confirmado via typelib).
| Background | `BackgroundColor`, `BackgroundStyle` (0/1) |
| Percent fill | `HorizontalPercentFill` (0–100), `VerticalPercentFill` (0–100), `HorizontalFillStyle`, `VerticalFillStyle` |
| Override colors | `EnableOverrideLineColor`, `OverrideLineColor`, `OverrideFillColor`, `OverrideFillMode` |
| Mirror lockout | `IgnoreFlipHorizontal`, `IgnoreFlipVertical` |
| Shadow | `Shadow`, `ShadowColor`, `ShadowX`, `ShadowY` |
| Transparency | `TransparentColor`, `TransparentMode`, `TransparentPercent` |

### `DrawPicture.BackgroundStyle`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `Transparent` | No background drawn |
| `1` | `Opaque` | Background drawn (**default**) |

### Enums comuns a vários controles (via typelib)

Válidos em DrawRect/Circle/Arc/Line/Bezier/String/Tank/Group/Picture conforme o controle:

| Enum | Valores |
|------|---------|
| `Effect3D` (`Effect3DStyleConstants`) | `No3D`=0 / `Raised`=1 / `Sunken`=2 (+ `Effect3D_X/Y`, `Effect3DColorBase/Top`) |
| `HorizontalFillStyle` (`HorizontalFillPercentStyle`) | `FillLeftToRight`=0 / `FillRightToLeft`=1 / `FillCenterToEdgesH`=2 |
| `VerticalFillStyle` (`VerticalFillPercentStyle`) | `FillBottomToTop`=0 / `FillTopToBottom`=1 / `FillCenterToEdgesV`=2 |
| `TransparentMode` (`EnumTransparentMode`, DrawPicture) | `Disabled`=0 / `ByColor`=1 / `ByPercent`=2 |
| `OverrideFillMode` (`EnumFillOverrideMode`, Group/Picture) | `NoOverride`=0 / `Wireframe`=1 / `SolidFill`=2 / `ByBrightness`=3 |

**Common pattern: animated tank fill**

```vb
' Bound to a tag's value (0..100):
Sub Tela_OnPreShow(arg)
    Screen.Item("FiguraTanque").VerticalPercentFill = _
        Application.GetObject("Dados.Nivel1.Value").Value
End Sub
```

> 💡 **DICA DE VISUAL DESIGN — barra de nível DENTRO do tanque (validado empiricamente 2026-06-09):**
>
> Ao usar `VerticalPercentFill` num DrawRect que representa "líquido dentro de um tanque", posicione a barra como **uma faixa estreita INSIDE da figura cilíndrica do tanque**, não cobrindo o tanque inteiro. Visual SCADA típico:
>
> ```
>  ___________
> | TANQUE    |    ← desenho do cilindro (DrawTank ou DrawPicture)
> |  ┃        |    ← RetNivel estreito posicionado DENTRO,
> |  ┃        |       lado esquerdo, com VerticalPercentFill
> |  ┃        |    ← BackgroundColor = cor "vazia" (cinza/teal)
> |  ┃        |       ForegroundColor = cor do "líquido" (azul)
> |  ▓ ◄──────|━━━━ porção preenchida sobe conforme % aumenta
> |  ▓        |
>  ‾‾‾‾‾‾‾‾‾‾‾
> ```
>
> **Pattern de coordenadas (Himetric):**
> - Tanque (DrawTank/DrawPicture) ocupa o "quadrado todo": X=tankX, Y=tankY, W=5500, H=12500
> - Barra interna: **`X = tankX + ~3000`** (entra ~3cm pra direita), **`Y = tankY + ~5000`** (entra ~5cm pra baixo), **`Width ≈ 1400`** (estreita, ~1.4cm), **`Height ≈ 6800`** (~metade da altura)
> - Resultado: barra dentro do cilindro, na parte central-inferior, simulando coluna de líquido
>
> **Anti-pattern (visual ruim):** RetNivel cobrindo o tanque inteiro — esconde o desenho cilíndrico e fica "quadrado".

---

## `DrawScale` — numeric scale (gauges)

Renders a tick-marked scale, usually paired with a `DynamicMove` or `DynamicRotate` indicator.

| Property | Default | Meaning |
|----------|---------|---------|
| `MinimumValue` | `0` | Scale start |
| `MaximumValue` | `100` | Scale end |
| `Ticks` | — | Number of major divisions |
| `MinorTicks` | `3` | Subdivisions per major tick |
| `TicksPercentSize` / `MinorTicksPercentSize` | `20` / `10` | Tick mark sizes (% — `TicksPercentSize` default **20**, não vazio) |
| `BackgroundColor` / `ForegroundColor` (blue) | | |
| `BorderColor` / `BorderStyle` (0..5) / `BorderWidth` (0) | | |
| `LineColor` (black) | | Tick mark color |
| `TextColor` (black) / `TextFont` | | Number label appearance |
| `Format` | — | Number format (e.g., `"0.00"`, `"0"`, `"#,##0"`) |
| `ShowText` | True | Show the number labels |
| `StretchText` | False | Resize text with the scale |
| `TextAlignment` (enum) | `0` (Left) | |
| `ScaleAlignment` (enum) | `0` (RightSide) | Which side ticks face |

### `DrawScale.BorderStyle`

> 🔴 **Vale para todos os objetos de desenho (DrawString, DrawRect…): `0` DESENHA a borda; sem borda é `5`.**
> Medido no Power x86 7.0.699: DrawStrings com `BorderStyle = 0` e sem fundo apareceram com moldura no Viewer;
> com `5`, sem. O `XPowerDisplay` (padrão `BorderStyle` 0) também mostra a borda.

| Value | Style |
|-------|-------|
| `0` | Normal (solid grid) |
| `1` | Dash |
| `2` | Dot |
| `3` | DashDot |
| `4` | DashDotDot |
| `5` | Null — no border (**default**) |

### `DrawScale.TextAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `LeftAlignment` | Left (**default**) |
| `1` | `CenterAlignment` | Center |
| `2` | `RightAlignment` | Right |

### `DrawScale.ScaleAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `RightSide` | Ticks on the right (**default**) |
| `1` | `LeftSide` | Ticks on the left |

---

## `DrawString` — Text / Display / SetPoint

> Para **botões clicáveis** numa Tela, há **2 opções legítimas** — escolha conforme o que o usuário pediu ou o contexto (tutorial específico, padrão visual desejado):
> - **`CommandButton`** — botão Windows nativo. **Use quando o usuário pedir "CommandButton" ou "botão" sem outra qualificação.** É uma **coclass NATIVA do Panel** (confirmado via typelib) — ver subseção [`CommandButton`](#commandbutton--botão-nativo) logo abaixo. ⚠️ **Há DUAS classes de mesmo nome curto:** `Panel.CommandButton` (nativo, esta skill) e `MSForms.CommandButton` (ActiveX, [`elipse-msforms`](../elipse-msforms/SKILL.md)). O título do painel de Propriedades mostra qual — `(Panel.CommandButton)` vs `(MSForms.CommandButton)`; os enums do nativo têm prefixo `e3c…`, os do MS Forms `fm…`. Sem qualificação, use o nativo do Panel.
> - **`DrawString`** (nativo Elipse) — caixa de texto com `Click` + Background. **Use quando o usuário pedir "Texto" ou seguir tutoriais oficiais Elipse** (mini-tutorial, advanced, developer) que mencionam "Selecione o Texto 'Entrar'...".

### 🔘 DrawString vs CommandButton — comparação neutra

| Critério | `DrawString` (native) | `CommandButton` (native) |
|----------|----------------------|---------------------------|
| Origem | Nativo Elipse | Nativo Elipse (coclass `CommandButton` do Panel — confirmado via typelib) |
| Skill autoridade | `elipse-screen-objects` (esta) | `elipse-screen-objects` (esta — subseção abaixo) |
| Aparência | Caixa configurável (Background/Border/Texto) | Botão Windows nativo (visual 3D padrão) |
| Aceita Click event | ✅ Sim | ✅ Sim |
| Background colorido + texto centralizado | ✅ Sim (`BackgroundStyle=1`, `BackgroundColor`, `TextAlignment`, `VertTextAlignment`) | ✅ Sim (`BackStyle`, `Caption`, `Font`) |
| Acelerador de teclado (Alt+X) | ❌ não tem `Accelerator` | ✅ Tem `Accelerator` |
| Picture (ícone no botão) | ✅ Em modo Display indireto | ✅ Tem `Picture` + `PicturePosition` |
| Tab order / Focus | Limitado | Completo (`TakeFocusOnClick`) |
| Tutoriais do produto usam | ✅ Sim ("Selecione o Texto 'Entrar'…") | Não é o padrão dos tutoriais |

### 🎯 Qual gerar quando

| O usuário pediu... | Gere... |
|--------------------|---------|
| "um botão", "Botão Entrar", "CommandButton" | **CommandButton** — termo literal (sem qualificação → `Panel.CommandButton` nativo desta skill; o `MSForms.CommandButton` é a outra classe, em [`elipse-msforms`](../elipse-msforms/SKILL.md)) |
| "um Texto", "DrawString", "siga o tutorial X que pede Texto" | **DrawString** com Click |
| "um botão estilo SCADA com fundo verde", "botão que pareça parte do sinótico" | Qualquer um — **pergunte** se houver dúvida; ambos suportam customização visual |
| Cliente já tem padrão visual de Tela usando um deles | Mantenha o padrão existente |

**Não imponha DrawString sobre CommandButton** quando o usuário pediu "botão" — respeite o termo. Se houver ambiguidade real (ex: "preciso de um botão na tela"), pergunte ao usuário ou escolha CommandButton (termo literal).

### Template — botão "Entrar" via DrawString

```vb
' Via CSV (header 99-col) ou AddObject + propriedades:
Name              = "BtnEntrar"
ObjectType        = "DrawString"
Value             = "Entrar"                ' texto exibido
FillStyle         = 11                      ' ⚠ OBRIGATÓRIO p/ fundo aparecer (Background)
BackgroundStyle   = 1                       ' opaco (mostra cor de fundo)
BackgroundColor   = 32768                   ' verde
TextColor         = 16777215                ' branco (cor do texto; NAO ForegroundColor)
TextAlignment     = 1                       ' ⚠ centralizado = 1 (NÃO 2!). ShowFontAlignment: Left=0/Center=1/Right=2
VertTextAlignment = 1                       ' centralizado vertical. VerticalAlignment: Top=0/Mid=1/Bottom=2
BorderStyle       = 5                       ' sem borda (5 = Null; 0 = linha SOLIDA)
TextFont.Bold     = True                    ' fonte = objeto TextFont (NAO Font; Font nao existe no DrawString)
' Evento Click → Pick "Abrir Tela" ou script Application.GetFrame("_top").OpenScreen "...", 0
```

### 🔴 Gotcha #0 (FUNDAMENTAL) — DrawString usa `Value` + `TextColor`, NÃO `Caption`/`ForegroundColor`

Não confunda com os nomes de propriedades do MS Forms / VB6. Os nomes REAIS do DrawString no Elipse Power/E3:

| O que você quer | Propriedade correta no DrawString | Propriedade ERRADA (não funciona) |
|------------------|-----------------------------------|------------------------------------|
| **Texto exibido** | `Value` | ❌ `Caption` (não existe ou ignorado) |
| **Cor do texto** | `TextColor` | ❌ `ForegroundColor`, ❌ `Font.Color` |
| **Fonte (tipo/tamanho)** | `TextFont` — é o **objeto Font** (`IFontDisp`): `TextFont.Name`/`.Size`/`.Bold`/`.Italic`/`.Underline` | ❌ `Font` (**NÃO existe** no DrawString → `800A01B6`), ❌ `Font.Color` |
| **Cor do fundo** | `BackColor` + `BackgroundStyle = 1` | (varia — ver Gotcha #1 abaixo p/ casos com BackgroundColor) |

> ✅ **Confirmado em RUNTIME (2026-06-25, evento Click no Viewer):** `s.TextFont.Name`/`.Size`/`.Bold` **aplica** (write-through DIRETO, sem set-back — o texto renderizou em Verdana/bold); `s.Font` → **`800A01B6`** *"Object doesn't support this property or method"*. Ou seja, `TextFont` **não é** uma string de display — é o **objeto `IFontDisp`** (bate com a typelib `IDrawString`: só `TextFont`, sem `Font`).

**Texto ESTÁTICO:**
```vb
Set lbl = tela.AddObject("DrawString", True, "LblTitulo")
lbl.Value     = "SISTEMA DE MONITORACAO"
lbl.TextColor = 16777215   ' branco
lbl.TextFont.Name = "Arial" : lbl.TextFont.Size = 18 : lbl.TextFont.Bold = True   ' fonte via objeto TextFont (NAO Font); write-through direto OK
lbl.BackColor = 8421376    ' background pra matching Tela
lbl.BackgroundStyle = 1
```

**Texto DINÂMICO (link a tag):**
```vb
Set disp = tela.AddObject("DrawString", True, "DispTemperatura")
disp.Format    = "0.0 'C'"
disp.TextColor = 16776960
' link p/ Value vir de uma Tag em runtime:
disp.Links.CreateLink "Value", "Dados.Temperatura.Value", 0
```

> 🎯 **Multistate → TEXTO (mostrar "Ligado/Parado" em vez do número) por script:** o `CreateLink "Value"` aceita **EXPRESSÃO**, não só tag — use `IIf`/`Choose` p/ mapear o valor em texto (validado 7.0.551):
> ```vb
> ' robusto (default no else; aguenta valor fora-de-faixa / sem comunicação):
> ds.Links.CreateLink "Value", "IIf(Driver1.Pontos.LC_STATUS.Value=1, ""Lingotando"", ""Parado"")"
> ' ternário aninhado p/ 3+ estados:
> ds.Links.CreateLink "Value", "IIf(t.Value=2,""Vazando"",IIf(t.Value=1,""Ligado"",""Desligado""))"
> ```
> - **`IIf` é preferível a `Choose`** p/ estado: `Choose(v+1,…)` retorna **vazio** se `v` está fora de faixa (tag com lixo/sem comunicação → campo em branco); `IIf` cai no default.
> - ✅ **`IIf` em `CreateLink "Value"` condiciona corretamente** — re-validado por probe no **7.0.562** (em `Value` e `Width`; formas `=N`/booleano-puro/`<`; com e sem prefixo `:`; rastreia os dois estados da condição). Para **2 valores fixos** (cor/texto), **Conexão Digital** (`BindType=3`) é uma alternativa igualmente boa — questão de estilo, não de contornar bug.
> - **`CreateLink "Value"` numa prop que JÁ tem link → SUBSTITUI** (`Links.Count` continua 1). Não existe **`Links.RemoveAll`** (438) — o próprio CreateLink re-liga. Útil p/ **religar um display existente** in-place (trocar "número" por "texto") sem recriar o objeto.
> - **Objeto de tela NÃO tem `.Delete()`** (438) — p/ remover/neutralizar por script use **`.Visible = False`** (Err=0).

> 💡 **Por que isso é a Gotcha #0 (a mais fundamental):** se você setar `obj.Caption = "X"`, o código não dá erro (Caption não existe, mas `On Error Resume Next` engole), e na tela **NADA aparece** porque `Value` ficou vazio. Esse é o sintoma "DrawString invisível em runtime mesmo com Caption setado". 3 horas perdidas até descobrir empiricamente. **Sempre use `Value`**.

#### 🆕 Variante 2026-06-09 — **Mesma regra vale para LINKS / TABLEBIND / ASSOCIAÇÕES**

**Empírico validado por usuário:** dentro de um XControl, o DrawString interno tinha **TableBind apontando para `ForegroundColor`** baseado no valor da XProperty `Nivel`. Resultado em runtime: **texto permanecia branco/default — cores da tabela completamente ignoradas**. Trocando o **alvo do binding** para `TextColor`, as cores passaram a aplicar instantaneamente (verde/amarelo/vermelho/etc).

**Regra:** quando você está configurando uma **Associação** (Simples, Tabela, MultiSource, etc.) **cujo alvo é "a cor do texto"** — seja via:
- `obj.Links.CreateLink "TextColor", "Tag.Value", N` (script)
- GUI: Propriedades → Associações → linha **`TextColor`** → Nova Associação por Tabela / Simples / etc.

**...use `TextColor` como alvo, NÃO `ForegroundColor`.** Vale para:

| Contexto | Alvo correto | Alvo errado (cor não muda) |
|----------|--------------|-----------------------------|
| Cor estática (script ou painel) | `TextColor = X` | `ForegroundColor = X` (controla preench/borda) |
| Link simples (script) | `obj.Links.CreateLink "TextColor", ...` | `"ForegroundColor"` |
| TableBind (GUI ou script) | linha **TextColor** | linha **ForegroundColor** |
| MultiSourceBind | linha **TextColor** | linha **ForegroundColor** |
| **Dentro de XControl** (DrawString filho) | mesma regra: bind para **TextColor** | bind para **ForegroundColor** ignorado |

**Sintoma esperado quando você erra o alvo:** valor da tag muda, mas o texto continua na cor default (branco/preto). Sem mensagem de erro. Só inspecionando o painel de Associações e trocando para `TextColor` corrige.

---

### 🚨 Gotcha #1 — `BackgroundColor` invisível sem `FillStyle = 11`

**Sintoma:** botão "Entrar" gerado com `BackgroundStyle = 1` + `BackgroundColor = verde` + texto branco apareceu **completamente branco** na Tela — botão "invisível".

**Causa:** apesar do nome sugestivo, `BackgroundStyle = 1` **sozinho NÃO pinta o fundo**. Para a `BackgroundColor` ter qualquer efeito visível no `DrawString`, é preciso setar também:

```vb
FillStyle = 11   ' Background — pinta a área com BackgroundColor
```

Sem isso, o fundo fica **transparente**, e o texto branco (`ForegroundColor = 16777215`) cai sobre o fundo branco padrão da Tela → o botão some.

| Propriedade | Sozinha basta? | Combinação que funciona |
|-------------|----------------|-------------------------|
| `BackgroundStyle = 1` | ❌ não | precisa de `FillStyle = 11` junto |
| `FillStyle = 11` | ✅ sim (com `BackgroundColor` setada) | é o gatilho real do preenchimento |
| `BackgroundColor = X` (sem `FillStyle`) | ❌ não | tinta só "guardada", não aplicada |

**Regra prática:** ao gerar DrawString como botão/área colorida, **sempre** inclua `FillStyle = 11` no template.

#### 🆕 Variante 2026-06-08 — **Mesma regra para `Screen` (Tela)**

Confirmado empiricamente em produção (template de tela): **`Tela.BackColor` é IGNORADO** (`BackColor` é prop de MS Forms controls — não existe em `Screen`). Para colorir o fundo da Tela:

```vb
' ❌ ERRADO — Tela aparece preta no Viewer:
tela.BackColor = 8421376
tela.FillStyle = 0    ' Hollow → transparente → mostra preto do frame por baixo

' ✅ CORRETO:
tela.BackgroundColor = 8421376
tela.FillStyle       = 11    ' bkBackground (é o default — pode até omitir)
```

Mnemônico geral (Tela + DrawString):  
**`BackgroundColor` + `FillStyle = 11`** ← este é o pattern canônico.

### 🚨 Gotcha #1-inverso — `FillStyle = 11` é uma CAIXA OPACA que ESCONDE o que está atrás

O outro lado da Gotcha #1: um `DrawString` com `FillStyle = 11` pinta um retângulo opaco (cor = `BackgroundColor`) que **cobre qualquer objeto desenhado atrás dele**, mesmo que esteja na frente no z-order. Sintoma real (2026-06-30): um `DrawString` de rótulo (full-width, `FillStyle=11`, `BackgroundColor` branca) por cima de uma barra de progresso → a barra (track+fill) ficava **invisível** sob a caixa branca.

🔴 **`BackgroundStyle = 0` sozinho NÃO remove o preenchimento de `FillStyle = 11`** — quem pinta é o `FillStyle`. Para **sobrepor um rótulo transparente** sobre um gráfico/barra/imagem (só o texto, sem caixa), use **`FillStyle = 1` (Hollow)** — é o que os rótulos de cabeçalho do sinótico usam. Resumo:

| Quero… | FillStyle | Efeito |
|--------|-----------|--------|
| Caixa colorida opaca (botão/área) | `11` | pinta `BackgroundColor`, **esconde o que está atrás** |
| Rótulo transparente sobre gráfico | `1` (Hollow) | só texto + borda; deixa ver o que está atrás |

### 🆕 Padrão — Barra de progresso / nível por script (track + fill vinculado)

Barra horizontal que enche proporcional a uma tag (0–100%), tudo por script (validado, 7.0.551):

```vb
' trilho (fundo da barra) — DrawRect SÓLIDO
Set tr = scr.AddObject("DrawRect", True, "prog_track")
tr.X=2000 : tr.Y=4780 : tr.Width=52000 : tr.Height=380
tr.FillStyle=0 : tr.ForegroundColor=RGB(225,225,225)        ' FillStyle=0 = Solid

' preenchimento — DrawRect sólido c/ Width VINCULADA à tag
Set fl = scr.AddObject("DrawRect", True, "prog_fill")
fl.X=2000 : fl.Y=4780 : fl.Height=380
fl.FillStyle=0 : fl.ForegroundColor=RGB(90,140,180)
fl.Links.CreateLink "Width", "Driver1.Pontos.PROGRESSO.Value / 100 * 52000"  ' 0..100 -> 0..52000 himetric

' opcional: rótulo % por cima, TRANSPARENTE (FillStyle=1), BringToFront por último
' z-order: tr.BringToFront : fl.BringToFront : lblPct.BringToFront
```

O **link em `Width`** (expressão `tag/fullscale*larguraTrilho`) atualiza em runtime — a barra enche sozinha. Mesma ideia serve p/ barra de nível vertical (vincular `Height` + ajustar `Y`, ou usar `DrawPicture.VerticalPercentFill`). ⚠️ Se o rótulo de % por cima estiver com `FillStyle=11` ele esconde a barra → use `FillStyle=1` (ver Gotcha #1-inverso).

#### Variante — barra CONDICIONAL ("aparece quando o equipamento está ligado")

Para uma barra por equipamento/etapa que **só aparece quando ligado** e enche conforme o progresso DAQUELA etapa (validado com 3 barras, uma por etapa):

```vb
' fill (e track) ficam VISÍVEIS só quando o status do equipamento = ligado
fl.Links.CreateLink "Visible", "Driver1.Pontos.FEA_ARCO_LIGADO.Value"   ' tag bool 0/1 -> some/aparece
tr.Links.CreateLink "Visible", "Driver1.Pontos.FEA_ARCO_LIGADO.Value"
' Width = progresso DA FASE, aritmético puro (ex.: fusão = 0..50% do progresso global)
fl.Links.CreateLink "Width", "Driver1.Pontos.SIM_PROGRESSO.Value / 50 * 5000"
```

Como o `Visible` (link booleano direto do tag de status) esconde a barra fora da fase, o `Width` pode até sair de `[0,larguraTrilho]` quando invisível — não importa (não renderiza).

🔵 **`IIf` em Link CONDICIONA corretamente — validado no 7.0.562.** Testado em runtime: em `Value` **e** em `Width`, com `=N` / booleano-puro (`IIf(tag.Value,…)`) / `<` colado / `<` com espaço, **com e sem** o prefixo `:` (`IIf(:tag…)`), em tag de servidor e em objeto de Tela, nos dois estados da condição → **todos devolveram o ramo certo**. Inclusive `IIf(Num.Value<50, a, b)` num `Width` condicionou certo (Num=90 → ramo falso).
> 💡 Para **condicionar geometria** de barra (aparecer/encher), o padrão **`Visible` ← tag bool + `Width` ← aritmética pura** é mais legível que enfiar um `IIf` — use por estilo. Para **2 valores fixos** (cor/texto), **Conexão Digital** (`BindType=3`, `OnValue`/`OffValue`) é igualmente boa.

🔴 **Expressão com variável DESCONECTADA em execução (a partir do 7.0.669).** Ao desativar o projeto de uma variável com a aplicação rodando, a expressão do link é **reavaliada** com a variável valendo `Null` (qualidade 0) — o mesmo resultado de iniciar o Domínio com o projeto já desativado: `IsNull(...)` = `True`, `TypeName(...)` = `"Null"`, e igual para `IsEmpty`/`IsNumeric`/`IsDate`/`IsArray`/`IsObject`/`VarType`. O `IIf` só exige a condição e o **ramo escolhido**: `IIf` só de constantes (`IIf(1 > 0, 2*3, 4)` = 6) e `C + IIf(True, 1, 2)` valem certo com o link ativo. Se a expressão inteira depende da variável desconectada (ex.: `Dados2.A.Value + IIf(True, 1, 2)` com o projeto de `A` fora), quem mostra o valor **mantém o último com qualidade 20** (mesma regra do link que perde a fonte). **Até o 7.0.668** esses classificadores ficavam no **valor anterior** ao desativar em execução, diferente de iniciar desconectado: nesses builds, não conte com `IsNull` para detectar a desconexão em execução.

#### Ajustar/encurtar uma `DrawLine` (ex.: curva/veio) por script — reescalar os `Points`

`DrawLine.Points` é editável ponto-a-ponto (`Points.Item(i).X`/`.Y`, 1-based). Para encurtar/comprimir uma curva sem recriá-la, reescale os Y a partir de um ponto-âncora:

```vb
Set ln = scr.Item("up_strand")
Dim baseY : baseY = ln.Points.Item(1).Y         ' âncora = 1º ponto (topo)
For i = 1 To ln.Points.Count
    ln.Points.Item(i).Y = baseY + Int((ln.Points.Item(i).Y - baseY) * 0.64)   ' comprime 64%
Next
' reposicione DrawCircles/dots ao longo da curva com a MESMA fórmula (mudar o .Y de cada)
```

`Width`/`Height`/bounding-box do DrawLine recomputam sozinhos após mexer nos Points.

### 🔤 Gotcha #1a — TEXTO FIXO no `Format` vai entre ASPAS DUPLAS

Medido no Power x86 7.0.699 (DrawString com `Value` numérico): `Format = "IEDs: 0"` e `Format = "0 IEDs"` dão
**`0x5` (Invalid procedure call)** e o `Format` fica como estava; com o texto entre aspas duplas funciona —
`"IEDs: "0` e `0" IEDs"` (em VBScript: `o.Format = """IEDs: ""0"` e `o.Format = "0"" IEDs"""`). `0/7` passa
sem aspas.

### 🕐 Gotcha #1b — Format de DATA/HORA: `MM` = mês, `mm` = minuto, `HH` = 24 h (sem contexto)

**Regra (o mesmo formatador do `Format` do DrawString, das colunas
do E3Alarm e do E3Browser):** cada letra tem **um** significado, **não há leitura por contexto**:

| Token | Significa | Armadilha |
|---|---|---|
| `yyyy` / `yy` | ano | |
| **`MM`** | **mês** (`MMM`/`MMMM` = nome abreviado/completo) | |
| `dd` | dia | |
| **`HH`** | **hora 0–23** | |
| `hh` | hora **1–12** | sem AM/PM, 16:33 aparece como **04:33** |
| **`mm`** | **minuto — sempre**, mesmo entre `dd` e `yyyy` | `dd/mm/yyyy` mostra o **minuto** no lugar do mês |
| `ss` | segundo | |
| `nn` | **não existe** (é do VB6/Excel) | sai o literal `nn` |

**Medido no E3 x64 7.0.699** (DrawString, valor fixo 15/12/2026 04:33:07, captura do Viewer):

| `Format` | Viewer mostrou |
|---|---|
| `dd/mm/yyyy hh:mm:ss` | **15/33/2026** 04:33:07 ❌ |
| `dd/mm/yyyy` | **15/33/2026** ❌ |
| `mm/dd/yyyy` | **33**/15/2026 ❌ |
| `dd/MM/yyyy HH:mm:ss` | 15/12/2026 04:33:07 ✅ |
| `hh:mm:ss` | 04:33:07 (12 h) |

```vb
' Relogio / data-hora — o padrao correto:
Set rel = tela.AddObject("DrawString", True, "Relogio")
rel.Format = "dd/MM/yyyy HH:mm:ss"    ' MM mes, mm minuto, HH 24 h
rel.Links.CreateLink "Value", "Sistema.Relogio.Value", 0
'   "HH:mm:ss"  -> 16:33:07
'   "dd/MM/yy"  -> 15/12/26
'   "0.00"      -> 1234.56 (numero)
```

> 🔴 **`mm` não é contextual.** Edições anteriores desta skill recomendavam `dd/mm/yyyy hh:mm:ss`: revise os scripts
> escritos com ela e troque por `dd/MM/yyyy HH:mm:ss`. `hh:nn:ss` também não serve: mostra `10:nn:15`.

### 🔢 Gotcha #1c — Format de número REAL: arredondamento e faixa de versão

O valor exibido é o real arredondado para o formato, igual em x64 e x86 e com a mesma regra do `Format` do VB
(`8.235` com `0.00` = `8.24`; `-8.235` = `-8.24`). Vale para o `Format` do DrawString (valor por link ou por script) e para o
`E3Format`, no Viewer e no E3Run. Num `Double`, os **15 primeiros dígitos** significativos são garantidos; o 16º ainda pode
diferir do valor exato.

⚠️ **Até o 7.0.701** havia três diferenças:

| Onde | Valor | Formato | Mostrava | Certo |
|---|---|---|---|---|
| x64, `Single` logo abaixo de uma potência de 10 | `0.99999994` | `0.00` | `0.10` | `1.00` |
| x64, inteiro grande num real (7º dígito do `Single`, 16º do `Double`) | `8388609` | `0` | `8388610` | `8388609` |
| x86, valor terminado em 5 | `8.235` | `0.00` | `8.23` | `8.24` |

Nesses builds, em script, use `E3Format(CDbl(v), "0.00")` quando `v` for `Single`: evita o valor 10 vezes menor. Um
fator de potência ou percentual `Single` perto de 1, 10 ou 100 é o caso típico. O E3Run x64 é afetado mesmo com o Viewer x86.

---

### 🚨 Gotcha #2 — `ForegroundColor` exige combo de propriedades

Quando usar `ForegroundColor` (cor primária / gradiente / cor do texto em DrawString), pareie **sempre** com:

```vb
FillStyle    = 0    ' Solid — usa ForegroundColor como cor de preenchimento sólido
GradientStyle = 8   ' DiagDownRight — neutraliza efeito de gradiente caso FillStyle vire 8
BorderStyle  = 5    ' sem borda (5 = Null) — 0 DESENHA moldura solida
```

**Por que:** sem esse combo, o motor de render mistura `ForegroundColor` × `BackgroundColor` segundo o `FillStyle` ativo (gradiente, hachura, etc.) e o resultado visual não é o esperado.

**Padrão "cor sólida única":**
- `FillStyle = 0` + `ForegroundColor = <cor>` → área pintada com a cor sólida.
- `FillStyle = 11` + `BackgroundColor = <cor>` → mesmo efeito mas via BackgroundColor (caminho do Gotcha #1).

**Não confunda os dois caminhos:** `FillStyle = 0` usa `ForegroundColor`; `FillStyle = 11` usa `BackgroundColor`. Escolha um e seja consistente.

---

The all-in-one text control. Three modes selected via `IsSetPoint`:
- `IsSetPoint = False` (default) — **Text** or **Display** (read-only if no `Value` binding)
- `IsSetPoint = True` — **SetPoint** (user can edit and send to a Tag)

### `Validate` event — the only event on `DrawString`

Fires after the user types a new value, **before** the value is sent to a Tag. Cancel sending by setting `Cancel = True`.

```vb
Sub Texto1_Validate(Cancel, NewValue)
    If NewValue > 100 Or NewValue < 0 Then
        MsgBox "Valor fora do range 0..100"
        Cancel = True
    End If
End Sub
```

### Key properties

| Property | Meaning |
|----------|---------|
| `Value` | Current displayed value (read/write) |
| `Format` | Display format (`"0.00"`, `"yyyy-MM-dd HH:mm"`, etc.; ver Gotcha #1b) |
| `KeepFormatWhenEditing` | **Enum `kfKeepFormat`** (não bool!): kfNever=0 / kfAutomatic=1 (via typelib) |
| `IsSetPoint` | True: allows the user to type a new value |
| `SetPointDataType` | See enum below |
| `EnableLimits`, `MinLimit`, `MaxLimit` | Block input outside range |
| `MaxCharacters` | Maximum character count |
| `RemainingCharacters` (RO) | Slots left in current value |
| `Multiline`, `WordWrap` | Multi-line text |
| `TextAlignment` | **`ShowFontAlignment`: Left=0 / Center=1 / Right=2** (⚠ centralizado=1, NÃO 2!) |
| `VertTextAlignment` | **`VerticalAlignment`: Top=0 / Mid=1 / Bottom=2** |
| `StretchText` | Resize text with the object |
| `TextColor`, `TextFont` | Appearance |

> ℹ️ **`Multiline` × `WordWrap` (interplay):** são propriedades distintas — `Multiline = True` permite **várias linhas** (inclusive quebras digitadas pelo usuário em SetPoint); `WordWrap = True` faz o texto **quebrar automaticamente** ao chegar na borda do objeto. Para um rótulo de várias linhas que se ajusta à largura, ligue **ambos**; `WordWrap` sozinho sem `Multiline` tem efeito limitado.
>
> 🔴 **Texto que não cabe no `Width` quebra em várias linhas e SAI do retângulo:** `WordWrap` nasce **True**, e o
> desenho quebra o texto e escreve linha a linha **sem recorte**. Com alinhamento vertical no topo, sobra para
> **baixo**; centralizado, sobra **para cima e para baixo** e invade os vizinhos dos dois lados (ex.: a nota de uma
> janela por cima do controle seguinte). Como o agente não vê a Tela, **dimensione pelo texto mais longo**: altura
> para N linhas, ou encurte o texto. Confira lendo `Width`/`Height`/`Value` por script no Studio (ver "📐 Tamanho
> da Tela e Layout").

### 🧱 DrawString NÃO é "só texto" — herda o conjunto completo de preenchimento/borda/3D

Embora seja o controle de texto, o `DrawString` expõe o **mesmo conjunto de forma** dos demais objetos de desenho (confirmado via typelib): `FillStyle`, `BackgroundStyle`, `GradientStyle`, `ForegroundColor`/`BackgroundColor`, `BorderColor`/`BorderStyle`/`BorderWidth`, `Shadow`/`ShadowX`/`ShadowY`/`ShadowColor`, `Effect3D`/`Effect3D_X`/`Effect3D_Y`/`Effect3DColorBase`/`Effect3DColorTop`, além de **`HorizontalPercentFill`/`VerticalPercentFill`** (0–100, default 100) com `HorizontalFillStyle`/`VerticalFillStyle`. Ou seja: dá para usar um DrawString como retângulo colorido com borda e sombra, ou aplicar barra de preenchimento percentual sobre o próprio texto. (É por isso que os gotchas de `FillStyle = 11` + `BackgroundColor` acima se aplicam ao DrawString.)

### `SetPointDataType` enum

When user input is sent to a Tag, this controls the conversion type:

| Value | Constant | Type |
|-------|----------|------|
| `0` | `stCurrentType` | Keep current value's type (**default**) — falls back to string for `Empty`/`Null` |
| `1` | `stChar` | int8 signed |
| `2` | `stByte` | uint8 |
| `3` | `stWord` | uint16 |
| `4` | `stInteger` | int16 |
| `5` | `stLong` | int32 |
| `6` | `stDWord` | (manual says "uint16" — likely error; semantically uint32) |
| `7` | `stSingle` | float32 |
| `8` | `stDouble` | float64 |
| `9` | `stDateTime` | DateTime |
| `10` | `stString` | Text |

> Invalid inputs (e.g., user types `-1` when type is `stByte`) → **nothing is sent**.

---

## `DrawTank` — rounded rectangle

Just two extra properties on top of standard rectangle:
- `RoundAspectX` — razão de arredondamento horizontal do canto, **`0.1` a `1.0`** (NÃO "% da largura")
- `RoundAspectY` — razão de arredondamento vertical do canto, **`0.1` a `1.0`**

---

## `CommandButton` — botão nativo

Botão de comando **nativo do Panel** (coclass `CommandButton`; no painel de Propriedades do Studio o título aparece como `(Panel.CommandButton)` e os enums têm prefixo `e3c…`), **não** o `MSForms.CommandButton` ActiveX (esse tem enums `fm…` — ver [`elipse-msforms`](../elipse-msforms/SKILL.md)). Tem aparência de botão Windows com `Caption`, ícone opcional (`Picture`) e tecla aceleradora.

> **Família E3Controls (menu `Inserir → Controles`, v7.0):** este CommandButton faz parte dos controles nativos que **substituem** os ActiveX do MSForms (CommandButton, ToggleButton, CheckBox, OptionButton, Label, Image, TextBox, ListBox, ComboBox, ScrollBar, SpinButton) e do MSComctlLib (TreeView, ListView, ImageList). `Inserir → Controles` = nativo (`e3c…`); `Inserir → MSForms` = ActiveX (`fm…`). Modos Strict e Normal, conversão de aplicações antigas e diferenças: [`elipse-msforms`](../elipse-msforms/SKILL.md), "Controles nativos (E3Controls)".

### Properties

| Propriedade | Tipo | O que é |
|-------------|------|---------|
| `Caption` | string | Texto exibido no botão |
| `Value` | bool | Estado **pressionado** do botão |
| `Picture` | Picture | Imagem exibida no botão |
| `PicturePosition` | `e3cPicturePosition` | Posição da imagem em relação ao Caption |
| `Accelerator` | string | Tecla aceleradora (Alt+letra). Ignorada com o botão escondido, desabilitado ou fora da camada (>= 7.0.700; ver "Foco por script e tecla de atalho"). Caractere que pede Shift ou AltGr (`+`, `@`, `/`): a combinação depende do `MSFormsCompatibility` (>= 7.0.711; ver [`elipse-msforms`](../elipse-msforms/SKILL.md)) |
| `WordWrap` | bool | Quebra o texto em múltiplas linhas |
| `TakeFocusOnClick` | bool | Recebe o foco ao ser clicado |
| `Locked` | bool | Bloqueia entrada do usuário |
| `BackStyle` | `e3cBackStyle` | `0`=Transparent / `1`=Opaque |
| `BackColor` / `ForeColor` | **OLE_COLOR (RGB)** | Cor de fundo / cor do texto — ⚠️ **RGB, NÃO ECO_COLOR/BGR** (use `RGB(r,g,b)` ou o decimal RGB; diferente dos objetos de desenho nativos) |
| `Font` | Font | Sub-objeto de fonte |
| `MouseIcon` | Picture | Imagem usada como ponteiro do mouse sobre o botão |
| `MousePointer` | `e3cMousePointer` | Tipo de ponteiro do mouse sobre o botão |

> ⚠️ **Gotcha de cor:** ao contrário de DrawRect/DrawString/etc. (que usam **ECO_COLOR/BGR**), o `CommandButton` usa **OLE_COLOR/RGB** em `BackColor`/`ForeColor`. Misturar os dois encodings dá cor trocada (canais R↔B invertidos). Ver [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md).

### Events

`Click`, `DblClick(Cancel)`, `KeyPress(KeyAscii)`, `MouseMove(Button, Shift, X, Y)` — além de `KeyDown`/`KeyUp`/`MouseDown`/`MouseUp` comuns.

```vb
Sub BtnEntrar_Click()
    Application.GetFrame("_top").OpenScreen "TelaPrincipal", 0
End Sub
```

### Enums (`e3c…`) — confirmados

- **`PicturePosition` (`e3cPicturePosition`, 0-12, 13 valores — mesmos do MSForms, prefixo `e3c`):** `0` LeftTop · `1` LeftCenter · `2` LeftBottom · `3` RightTop · `4` RightCenter · `5` RightBottom · `6` AboveLeft · **`7` AboveCenter (default)** · `8` AboveRight · `9` BelowLeft · `10` BelowCenter · `11` BelowRight · `12` Center.
- **`BackStyle` (`e3cBackStyle`):** `0`=Transparent / `1`=Opaque (default).
- **`MousePointer` (`e3cMousePointer`) — tem gaps (4,5 não existem):** `0` Default · `1` Arrow · `2` Cross · `3` IBeam · `6` SizeNESW · `7` SizeNS · `8` SizeNWSE · `9` SizeWE · `10` UpArrow · `11` HourGlass · `12` NoDrop · `13` AppStarting · `14` Help · `15` SizeAll · **`99` Custom**.

> Atalhos de fonte (`FontName`/`FontSize`/`FontBold`/`FontItalic`/`FontUnderline`/`FontStrikethru`/`FontWeight`) existem mas são **hidden** — prefira o sub-objeto `Font`. `AutoSize` existe mas é **inócuo** (sem efeito — igual ao MSForms). `Value` (bool) = estado **pressionado** do botão.

---

## `LinePrinter` (Impressora de Linha) — controle "Standard"

Objeto **não-visual** que vive como filho de uma **Tela** (ex.: `Tela1.ImpressoraLinha1`), inserido via **`Inserir → Standard → Impressora de Linha`** (coclasse `Standard.LinePrinter`). Imprime **texto linha-a-linha** numa impressora do Windows (uso clássico: log de alarmes/eventos em tempo real numa impressora dedicada). Acesso: `Screen.Item("ImpressoraLinha1")`.

### Método
| Método | Assinatura | O que faz |
|--------|-----------|-----------|
| `Write` | `Write(texto)` | Envia a `string` à impressora selecionada (uma "linha"). É o método de impressão. |

```vb
Screen.Item("ImpressoraLinha1").Write "[" & Now & "] Bomba 1 LIGADA"
```

### Propriedades
| Propriedade | Tipo | Default | O que é |
|-------------|------|---------|---------|
| `UseDefaultPrinter` | bool (R/W) | **True** | `True` = impressora padrão do Windows; `False` = usa `PrinterName` |
| `PrinterName` | string (R/W) | `""` | Nome da impressora (quando `UseDefaultPrinter = False`) |
| `PrinterStatus` | enum `PrinterStatus` (**R/O**) | — | `0`=psUnknown / `1`=psOffline / `2`=psError / `3`=psReady |
| `MaxPendingLines` | long (R/W) | **1000** | Máximo de linhas na fila de impressão |
| (base) | `Count`, `IsObjectActive`, `DocString`, `Name`, `PathContainer`/`PathName`/`PathVolume` | | comuns de objeto |

### Config pela GUI (aba "Geral" das Propriedades)
- **"Usar impressora padrão do Windows"** → `UseDefaultPrinter = True`.
- **"Escolher uma impressora disponível"** + combo → `UseDefaultPrinter = False` + `PrinterName = "<impressora>"` (combo lista as impressoras instaladas).

> Não há eventos específicos na interface. Para robustez, cheque `PrinterStatus = 3` (psReady) antes de `Write`. Confirmado via painel de Propriedades + interface do produto.

---

## `DynamicMove` — translation animation

⚠️ **HIERARCHY (important!):** `DynamicMove` is a **CONTAINER (parent)** of the visual being animated — NOT a child of it. The animated visual (DrawRect, DrawPicture, etc.) is added **inside** the DynamicMove. Conceptually: it's a "transform container", like `<g transform="...">` in SVG.

```
Screen
└── DynamicMove1            ← parent (the animation container)
      └── Galao              ← child (the actual DrawPicture being animated)
```

Confirmed via real CSV export — `PathName` of the animated child is `Tela1.DynamicMove1.Galao`, `PathContainer` is `Tela1.DynamicMove1`.

**Confirmado: o `DynamicMove` é um *slider* sobre o METAFILE do objeto.** As ÚNICAS propriedades scriptáveis são `RangeMin` / `RangeMax` / `Value` / `EnableSlider` / `Detents`. O **caminho da translação** (pontos início→fim) é **geometria do metafile**, configurada **arrastando os handles no editor do Studio** — **NÃO existe propriedade de início/fim (X/Y) acessível por script.** O `Value` (entre `RangeMin`/`RangeMax`) só interpola a posição ao longo desse caminho. Ou seja: por script você cria o container + seta Range/Value, mas o TRAJETO exige ajuste visual.

### Access patterns

```vb
' Get the animation container directly:
Set dyn = Screen.Item("DynamicMove1")

' Get the animated child INSIDE:
Set galao = Screen.Item("DynamicMove1").Item("Galao")

' Set the value (drives the animation):
dyn.Value = 50
' Or bind to a tag:
dyn.Links.CreateLink "Value", ":Dados.Nivel.Value", 0
```

### Properties

| Property | Meaning |
|----------|---------|
| `RangeMin` / `RangeMax` | Value range that drives interpolation |
| `Value` | Current input value (between RangeMin and RangeMax) |
| `Detents` | **inteiro = NÚMERO de passos** do movimento (snap em N posições). NÃO é string de valores (: `int`). |
| `EnableSlider` | True: user can drag the child at runtime; `Value` updates accordingly |
| `EnableOverrideLineColor` + `OverrideLineColor` | Optional line color override applied to children |
| `OverrideFillColor`, `OverrideFillMode` | Optional fill override applied to children |

### Programmatic creation

```vb
' 1. Create the animation container FIRST as a child of the Screen:
Set dyn = tela.AddObject("DynamicMove", True, "AnimNivel")
dyn.RangeMin = 0
dyn.RangeMax = 100

' 2. Add the visual INSIDE the animation:
Set liquido = dyn.AddObject("DrawRect", True, "Liquido")
liquido.X = 1000 : liquido.Y = 5000
liquido.Width = 2000 : liquido.Height = 8000
liquido.ForegroundColor = 32768  ' green

' 3. Link the animation's Value to the source tag:
dyn.Links.CreateLink "Value", ":Dados.Nivel.Value", 0
```

> ⚠️ **O caminho (início/fim) é GUI-only** (metafile — ver acima); `AddObject` cria com trajeto default que provavelmente não serve. Para translação **scriptável** (sem depender do caminho do metafile), em vez do `DynamicMove` você pode vincular **`X`/`Y` do próprio objeto** a expressões do valor (`obj.Links.CreateLink "Y", "<expr>"`) — isso desloca o objeto por link. O `DynamicMove` faz sentido mesmo quando o trajeto é montado/ajustado no Studio (ponteiro de medidor, elevador de canecas, cabine, válvula deslizante).

### 🔴 `DynamicMove` faz TRANSLAÇÃO, NÃO enchimento — para "encher" um tanque use `Height`+`Y`

`DynamicMove` **move** o filho ao longo de um caminho; **não muda tamanho**, então **NÃO serve para animar nível de líquido subindo** (e ainda tem o caminho GUI-only). Para **animar ENCHIMENTO**, a 1ª opção é o **`VerticalPercentFill`** do próprio objeto associado à tag (0 a 100; ver a tabela *Use o objeto NATIVO*). Quando o preenchimento percentual não servir (ex.: o líquido é um retângulo à parte, sobre uma figura), vincule **`Height` + `Y`** desse `DrawRect` a uma expressão do nível, com a **base fixa** (validado, 7.0.551):

```vb
' nivel: base fixa em Yfundo = Y_inicial + H_inicial ; topo sobe conforme enche
Hmax = 3500 : Yfundo = 14700                 ' (= Y_atual + H_atual do retângulo)
o.Links.CreateLink "Height", "(" & frac & ") * " & Hmax              ' frac = 0..1 (ex. progresso da fase)
o.Links.CreateLink "Y",      Yfundo & " - (" & frac & ") * " & Hmax  ' topo = base − altura
o.Links.CreateLink "Visible", "Driver1.Pontos.<STATUS>.Value"        ' some quando o equipamento desliga
```

A `Height` cresce e o `Y` (topo) sobe junto mantendo a base parada → parece encher; como o link reavalia a cada mudança da tag, a subida é **gradual (animada)**. É a mesma ideia da barra de progresso, só que **vertical**. (Fora da faixa o `Width`/`Height` podem sair de `[0,max]`, mas o `Visible`(status) esconde o objeto — então não importa.)

---

## `DynamicRotate` — rotation animation

⚠️ **Same hierarchy as `DynamicMove`:** the visual being rotated is a **CHILD** of `DynamicRotate`, not the parent. Confirmed via real CSV — `PathName` of `Arco1` is `Tela1.DynamicRotate2.Arco1`.

```
Screen
└── DynamicRotate2           ← parent (the rotation container)
      └── Arco1               ← child (the visual being rotated)
```

### Properties

| Property | Meaning |
|----------|---------|
| `RangeMin`, `RangeMax`, `Value`, `Detents`, `EnableSlider` | Same as DynamicMove |
| `RotationAngle` | Total angular sweep in degrees (e.g., 270 = three-quarter turn) |
| `RotationDirection` | See enum below |
| `EnableOverrideLineColor` + override props | Same as DynamicMove |

### `RotationDirection`

| Value | Constant | Direction |
|-------|----------|-----------|
| `0` | `Clockwise` | Right (**default**) |
| `1` | `Counterclockwise` | Left |

### Programmatic creation

```vb
' 1. Create the rotation container:
Set rot = tela.AddObject("DynamicRotate", True, "RotPonteiro")
rot.RangeMin         = 0
rot.RangeMax         = 100
rot.RotationAngle    = 270        ' 0..100 mapped to 0..270 degrees
rot.RotationDirection = 0         ' Clockwise

' 2. Add the visual as a CHILD:
Set agulha = rot.AddObject("DrawRect", True, "Ponteiro")
agulha.Width = 100 : agulha.Height = 3000

' 3. Link Value:
rot.Links.CreateLink "Value", ":Dados.Pressao.Value", 0
```

> 🔴 **`DynamicRotate`: use `RangeMax`/`RotationAngle` até 359, nunca `360`** (medido no 7.0.562). Com os dois exatamente iguais a `360`, setar `Value` não produz rotação alguma (`Err=0`, sem aviso), enquanto qualquer valor de 1 a 359 gira normal. **Regra: nunca use `360` — use `359`** (idem na tag/fonte que vai de 0 a "quase 360": `DemoTag.Maximum = 359`; 1° é imperceptível). *(Conferido: dois `DynamicRotate` idênticos com `Value=90` via link — o de `360` ficou reto, o de `359` girou 90°.)*
>
> ℹ️ **O pivô (centro de rotação) = CENTRO da bounding box do PRÓPRIO `DynamicRotate` (`X`/`Y`/`Width`/`Height`), NÃO um ponto arrastado na GUI.** É auto-calculado da geometria do(s) filho(s) na criação — e **PERSISTE** após `SaveAll`+reabrir+runtime (probe 562: um rotor SEM `X/Y/W/H` explícito gira no próprio eixo, idêntico a um com a geom fixada). Só é preciso **fixar `X/Y/W/H` explicitamente para POSICIONAR o pivô num ponto ≠ do centro da bbox** — tipicamente em formas assimétricas / **N ímpar de braços** (ex.: 3 pás), onde o centro da bounding-box ≠ o centro visual e a rotação parece "descentralizada". Fixe então a bbox **centrada no centro de rotação desejado** (`X=cx-raio : Y=cy-raio : Width=Height=2*raio`), ou desenhe com **N par simétrico (4/6/8 braços)** — aí a bbox natural já cai no centro certo.
>
> ⚠️ **"O objeto voa pela tela" — CAUSA-RAIZ confirmada (probe 562): é BUG DE SCRIPT, não do E3.** Acontece quando o `X`/`Y` do `DynamicRotate` terminam em **0** → o pivô (= centro da bbox) cai na origem `(0,0)` da Tela → ao girar, o objeto orbita o canto. Duas causas típicas em VBScript: **(a)** `rotor.X = x` com a **variável `x`/`y` NÃO-atribuída** (Empty vira 0); **(b)** `With rotor : X = … : End With` **SEM o ponto** — atribui a uma variável `X`, não à propriedade `rotor.X`. **Confirmado:** `rotor.X/Y` vindos de variável vazia → em runtime o rotor foi p/ `X=-1000` (voou pro canto); já um rotor **sem** set explícito (bbox auto) e outro com set **correto** giraram **no lugar**. ⛔ Isso **refuta** o relato de que "a bbox auto NÃO persiste" — ela **persiste** (DrawRect e DrawLine; geom+screenshot). ✅ Garanta que `rotor.X/Y` recebam valores reais e use **`.X`/`.Y` com o ponto** dentro de `With`. (O "moldura que reescala o filho" ao mudar a proporção da box é plausível, mas não re-verifiquei — se redimensionar, mantenha a proporção da bbox natural.)

### Receita — girar continuamente enquanto um tag booleano = True (parar quando False)

Padrão limpo (sem script de evento): **gate a FONTE do ângulo** pelo `Enabled` dela — quando o status desliga, o ângulo congela e a rotação para sozinha.

```vb
' 1) Tag geradora do angulo continuo (sawtooth 0..359 — NUNCA 360):
Set tagAngulo = ds.AddObject("DemoTag", True, "Angulo")
tagAngulo.Type = 4          ' RampUp
tagAngulo.Minimum = 0 : tagAngulo.Maximum = 359 : tagAngulo.Period = 4000 : tagAngulo.Scan = 50
tagAngulo.Links.CreateLink "Enabled", ":Dados.Status.Value", 0   ' Conexao Simples: congela quando Status=False

' 2) DynamicRotate com geometria de N par (4/6/8 bracos), pivo travado:
Set rotor = scr.AddObject("DynamicRotate", True, "Rotor")
rotor.RangeMin = 0 : rotor.RangeMax = 359 : rotor.RotationAngle = 359 : rotor.RotationDirection = 0
rotor.Links.CreateLink "Value", ":Dados.Angulo.Value", 0         ' Conexao Simples direta (sem IIf)
' ... montar o filho (DrawLine com 4/6/8 bracos simetricos) ...
rotor.X = cx - raio : rotor.Y = cy - raio : rotor.Width = raio*2 : rotor.Height = raio*2
```
Quando `Status` vira False, o `Angulo` congela (`Enabled=False`) e — como o `Value` do rotor segue esse tag — a rotação para na última posição, sem evento e sem `IIf`.

---

## Foco por script e tecla de atalho: `SetFocus` e `Accelerator`

🔴 **Mudança de comportamento no 7.0.700.** Um objeto que o
usuário não vê ou não pode usar não recebe o foco nem o atalho. Isso vale quando o objeto **ou um dos pais dele**
(um `DrawGroup`, por exemplo) está com `Visible = False`, `Enabled = False` ou fora das camadas (`Layer`) da Tela:

| | >= 7.0.700 |
|---|---|
| `obj.SetFocus` | Não faz nada e **não gera erro**; o foco fica onde estava |
| Alt + letra (`Accelerator`) | O objeto é ignorado; outro objeto visível com a mesma letra recebe |

- **Primeiro mostre ou habilite, depois dê o foco.** `SetFocus` antes de mudar o `Visible`, o `Enabled` ou o `Layer` não
  tem efeito, e sem erro para avisar:

```vb
Screen.Item("SetpointSenha").Visible = True
Screen.Item("SetpointSenha").SetFocus          ' depois do Visible, nunca antes
```

- Para saber se o foco foi mesmo para o objeto, leia `obj.HasFocus` em seguida; não use o `Err.Number`.
- **Até o 7.0.699**, confira `Visible`, `Enabled` e `Layer` no script antes do `SetFocus` e limpe o `Accelerator`
  ao esconder ou desabilitar o objeto.
- Vale igual para os controles nativos, para os ActiveX do MSForms e para o `DrawString` Setpoint. A tecla Tab já pulava
  esses objetos, e o objeto que tem o foco já o perdia ao ser escondido ou desabilitado.

**Script disparado pela troca de foco** (`Validate` ou evento de usuário no `HasFocus`), a partir do **7.0.705**: pode
apagar com `DeleteObject` o objeto que vai receber o foco ou o que acabou de recebê-lo, abrir outra Tela com
`OpenScreen` ou fechar o Quadro. Quando o objeto é apagado, o foco vai para o primeiro da ordem de tabulação. **Até o
7.0.704**, faça isso em outro momento, por exemplo no `Click` de um botão. Em qualquer build, não apague por esse
caminho um **ActiveX** que o usuário está clicando.

## `Font` sub-object

Returned by font properties on `DrawString`, `DrawScale`, etc. **Not scriptable for assignment** — configure design-time only.

Properties (all read-write at design time, but mostly read-only at runtime):
- `Name` (e.g., `"Arial"`)
- `Size` (points)
- `Bold`, `Italic`, `Underline`, `Strikethrough`
- `Weight` (numeric 100..900)
- `Charset`

---

## Common patterns

### Build a tank with animated level

```vb
' Setup at design-time, then at runtime:
Sub Tela_OnPreShow(arg)
    Dim valor
    valor = Application.GetObject("Dados.Nivel1.Value").Value
    Screen.Item("FiguraTanque").VerticalPercentFill = valor

    ' Update text:
    Screen.Item("DisplayNivel").Value = valor & " %"
End Sub
```

### Programmatic close + return value (modal)

```vb
' Caller:
ret = Application.GetFrame("_top").OpenScreenModal("TelaConfirmacao", , , , True)
If ret = 1 Then
    ' user confirmed
End If

' TelaConfirmacao:
Sub BtnOK_Click()
    Screen.Close 1        ' return 1
End Sub
Sub BtnCancelar_Click()
    Screen.Close 0        ' return 0
End Sub
```

### Validate SetPoint input

```vb
Sub TextoSetpoint_Validate(Cancel, NewValue)
    If NewValue < 0 Or NewValue > 100 Then
        MsgBox "Use valor entre 0 e 100"
        Cancel = True
    End If
End Sub
```

### Coordinate conversion

```vb
' From mouse click (pixel) to Himetric for object placement:
Sub Tela_MouseDown(Button, Shift, X, Y)
    ' X/Y already in Himetric — but if you need pixel:
    pxX = Screen.ToPixelX(X)
    pxY = Screen.ToPixelY(Y)
End Sub
```

### Polygon programmatic edit

```vb
Sub BtnAddPonto_Click()
    Dim p
    Set p = Screen.Item("Polig1").Points.AddPoint
    ' p is the new DrawLinePoint
    p.X = Screen.FromPixelX(200)
    p.Y = Screen.FromPixelY(150)
End Sub
```

### Manage screen background dynamically

```vb
Sub BtnTemaEscuro_Click()
    Screen.FillStyle       = 0                   ' Solid
    Screen.BackgroundColor = RGB(30, 30, 30)
End Sub

Sub BtnFundoImagem_Click()
    Screen.FillStyle       = 12                  ' Picture
    Screen.PictureFile     = "fundo.png"
    Screen.PicturePosition = 2                   ' Stretch
End Sub

Sub BtnFundoGradiente_Click()
    Screen.FillStyle       = 8                   ' Gradient
    Screen.GradientStyle   = 4                   ' TopDown
    Screen.ForegroundColor = RGB(20, 60, 120)
    Screen.BackgroundColor = RGB(220, 230, 250)
End Sub
```

### Color a DrawGroup conditionally

```vb
Sub Tela_OnPreShow(arg)
    Dim grp, alarme
    Set grp = Screen.Item("GrupoBomba")
    alarme = Application.GetObject("Dados.BombaAlarme.Value").Value

    If alarme Then
        grp.EnableOverrideLineColor = True
        grp.OverrideLineColor       = RGB(255, 0, 0)        ' vermelho
        grp.OverrideFillColor       = RGB(255, 200, 200)
    Else
        grp.EnableOverrideLineColor = False
    End If
End Sub
```

---

## Notes & gotchas

- **Himetric units** — coordinates `X`, `Y`, `Width`, `Height` are in Himetric: `1000 units = 1 cm`. Use `FromPixelX/Y` / `ToPixelX/Y` to convert.
- **`OnPreShow` runs BEFORE the screen is drawn** — best place to receive arguments and configure objects. `OnShow` runs **after**.
- **`Screen.Close(Code)` fires `OnHide` before closing** — and `Code` is the return value for `DoModal`.
- **`FillStyle` has gaps** — values `1`, `9`, `10` don't exist (jump from `8 Gradient` to `11 Background`).
- **`SetPointDataType.stDWord` (value 6)** — manual describes as "uint16", but the name implies uint32. Treat as uint32 for safety.
- **Invalid SetPoint input** is silently rejected — nothing sent to the Tag.
- **`Font` is design-time only** — not scriptable for assignment at runtime.
- **`DrawConnector` connections by slot name** — slots are named anchor points configured on the target object at design time. Desde o **7.0.623**, `Obj.Slots` **enumera-os** em vez de fixar o nome no código.
- **Percent fill (DrawPicture) is `0..100`** — clamping outside this range may or may not work; stick to the documented range.
- **DynamicMove/Rotate `EnableSlider`** — turns the object into a draggable widget at runtime. Combine with `Detents` (**inteiro = nº de passos**) for snap stops.
- **`AllowContextMenu`** — setting `False` blocks all right-click menu items, including zoom.
- 🔴 **Não apague o próprio grupo durante a ativação ou a desativação dele em builds até o 7.0.680.** É o caso do script
  que roda enquanto o grupo ativa ou desativa os filhos e apaga esse grupo: por exemplo
  `Parent.Parent.DeleteObject Parent.Name` no `OnStartRunning` ou no `OnStopRunning` de um objeto dentro dele, ou no
  Constructor de um XControl dentro dele.
  - **Até o 7.0.680**, apague o grupo só depois que a Tela terminou de abrir (por exemplo, no clique de um botão). A
    mesma regra vale no servidor: não apague a pasta no `OnStopRunning` de um objeto dentro dela.
  - **A partir do 7.0.681**, pode: o grupo só é destruído quando a ativação ou a desativação dele termina, é apagado
    **uma vez** e a Tela segue com os demais objetos.
