---
name: elipse-e3chart
description: >
  Elipse E3/Power E3Chart (trend ActiveX): Pens, Axes
  (HorAxis/VerAxis/AutoAxis defaults não removíveis), Legend (22 IDs),
  Queries. Pena RT via YLink/XLink, histórica via QueryName/XField/YField.
  AddPen auto-incrementa duplicados; ChangePenPos 1-indexed.
  **DataSourceType tem 4 valores: 0=RT/1=Hist/2=Mixed/3=Automatic**
  (3 decide RT-ou-Hist por contexto, não over-configurar).
  **ChartType 0 CS_XY/1 CS_YTIME/2 CS_YINSTANT.** Histórico: após
  Queries.UpdateData chame **LoadData** ou não plota. **Cursor object**
  (Type/SearchStyle/Active) controla cursor por script, além do MouseMode.
  **RenderQuality 0 default/1 GDI/2 GDI+.** Events
  OnCursorChange/OnLegendClick/OnQueryFinish. Triggers: "E3Chart", "AddPen",
  "ChangePenPos", "HorAxis", "VerAxis", "PenType", "ScaleType", "MouseMode",
  "LegendPos", "BorderStyle", "Tendencia", "TimeSpan", "FitAll", "SetMinMax",
  "UseTimeStamp", "MaxGapTime", "ShowTitle", "ShowGrid", "VerScaleBegin",
  "VerScaleEnd", "ShowLeftScale", "sparkline".
---

# Elipse E3 / Power — E3Chart (Trend/Graph Object)

Complete reference for the E3Chart ActiveX — the standard real-time and historic trend display in Elipse E3/Power applications.

> **Companion skills:**
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts in `OnCursorChange`, `OnLegendClick`, `OnQueryFinish`, button events that interact with the chart.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — decimal color values for pen `Color`, `BkColor`, etc.
> - [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) — IOTag scaling (`EnableScaling`, `DeviceLow/High`, `EULow/High`) used by chart pens.
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — `Application.CreateFile` + `AddObject` for building chart instances programmatically.

---

## Structure

```
E3Chart                                ActiveX root (in a Screen)
  ├── Pens (DispPenCollection)         Count, AddPen, ChangePenPos, Item, Remove, SetCursorPos
  │     └── DispChartPen               one curve — many properties + methods (see below)
  ├── Axes (AxisCollection)            Count, AddAxis, Item, Remove + HorAxis/VerAxis/AutoAxis
  │     ├── HorAxis (shortcut)         default horizontal axis (== Item(0) == Item("EixoHorizontal"))
  │     ├── VerAxis (shortcut)         default vertical axis (== Item(1) == Item("EixoVertical"))
  │     ├── AutoAxis (shortcut)        default "automatic" axis (== Item(2) == Item("EixoAutomatico"))
  │     └── Axis                       any user-created axis (accessed by name via Item)
  ├── Legend (Legend)                  one legend, configurable columns
  │     └── LegendColumn               each column
  └── Queries (DispQueryCollection)    AddQuery, UpdateData — historic data sources
```

> **Index conventions inside collections** (manual-confirmed):
> - `AxisCollection.Item(Index)` — index `0`=HorAxis, `1`=VerAxis, `2`=AutoAxis; user axes follow (by name preferred).
> - `AxisCollection.Remove(Index)` — **cannot remove indices 0/1/2** (the 3 default axes); attempting raises an error.
> - `AxisCollection.Count` — includes the 3 default axes.
> - `DispPenCollection.Item(Index)` — **0-indexed** (numeric) or by name (string). 🔴 **Base 0 TANTO no Studio
>   QUANTO no Viewer** — aceita só `0 <= Index < Count`, sem diferença entre design-time e runtime; fora da faixa =
>   `E_INVALIDARG` (erro 5). O sintoma típico de quem supõe "base 1 em runtime" é um laço
>   `For k = 1 To Count` sob `On Error Resume Next`, que pula a 1ª pena e falha calado na última. **Prefira
>   `For Each p In chart.Pens`** ou `Item("NomeDaPena")`.
> - `Legend.Item(Index)` — também **0-indexed por POSIÇÃO** da coluna; com String procura o **tipo** da coluna
>   (nome do `EnumColumns`), não o `Caption`. `LegendColumn` expõe `Column`, `Name`, `Caption`, `Format`, `Width`,
>   `TextAlign`.
> - 🔴 **E3Chart criado por script (`tela.AddObject("E3Chart", True, nome)`), medido no Power x64 7.0.699:**
>   - **`Legend.Visible` nasce `False`**: a legenda não aparece até `chart.Legend.Visible = True`.
>   - **`Legend.Size` = 100, em PIXELS** do controle: é a altura quando a legenda está em cima ou embaixo e a largura
>     quando está à esquerda ou à direita. Não é himetric: `Size = 4200` cobre o gráfico
>     inteiro, e a propriedade não limita o valor. Na lateral, ~360 funcionou.
>   - **A legenda nasce sem colunas** (`Count = 0`) e `InsertColumn(Col, Index)` só aceita `Index ≤ Count`. Numa
>     legenda vazia, `InsertColumn 4, 2` dá **erro 5** e ela fica "(Nenhuma coluna selecionada)". Insira em ordem a
>     partir de 0: `InsertColumn 6, 0` (cor), `0, 1` (nome), `4, 2` (valor), `19, 3` (unidade).
>   - A pena nasce com `UseTimeStamp = True` e `DataSourceType = 0` (tempo real). Com **`UseTimeStamp = False` e sem
>     `XLink`, nada é plotado**: sem o link de X nenhum ponto entra no buffer.
>     Para eixo de tempo, deixe `UseTimeStamp = True`.
>   - **`pen.UseAutomaticAxis = True` ignora `VerScaleBegin`/`VerScaleEnd`**: a pena passa a usar o `AutoAxis`, com a
>     escala do EU do tag. Para escala fixa por botão, use
>     `UseAutomaticAxis = False`. `UseAutomaticAxis` é da pena: `chart.UseAutomaticAxis` dá 438.
>   - 🔴 **Timestamp no futuro some da janela.** Uma pena com `UseTimeStamp = True` desenha no horário do tag. Se o
>     driver entrega UTC e o computador está em outro fuso, os pontos caem horas à frente e o gráfico em tempo real
>     fica vazio. Uma medida constante, por outro lado, desenha uma reta atravessando toda a janela, a partir do
>     timestamp antigo. Para diagnosticar, compare o timestamp lido (`E3DataAccess.ReadValue`) com `Now`.
>     No driver IEC 61850, a correção é ligar `IEC61850.ApplyLocalTime = 1` (veja `elipse-io-drivers`).
> - `DispPenCollection.ChangePenPos(Source, Dest)` — **1-indexed** (both Source and Dest start at 1). Different from `Item`/`Remove`.

---

## Configuring a pen — real-time

```vb
Set chart = Screen.Item("E3Chart1")
Set pen = chart.Pens.AddPen("PenaTemperatura")
pen.DataSourceType = 0           ' 0 = real-time
pen.YLink = "Dados.Temperatura.Value"
pen.UseTimeStamp = True          ' use Y-tag's timestamp on X axis (skip XLink)
pen.Color = 255                  ' red
pen.Width = 2
pen.PenType = 0                  ' 0 = Lines
pen.PenLineStyle = 0             ' 0 = Solid
pen.Connect                      ' start receiving real-time data
```

**`UseTimeStamp = True`** uses the timestamp of the Y-tag for the X axis — common pattern for time-series. To use a separate X tag, set `UseTimeStamp = False` and configure `XLink`.

---

## Configuring a pen — historic (from a Query)

```vb
Set chart = Screen.Item("E3Chart1")

' Add the query first
Set q = chart.Queries.AddQuery("ConsultaTemp")
' (configure the query via UI or via E3Query object inside the chart)

' Add the pen pointing to the query
Set pen = chart.Pens.AddPen("PenaHistorico")
pen.DataSourceType = 1           ' 1 = Historic
pen.QueryName = "ConsultaTemp"
pen.XField = "E3TimeStamp"
pen.YField = "Temperatura"
pen.Color = 32768                ' green
' No Connect needed for historic — call UpdateData when ready:
chart.Queries.UpdateData
chart.LoadData                   ' 🔴 OBRIGATÓRIO: sem LoadData após UpdateData, NADA plota (falha silenciosa)
```

> 🔴 **Histórico: `UpdateData` sozinho NÃO desenha nada.** Após `chart.Queries.UpdateData` chame **`chart.LoadData`** ou os dados não aparecem (sem erro). Ver exemplo "Historic snapshot" abaixo.

---

## Configuring a pen — mixed (real-time + historic)

```vb
pen.DataSourceType = 2           ' 2 = Pena Mista
pen.YLink = "Dados.Temperatura.Value"
pen.QueryName = "ConsultaTemp"
pen.XField = "E3TimeStamp"
pen.YField = "Temperatura"
pen.Connect
```

`Disconnect` on a mixed pen removes only the **real-time** portion, keeping the historic part visible. `Connect` re-attaches.

---

## All confirmed enums

### `DispChartPen.PenType`

| Value | Constant | Drawing |
|-------|----------|---------|
| `0` | `stLines` | Lines (default) |
| `1` | `stPoints` | Points only |
| `2` | `stLinePoints` | Line + points |
| `3` | `stSolid` | Filled area |

### `DispChartPen.PenLineStyle`

| Value | Constant | Style |
|-------|----------|-------|
| `0` | `LsSolid` | Solid (default) |
| `1` | `LsDash` | Dashed |
| `2` | `LsDot` | Dotted |
| `3` | `LsDashDot` | Dash-dot |
| `4` | `LsDashDotDot` | Dash-dot-dot |
| `5` | `LsNull` | No line |

> **Performance:** values other than `0` combined with `Width > 1` may slow down drawing.

### `DispChartPen.DataSourceType` (`DataSourceTypes`) — ✅ via typelib: 4 valores!

| Value | Constant | Description | Properties used |
|-------|----------|-------------|------------------|
| `0` | `TYP_REALTIMEVAR` | Real-time (default) | `YLink`, `XLink` (or `UseTimeStamp=True` + `YLink`) |
| `1` | `TYP_HISTVAR` | Historic | `QueryName`, `XField`, `YField` |
| `2` | `TYP_REALHISTVAR` | Mixed (real+hist) | Both — `Disconnect()` removes real-time portion only |
| `3` | `TYP_AUTOMATIC` | **Automático** (decide RT/Hist conforme contexto) | `YLink` = o mesmo `Link` do campo do Hist — sem consulta |

> 🟢 **Pena automática (`3`) validada:** `DataSourceType = 3` + `YLink` igual ao `Link` do campo do Hist trouxe histórico **e** tempo real sem configurar consulta (medido em E3 x64 7.0.633, 08/10/2026). Prova do casamento no log: *"Variable 'X' from source 'Banco' (DBServer) registered"*.

> ⚠️ via typelib: existe o valor **`3` (Automatic)** que a skill não listava. Também: `EnumTimeUnit` (usado em `SetRealTimePeriod`/`SetTickSpacing`) = Sec0/Min1/Hor2/Dias3/Sem4/Mês5/Ano6.

### `E3Chart.ChartType` (`EnumE3ChartType`)

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `CS_XY` | XY plot (X from a tag/field) |
| `1` | `CS_YTIME` | Y vs. time |
| `2` | `CS_YINSTANT` | Y vs. instant (real-time) |

### `E3Chart.RenderQuality` (`ERenderQuality`)

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `rqDefault` | Picks the default automatically |
| `1` | `rqNormal` | GDI (old/fast mode) |
| `2` | `rqHighQuality` | GDI+ (new/high-quality mode) |

### `Axis.ScaleType`

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `atNumberScale` | Numeric scale (default) — set via `SetMinMax(min,max)` |
| `1` | `atLastPeriod` | Real-time period — set via `SetRealTimePeriod(Times, TimeUnit)` |
| `2` | `atPeriod` | Historic time interval — set via `SetHistoricPeriod(begin, end)` |

The `Set*Period` methods automatically change `ScaleType` to the corresponding value. Changing `ScaleType` back reuses the last values set in each method.

### `Axis.Position`

| Value | Constant | Position |
|-------|----------|----------|
| `0` | `axpLeft` | Left of plot area |
| `1` | `axpRight` | Right (default) |
| `2` | `axpTop` | Top |
| `3` | `axpBottom` | Bottom |

### `Axis.GridStyle`

| Value | Style |
|-------|-------|
| `0` | Solid |
| `1` | Dash |
| `2` | Dot (default) |
| `3` | Dash-dot |
| `4` | Dash-dot-dot |
| `5` | Invisible |

### `Legend.LegendPos`

| Value | Constant | Position |
|-------|----------|----------|
| `0` | `lgTop` | Top |
| `1` | `lgLeft` | Left |
| `2` | `lgBottom` | Bottom (default) |
| `3` | `lgRight` | Right |

> 💡 **Trend COMPACTO / de rodapé (sparkline):** num E3Chart pequeno (ex.: rodapé de sinótico) a "moldura" (legenda + grade) come o espaço e a linha quase some. Visual limpo: **`chart.Legend.Visible = False`** (esconde a legenda — validado 7.0.551, Err=0) + grade OFF **por eixo** com **`chart.Axes.VerAxis.ShowGrid = False`** e **`chart.Axes.HorAxis.ShowGrid = False`** (validado 7.0.551, Err=0). 🔴 **NÃO use `GridStyle = 0` p/ esconder a grade** — `GridStyle=0` é **SOLID** (linha cheia!); o que liga/desliga as linhas é o booleano **`ShowGrid`** por eixo (`GridStyle` só escolhe o estilo *quando* `ShowGrid=True`; alternativa de ocultar é `GridStyle=5`=INVISIBLE). Tamanho via `X`/`Y`/`Width`/`Height` (objeto de tela normal). ⚠️ Se os trends parecem "pequenos/cortados", cheque um **`E3Alarm` largura-cheia no rodapé SOBREPONDO** o gráfico — mova-o p/ baixo (e `Screen.Height` é editável por script p/ ganhar espaço). Ver `elipse-screen-objects`. **Título, escala e rótulos: ver a seção "Trend tempo-real — título / grade / escala Y" abaixo.**

### `E3Chart.MouseMode`

| Value | Constant | Behavior |
|-------|----------|----------|
| `0` | `MouseModeZoom` | Click-drag to define a zoom box |
| `1` | `MouseModePan` | Drag to pan in any direction |
| `2` | `MouseModePanH` | Drag to pan horizontally only |
| `3` | `MouseModeSearch` | Search nearest point (default) |
| `4` | `MouseModeCursors` | Interval cursors (paired cursor mode) |

### `E3Chart.CursorSearchStyle`

| Value | Constant | How the cursor snaps |
|-------|----------|----------------------|
| `0` | `PointNearest` | Nearest existing data point (default) |
| `1` | `LinearInterpolation` | Interpolated point on the line |
| `2` | `PointPrevious` | Previous data point |

### `FitStyle` parameter — for `FitAll([FitStyle])` and `FitPen(Pen, [FitStyle])`

| Value | Effect |
|-------|--------|
| `0` | Fit both axes (default) |
| `1` | Fit vertical axis only |
| `2` | Fit horizontal axis only |

---

## Legend columns — 22 numeric IDs

When using `Legend.InsertColumn(Col, Index)` (Col = ID abaixo, Index = posição) or `RemoveColumn(Col)`, pass one of these IDs:

| ID | Name | Shows |
|----|------|-------|
| 0 | `Name` | Pen name |
| 1 | `TagX` | X-tag name |
| 2 | `TagY` | Y-tag name |
| 3 | `TagXValue` | X-tag current value (Search mode) |
| 4 | `TagYValue` | Y-tag current value (Search mode) |
| 5 | `Description` | Pen's `DocString` |
| 6 | `Color` | Pen color swatch |
| 7 | `Status` | Pen status |
| 8 | `ScaleX` | X scale name |
| 9 | `ScaleY` | Y scale name |
| 10 | `AverageY` | Y average over interval |
| 11 | `MinY` | Y minimum over interval |
| 12 | `MaxY` | Y maximum over interval |
| 13 | `XBegin` | Begin cursor X position |
| 14 | `XEnd` | End cursor X position |
| 15 | `DiffX` | Difference between cursors |
| 16 | `DiffY` | Y difference (interpolated) |
| 17 | `YBegin` | Y at begin cursor |
| 18 | `YEnd` | Y at end cursor |
| 19 | `EU` | Engineering unit |
| 20 | `ScaleYMax` | Y axis max |
| 21 | `ScaleYMin` | Y axis min |

```vb
chart.Legend.InsertColumn 0, 0    ' add Name column na posicao 0
chart.Legend.InsertColumn 6, 1    ' add Color column na posicao 1
chart.Legend.InsertColumn 10, 2   ' add AverageY column na posicao 2
chart.Legend.RemoveColumn 7      ' remove Status column
```

---

## DispChartPen — complete property reference

### Identity & appearance
| Property | Meaning |
|----------|---------|
| `Name` | Pen name (unique within chart) |
| `DocString` | Description (visible in legend if `Description` column added) |
| `Color` | Pen color (Elipse decimal) |
| `BkColor` | Pen background color |
| `Width` | Line width (pixels) |
| `Visible` | Show/hide |
| `EU` | Engineering unit displayed in legend |

### Data source
| Property | Meaning |
|----------|---------|
| `DataSourceType` | 0/1/2/3 — real-time / historic / mixed / automatic (see enum above) |
| `YLink` | Path to Y-axis source tag (real-time) |
| `XLink` | Path to X-axis source tag (real-time, when `UseTimeStamp = False`) |
| `UseTimeStamp` | If True, use Y-tag's timestamp as X (typical for time series) |
| `QueryName` | Name of query in chart's `Queries` (historic) |
| `XField` / `YField` | Column names in the query (historic) |
| `AutoQuery` | Auto-execute query on chart open |
| `BufferSize` | Real-time buffer size |
| `ScanValue` | Scan interval for the pen |

### Style
| Property | Meaning |
|----------|---------|
| `PenType` | 0/1/2/3 — Lines/Points/LinePoints/Solid |
| `PenLineStyle` | 0..5 — line dash style |
| `PenPointStyle` | Point marker style |
| `HorDataSource`, `VerDataSource` | Alternative data source paths |

### Limits and bands
| Property | Meaning |
|----------|---------|
| `EnableHighLimit`, `HighLimit` | Show high limit line |
| `LimitPenColor`, `LimitPenBkColor` | Color of out-of-range portions |
| `EnableLowLimit`, `LowLimit` | Show low limit line |

### Scales
| Property | Meaning |
|----------|---------|
| `ScaleX`, `ScaleY` | Named axis to associate with |
| `UseAutomaticAxis` | If True, use chart's `AutoAxis` instead of named scales |

### Statistics
| Property | Meaning |
|----------|---------|
| `AverageY`, `MaxY`, `MinY`, `XMaxY`, `XMinY` | Read-only computed stats |
| `ShowAverage`, `ShowMinMax`, `ShowBadPoints` | Toggle display. **`ShowBadPoints = False`** não plota os pontos de qualidade ruim, e a linha não liga através deles. **Na parte histórica** isso só funciona se a Consulta trouxer o campo `<campo>_quality` (manual, `idispchartpen showbadpoints`). Útil para esconder registros ruins já gravados pelo Hist (ver `elipse-historian-hist`). |

### Gap handling
| Property | Meaning |
|----------|---------|
| `MaxGapTime` | Max gap between points before considered "broken" |
| `MaxGapTimeColor`, `MaxGapTimeStyle` | Visual for the gap |
| `HighlightMaxGapTime` | Highlight gap visually |

### Misc
| Property | Meaning |
|----------|---------|
| `EnableAutoPlotMode` | Auto-plot when value changes |
| `EnableCalc` | Enable statistic calculations |
| `DigitalData` | Treat as digital signal |
| `DataOffSet`, `DataOffSetUnit` | Shift data on X axis |
| `UsedInTimeScale` | Used by time-based scales |
| `InterpolatedBeginY`, `InterpolatedEndY` | Cursor interpolated values |

---

## DispChartPen — methods

| Method | Effect |
|--------|--------|
| `AddPoint(ValueX, ValueY, [Quality])` | Append a point manually. **3º arg = `Quality`** (WORD, default `192`=Good) — **NÃO é Timestamp**. |
| `Clear` | Remove all points |
| `Connect` | Start receiving real-time data from `YLink` / `XLink` |
| `Disconnect` | Stop real-time. **For mixed pens (DataSourceType=2), keeps historic portion** |
| `GetCursorPos` | Read current cursor position |
| `SetCursorPos(X, [Range=-1])` | Move cursor to X. **Returns `Boolean`**; optional `Range` (default `-1`) limits the search window. Confirmado via typelib. |
| `GetPoint(Index)` | Read a specific point |

---

## E3Chart — properties and methods

### Methods
| Method | Effect |
|--------|--------|
| `ClearPenMarks` | Clear any markings |
| `CopyConfig(SourceChart, [Flags])` | Load config/data from another E3Chart. `Flags` is an optional VARIANT. |
| `ResetConfig([Flags])` | Remove all settings, roll the chart back to initial state. `Flags` is an optional VARIANT. |
| `FitAll([FitStyle])` | Fit all pens (FitStyle: 0=both axes, 1=vertical only, 2=horizontal only) |
| `FitPen(Pen, [FitStyle])` | Fit specific pen (same FitStyle enum as `FitAll`) |
| `LoadData` | Load historic data into the chart |
| `ShowCursors` | Show differential cursors |
| `ZoomIn`, `ZoomOut` | Zoom controls |

### Key properties
| Category | Properties |
|----------|------------|
| **Sub-collections** | `Axes`, `Pens`, `Legend`, `Queries` |
| **Mouse** | `MouseMode` (0..4), `CursorSearchStyle` (0..2), `ShowPopupMenu` |
| **Title** | `Title`, `TitleColor`, `TitleFont`, `ShowTitle`, `HorAxisTitle`, `VerAxisTitle` |
| **Scale & grid** | `HorScaleBegin/End/Format`, `HorMinorTicks`, `HorTickUnit`, `HorGrid`, `HorGridColor` (and `Ver*` analogs) |
| **Display** | `BackColor`, `ForeColor`, `GridBkColor`, `ScaleFont`, `Padding`, `RefreshTime`, `RenderQuality`, `TimeSpan` |
| **Visible scales** | `ShowBottomScale`, `ShowLeftScale`, `ShowRightScale`, `ShowTopScale`, `ShowBackground`, `ShowBorder`, `ShowGridBackground` |
| **Cursors** | `CursorBegin`, `CursorEnd`, `CursorColor`, `CursorLineStyle`, `CursorLineWidth` |

### Events
| Event | When fires |
|-------|------------|
| `OnCursorChange` | User moves a cursor |
| `OnLegendClick(Row, Col, RowData)` | User clicks the legend (params: linha/coluna clicada + RowData) — **tem 3 argumentos** |
| `OnQueryFinish` | A historic query completes |

### `Cursor` (ChartCursor object — `IChartCursor`)

The chart exposes a single `Cursor` object configuring the differential/search cursor behavior. Confirmado via typelib.

| Property | Meaning |
|----------|---------|
| `Type` (`CursorType`) | `0` = `SelectedPen` (cursor on the selected pen), `1` = `AllPens` (cursor across all pens) |
| `SearchStyle` | Same `CursorSearchStyle` enum as the chart (0=PointNearest / 1=LinearInterpolation / 2=PointPrevious) |
| `Active` | `Boolean` — whether the cursor is active |

---

## Axis — properties and methods

### Methods
| Method | Effect |
|--------|--------|
| `SetMinMax(min, max)` | Set fixed numeric scale (forces `ScaleType=0`) |
| `GetMinMax` | Read current min/max |
| `SetRealTimePeriod(Times, TimeUnit)` | Set real-time scale window (forces `ScaleType=1`). **Dois parâmetros** (manual, `iaxis setrealtimeperiod`): `Times` na unidade `TimeUnit` do `EnumTimeUnit` (0=s, 1=min, 2=h, 3=dias, 4=semanas, 5=meses, 6=anos). Ex.: `HorAxis.SetRealTimePeriod 24, 2` = 24 h (`TimeSpan` = 86400 s). |
| `GetRealTimePeriod` | Read |
| `SetHistoricPeriod(begin, end)` | Set historic time window (forces `ScaleType=2`) |
| `GetHistoricPeriod` | Read |
| `SetTickSpacing(spacing)` | Set tick spacing |
| `GetTickSpacing` | Read |

### Key properties
| Category | Properties |
|----------|------------|
| **Identity** | `Name`, `Title`, `UsePenEUAsTitle`, `Visible`, `Format` |
| **Layout** | `Position` (0..3), `Inverse`, `Mirror` |
| **Scale** | `ScaleType` (0..2), `MinorTicks` |
| **Grid** | `ShowGrid`, `GridColor`, `GridStyle` (0..5) |
| **Color** | `Color`, `EnableScaleColor`, `EnableTextColor` |
| **Normal band** (visual annotation of "good range") | `NormalBandVisible`, `NormalBandColor`, `NormalBandLowValue`, `NormalBandHighValue` |
| **Reference line** | `ReferenceLineVisible`, `ReferenceLineColor`, `ReferenceLineStyle`, `ReferenceLineValue`, `ReferenceLineWidth` |

### Shortcuts via `AxisCollection`

```vb
chart.Axes.HorAxis.SetMinMax 0, 100        ' == chart.Axes.Item(0) == chart.Axes.Item("EixoHorizontal")
chart.Axes.VerAxis.GridColor = 8421504     ' == chart.Axes.Item(1) == chart.Axes.Item("EixoVertical")
chart.Axes.AutoAxis.Format = "0.00"        ' == chart.Axes.Item(2) == chart.Axes.Item("EixoAutomatico")
```

Custom axes (created via `AddAxis(name)`) must be accessed by name with `Item`.

### `AxisCollection` — methods reference

| Method | Behavior |
|--------|----------|
| `AddAxis(AxisName)` | Adds a new axis. **Empty string** → name auto-generated. **Duplicate name** → error message. |
| `Item(Index)` | Returns an axis by numeric index (`0`=Hor, `1`=Ver, `2`=Auto, then user axes) or by name. |
| `Remove(Index)` | Removes by index or name. **Indices 0/1/2 cannot be removed** — attempting raises an error. |
| `Count` | Total axes — **includes the 3 default ones**. |

### `DispPenCollection` — methods reference

| Method | Behavior |
|--------|----------|
| `AddPen(PenName)` | Adds a new pen and returns it. **Empty string** → name auto-generated. **Duplicate name** → name is auto-incremented (no error). |
| `Item(Index)` | Returns a pen by **0-indexed** numeric index or by name. |
| `Remove(Index)` | Removes a pen by index or name. |
| `ChangePenPos(Source, Dest)` | Reorders draw stacking. **`Source` and `Dest` are 1-indexed** (different from `Item`!). Common use case: an area pen (`PenType=3 stSolid`) is hiding a line pen drawn underneath — invert their draw order. |
| `SetCursorPos(X, [Range=-1])` | Equivalent to calling `SetCursorPos` on every pen in the collection. **Returns `Boolean`**; optional `Range` (default `-1`). Confirmado via typelib. |
| `Count` | Total pen count (read-only). |

```vb
' Move pen at draw position 1 to draw position 2 (1-indexed):
chart.Pens.ChangePenPos 1, 2
```

---

## Legend — properties and methods

### Methods
| Method | Effect |
|--------|--------|
| `InsertColumn(Col, Index)` | Add a column by its numeric ID (0..21) **na posição `Index`** — 2 args (: `InsertColumn(Col, Index)`). |
| `RemoveColumn(Col)` | Remove by numeric ID (1 arg) |
| `ChangeColumnPos(Col, NewPos)` | Reorder |
| `Item(Index)` | Access `LegendColumn` |

### Key properties
| Category | Properties |
|----------|------------|
| **Appearance** | `BackColor`, `BorderStyle` (0..4), `Font`, `TextColor`, `EnableTextColor`, `ShowBackground` |
| **Position & size** | `LegendPos` (0..3), `Size` |
| **Header** | `ShowHeader`, `HeaderBackColor`, `HeaderBorderStyle` (0..4), `HeaderTextColor` |
| **Pen filter** | `ShowAllPens` (True ignores pen `Visible`, shows all) |

### `Legend.BorderStyle` and `Legend.HeaderBorderStyle` enum

Both properties share the same set of values:

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `lbsFlat` | Flat border |
| `1` | `lbsRaised` | Highlight upper-left + shadow lower-right (raised look) |
| `2` | `lbsSunken` | Shadow upper-left + highlight lower-right — **default** (sunken look) |
| `3` | `lbsEtched` | Engraved-looking border around the edge |
| `4` | `lbsBump` | Bump at lower-right + flat upper-left |

### LegendColumn properties (each column)

`Caption`, `Column` (numeric ID), `Format`, `Index`, `Name`, `TextAlign` (enum — see below), `Width`

### `LegendColumn.TextAlign` enum (`TextAlignStyles`)

> ⚠️ **Different ordering from most alignment enums** — here `Right=1`, `Center=2` (NOT Center=1/Right=2). Confirmado via typelib.

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `taLeft` | Left |
| `1` | `taRight` | Right |
| `2` | `taCenter` | Center |

---

## Complete example — runtime trend with 4 pens

```vb
Sub Tela_OnPreShow(arg)
    Dim chart, pen, n, colors
    Set chart = Screen.Item("E3Chart1")

    ' Configure chart
    chart.BackColor = 0                    ' black background
    chart.TitleColor = 16777215            ' white title
    chart.Title = "Niveis dos Tanques"
    chart.MouseMode = 3                    ' Search mode
    chart.TimeSpan = 60                    ' 60s window

    ' Pen colors
    colors = Array(255, 32768, 16711680, 65535)  ' red, green, blue, yellow

    ' Add 4 pens
    For n = 1 To 4
        Set pen = chart.Pens.AddPen("PenaNivel" & n)
        pen.DataSourceType = 0             ' real-time
        pen.YLink = "Dados.Nivel" & n & ".Value"
        pen.UseTimeStamp = True
        pen.Color = colors(n - 1)
        pen.Width = 2
        pen.PenType = 0                    ' lines
        pen.EU = "%"
        pen.Connect
    Next

    ' Configure vertical axis
    chart.Axes.VerAxis.SetMinMax 0, 100
    chart.Axes.VerAxis.Title = "Nivel (%)"

    ' Customize legend
    chart.Legend.LegendPos = 3             ' right
    chart.Legend.InsertColumn 6, 0         ' Color (posicao 0)
    chart.Legend.InsertColumn 0, 1         ' Name (posicao 1)
    chart.Legend.InsertColumn 4, 2         ' Y current value (posicao 2)
End Sub
```

---

## Trend tempo-real — título / grade / escala Y (verificado no 7.0.551)

Receita correta para um trend de **tempo-real** bem enquadrado (validada empiricamente — app com 4 trends):

```vb
Set c = Screen.Item("trend_x")           ' ou tela.Item(...) em design-time

' 1) TÍTULO nativo do chart (ShowTitle nasce FALSE!)
c.ShowTitle = True
c.Title     = "Temperatura (C)"          ' o texto fica em Title; ShowTitle só liga/desliga
' c.TitleFont.Size = 8                    ' opcional, compacto p/ chart pequeno

' 2) GRADE off — por EIXO (ShowGrid é booleano do IAxis, NÃO do chart)
c.Axes.VerAxis.ShowGrid = False
c.Axes.HorAxis.ShowGrid = False

' 3) ESCALA Y fixa — VerScaleBegin/End são do CHART (não do eixo) e INVERTIDOS:
'    VerScaleBegin = topo (MÁX) ; VerScaleEnd = base (MÍN)
c.VerScaleBegin = 1800                    ' máx (topo)
c.VerScaleEnd   = 0                       ' mín (base)
'    equivalente no eixo (ordem natural min,max): c.Axes.VerAxis.SetMinMax 0, 1800

' 4) RÓTULOS numéricos do eixo Y aparecem SÓ com os dois:
c.ShowLeftScale        = True             ' mostra a escala à esquerda (chart-level)
c.Axes.VerAxis.Visible = True             ' eixo vertical visível
```

🔴 **Gotchas confirmados:**

1. **`ShowTitle` nasce `False`** (dispid 138). O título só aparece com `ShowTitle=True`; o **texto** fica em `Title` (dispid 139) — props distintas. `TitleColor` é RGB; `TitleFont` é objeto (.Name/.Size/.Bold). Não existe sub-objeto `Title` nem `ShowLegend` (legenda on/off = `Legend.Visible`).
2. **`ShowGrid` é POR EIXO** (`IAxis`, default False), não do chart. Esconder grade = `Axes.VerAxis.ShowGrid=False` + `Axes.HorAxis.ShowGrid=False`. 🔴 **`GridStyle=0` NÃO esconde — é SOLID**; `GridStyle` só vale quando `ShowGrid=True` (5=INVISIBLE também oculta). O `HorGrid`/`VerGrid` do chart setam só o *estilo* (cross-wired ao eixo oposto), nunca o `ShowGrid`.
3. **`VerScaleBegin`/`VerScaleEnd` são props do CHART (não do eixo) e INVERTIDOS:** `VerScaleBegin`=limite de CIMA (máx), `VerScaleEnd`=limite de BAIXO (mín). (`HorScaleBegin`=esq / `HorScaleEnd`=dir, normais.) No objeto eixo o equivalente é o **método** `IAxis.SetMinMax(min, max)` — `IAxis` NÃO tem props ScaleBegin/ScaleEnd.
4. **NÃO existe propriedade de auto-escala** (`AutoScale`/`EnableAutoScale`/`ScaleMode` não existem no type library — grep confirma). Escrever `VerScaleBegin/End` é o OPOSTO de auto-escala (fixa) e não liga/desliga flag nenhuma. Auto-escala só existe como os métodos one-shot `FitAll`/`FitPen` e o `AutoAxis` (EU-based, via `pen.UseAutomaticAxis=True`).
5. **🔴 `FitAll`/`FitPen` são "fit" de UMA vez (snapshot) — NUNCA chame em `OnShow`/`OnStartRunning`.** No load o buffer da pena está vazio → o eixo fica no default e a pena tempo-real é CORTADA/some. Para tempo-real use escala FIXA (`VerScaleBegin/End`) ou `UseAutomaticAxis`. `FitAll` só faz sentido p/ dados de CONSULTA, em `OnQueryFinish` (após os dados chegarem) ou num botão.
6. **Rótulos numéricos do eixo Y exigem `ShowLeftScale=True` + `Axes.VerAxis.Visible=True`** (empírico 7.0.551). Sem isso a escala É aplicada (VerScaleBegin/End gravam), mas NÃO há números desenhados.
7. **Rolagem do tempo-real** vem do eixo horizontal: `chart.TimeSpan = N` (segundos) ou `Axes.HorAxis.SetRealTimePeriod N, 0` — NÃO de `FitAll` nem de fixar `HorScaleBegin/End`. `VerScaleBegin/End` são ignorados se o eixo estiver em `ScaleType=atLastPeriod` (isso só vale p/ o eixo de TEMPO; o Y é sempre `atNumberScale`).
8. Pena tempo-real: tag em **`YLink`** (`DataSourceType=0`); histórica: `QueryName`+`YField`. Achar a tag de uma pena: ler `DataSourceType` primeiro, depois `YLink` (RT) ou `QueryName`/`YField` (hist).
9. **🔴 Trocar o `YLink` em runtime DESCONECTA a pena e não reconecta.** A legenda mostra o tag novo, mas a linha para até reconectar: **`pen.Connect`**, ou **`chart.LoadData`**, que reconecta todas as penas automáticas (o mesmo acontece no 1º desenho e na reconexão com o servidor). Padrão: `pen.Disconnect` → `pen.YLink = "..."` → `pen.Connect`. Recomendação de projeto (não é limitação do produto): na pena automática (`DataSourceType = 3`), **uma pena fixa por medição**, com `YLink` igual ao `Link` do campo do Hist, alternando só `Visible`, evita trocar `YLink` em runtime.
10. **Cores internas (eixos, grade, legenda, penas) NÃO aceitam associação**, porque são propriedades de subobjetos (`Axes.*`, `Legend.*`, `Pens.*`). O `CreateLink` só aceita propriedade **do próprio objeto**; caminho com ponto dá **`0x80070057`** (medido no 7.0.652 com `"Font.Size"`). Só as de 1º nível do E3Chart (ex.: `BackColor`, `GridBkColor`) são associáveis. Tema claro/escuro = script na abertura da Tela **e** num evento de usuário da Tela ligado ao tag do tema (`OpenScreen` da mesma Tela não refaz o `OnPreShow`; ver `elipse-frame-viewer-setup`).
11. **Gráfico "limpo"** (receita; as propriedades e valores existem na API, o resultado visual é gosto): `ShowBorder = False`; `BackColor` = `GridBkColor` = cor do fundo; `Axes.VerAxis.ShowGrid = True` com `GridStyle = 0` (sólido) e cor clara; `Axes.HorAxis.ShowGrid = False`; `MinorTicks = 0`; `Legend.BorderStyle = 0`; `RenderQuality = 2` (GDI+); um `DrawRect` atrás do gráfico como cartão. Data/hora na legenda: `Legend.Item(k).Format = "dd/MM/yyyy HH:mm:ss"` na coluna do valor de X.

---

## Toggle pen visibility from a button

```vb
Sub BtnPen1_Click()
    Dim pen
    Set pen = Screen.Item("E3Chart1").Pens.Item("PenaNivel1")
    pen.Visible = Not pen.Visible
End Sub
```

---

## Historic snapshot — load + display

```vb
Sub BtnHistorico_Click()
    Dim chart, pen
    Set chart = Screen.Item("E3Chart1")

    ' Switch the axis to historic mode
    chart.Axes.VerAxis.SetHistoricPeriod #2026-01-01#, #2026-01-02#

    ' Update query data and load to chart
    chart.Queries.UpdateData
    chart.LoadData
End Sub
```

---

## `OnQueryFinish` — react to query completion

```vb
Sub E3Chart1_OnQueryFinish()
    ' Query data has arrived — auto-fit all pens
    Screen.Item("E3Chart1").FitAll 1     ' vertical only
End Sub
```

---

## Programmatic creation (instance in Screen)

```vb
' From a CustomConfig (Studio context):
Set tela = Application.GetObject("TelaGrafico")
Set chart = tela.AddObject("E3Chart", True, "ChartNiveis")
chart.X = 1000 : chart.Y = 2500
chart.Width = 30000 : chart.Height = 15000

' Add pens with full config:
For n = 1 To 4
    Set pen = chart.Pens.AddPen("Pena" & n)
    pen.YLink = "Dados.Nivel" & n & ".Value"
    pen.UseTimeStamp = True
    pen.Color = Array(255, 32768, 16711680, 65535)(n-1)
Next
```
