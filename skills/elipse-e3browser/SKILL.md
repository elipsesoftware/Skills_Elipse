---
name: elipse-e3browser
description: >
  Elipse E3/Power E3Browser (DB grid ActiveX). Mostra tabelas Historian/Alarme
  via E3Query (SourceQuery). Fields (FieldCollection: Item/Remove/Count, SEM Add
  — colunas vêm da query via RetrieveE3QueryFields, chame ANTES de Requery quando
  o schema mudou). Field props incluem **Caption** (renomeia header) e
  **TextAlignment**. Enums: CursorLocation (0 Server/1 Client/2 Cached) e
  CursorType (0 Keyset/1 Static/2 Dynamic). **SortOrder/SortColumn/CurSel são
  RUNTIME-ONLY.** **DEFAULT RefreshTime=0 (manual); auto-refresh só > 1000ms
  (1..1000 = mudo).** **SourceQuery = NOME (string); nasce com filha
  Consulta1 VAZIA.** Fonts só design-time. Triggers: "E3Browser", "FieldCollection", "SourceQuery",
  "RetrieveE3QueryFields", "Requery", "OnDrawRow", "OnFormatCell",
  "GetColumnValue", "GridLinesType", "SortColumn", "SortOrder", "RefreshTime",
  "AllowHeaderSort", "KeyPress", "KeyDown", "KeyUp", "Click", "DblClick",
  "MouseMove", "MouseDown", "MouseUp", "CursorLocation", "CursorType", "Caption",
  "TextAlignment".
---

# Elipse E3 / Power — E3Browser (Database Grid Object)

The E3Browser is the standard ActiveX grid for displaying data from a database — typically Historian rows, Alarm/Event history, or any custom SQL query. It always pairs with an E3Query object that defines what data to fetch.

> **Companion skills:**
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md) — for trending data; E3Browser shows it as a table.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — decimal color values for `GridBkColor`, `FixedBkColor`, `TextColor`, etc.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts in `OnDrawRow`, `OnFormatCell`, button events that call `Refresh`/`Requery`.
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — opening a screen that contains the E3Browser.

---

## Structure

```
E3Browser                          ActiveX root (in a Screen)
  ├── Fields (FieldCollection)     Item, Remove, Count — NO Add (use RetrieveE3QueryFields)
  │     └── Field                  one column — BkColor, Color, Format, Name, Visible, Width
  ├── Consulta1 (E3Query)          🔴 auto-created child (empty DataSource) when the browser is created by script
  └── SourceQuery                  NAME (string) of the E3Query that supplies data
```

> 🔴 **Medido no 7.0.649 (design-time, `/runscript`):** `tela.AddObject("E3Browser", …)` cria o browser **já com uma
> E3Query filha chamada `Consulta1`, de DataSource vazio** (`browser.Count = 1`). Se a consulta da Tela também se
> chamar `Consulta1`, o `SourceQuery = "Consulta1"` resolve para a **filha vazia**: no Viewer o browser fica em
> branco e o log mostra `E3QUERY Error! GetNewCallbackRowset: DataSource is empty` + `E3BROWSER (T.Browser1) Failed to
> open rowset client - error(80004005) E_FAIL` a cada segundo. Dê outro nome à consulta da Tela.
> E o `SourceQuery` recebe o **nome** da consulta (string): `Set browser.SourceQuery = <objeto E3Query>` dá
> **`0xD Type mismatch`**.

**Key rule:** `Fields` is populated from `SourceQuery`. You can edit a field's appearance (`BkColor`, `Color`, `Width`, etc.) and remove a field, but to **add** a column you must add it to the query and then call `RetrieveE3QueryFields()` to pull the new schema.

> 🔴 **A query precisa ser LOCAL à tela (ou acessível pelo viewer).** O E3Browser NÃO carrega consultas que vivem no servidor — escolha o local da E3Query já na hora de montar o binding, senão falha na execução. Ver Notes & gotchas.

---

## Minimal setup — display a Historian table

```vb
Sub Tela_OnPreShow(arg)
    Dim browser
    Set browser = Screen.Item("E3Browser1")

    ' SourceQuery must be configured at design time (points to an E3Query).
    ' If the query schema didn't change, just refresh:
    browser.Requery
End Sub
```

---

## Customize columns at runtime

```vb
Sub Tela_OnPreShow(arg)
    Dim browser, f
    Set browser = Screen.Item("E3Browser1")

    ' Hide the timestamp column:
    Set f = browser.Fields.Item("E3TimeStamp")
    f.Visible = False

    ' Widen the alarm message column:
    Set f = browser.Fields.Item("Message")
    f.Width = 300

    ' Color the priority column header background:
    Set f = browser.Fields.Item("Priority")
    f.BkColor = 16770048   ' light yellow

    ' Format the value column as 2 decimals:
    Set f = browser.Fields.Item("Value")
    f.Format = "0.00"
End Sub
```

---

## Switching the source query at runtime

When the new query has **different columns**, you must refresh the schema:

```vb
Sub BtnOutraConsulta_Click()
    Dim browser
    Set browser = Screen.Item("E3Browser1")

    ' (atribuicao em RUNTIME nao medida; em design-time o SourceQuery e o NOME da consulta - ver Structure)
    Set browser.SourceQuery = Screen.Item("E3Query_Alarmes")
    browser.RetrieveE3QueryFields    ' read new field structure
    browser.Requery                  ' execute and reload
End Sub
```

If the new query has the **same columns** (just different filters/variables), `Requery` alone is enough.

---

## All confirmed enums

### `GridLinesType`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `GLNone` | No separator lines |
| `1` | `GLHorz` | Horizontal lines only |
| `2` | `GLVert` | Vertical lines only |
| `3` | `GLBoth` | Both vertical and horizontal (**default**) |

### `ColumnTextAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `taAlignLeft` | Left (**default**) |
| `1` | `taAlignCenter` | Center |
| `2` | `taAlignRight` | Right |

Setting this propagates the alignment to every field that currently shares the same alignment in the property-window field list.

### `HeaderTextAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `bhaLeft` | Left (**default**) |
| `1` | `bhaCenter` | Center |
| `2` | `bhaRight` | Right |
| `3` | `bhaFollowColumn` | Align like each column's data |

### `SortOrder` — runtime only

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `SONoSort` | No sort (**default**) — uses original query order |
| `1` | `SOAsc` | Ascending |
| `2` | `SODesc` | Descending |

### `SortColumn` — runtime only

- Default `-1` — use the order from the source query.
- Any value `< 1` **or** greater than column count → removes sorting.
- Setting the same column twice cycles its `SortOrder` through `SONoSort` → `SOAsc` → `SODesc` (simulates a header click).
- Combination `SortColumn ≤ 0` + `SortOrder = 0` returns to the query's original ordering.

### `CursorLocation` (`enumCursorLocation`)

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `clServer` | Server-side cursor |
| `1` | `clClient` | Client-side cursor |
| `2` | `clCached` | Cached cursor |

### `CursorType` (`enumCursorType`)

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `ctKeyset` | Keyset cursor |
| `1` | `ctStatic` | Static cursor |
| `2` | `ctDynamic` | Dynamic cursor |

---

## E3Browser — properties

### Header (the "fixed" row at the top)
| Property | Default | Meaning |
|----------|---------|---------|
| `FixedBkColor` | RGB(240,240,240) | Header background color |
| `FixedTextColor` | RGB(0,0,0) | Header text color |
| `FixedRowFont` | Arial | Header font (design-time only) |
| `FixedRowHeight` | 20 px | Header row height |
| `FixedColumnWidth` | 30 px | Width of the first (fixed) column |
| `HeaderTextAlignment` | `0` (bhaLeft) | Header alignment (see enum) |
| `HeaderWordWrap` | False | Wrap on space/tab/newline; truncates with ellipsis if no breakable chars |
| `AllowHeaderSort` | True | Click header to sort |

### Data area (the grid)
| Property | Default | Meaning |
|----------|---------|---------|
| `GridBkColor` | RGB(255,255,255) | Grid background |
| `GridLineColor` | RGB(192,192,192) | Line color between cells |
| `GridLinesType` | `3` (GLBoth) | Lines drawn (see enum) |
| `GridFont` | Arial | Cell font (design-time only) |
| `TextBkColor` | RGB(255,255,255) | Cell background |
| `TextColor` | RGB(0,0,0) | Cell text color |
| `RowHeight` | 20 px | Data row height |
| `ColumnWidth` | — | Default column width (pixels) |
| `ColumnTextAlignment` | `0` (taAlignLeft) | Default column alignment |

### Behavior
| Property | Default | Meaning |
|----------|---------|---------|
| `AllowColumnResize` | True | User can resize columns at runtime |
| `AllowRowResize` | True | User can resize rows at runtime |
| `SelectRow` | False | If True, click selects whole row; if False, selects a single cell |
| `RefreshTime` | 0 | Auto-refresh interval (ms). `0` = manual only. Otherwise must be > 1000. With `0`, recovery after a query error depends on the build (see Notes & gotchas). |
| `RightClickRefresh` | True | Right-click triggers `Refresh()` |
| `ShowToolbar` | True | Show the navigation toolbar at the bottom |
| `CurSel` | — | Current selected row index (runtime) |
| `SortColumn` | -1 | Sort column (see above) — **runtime only** |
| `SortOrder` | 0 | Sort direction (see enum) — **runtime only** |

### Toolbar appearance
| Property | Default | Meaning |
|----------|---------|---------|
| `ToolbarBkColor` | RGB(240,240,240) | Background |
| `ToolbarForeColor` | RGB(0,0,0) | Foreground (text) |
| `ToolbarFont` | Arial | Toolbar font (design-time only) |

### Tooltip
| Property | Default | Meaning |
|----------|---------|---------|
| `TitleTipBkColor` | RGB(255,255,225) | Cell-tooltip background |
| `TitleTipTextColor` | RGB(0,0,0) | Cell-tooltip text |

### Data binding
| Property | Meaning |
|----------|---------|
| `SourceQuery` | **Name (string)** of the E3Query that supplies data (design-time: `Set` with the object = `0xD`, measured 7.0.649). Changing schema requires `RetrieveE3QueryFields` + `Requery`. |
| `E3Query` | **Read-only** — returns the bound query object (`IDispatch`) that supplies data. Distinct from `SourceQuery` (which is the configurable link); `E3Query` is the live query reference. Confirmado via typelib. |
| `CursorLocation` | ADO-style cursor location for the recordset (see enum below). |
| `CursorType` | ADO-style cursor type for the recordset (see enum below). |
| `Fields` | Read-only `FieldCollection` (Item/Remove/Count). |

---

## E3Browser — methods

| Method | Effect |
|--------|--------|
| `AboutBox()` | Show version/copyright dialog |
| `ClearFields()` | Clear column/row formatting (visual only) |
| `GetColumnValue(Index)` | Return the value of cell `[selected row, column Index]`. **Inside `OnDrawRow`** it returns the row being drawn, not the selected row. |
| `Refresh()` | Update data without reloading config (== right-click when `RightClickRefresh=True`) |
| `Requery()` | Re-execute the query and reload the data |
| `RetrieveE3QueryFields()` | Re-read the query schema and update the field list. Returns `True` on success. **Call before `Requery` when the underlying query columns changed.** Useful when one browser must display data from different queries. |

---

## E3Browser — events

### `OnDrawRow(Selected, Row, TextColor, BackColor)`

Fires for each row being drawn.

- `Selected` — `Boolean` indicating if the row is currently selected.
- `Row` — row index being drawn.
- `TextColor`, `BackColor` — modifiable. Changes apply to the row.
- **Inside this event, `GetColumnValue(Index)` returns the row being drawn**, not the selected row — handy for conditional row coloring based on a cell value.

```vb
Sub E3Browser1_OnDrawRow(Selected, Row, TextColor, BackColor)
    ' Highlight rows where the Severity column (index 3) is "Alta":
    If GetColumnValue(3) = "Alta" Then
        BackColor = 16770507    ' light pink
        TextColor = 0           ' black
    End If
End Sub
```

### `OnFormatCell(Column, FieldName, OriginalValue, FormattedValue)`

Fires for each cell being formatted (after default formatting, before drawing). Modify `FormattedValue` to change what the user sees.

- `Column` — **0-indexed** visible column index.
- `FieldName` — name of the field (string).
- `OriginalValue` — raw value (Variant).
- `FormattedValue` — formatted value (Variant) — assigning to it replaces the displayed text.

```vb
Sub E3Browser1_OnFormatCell(Column, FieldName, OriginalValue, FormattedValue)
    If Column = 9 Then       ' Priority column
        If OriginalValue = 0 Then
            FormattedValue = "Alta"
        ElseIf OriginalValue = 1 Then
            FormattedValue = "Média"
        Else
            FormattedValue = "Baixa"
        End If
    End If
End Sub
```

### `KeyPress(KeyAscii)`

Standard ANSI key press while the browser has focus. **Does not fire** for Tab, Del, arrow keys, navigation keys, or numpad digits when NumLock is off — use `KeyDown`/`KeyUp` for those.

### `MouseMove(Button, Shift, X, Y)`

Fires while the mouse moves over the object. **Tem 4 parâmetros** (`Button`, `Shift`, `X`, `Y` em pixels) (versão anterior dizia "sem parâmetros").

### Other input events (confirmado via typelib)

Besides `KeyPress`/`MouseMove`/`OnDrawRow`/`OnFormatCell`, the E3Browser also fires the standard ActiveX input events:

| Event | Signature | When |
|-------|-----------|------|
| `KeyDown(KeyCode, Shift)` | `KeyCode` byref (short), `Shift` (short) | A key is pressed — fires for Tab/Del/arrows/navigation keys that `KeyPress` skips |
| `KeyUp(KeyCode, Shift)` | `KeyCode` byref (short), `Shift` (short) | A key is released |
| `Click()` | — | The browser is clicked |
| `DblClick()` | — | The browser is double-clicked |
| `MouseDown(Button, Shift, X, Y)` | `X`/`Y` in pixels | A mouse button is pressed |
| `MouseUp(Button, Shift, X, Y)` | `X`/`Y` in pixels | A mouse button is released |

> **Tab no `KeyDown` (`KeyCode` 9):** Tab e Shift+Tab geram um `KeyDown` por toque no E3Browser e passam o foco adiante.
> O evento roda **depois** da troca de foco. Um `SetFocus` ou `OpenScreen` dentro do script prevalece sobre ela.
> - 🕰️ **Do 7.0.687 ao 7.0.704** o Tab troca o foco sem gerar o evento no objeto: trate o `KeyCode` 9 no `KeyDown` da
>   **Tela**, que sempre o recebe. Até o 7.0.704, faça o mesmo para o Shift+Tab quando o objeto anterior for outro
>   ActiveX com janela (ex.: E3Alarm).

---

## FieldCollection — collection of columns

```
Fields (FieldCollection)
  ├── Count             total visible+invisible fields
  ├── Item(Index)       by 0-indexed numeric index or by name (string)
  └── Remove(Index)     remove a field (numeric or name) — does NOT delete from the query
```

> **No `Add` method.** New columns must be added to the source `E3Query` and then pulled in via `RetrieveE3QueryFields()`.

### Field properties (each column)

| Property | Meaning |
|----------|---------|
| `Name` | Field name (mirror of query column name) |
| `BkColor` | Column background color |
| `Color` | Column text color |
| `Width` | Column width in pixels |
| `Format` | Display format (e.g., `"0.00"`, `"dd/MM/yyyy HH:mm"`). Mesmo formatador do E3: `MM` = mês, `mm` = minuto, `HH` = 24 h; não existe `nn`. Ver `elipse-screen-objects`, Gotcha #1b. |
| `Visible` | Show/hide the column |
| `Caption` | **Texto do cabeçalho da coluna** (renomeia o header sem mexer na query) |
| `TextAlignment` | **Alinhamento da coluna** (`ColumnTextAlignment`: 0=Left/1=Center/2=Right) |

```vb
' Iterate all fields:
For Each f In Screen.Item("E3Browser1").Fields
    MsgBox f.Name & " — " & f.Width & "px"
Next
```

---

## Common patterns

### Auto-refresh every 5 seconds

> 🔴 **`RefreshTime` deve ser `0` (manual) ou `> 1000` ms.** Qualquer valor entre 1 e 1000 quebra SILENCIOSAMENTE (não atualiza, sem erro). Ver Notes & gotchas.

```vb
' Either set via property window or at runtime:
Screen.Item("E3Browser1").RefreshTime = 5000   ' must be > 1000 (1..1000 = no-op silencioso)
```

### Hide every column except a whitelist

```vb
Sub Tela_OnPreShow(arg)
    Dim f, keep
    keep = Array("E3TimeStamp", "TagName", "Value", "Quality")
    For Each f In Screen.Item("E3Browser1").Fields
        f.Visible = IsKeyMember(f.Name, keep)
    Next
End Sub

Function IsKeyMember(s, arr)
    Dim x
    For Each x In arr
        If LCase(x) = LCase(s) Then IsKeyMember = True : Exit Function
    Next
    IsKeyMember = False
End Function
```

### Export selected row to a label

```vb
Sub E3Browser1_Click()
    Dim b
    Set b = Screen.Item("E3Browser1")
    Screen.Item("lblDetalhe").Value = _
        "Linha " & b.CurSel & ": " & b.GetColumnValue(0) & " — " & b.GetColumnValue(1)
End Sub
```

### Print all field names of the bound query

```vb
Sub BtnInspeciona_Click()
    Dim b, f, msg
    Set b = Screen.Item("E3Browser1")
    msg = "Fields (" & b.Fields.Count & "):" & vbCrLf
    For Each f In b.Fields
        msg = msg & " - " & f.Name & " (Visible=" & f.Visible & ")" & vbCrLf
    Next
    MsgBox msg
End Sub
```

---

## Programmatic creation (instance in Screen)

```vb
' From a CustomConfig (Studio context):
Set tela = Application.GetObject("TelaRelatorio")
Set browser = tela.AddObject("E3Browser", True, "BrowserHistorico")
browser.X = 1000 : browser.Y = 2500
browser.Width = 30000 : browser.Height = 15000

' Bind to an existing query in the same screen (sibling of the browser) — by NAME (string);
' "Set browser.SourceQuery = <object>" gives 0xD Type mismatch (measured 7.0.649).
' Do NOT name the screen query "Consulta1": the browser is born with an empty child of that name.
browser.SourceQuery = "E3Query_Historico"
browser.RetrieveE3QueryFields

' Cosmetic tweaks:
browser.GridLinesType = 1            ' horizontal lines only
browser.SelectRow = True             ' click selects whole row
browser.RightClickRefresh = True
browser.RefreshTime = 5000
```

---

## Notes & gotchas

- A E3Browser **cannot load queries that live on the server** — the query must be local to the screen or otherwise accessible by the viewer.
- 🔴 **Browser em branco com `DataSource is empty` no log do Viewer** = o `SourceQuery` aponta para a filha `Consulta1` que o browser cria sozinho (DataSource vazio). Renomeie a consulta da Tela (ver Structure).
- 🔴 **Variável na SQL da consulta tem delimitador por TIPO** (Manual do Usuário, filtro do E3Query): `<%Var%>`
  número · `'<%Var%>'` String · **`#<%Var%>#` data**. `#DataIni#` (sem `<% %>`) **não é variável** e não funciona.
  Valor por script: `consulta.SetVariableValue "DataIni", Now - 1` (ver `elipse-e3query`).
- `QueryType` da consulta só se altera **em runtime** (no Studio dá `E_FAIL`; ver `elipse-e3query`). `AddObject` no
  próprio E3Browser cria uma **consulta filha** (o mesmo mecanismo da `Consulta1` automática acima).
- `SortColumn`, `SortOrder`, `CurSel` are **runtime-only** — don't try to set them in design-time property editor.
- `RefreshTime` must be `0` (manual) **or `> 1000` ms** — anything between 1 and 1000 will not behave as expected.
- 🔴 **Banco caiu e voltou, e o E3Browser continua vazio e "Desconectado" — comportamento por versão:**
  - **≥ 7.0.702:** com `RefreshTime = 0`, depois de um erro de consulta o E3Browser tenta de novo **sozinho** e volta em
    cerca de 3 a 11 s depois que o banco responde. Vale para queda com a Tela aberta, `Requery` com o banco fora, Viewer
    aberto com o banco já fora, troca de Tela e Domínio reiniciado. Não precisa de timer nem de `Requery` periódico.
  - **Do 6.7.49 ao 7.0.701:** com `RefreshTime = 0` ele não consultava mais depois do erro, e um `Requery` feito com o
    banco **ainda fora** não resolvia. Contorno: `RefreshTime` > 1000, trocar de Tela, ou `Requery` com o banco já de volta.
  - Medido no SQL Server e no PostgreSQL, Viewer x64 e x86 (7.0.702).
- `FixedRowFont`, `GridFont`, `ToolbarFont` are **not settable via script** — design-time only.
- Clicking a column header cycles its sort: `NoSort` → `Asc` → `Desc` → `NoSort` (and back to the query's original order at the start).
- **Borda some sem barra de rolagem — corrigido no 7.0.500.** Até o 7.0.499 o E3Browser só desenhava a borda 3D depois que alguma barra de rolagem aparecia (mesmo que por um instante) ou depois de um redimensionamento em runtime. Sem a borda, as colunas ficam ~2 px deslocadas em relação a objetos fixos da Tela ou a outro E3Browser que já tem barra. Contorno em build antigo: forçar a barra de rolagem a aparecer uma vez (ex.: deixar o browser estreito e depois restaurar o tamanho).

