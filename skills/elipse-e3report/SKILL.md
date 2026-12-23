---
name: elipse-e3report
description: >
  Elipse E3/Power E3SectionReport — banded report engine (PDF/Excel/HTML/RTF/Text + Print): Sections Header/Detail/Footer/Group* + Controls (Field, Text, Barcode...). **≥7.0.654 (entrou no 7.0.581, contrato fechado no 7.0.654): `Application.LoadReport` também no STUDIO e a estrutura é editável por script — `Sections.Item("Detail").AddItem("Label")`/RemoveItem/MoveItem + propriedades; editor aberto = 0x8004F018.** Não suportados: Font/Watermark/Picture.Image/Shape.RoundingRadius e incluir seção. Até 7.0.580: GUI-only e LoadReport só no Viewer. **Scripts internos usam VB.NET (NÃO VBScript)**, via E3ApplicationLink. Propriedade **Text** (NÃO Caption/Value), **DataField case-sensitive**, formato em **OutputFormat**. **Height do Detail = altura de cada registro**.
  Triggers: "E3SectionReport", "Relatorio", "PDF export", "PrintPreview", "FetchData", "LoadReport", "Sections AddItem", "relatorio por script", "0x8004F018", "E3ApplicationLink", "VB.NET scripts", "OutputFormat", "Section Height".
---

# Elipse E3 / Power — E3SectionReport (Relatório de Seção)

The standard banded-report engine for Elipse E3/Power. Built on the ActiveReports/Section Report model — page Header/Footer + grouped Header/Detail/Footer bands, fed by an embedded `E3Query`. Exports to **PDF, Excel (.xlsx), HTML, RTF, Text/CSV** and prints to any installed printer.

> **Companion skills:**
> - [`elipse-e3query`](../elipse-e3query/SKILL.md) — the query that drives the report data (`Query()` method returns it).
> - [`elipse-e3chart`](../elipse-e3chart/SKILL.md) — charts can be embedded as Pictures or via the dedicated Chart control.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — colors and dimensions.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts in `DataInitialize`, `FetchData`, button events that call `PrintPreview`/`Export`.
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — calling `Application.LoadReport` from a button.

---

## ⚠️ LEIA PRIMEIRO — estrutura do relatório por script (≥ 7.0.654) × GUI-only (até 7.0.580)

> **A partir do 7.0.654; medido no Power x64 7.0.656.** A superfície entrou no 7.0.581 e foi ajustada até o
> 7.0.654 — entre o 7.0.581 e o 7.0.653 ela existe, mas o contrato abaixo não está garantido.
> **Até o 7.0.580 (e na 6.9) vale o contrário:** estrutura só pelo editor e `LoadReport` só no Viewer — ver o fim desta seção.

**Superfície (Studio, E3Run e Viewer):**

```vb
Set rep = Application.LoadReport("Pasta.MeuRelatorio")   ' também: "MeuRelatorio", "[Rel Mensal]"
Set det = rep.Sections.Item("Detail")                     ' Sections: Count / Item / For Each, base 1
Set lbl = det.AddItem("Label", "Titulo")                  ' devolve o controle criado
lbl.Text = "Relatório de Temperatura"
lbl.ForeColor = RGB(255, 0, 0)                            ' cor em BGR = o RGB() do VBScript
lbl.Width = 5.5                                           ' tamanhos em cm
For Each ctl In det : nomes = nomes & ctl.Name & ";" : Next   ' a seção enumera seus controles
det.MoveItem "Titulo", 1 : det.RemoveItem "Antigo"
Application.SaveAll                                       ' no Studio: persiste no projeto
```

| Ponto | Contrato medido no 7.0.656 |
|---|---|
| Onde existe | `Application.LoadReport` no **Studio** (design-time) e no **E3Run/Viewer** (runtime). O objeto devolvido por `CreateFile(..., "Panel.E3SectionReport", ...)` também já expõe `Sections` |
| Nome | Regra de **link**: `Pasta.Rel` para relatório em pasta (o nome avulso só resolve na raiz), **colchetes OBRIGATÓRIOS em nome com espaço** (`"[Rel B]"`; sem eles dá `0x80004005`) — e em nome com acento, iniciado por dígito ou com caractere especial; em nome simples são **opcionais** (`"[RelatorioNivel]"` = `"RelatorioNivel"`, forma tradicional do manual), maiúsculas indiferentes. Inexistente, colchete sem par ou objeto que não é relatório → `0x80004005`; vazio → erro 5 |
| `AddItem(Tipo, [Nome])` | Tipos: `Label`, `Field` (= `TextBox`), `Line`, `Shape`, `Picture`, `Barcode`, `CheckBox`, `PageBreak`, sem diferenciar maiúsculas. `"Text"`, `"Chart"`, `"E3Chart"`, vazio → **erro 5**. Nome omitido ou repetido (em qualquer seção) ganha sufixo único: `Shape1`, `Dup1` |
| Seções | **Não se inclui nem remove seção**: `Sections.AddItem`/`RemoveItem` → 438. Renomear seção funciona |
| Controle | Não é coleção: `ctl.AddItem`/`ctl.Controls` → 438 e `ctl.Count` devolve -1 |
| `MoveItem` / `RemoveItem` | Por nome ou índice (base 1). Índice 0, `Count+1` ou nome inexistente → erro 5. Handle de controle removido passa a dar 438 |
| Renomear | `ctl.Name = "X"` grava e **o mesmo objeto continua válido**. Vazio, repetido, nome de seção ou de outro controle → `0x80004005` |
| Propriedades | Leitura e gravação de tudo o que a typelib anuncia, **exceto**: `Font`, `Watermark`, `Picture.Image` (mesmo DISPID do `Watermark`) e `Shape.RoundingRadius` → 438. Propriedade de outro tipo ou inexistente → 438; `Width = "abc"` → erro 5. 🔴 **Valor fora da faixa é aceito em silêncio e lido como 0** (`Alignment = 99`, `Width = -5`) — valide antes de gravar |
| Editor aberto | Com o relatório aberto no editor do Studio, `AddItem`/`RemoveItem`/`MoveItem` → **`0x8004F018`** (`E3_E_NOT_ALLOWED`) **só naquele relatório**; propriedades seguem graváveis |
| Persistência | **Studio:** a alteração vale no projeto após `SaveAll` (sobrevive a fechar e reabrir o Domínio). **Runtime (E3Run/Viewer):** altera só a instância carregada — não chega ao projeto, e **cada `LoadReport` devolve uma instância nova** (a alteração de uma não aparece na outra) |
| Exportar | `Export` sai com os controles criados/alterados por script, no Studio, no E3Run e no Viewer |
| Fora do alcance | Incluir/remover seção e editar o script VB.NET interno do relatório |

🔴 `rep.Sections(1)` **sem** `.Item` não funciona (`0x8002802B`, como nas coleções do CAD) — escreva `rep.Sections.Item(1)`.

### Até 7.0.580 (e na 6.9): GUI-only

Nesses builds a estrutura **não** é editável por script e **não há** `LoadReport` no Studio (no Studio dá `0x1B6`; teste de 2026-05-26 com
`Sections.Item("Detail").AddObject(...)` e 9 ClassNames, todas falharam). Lá vale o **padrão híbrido**: estrutura
(Sections, controles, Query) no editor visual e **uso** por script no Viewer (`LoadReport`, variáveis da Query,
`Export`/`PrintPreview`) — `elipse-project-installer` → "Path C — Hybrid". `CreateFile` cria o arquivo vazio em
qualquer build.

---

## 🎯 Nomenclatura crítica — Label × TextBox × Field

**Confusão de nomenclatura** (validada empiricamente 2026-06-09): há um **descasamento entre toolbar / default-name / classe interna / propriedade do conteúdo** que confunde quem migra de DrawString de Tela. Esclarecendo o mapeamento REAL:

| Toolbar (ícone) | Default Name (renomeie!) | **Classe interna real** | **Propriedade do conteúdo** | Para quê |
|-----------------|--------------------------|--------------------------|-------------------------------|----------|
| **Texto** (ícone "A") | `Label1`, `Label2`... | **`Panel.SectionReportText`** | **`Text`** | Texto **estático** — cabeçalhos, títulos, separadores |
| **Campo de dados** (ícone retângulo+texto) | `TextBox1`, `TextBox2`... | **`Panel.SectionReportField`** | **`DataField`** + (opcional `OutputFormat`) | Texto **vinculado a dados** — uma linha por registro da Query |

> ⚠️ **4 gotchas que confundem:**
> 1. O Default Name começa com **"Label"** ou **"TextBox"** (legado WinForms) mas a CLASSE interna é `SectionReportText` ou `SectionReportField` (Elipse) — não bate. **Sempre renomeie para nome descritivo** (`LblHdrTimeStamp`, `FldTimeStamp`).
> 2. A propriedade do conteúdo estático é **`Text`** (não `Caption` como CommandButton de MS Forms, não `Value` como DrawString de Tela). É outro engine.
> 3. O formato é **`OutputFormat`** (não `Format` como em DrawString de Tela).
> 4. **DataField é case-sensitive** e tem que bater EXATAMENTE com o nome da coluna na Query (ver SQL gerado: `[Tabela].[Coluna]`). **TextBox sem DataField** mostra o valor de `Text` default ("TextBox1") no PDF — comportamento silencioso, fácil de não notar.

```vb
' Pseudo-código (você não cria assim — é via GUI, mas ajuda entender o mapeamento):
' --- SectionReportText (texto estático, ex: cabeçalho de coluna) ---
lbl.Text      = "Data/Hora"         ' propriedade Text (NÃO Caption!)
lbl.Font.Bold = True

' --- SectionReportField (campo vinculado a dados) ---
fld.DataField    = "Nivel1"          ' nome da coluna na Query (case-sensitive!)
fld.OutputFormat = "0.0"             ' formato numérico (NÃO Format!)
fld.SummaryFunc  = 0                 ' rv2Sum (se quiser totalização)
```

### Comparação direta com DrawString de Tela (outro engine)

| Propósito | DrawString de Tela | E3SectionReport (Text) | E3SectionReport (Field) |
|-----------|-------------------|-------------------------|---------------------------|
| Texto exibido | `Value` | **`Text`** | (vem da Query via `DataField`) |
| Cor do texto | `TextColor` | `ForeColor` | `ForeColor` |
| Fonte | `Font.Name/Size/Bold` | `Font.*` | `Font.*` |
| Formato | `Format` | (não tem) | **`OutputFormat`** |
| Cor fundo | `BackColor` + `BackgroundStyle=1` | `BackColor` + `BackOpacity` (0=Opaque, 1=Transparent) | idem |
| **Unidades de posição** | **Himetric** (`1000 = 1 cm`, ~`50800` = largura padrão Tela) | **Decimais "humanos"** (cm/polegadas, `2.54 ≈ 1 in`, área útil A4 = ~17 cm) | idem |
| **Format datas/horas** | **sem contexto**: `MM` = mês, `mm` = minuto **sempre**, `HH` = 24 h, `hh` = 12 h (formatador do E3; `dd/mm/yyyy` mostra o minuto no lugar do mês, medido 7.0.699) | (não tem Format) | **`OutputFormat`** — é outro motor (ActiveReports), não o formatador do E3. Use `yyyy-MM-dd HH:mm:ss`, que não deixa dúvida entre mês e minuto. |

### 📐 Altura da Section dita a densidade do relatório

**Gotcha empírico (2026-06-09):** cada record renderizado consome **a altura INTEIRA da seção pai**. Se a `Detail` tem `Height = 8` mas os TextBoxes só ocupam `0.66`, **cada linha do relatório tem 7+ cm de espaço em branco embaixo**. Resultado: 1 registro = 1/3 de página A4, 100 registros = 30+ páginas inúteis.

**Regra prática:**
```
Section.Height ≈ max(altura dos controles internos) + 2-3 mm de respiro
```

Exemplo numérico:
- TextBoxes/Texts internos com `Height = 0.66 cm`
- `Detail.Height = 0.8 cm` (= 0.66 + 0.14 de respiro)
- Resultado: linhas densas, ~25 registros por página A4

**Ajustar a altura da Section:**
1. Clicar na faixa cinza com o nome (`Detail`, `PageHeader`, etc.)
2. Painel de Propriedades → `Height = X`
3. OU arrastar a borda inferior da Section com o mouse

> 💡 Por design do ActiveReports (base do E3SectionReport), as Sections funcionam como "moldes" — cada record da Query reproduz o conteúdo da Detail. Por isso a altura do molde dita a altura de cada linha renderizada.

### 📏 Unidades de Layout no E3SectionReport — IMPORTANTE

**Descoberta empírica 2026-06-09:** as propriedades `Left`, `Top`, `Width`, `Height` dos controles do report (Text, Field, Line, Picture, etc.) **NÃO são em Himetric** como em Tela. Usam valores decimais pequenos (entre `0` e `~20`), provavelmente centímetros.

```
Valor típico de Width em uma coluna estreita: 2.54 (= exatamente 1 polegada em cm)
Valor típico de Height de um Text/Field: 0.635 (= 0.25 polegada = ~6mm)
Largura útil A4 portrait: ~17-18 (em cm, com margens)
```

**Equivalência prática para conversão**: se você está acostumado com Tela (Himetric):
- Tela `X=1000` (1 cm) ≈ Report `Left=1.0`
- Tela `Width=7500` (7.5 cm) ≈ Report `Width=7.5`
- Divida valores de Himetric por **1000** para obter o equivalente em cm do report

> ⚠️ **Não copie posições de DrawString para SectionReport** sem dividir por 1000 — caso contrário, controles ficam fora da página (Width=7500 cm = 75 metros!).

---

## Structure

```
E3SectionReport                          report container
  ├── Layout (SectionReport)             MaxPages, PrintWidth, Watermark*
  ├── Query (embedded E3Query)           supplies the data via Query() method
  ├── Sections (banded layout)
  │     ├── ReportHeader (1x at top)     Section base + NewPage
  │     ├── PageHeader   (top of every page)
  │     ├── GroupHeader  (one per group)   DataField + RepeatStyle (5 modes)
  │     ├── Detail       (one per data row) ColumnCount/Direction/Spacing
  │     ├── GroupFooter
  │     ├── PageFooter
  │     └── ReportFooter (1x at bottom)
  ├── Controls (in any section)
  │     ├── Field (=TextBox)  data-bound text (DataField + SummaryFunc/Type) — classe Panel.SectionReportField
  │     ├── Text              static text (prop **`Text`**) — classe **`SectionReportText`** (NÃO existe "Label"/"Caption")
  │     ├── Picture           Image (BMP/JPG/PNG/GIF/EMF/WMF/ICO/TIF/CUR)
  │     ├── Shape             Rectangle / Ellipse / RoundRect
  │     ├── Line              decorative line
  │     ├── Barcode           ~60 styles 0-79 (Code39, EAN, UPC, Code128, QRCode, DataMatrix, PDF417...)
  │     ├── CheckBox          Checked + Text + CheckAlignment
  │     └── PageBreak         forces a new page
  └── ExportFilters (per format)
        ├── PDF: OwnerPassword, UserPassword, UserPermissions (bitmask)
        ├── Excel: XLSFileFormat, MultiSheet, CellMerging, ...
        ├── HTML: MultiPage, Title, TrimVerticalSpace
        ├── RTF (Word): EnableShapes, Pagination
        └── Text: PageDelimiter, TextDelimiter
```

> Reports live as separate files under the project and are opened on demand with `Application.LoadReport("ReportName")`. The name follows the **link rule**: `Folder.Report` inside a folder, square brackets **required** when the name has a space (`"[Report Name]"`), an accent, a leading digit or a special character, and **optional** otherwise (`"[RelatorioNivel]"` = `"RelatorioNivel"`, as in the examples below) — measured on 7.0.656, see "LEIA PRIMEIRO".

---

## 🕰️ `LoadReport` no Studio — só a partir do 7.0.581 (contrato fechado no 7.0.654)

Até o **7.0.580** (e na 6.9), `Application.LoadReport` **não existe** no Studio design-time: dá `0x1B6` com ou sem
colchetes (teste de 2026-05-26), e `Application.GetObject("RelatorioX")` dá `0x80004005` — relatório não é resolvido
pelo `GetObject` em nenhum build, tem acessor próprio. A partir do **7.0.581** o `LoadReport` existe no Studio e a
estrutura é editável por script — contrato, válido desde o 7.0.654, em "LEIA PRIMEIRO".

---

## Quick start — open and preview a report

> 🔴 **`PrintPreview` exige `LoadReport` do lado VIEWER (`Application.LoadReport`).** Reports obtidos via `[?Server]`/server-side `.LoadReport` **NÃO conseguem preview** — falha silenciosa sem erro claro. Ver "Notes & gotchas" abaixo.

```vb
Sub BtnRelatorio_Click()
    Dim report
    Set report = Application.LoadReport("[RelatorioNivel]")

    ' Optionally set query variables BEFORE preview:
    report.Query.SetVariableValue "DataIni", DateAdd("d", -1, Now)
    report.Query.SetVariableValue "DataFim", Now

    report.PrintPreview()           ' opens the preview window
End Sub
```

`PrintPreview` returns `True` on success, `False` if the user clicked Cancel or an error occurred.

---

## Quick start — silent PDF export to disk

```vb
Sub BtnExportarPDF_Click()
    Dim report, filtro
    Set report = Application.LoadReport("[RelatorioNivel]")

    ' Tune the PDF filter BEFORE Export:
    Set filtro = report.GetExportFilter("PDF")
    filtro.OwnerPassword   = "admin123"        ' optional
    filtro.UserPassword    = ""                ' no user password
    filtro.UserPermissions = 4 + 16            ' Print + Copy

    report.Export "PDF", "C:\Relatorios\Nivel_" & _
                  E3Format(Now, "yyyyMMdd_HHmmss") & ".pdf", False
End Sub
```

`Export(ExportFormat, [ExportFileName], [ShowSaveDlg])`:
- `ExportFormat` — `"PDF"` (default), `"Excel"`, `"HTML"`, `"RTF"`, `"Text"`
- `ExportFileName` — if omitted, saved to Domain folder with default name
- `ShowSaveDlg` — show the "Save As" dialog (default `False`)

> **Tip:** Text export accepts `.txt` or `.csv` extension. CSV is best for importing into spreadsheets.

---

## Quick start — direct print

```vb
Sub BtnImprimir_Click()
    Dim report
    Set report = Application.LoadReport("[RelatorioNivel]")
    report.Print False           ' False = skip printer-selection dialog
End Sub
```

`Print([vbShowPrintDialog])` — if omitted/False, prints to the OS default printer.

---

## All confirmed enums

### `PreviewViewType`

| Value | Constant | Meaning |
|-------|----------|---------|
| `0` | `rv2SinglePage` | One page at a time (**default**) |
| `1` | `rv2Multipage` | Grid of `MultipageCols × MultipageRows` (Cols 1..5, Rows 1..4) |
| `2` | `rv2Continuous` | All pages, no page breaks |

### `ZoomLevel` — tipo `float` (via typelib, interface `IE3SectionReport`)

`ZoomLevel` é **`float`** (não inteiro): o valor é a porcentagem de zoom.

| Value | Meaning |
|-------|---------|
| `10..800` | Zoom percentage (**default 100**) |
| `-1` | Fit to report width |
| `-2` | Fit to page width |

> No `IE3SectionReport` (novo) também: `ShowSidebar` (bool), `DisablePrintButton` (bool), `MultipageCols`/`MultipageRows` (short).

### `NewPage` / `NewColumn` (all sections)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2NoNew` | No break |
| `1` | `rv2Before` | Break **before** printing the section |
| `2` | `rv2After` | Break **after** printing the section |
| `3` | `rv2BeforeAfter` | Break both before and after |

> ⚠️: a sequência é **`0/1/2/3`** (`After=2`, `BeforeAfter=3`). NÃO existe valor `4`, e o valor `2` É usado (= After).

### `Detail.ColumnDirection`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2DownAcross` | Fill column top→bottom, then move right (**default**) |
| `1` | `rv2AcrossDown` | Fill row right→left, then move down |

### `GroupHeader.RepeatStyle`

| Value | Constant | When the group header repeats |
|-------|----------|-------------------------------|
| `0` | `rv2NoRepeat` | Never (**default**) |
| `1` | `rv2OnPage` | At the top of every page |
| `2` | `rv2OnColumn` | At the top of every column |
| `3` | `rv2RepeatAll` | Top of page with all related objects |
| `4` | `rv2OnPageIncludeNoDetail` | Top of page, ignoring Detail layout |

### `Watermark` enums

| Property | Values |
|----------|--------|
| `WatermarkAlignment` | 0=TopLeft, 1=TopRight, 2=Center (**default**), 3=BottomLeft, 4=BottomRight |
| `WatermarkSizeMode` | 0=Clip (original size), 1=Stretch (fill page), 2=Zoom (proportional fill) |
| `WatermarkPrintOnPages` | string like `"1, 5-8, 9, 10-15"` |

### `Field.Alignment` (also Barcode, Text)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2Left` | Left (**default**) |
| `1` | `rv2Center` | Center |
| `2` | `rv2Right` | Right |
| `3` | `rv2Justify` | Justified |

### `Field.VerticalAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2Top` | Top (**default**) |
| `1` | `rv2Middle` | Middle |
| `2` | `rv2Bottom` | Bottom |

### `Field.WrapMode`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2NoWrap` | No wrap |
| `1` | `rv2WordWrap` | Wrap on word boundaries (**default**) |
| `2` | `rv2CharWrap` | Wrap on character boundaries |

### `BackOpacity` (all objects)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2Opaque` | Opaque fill (Shape default; everything else: transparent) |
| `1` | `rv2Transparent` | Transparent (**default** for most controls) |

### `LineStyle` (Line, Picture, Shape)

| Value | Constant | Style |
|-------|----------|-------|
| `0` | `rv2NoBorder` | No border (default for Picture) |
| `1` | `rv2Solid` | Solid (default for Line & Shape) |
| `2` | `rv2Dashed` | Dashed |
| `3` | `rv2Dot` | Dotted |
| `4` | `rv2DashDot` | Dash-dot |
| `5` | `rv2DashDotDot` | Dash-dot-dot |
| `6` | `rv2Double` | Double width |

### `Picture.SizeMode`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2Clip` | Original size, clipped (**default**) |
| `1` | `rv2Stretch` | Stretch to fill |
| `2` | `rv2Zoom` | Proportional fit |

### `Picture.PictureAlignment`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2PicTopLeft` | Top-left |
| `1` | `rv2PicTopRight` | Top-right |
| `2` | `rv2PicCenter` | Center (**default**) |
| `3` | `rv2PicBottomLeft` | Bottom-left |
| `4` | `rv2PicBottomRight` | Bottom-right |

### `Shape.Style`

| Value | Constant | Shape |
|-------|----------|-------|
| `0` | `rv2Rectangle` | Rectangle (**default**) |
| `1` | `rv2Ellipse` | Ellipse / circle |
| `2` | `rv2RoundRect` | Rounded rectangle (`RoundingRadius` in %) |

### `Shape.BackgroundStyle`

| Value | Constant | Fill |
|-------|----------|------|
| `0` | `rv2BackSolid` | Solid (`BackColor`) |
| `1` | `rv2Gradient` | Gradient `BackColor` → `BackColor2` |
| `2` | `rv2Pattern` | Hatched (`BackColor` lines on `BackColor2` background) |

### `Field.SummaryType`

| Value | Constant | Scope |
|-------|----------|-------|
| `0` | `rv2NoST` | No summary (**default**) |
| `1` | `rv2GrandTotal` | Entire report |
| `2` | `rv2PageTotal` | Per page |
| `3` | `rv2SubTotal` | Per group (use with `SummaryGroup`) |
| `4` | `rv2PageCount` | Page counter |

### `Field.SummaryFunc` (only when `SummaryType ≠ 0`)

| Value | Constant | Function |
|-------|----------|----------|
| `0` | `rv2Sum` | Sum (**default**) |
| `1` | `rv2Avg` | Average |
| `2` | `rv2Count` | Count |
| `3` | `rv2Min` | Minimum |
| `4` | `rv2Max` | Maximum |
| `5` | `rv2Var` | Variance |
| `6` | `rv2VarP` | Population variance |
| `7` | `rv2StdDev` | Standard deviation |
| `8` | `rv2StdDevP` | Population std-dev |
| `9..15` | `rv2D*` | Distinct-value versions of Sum/Avg/Count/Var/VarP/StdDev/StdDevP — need `DistinctField` |

### `Field.SummaryRunning`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2NoSR` | Not running (**default**) |
| `1` | `rv2Group` | Running total per group |
| `2` | `rv2All` | Running total across entire report |

### `XLSFileFormat`

| Value | Constant | Format |
|-------|----------|--------|
| `0` | `rv2XLSFormat97Plus` | Excel 97+ (.xls) |
| `1` | `rv2XLSFormat95` | Excel 95 (.xls) |
| `2` | `rv2XLSFormatXLSX` | Excel 2007+ (.xlsx) (**default**) |

### `PDF UserPermissions` (bitmask — OR the values)

| Bit | Constant | Allows |
|-----|----------|--------|
| `0` | `rv2PermissionNone` | Nothing |
| `4` | `rv2PermissionPrint` | Print |
| `8` | `rv2PermissionModifyContents` | Modify content |
| `16` | `rv2PermissionCopy` | Copy text/images |
| `32` | `rv2PermissionModifyAnnotation` | Modify annotations |
| `256` | `rv2PermissionFillIn` | Fill forms |
| `512` | `rv2PermissionAccessibleReaders` | Open with accessibility tools |
| `1024` | `rv2PermissionAssembly` | Insert/remove/rotate pages + bookmarks |

**Default** = sum of all → full permissions. Example: `4 + 16 = 20` → print + copy only.

### `ExportFilterType` (read-only)

Retorna um **código numérico (`DWORD`)** identificando o tipo de filtro de exportação — **NÃO uma string** (versão anterior dizia retornar `"Excel"`/`"HTML"`/…: o tipo de retorno é `DWORD`).

### `CheckBox.CheckAlignment`, `Field.RightToLeft`

`CheckBox.CheckAlignment` uses its own 9-value `ReportCheckboxAlignment` enum (see the Barcode/CheckBox enums section above) — **NOT** the `Field.Alignment` family.

### `Barcode.Style` (`ReportBarcodeStyle`) — ~60 estilos, valores 0-79 (via typelib)

> ⚠️ **Correção (via typelib):** o enum tem **muito mais que 24 estilos** — vai de `rv2NoBarcode=0` até `rv2IntelligentMailPackage=79` (com gaps), incluindo QRCode=24, DataMatrix=36, Pdf417=27, Aztec=42, GS1QRCode=40, etc. Abaixo os mais usados:

| Value | Constant | Style |
|-------|----------|-------|
| `0` | `rv2NoBarcode` | Default style |
| `24` | `rv2QRCode` | QR Code |
| `27` | `rv2Pdf417` | PDF417 |
| `36` | `rv2DataMatrix` | Data Matrix |
| `1`/`6` | `rv2Ansi39`/`rv2Code39` | Code 39 |
| `8` | `rv2Code_128_A` | Code 128 A |
| `9` | `rv2Code_128_B` | Code 128 B |
| `10` | `rv2Code_128_C` | Code 128 C |
| `11` | `rv2Code_128auto` | Auto-select 128 A/B/C |
| `17` | `rv2EAN_8` | EAN-8 |
| `18` | `rv2EAN_13` | EAN-13 |
| `19` | `rv2UPC_A` | UPC-A |
| `20` | `rv2UPC_E0` | UPC-E |

(Also: 2 Ansi39x, 3 Code25 / 4 intlv / 5 matrix, 7 Code39x, 12 Code93 / 13 Code93x, 14 MSI, 15 PostNet, 16 Codabar)

### `CaptionPosition` (Barcode)

| Value | Constant | Position |
|-------|----------|----------|
| `0` | `rv2NoCaption` | No text (**default**) |
| `1` | `rv2Above` | Above barcode |
| `2` | `rv2Below` | Below barcode |

### `Barcode.Rotation` (`ReportBarcodeRotation`)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2NoRotation` | No rotation (**default**) |
| `1` | `rv2Rotate180Degrees` | Rotate 180° |
| `2` | `rv2Rotate90Degrees` | Rotate 90° |
| `3` | `rv2Rotate270Degrees` | Rotate 270° |

### `Barcode.Alignment` (`ReportBarcodeTextAlignment` — its OWN enum)

> ⚠️ Barcode `Alignment` does **NOT** use the `Field.Alignment` family — it has its own 3-value enum (no Justify). Confirmado via typelib.

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `rv2Near` | Near / left (**default**) |
| `1` | `rv2Centered` | Centered |
| `2` | `rv2Far` | Far / right |

### `CheckBox.CheckAlignment` (`ReportCheckboxAlignment`) — 9-value bit-flag enum

> ⚠️ NOT the `Field.Alignment` family — distinct values (note the gaps / power-of-2 layout). Confirmado via typelib.

| Value | Constant | Position |
|-------|----------|----------|
| `1` | `rv2TopLeft` | Top-left |
| `2` | `rv2TopCenter` | Top-center |
| `4` | `rv2TopRight` | Top-right |
| `0x10` (16) | `rv2MiddleLeft` | Middle-left |
| `0x20` (32) | `rv2MiddleCenter` | Middle-center |
| `0x40` (64) | `rv2MiddleRight` | Middle-right |
| `0x100` (256) | `rv2BottomLeft` | Bottom-left |
| `0x200` (512) | `rv2BottomCenter` | Bottom-center |
| `0x400` (1024) | `rv2BottomRight` | Bottom-right |

---

## Events

All events live on the `E3SectionReport` itself and fire during generation:

| Event | When | Use for |
|-------|------|---------|
| `DataInitialize()` | Before `ReportStart`, before any data is fetched | Append/configure custom fields to the report's `Fields` collection |
| `ReportStart()` | Beginning of the report run | One-time header logic |
| `PageStart()` | Beginning of each page | Per-page logic |
| `FetchData(eof)` | For each row pulled from the query. `eof` defaults `True`; set `False` to keep processing | Modify field values, inject computed columns |
| `PageEnd()` | End of each page | Per-page summary logic |
| `ReportEnd()` | End of the run, after printing | Cleanup |
| `NoData()` | When the query returns zero rows | Show a "no data" message or cancel |

```vb
' Cancel the report and warn the user if no data:
Sub Relatorio_NoData()
    MsgBox "Não há registros para o período selecionado.", vbExclamation
End Sub

' Inject a computed field on every row:
Sub Relatorio_FetchData(eof)
    ' Add a "Densidade" column = Massa / Volume:
    Fields("Densidade").Value = Fields("Massa").Value / Fields("Volume").Value
End Sub
```

---

## Methods

| Method | Returns | Purpose |
|--------|---------|---------|
| `Export(Format, [Filename], [ShowSaveDlg])` | — | Save to disk. Format: `"PDF"`/`"Excel"`/`"HTML"`/`"RTF"`/`"Text"` |
| `GetExportFilter(Filter)` | filter object | Get per-format filter object to tune options. Filter: same 5 strings as Export. |
| `Print([ShowPrintDialog])` | — | Send to OS default (or chosen) printer |
| `PrintPreview([Left], [Top], [Width], [Height])` | Boolean | Open preview window. Pixels by default; append `"hm"` for Himetric. Defaults to 500×500 maximized at (0,0). Returns `False` on Cancel/error. |
| `Query()` | E3Query | Returns the embedded query (use `SetVariableValue` on it) |

> **Important:** `PrintPreview` is **not available** for reports loaded via the **server's** `LoadReport`. Use viewer-side `Application.LoadReport` for previews.

---

## E3SectionReport — top-level properties

| Property | Default | Meaning |
|----------|---------|---------|
| `Caption` | `""` | Window title in preview |
| `DisablePrintButton` | `False` | Hide the Print button in the preview toolbar |
| `PreviewViewType` | `0` (Single) | Layout mode (see enum) |
| `MultipageCols` / `MultipageRows` | 1 / 1 | Only used when `PreviewViewType=1` (Multipage). Cols 1..5, Rows 1..4 |
| `ShowSidebar` | `False` | Sidebar visibility in preview |
| `ZoomLevel` | `100` | Preview zoom (see enum) |

---

## Layout properties (encapsulated SectionReport)

These live inside the report's internal `SectionReport` object — set them at design-time or from inside the report's own scripts.

| Property | Default | Meaning |
|----------|---------|---------|
| `MaxPages` | 0 (unlimited) | Hard cap on pages — stops processing when reached |
| `PrintWidth` | 6.5 in | Printable width in inches |
| `Watermark` | `""` | Background text/image |
| `WatermarkAlignment` | 2 (Center) | See enum |
| `WatermarkPrintOnPages` | `""` | Page range, e.g., `"1, 5-8, 10-15"` |
| `WatermarkSizeMode` | 0 (Clip) | See enum |

---

## Section properties

### Common to all sections (`SectionReportSectionBase`)

| Property | Default | Meaning |
|----------|---------|---------|
| `BackOpacity` | `1` (transparent) | Background opacity |
| `CanGrow` | `True` | Section grows to fit content |
| `CanShrink` | `False` | Section shrinks when content is short |
| `Height` | 0.635 | Initial height |
| `Visible` | `True` | Show/hide section |

### `Detail`

`ColumnCount`, `ColumnDirection` (enum), `ColumnSpacing`, `KeepTogether`, `NewColumn` (enum), `NewPage` (enum), `RepeatToFill`

### `Header`

`NewPage` (enum)

### `Footer`

`KeepTogether`, `PrintAtBottom`

### `GroupHeader`

`ColumnGroupKeepTogether`, `ColumnLayout`, `DataField`, `GroupKeepTogether`, `KeepTogether`, `NewColumn`, `NewPage`, `RepeatStyle` (enum), `UnderlayNext`

**`DataField`** binds the group to a column of the query, a Tag path, or an expression — every change in its value starts a new group.

### `GroupFooter`

`ColumnLayout`, `KeepTogether`, `NewColumn`, `NewPage`, `PrintAtBottom`

---

## Controls

### Common (`SectionReportControlBase`)

`Height`, `Left`, `Top`, `Visible`, `Width`

### `Field` — data-bound text (the most common control)

Binds to a query column / Tag / expression via `DataField`. Supports summaries (group totals, page totals, grand totals) via `SummaryType` + `SummaryFunc` + `SummaryGroup`.

Key properties: `Alignment`, `BackOpacity`, `CanGrow`, `CanShrink`, `CharacterSpacing`, `CountNullValues`, `DataField`, `DistinctField`, `Font` (design-time only), `Hyperlink`, `LineSpacing`, `Multiline`, `OutputFormat` (e.g., `"0.00"`, `"dd/MM/yyyy HH:mm"`), `RightToLeft`, `ShrinkToFit`, `SummaryFunc`, `SummaryGroup`, `SummaryRunning`, `SummaryType`, `Text`, `VerticalAlignment`, `VerticalText`, `WrapMode`.

```vb
' At design time (Section editor):
Field1.DataField     = "Nivel1"
Field1.OutputFormat  = "0.00"
Field1.SummaryType   = 1    ' rv2GrandTotal
Field1.SummaryFunc   = 1    ' rv2Avg (average)
```

### `Text` — static text

`Alignment`, `Angle` (rotation in degrees), `BackOpacity`, `CharacterSpacing`, `Font`, `Hyperlink`, `LineSpacing`, `Multiline`, `RightToLeft`, `ShrinkToFit`, `Text`, `VerticalAlignment`, `WrapMode`.

### `Line`

`AnchorBottom` (sticks to section bottom even if it grows), `LineColor`, `LineStyle` (enum), `LineWeight`.

### `Picture`

`BackOpacity`, `Image` (path; supports `.bmp`/`.cur`/`.emf`/`.gif`/`.ico`/`.jpg`/`.png`/`.tif`/`.wmf`), `LineColor`, `LineStyle`, `LineWeight`, `PictureAlignment` (enum), `SizeMode` (enum).

### `Shape` — Rectangle / Ellipse / RoundRect

`BackColor`, `BackColor2`, `BackgroundStyle` (enum: Solid/Gradient/Pattern), `BackOpacity`, `BackOpacity2`, `LineColor`, `LineStyle`, `LineWeight`, `RoundingRadius` (% — only for `Style=2`), `Style` (enum: Rectangle/Ellipse/RoundRect).

### `Barcode`

`Alignment` (own enum `ReportBarcodeTextAlignment` — see below), `AutoSize`, `BackOpacity`, `BarHeight` (inches), `CaptionGrouping`, `CaptionPosition` (None/Above/Below), `CheckSumEnabled`, `DataField`, `NarrowBarWidth` (px), `Rotation` (enum — see below), `Style` (24-value enum), `Text`.

### `CheckBox`

`BackOpacity`, `CheckAlignment`, `Checked`, `Font`, `Text`, `WrapMode`.

### `PageBreak`

`Top` (vertical position), `Enabled` (True = the break is active; set `False` to disable a break without removing the control).

---

## Export filters — per-format options

```vb
Set f = report.GetExportFilter("PDF")
f.UserPermissions = 4 + 16          ' print + copy only

Set fX = report.GetExportFilter("Excel")
fX.XLSFileFormat   = 2              ' .xlsx
fX.MultiSheet      = True           ' one sheet per page
fX.CellMerging     = True
fX.DisplayGridLines = True

Set fH = report.GetExportFilter("HTML")
fH.MultiPage = True
fH.Title     = "Relatório Diário"

Set fT = report.GetExportFilter("Text")
fT.TextDelimiter = ","              ' CSV
fT.PageDelimiter = vbCrLf

Set fR = report.GetExportFilter("RTF")
fR.EnableShapes = True              ' export Lines/Shapes
fR.Pagination   = True
```

| Format | Filter object | Key properties |
|--------|---------------|----------------|
| PDF | `SectionReportExportFilterPDF` | `OwnerPassword`, `UserPassword`, `UserPermissions` |
| Excel | `SectionReportExportFilterExcel` | `XLSFileFormat`, `MultiSheet`, `CellMerging`, `DisplayGridLines`, `AutoRowHeight`, `MinColumnWidth`, `MinRowHeight`, `Password`, `WritePassword`, `TrimVerticalSpace` |
| HTML | `SectionReportExportFilterHTML` | `MultiPage`, `Title`, `TrimVerticalSpace` |
| RTF | `SectionReportExportFilterWord` | `EnableShapes`, `Pagination` |
| Text | `SectionReportExportFilterText` | `PageDelimiter`, `TextDelimiter`, `TrimVerticalSpace` |

---

## `E3ApplicationLink` — talk to E3 from VB.NET inside the report

Section-report scripts use **VB.NET**, not VBScript like the rest of E3/Power. To read Tags, screen values, or Viewer state from inside the report, instantiate `E3ApplicationLink` via its COM ProgID:

```vb
' Inside a VB.NET script in the report (DataInitialize/FetchData/etc.):
Dim Application = Activator.CreateInstance(Type.GetTypeFromProgID("Reports.E3ApplicationLink"))

Dim turno As String = Application.GetScreenValue("TelaPrincipal", "TurnoAtual")
Dim limite As Object = Application.GetServerObject("Dados.Limite")
```

| Method | Returns |
|--------|---------|
| `GetScreenObject(ScreenName, ObjectName)` | Reference to a screen object |
| `GetScreenValue(ScreenName, PropertyName)` | A property value |
| `GetServerObject(Path)` | Reference to a server-side object (Tag, etc.) |
| `GetServerValue(Path)` | A server-side property value |
| `GetViewerObject(Name)` | Reference to a Viewer object |
| `GetViewerValue(PropertyName)` | A Viewer property value |

> **VB.NET only.** The `Application` reference inside section-report scripts is **not** the same as VBScript's `Application` — you must instantiate `E3ApplicationLink`.

---

## Complete patterns

### Period-filtered report from a button

```vb
Sub BtnDiario_Click()
    Dim report
    Set report = Application.LoadReport("[RelatorioDiario]")

    report.Query.SetVariableValue "DataIni", DateSerial(Year(Now), Month(Now), Day(Now))
    report.Query.SetVariableValue "DataFim", Now
    report.Caption = "Relatório Diário — " & E3Format(Now, "dd/MM/yyyy")

    If Not report.PrintPreview() Then
        ' user cancelled
    End If
End Sub
```

### Auto-generate end-of-shift PDF and save to a UNC share

```vb
Sub BtnFimTurno_Click()
    Dim report, filtro, arquivo
    arquivo = "\\arquivos\relatorios\Turno_" & E3Format(Now, "yyyyMMdd_HHmm") & ".pdf"

    Set report = Application.LoadReport("[RelatorioTurno]")
    Set filtro = report.GetExportFilter("PDF")
    filtro.UserPermissions = 4              ' read-only (print only)

    report.Query.SetVariableValue "Turno", Screen.Item("cmbTurno").Value
    report.Export "PDF", arquivo, False

    MsgBox "Relatório salvo em " & arquivo
End Sub
```

### Print only the last 24 hours, then cancel if no data

```vb
Sub BtnUltimas24h_Click()
    Set report = Application.LoadReport("[Relatorio24h]")
    report.Query.SetVariableValue "DataIni", DateAdd("h", -24, Now)
    report.Query.SetVariableValue "DataFim", Now
    report.Print False
End Sub

' Inside the report itself:
Sub Relatorio_NoData()
    ' Could MsgBox here, or abort silently
End Sub
```

### Watermark "RASCUNHO" on pages 1-3 only

```vb
' At design time, or in ReportStart:
Sub Relatorio_ReportStart()
    Watermark             = "RASCUNHO"
    WatermarkAlignment    = 2          ' Center
    WatermarkPrintOnPages = "1-3"
    WatermarkSizeMode     = 0          ' Clip
End Sub
```

---

## Notes & gotchas

- **`LoadReport` name = link rule:** brackets only for names with spaces (`"[Rel Mensal]"`); `"Relatorio1"` and `"Pasta.Relatorio1"` resolve without them (measured on 7.0.656 in Studio, E3Run and Viewer). A report inside a folder needs the folder path.
- **Server-loaded reports cannot preview** — use viewer-side `Application.LoadReport` (not `Application.GetObject("[?Server]").LoadReport`) if you want `PrintPreview`.
- **Set query variables BEFORE Print/PrintPreview/Export** — otherwise the report runs with old/default values.
- **VB.NET inside the report** — section-report scripts use VB.NET, not VBScript. Use `E3ApplicationLink` to talk back to E3.
- **`PrintWidth` mismatch warning** — if the report contents exceed `PrintWidth` (default 6.5 in), the report shows a **red dotted line** on each page indicating overflow.
- **`FetchData(eof)`** — the `eof` parameter defaults `True`. Setting it `False` continues processing the current record (you can iterate manually).
- **`SummaryRunning ≠ 0`** requires `SummaryType ≠ 0`.
- **`Distinct` summary functions (9..15)** require `DistinctField` to be set.
- **`SummaryGroup`** is only valid when `SummaryType = 3 (rv2SubTotal)`. Using it disables `CanGrow`/`CanShrink`.
- **PDF `UserPermissions`** defaults to "everything allowed" (sum of all bits). Restrict explicitly when needed.
- **`MultipageCols`/`Rows`** only have effect when `PreviewViewType = 1 (rv2Multipage)`. With both = 1, `ZoomLevel` still applies.
- **`ZoomLevel = -1`/`-2`** are special "fit" values, not percentages.

