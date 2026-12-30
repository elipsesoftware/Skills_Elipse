---
name: elipse-msforms
description: >
  Elipse E3/Power Microsoft Forms ActiveX controls (10): CheckBox, ComboBox, CommandButton,
  Label, ListBox, OptionButton, ScrollBar, SpinButton, TextBox, ToggleButton. **AddObject pede o
  ClassName real** ("ListBox"/"ComboBox"/"TextBox"; "List"/"Combo"/"Text" = 0x80004005).
  **Gotchas:** (1) EXISTEM DOIS CommandButton - Panel.CommandButton (nativo do E3, enums
  **e3c...**) vs MSForms.CommandButton (ActiveX, **fm...**); enum trocado quebra script - ao
  gerar botao prefira **DrawString**. (2) **TripleState e DEFAULT** em CheckBox/Option/Toggle:
  False/True/Null. (3) **GroupName FUNCIONA**: mesmo GroupName na Tela = OptionButtons
  exclusivos. (4) Picture GIF-sem-alpha/JPG/BMP usa o pixel do canto inferior esquerdo como
  transparente. Triggers: "TextBox", "ComboBox", "ListBox", "AddObject List", "CommandButton",
  "OptionButton", "AddItem", "Multiline", "PasswordChar", "SpinButton", "DOIS CommandButton",
  "e3c vs fm enums", "TripleState", "GroupName", "E3Controls", "MSFormsCompatibility",
  "TreeView", "ListView".
---

# Elipse E3 / Power — Microsoft Forms (MS Forms) controls

The standard set of Microsoft Forms ActiveX widgets — `TextBox`, `ComboBox`, `ListBox`, `CheckBox`, etc. — embedded in Elipse E3/Power screens. These are the "Office-style" controls, distinct from native screen objects (`DrawString`, `DrawScale`, etc.).

> **Companion skills:**
> - [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) — native Elipse controls (DrawString, DrawScale, DrawPicture, etc.) — usually preferred over MS Forms for SCADA aesthetics. MS Forms shine for **forms** (login, configuration dialogs, lists).
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts in `Click`, `Change`, `KeyPress`, `Scroll`, etc.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — colors and Himetric units (same as screen objects).
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — opening login screens / modal dialogs that contain MS Forms.

> 🧭 **DIREÇÃO DO PRODUTO — use os controles NATIVOS da família E3Controls** (menu `Inserir → Controles`, classes
> `Panel.*`, enums `e3c…`). Na 7.0 eles substituem os ActiveX do MSForms e também o TreeView, o ListView e o ImageList do
> MSComctlLib, em x86 e x64, com os **mesmos nomes** de propriedades, métodos e eventos: a API descrita nesta skill vale
> para eles. Ao abrir uma aplicação antiga, o Studio e o Viewer fazem a troca sozinhos. Leia **"Controles nativos
> (E3Controls)"** logo abaixo antes de gerar ou converter Telas. Para botão e texto simples, o `DrawString` continua
> sendo a escolha mais previsível ([`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)).

> 🔴 **O Microsoft Forms pode NÃO estar instalado (a partir do 7.0.701).** Nos instaladores Full e
> Viewer do E3, Power e Water, "Microsoft Forms 2.0" virou um componente **opcional**:
>
> | Instalação | Microsoft Forms |
> |---|---|
> | Completa, ou silenciosa com `/S` | instala |
> | **Mínima** | **não instala** (dá para marcar o item à mão) |
> | `/NOACP`, com ou sem `/S` | não instala; na interface, trocar o tipo para Completa marca o item de novo |
>
> Sem o componente não há `FM20.DLL` nem a ajuda `fm20.chm`, e uma aplicação que usa os ActiveX desta skill precisa dele
> **em cada máquina** que abre o Studio ou o Viewer. O componente é de **32 bits** (`SysWOW64\FM20.DLL`). Antes de criar
> ou entregar um app com MSForms, confirme que a instalação do cliente não foi Mínima nem com `/NOACP`.

---

## Controles nativos (E3Controls): os substitutos do MSForms e do MSComctlLib

| Original | Nativo (`TypeName`) | A partir do |
|---|---|---|
| MSForms | `CommandButton`, `ToggleButton`, `Label`, `SpinButton`, `ScrollBar`, `TextBox`, `OptionButton`, `Image` | 7.0.711 |
| MSForms | `CheckBox`, `ListBox` | 7.0.715 |
| MSForms | `ComboBox` | 7.0.718 |
| MSComctlLib | `TreeView`, `ImageList` | 7.0.711 |
| MSComctlLib | `ListView` | 7.0.715 |

**Sem substituto, continuam ActiveX:** `Frame`, `MultiPage`, `TabStrip`, `UserForm` e a família `HTML*` do MSForms;
`Toolbar`, `TabStrip`, `ImageCombo` e `StatusBar` do MSComctlLib. Eles não funcionam no Studio nem no Viewer **x64** se
só houver a versão de 32 bits, e os do MSComctlLib não conseguem usar um `ImageList` já convertido.

### Criar por script

`tela.AddObject("ListBox", True, "Lista1")`. Os nomes antigos (`"MSForms.ListBox"`, `"Forms.ListBox.1"`,
`"MSComctlLib.TreeView"`) **também criam o nativo**, mesmo com o ActiveX registrado. Para obter o ActiveX, abra o Studio
ou o Viewer com `-LEGACYACTIVEX` **e** tenha o ActiveX registrado; sem ele, vem o nativo e o log registra
*"...despite -LEGACYACTIVEX"*. Para saber qual está na Tela, leia `MSFormsCompatibility`: no ActiveX dá erro 438.

### Aplicação antiga: o que acontece ao abrir

- Studio e Viewer trocam os objetos **na carga**, sem aviso e sem marcar o projeto como modificado. O arquivo só muda ao
  salvar a Tela.
- 🔴 **Tela convertida e salva não abre nem executa em versões anteriores do E3.** O Studio avisa a
  versão mínima ao salvar; responder Não cancela. Guarde uma cópia antes de salvar.
- `-LEGACYACTIVEX` (Studio e Viewer) mantém os ActiveX, se registrados.

### Os dois modos: Strict e Normal

`MSFormsCompatibility` (nos do MSComctlLib, **`MSComctlCompatibility`**; o `ImageList` não tem modo): **`1` = Strict**,
imita o original e é o dos objetos convertidos; **`0` = Normal**, segue o Windows e os demais objetos do E3 e é o dos
objetos novos, **inclusive os criados por script com o nome antigo**. Um script escrito para o MSForms espera o Strict:
ao recriar por script um objeto de aplicação antiga, grave `obj.MSFormsCompatibility = 1`.

| Para o script | Strict (1) | Normal (0) |
|---|---|---|
| `Shift` dos eventos | 1 = Shift, 2 = Ctrl, 4 = Alt | 4 = Shift, 8 = Ctrl, sem o Alt |
| `X`, `Y` dos eventos de mouse | relativos ao controle: pontos (MSForms) ou pixels (MSComctlLib) | coordenadas da Tela |
| `HitTest` do TreeView/ListView | twips: multiplique o `X` e o `Y` do evento por 15 | as mesmas coordenadas do evento |
| Gravar `Value` por script em Toggle, Check e OptionButton | `Change` e `Click` (Option: só ao gravar `True`) | só `Change` |
| `Value = Null` nesses três | sempre aceito | só com `TripleState = True`; sem ele, erro 380 |
| Ciclo do clique com `TripleState` (Toggle e Check) | False → Null → True | False → True → Null |
| Clique no OptionButton já selecionado | nenhum evento | `Click` |
| Setas num grupo de OptionButtons | nada | selecionam o próximo do grupo |
| `Cancel = True` no `DblClick` (controles do MSForms) | ignora o segundo clique | sem efeito |
| `RemoveItem` do item selecionado (ListBox simples) | seleciona o que ficou no lugar, com `Change` e `Click` | fica sem seleção, só `Change` |
| ComboBox: gravar `Text`/`Value` igual a um item | não diferencia maiúsculas | diferencia |
| ComboBox: `Text = ""` com `Style = 2` | erro 380 | tira a seleção |
| ComboBox: decimal em `ColumnWidths`/`ListWidth` | sempre ponto | formato do Windows |
| TextBox e ComboBox: desfazer | só Alt+Backspace | Ctrl+Z ou Alt+Backspace |
| TextBox: `TabKeyBehavior`, `IntegralHeight`, `EnterFieldBehavior` | sem efeito | funcionam |
| Roda do mouse em TextBox `MultiLine` e ListBox | não rola o texto nem a lista | rola |
| `PageUp`/`PageDown` no SpinButton | anda 1 | anda 10 × `SmallChange` |
| ListView: primeiro item de uma lista vazia | entra selecionado | entra sem seleção |

**Nos dois modos:** valor ou cor inválidos dão **erro 380**, e `Font = Nothing` dá erro 5. `KeyCode.Value = 0` (no
`KeyDown`) ou `KeyAscii.Value = 0` (no `KeyPress`) cancela a tecla; `KeyCode = 0`, **sem o `.Value`, não faz nada**.
`AutoSize` é aceito e não tem efeito. `MouseIcon` só aceita ícone ou cursor.

### O que revisar numa aplicação convertida

1. 🔴 **Ordem dos objetos:** `ListBox`, `TreeView` e `ListView` originais ficam sempre por cima; os nativos seguem a
   ordem da Tela, e um desenho à frente passa a cobri-los. Use `BringToFront` ou mude a ordem no Studio.
2. **Links em `FlipHorizontal`/`FlipVertical`** mostram `???`: essas propriedades não existem nos nativos.
3. **`Image.Picture` sem figura** devolve um objeto com `Type = 0`, não `Nothing`: troque `Picture Is Nothing` por
   `Picture.Type = 0`.
4. **`ListBox.Value` sem seleção** é `Null`; no MSForms é `""`. `If lst.Value = "" Then` deixa de entrar: teste
   `lst.ListIndex = -1` *(medido no 7.0.699)*.
5. **Scripts que não rodam mais:** `BeforeDragOver`, `BeforeDropOrPaste` e `Error` (MSForms) e os eventos `OLE*`
   (MSComctlLib). Quem arrasta e solta no TreeView/ListView precisa do `-LEGACYACTIVEX`, só em x86.
6. **Itens e nós não ficam salvos na Tela**, como no original: preencha a lista por script.
7. **Desabilitar ou esconder o grupo** faz o TreeView e o ListView pararem de responder ao mouse.
8. **Associação ao `SelectedItem`** do TreeView/ListView acompanha a seleção (o valor é o texto);
   `SelectedItem.Text` ou `Nodes.Count` numa associação não se conecta: use script.

### Tecla de atalho (`Accelerator`), >= 7.0.711

Com caractere que pede Shift ou AltGr, a combinação muda com o modo. Teclado ABNT2:

| `Accelerator` | Strict | Normal |
|---|---|---|
| `+` | Alt+= | Alt+Shift+= ou Alt com o `+` numérico |
| `:` | Alt+; | Alt+Shift+; |
| `@` | Alt+2 | Alt+Shift+2 |
| `/` | Alt+Q | Alt+/ |
| `?` | Alt+W | Alt+Shift+/ |

No Normal o atalho também funciona sem o Alt quando o controle tem o foco, e `~`, `^` e `´` não servem de atalho. Do
7.0.711 ao 7.0.718, evite muitos objetos com `Accelerator` no Normal na mesma Tela.

### `Locked = True`: o que cada controle ainda faz (>= 7.0.720)

- **ListBox**, nos dois modos: só gera `MouseMove`. Não gera `MouseDown`, `MouseUp`, `DblClick`, `KeyDown`, `KeyPress` nem
  `KeyUp`. A barra de rolagem e o foco continuam funcionando, e os eventos voltam ao desligar o `Locked`.
- **TextBox e ComboBox:** geram os eventos de mouse e de teclado. `Cut` e `Paste` por script não fazem nada e `CanPaste` é
  `False`; `Copy`, `Text`, `Value` e `SelText` por script continuam valendo.
- **CommandButton, ToggleButton, CheckBox e OptionButton:** geram `MouseMove` e os eventos de teclado.
- Até o 7.0.719, o ListBox bloqueado gerava todos os eventos, e `Cut`/`Paste` alteravam o texto: num script que precise
  rodar nesses builds, teste o `Locked` antes.

### Trocar a tecla no `KeyDown` (`KeyCode.Value = <outra>`), >= 7.0.720

- **TextBox, ComboBox e ListBox:** se o controle usa a tecla nova (seta, Delete, F4), só ela vale. Se não usa (A por B), o
  caractere **original** é digitado: para trocar a letra, use `KeyAscii.Value` no `KeyPress`.
- **Trocar por Tab** passa o foco para o próximo objeto, ou para o anterior com Shift. Vale também nos botões, no
  SpinButton e na ScrollBar. No TextBox com `TabKeyBehavior`, o foco fica e a letra é digitada.
- **Trocar por Enter** passa o foco sem digitar a letra no objeto seguinte.
- Até o 7.0.719, no TextBox, no ComboBox e no ListBox, a tecla nova agia **e** a original era digitada. Nesses builds, use
  `KeyCode.Value = 0` e faça a ação por script. Nos quatro botões a troca funciona desde o 7.0.719.

### Teclas do ComboBox e do ListBox no Strict, >= 7.0.720 (o Normal não mudou)

| Controle | Tecla | O que faz |
|---|---|---|
| ComboBox `Style = 2` | Home, End | primeiro e último item, com `Change` e `Click` |
| ComboBox `Style = 2` | Backspace | primeiro item, só com `Change`; nada com `MatchEntry = 2` |
| ComboBox `Style = 2` | Enter, lista fechada | o foco **fica** |
| ComboBox `Style = 0` | Enter | passa o foco; com Shift ou Ctrl, o foco fica e sai o `KeyPress` |
| ListBox sem item selecionado | seta para baixo, PageDown | contam a partir do primeiro item |
| ListBox `MultiSelect = 1` | Ctrl+Espaço | marca ou desmarca o item |
| ListBox `MultiSelect = 2` | Espaço | não faz nada |

### ComboBox com o `Value` ligado a um Tag nos dois sentidos

Funciona nos dois modos desde o **7.0.721**. **Até o 7.0.720**, não associe a um Tag o `Value` de um ComboBox em que o
usuário digita: grave o Tag por script (no Strict, a associação serve se `BoundColumn` for igual a `TextColumn`). Em
qualquer build, como no MSForms:

- Textos repetidos na lista: com a associação, vale o **primeiro** item com aquele texto. Itens com o mesmo `Value` e textos
  diferentes atrapalham a digitação: dê um `Value` único a cada item.
- Strict com `BoundColumn` diferente de `TextColumn`: um texto que não está na lista pode ser apagado.
- Normal com `BoundColumn = 0`: digitar um número escolhe o item dessa posição.

---

## O menu `Inserir → MSForms`

O Studio expõe um conjunto **amplo** em **Inserir → MSForms**. Esta skill **detalha** o núcleo de 10 controles de uso comum; os demais (família `HTML*`, `Frame`, `Image`, `MultiPage`, `TabStrip`, `UserForm`) **existem e são inseríveis** — apenas ainda não têm o detalhamento de API aqui.

### Núcleo detalhado nesta skill (10)

```
MS Forms controls (ActiveX placed inside a Screen)
  ├── CheckBox        (MdcCheckBox)       checkable Yes/No/Null
  ├── ComboBox        (MdcCombo)          combobox = dropdown list + text input
  ├── CommandButton                       click button (⚠️ ver nota: 2 classes)
  ├── Label                               static text label (NO events!)
  ├── ListBox         (MdcList)           listbox (no events!)
  ├── OptionButton    (MdcOptionButton)   radio button
  ├── ScrollBar                           horizontal/vertical scrollbar
  ├── SpinButton                          up/down increment buttons
  ├── TextBox         (MdcText)           multi-line text editor
  └── ToggleButton    (MdcToggleButton)   On/Off button
```

> 🔴 **Nome para o `AddObject` = o ClassName do MSForms, não o apelido interno `Mdc*`.** Medido no Power x64
> 7.0.699 (`tela.AddObject(nome, True)`): `"ListBox"` e `"MSForms.ListBox"` → `TypeName = ListBox`;
> `"ComboBox"`/`"MSForms.ComboBox"` → `ComboBox`; `"TextBox"`/`"MSForms.TextBox"` → `TextBox`. Já **`"List"`,
> `"MSForms.List"`, `"Combo"` e `"Text"` dão `0x80004005`** (classe inexistente). Os títulos `List`/`Combo`/`Text` das
> seções abaixo são só o apelido; o ClassName é sempre o da coluna da esquerda acima. Nomes aceitos, com ou sem o prefixo
> `MSForms.`: `CheckBox`, `ComboBox`, `CommandButton`, `Image`, `Label`, `ListBox`, `OptionButton`, `ScrollBar`,
> `SpinButton`, `TextBox`, `ToggleButton`.

### Outros controles do menu — EXISTEM, detalhe ainda TBD

> 🔴 **Correção:** uma versão anterior desta skill afirmava que `Frame`/`MultiPage`/`TabStrip`/`Image` "não fazem parte do subconjunto Elipse". **Errado** — o menu **Inserir → MSForms** os lista (confirmado via screenshot do menu). A skill apenas **não os detalhava**.

🟢 **Instanciam por SCRIPT — validado 7.0.561:** `AddObject("MSForms.<Nome>", True, "Nome")` criou **todos os 15 do menu** com `Err=0`, **tanto numa Tela quanto dentro de um XControl** (incl. `Frame`/`Image`/`MultiPage`/`TabStrip`/`UserForm`). ClassName = **`MSForms.<Nome>`**. Na 7.0, os nomes que têm substituto (inclusive `MSForms.Image`) criam o **nativo**; ver "Controles nativos (E3Controls)". Confirmados no menu mas **ainda NÃO detalhados** aqui (não documentar propriedades por chute — pedir screenshot do painel de Propriedades quando precisar):

| Controle | O que é (resumo) |
|----------|------------------|
| `Frame` | Contêiner/agrupador de controles (**≠** Frame de navegação do Viewer — ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)) |
| `Image` | Exibe uma imagem |
| `MultiPage` | Múltiplas páginas (abas internas) |
| `TabStrip` | Faixa de abas |
| `UserForm` | Formulário contêiner |
| **Família `HTML*`** (10) | `HTMLCheckbox`, `HTMLHidden`, `HTMLImage`, `HTMLOption`, `HTMLPassword`, `HTMLReset`, `HTMLSelect`, `HTMLSubmit`, `HTMLText`, `HTMLTextArea` — controles estilo formulário-web |

> ℹ️ Para layout **tipo abas/navegação** entre Telas no Viewer, ainda costuma ser preferível o FrameSet do Viewer ([`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)); `MultiPage`/`TabStrip` agrupam dentro de **uma** Tela.

---

## Quick patterns

### Populate a ComboBox

```vb
Sub Tela_OnPreShow(arg)
    Dim cb : Set cb = Screen.Item("ComboBox1")
    cb.Clear
    cb.AddItem "Tanque 1"
    cb.AddItem "Tanque 2"
    cb.AddItem "Tanque 3"
    cb.ListIndex = 0                ' select first item
End Sub
```

### React to ComboBox selection change

```vb
' Click is inherited from formevents — fires for both keyboard and mouse selection.
Sub ComboBox1_Click()
    Dim sel : sel = Screen.Item("ComboBox1").Value
    Screen.Item("LabelSelecionado").Caption = "Selecionado: " & sel
End Sub
```

### Multi-select List → array of indices

```vb
Sub BtnUsar_Click()
    Dim lst, i, msg
    Set lst = Screen.Item("List1")
    msg = ""
    For i = 0 To lst.ListCount - 1
        If lst.Selected(i) Then
            msg = msg & lst.List(i) & vbCrLf
        End If
    Next
    MsgBox msg
End Sub
```

### Read a TextBox (Text/MdcText) value

```vb
Sub BtnLogin_Click()
    user = Screen.Item("TxtUser").Value
    pass = Screen.Item("TxtSenha").Value      ' if PasswordChar set, value still readable
    ' ... auth logic
End Sub
```

### ScrollBar driving a numeric value

```vb
Sub Scrollbar1_Scroll()
    Screen.Item("DisplaySetpoint").Value = Screen.Item("Scrollbar1").Value
End Sub
```

### SpinButton increment/decrement

```vb
Sub Spinbutton1_SpinUp()
    Screen.Item("DisplaySetpoint").Value = Screen.Item("DisplaySetpoint").Value + 1
End Sub
Sub Spinbutton1_SpinDown()
    Screen.Item("DisplaySetpoint").Value = Screen.Item("DisplaySetpoint").Value - 1
End Sub
```

### OptionButton groups (mutually exclusive)

**`GroupName` WORKS** (since E3 3.1 build 140): OptionButtons on the same Screen that share the same `GroupName` are mutually exclusive. The scope is the **whole Screen**, including OptionButtons inside Groups — the E3 container hands the OptionButton every leaf object of the Screen. An **empty `GroupName` is also a group**: all OptionButtons left without `GroupName` on a Screen uncheck each other. For two independent sets on the same Screen, give each set a distinct `GroupName`.

> History: up to E3 3.1 build 139 the container did not enumerate its objects, so `GroupName` had no effect and several OptionButtons could stay checked at once; old applications that handled the exclusivity by script had all their OptionButtons merged into one group after the upgrade (by design).

```vb
Sub BtnSalvar_Click()
    If Screen.Item("OptManual").Value Then modo = "Manual"
    If Screen.Item("OptAuto").Value   Then modo = "Auto"
    If Screen.Item("OptDesligado").Value Then modo = "Desligado"
End Sub
```

### Toggle button as enable/disable

```vb
Sub ToggleBomba_Click()
    Dim ligar : ligar = Screen.Item("ToggleBomba").Value     ' Boolean
    Application.GetObject("Dados.Bomba.Setpoint").Value = ligar
End Sub
```

---

## Common events (`formevents`) — shared by ALL controls

| Event | Parameters |
|-------|------------|
| `BeforeDragOver(Index, Cancel, Data, X, Y, DragState, Effect, Shift)` | Drag is moving over the control. Set `Cancel = True` to forbid drop. |
| `BeforeDropOrPaste(Index, Cancel, Action, Data, X, Y, Effect, Shift)` | Drop or paste about to happen. |
| `Error(Number, Description, SCode, Source, HelpFile, HelpContext, CancelDisplay)` | An error occurred on this control. Set `CancelDisplay = True` to swallow the default error dialog. |
| `KeyPress(KeyAscii)` | ANSI key pressed. Same caveats as for native screens — Tab/Del/arrows don't fire here. |

> `BeforeDragOver`, `BeforeDropOrPaste` e `Error` só existem no ActiveX (`-LEGACYACTIVEX`); os controles nativos da 7.0 não
> têm esses eventos.

Plus standard inherited events: `Click`, `DblClick`, `KeyDown(KeyCode, Shift)`, `KeyUp(KeyCode, Shift)`, `MouseDown`, `MouseUp`, `MouseMove` (per control as documented).

### Per-control extra events

| Control | Specific event |
|---------|---------------|
| `Combo` | `DropButtonClick()` |
| `Text` | `DropButtonClick()` |
| `ScrollBar` | `Scroll()` |
| `SpinButton` | `SpinUp()`, `SpinDown()` |
| `CommandButton`, `ToggleButton` | only `MouseMove` listed (plus inherited) |
| `Label`, `CheckBox`, `OptionButton`, `List` | **no extra events** — use the inherited ones (Click, etc.) |

---

## Common properties (most controls)

| Property | Default | Meaning |
|----------|---------|---------|
| `Accelerator` | `""` | Underlined letter shortcut (`&` in `Caption`) |
| `AutoSize` | False | Accepted, no effect in E3 |
| `BackStyle` | `1` (Opaque) | See enum below |
| `Caption` | — | Visible text |
| `Font` | Arial | Sub-object — see below |
| `Locked` | False | Disable editing (still tabable, unlike `Enabled`) |
| `Picture` | — | Bitmap — assign via `LoadPicture("path")` |
| `PicturePosition` | `7` (AboveCenter) | See enum below — **13 values** |
| `SpecialEffect` | `2` (Sunken) | See enum below |
| `TextAlign` | `1` (Left) | See enum below — **starts at 1**, not 0 |
| `WordWrap` | True | Wrap text |
| `Locked` | False | Read-only (different from `Enabled`) |

---

## All confirmed enums

### `BackStyle` (CheckBox, Combo, CommandButton, Label, OptionButton, Text, ToggleButton)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmBackStyleTransparent` | Background not drawn |
| `1` | `fmBackStyleOpaque` | Background drawn (**default**) |

> **Note:** does NOT affect bitmap transparency — use an external editor for that.

### `SpecialEffect` (most controls) — **has gaps 4, 5**

| Value | Constant | Look |
|-------|----------|------|
| `0` | `fmSpecialEffectFlat` | Flat with border highlight |
| `1` | `fmSpecialEffectRaised` | Raised (3D out) |
| `2` | `fmSpecialEffectSunken` | Sunken (**default**) |
| `3` | `fmSpecialEffectEtched` | Etched border |
| `6` | `fmSpecialEffectBump` | Bump |

> `CheckBox`, `OptionButton`, `ToggleButton` only support `0` and `2`.

### `TextAlign` — **starts at 1!**

| Value | Constant | Effect |
|-------|----------|--------|
| `1` | `fmTextAlignLeft` | Left (**default**) |
| `2` | `fmTextAlignCenter` | Center |
| `3` | `fmTextAlignRight` | Right |

### `Alignment` (caption position — CheckBox, OptionButton, ToggleButton)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmAlignmentLeft` | Caption on the left of the box/circle |
| `1` | `fmAlignmentRight` | Caption on the right (**default**) |

### `PicturePosition` — **13 values 0-12**

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmPicturePositionLeftTop` | Picture left, caption-top-aligned |
| `1` | `fmPicturePositionLeftCenter` | Picture left, caption-centered |
| `2` | `fmPicturePositionLeftBottom` | Picture left, caption-bottom |
| `3` | `fmPicturePositionRightTop` | Picture right, caption-top |
| `4` | `fmPicturePositionRightCenter` | Picture right, caption-centered |
| `5` | `fmPicturePositionRightBottom` | Picture right, caption-bottom |
| `6` | `fmPicturePositionAboveLeft` | Picture above, caption-left |
| `7` | `fmPicturePositionAboveCenter` | Picture above, caption-centered (**default**) |
| `8` | `fmPicturePositionAboveRight` | Picture above, caption-right |
| `9` | `fmPicturePositionBelowLeft` | Picture below, caption-left |
| `10` | `fmPicturePositionBelowCenter` | Picture below, caption-centered |
| `11` | `fmPicturePositionBelowRight` | Picture below, caption-right |
| `12` | `fmPicturePositionCenter` | Picture centered, caption overlaid |

### `Orientation` (ScrollBar, SpinButton)

| Value | Constant | Effect |
|-------|----------|--------|
| `-1` | `fmOrientationAuto` | Auto-detect from dimensions (**default**) |
| `0` | `fmOrientationVertical` | Vertical |
| `1` | `fmOrientationHorizontal` | Horizontal |

### `Combo.Style` — **pula 1!**

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmStyleDropDownCombo` | Edit + dropdown list (**default**) |
| `2` | `fmStyleDropDownList` | Dropdown only (no text input) |

### `Combo.DropButtonStyle`

| Value | Constant | Symbol |
|-------|----------|--------|
| `0` | `fmDropButtonStylePlain` | No symbol |
| `1` | `fmDropButtonStyleArrow` | Down arrow (**default**) |
| `2` | `fmDropButtonStyleEllipsis` | `...` |
| `3` | `fmDropButtonStyleReduce` | Underscore |

### `Combo.ShowDropButtonWhen`

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmShowDropButtonWhenNever` | Never |
| `1` | `fmShowDropButtonWhenFocus` | Only on focus |
| `2` | `fmShowDropButtonWhenAlways` | Always (**default**) |

### `MatchEntry` (Combo, List)

| Value | Constant | Behavior |
|-------|----------|----------|
| `0` | `fmMatchEntryFirstLetter` | Match on first typed letter (cycles) |
| `1` | `fmMatchEntryComplete` | Incremental match (**default**) |
| `2` | `fmMatchEntryNone` | No search |

### `List.MultiSelect`

| Value | Constant | Behavior |
|-------|----------|----------|
| `0` | `fmMultiSelectSingle` | Single selection (**default**) |
| `1` | `fmMultiSelectMulti` | Click/space toggles items individually |
| `2` | `fmMultiSelectExtended` | Shift/Ctrl for range/multi (Windows-style) |

### `Text.ScrollBars`

| Value | Constant | Bars |
|-------|----------|------|
| `0` | `fmScrollBarsNone` | None (**default**) |
| `1` | `fmScrollBarsHorizontal` | Horizontal |
| `2` | `fmScrollBarsVertical` | Vertical |
| `3` | `fmScrollBarsBoth` | Both |

### `DragBehavior` (Combo, Text)

| Value | Constant | Effect |
|-------|----------|--------|
| `0` | `fmDragBehaviorDisabled` | Disabled (**default**) |
| `1` | `fmDragBehaviorEnabled` | Enabled |

### `EnterFieldBehavior` (Combo, Text)

| Value | Constant | Behavior on Tab into field |
|-------|----------|---------------------------|
| `0` | `fmEnterFieldBehaviorSelectAll` | Select all (**default**) |
| `1` | `fmEnterFieldBehaviorRecallSelection` | Keep previous selection |

---

## Per-control detail

### `CheckBox` (MdcCheckBox)

Props: `Accelerator`, `Alignment` (0/1), `AutoSize`, `BackStyle`, `Caption`, `Font`, `GroupName` (unused — compat), `Locked`, `Picture`, `PicturePosition`, `SpecialEffect` (0/2 only), `TextAlign`, **`TripleState`** (allow Null state — 3 states: False/True/Null), `Value`, `WordWrap`.

```vb
Screen.Item("CheckBox1").Value = True
If IsNull(Screen.Item("CheckBox1").Value) Then ' Tripple state in Null
```

### `Combo` (MdcCombo) — combobox · ClassName **`ComboBox`**

**Methods:** `AddItem([pvargItem], [pvargIndex])`, `Clear`, `RemoveItem(pvargIndex)`, `Copy`, `Cut`, `Paste`, `DropDown` (open list).

**Event:** `DropButtonClick`.

**Key properties:**
- Multi-column: `ColumnCount`, `ColumnHeads`, `ColumnWidths` (e.g., `"50;100;75"`), `BoundColumn`, `TextColumn`, `Column(col, row)`
- Selection: `ListIndex` (0-based; `-1` = none), `Value`, `Text`, `ListCount`, `List(idx)`, `TopIndex`
- Behavior: `Style` (0/2), `MatchEntry`, `MatchRequired`, `MatchFound` (RO), `MaxLength` (0 = unlimited), `AutoTab`, `AutoWordSelect`, `IMEMode`, `EnterFieldBehavior`, `DragBehavior`, `HideSelection`
- Visual: `ShowDropButtonWhen`, `DropButtonStyle`, `ListRows`, `ListStyle`, `ListWidth`, `SpecialEffect`
- Border: `BorderColor`, `BorderStyle`
- Selection state: `SelStart`, `SelLength`, `SelText`, `SelectionMargin`
- Cursor: `CurX`, `CurTargetX`, `LineCount`
- Other: `CanPaste`, `TextLength`, `TextAlign`, `Locked`, `Font`, `AutoSize`, `BackStyle`

### `CommandButton` — ⚠️ EXISTEM DOIS com o mesmo nome curto

> 🔴 **LEIA ANTES DE CRIAR UM "botão" POR SCRIPT.** Há **duas** classes distintas que aparecem como "botão" no Studio, ambas com `Caption`/`Picture`/evento `Click`:
>
> | | `Panel.CommandButton` | `MSForms.CommandButton` |
> |---|------------------------|--------------------------|
> | Família | **Nativo Elipse** (Panel) | **ActiveX MS Forms** (foco deste doc) |
> | Prefixo dos enums no painel | **`e3c…`** — `e3cBackStyleOpaque`, `e3cPicturePositionAboveCenter`, `e3cMousePointerDefault` | **`fm…`** — `fmBackStyleOpaque`, `fmPicturePositionAboveCenter`, `fmMousePointerDefault` |
> | Props exclusivas | `MSFormsCompatibility` (`AutoSize` existe, sem efeito; não tem `FlipHorizontal`/`FlipVertical`) | **`AutoSize`, `FlipHorizontal`, `FlipVertical`** |
> | Props em comum | `Caption`, `Picture`, `PicturePosition`, `WordWrap`, `Accelerator`, `Enabled`, `Locked`, `MouseIcon`, `MousePointer`, `TabStop`, `TakeFocusOnClick`, `Tip`, `Visible`, `Font`, `ForeColor`, `BackColor`, `BackStyle`, `Layer` | (as mesmas) |
>
> **Como saber qual está na Tela:** o **título da janela de Propriedades** mostra a classe — `'Botao1' (Panel.CommandButton)` vs `'Botao1' (MSForms.CommandButton)`. Sem o título, o **prefixo dos enums** decide: `e3c…` = Panel nativo, `fm…` = MS Forms. *(Confirmado via painel de Propriedades do Studio.)*

> **De onde vem o `Panel.CommandButton` nativo: o menu `Inserir → Controles`** (família **E3Controls**, v7.0). São controles **nativos** do E3, com o mesmo desenho do MSForms e sem depender dele. A lista completa, os modos Strict e Normal e o que muda numa aplicação convertida estão em **"Controles nativos (E3Controls)"**. Regra do menu: **`Inserir → Controles`** = nativo E3 (`e3c…`); **`Inserir → MSForms`** = ActiveX (`fm…`).

> 🔘 **Os dois CommandButton + `DrawString` são todas escolhas legítimas para "botão" em Tela:**
> - `MSForms.CommandButton` / `Panel.CommandButton` — botão com aparência de botão (3D, `Accelerator` Alt+X, `TakeFocusOnClick`).
> - [`DrawString`](../elipse-screen-objects/SKILL.md) (nativo Elipse) — um Texto com evento `Click` + Background colorido; é a abordagem dos tutoriais do produto ("Selecione o **Texto** 'Entrar'…"). Mais customizável, sem visual Windows 3D.
>
> 💡 **Ao GERAR botões por script, prefira `DrawString`** — é o mais previsível de criar via código (na 7.0, qualquer nome de CommandButton cria o nativo, salvo com `-LEGACYACTIVEX`). **Respeite o termo do usuário:** pediu "botão"/"CommandButton" → CommandButton; pediu "Texto"/"DrawString" → DrawString; seguindo um tutorial → o que o tutorial pedir.

**`MSForms.CommandButton` props:** `Accelerator`, `AutoSize`, `BackStyle` (enum `fm…`), `Caption`, `Font`, `Locked`, `Picture`, `PicturePosition` (enum `fm…`), `TakeFocusOnClick`, `WordWrap`, mais as comuns que o Elipse adiciona ao ActiveX (`Layer`, `Tip`, `MouseIcon`, `MousePointer`, `ForeColor`, `BackColor`, `Enabled`, `Visible`, `TabStop`). Event: only `MouseMove` (Click comes from formevents).

### `LabelControl` — static text

**No events, no methods.** Pure decoration.

Props: `Accelerator`, `AutoSize`, `BackStyle`, `BorderColor`, `BorderStyle`, `Caption`, `Font`, `Picture`, `PicturePosition`, `SpecialEffect`, `TextAlign`, `WordWrap`.

### `List` (MdcList) — listbox · ClassName **`ListBox`** (`AddObject "List"` falha)

**Methods:** `AddItem([pvargItem], [pvargIndex])`, `Clear`, `RemoveItem(pvargIndex)`.

**No events** specific to the list — use inherited (Click, DblClick, ...).

Props mostly same as Combo plus:
- **`MultiSelect`** (0/1/2 — see enum)
- **`Selected(Index)`** — per-item read/write (only when multi-select)
- `IntegralHeight`

Lacks Combo's editor-style features: no SelStart/Length/Text, no MatchRequired, no DropDown.

**Keyboard navigation in the Viewer (7.0.687 or later).** Since
**7.0.687** the ListBox navigates with the keyboard in the Viewer: arrows, PgUp/PgDn, Home/End, typing (`MatchEntry`
Complete and FirstLetter) and Space in multi-select change the selection. 🕰️ **Up to 7.0.686** the ListBox got focus
and fired the keyboard events, but those keys did **not** move the selection; the workaround was the mouse, or handling
the keys in `KeyDown` (setting `ListIndex`/`Selected`). The fix lets any **windowed** ActiveX that registers itself as
the active object receive the keys (the E3Browser goes through the same path); windowless controls are unchanged.
MSForms' own behavior is kept (same as in Office): with extended `MultiSelect`, Shift+arrow only moves the cursor, and
the mouse wheel does not scroll the list.

**`IntegralHeight = True` (the default) no longer draws "zoomed" (7.0.688 or later).** 🕰️ **Up to 7.0.687** a ListBox with `IntegralHeight = True` resized itself to a whole
number of lines and the E3 ignored that resize request, so the control drew with a scale between the two sizes: line
spacing differing per object for the same font, text and border bigger than configured (also in the Studio), and each
`Font` change by script shrank it further, down to one line, leaving traces on the Screen. Workaround then:
`IntegralHeight = False`. Since **7.0.688** the container reasserts the object's own rectangle, and the control draws at
real scale (100%) in the Studio and the Viewer, with no shrinking on font changes. ⚠️ **Behavior change:** an
application tuned to the old "zoomed" look now sees the control at its real size. The fix is in the ActiveX container,
so it applies to any ActiveX that resizes itself.

### `OptionButton` (MdcOptionButton) — radio

Same as CheckBox: `Alignment`, `AutoSize`, `BackStyle`, `Caption`, `Font`, `GroupName`, `Locked`, `Picture`, `PicturePosition`, `SpecialEffect` (0/2), `TextAlign`, `TripleState`, `Value` (Boolean), `WordWrap`, `Accelerator`.

> **Group exclusivity follows `GroupName`** across the whole Screen (Groups included); empty `GroupName` = one shared group. See *OptionButton groups* above.

### `ScrollBar`

Event: `Scroll` (fired during drag).

Props: `Delay`, `LargeChange`, `Max`, `Min`, `Orientation` (-1/0/1), `ProportionalThumb` (True), `SmallChange` (1), `Value`.

### `SpinButton`

Events: `SpinUp`, `SpinDown`.

Props: `Delay` (50 ms — first event immediate, second after 5×Delay = 250 ms, then every Delay), `Max`, `Min`, `Orientation` (-1/0/1), `SmallChange` (1), `Value`.

### `Text` (MdcText) — multi-line text editor · ClassName **`TextBox`**

**Methods:** `Copy`, `Cut`, `Paste`. **No AddItem** (it's a text editor).

**Event:** `DropButtonClick`.

Key props:
- **`Multiline`** — multi-line input
- `WordWrap`, `MaxLength` (0=unlimited), `PasswordChar` (mask character)
- `ScrollBars` (0-3), `TabKeyBehavior`, `EnterKeyBehavior` — keyboard handling
- `EnterFieldBehavior`, `DragBehavior`, `HideSelection`, `SelectionMargin`, `IMEMode`, `IntegralHeight`
- Cursor: `CurLine`, `CurX`, `CurTargetX`
- Selection: `SelStart`, `SelLength`, `SelText`, `TextLength`
- Other: `AutoSize`, `AutoTab`, `AutoWordSelect`, `BackStyle`, `BorderColor`, `BorderStyle`, `CanPaste`, `Font`, `Locked`, `SpecialEffect`, `Text`, `TextAlign`, `Value`

### `ToggleButton` (MdcToggleButton) — On/Off

Same as CheckBox but visually a button. Props: `Accelerator`, `Alignment`, `AutoSize`, `BackStyle`, `Caption`, `Font`, `GroupName` (unused), `Locked`, `Picture`, `PicturePosition`, `SpecialEffect`, `TextAlign`, `TripleState`, `Value` (Boolean), `WordWrap`. Event: only `MouseMove`.

---

## `Font` sub-object

Returned by `.Font` property (NOT for ScrollBar/SpinButton). **Cannot be used in Associations.**

Properties: `Bold`, `Italic`, `Underline`, `Strikethrough`, `Name`, `Size`, `Weight`, `Charset`.

```vb
With Screen.Item("CommandButton1").Font
    .Name = "Tahoma"
    .Size = 12
    .Bold = True
End With
```

---

## `LoadPicture` — for `.Picture` properties

The standard `LoadPicture(path)` VBScript function returns a picture handle assignable to `.Picture`.

```vb
Screen.Item("CommandButton1").Picture = LoadPicture("C:\Pasta\img.png")
```

> 🖼️ **Transparência ESTRANHA com GIF-sem-alpha / JPG / BMP:** o MSForms usa a **cor do pixel do canto inferior esquerdo como transparente** — render diferente de qualquer outro visualizador. Use **WMF/EMF, GIF com transparência ou ícone/cursor** (transparência embutida) para evitar surpresa. Ver "Notes & gotchas" abaixo.

To **clear** the picture, click the property value in Studio and press **DEL** (not BACKSPACE).

---

## Common patterns deep-dive

### A 3-column ComboBox (e.g., showing ID + Name + Status)

```vb
Sub Tela_OnPreShow(arg)
    Dim cb : Set cb = Screen.Item("ComboBox1")
    cb.ColumnCount  = 3
    cb.ColumnWidths = "50;200;100"
    cb.ColumnHeads  = True
    cb.BoundColumn  = 1                ' .Value returns column 1 (ID)
    cb.TextColumn   = 2                ' Display column 2 (Name)
    ' Add a row by calling AddItem then setting other columns:
    cb.AddItem "ID01"
    cb.Column(1, cb.ListCount-1) = "Bomba A"
    cb.Column(2, cb.ListCount-1) = "OK"
End Sub
```

### Filtering with `MatchEntry` and validating with `MatchRequired`

```vb
' Combo only accepts values from the list (cannot type freeform):
Set cb = Screen.Item("ComboBox1")
cb.MatchEntry    = 1                  ' fmMatchEntryComplete (incremental search)
cb.MatchRequired = True
```

If the user types something that doesn't exist, they cannot leave the field (focus stays).

### Programmatic clear+repopulate List

```vb
Sub BtnRefresh_Click()
    Dim lst, i
    Set lst = Screen.Item("List1")
    lst.Clear
    For i = 1 To 10
        lst.AddItem "Item " & i
    Next
End Sub
```

### Login dialog with PasswordChar

```vb
' At design time (or runtime):
Screen.Item("TxtSenha").PasswordChar = "*"

Sub BtnEntrar_Click()
    Dim u, p
    u = Screen.Item("TxtUser").Value
    p = Screen.Item("TxtSenha").Value     ' real value still accessible
    If [?Server].Security.CheckPassword(u, p) Then
        ' ... login
    End If
End Sub
```

### Cancel a drop on a TextBox

Só no ActiveX (`-LEGACYACTIVEX`): o `TextBox` nativo não tem esse evento.

```vb
Sub Text1_BeforeDropOrPaste(Index, Cancel, Action, Data, X, Y, Effect, Shift)
    ' Forbid drag-and-drop into this field:
    Cancel = True
End Sub
```

---

## Notes & gotchas

- **🔴 DOIS `CommandButton` com o mesmo nome curto:** `Panel.CommandButton` (nativo Elipse, enums `e3c…`, menu `Inserir → Controles`) e `MSForms.CommandButton` (ActiveX, enums `fm…`, menu `Inserir → MSForms`). Não são a mesma classe. Identifique pelo título do painel de Propriedades ou pelo prefixo dos enums. Por script, sem `-LEGACYACTIVEX`, os dois nomes criam o nativo. Ver a seção `CommandButton` acima.
- **🖼️ MSForms desenha a imagem do botão de forma "estranha" (transparência pelo canto inferior esquerdo):** se a `Picture` for **GIF sem transparência, JPG ou BMP**, o MSForms usa a **cor do pixel do canto inferior esquerdo como transparente** — renderizando diferente de qualquer outro visualizador. **WMF/EMF, GIF com transparência, e ícones/cursores** desenham normal (transparência embutida no formato). É comportamento do MSForms, e os botões e o `Label` nativos fazem igual. **BMP de 32 bits:** só fica transparente o ponto que tem a cor do canto **e** alfa 0; com qualquer outro alfa a figura aparece inteira (no MSForms e, desde o 7.0.720, nos nativos). Até o 7.0.719, nos nativos, salve a figura em 24 bits, com o canto numa cor que não apareça no resto. O `Image`, nativo ou do MSForms, mostra a figura como ela é.
- **`TextAlign` starts at 1**, not 0! (1 Left default / 2 Center / 3 Right)
- **`SpecialEffect` has gaps** (jumps from `3 Etched` to `6 Bump` — values 4 and 5 don't exist).
- **`Combo.Style` skips value 1** — only `0` (DropDownCombo) and `2` (DropDownList) are valid.
- **`PicturePosition` has 13 values 0-12** — far more than the screen-object equivalent (5).
- **`GroupName` works** (since E3 3.1 build 140): OptionButtons with the same `GroupName` on the same Screen are exclusive, and an empty `GroupName` counts as one group — set distinct names to keep sets independent.
- **`AddItem` doesn't take column data** — for multi-column, call `AddItem`, then set `cb.Column(col, lastRow)`.
- **`Selected(Index)` only writable when `MultiSelect ≠ 0`** — use `ListIndex`/`Value` for single-select.
- **`Locked` ≠ `Enabled`** — `Locked = True` still allows focus & tab (just no edit); `Enabled = False` greys out completely.
- **`LoadPicture` to clear** — assigning `Nothing` may not work; use the Studio DEL trick.
- **`Font` is NOT for Associations** — only direct script assignment.
- **`Frame`, `MultiPage`, `TabStrip`, `Image`, `UserForm` + família `HTML*` EXISTEM** no menu Inserir → MSForms (corrigido — versão anterior afirmava erroneamente que não existiam). Esta skill só não detalha a API deles ainda; ver seção "Outros controles do menu". Para navegação tipo abas entre Telas, ver também `elipse-frame-viewer-setup`.
- **MS Forms vs native screen objects** — for SCADA aesthetics, prefer native `DrawString`/`DrawScale`. For data-entry forms (login, config dialogs, lists), MS Forms are easier.
- **ScrollBar's `LargeChange`** is the jump amount when clicking the track outside the thumb (e.g., Page Up area).
- **SpinButton timing** — `Delay = 50` ms means: first event immediate, second after 250 ms (5×Delay), then 50 ms per event.

