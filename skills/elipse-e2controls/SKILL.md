---
name: elipse-e2controls
description: >
  Elipse E3/Power 7 controles ActiveX família "E2" (visuais sobre os nativos).
  **NÃO são 1ª escolha**: para botão/display/texto genérico prefira NATIVO
  (DrawString/DrawScale/DrawTank) ou MS Forms (CommandButton/TextBox); use E2 SÓ
  se pedido ou o projeto já usa — brilham em nichos: multi-ZONA
  (cor/mensagem/figura por faixa) e velocímetro analógico. Controles: E2Display,
  E2Text (cor/mensagem por ZONAS), E2Button, E2Setpoint, E2Gauge (velocímetro
  Lo/Hi), E2Animation (figura por ZONAS), E2Bitmap. ⚠️ E2 usa OLE_COLOR (RGB,
  RGB() direto), NÃO ECO_COLOR (BGR Elipse) — verde/azul divergem dos nativos.
  **E2Button = 2 ESTADOS independentes (0/1)** + ACAO_BOTAO 0-2
  (Momentary/Toggle/Jog); evento ÚNICO OnRelease. Triggers: "E2Display",
  "E2Button", "E2Gauge", "E2Setpoint", "E2Animation", "E2Text", "E2Bitmap",
  "TextZone", "AnimationZone", "ButtonType", "velocimetro", "OLE_COLOR",
  "quando usar E2", "nativo vs E2", "2 estados", "OnRelease", "acao botao",
  "Momentary Toggle Jog".
---

# Elipse E3 / Power — Controles E2 (ActiveX família E2)

A família **E2** é um conjunto de 7 controles ActiveX visuais que complementam os controles nativos de tela (DrawString/DrawScale — ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)) e os MS Forms (ver [`elipse-msforms`](../elipse-msforms/SKILL.md)).

> ⚠️ **POSICIONAMENTO — leia antes de sugerir um E2:** os controles E2 **NÃO são a primeira escolha**. Para a grande maioria dos casos, prefira os **nativos** (`DrawString`, `DrawScale`, `DrawTank`) e os **MS Forms** (`CommandButton`, `TextBox`). **Use E2 apenas quando o usuário pedir explicitamente** ("E2Button", "E2Gauge", "velocímetro analógico", "display por zonas") ou quando o projeto já usa E2. Não imponha E2 sobre um pedido genérico de "botão"/"display"/"texto" — nesses casos vá de nativo ou MS Forms. Os E2 brilham em nichos: **multi-zona** (cor/mensagem/figura por faixa) e **velocímetro analógico**.

> **Companion skills:**
> - [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) — controles nativos (DrawString, DrawScale, DrawTank, etc.)
> - [`elipse-msforms`](../elipse-msforms/SKILL.md) — controles MS Forms (CommandButton, TextBox, etc.)
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — cores e unidades
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts em eventos (OnRelease, etc.)

---

## 🚨 GOTCHA CRÍTICO: E2 usa `OLE_COLOR` (RGB), não `ECO_COLOR` (BGR)

Os controles E2 usam **`OLE_COLOR`** — o padrão **RGB do Windows** (`RGB(r,g,b)` do VBScript funciona direto). Isso é **DIFERENTE** dos controles nativos Elipse (DrawString, etc.) que usam `ECO_COLOR` (formato **BGR** decimal).

```vb
' E2 (OLE_COLOR / RGB) — use RGB() à vontade:
Screen.Item("Disp1").BackgroundColor = RGB(0, 128, 0)   ' verde — OK

' Nativo (ECO_COLOR / BGR) — verde é 32768 (= &H008000 BGR):
Screen.Item("DrawString1").BackgroundColor = 32768
```

> ⚠️ Vermelho em RGB = `RGB(255,0,0)` = 255; em BGR (nativo) vermelho também = 255 (coincide). Mas **verde/azul divergem**: verde RGB=`RGB(0,255,0)`=65280 vs verde nativo BGR=`32768`. Cuidado ao copiar valores entre E2 e nativos.

### Cores lidas como `Long` com sinal e cores do sistema (>= 7.0.690)

> 🟢 **Mudou no 7.0.690.** Até o **7.0.689**:
> - as **26 propriedades de cor** dos E2 voltavam ao VBScript como inteiro **sem sinal** (`VarType` 19): comparar,
>   concatenar, `TypeName` e `Hex` davam **erro 458**. **>= 7.0.690** voltam como **`Long` com sinal** (`VarType` 3),
>   como no MSForms: a cor do sistema `&H8000000F` lê **-2147483633**. Escrever o valor sem sinal (`2147483663`) dá
>   **erro 6 (Overflow)** e mantém a cor. Links simples, bidirecional e digital com essas cores funcionam nos dois
>   sentidos; gravar/reabrir e copiar/colar preservam os valores (aplicação antiga reabre com as cores certas).
>   ⚠️ CSV exportado por build antigo traz as cores do sistema **sem sinal**: importado no build novo, essas cores não
>   são aplicadas e o objeto fica com a cor padrão (as RGB importam normalmente) — mesmo comportamento do MSForms.
> - as **cores do sistema** (`&H8000000D`, `&H80000018`…) eram desenhadas **quase pretas**. **>= 7.0.690** saem com a cor do Windows, no Viewer e no editor do Studio: fundo, texto e moldura do
>   E2Display, E2Setpoint, E2Button nos 2 estados, E2Gauge (fundo, moldura e escala), zona do E2Text, E2Animation e
>   a cor transparente do E2Bitmap. Na página "Zonas" do E2Text a amostra mostra a cor do sistema, e OK no seletor
>   sem mudar nada mantém o valor.

---

## Os 7 controles E2

```
IE2Frame (base — moldura comum a todos)
  ├── E2Display      Display de valor (texto formatado, alinhamento, multi-line)
  ├── E2Text         Texto por ZONAS (mensagem/cor por faixa de valor)
  ├── E2Button       Botão tipado (Key/Switch/Lever/Checkbox/Radio) com 2 estados
  ├── E2Setpoint     Entrada de valor (numérico/string/data) com limites
  ├── E2Gauge        Velocímetro analógico (ponteiro + faixas Lo/LoLo/Hi/HiHi)
  ├── E2Animation    Imagem por ZONAS (figura por faixa de valor)
  └── E2Bitmap       Imagem estática com transparência
```

---

## `IElipseControl` — base utilitária

Além da moldura, todos os E2 expõem dois helpers de baixo nível (confirmado via typelib):

| Método | Papel |
|--------|-------|
| `Redraw()` | força o redesenho do controle |
| `FirePropertyChange(dispid)` | notifica que a propriedade de `dispid` mudou (atualiza Links/observers) |

---

## `IE2Frame` — moldura comum (base de TODOS os E2)

Todo controle E2 herda estas propriedades de moldura:

| Propriedade | Meaning |
|-------------|---------|
| `Frame_Enable` | Mostra/esconde a moldura |
| `Frame_Color` / `Frame_BorderColor` | Cor de fundo / borda (OLE_COLOR) |
| `Frame_BorderEnabled` / `Frame_BorderThickness` | Borda visível / espessura |
| `Frame_Enable3D` / `Frame_Set3DInset` / `Frame_Thickness3D` | Efeito 3D (relevo/baixo-relevo) |
| `Frame_Title` / `Frame_TitleColor` / `Frame_TitleEnabled` / `Frame_TitleFont` | Título da moldura |
| `Frame_Separator` | Linha separadora |

> ⚠️ **`Frame_TitleFont`** é configurada via **E3 Studio** (painel de Propriedades) — **NÃO é usável em scripts nem em Links** (confirmado via typelib).

---

## `E2Display` — display de valor

> 🔴 **SEM EVENTOS:** `E2Display`, `E2Text` e `E2Animation` **não têm eventos próprios** (dispinterfaces de evento vazias) — não tente wirar `OnClick`/`OnMouseDown` etc. (falha silenciosa). **Só `E2Button` tem evento (`OnRelease`)** — ver seção E2Button abaixo.

Mostra um valor formatado.

| Propriedade | Meaning |
|-------------|---------|
| `Value` | Valor exibido (Variant) |
| `Format` | Máscara (`"0.00"`, `"yyyy-MM-dd HH:mm"`) — `BSTRFORMAT` |
| `MultiLine` | Texto multi-linha |
| `TextColor` / `BackgroundColor` | Cores (OLE_COLOR) |
| `TextFont` | Fonte |
| `HorizontalAlignment` | `ShowFontAlignment`: Left=0 / Center=1 / Right=2 |
| `VerticalAlignment` | `VerticalAlignment`: Top=0 / Mid=1 / Bottom=2 |
| `BackgroundStyle` | `BackgroundStyleConstants`: `Transparent`=0 / `Opaque`=1 (default `Opaque`) |

```vb
Set d = Screen.Item("DispNivel")
d.Format = "0.0 ""%"""
d.HorizontalAlignment = 1     ' centralizado
d.Value = Application.GetObject("Dados.Nivel1").Value
```

---

## `E2Text` — texto por ZONAS (mensagem/cor por faixa)

Exibe uma **mensagem e cor diferentes conforme o valor** cai em cada zona (ex: "PARADO"/"RODANDO"/"FALHA"). Ótimo para status discretos.

| Propriedade | Meaning |
|-------------|---------|
| `Value` | Valor (double) que seleciona a zona |
| `Zones` | Coleção `TextZoneCollection` |
| `DefaultZone` | Índice da zona padrão |
| `BlinkTime` | Tempo de pisca (ms) |

> 🔴 **Faixas das zonas NÃO podem se sobrepor:** `Minimum..Maximum` de zonas que se cruzam produzem seleção **imprevisível** (não-determinística). Valor fora de todas as zonas usa `DefaultZone`. Vale igual para `E2Animation` (mesma estrutura de zonas).

### `TextZone` (cada zona)
| Propriedade | Meaning |
|-------------|---------|
| `Minimum` / `Maximum` | Faixa de valor que ativa a zona |
| `Message` | Texto exibido |
| `TextColor` / `BackgroundColor` / `Transparent` | Cores |
| `HorizontalAlignment` / `TextFont` | Layout |
| `Blink` | Pisca quando ativa |
| `TipEnable` / `TipText` | Tooltip |

### `TextZoneCollection`
`Count`, `Item(idx)`, `Add(Name)` → retorna a zona, `Remove(idx)`.

```vb
Set t = Screen.Item("StatusBomba")
t.Zones.Add "Parado"
t.Zones.Item(0).Minimum = 0 : t.Zones.Item(0).Maximum = 0
t.Zones.Item(0).Message = "PARADO" : t.Zones.Item(0).BackgroundColor = RGB(128,128,128)
t.Zones.Add "Rodando"
t.Zones.Item(1).Minimum = 1 : t.Zones.Item(1).Maximum = 1
t.Zones.Item(1).Message = "RODANDO" : t.Zones.Item(1).BackgroundColor = RGB(0,160,0)
```

---

## `E2Button` — botão tipado com 2 estados

Botão com aparência configurável (chave, alavanca, checkbox, radio) e **2 estados** (0/1), cada um com texto, cor e valor próprios.

| Propriedade | Meaning |
|-------------|---------|
| `Type` | `ButtonType` — ver enum abaixo |
| `Action` | `ACAO_BOTAO`: Momentary=0 / Toggle=1 / Jog=2 |
| `Value` | Estado atual |
| `Text0` / `Text1` | Texto no estado 0 / 1 |
| `Value0` / `Value1` | Valor enviado no estado 0 / 1 |
| `BackgroundColor0` / `BackgroundColor1` | Cor por estado |
| `TextColor0` / `TextColor1` / `TextFont0` / `TextFont1` | Texto por estado |
| `Bitmap0` / `Bitmap1` | Imagem por estado (`BSTRPICTURE`) |
| `Alignment` | `ShowFontAlignment` |

### `ButtonType` enum
| Valor | Constante | Aparência |
|-------|-----------|-----------|
| `0` | `ButtonTypeKey` | Botão de pressão |
| `1` | `ButtonTypeSwitchH` | Chave horizontal |
| `2` | `ButtonTypeSwitchV` | Chave vertical |
| `3` | `ButtonTypeLeverH` | Alavanca horizontal |
| `4` | `ButtonTypeLeverV` | Alavanca vertical |
| `5` | `ButtonTypeTransparent` | Transparente (área de clique) |
| `6` | `ButtonTypeUserBitmap` | Imagem do usuário (Bitmap0/1) |
| `7` | `ButtonTypeCheckbox` | Checkbox |
| `8` | `ButtonTypeRadio` | Radio |

### `ACAO_BOTAO` enum
| Valor | Constante | Comportamento |
|-------|-----------|---------------|
| `0` | `MOMENTARY` | Pressiona = estado 1, solta = estado 0 |
| `1` | `TOGGLE` | Alterna a cada clique |
| `2` | `JOG` | Jog (mantém enquanto pressionado) |

### Evento
- `OnRelease()` — dispara ao soltar o botão.

```vb
Sub BtnLiga_OnRelease()
    Application.GetObject("Dados.Motor.Comando").Value = Screen.Item("BtnLiga").Value
End Sub
```

---

## `E2Setpoint` — entrada de valor com limites

Campo de entrada (numérico/string/data) com validação de limites.

| Propriedade | Meaning |
|-------------|---------|
| `Value` | Valor |
| `Type` | `ESetpointType`: `setpointString`=0 / `setpointNumeric`=1 / `setpointDateTime`=2 |
| `Format` | Máscara |
| `MinLimit` / `MaxLimit` | Limites |
| `EnableMinLimit` / `EnableMaxLimit` | Ativa cada limite |
| `ReadOnly` | Bloqueia edição |
| `AutoSend` | Envia ao perder foco |
| `SelectAllOnFocus` | Seleciona tudo ao focar |
| `MultiLine` / `VScroll` / `HScroll` | Multi-linha + scrolls |
| `TextColor` / `BackgroundColor` / `BackgroundStyle` | Cores |
| `HorizontalAlignment` / `VerticalAlignment` / `TextFont` | Layout |
| `Refresh` | Atualização contínua |

---

## `E2Gauge` — velocímetro analógico

Medidor com ponteiro e faixas coloridas (LoLo / Lo / Normal / Hi / HiHi). **40+ propriedades** — as principais:

| Grupo | Propriedades |
|-------|--------------|
| Escala | `Minimum`, `Maximum`, `Orientation` (Orientation 0-3), `Reverted`, `StartAngle`, `DecimalPlaces` |
| Ticks | `NumberOfPoints`, `TotalNumberOfSubTicks`, `TicksVisible`, `SubTicksVisible`, `ThickTicks`, `TickColor`, `SubTickColor`, `TickValues` |
| Ponteiro | `NeedleColor`, `NeedleThickness`, `Value` |
| Limites — valor | `LowLimit` / `HiLimit` (**double — o valor numérico do limite**) |
| Limites — escala | `LowLowDiv`/`LowDiv`/`HiDiv`/`HiHiDiv` (**posição da divisa na escala**) + `*ColorLegend` (cores) + `NormalColor` |
| Limites — visibilidade | `LowLowLimitVisible` / `LowLimitVisible` / `HiLimitVisible` / `HiHiLimitVisible` (bool, por limite) |
| Exibição | `ShowFrame`, `LegendVisible`, `ValueVisible`, `LimitVisible`, `BulletsVisible`, `BackgroundColor`, `FrameColor`, `TextColor`, `TextFont` |

> ⚠️ **Não confunda os 3 grupos por limite:** `HiLimit`/`LowLimit` (double) são os **valores numéricos** do limite; `HiDiv`/`LowDiv`/… são as **posições na escala** (divisas); `*ColorLegend` são as **cores**; `*LimitVisible` (`HiLimitVisible` etc.) ligam/desligam a exibição de cada limite individualmente.

### `Orientation` enum
| Valor | Constante |
|-------|-----------|
| `0` | `Left` |
| `1` | `Up` |
| `2` | `Down` |
| `3` | `Right` |

```vb
Set g = Screen.Item("VelocBomba")
g.Minimum = 0 : g.Maximum = 100
g.LowLowDiv = 5 : g.LowDiv = 20 : g.HiDiv = 80 : g.HiHiDiv = 95
g.Value = Application.GetObject("Dados.Velocidade").Value
```

---

## `E2Animation` — imagem por ZONAS

Mostra uma **figura diferente conforme o valor** cai em cada zona (ex: válvula aberta/fechada/falha). Estrutura de zonas igual ao E2Text, mas com `FileName` em vez de `Message`.

| Propriedade | Meaning |
|-------------|---------|
| `Value` | Valor (double) que seleciona a zona |
| `Zones` | Coleção `AnimationZoneCollection` |
| `DefaultZone` | Zona padrão |
| `IsTransparent` / `BackgroundColor` / `Border` | Fundo |
| `BlinkTime` | Pisca |

### `AnimationZone` (cada zona)
`FileName` (imagem), `Minimum`, `Maximum`, `Blink`, `TipEnable`, `TipText`.

### `AnimationZoneCollection`
`Count`, `Item(idx)`, `Add(Name)`, `Remove(idx)`.

### Método
- `GetLocalResourcePath(FileName)` → retorna o caminho no sistema de arquivos local de um recurso (imagem) **embutido** no objeto.

```vb
Set a = Screen.Item("Valvula")
a.Zones.Add "Fechada"
a.Zones.Item(0).Minimum = 0 : a.Zones.Item(0).Maximum = 0
a.Zones.Item(0).FileName = "valvula_fechada.png"
a.Zones.Add "Aberta"
a.Zones.Item(1).Minimum = 1 : a.Zones.Item(1).Maximum = 1
a.Zones.Item(1).FileName = "valvula_aberta.png"
```

---

## `E2Bitmap` — imagem estática

Imagem simples com transparência.

| Propriedade | Meaning |
|-------------|---------|
| `FileName` | Caminho da imagem (`BSTRPICTURE`) |
| `IsTransparent` | Ativa transparência |
| `TransparentColor` | Cor tratada como transparente (OLE_COLOR) |

---

## Quando usar E2 vs nativo vs MS Forms

| Necessidade | Melhor escolha |
|-------------|----------------|
| Display de valor com cor/mensagem **por faixa** | **E2Text** (zonas) |
| Figura que muda **por faixa** de valor (válvula/motor) | **E2Animation** (zonas) |
| Velocímetro analógico com faixas Lo/Hi | **E2Gauge** |
| Botão estilo chave/alavanca/checkbox com 2 estados | **E2Button** |
| Display/SetPoint simples | Nativo `DrawString` ([`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)) ou **E2Display/E2Setpoint** |
| Botão Windows padrão | `CommandButton` ([`elipse-msforms`](../elipse-msforms/SKILL.md)) |

> Respeite o termo do usuário: se pediu "E2Button"/"velocímetro"/"gauge", use E2. Se pediu "Texto"/"DrawString", use nativo.

---

## Notes & gotchas

- **`OLE_COLOR` (RGB), não `ECO_COLOR` (BGR)** — `RGB(r,g,b)` funciona direto nos E2; cuidado ao copiar valores de/para controles nativos.
- **Zonas (E2Text/E2Animation)** são selecionadas por `Minimum..Maximum` — defina faixas que não se sobreponham; valor fora de todas usa `DefaultZone`.
- **E2Button tem 2 estados** (0/1) com texto/cor/valor independentes — não confundir com CommandButton (1 estado).
- **E2Display/E2Text/E2Animation não têm eventos próprios** (dispinterfaces de evento vazias); só E2Button tem `OnRelease`.
- **Cores e Font** herdadas via `IE2Frame` para a moldura; o conteúdo tem suas próprias (`TextColor`/`TextFont`).

