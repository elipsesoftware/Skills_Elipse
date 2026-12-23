---
name: import-and-export-e3objects
description: >
  CSV/INI p/ import em massa no Elipse Power/E3, é FALLBACK. **VBS por script é a 1ª
  escolha — `/runscript` headless (cria o Domínio) antes do CustomConfig; CSV só p/
  muitos objetos repetitivos ou planilha pronta.** 99-col header só p/ TELAS, mas **formato MÍNIMO de 14 colunas basta p/
  Screen+CommandButton e é portável**. **AgSimple: Source com prefixo `Parent.` se a origem é da
  MESMA tela** (caminho fixo quebra silencioso). CRLF obrigatório (LF e BOM UTF-8 = falha muda);
  **separador regional** (HKCU sList; pt-BR=";", en-US=","). **CSV NÃO importa: scripts de evento,
  DrawString.Format, cores DrawString/DrawRect, XProperties, seções E3SectionReport, FrameSet**
  — workaround AddScript/AddObject ou Studio manual. INI [Header]/[Types]/[Columns].
  Triggers: "CSV Elipse", "importar objetos", "bulk CSV", "header 99 colunas", "AgSimple",
  "separador regional", "INI model", "criacao em massa CSV", "import export E3",
  "Parent. notation", "14 colunas minimal", "scripts nao importam", "DrawString Format".
---

# Import and Export E3 Objects - Elipse Power

This skill provides the complete reference for importing and exporting objects in Elipse Power using CSV files and INI configuration models. It covers the CSV format, object types, associations (Links), collections, INI model configuration, and practical workflows.

---

## 🚨 LEIA ANTES — CSV é o ÚLTIMO recurso, não o primeiro

**A regra de ouro da KB Elipse:**

> **Sempre tentar criar a aplicação via VBS no CustomConfig PRIMEIRO** (skill [`elipse-project-installer`](../elipse-project-installer/SKILL.md)). CSV só quando o VBS não der conta (centenas/milhares de objetos repetitivos, planilha já pronta do cliente, etc).

**Por quê o VBS é preferível:**

| Critério | VBS via CustomConfig | CSV import |
|----------|----------------------|------------|
| Independente de encoding | ✅ | ❌ (CRLF/LF/BOM podem quebrar) |
| Independente de separador regional | ✅ | ❌ (`,` vs `;` vs `\t` quebra silencioso) |
| Cria containers + filhos no mesmo script | ✅ | ❌ (precisa rodar Studio import N vezes) |
| Idempotente nativo | ✅ (`If Not exists Then`) | ⚠️ (pode sobrescrever cego) |
| Logging passo-a-passo | ✅ (Trace/MsgBox/file) | ❌ (mensagem genérica de import) |
| Errors acumulados | ✅ | ⚠️ (pode parar no primeiro) |
| Workflow do usuário | 1 clique no XControl | N "botão direito → Importar" |

**Use CSV apenas quando:**
- Há centenas/milhares de objetos repetitivos (ex: 800 tags do cliente)
- O cliente já tem planilha Excel pronta e adaptar leva mais trabalho que gerar VBS
- **Híbrido (recomendado):** ler XLSX/CSV de dentro do VBScript (FileSystemObject + loop + AddObject) — preserva os benefícios do VBS sem perder a flexibilidade da planilha

---

## 🌐 REGRA — Separador CSV deve respeitar configurações regionais do Windows

**Quando gerar arquivos CSV, o separador deve ser o configurado em `HKCU\Control Panel\International\sList`** (a "List separator" das Regional Settings).

- 🇧🇷 **pt-BR (padrão Brasil):** `;` ponto-e-vírgula
- 🇺🇸 **en-US (padrão US):** `,` vírgula
- 🇩🇪 **de-DE (padrão Alemanha):** `;` ponto-e-vírgula
- Outras: `\t` tab, etc.

**Se gerar CSV com separador errado, a importação falha silenciosamente** — ou cria objetos sem propriedades, ou ignora linhas inteiras. **Não é exceção dramática, é falha calada.**

### Como detectar o separador correto

**Em VBScript (rodando no Elipse Studio ou Viewer):**

```vb
Function GetCSVSeparator()
    ' Lê o List Separator das Regional Settings do Windows.
    ' Retorna ";" se não conseguir ler (fallback pt-BR).
    Dim wsh, sep
    Set wsh = CreateObject("WScript.Shell")
    On Error Resume Next
    sep = wsh.RegRead("HKCU\Control Panel\International\sList")
    If Err.Number <> 0 Or Len(sep) = 0 Then sep = ";"
    On Error GoTo 0
    GetCSVSeparator = sep
End Function

' Uso ao gerar CSV via FileSystemObject:
sep = GetCSVSeparator()
header = "ObjectType" & sep & "Name" & sep & "Maximum" & sep & "Minimum"
linha  = "DemoTag"    & sep & "Tag1" & sep & "100"     & sep & "0"
```

**Em PowerShell** (gerador de templates rodando antes do import):

```powershell
$separator = (Get-Culture).TextInfo.ListSeparator
# Ou direto via registry:
$separator = (Get-ItemProperty 'HKCU:\Control Panel\International').sList
```

**Em .NET / C#:**

```csharp
var separator = System.Globalization.CultureInfo.CurrentCulture.TextInfo.ListSeparator;
```

### CSVs commitados no Git (templates que precisam rodar em qualquer máquina)

**Não commite CSV com separador hardcoded** — vai quebrar em máquinas com locale diferente. Em vez disso:

1. **Opção A (recomendada):** commitar o **gerador** (PS1/VBS) e rodar local. O gerador detecta o separador na máquina destino e produz o `.csv` final correto.
2. **Opção B:** commitar 2 versões (`*.br.csv` com `;` e `*.us.csv` com `,`) e README explicando qual usar.
3. **Opção C:** commitar a **planilha Excel/ODS original** e exportar pra CSV localmente — Excel já usa o separador regional automaticamente.

---

## ⭐ REGRA FUNDAMENTAL — Sempre usar o header real do export (99 colunas)

**Nunca inventar um header reduzido para CSVs de tela.** O Elipse Power mapeia as colunas pelo nome no header, então a ordem não importa — mas o header deve ser o **exato** gerado pelo export real. Usar um header diferente causa falha silenciosa nos links (AgSimple) mesmo que os nomes das colunas existam.

**Header real confirmado (99 colunas) para objetos de tela:**
```
ObjectType;Name;Accelerator;AlarmVerify;AllowContextMenu;AllowZoomChange;Angle;AutoSize;BackColor;BackgroundColor;BackgroundStyle;BackStyle;BiDirectional;BorderColor;BorderStyle;BorderWidth;Caption;DocString;Effect3D;Effect3D_X;Effect3D_Y;Effect3DColorBase;Effect3DColorTop;Enabled;EnableLimits;FillStyle;FlipHorizontal;FlipVertical;Font.Bold;Font.Charset;Font.Italic;Font.Name;Font.Size;Font.Strikethrough;Font.Underline;Font.Weight;ForeColor;ForegroundColor;Format;GradientStyle;Height;HorizontalFillStyle;HorizontalPercentFill;IsAlarmArea;IsSetPoint;KeepFormatWhenEditing;Layer;Locked;MaxCharacters;Maximum;MaxLimit;Minimum;MinLimit;MousePointer;Multiline;PathContainer;PathName;PathVolume;Period;PictureFile;PicturePosition;Property;Quality;RenderQuality;Retentive;Reverse;Scan;ScreenAlignment;SetPointDataType;Shadow;ShadowColor;ShadowX;ShadowY;Source;StretchText;TabStop;TakeFocusOnClick;TextAlignment;TextColor;TextFont.Bold;TextFont.Charset;TextFont.Italic;TextFont.Name;TextFont.Size;TextFont.Strikethrough;TextFont.Underline;TextFont.Weight;TimeStamp;Tip;Type;Value;VerticalFillStyle;VerticalPercentFill;VertTextAlignment;Visible;Width;WordWrap;X;Y
```

**Posições das colunas mais importantes:**

| Coluna | Índice |
|--------|--------|
| `ObjectType` | 0 |
| `Name` | 1 |
| `Angle` | 6 |
| `BackColor` | 8 |
| `BiDirectional` | 12 |
| `Caption` | 16 |
| `Enabled` | 23 |
| `ForeColor` | 36 |
| `Format` | 38 |
| `Height` | 40 |
| `Property` | 61 |
| `Retentive` | 64 |
| `Reverse` | 65 |
| `Source` | 73 |
| `Type` | 89 |
| `Value` | 90 |
| `Visible` | 94 |
| `Width` | 95 |
| `X` | 97 |
| `Y` | 98 |

**Workflow correto:**
1. Sempre usar este header de 99 colunas como base
2. Para cada objeto, preencher apenas as colunas relevantes — as demais ficam vazias
3. Para AgSimple, copiar exatamente o padrão do export real (ver exemplos abaixo)

---

## 📤 Exportar / Importar OBJETOS pelo Organizer (≠ do CSV de criação em massa)

Além do CSV que você escreve à mão para criar objetos em massa, o Studio tem **Exportar…/Importar…** no menu
de contexto de um objeto do Organizer — é o caminho para levar uma sub-árvore inteira de um Domínio a outro.
Medido no Water 7.0.612, exportando uma Planta de Tratamento com 5 equipamentos:

- **Só existe no menu do OBJETO**, não no da pasta: clicar com o direito na pasta ("Plantas de Tratamento")
  oferece apenas *Inserir …*; é no objeto (a Planta) que aparecem *Importar…* e *Exportar…*.
- O CSV gerado tem **42 colunas** (`ObjectType;Name;…;ComponentId;…;Elevation;ExternalId;ID;…;
  MeasurementType;…;State;…`) e **uma linha por nó da árvore** — equipamentos, `Terminal<N>`, medidas e
  até as fontes (`Operator`, `TopologyProcessor`), além das coleções `ObjectEvents`/`UserFields`. 255
  linhas para 5 equipamentos.
- **A importação é feita DENTRO de um objeto do mesmo tipo** (o CSV traz a própria Planta na 1ª linha) e
  pergunta o que fazer a cada conflito, em **dois diálogos diferentes**: "já existe uma **coleção** com o
  nome…" e "já existe um **item de coleção** com o nome…", cada um com *Ignorar / Sobrescrever / Novo /
  Cancelar* e um "aplicar a todos". **"Ignorar" pula SÓ os objetos em conflito**: o existente fica intacto
  e os objetos NOVOS do CSV são criados e persistem depois de salvar; com "aplicar a todos" marcado, os
  conflitos seguintes são ignorados sem perguntar. Para substituir o conteúdo do existente, responda
  **Sobrescrever**.
- 🔴 **Depois do "Importação concluída" é preciso SALVAR.** O objeto fica marcado com `*` no Organizer e,
  se o Studio for fechado (ou encerrado à força) sem salvar, **a importação inteira se perde** — o
  sintoma é o alvo continuar vazio na verificação seguinte.
- 🔴 Exportar objetos Water num projeto **sem `ConfiguracaoWater`** gera o aviso "Configuração do Water Não
  Encontrada" e um **CSV de 0 byte**.
- O que volta na reimportação é fiel: tipos, `Terminal<N>`, `MeasurementType` das medidas e **os mesmos
  GUIDs (`ID`) da origem** — o vínculo com o modelo atravessa o export/import.

## ⚠️ Known limitations — what CSV import CANNOT do

These are confirmed empirical limitations. Plan workarounds upfront:

| Limitation | Symptom | Workaround |
|------------|---------|------------|
| **Scripts on events** don't import | Buttons created but Click event empty | Inject via master XControl `CustomConfig` calling `AddScript` (see `creating-scripts-by-scripts` skill) |
| **`DrawString.Format`** ignored during import | Column present in CSV but Format stays at default `""` | Set via script after import: `obj.Format = "0.0 ""%"""` |
| **Cores/texto de objetos de Tela** (DrawRect/DrawString) renderizam errado | DrawRect saem azuis sólidos (cor default); textos de DrawString somem | O CSV costuma usar a convenção intuitiva (`BackColor`=fill, `ForegroundColor`=texto, `Caption`=texto), mas os objetos nativos usam **`FillStyle=11`+`BackgroundColor`**, **`Value`** e **`TextColor`** — o import nativo não remapeia. **Fix:** montar a Tela via VBS `AddObject` com as props corretas (ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)) OU corrigir por script pós-import (`obj.BackgroundColor=…`+`obj.FillStyle=11`; `obj.Value=…`; `obj.TextColor=…`) |
| **XControl with XProperty** can't be created | XControl needs custom properties (e.g. `Nivel:Double`) — CSV creates no XProperties | Create XControl manually in Studio, then import children/links |
| **E3SectionReport sections** can't be configured | Detail/Header/Footer sections + Field DataField mappings not in CSV scope | Create Report manually in Studio (Section editor is interactive) |
| **Frame/FrameSet structure** of Viewer | Viewer object exists but FrameSets/Screens linkage not importable cleanly | Configure manually in Studio (drag screen into FrameSet) |
| **Image resources** | `PictureFile = "x.png"` works but the file itself must exist | Add image as Resource manually OR copy to project folder |
| **User properties values** (semicolons in connection strings) | Fields after `;` lost | **Double-quote** the entire value: `"Provider=...;DB=...;"` |

**Rule of thumb:** CSV is great for **bulk data objects with simple properties** (tags, alarms, DBServer, Historian, screen objects with static positions). For anything requiring **collections-of-collections** (Report sections), **runtime-defined types** (XProperties), or **scripts**, plan manual or programmatic (`AddObject`/`AddScript`) steps.

---

## ⚠️ CRITICAL — Mandatory Rule: CSV Encoding and Line Endings

**The CSV file MUST use Windows line endings (CRLF — `\r\n`).** This is non-negotiable.

Elipse Power silently ignores files with Unix line endings (LF only). The import appears to succeed — no error is shown — but **nothing gets created**. This is the most common cause of a "blank import" with no error message.

**When generating CSV files for Elipse Power:**
- Always save with **CRLF** line endings
- Never use LF-only (Unix/Linux/Mac default)
- In Python: `open(file, 'w', newline='\r\n')` or use `sed 's/$/\r/' input.csv > output.csv`
- In code: always explicitly write `\r\n` at end of each line, never just `\n`
- Verify with: `cat -A file.csv` — every line must end with `^M$`, not just `$`

### ⚠️ BOM de UTF-8 também quebra a leitura do cabeçalho

Se o CSV for salvo em **UTF-8 COM BOM** (os 3 bytes `EF BB BF` no início), o Elipse lê a 1ª coluna como `‹BOM›ObjectType` — não acha o `ObjectType` — e o import falha com *"Falha na Leitura do Cabeçalho do arquivo CSV / separador de colunas incompatível"*, MESMO com o separador (`;`) e o `ObjectType` corretos. **Fix:** salvar em **ANSI / Windows-1252** (nunca tem BOM) ou **UTF-8 SEM BOM** (`Set-Content -Encoding UTF8NoBOM` no PowerShell; "Encode in UTF-8 without BOM" no Notepad++). Conferir: `hexdump -C arq.csv | head -1` → deve começar em `4f 62…` (`Ob…`), **não** `ef bb bf`.

---

## Core Concepts

### What can be imported/exported
- **Properties** of any type of object
- **Associations (Links)**: Simple, Bidirectional, Reverse, Analog, Digital, Table
- **Collections and collection items**: Chart pens, legend columns, axes, table bind rows
- **Events**: Event containers and individual events (exported but not scripts)

### Important limitation
Scripts and internal configurations of Screen objects are **NOT** imported/exported. Only properties and associations are handled.

---

## CSV Format

### Structure
- Columns separated by **semicolon (`;`)** (default PT-BR Windows separator) or a custom separator configured via INI model
- **First line**: header row with property names as column names
- **Remaining lines**: one object, association, or collection item per line
- Text values delimited by **double quotes** (`"value"`)
- Columns can be in **any order**
- Extra columns or columns with invalid property names are **silently ignored**
- Missing columns simply mean those properties won't be set

### Required Columns

| Column | Description |
|--------|-------------|
| `ObjectType` | **Required**. Identifies the class of the object. Must match a valid Elipse Power class name (or an alias defined in the INI `[Types]` section). |
| `Name` | Highly recommended. Determines hierarchy and where the object is created. Blank for the root object. Uses dot notation for children. Names with special characters or starting with numbers must be wrapped in square brackets. |

### Optional Columns
Any column whose name matches a valid property of the object's class:
- `Value`, `DocString`, `Quality`, `TimeStamp` for tags
- `X`, `Y`, `Width`, `Height`, `Caption`, `Visible`, `Enabled` for screen objects
- `BackColor`, `ForeColor`, `Font.Name`, `Font.Size`, `Font.Bold` for visual properties
- `CustomConnectionString`, `SourceDatabase`, `SourceType`, `UserName` for DBServer

---

## Object Types (ObjectType values)

### Data Objects

| ObjectType | Description | Confirmed |
|------------|-------------|-----------|
| `DataServer` | Data server (root container) | ✅ |
| `DataFolder` | Data folder (organizer) | ✅ |
| `InternalTag` | Internal tag | ✅ |
| `DemoTag` | Demo tag (simulação de dados) | ✅ |
| `CounterTag` | Tag contador (com evento `OnPreset`) | ✅ |
| `TimerTag` | Tag temporizador (com evento `OnPreset`) | ✅ |
| `IODriver` | Driver de comunicação genérico (DriverName, DriverLocation, P1..P4, ParamDevice, EnableReadGrouping, WriteFeedbackMode) | ✅ |
| `UaDriver` | Driver OPC UA (EndpointURL, SecurityMode, SecurityPolicy, TimeoutCall, TimeoutSession, UserName, Password, WriteFeedbackMode) | ✅ |
| `OPCDriver` | Driver OPC DA/Classic (ServerId, ServerName, ServerMachine, CallTimeout, ConnectionTimeout, ReconnectPeriod, Compatibility) | ✅ |
| `IOBlock` | Communication block | ✅ |
| `IOBlockElement` | Block element | ✅ |
| `IOTag` | Communication tag | ✅ |
| `IOFolder` | IO folder | ✅ |
| `DBServer` | Database server (CustomConnectionString, SourceDatabase, SourceType, UserName, ReconnectDelay, TimeoutCommand, TimeoutConnection) | ✅ |
| `Formula` | Formula object (DataSourceSize, DBServer, TableName, ValueSize, ImmediateExecute) | ✅ |
| `Historian` | Storage historian — armazena dados em tabela (coleção Fields via IStorageFieldsCollection) | ✅ |
| `Hist` | Hist table — historizador com coleções Fields (HistFieldsCollection) e Indexes (HistIndexesCollection) | ✅ |
| `E3Query` | Database query (filho de DataFolder ou Screen) | ✅ |
| `AppXQuery` | AppXML query | ✅ |
| `AlarmFilter` | Alarm filter (com subcoleções Connections e Filters) | ✅ |
| `AlarmServer` | Servidor de alarmes — root container de fontes de alarme (AnalogAlarmSource, DigitalAlarmSource, etc.). **≥ 7.0.644: o CSV leva os campos de usuário do servidor** (nome, tipo, tamanho, fonte, propagar), inclusive com fonte filha; antes só saíam os da fonte filha e a importação falhava. Importar é **mesclagem** (não remove campos) e a seleção de campos gravados no banco não viaja | ✅ |
| `AlarmConfig` | Configuração de alarmes — container alternativo ao AlarmServer, suporta `Area` como organizador | ✅ |
| `Area` | Área organizadora dentro de AlarmConfig (agrupa fontes de alarme) | ✅ |
| `AnalogAlarmSource` | Fonte de alarme analógico (HiHi, Hi, Lo, LoLo) | ✅ |
| `DeadBandAlarmSource` | Fonte de alarme por banda morta | ✅ |
| `ROCAlarmSource` | Fonte de alarme por taxa de variação (ROC) | ✅ |
| `DigitalAlarmSource` | Fonte de alarme digital | ✅ |
| `DiscreteAlarmSource` | Fonte de alarme discreto (com subcoleções SubConditions) | ✅ |
| `LinePrinter` | Impressora de linha | ✅ |
| `Viewer` | Viewer — container principal de visualização, pai de FrameSets e tags internas (ScreenRatio, CurrentTime, CurrentScreen) | ✅ |
| `Frame` | Frame — janela de visualização do Viewer, pai de FrameSets hierárquicos | ✅ |
| `FrameSet` | FrameSet — divisor de frame com referência a tela (Screen) via campo `ScreenName?size?pos`; hierárquico (Divisor1.Superior, Divisor1.Inferior, etc.) | ✅ |
| `E3SectionReport` | Relatório de seção — container de E3Query para geração de relatórios | ✅ |

> **AlarmServer vs AlarmConfig:** Ambos são containers de fontes de alarme, mas com estrutura diferente. `AlarmServer` contém as fontes diretamente. `AlarmConfig` suporta `Area` como nível intermediário de organização — as fontes ficam dentro de Areas (`Area1.AlarmeAnalogico1`) ou diretamente no AlarmConfig (`AlarmeAnalogico`). As fontes de alarme (`AnalogAlarmSource`, `DigitalAlarmSource`, etc.) funcionam em ambos os contextos.

> **Viewer / Frame / FrameSet:** O `Viewer` é o objeto raiz de visualização — contém tags internas padrão (`ScreenRatio`, `CurrentTime`, `CurrentScreen`) e um `FrameSet` reservado `[_top]`. O `Frame` é a janela de visualização, pai de `FrameSet` hierárquicos. Cada `FrameSet` referencia uma Screen via o padrão `"NomeTela?size?pos"` no campo de referência. FrameSets podem ser aninhados (ex: `Divisor1.Superior`, `Divisor1.Inferior.Central`).

> ⚠️ **Para detalhes completos de Viewer/Frame/Navegação** (`OpenScreen` com `ScreenName?zoom?scroll?align`, `Application.GetFrame()` patterns, `_top` frame, navegação entre Telas, popups modais, `InitialScreen` setup, `OnPreShow(vArg)` argument passing), **USE A SKILL [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)**.

> ⚠️ **Para detalhes completos dos Drivers de IO** (IODriver/OPCDriver/UaDriver — 3 famílias com `N1..N4/B1..B4/P1..P4`, `ParamDevice`/`ParamItem`, scaling com `EnableScaling`+`DeviceLow/High`+`EULow/High`, `AdviseType`, `WriteSyncMode`, `WriteFeedbackMode`, evento `OnCommErrorEx`, `ShareServer`, IOServer Pool, modo Offline), **USE A SKILL [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)**. A tabela acima mostra apenas os ObjectTypes que se pode criar via CSV.

> ⚠️ **Para Consultas (E3Query) — `qtDBServer`/`qtStorage`/`qtOpcUa`, `FunctionType`, `SetVariableValue`, async via `OnAsyncQueryFinish`** — **USE A SKILL [`elipse-e3query`](../elipse-e3query/SKILL.md)**.

> ⚠️ **Para o Servidor de Alarmes (`AlarmServer`) e relacionados** — Severity assimétrico, AckArea com prefix match, 5 tipos de AlarmSource, AlarmFilter, E3Alarm display com 22 métodos — **USE A SKILL [`elipse-alarms`](../elipse-alarms/SKILL.md)**.

> ⚠️ **Para Tags do DataServer** (InternalTag com Retentive, DemoTag com Type 0-6, CounterTag/TimerTag com OnPreset event, DataFolder hierarchy, WriteEx atomic, Quality OPC), **USE A SKILL [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md)**.

> ⚠️ **Para Hist/Historian** (HistField.Type 0-3 fdText/Integer/Double/DateTime vs IStorageField.Type 0-3 eStorageDouble/Bit/Text/Integer — **DIFERENTES!**, StartAcquisition/StopAcquisition/WriteRecord, BoxCar/BackSlope compression, retention via EnableDiscard), **USE A SKILL [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md)**.

> ⚠️ **Para DBServer** (SourceType 0-4 Access/Oracle/SqlServer/PostgreSQL/MySQL, SetDBParameters preferido, CustomConnectionString patterns, MsSQLProvider=2 MSOLEDBSQL, ms precision Oracle, ConnectionActive não confiável), **USE A SKILL [`elipse-dbserver`](../elipse-dbserver/SKILL.md)**.

### Screen Objects

| ObjectType | Description | Format Required | Confirmed |
|------------|-------------|-----------------|-----------|
| `Screen` | Screen container | Minimal or Full | ✅ |
| `CommandButton` | Command button (MSForms) | Minimal (14 cols) | ✅ |
| `ToggleButton` | Toggle button MSForms (habilitar/desabilitar) | Full (export header) | ✅ |
| `DrawString` | Text display / value display. 🔴 **A coluna `Format` NÃO é aplicada via import** (fica no default `""`) — setar por script pós-import: `Screen.Item("X").Format = "H:mm:ss"`. Cores/texto: usar `Value`+`TextColor` (não Caption/ForegroundColor). Ver "Regras Críticas" abaixo. | Full (export header) | ✅ |
| `DemoTag` | Tag filho de Screen (objeto de dados interno à tela) | Full (export header) | ✅ |
| `E3Chart` | Gráfico de tendência (com coleções Pens, Axes, Legend) | Full (export header) | ✅ |
| `E3Browser` | Grid/browser de consulta vinculado a E3Query | Full (export header) | ✅ |
| `E3Query` | Consulta filho de tela (também pode ser filho de DataServer) | Full (export header) | ✅ |
| `AppXQuery` | Consulta AppXML | Full (export header) | ✅ |
| `AlarmFilter` | Filtro de alarmes (com subcoleções Connections e Filters) | Full (export header) | ✅ |
| `E3Alarm` | Visor de alarmes (com coleção Fields e Filters) | Full (export header) | ✅ |
| `LinePrinter` | Impressora de linha | Full (export header) | ✅ |
| `ViewerFolder` | Pasta organizadora dentro de Screen (pode conter tags e outros objetos) | Full (export header) | ✅ |
| `CounterTag` | Tag contador filho de Screen ou ViewerFolder (com evento OnPreset) | Full (export header) | ✅ |
| `TimerTag` | Tag temporizador filho de Screen ou ViewerFolder (com evento OnPreset) | Full (export header) | ✅ |
| `InternalTag` | Tag interno filho de Screen ou ViewerFolder | Full (export header) | ✅ |
| `DrawLine` | Linha reta (2 pontos: origem e destino, via coleção Points) | Full (export header) | ✅ |
| `DrawConnector` | Linha com múltiplos segmentos/pontos (conectores entre objetos) | Full (export header) | ✅ |
| `DrawRect` | Retângulo gráfico. Propriedade de rotação: **`Angle`** (NÃO `Rotation`). Para associar rotação via CSV: `AgSimple;"RetanguloGiro.Links.Angle"` com `Property = "Angle"`. | Full (export header) | ✅ |
| `DrawPicture` | Figura/imagem gráfica. Propriedade **`FileName`** (NÃO `PictureFile`) define o arquivo. Suporta BMP, GIF, JPG, ICO, WMF, EMF, PNG, TIF. Caminho pode ser absoluto ou relativo à aplicação (recurso). Setar via script: `Screen.Item("Galao1").FileName = "Tanks\5GallonBucket"`. Outras propriedades: `BackgroundColor`, `BackgroundStyle`, `VerticalPercentFill`, `HorizontalPercentFill`, `TransparentMode`, `TransparentColor`, `Shadow`. **NÃO confundir com `Screen.PictureFile`** — esta é a propriedade de fundo da Tela (Panel.Screen), requer `FillStyle=12`. | Script only | ✅ |

> ⚠️ **Para detalhes completos dos 11 controles nativos de Tela** (DrawArc, DrawBezier, DrawConnector com `ConnectTo`, DrawGroup, DrawLine, DrawPicture com Shadow/Transparent/percentFill, DrawScale, DrawString com evento Validate + SetPointDataType, DrawTank, DynamicMove, DynamicRotate), **USE A SKILL [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)**. A tabela acima é só inventário CSV.

> ⚠️ **Para controles MS Forms** (CheckBox, Combo, CommandButton, LabelControl, List, OptionButton, ScrollBar, SpinButton, Text com PasswordChar, ToggleButton — com seus enums BackStyle/SpecialEffect/PicturePosition de 13 valores), **USE A SKILL [`elipse-msforms`](../elipse-msforms/SKILL.md)**.

### Screen Object Collection Types (confirmed)

| ObjectType | Parent | Description |
|------------|--------|-------------|
| `IAlarmUserFieldsCollection` | `*AlarmSource` | Container dos campos de usuário do alarme |
| `IAlarmUserField` | `*AlarmSource.UserFields` | Campo de usuário individual (UserField1..4) |
| `IDiscreteAlarmSubconditions` | `DiscreteAlarmSource` | Subcondições do alarme discreto |
| `IStorageFieldsCollection` | `Historian` | Container dos campos do Storage historian |
| `HistFieldsCollection` | `Hist` | Container dos campos da tabela Hist |
| `HistField` | `Hist.Fields` | Campo individual da tabela Hist (ex: E3TimeStamp) |
| `HistIndexesCollection` | `Hist` | Container dos índices da tabela Hist |
| `HistIndex` | `Hist.Indexes` | Índice individual da tabela Hist |
| `HistIndexField` | `Hist.Indexes.*` | Campo individual de um índice Hist |
| `IDrawLinePoints` | `DrawLine` | Container da coleção de pontos da linha |
| `IDrawLinePoint` | `DrawLine.Points` | Ponto individual da linha (coordenadas X;Y nas últimas colunas) |
| `IDrawConnectorPoints` | `DrawConnector` | Container da coleção de pontos do conector |
| `IDrawConnectorPoint` | `DrawConnector.Points` | Ponto individual do conector (coordenadas X;Y nas últimas colunas) |
| `IDispPenCollection` | `E3Chart` | Container da coleção de penas |
| `ILegend` | `E3Chart` | Legenda do gráfico |
| `IAxisCollection` | `E3Chart` | Container da coleção de eixos |
| `IAxis` | `E3Chart.Axes` | Eixo individual (EixoHorizontal, EixoVertical, EixoAutomatico) |
| `IUaNamespaceArray` | `E3Query` | Array de namespaces UA |
| `IEventStatusCollection` | `AlarmFilter` | Coleção de status de eventos |
| `IAlarmConnectionCollection` | `AlarmFilter` | Coleção de conexões de alarme |
| `IAlarmConnection` | `AlarmFilter.Connections` | Conexão individual de alarme |
| `IConnectionFilterCollection` | `AlarmFilter` | Coleção de filtros de conexão |
| `IConnectionFilter` | `AlarmFilter.Filters` | Filtro individual de conexão |
| `IAlarmFieldCollection` | `E3Alarm` | Coleção de campos do visor de alarmes |
| `IAlarmField` | `E3Alarm.Fields` | Campo individual do visor (Reconhecido, Operador, Área, etc.) |

> ⚠️ **Para detalhes do E3Chart** (Pens/Axes/Legend collections — IDispPenCollection/ILegend/IAxisCollection/IAxis acima são só inventário CSV; estrutura completa, eventos OnCursorChange/OnLegendClick/OnQueryFinish, enums PenType/PenLineStyle/DataSourceType/ScaleType, FitAll/SetMinMax), **USE A SKILL [`elipse-e3chart`](../elipse-e3chart/SKILL.md)**.

> ⚠️ **Para E3Browser** (FieldCollection sem Add, SourceQuery, OnDrawRow/OnFormatCell, 58 FieldIds, GridLinesType, SortColumn), **USE A SKILL [`elipse-e3browser`](../elipse-e3browser/SKILL.md)**.

> ⚠️ **Para E3SectionReport** (não suporta criação de Sections via CSV; banded report engine completo com Export PDF/Excel, FetchData, SummaryFunc, LoadReport), **USE A SKILL [`elipse-e3report`](../elipse-e3report/SKILL.md)**.

> **⚠️ Format Required:** `CommandButton` funciona com o formato mínimo de 14 colunas. Todos os demais objetos requerem o cabeçalho completo gerado pelo export do Elipse Power (com `PathContainer`, `PathName`, `PathVolume` e todas as colunas de propriedades).

> **Dica:** Para descobrir o cabeçalho completo necessário para qualquer ObjectType, crie o objeto manualmente na tela, exporte a Screen e use o CSV gerado como template.

> **DrawLine vs DrawConnector:** Ambos são linhas, mas com comportamentos diferentes. `DrawLine` é uma linha simples com exatamente 2 pontos (início e fim) definidos via `IDrawLinePoint`. `DrawConnector` suporta múltiplos segmentos com N pontos via `IDrawConnectorPoint` — usado para conectores entre objetos com roteamento automático. As coordenadas dos pontos ficam nas **duas últimas colunas** do CSV (X e Y), não nas colunas `X`/`Y` do objeto pai.

### Important: Objects That Can Live in Multiple Contexts

Several ObjectTypes (tags, `E3Query`, `AppXQuery`, `AlarmFilter`) can be children of **Screen**, **ViewerFolder**, **DataServer**, or **DataFolder** — the context is determined by `PathContainer` and `PathName`, not by the ObjectType itself. ⚠️ **`AlarmServer`/`AlarmConfig` NÃO entram nessa regra** — são EcoFiles **top-level** (ver nota após a tabela):

| ObjectType | Screen / ViewerFolder | DataServer / DataFolder | E3SectionReport |
| --- | --- | --- | --- |
| `DemoTag` | ✅ | ✅ | — |
| `InternalTag` | ✅ | ✅ | — |
| `CounterTag` | ✅ | ✅ | — |
| `TimerTag` | ✅ | ✅ | — |
| `E3Query` | ✅ | ✅ (DataFolder) | ✅ |
| `AppXQuery` | ✅ | ✅ | ❌ |
| `AlarmFilter` | ✅ | ✅ | ❌ |
| `AlarmServer` | ❌ | ⚠️ top-level — **NÃO** filho da DataServer | — |
| `AlarmConfig` | ❌ | ⚠️ top-level — **NÃO** filho da DataServer | — |
| `Area` | ❌ | filho de **AlarmConfig** (não da DataServer) | — |
| `LinePrinter` | ✅ | ✅ | — |

> **`ViewerFolder`** is the Screen equivalent of `DataFolder` — a purely organizational container for tags and objects inside a Screen. It does **not** appear in the DataServer tree.
>
> ⚠️ **`AlarmServer` e `AlarmConfig` são EcoFiles TOP-LEVEL** — irmãos da DataServer no projeto, **não** filhos dela (apesar da coluna da tabela): criados via `Application.CreateFile … "DB.AlarmServer"/"DB.AlarmConfig"`, não via `AddObject` num DataServer. `Area` é filho de `AlarmConfig`. Mesma fronteira de [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md): só **tags, DataFolders, E3Query, AppXQuery e AlarmFilter** vivem de fato dentro de DataServer/DataFolder.

---

| ObjectType | Description |
|------------|-------------|
| `AgSimple` | Simple, Bidirectional, or Reverse association |
| `AnalogBind` | Analog association |
| `AnimationBind` | Digital association |
| `TableBind` | Table association |

### Event Types

| ObjectType | Description |
|------------|-------------|
| `IEvents` | Event container for an object |
| `IEvent` | Individual event definition |

### Collection Types

| ObjectType | Description |
|------------|-------------|
| `IDispChartPen` | E3Chart pen |
| `ILegendColumn` | E3Chart legend column |
| `IAxis` | E3Chart axis |
| `ITableBindRow` | Table association row |
| `IUaNamespaceArray` | UA namespace array |

---

## Name Column and Hierarchy

### Root Object
The first data line (after header) represents the **root object**. Its `Name` column is **blank**.

### Child Objects
Children use **dot-separated paths** relative to the root:

```
Name = ""               → root object (e.g., the DataServer itself)
Name = "Maquina1"      → direct child of root
Name = "Maquina1.Tag1" → child of Maquina1
```

### Import Rule
Only the **last segment** of the path is created. All parent objects must already exist in the destination.

Example: For `Pasta1.Pasta2.Tag`, only `Tag` is created. `Pasta1` and `Pasta2` must already exist.

### Special Characters
Names with special characters or starting with numbers must be wrapped in **square brackets**: `[123Tag]`, `[Tag-Special]`.

---

## CSV Format: Minimal vs Full

Two formats work for import, but they apply to different object types.

### Minimal Format (14 columns)
```
ObjectType;Name;Caption;X;Y;Width;Height;Enabled;Visible;Font.Bold;Font.Name;Font.Size;BackColor;ForeColor
```
- Works for: `Screen`, `CommandButton`
- Does **not** require `PathContainer`, `PathName`, `PathVolume`
- Elipse Power resolves context automatically from the import destination
- Portable — works in any project without path adjustments

### Full Format (export header)
Uses the complete header generated by Elipse Power's own export. Contains 100+ columns including `PathContainer`, `PathName`, `PathVolume`, all visual properties, link columns (`Source`, `Property`, `Reverse`, `BiDirectional`), etc.

- Required for: `ToggleButton`, `DrawString`, `DemoTag`, and any object that didn't import with the minimal format
- `PathContainer` = Screen name (e.g. `"TelaTeste"`)
- `PathName` = Screen name + `.` + object name (e.g. `"TelaTeste.BtnToggle"`)
- `PathVolume` = full path to `.prj` file (e.g. `"C:\\...\\demopower.prj"`)

> **Best practice:** When in doubt about which format an object needs, export any existing object of that type from a Screen and use the generated CSV as your template.

---



Associations connect object properties to data sources. They are represented as separate lines in the CSV, **using the same single header as all other objects** — there is no separate header for links.

### Critical Rules (confirmed by testing)

1. **Same header** — `AgSimple` lines use the same header row as objects. Columns not applicable to links are left empty.
2. **Source uses full path** — the `Source` column must contain the full path including the Screen name: `"TelaNome.TagDemo1.Value"`, not just `"TagDemo1.Value"`.
3. **BiDirectional column** — use the `BiDirectional` column in the header (not `Bidirectional`). Value: `True` or `False`.
4. **Property column** — contains the target property name, e.g. `"Value"`, `"Enabled"`, `"Caption"`.
5. **AgSimple line example** (from real export):
```
AgSimple;"Texto1.Links.Value";;;;;;;;;;;;True;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"Value";;False;;;;;;;;"Tela3.TagDemo1.Value";;;;;;;;;;;;;;;;;1;;;;;;;;;
```

### Name Format
```
ObjectName.Links.PropertyName
```
Example: `ToggleButton1.Links.Value`, `DisplayDemo.Links.Value`

### AgSimple (Simple/Bidirectional/Reverse)

| Column | Value | Description |
|--------|-------|-------------|
| `Name` | `"ObjName.Links.Value"` | Object name + `.Links.` + property |
| `BiDirectional` | `True` / `False` | Bidirectional association |
| `Property` | `"Value"` | Target property name |
| `Reverse` | `False` | Reverse association |
| `Source` | `"TelaNome.TagDemo1.Value"` | Full path to data source |

### Common Link Patterns (confirmed)

| Use case | Name | Property | Source |
|----------|------|----------|--------|
| Display value | `"DisplayDemo.Links.Value"` | `"Value"` | `"TelaNome.TagDemo1.Value"` |
| Toggle enable/disable | `"BtnToggle.Links.Value"` | `"Value"` | `"TelaNome.TagDemo1.Enabled"` |

### AnalogBind (Analog)

| Property | Description |
|----------|-------------|
| `Source` | Data source path |
| `Property` | Target property name |
| `SrcHiValue` | Source high value |
| `SrcLoValue` | Source low value |
| `DstHiValue` | Destination high value |
| `DstLoValue` | Destination low value |

### AnimationBind (Digital)

| Property | Description |
|----------|-------------|
| `Source` | Data source path |
| `Property` | Target property name |
| `BlinkOn` | Blink on state |
| `BlinkOff` | Blink off state |
| `OnValue` | Value when on |
| `OffValue` | Value when off |
| `BlinkOnValue` | Blink on value |
| `BlinkOffValue` | Blink off value |

### TableBind (Table)
Table associations contain `ITableBindRow` items with row-level data.

---

## Events in CSV

Events appear in the CSV as informational lines. They do **not** carry script code (scripts are not exported).

### IEvents — container line
```csv
IEvents;ObjectEvents;;;;;;
```

### IEvent — individual event
```csv
IEvent;ObjectEvents.OnStartRunning;;;;;;
IEvent;ObjectEvents.OnStopRunning;;;;;;
IEvent;ObjectEvents.Click;;;;;;
```

These lines typically have empty values in all property columns.

---

## Collections

Collection items are exported as separate lines with specific ObjectType values.

### Name Format
```
ObjectName.CollectionName.ItemName
```
Example: `E3Chart1.Pens.Pena1`, `E3Chart1.Axes.Eixo1`

### Collection ObjectTypes

| ObjectType | Collection | Description |
|------------|-----------|-------------|
| `IDispChartPen` | Pens | E3Chart pen items |
| `ILegendColumn` | LegendColumns | E3Chart legend columns |
| `IAxis` | Axes | E3Chart axes |
| `ITableBindRow` | Rows | Table association rows |
| `IUaNamespaceArray` | Namespaces | UA namespace items |

---

## TextFont Properties

Font properties use **dot notation** in column names:

| Column Name | Description |
|-------------|-------------|
| `Font.Name` | Font family name (e.g., "Arial") |
| `Font.Size` | Font size in points |
| `Font.Bold` | Bold (True/False) |
| `Font.Italic` | Italic (True/False) |
| `Font.Underline` | Underline (True/False) |
| `Font.Strikethrough` | Strikethrough (True/False) |

---

## Import and Export Workflow

### Export
1. In Elipse Power Studio, right-click the desired object
2. Select **Export**
3. Choose the CSV destination file
4. Optionally click **Advanced** to configure an INI model

All properties, associations, collections, and items of the selected object and its children are automatically exported.

### Import
1. Right-click the destination object
2. Select **Import**
3. Choose the CSV file
4. Optionally use a model to configure the import
5. Review the failure report

### Import Rules
- Only the **last child** in the hierarchy can be created; parents must exist
- Blank lines, lines without valid ObjectType, blank columns, and columns with invalid names are **silently ignored**
- When objects already exist, the user is prompted: ignore, overwrite, or create new
- Not all properties need to be listed — only those you want to configure

---

## INI Model Reference

INI files configure how import/export behaves. They control which columns appear, how types are mapped, how duplicates are handled, and which objects are filtered.

### Complete Example

```ini
; Model for importing IODriver structure
[Header]
header = ObjectType,Name,DocString,Prop1,Prop2
types = Driver,Bloco,Elemento,Tag

[Configuration]
separator = ';'
root = true
link = true
collection = true
objectduplicated = askalways
bindduplicated = askalways
collectionduplicated = askalways
itemduplicated = askalways

[Types]
Driver = IODriver
Bloco = IOBlock
Elemento = IOBlockElement
Tag = IOTag

[Columns]
Prop1 = SomeRealPropertyName
Prop2 = AnotherRealPropertyName

[Filter]
include = IOTag,IOBlock
; Alternative: exclude = IOFolder
```

### [Header] Section
**Required for export.** Defines which columns appear in the CSV and which types are exported.

| Key | Description |
|-----|-------------|
| `header` | Comma-separated list of column names to include in the CSV header. |
| `types` | Comma-separated list of ObjectType values (or aliases from `[Types]`) to include in the export. |

### [Configuration] Section

| Variable | Values | Description |
|----------|--------|-------------|
| `separator` | Character | Column separator in the CSV (default: system locale separator) |
| `root` | `true` / `false` | Whether to export/import the root object |
| `link` | `true` / `false` | Whether to export/import associations (Links) |
| `collection` | `true` / `false` | Whether to export/import collections |

#### Duplicate Handling

| Variable | Description |
|----------|-------------|
| `objectduplicated` | Action when an object already exists |
| `bindduplicated` | Action when an association already exists |
| `collectionduplicated` | Action when a collection already exists |
| `itemduplicated` | Action when a collection item already exists |

#### Duplicate Action Values

| Value | Keyword | Behavior |
|-------|---------|----------|
| 0 | `askalways` | Ask the user each time |
| 1 | `changealways` | Always overwrite with new values |
| 2 | `ignorealways` | Always skip (keep existing) |
| 3 | `createalways` | Always create a new object (only for `objectduplicated` and `itemduplicated`) |

### [Types] Section
Maps custom identifiers to real Elipse Power class names.

```ini
[Types]
Sensor = InternalTag
Pasta = DataFolder
Driver = IODriver
Bloco = IOBlock
Tag = IOTag
```

### [Columns] Section
Maps custom column names to real property names.

```ini
[Columns]
Descricao = DocString
Valor = Value
Qualidade = Quality
Retentivo = Retentive
```

### [Filter] Section
Use **either** `include` or `exclude`, not both.

```ini
[Filter]
include = IOTag,IOBlock,IOBlockElement
```

Or:

```ini
[Filter]
exclude = IOFolder,DataFolder
```

### Model Manager (Advanced UI)
Accessible via the **Advanced** button in the Import/Export dialog.

| Tab | Purpose |
|-----|---------| 
| **Configurations** | Set separator, root/links/collections options, save model |
| **Import** | Configure duplicate handling (objects, associations, collections, items) |
| **Filters** | Include/exclude object classes |
| **Identifiers** | Define aliases for classes in the ObjectType column |
| **Properties** | Select and order properties for CSV columns |

---

## CSV Examples by Object Type

---

## ⚠️ Regras Críticas Confirmadas em Produção

### 1. AgSimple — Source DEVE incluir PathContainer; usar `Parent.` quando Source é filho da mesma tela

O campo `Source` do `AgSimple` deve conter o caminho **completo**, incluindo o container do objeto de origem.

**Quando o objeto de origem é filho da mesma tela**, use `Parent.` como prefixo em vez do nome da tela. Isso torna o CSV **portável** — funciona independente do nome que a tela tiver.

```csv
' ERRADO — sem prefixo:
AgSimple;"DisplayRelogio.Links.Value";;...;;"TagRelogio.Value";"Value";False;False

' FUNCIONA mas não é portável — usa nome fixo da tela:
AgSimple;"DisplayRelogio.Links.Value";;...;;"Relogio e Rotacao.TagRelogio.Value";"Value";False;False

' CORRETO E PORTÁVEL — usa Parent. quando Source é filho da mesma tela:
AgSimple;"DisplayRelogio.Links.Value";;...;;"Parent.TagRelogio.Value";"Value";False;False
```

> **Regra:** se o objeto de origem (`Source`) é filho da **mesma tela** onde está o objeto destino, use `Parent.NomeDoObjeto.Propriedade`.  
> Se o objeto de origem está em outro lugar (DataServer, outra tela), use o caminho absoluto: `"Dados.TagInterno1.Value"`.

---

> ⚠️ **Para detalhes completos dos controles de Tela** (DrawString/DrawPicture/DrawScale/DynamicMove/etc — 11 controles nativos com seus enums, eventos como Validate, SetPointDataType, FillStyle, GradientStyle), **USE A SKILL [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)**. As regras abaixo são **limitações específicas do CSV import** que existem porque o CSV não consegue setar essas propriedades em runtime.

### 4. DrawString — `Format` NÃO é aplicado via importação CSV

Mesmo que a coluna `Format` esteja corretamente preenchida no CSV (ex: `"H:mm:ss"`), o Elipse Power **não aplica** o Format durante a importação. A propriedade precisa ser configurada via script após o import:

```vb
Screen.Item("DisplayRelogio").Format = "H:mm:ss"
```

> Esta regra se aplica ao `Format` de qualquer `DrawString`. O formato correto para hora é `H:mm:ss` (não `HH:MM:SS`).

Para exibir hora atual formatada, o campo `Format` (ou `Caption` no formato mínimo) deve usar `H:mm:ss`.  
**Não usar** `HH:MM:SS` — o formato correto do Elipse Power é `H:mm:ss`.

```csv
DrawString;DisplayRelogio;H:mm:ss;1000;1000;8000;1500;True;True;True;Arial;16;16777215;0
```

---

### 3. DrawRect — A propriedade de rotação é `Angle`, NÃO `Rotation`

O objeto `DrawRect` (retângulo gráfico de tela) usa a propriedade **`Angle`** para rotação.  
**Não existe** propriedade `Rotation` no DrawRect. Usar `Rotation` faz o link ser silenciosamente ignorado.

```csv
' ERRADO:
AgSimple;"RetanguloGiro.Links.Rotation";;...;;"Tela1.TagAngulo.Value";"Rotation";False;False

' CORRETO:
AgSimple;"RetanguloGiro.Links.Angle";;...;;"Tela1.TagAngulo.Value";"Angle";False;False
```

> Esta mesma regra se aplica no script via `CreateLink`: usar `"Angle"` como Property, não `"Rotation"`.

---

### ⭐ AgSimple — Linhas reais confirmadas por export

**AgSimple Associação Simples (Value → Value):**
```csv
AgSimple;"DisplayRelogio.Links.Value";;;;;;;;;;;True;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"Value";;;;False;;;;;;;;"Parent.TagRelogio.Value";;;;;;;;;;;;;;;;1;;;;;;;;;
```

**AgSimple Associação Simples (Value → Angle — sem bidirecional):**
```csv
AgSimple;"RetanguloGiro.Links.Angle";;;;;;;;;;;False;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"Angle";;;;False;;;;;;;;"Parent.TagAngulo.Value";;;;;;;;;;;;;;;;0;;;;;;;;;
```

> **Diferença entre os dois:** `BiDirectional` (col 12) = `True` para Value→Value, `False` para Value→Angle.  
> O último campo numérico antes dos `;;;;;;;;;` finais: `1` = associação bidirecional ativa, `0` = simples.  
> **Source sempre com `Parent.`** quando o objeto de origem é filho da mesma tela.

### ⭐ CONFIRMED MINIMAL FORMAT — Screen + CommandButtons (real export)

> **Source:** `Tela_Testes.csv` — confirmed working in production.
> This is the **recommended minimal format** for creating screens with buttons.
> Columns: `ObjectType;Name;Caption;X;Y;Width;Height;Enabled;Visible;Font.Bold;Font.Name;Font.Size;BackColor;ForeColor`

```csv
ObjectType;Name;Caption;X;Y;Width;Height;Enabled;Visible;Font.Bold;Font.Name;Font.Size;BackColor;ForeColor
Screen;"";Titulo da Tela;0;0;50800;26696;True;True;False;Arial;10;15790320;0
CommandButton;BtnA01;Botao 1;200;200;5000;800;True;True;True;Arial;9;-2147483633;-2147483630
CommandButton;BtnA02;Botao 2;200;1100;5000;800;True;True;True;Arial;9;-2147483633;-2147483630
CommandButton;BtnA03;Botao 3;200;2000;5000;800;True;True;True;Arial;9;-2147483633;-2147483630
```

**Notes on this format:**
- `Screen;""` — Name must be `""` (empty string with quotes) when importing into an existing screen
- `Width;Height` for screen: `50800;26696` = full screen size in Elipse units (1 unit ≈ 1/100 mm)
- `BackColor` for buttons: `-2147483633` = system button face color; `16777215` = white; `255` = red; `32768` = green
- `ForeColor`: `-2147483630` = system button text color; `0` = black; `16777215` = white
- `X;Y` positions are in Elipse units — `200` ≈ 2mm from edge
- Coordinates increase left→right (X) and top→bottom (Y)

---

### ⭐ CONFIRMED FULL FORMAT — Screen + DrawString + ToggleButton + DemoTag + AgSimple (real export)

> **Source:** `Tela3_Exemplo.CSV` — full export format with all properties and events.
> Use as reference for **DrawString**, **ToggleButton**, **DemoTag** and **AgSimple** (association).

**Full header (all columns from real export):**
```
ObjectType;Name;Accelerator;AlarmVerify;Alignment;AllowContextMenu;AllowZoomChange;Angle;AutoSize;BackColor;BackgroundColor;BackgroundStyle;BackStyle;BiDirectional;BorderColor;BorderStyle;BorderWidth;Caption;DocString;Effect3D;Effect3D_X;Effect3D_Y;Effect3DColorBase;Effect3DColorTop;Enabled;EnableLimits;FillStyle;FlipHorizontal;FlipVertical;Font.Bold;Font.Charset;Font.Italic;Font.Name;Font.Size;Font.Strikethrough;Font.Underline;Font.Weight;ForeColor;ForegroundColor;Format;GradientStyle;GroupName;Height;HorizontalFillStyle;HorizontalPercentFill;IsAlarmArea;IsSetPoint;KeepFormatWhenEditing;Layer;Locked;MaxCharacters;Maximum;MaxLimit;Minimum;MinLimit;MousePointer;Multiline;PathContainer;PathName;PathVolume;Period;PictureFile;PicturePosition;Property;RenderQuality;Reverse;Scan;ScreenAlignment;SetPointDataType;Shadow;ShadowColor;ShadowX;ShadowY;Source;SpecialEffect;StretchText;TabStop;TextAlign;TextAlignment;TextColor;TextFont.Bold;TextFont.Charset;TextFont.Italic;TextFont.Name;TextFont.Size;TextFont.Strikethrough;TextFont.Underline;TextFont.Weight;Tip;TripleState;Type;Value;VerticalFillStyle;VerticalPercentFill;VertTextAlignment;Visible;Width;WordWrap;X;Y
```

**Screen line (real export):**
```csv
Screen;"";;;;0;0;;;;15790320;;;;;;;"";"";;;;;;;;;11;;;;;;;;;;;;0;;0;;26696.4583333333;;;;;;1;;;;;;;;;"";"Tela3";"C:\\Program Files\\Elipse Software\\Elipse Power\\DemoPower\\demopower.prj";;"";;0;;;0;;;;;;;;;False;;;;;;;;;;;;;;;;;;;;50800;;;
```

**DrawString line (real export):**
```csv
DrawString;"Texto1";;;;;;0;;;12632256;1;;;8421504;0;0;;"";;0;30;30;0;16777215;True;False;0;False;False;;;;;;;;;;16777215;"";;8;;1217.08333333333;0;100;;False;0;1;;0;;100;;0;;False;"Tela3";"Tela3.Texto1";"C:\\Program Files\\...\\demopower.prj";;;;;;;;;;0;False;8421504;200;200;;;False;False;;0;0;True;0;False;"Arial";12;False;False;700;"";;;"";;0;100;1;True;3995.20833333333;True;7408.33333333333;1587.5
```

**AgSimple (association) for DrawString.Value linked to DemoTag.Value:**
```csv
AgSimple;"Texto1.Links.Value";;;;;;;;;;;;True;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"Value";;False;;;;;;;;"Tela3.TagDemo1.Value";;;;;;;;;;;;;;;;;;1;;;;;;;;;
```

**ToggleButton line (real export):**
```csv
ToggleButton;"ToggleButton1";"";;;;;;False;-2147483633;;;1;;;;;"Habilita/Desabilita";"";;;;;;True;;;False;False;True;0;False;"Arial";12;False;False;700;-2147483630;;;;;2222.5;;;;;;1;False;;;;;;0;;"Tela3";"Tela3.ToggleButton1";"C:\\Program Files\\...\\demopower.prj";;;7;;;;;;;;;;;;;;True;2;;;;;;;;;;;"";False;;False;;;;True;5397.5;True;608.541666666667;1190.625
```

**AgSimple for ToggleButton.Value linked to DemoTag.Enabled:**
```csv
AgSimple;"ToggleButton1.Links.Value";;;;;;;;;;;;True;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;"Value";;False;;;;;;;;"Tela3.TagDemo1.Enabled";;;;;;;;;;;;;;;;;;1;;;;;;;;;
```

**DemoTag line (real export):**
```csv
DemoTag;"TagDemo1";;;;;;;;;;;;;;;;"";;;;;;True;;;;;;;;;;;;;;;;;;;;;;;;;;;100;;0;;;;"Tela3";"Tela3.TagDemo1";"C:\\Program Files\\...\\demopower.prj";10000;;;;;;1000;;;;;;;;;;;;;;;;;;;;;;;;1;;;;;;;;;
```

**IEvents / IEvent lines (ObjectEvents — appear in full export, can be omitted in manual CSV):**
```csv
IEvents;"ObjectEvents";;; ...(all empty)
IEvent;"ObjectEvents.OnStartRunning";;; ...(all empty)
IEvent;"ObjectEvents.OnStopRunning";;; ...(all empty)
```
> These lines are exported automatically but are **not required** when creating objects via manual CSV import. Omit them for simpler manual CSVs.

---

### CONFIRMED PATTERN — Screen + CommandButtons (minimal, recommended for manual creation)

This is the **best pattern for manual CSV creation** — minimal columns, confirmed working:

```csv
ObjectType;Name;Caption;X;Y;Width;Height;Enabled;Visible;Font.Bold;Font.Name;Font.Size;BackColor;ForeColor
Screen;"";Minha Tela;0;0;50800;26696;True;True;False;Arial;10;15790320;0
CommandButton;BtnLigar;Ligar;200;200;5000;800;True;True;True;Arial;9;32768;16777215
CommandButton;BtnDesligar;Desligar;200;1100;5000;800;True;True;True;Arial;9;255;16777215
CommandButton;BtnStatus;Status;200;2000;5000;800;True;True;True;Arial;9;-2147483633;-2147483630
```

---

### DataServer with Internal Tags

```csv
ObjectType;Name;AlarmVerify;DocString;ExposeToOpc;Quality;Retentive;Value
DataServer;;;False;;;
DataFolder;Maquina1;;Pasta maquina 1;;;
InternalTag;Maquina1.Temperatura;True;Sensor temperatura;True;0;False;25.5
InternalTag;Maquina1.Pressao;True;Sensor pressao;True;0;False;1.2
```

### DBServer

```csv
ObjectType;Name;AlarmVerify;CustomConnectionString;DocString;EnableSynchronization;IsAlarmArea;nRetries;PathContainer;PathName;PathVolume;ReconnectDelay;SourceDatabase;SourceType;TimeoutCommand;TimeoutConnection;UseCustomConnectionString;UserName;UseTransaction
DBServer;"";;;"";"";False;False;5;"";BancoDados1;"C:\\Program Files\\...\\demopower.prj";2000;"";0;180;15;;"";False
```

### ⭐ DBServer com Access ACE OLEDB — connection string (confirmed)

> Confirmed working.
> Importe sobre um DBServer já existente (right-click no DBServer → Import).

```csv
ObjectType;Name;UseCustomConnectionString;CustomConnectionString;ReconnectDelay;TimeOutCommand;TimeOutConnection;DocString
DBServer;"";True;"Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\Mineracao\HistoricoNivel.accdb;Persist Security Info=False;";5000;30;15;Banco de dados Access (ACE OLEDB)
```

**Regra crítica:** `CustomConnectionString` contém `;` (separador de connection string) que conflita com o separador do CSV. **Aspas duplas** envolvendo o valor inteiro são obrigatórias:
```
"Provider=Microsoft.ACE.OLEDB.12.0;Data Source=...;Persist Security Info=False;"
```

Sem as aspas, o Elipse interpreta cada `;` como nova coluna e silenciosamente perde os campos.

**Variantes de Provider:**
| Banco | Provider |
|-------|----------|
| Access `.accdb` (Office 2007+) | `Microsoft.ACE.OLEDB.12.0` |
| Access `.mdb` (Office 2003-) | `Microsoft.Jet.OLEDB.4.0` |
| SQL Server | `SQLOLEDB` ou `MSOLEDBSQL` |
| Oracle | `OraOLEDB.Oracle` |

### ⭐ AlarmConfig + Area + AnalogAlarmSource (confirmed)

> ⚠️ **Para configuração detalhada de alarmes (5 tipos de AlarmSource, AlarmServer, AlarmFilter, E3Alarm display, severities, AckArea, Shelve, RemoveFromService), USE A SKILL [`elipse-alarms`](../elipse-alarms/SKILL.md).** Esta seção mostra apenas o **formato CSV** mínimo confirmado para os casos em que CSV é necessário; o significado/valores das propriedades vive na skill `elipse-alarms`.

> Confirmed working.
> Crie manualmente um `AlarmConfig` no Studio antes (Inserir → Configuração de Alarmes), nomeie e importe o CSV sobre ele.

```csv
ObjectType;Name;Source;Enabled;HiHi;HiHiLimit;HiHiMessageText;HiHiSeverity;Hi;HiLimit;HiMessageText;HiSeverity;Lo;LoLimit;LoMessageText;LoSeverity;LoLo;LoLoLimit;LoLoMessageText;LoLoSeverity
AlarmConfig;"";;True;;;;;;;;;;;;;;;;
Area;AreaNiveis;;True;;;;;;;;;;;;;;;;
AnalogAlarmSource;AreaNiveis.AlarmeNivel1;Dados.Nivel1.Value;True;True;95;Nivel CRITICO alto;800;True;80;Nivel alto;500;True;20;Nivel baixo;500;True;5;Nivel CRITICO baixo;800
```

**Hierarquia CSV:** `AlarmConfig` → `Area` → `AnalogAlarmSource` (com path `AreaNiveis.AlarmeNivelN`).

> ⚠️ **Atenção CSV-específica:** sem um `AlarmServer1` no projeto, o `AlarmConfig` não emite eventos para o `E3Alarm`. Crie via Studio (Inserir → Servidor de Alarmes) antes de importar este CSV. **Para entender semântica de Severity (não é 0-1000 linear — Severity property usa enum -2/0/1/2 — ver skill `elipse-alarms`).**

### ⭐ Hist + HistField (confirmed)

> Confirmed working.
> Crie manualmente um `Hist` no Studio (botão direito no projeto → Inserir → Histórico), nomeie e importe sobre ele.

```csv
ObjectType;Name;DBServer;TableName;ScanTime;DocString;Field;Link;Type;Size;PrimaryKey
Hist;"";BancoDados;TabelaNivel;2000;Historico de 4 niveis a cada 2s;;;;;
HistField;Fields.CampoNivel1;;;;Campo Nivel 1;Nivel1;Dados.Nivel1.Value;5;;False
HistField;Fields.CampoNivel2;;;;Campo Nivel 2;Nivel2;Dados.Nivel2.Value;5;;False
HistField;Fields.CampoNivel3;;;;Campo Nivel 3;Nivel3;Dados.Nivel3.Value;5;;False
HistField;Fields.CampoNivel4;;;;Campo Nivel 4;Nivel4;Dados.Nivel4.Value;5;;False
```

**Path dos campos:** `Fields.CampoX` (collection `Fields` é filha do `Hist` raiz com nome em branco).

> ⚠️ **O `Name` do `HistField` não pode ser nome reservado do E3** (empírico 7.0.597). O import
> valida o nome antes de criar e **rejeita** com
> `E3_E_INVALID_ITEM_NAME` se o nome for vazio ou uma destas 6 palavras, *case-insensitive*: `true`, `false`,
> `nothing`, `null`, `empty`, `application`. Não há restrição de caracteres. 🔑 A validação é sobre o
> **nome do objeto** (`Name` = `Fields.CampoNivel1`), que é coisa distinta do **nome da coluna no banco**
> (propriedade `Field` = `Nivel1`). Se você precisar de uma coluna cujo nome no banco seja uma dessas
> palavras, **teste antes**: se o `Field` escapa da regra é plausível pelo mecanismo, mas não foi medido.
> Detalhe do mecanismo (e do auto-rename `Campo_<nome>`, que só ocorre carregando app da era 4.x) em
> [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) → `HistFieldsCollection`.

**Propriedades do HistField:**
- `Field` — nome da coluna no banco (ex: `"Nivel1"`)
- `Link` — caminho da fonte de dados (ex: `"Dados.Nivel1.Value"`) — **note: `Link`, não `Source`**
- `Type` — tipo de dados: `1`=Integer, `5`=Double, `7`=String, `8`=DateTime, `11`=Boolean
- `Size` — tamanho (só para String)
- `PrimaryKey` — booleano

**Hist properties no root:**
- `DBServer` — string com o nome do DBServer (ex: `"BancoDados"`)
- `TableName` — nome da tabela no banco
- `ScanTime` — período de gravação em ms (`2000` = 2s)
- `UserTable` — `True` se a tabela já existe (não tente criar); `False` para deixar o Elipse criar

### Object with AgSimple Association

```csv
ObjectType;Name;Caption;X;Y;Width;Height;Enabled;Visible;Font.Bold;Font.Name;Font.Size;BackColor;ForeColor;Source;Property;Reverse;BiDirectional
CommandButton;BtnTeste;Teste;200;200;5000;800;True;True;True;Arial;9;-2147483633;-2147483630;;;;
AgSimple;"BtnTeste.Links.Caption";;;;;;;;;;;;;;;;;"Dados.TagInterno1.Value";"Caption";False;False
```

---

### Common BackColor / ForeColor Values

| Value | Color |
|-------|-------|
| `15790320` | Light gray (default screen background) |
| `16777215` | White |
| `0` | Black |
| `255` | Red |
| `32768` | Green |
| `16776960` | Yellow |
| `8388608` | Dark red / maroon |
| `8421376` | Dark green / teal |
| `8388736` | Purple |
| `12632256` | Medium gray |
| `-2147483633` | System button face (default button background) |
| `-2147483630` | System button text (default button text color) |

---

## Use Cases and Scenarios

### Bulk Object Creation
Create many tags, blocks, or elements at once from an Excel/CSV spreadsheet.
1. Create a CSV with `ObjectType`, `Name`, and desired properties
2. Import on the target container object
3. All objects are created in one operation

### Batch Property Update
Change properties of many existing objects at once.
1. Export the objects you want to modify
2. Edit properties in Excel
3. Reimport with `objectduplicated = changealways` in the INI model

### Structure Replication
Export an existing structure, modify names in Excel, reimport on new destination.

### Migration
Migrate objects from Elipse SCADA to Elipse Power (supported from SCADA version 2.29+).

---

## Tips and Best Practices

- **⚠️ CRÍTICO: CSV must use Windows line endings (CRLF)**. Files with Unix LF endings are silently ignored — no objects are created, no error is shown. Always generate with `\r\n`. Verify with `cat -A`: every line must end with `^M$`
- The **separator** depends on Windows regional settings (typically `;` in Brazil, `,` in US)
- You do **not** need to list all properties — only those you want to configure
- Extra columns or columns with invalid names are **silently ignored**
- When opening CSV in Excel, verify the separator was correctly interpreted
- Use **double quotes** for text values: `"value with spaces"`
- For `PathVolume`, `PathName`, and `PathContainer` properties, use paths with `\\` (escaped backslashes)
- Always **export first** to understand the format before creating CSVs manually
- Use INI models with `objectduplicated = changealways` for batch property updates
- Use INI models with `objectduplicated = createalways` for bulk creation where names may collide
- Always review the **failure report** after importing to catch silent issues

### Logs and Failure Reports
- During import/export, a **log file** is generated (if the `ImportExport` section is enabled in Advanced Settings)
- After import, there is an option to view a **failure report** listing CSV errors
- Always review the failure report after importing to catch silent issues
