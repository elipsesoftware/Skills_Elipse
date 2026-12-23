---
name: elipse-color-units-reference
description: >
  Elipse Power / E3 color encoding (decimal BGR, NOT RGB), screen units (1 unit = 0.01 mm),
  font sizes/weights, dimensions, negative system theme colors (-2147483xxx). **VBScript
  `RGB(R,G,B)` retorna a embalagem EXATA do Elipse** — não decore decimais. **No Studio (GUI),
  clicar na célula de cor abre seletor (Padrão/Personalizado/colar hex/Outra), mais rápido que
  converter; só script e CSV exigem decimal BGR.** DEFAULT da tela = `50800 x 26696` (wizard
  Aplicação Padrão). Bulk/TableBind: pré-calcular hex ou helper Convert-RGBToElipse. Pitfalls
  silenciosos: RGB-vs-BGR trocados, fundo do DrawString sem `FillStyle=11` (`BackgroundStyle=1` sozinho não pinta), `Font.Bold` vs
  `Font.Weight` em conflito, pixels em vez de unidades. Triggers: BackColor, ForeColor,
  ForegroundColor, TextColor, cor Elipse, decimal color, BGR encoding, unidades Elipse, tamanho
  da tela, posição X Y Width Height, AddObject, CSV, Studio color picker, seletor de cores,
  editor Personalizado, TableBind color, PowerShell RGB, Font.Bold conflito.
---

# Elipse Power — Color and Units Reference

Quick-lookup reference for all the magic numbers you'll set when creating Screen objects: colors, coordinates, font sizes, and standard dimensions. Saves you from guessing or trial-and-error.

> 🔴 **LEIA PRIMEIRO — armadilhas que causam cor/texto errado EM SILÊNCIO** (detalhe na seção *Common pitfalls* no fim):
> - **Cor é BGR, não RGB.** Use `RGB(r,g,b)` do VBScript (já entrega BGR) ou a fórmula `R + G*256 + B*65536`. No **CSV** o decimal também é **BGR** (não RGB).
> - **DrawString:** o fundo colorido só aparece com **`FillStyle=11` + `BackgroundColor`** — `BackgroundStyle=1` sozinho **não** pinta nada (detalhe em `elipse-screen-objects`, Gotcha #1). `FillStyle=11` é uma caixa opaca que esconde o que está atrás; rótulo transparente sobre gráfico = `FillStyle=1`. A cor do texto é **`TextColor`** (não `ForegroundColor`/`Font.Color`).
> - **`FillStyle=0` exige `BackColor` explícito** — sem ele, renderiza preto.
> - **Fonte:** use **OU** `Font.Bold=True` **OU** `Font.Weight=700`, nunca os dois (conflitam, perde o negrito).
> - **Unidades = 0,01 mm** (Himetric), **NÃO** pixels.

---

## Color encoding

Elipse Power stores colors as **32-bit signed integers in BGR order** (not RGB). The packing is:

```
0x00BBGGRR     (low byte = Red, mid = Green, high = Blue, MSB = 0 for normal colors)
```

### RGB → Elipse decimal formula

```
elipse_color = Red + (Green * 256) + (Blue * 65536)
```

### Common colors (memorize these — you'll use them constantly)

| Color | RGB | Elipse decimal | Hex (BGR) |
|-------|-----|----------------|-----------|
| Black | (0, 0, 0) | `0` | `0x000000` |
| White | (255, 255, 255) | `16777215` | `0xFFFFFF` |
| Red | (255, 0, 0) | `255` | `0x0000FF` |
| Green | (0, 255, 0) | `65280` | `0x00FF00` |
| Dark green | (0, 128, 0) | `32768` | `0x008000` |
| Blue | (0, 0, 255) | `16711680` | `0xFF0000` |
| Yellow | (255, 255, 0) | `65535` | `0x00FFFF` |
| Cyan | (0, 255, 255) | `16776960` | `0xFFFF00` |
| Magenta / Purple | (255, 0, 255) | `16711935` | `0xFF00FF` |
| Dark red / Maroon | (128, 0, 0) | `128` | `0x000080` |
| Dark blue | (0, 0, 128) | `8388608` | `0x800000` |
| Dark purple | (128, 0, 128) | `8388736` | `0x800080` |
| Dark gray | (128, 128, 128) | `8421504` | `0x808080` |
| Medium gray | (192, 192, 192) | `12632256` | `0xC0C0C0` |
| Light gray (default screen bg) | (240, 240, 240) | `15790320` | `0xF0F0F0` |
| Orange | (255, 165, 0) | `42495` | `0x00A5FF` |
| Pink | (255, 192, 203) | `13353215` | `0xCBC0FF` |

> **Conversion trick (PowerShell):** `$rgb = "0,128,255"; $r,$g,$b = $rgb -split ','; [int]$r + [int]$g*256 + [int]$b*65536`

### Negative numbers — Windows system colors

Values starting with `-2147483xxx` are **system theme colors** (Windows API constants reinterpreted as signed 32-bit). These adapt to the user's theme.

| Value | Constant | Use case |
|-------|----------|----------|
| `-2147483633` | `COLOR_BTNFACE` | Default button background (gray on classic, light on modern themes) |
| `-2147483630` | `COLOR_BTNTEXT` | Default button text (usually black) |
| `-2147483640` | `COLOR_3DFACE` | Same as BTNFACE — 3D panel surface |
| `-2147483641` | `COLOR_3DSHADOW` | 3D shadow color (dark edge) |
| `-2147483628` | `COLOR_WINDOW` | Window background (usually white) |
| `-2147483624` | `COLOR_WINDOWTEXT` | Window text (usually black) |
| `-2147483635` | `COLOR_HIGHLIGHT` | Selection highlight (usually blue) |
| `-2147483634` | `COLOR_HIGHLIGHTTEXT` | Text on highlight (usually white) |

**When to use system vs explicit colors:**
- Buttons that should respect Windows theme → system colors
- Brand-specific UI elements (logo, indicators, alarms) → explicit RGB values
- Backgrounds of tanks/process diagrams → explicit (consistent across machines)

### Color in CSV vs script

| Context | Format |
|---------|--------|
| CSV (`BackColor` column) | `255` (decimal) |
| Script (VBScript) | `obj.BackColor = 255` or `obj.BackColor = RGB(255, 0, 0)` |
| `RGB()` function (VBScript) | `RGB(R, G, B)` → returns the Elipse-compatible integer |
| **GUI do Studio** (Propriedades panel + TableBind) | **Clica na célula da cor → abre Seletor** (ver abaixo) |

> **VBScript `RGB(R, G, B)` returns the EXACT same packing** as Elipse expects, so you can write `obj.BackColor = RGB(255, 165, 0)` instead of remembering `42495`.

### 🎨 Seletor de cores do Studio (GUI) — 3 caminhos

Quando você está no editor (não script) e clica numa célula de cor (`BackColor`/`ForegroundColor`/`TextColor` no painel de Propriedades, OU célula `Valor` numa Tabela de Associação), abre um **picker** com 3 modos:

| Tab | Como usar | Quando |
|-----|-----------|--------|
| **"Padrão"** | Grade de quadradinhos pré-definidos — clica e OK | Cor "padrão" rápida (vermelho, verde, azul, amarelo, branco, preto, cinzas) |
| **"Personalizado"** | Roda de cores + luminosidade + inputs R/G/B (0-255) + campo `#` (hex) | Cor específica — basta colar hex (`#FF5733`) ou digitar nos campos RGB |
| **Botão "Outra…"** | Diálogo "Cores" do Windows (clássico) | Acessar paleta básica + Personalizar Windows |

> 💡 **O Studio mostra `R, G, B` no painel da tabela** (RGB padrão de 0-255) **mas armazena internamente como decimal BGR**. Por isso `128, 0, 0` (RGB) vira `128` (decimal) — `R*1 + G*256 + B*65536`. Você só precisa pensar em BGR decimal quando setar via **script** ou **CSV**; no editor GUI, basta clicar e escolher.

### Atalhos práticos por contexto

| Cenário | Caminho mais rápido |
|---------|---------------------|
| Tela individual no editor | Clicar no objeto → painel Propriedades → célula cor → Personalizado → hex `#RRGGBB` |
| **TableBind** (associação por tabela) com 5+ linhas de cores | Pré-calcular hex codes em editor externo e ir colando |
| Script VBS — cor "padrão" comum | `obj.BackColor = vbRed` / `vbGreen` / `vbYellow` / `RGB(255,0,0)` |
| CSV de bulk import | Coluna recebe **decimal BGR** — usar `Convert-RGBToElipse` (PowerShell helper abaixo) |

---

## Screen units (the 1 unit ≈ 0.01 mm rule)

Elipse Power uses **logical units** independent of pixels. The conversion (at typical 96 DPI):

| Elipse unit | Approx. mm | Approx. pixel @ 96 DPI |
|-------------|------------|------------------------|
| `100` | 1 mm | ~3.78 px |
| `1000` | 10 mm | ~37.8 px |
| `10000` | 10 cm | ~378 px |
| `50000` | 50 cm | ~1890 px |

> **Formula:** 1 Elipse unit = 0.01 mm. So `5000 units = 50 mm ≈ 189 px`.

### Standard screen dimensions

| Resolution intent | Width × Height (Elipse units) | Notes |
|-------------------|-------------------------------|-------|
| **Default** (1024 × 768) | `50800 × 26696` | Confirmed by export — most common |
| Full HD (1920 × 1080) | `~76200 × 42875` | If forcing 1920 res |
| 4:3 small (800 × 600) | `~31800 × 23800` | Embedded HMI panels |
| Wide HMI (1366 × 768) | `~67800 × 38100` | Modern HMI panels |

> **The default `50800 × 26696` is automatically used by `Aplicação Padrão`** wizard — stick with it unless you have a hardware-specific requirement.

### Common object dimensions

| Object | X | Y | Width | Height | Note |
|--------|---|---|-------|--------|------|
| **CommandButton** (small) | varies | varies | `5000` | `800` | Standard button height |
| **CommandButton** (medium) | varies | varies | `5000` | `1200` | More clickable on touch screens |
| **CommandButton** (large/touch) | varies | varies | `8000` | `2000` | Operator panels |
| **DrawString label** (title) | center | top | `30000` | `2500` | Page header |
| **DrawString** (body text) | varies | varies | `5000` | `1000` | Normal text |
| **DrawRect** (tank) | varies | varies | `4000-6000` | `10000-15000` | Vertical aspect for fluids |
| **DrawRect** (indicator small) | varies | varies | `2000` | `2000` | Status LEDs |
| **E3Chart** (full trend) | `1000` | `2500` | `30000-40000` | `15000` | Leave room for browser at right |
| **E3Browser** (side) | `32000` | `2500` | `17800` | `15000` | Companion to E3Chart |
| **E3Alarm** (footer strip) | `0` | `24000` | `50800` | `2696` | Bottom alarm bar |

### Position grid suggestion (50800 × 26696 screen)

```
+-----------------------------------------------------------+
| (0, 0)              HEADER (Y: 0-2500)        (50800, 0)  |
+-----------------------------------------------------------+
|                                                            |
|                  MAIN AREA (Y: 2500-22000)                 |
|                                                            |
+-----------------------------------------------------------+
|                  FOOTER / BUTTONS (Y: 22000-26696)         |
+-----------------------------------------------------------+
```

For a 4-tank layout horizontally:
- Tank N center X: `2500 + (N-1) * 12000` → tanks 2500, 14500, 26500, 38500
- Tank height ~10000-15000 units = 10-15 cm visual

---

## Font sizes

Font sizes in Elipse follow Windows point sizes:

| `Font.Size` | Use case | Visual feel |
|-------------|----------|-------------|
| `8` | Dense tabular data, footer | Tiny |
| `9-10` | Standard button captions, labels | Default |
| `11-12` | Body text, important labels | Comfortable |
| `14-16` | Section headers, display values | Prominent |
| `18-24` | Screen titles | Hero |
| `28-36` | Big numeric displays (gauges) | Display panel |

**Recommended pairings:**
- Buttons: `Font.Size = 10`, `Font.Bold = True`, `Font.Name = "Arial"`
- Tank labels: `Font.Size = 12`, `Font.Bold = True`
- Tank value displays: `Font.Size = 16`, `Font.Bold = True`, `Format = "0.0 ""%"""`
- Screen titles: `Font.Size = 18`, `Font.Bold = True`

**Multi-font properties** (for objects with two fonts like CommandButton):
- `Font.*` → caption/label font
- `TextFont.*` → secondary text font (rarely needed)

### Font weight values
| Constant | Value |
|----------|-------|
| Normal | `400` |
| Bold | `700` |
| Light | `300` |
| ExtraBold | `800` |

In CSV: `Font.Weight=400` or `Font.Weight=700`. Or just use `Font.Bold=True`.

---

## TextAlignment / VertTextAlignment values

For DrawString and similar:

| Value | TextAlignment (horizontal) |
|-------|----------------------------|
| `0` | Esquerda |
| `1` | Direita |
| `2` | Centro |

| Value | VertTextAlignment |
|-------|-------------------|
| `0` | Topo |
| `1` | Centro |
| `2` | Base |

**Most common combo for displays:** `TextAlignment=2, VertTextAlignment=1` (both centered).

---

## FillStyle values (for Screen and DrawRect)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `bsSolid` | Cor sólida (`BackColor`) |
| `1` | `bsClear` | Transparente |
| `2-7` | Hatches | Padrões hachurados (rarely used) |
| `8` | `bsGradient` | Gradiente entre `BackColor` e `BackgroundColor` |
| `12` | `bkPicture` | Imagem definida em `PictureFile` |

**Most common for Screen background:** `FillStyle = 12` + `PictureFile = "fundo.png"`.

---

## BackgroundStyle (for DrawString)

| Value | Effect |
|-------|--------|
| `0` | `bsTransparent` — sem fundo (texto sobre o que estiver atrás) |
| `1` | `bsOpaque` — fundo opaco; **sozinho não pinta**: a `BackgroundColor` só aparece com `FillStyle = 11` (ver `elipse-screen-objects`) |

---

## VerticalFillStyle / HorizontalFillStyle (para barras de nivel)

Combinadas com `VerticalPercentFill` (0-100):

| Value | Effect |
|-------|--------|
| `0` | Preenche do topo para baixo (drain) |
| `1` | Preenche de baixo para cima (típico para tanques) ✅ |

**Default para tanques:** `VerticalFillStyle = 1`. Use `VerticalPercentFill` linkado ao tag de nível (0-100).

---

## BorderStyle / BorderWidth

| BorderStyle | Effect |
|-------------|--------|
| `0` | Linha sólida |
| `1` | Tracejada (dashed) |
| `2` | Pontilhada (dotted) |
| `3` | Dash-dot |

`BorderWidth`: em unidades Elipse, valores típicos `10` (fino) a `100` (grosso).

---

## Quick-conversion helpers

### PowerShell function: RGB → Elipse decimal

```powershell
function ConvertTo-ElipseColor {
    param([int]$R, [int]$G, [int]$B)
    return $R + ($G * 256) + ($B * 65536)
}
# Uso: ConvertTo-ElipseColor 255 165 0   →  42495 (orange)
```

### VBScript inline

```vb
' RGB() function nativo de VBScript ja retorna o formato Elipse:
obj.BackColor = RGB(255, 165, 0)

' Ou para decompor:
Dim r, g, b, color
color = obj.BackColor
r = color And 255
g = (color \ 256) And 255
b = (color \ 65536) And 255
```

### Excel formula

```
= R1 + G1*256 + B1*65536
```

Cole RGBs nas colunas A/B/C, fórmula em D, copie pro CSV.

---

## Common pitfalls

1. **Confusing RGB with BGR:** if you copy a hex like `#FF8000` (orange) and treat it as decimal `16744448`, you'll get the WRONG color. Always convert: `RGB(255, 128, 0)` = `33023` in Elipse.

2. **Using pixels instead of units:** "I want a 100-pixel button" — wrong. Use `100 * 26.46 ≈ 2646` Elipse units (or rounder: `2500`).

3. **Expecting `BackgroundStyle = 1` alone to paint a DrawString background** — it doesn't. The colored box only appears with `FillStyle = 11` + `BackgroundColor` (opaque: it hides whatever is behind); for a transparent label over a graphic use `FillStyle = 1`. Text color is `TextColor`.

4. **Setting `Font.Bold = True` but `Font.Weight = 400`** — they conflict; bold may not apply. Use ONE: either `Font.Bold = True` OR `Font.Weight = 700`.

5. **`FillStyle = 0` with no `BackColor`** — object renders as default (often black). Always set both together.

6. **Screen background not showing image:** check (a) `FillStyle = 12`, (b) `PictureFile = "name.png"` matches filename exactly (case-sensitive on some configs), (c) image is in project Resources OR in `.prj` folder.
