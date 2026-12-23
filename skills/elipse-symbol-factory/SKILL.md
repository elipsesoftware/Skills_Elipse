---
name: elipse-symbol-factory
description: >
  Symbol Factory / Galeria do Elipse E3/Power/Water — 4098 símbolos VETORIAIS (Metafile WMF) em 64
  categorias (Pumps, Valves, Tanks, Motors, Mixers, Material Handling, Conveyors, ISA Symbols, HVAC…).
  Símbolo inserido = DrawPicture. 🟢 HEADLESS: DrawPicture.Filename = "Categoria\Nome" (ex.:
  `Pumps\CentrifugalPump1`, `Material Handling\Silo1`) renderiza por script SEM drag nem extração —
  forma nativa/portável (Recurso). Mapa Categoria\Nome COMPLETO no APÊNDICE desta skill (extraído do
  .prj, sem o fonte do E3). 🔴 RECOLORIR: OverrideFillMode
  (0 NoOverride/1 Wireframe/2 SolidFill/3 ByBrightness) + OverrideFillColor; linha via
  EnableOverrideLineColor — SÓ em Metafile WMF/EMF; cor BGR (RGB()); por estado use Conexão Digital
  (BindType=3). Demo = só o 1º de cada categoria (GUI). Triggers: Symbol Factory, crie objetos symbol
  factory, Galeria, OverrideFillColor, OverrideFillMode, DrawPicture, Categoria\Nome symbol factory.
---

# Elipse E3 / Power / Water — Symbol Factory (Galeria de símbolos)

O **Symbol Factory** é a **Galeria** do Elipse: uma biblioteca de **símbolos gráficos vetoriais** (bombas, válvulas, tanques, motores, dutos, sensores…) prontos para montar sinópticos, sem desenhar na unha. Entregue como o projeto **`SymbolFactory.prj`** na pasta **`Gallery`** do install.

> ✅ **Fonte:** Manual do Usuário e Manual de Referência e Scripts do Elipse Power/E3 (v7.0.556). O objeto e as propriedades de recolorização são documentação oficial. Cross: [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) (DrawPicture geral), [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) (cor BGR), [`elipse-highperformance`](../elipse-highperformance/SKILL.md) (cuidado com cor em HP-HMI).

## O que é / onde fica

- **Galeria** = biblioteca de **elementos gráficos vetoriais** divididos em **categorias**, que podem ser arrastados **para as Telas OU para objetos ElipseX**. Além dos símbolos, a Galeria **também lista os XControls** das bibliotecas do Domínio corrente.
- **Acesso:** botão **Galeria** na barra de ferramentas **Padrão** do Studio → escolha a categoria na lista no topo do painel → **arraste** o símbolo para a Tela.
- **Arquivo:** `SymbolFactory.prj` (Composite Document / ~8 MB) na pasta **`<install do produto>\Gallery\`**. 🔴 **Verifique a presença por produto** — nesta máquina o `.prj` estava em `Elipse Power\Gallery\`, mas a pasta `Gallery` do **E3 puro** estava vazia. Se a Galeria abrir sem símbolos, o `SymbolFactory.prj` não está na pasta `Gallery` do produto **ativo**.
- 🔴 **Modo Demo (sem licença):** apenas o **primeiro elemento de cada categoria** de símbolos fica disponível.

### Categorias (64) — nomes REAIS em INGLÊS, como no `Filename`

🔴 As categorias na Galeria são em **inglês** e o `Filename` usa **exatamente** esse texto antes da `\` (ex.: `Material Handling\Silo1`, `ASHRAE Piping\45Elbow`). **Total: 4098 símbolos em 64 categorias.** A lista `Categoria\Nome` **COMPLETA** (todos os 4098) está no **[Apêndice — catálogo completo](#apêndice--catálogo-completo-categorianome)** ao final desta skill — extraída do próprio `SymbolFactory.prj`, **sem o fonte do E3**. Nomes têm **máx. ~31 chars** (limite interno do Symbol Factory).

```
3-D Pushbuttons Etc (73)   3D ISA Symbols (123)   Air Conditioning (140)   Architectural (49)
Arrows (63)   ASHRAE Controls & Equipment (99)   ASHRAE Ducts (86)   ASHRAE Piping (49)
Basic Shapes (86)   Blowers (34)   Boilers (36)   Buildings (42)   Chemical (55)
Computer Hardware (42)   Computer Keys (68)   Containers (56)   Controllers (35)
Conveyors Belt (40)   Conveyors Misc (26)   Conveyors Simple (56)   Ducts (51)   Electrical (83)
Finishing (45)   Flexible Tubing (24)   Flow Meters (35)   Food (72)   General Mfg (68)
Heating (108)   HVAC (76)   Icons and Bitmaps (161)   Industrial Misc (27)
International Symbols (41)   ISA Symbols (183)   Laboratory (23)   Machining (88)
Maps and Flags (23)   Material Handling (119)   Mining (63)   Misc Pipes (39)
Misc Symbols 1 (71)   Misc Symbols 2 (82)   Mixers (24)   Motors (39)   Nature (74)
Operator Interface (28)   Panels (14)   Pipes (82)   Plant Facilities (52)   Power (61)
Process Cooling (20)   Process Heating (72)   Pulp & Paper (35)   Pumps (99)   Safety (27)
Scales (36)   Segmented Pipes (41)   Sensors (55)   Tank Cutaways (23)   Tanks (145)
Textures (181)   Valves (73)   Vehicles (44)   Water & Wastewater (112)   Wire & Cable (21)
```

> 🟢 **CONFIRMADO (drag/render 2026-07): o `Filename` usa o nome de exibição da categoria LITERAL — inclusive `&`, espaço e hífen.** Não há forma "escapada": é o texto do dropdown tal e qual. Renderizaram: `ASHRAE Controls & Equipment\AnalogPressureIndicator` · `Pulp & Paper\CorrugatedRoll` · `Water & Wastewater\BubbleDiffuserInSludgeTank` · `Wire & Cable\SimpleWireStripper` · `3-D Pushbuttons Etc\3DRedButtonPressed`.

## O objeto resultante = `DrawPicture` (Metafile)

Ao arrastar um símbolo para a Tela, o E3 cria um objeto **`DrawPicture`** (objeto de imagem) cujo conteúdo é um **Metafile vetorial (WMF/EMF)**. A partir daí o símbolo é **editável livremente** como qualquer imagem — reposicionar, redimensionar, agrupar, animar (`DynamicMove`/`DynamicRotate`) — e principalmente **recolorir sem converter em objeto gráfico nativo do E3** (ver abaixo).

`DrawPicture.Filename` aceita **BMP, GIF, JPG, ICO, WMF, EMF, PNG, TIF** (caminho absoluto ou relativo, se a imagem for um **Recurso** da aplicação). Propriedades gerais do DrawPicture (posição, `TransparentMode`, `Shadow`, etc.) → [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md).

### 🔴 Como o `Filename` fica — NATIVO (Recurso) × extração (arquivo solto)

As duas formas **NÃO são equivalentes** — o `Filename` denuncia qual foi usada:

| Origem | `Filename` (exemplo REAL do Studio) | O que é |
|--------|-------------------------------------|---------|
| **Drag da Galeria (NATIVO / canônico)** | `Tanks\Tank21` | Referência **relativa** `Categoria\Nome`, **sem extensão** — o símbolo é **importado como RECURSO** do projeto (embutido no `.prj`). **Portável**: viaja junto com o projeto, sem arquivo externo nem caminho de máquina. |
| **Extração p/ `.wmf` solto (workaround headless)** | `C:\...\App\Symbols\sym_silo.wmf` | Caminho **ABSOLUTO** a um arquivo no disco. Renderiza igual, **mas NÃO é portável** — quebra se a app mudar de pasta/máquina e exige **levar a pasta `Symbols` no deploy**. |

🟢 **A forma nativa (`Categoria\Nome`) é a preferida** — é o que o Studio produz no drag, a mais limpa e sem dependência de arquivo externo. A doc do `Filename` confirma: **caminho relativo = imagem inserida como Recurso**.

> 🟢 **CONFIRMADO (probe runtime 2026-07): `DrawPicture.Filename = "Categoria\Nome"` setado POR SCRIPT renderiza** — headless, **sem drag e sem extrair WMF** (o E3 resolve o `Categoria\Nome` contra a Galeria). A forma nativa **É scriptável** — resolve o TBD antigo. 🟢 **Provavelmente PORTÁVEL:** ao setar por script, o `.prj` do app **cresceu ~180 KB** — consistente com o símbolo ser **embutido como Recurso** (igual ao drag), logo **não dependeria da Galeria no runtime**. *(Inferido do crescimento do arquivo; se for crítico p/ deploy, confirme rodando sem o `SymbolFactory.prj` presente.)*

### 📋 `Categoria\Nome` — mapa completo + como descobrir

🟢 **O mapa `Categoria\Nome` COMPLETO (64 categorias, 4098 símbolos) está no [Apêndice — catálogo completo](#apêndice--catálogo-completo-categorianome) ao final desta skill** — copie o par de lá e use direto em `DrawPicture.Filename`. Serve para **terceiros SEM o fonte do E3** (o catálogo foi extraído do próprio `.prj`).

**Como o catálogo foi obtido (reproduzível, SEM o fonte do E3):** os nomes ficam no `SymbolFactory.prj` como **strings UTF-16LE null-terminadas em slots**, **agrupadas por categoria e em ordem alfabética** (as categorias aparecem no arquivo em ordem Z→A). Varre-se as strings UTF-16, segmenta por **reset alfabético** (o alfabeto "volta ao A" a cada nova categoria) e cruzam-se as contagens com uma **captura visual da Galeria** para rotular cada grupo. 🔴 O **nome da CATEGORIA em si NÃO está** no `.prj` (storages ofuscadas tipo `Uazgc5cm…`, headers `EFSIndex/EFSCrypt`) → o rótulo vem da Galeria (dropdown).

**Se precisar descobrir/confirmar um par pontual** (ou a grafia de categoria com `&`/hífen):
1. **Drag → ler `DrawPicture.Filename`** (100% correto — ex.: o drag deu `Tanks\Tank21`).
2. **Probe runtime:** setar o `Filename` candidato — **nome válido RENDERIZA; errado mostra o "X" tracejado** (não confie em tela branca).

**Atalho industrial — pares confirmados (todos presentes no catálogo):**

| Equipamento | `Filename` (`Categoria\Nome`) |
|-------------|-------------------------------|
| Bomba | `Pumps\CentrifugalPump1` · `Pumps\Pump` · `Pumps\VerticalPump1` · `ISA Symbols\Pump` |
| Válvula | `Valves\BallValve` · `Valves\3DBallValve` · `Valves\ControlValve2` · `Valves\SolenoidValve` · `ISA Symbols\GateValve` |
| Tanque/Vaso | `Tanks\Tank21` · `Tanks\SimpleTank1` · `Tanks\WeldedTank` · `Tanks\StorageTanks` |
| Silo | `Material Handling\Silo1` · `Material Handling\SimpleSilo` · `Tanks\SmoothSilo` · `Food\GrainSilo` |
| Motor | `Motors\ISAMotor` · `Motors\3DMotor` · `ISA Symbols\Motor` |
| Misturador | `Mixers\TankWithAgitator` · `Mixers\Mixer1` · `Mixers\ISAAgitator` · `Food\Mixer` |
| Elevador | `Material Handling\ElevatorForPowdersAndPellets` · `ISA Symbols\Elevator` · `3D ISA Symbols\3DElevator` |
| Esteira/Rosca (EQUIPAMENTO) | `ISA Symbols\BeltConveyor` · `ISA Symbols\ScrewConveyor1` · `Material Handling\SpiralConveyor` · `Mining\Conveyor1` · `3D ISA Symbols\3DBeltConveyor`/`3DScrewConveyor1` |
| Trecho de esteira (SEGMENTO) | `Conveyors Belt\*` · `Conveyors Simple\*` · `Conveyors Misc\*` (curvas/spurs/merges: `Merge1`, `StraightSpur1`…) — **NÃO é o transportador**, só o pedaço de linha |
| Moinho/Britador | `Material Handling\Hammermill1` · `Material Handling\BallMill` · `Material Handling\GrindingMill` · `ISA Symbols\Mill` · `ISA Symbols\JawCrusher` · `ISA Symbols\RollCrusher` · `Machining\RollingMill` · `Food\ColloidMill` |

> 💡 A categoria **não é óbvia** (validado em app real): silo/elevador/moinho/rosca/esteira estão em **`Material Handling`** e **`ISA Symbols`**, não em "Silos"/"Conveyors"; bomba é **`Pumps`**, não "Tanks". 🔴 **Armadilha confirmada:** as categorias **`Conveyors *` são só SEGMENTOS de trecho** (curvas/spurs/merges) — o **transportador de verdade** é `ISA Symbols\BeltConveyor`/`ScrewConveyor1` ou `Material Handling\SpiralConveyor`. Para qualquer símbolo fora deste atalho, **use o [Apêndice — catálogo completo](#apêndice--catálogo-completo-categorianome)** (ao final desta skill).

## 🔴 Recolorização — o recurso-chave (SÓ em Metafile WMF/EMF)

O grande valor do Symbol Factory: **trocar as cores do símbolo por script/propriedade, sem editar o arquivo nem "explodir" o símbolo em objetos nativos**. Como os símbolos são **Metafiles vetoriais**, o DrawPicture expõe:

| Propriedade | Tipo | O que faz |
|-------------|------|-----------|
| **`OverrideFillMode`** | Enum (ver tabela) | Como o **preenchimento** do símbolo é sobrescrito |
| **`OverrideFillColor`** | Cor (BGR) | Cor de preenchimento usada quando `OverrideFillMode` = 2 ou 3 (no lugar da cor original) |
| **`EnableOverrideLineColor`** | Boolean | Habilita sobrescrever a cor **da linha/contorno** original |
| **`OverrideLineColor`** | Cor (BGR) | Cor da linha usada quando `EnableOverrideLineColor = True` |

**Enum de `OverrideFillMode`:**

| Valor | Constante | Efeito |
|-------|-----------|--------|
| **0** | `NoOverride` | Mantém o preenchimento original (**padrão**) |
| **1** | `Wireframe` | A imagem **não é preenchida** (só contorno) |
| **2** | `SolidFill` | Preenche com a cor de **`OverrideFillColor`** |
| **3** | `ByBrightness` | Preenche com `OverrideFillColor`, mas **respeitando a intensidade (brilho)** da cor original de cada região — preserva sombreamento/volume 3-D do símbolo |

> 🔴 **`OverrideFillMode`/`OverrideFillColor`/`OverrideLineColor` SÓ têm efeito quando o `DrawPicture` mostra um arquivo Metafile (WMF ou EMF)** — que é o caso dos símbolos do Symbol Factory. Em **BMP/PNG/JPG/GIF** (bitmaps) essas propriedades **não fazem nada** (pixels não são recoloríveis assim; para bitmap use `TransparentMode`/máscara).
>
> 🟢 **`ByBrightness` (3) é o modo mais usado** para tingir um símbolo 3-D mantendo o realce; `SolidFill` (2) achata tudo numa cor só; `Wireframe` (1) deixa só o traço.

**Cor = BGR decimal** (padrão Elipse, NÃO RGB). Em VBScript o helper **`RGB(r,g,b)` já devolve a embalagem correta** — não decore o decimal. Ver [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md).

### Exemplo (doc oficial) — recolorir no Click

```vb
' Case A inline (CustomConfig/Click NÃO declara Sub) — ver creating-scripts-by-scripts
' Preenche o símbolo de azul, sólido:
OverrideFillMode  = 2               ' SolidFill
OverrideFillColor = RGB(0, 0, 255)  ' azul (RGB já empacota BGR)
```

### Coloração dinâmica por ESTADO (padrão SCADA)

Para o símbolo mudar de cor conforme o processo (ex.: bomba **verde ligada / cinza desligada / vermelha em falha**):

- **Por evento** (ex.: `OnValueChanged` de uma tag, ou script de atualização): setar `OverrideFillMode = 2` (ou 3) e `OverrideFillColor` conforme o estado.
- **Por associação (Link):** ligar `OverrideFillColor` a uma fonte que devolva a cor. Para **estado booleano** (2 cores), a **Conexão Digital** (`BindType=3`, `OnValue`/`OffValue`) é o caminho natural — ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md); para faixas/estados numéricos, `TableBind`.
- Garanta `OverrideFillMode` ≠ 0 (senão a cor override é ignorada). Um padrão comum é deixar `OverrideFillMode = 3` (ByBrightness) fixo e animar só `OverrideFillColor`.

> 🔴 **Design-time × runtime:** com `OverrideFillMode=3` + **link** em `OverrideFillColor`, em **design-time** (tags paradas) o símbolo aparece na **cor default do override** (avermelhada), NÃO na cor de estado — só em **runtime** o link pinta verde/cinza/etc. **Não é bug**; não conclua "a recolorização falhou" olhando só o design-time.

> ⚠️ **HP-HMI (ISA-101):** em telas de alto desempenho, **cor sozinha não basta** (daltonismo) e verde/vermelho de status é desencorajado — combine a recolorização do símbolo com forma/texto/estado. Ver [`elipse-highperformance`](../elipse-highperformance/SKILL.md).

## `Convert` e conversão para gráfico nativo

- **`Convert`** (número, aceita só **0** ou **1**; padrão **0**): controla a visualização da conversão da figura. **Não é preciso converter** o símbolo em objetos gráficos nativos do E3 para recolorí-lo — o `OverrideFill*` faz isso direto no Metafile. Converter é destrutivo/desnecessário para o caso comum.

## Como inserir — 3 caminhos

| Caminho | Como | Quando |
|---------|------|--------|
| **① Drag da Galeria (GUI)** | Abrir a Galeria (barra Padrão), escolher categoria, **arrastar** p/ Tela/XControl. Importa como **Recurso** (`Filename = "Categoria\Nome"`). | Montagem manual; e p/ **descobrir** o `Categoria\Nome` (ler o `Filename` gerado). |
| **② Headless NATIVO (PREFERIDO)** | `DrawPicture.Filename = "Categoria\Nome"` por script. **Renderiza sem drag e sem extrair** (confirmado runtime). | `/runscript`/CI — pegue o `Categoria\Nome` no Apêndice (catálogo completo, ao final). |
| **③ Headless por EXTRAÇÃO (fallback raro)** | Extrair o `.wmf` do `.prj` e `Filename = "C:\...\x.wmf"` (absoluto). | Só se você quer **editar o WMF** ou servi-lo como arquivo próprio — o mapa nativo já é completo (catálogo), não é mais preciso p/ esteira/moinho. |
| **Recolorir / animar por estado** | ✅ Scriptável no `DrawPicture` (`OverrideFillMode`/`OverrideFillColor`/`OverrideLineColor` + Links/eventos). | — |

### ② Headless NATIVO — `Filename = "Categoria\Nome"` (PREFERIDO)

```vb
Dim pic : Set pic = tela.AddObject("DrawPicture", True, "Bomba1")
pic.Filename         = "Pumps\CentrifugalPump1"   ' Categoria\Nome (ver tabela confirmada)
pic.OverrideFillMode = 3                           ' ByBrightness (recolor por estado)
' + Conexao Digital (BindType=3) em OverrideFillColor p/ cor por estado
```

Sem extração, sem arquivo externo. Use os pares da **tabela confirmada** acima; para um símbolo fora dela, **descubra o `Categoria\Nome`** por drag (ler `Filename`) ou probe runtime.

### ③ Headless por EXTRAÇÃO (FALLBACK raro) — extrair os WMF do `.prj`

**Raro — o mapa nativo `Categoria\Nome` já é completo (catálogo).** Use só se precisar do **`.wmf` como arquivo próprio** (editar o metafile, servi-lo externamente). O `SymbolFactory.prj` é um Composite Document com **3761 metafiles WMF placeable** — **todos WMF, nenhum EMF** (scan de bytes 2026-07). Receita:

1. **Extrair os WMF p/ arquivos soltos** — varra o `.prj` pela **assinatura placeable `D7 CD C6 9A`** (magic `0x9AC6CDD7`). Para cada ocorrência `k`: leia **`mtSize`** = DWORD **em WORDs** no **offset `k+28`** (22 do header placeable + 6 no METAHEADER) e recorte os bytes **`[k : k + 22 + mtSize*2]`** → um `.wmf` válido. (Confirmado: 1º símbolo no offset 641280, `mtSize`=1019 → 2060 bytes.)
2. **Apontar o `DrawPicture`:** `pic.Filename = "C:\Simbolos\bomba01.wmf"` (caminho absoluto). **Renderiza em design-time E runtime** (Viewer via E3Admin `/Start`) — mas é **caminho ABSOLUTO não-portável** (a forma nativa/portável é `Categoria\Nome` como Recurso — ver "Como o `Filename` fica"). *(rendering validado empiricamente.)*
3. **Recolorir por estado:** `pic.OverrideFillMode = 3` (ByBrightness) + **Conexão Digital** (`BindType=3`) ligando `OverrideFillColor` a uma tag booleana (`OnValue`/`OffValue`).

**Achar o símbolo certo:** renderize os WMF extraídos p/ PNG (`System.Drawing.Imaging.Metafile` → folha de contato) e escolha pelo índice **visual**. 🔴 **A ordem no arquivo ≠ a ordem das categorias da Galeria** (a 1ª faixa extraída era "Alimentos/máquinas", não "Bombas") — não assuma índice = categoria; confira pela imagem.

> **Deploy — Recurso (drag) × arquivo externo (`Filename`):** o **drag** embute como **Recurso** → portável, sem dependência externa (melhor p/ distribuir). O **`Filename` externo** exige os `.wmf` **no caminho em runtime** → leve a pasta de símbolos no deploy (ou importe-os como Recursos).
>
> ⚠️ **Demo × extração:** a limitação "**Demo = só o 1º de cada categoria**" é da **GUI/Galeria**. A extração direta do `.prj` lê os **3761** independentemente de licença (é o arquivo). **Atente ao licenciamento/uso** do conteúdo Symbol Factory ao redistribuir símbolos extraídos.

## Checklist / pitfalls

1. **Símbolo "não muda de cor"** → é um **bitmap** (BMP/PNG/JPG), não Metafile; ou `OverrideFillMode` está em **0 (NoOverride)**. Recolorização só em WMF/EMF **e** com `OverrideFillMode` 2/3.
2. **Cor saiu trocada (azul virou laranja)** → passou RGB onde o E3 espera BGR. Use `RGB(r,g,b)` (empacota certo) em vez de decorar o decimal.
3. **Linha/contorno não muda** → faltou `EnableOverrideLineColor = True` (a linha tem o **Enable** próprio; o preenchimento não — o preenchimento é controlado pelo `OverrideFillMode`).
4. **Galeria vazia** → `SymbolFactory.prj` ausente na pasta `Gallery` do produto **ativo**; ou **modo Demo** (só 1 símbolo por categoria).
5. **Não "converta" o símbolo** para editar cor — use `OverrideFill*` direto (evita explodir o vetor em dezenas de objetos nativos).
6. **Símbolo distorcido** → `DrawPicture` **estica** para `Width`/`Height`. Uma esteira/tanque longo deforma polias/pés/tampos. Mantenha a **proporção** do símbolo (ou **tile**/repita) em vez de esticar.
7. 🔬 **Captura em branco ≠ tela vazia (lição de método):** screenshots de runtime podem vir **brancas** por timing/foco/monitor. Antes de cravar "o símbolo não renderiza", **re-teste com sessão limpa** (`OpenDomain`→setar→`SaveAll`→`CloseDomain` + `/Start` fresco + espera ~45s). Esse falso-negativo já levou a concluir errado que `DrawPicture` não renderizava.
8. **`Filename` absoluto (extração) NÃO é portável** — se a app mudar de pasta/máquina, o símbolo some. O drag nativo usa `Categoria\Nome` (**Recurso** embutido no `.prj`) → portável. **Prefira o nativo**; se extrair, leve a pasta `Symbols` no deploy (ou importe os `.wmf` como Recursos). Um `Filename` tipo `Tanks\Tank21` = forma nativa (Recurso); um `C:\...\x.wmf` = extração.

## Cross-references

- [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) — `DrawPicture` geral (Filename, TransparentMode, DynamicMove/Rotate, coords Himetric).
- [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — cor **BGR decimal**, `RGB()`, unidades.
- [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — Case A inline, `Links.CreateLink`/**Conexão Digital** (`BindType=3`) para cor por estado.
- [`elipse-highperformance`](../elipse-highperformance/SKILL.md) — em HP-HMI, não dependa só de cor; combine forma/texto.

---

## Apêndice — catálogo completo `Categoria\Nome`

**4098 símbolos em 64 categorias.** Uso: `DrawPicture.Filename = "Categoria\Nome"` (forma nativa/portável, renderiza headless — ver seções acima). Categoria = nome de exibição INGLÊS da Galeria (com espaços). Nomes com **máx ~31 chars** (limite do Symbol Factory). 🟢 Categorias com `&`, espaço e hífen usam o nome LITERAL no `Filename` (CONFIRMADO por drag/render: `ASHRAE Controls & Equipment\AnalogPressureIndicator`, `Pulp & Paper\CorrugatedRoll`, `Water & Wastewater\BubbleDiffuserInSludgeTank`, `Wire & Cable\SimpleWireStripper`, `3-D Pushbuttons Etc\3DRedButtonPressed`). Extraído das strings UTF-16 do `SymbolFactory.prj`, sem o fonte do E3.

### 3-D Pushbuttons Etc (73)

3DBlackButtonNotPressed, 3DBlackButtonPressed, 3DBlueButtonNotPressed, 3DBlueButtonPressed, 3DGreenButtonNotPressed, 3DGreenButtonPressed, 3DRedButtonNotPressed, 3DRedButtonPressed, 3DYellowButtonNotPressed, 3DYellowButtonPressed, BlackPushbutton1, BluePilotLight1, BluePilotLight2, DarkGreenPilotLight2, Dial1, Dial2, Dial3, EStop, GreenPilotLight1, GreenPilotLight2, GreenPushbutton1, GreenPushbutton2, LongFlipSwitchDown, LongFlipSwitchLeft, LongFlipSwitchRight, LongFlipSwitchUp, NavyPilotLight2, PilotLight1Off, PilotLight2Off, Pushbutton2Off, RectangularPushbutton1, RectangularPushbutton2, RedPilotLight1, RedPilotLight2, RedPushbutton1, RedPushbutton2, RockerSwitchDown, RockerSwitchLeft, RockerSwitchRight, RockerSwitchUp, SelectorSwitch1Knob, SelectorSwitch1Left, SelectorSwitch1NoKnob, SelectorSwitch1Right, SelectorSwitch1Up, SelectorSwitch2Left, SelectorSwitch2Right, SelectorSwitch2Up, SelectorSwitch3Left, SelectorSwitch3Right, SelectorSwitch4Left, SelectorSwitch4Right, ShortFlipSwitchDown, ShortFlipSwitchLeft, ShortFlipSwitchRight, ShortFlipSwitchUp, Slider1, Slider2, Slider3, SlideSwitchDown, SlideSwitchLeft, SlideSwitchRight, SlideSwitchUp, StartButton, ThrowSwitchDown, ThrowSwitchLeft, ThrowSwitchRight, ThrowSwitchUp, TickMarks, WhitePilotLight2, YellowPilotLight1, YellowPilotLight2, YellowPushbutton1

### 3D ISA Symbols (123)

3DAdsorptionColumn, 3DAdsorptionDryer, 3DAgitatedBatchCrystallizer, 3DAgitator, 3DAtmosphericTank, 3DAutogenousGrinder, 3DAveragingPitotTube, 3DBagFilter, 3DBatchDryer, 3DBeltConveyor, 3DBeltDryer, 3DBin, 3DCircuitBreaker, 3DColumn, 3DCompressor, 3DComputerFunctionAuxiliaryLoca, 3DComputerFunctionFieldMounted, 3DComputerFunctionPrimaryLocati, 3DConeRoofTank, 3DConveyor, 3DCoolingTower, 3DCyclone, 3DCycloneSeparator, 3DDeltaConnection, 3DDiscreteInstrumentAuxiliaryLo, 3DDiscreteInstrumentFieldMounte, 3DDiscreteInstrumentPrimaryLoca, 3DDistillationColumnWithTrays, 3DDistillationPackedColumn, 3DDistillationTower, 3DDrumDryer, 3DDrumMixer, 3DElectrostaticPrecipitator, 3DElevator, 3DEvaporator, 3DEvaporator1, 3DEvaporatorForcedVacuum, 3DEvaporatorNaturalConvection, 3DFinnedExchanger, 3DFloatingRoofTank, 3DFloatingRoofVessel, 3DFlowStraighteningVane, 3DFlume, 3DForcedAirExchanger, 3DFurnace, 3DFuse, 3DGasHolder1, 3DGasHolder2, 3DGyratoryCrusher, 3DHelicalMixer, 3DHopper, 3DHorizontalVessel, 3DHydroScreen, 3DInlineMixer, 3DJacketedKettle, 3DJacketedVessel, 3DJawCrusher, 3DKettle, 3DLiquidFilter, 3DManualContactorClosed, 3DManualContactorOpen, 3DMill, 3DMixingTee, 3DMotor, 3DOpenStoragePile, 3DOpenTank, 3DOrificePlateInQuickChangeFitt, 3DPachucaCrystallizer, 3DPackedColumn, 3DPlateAndFrameFilterPress, 3DPositiveDisplacementTypeFlowT, 3DPrecipitator, 3DProgrammableLogicControlAuxil, 3DProgrammableLogicControlField, 3DProgrammableLogicControlPrima, 3DRackClassifier, 3DReactor, 3DReciprocatingCompressor, 3DRestrictionOrifice, 3DRibbonBlender, 3DRodBallMill, 3DRollBlender, 3DRollCrusher, 3DRollStand, 3DRotaryCalciner, 3DRotaryDryer, 3DRotaryFeeder, 3DRotaryFilter, 3DRotaryKiln, 3DRotarySeparator, 3DRotaryShelfDryer, 3DRuptureDiscPressure, 3DRuptureDiscVacuum, 3DScrewConveyor1, 3DScrewConveyor2, 3DScrubber, 3DScrubber1, 3DSettlerThickener, 3DSharedDisplaySharedControlAux, 3DSharedDisplaySharedControlFie, 3DSharedDisplaySharedControlPri, 3DSinglePortPitotTubeOrPitotVen, 3DSolidBowlCentrifuge, 3DSphere, 3DSprayDryer, 3DSprayDryer1, 3DStaticMixer, 3DTargetTypeSensor, 3DTransformer, 3DTrap, 3DTurbine, 3DTurbineOrPropellerTypePrimary, 3DVacuumCrystallizer, 3DVacuumFilter, 3DVariableAreaFlowIndicator, 3DVerticalCentrifuge, 3DVerticalValve, 3DVessel, 3DVibratingScreen, 3DVortexSensor, 3DWeighHopper, 3DWeir, 3DWYEConnection

### Air Conditioning (140)

AirConditioning1, AirConditioning10, AirConditioning100, AirConditioning101, AirConditioning102, AirConditioning103, AirConditioning104, AirConditioning105, AirConditioning106, AirConditioning107, AirConditioning108, AirConditioning109, AirConditioning11, AirConditioning110, AirConditioning111, AirConditioning112, AirConditioning113, AirConditioning114, AirConditioning115, AirConditioning116, AirConditioning117, AirConditioning118, AirConditioning119, AirConditioning12, AirConditioning120, AirConditioning121, AirConditioning122, AirConditioning123, AirConditioning124, AirConditioning125, AirConditioning126, AirConditioning127, AirConditioning128, AirConditioning129, AirConditioning13, AirConditioning130, AirConditioning131, AirConditioning132, AirConditioning133, AirConditioning134, AirConditioning135, AirConditioning136, AirConditioning137, AirConditioning138, AirConditioning139, AirConditioning14, AirConditioning140, AirConditioning15, AirConditioning16, AirConditioning17, AirConditioning18, AirConditioning19, AirConditioning2, AirConditioning20, AirConditioning21, AirConditioning22, AirConditioning23, AirConditioning24, AirConditioning25, AirConditioning26, AirConditioning27, AirConditioning28, AirConditioning29, AirConditioning3, AirConditioning30, AirConditioning31, AirConditioning32, AirConditioning33, AirConditioning34, AirConditioning35, AirConditioning36, AirConditioning37, AirConditioning38, AirConditioning39, AirConditioning4, AirConditioning40, AirConditioning41, AirConditioning42, AirConditioning43, AirConditioning44, AirConditioning45, AirConditioning46, AirConditioning47, AirConditioning48, AirConditioning49, AirConditioning5, AirConditioning50, AirConditioning51, AirConditioning52, AirConditioning53, AirConditioning54, AirConditioning55, AirConditioning56, AirConditioning57, AirConditioning58, AirConditioning59, AirConditioning6, AirConditioning60, AirConditioning61, AirConditioning62, AirConditioning63, AirConditioning64, AirConditioning65, AirConditioning66, AirConditioning67, AirConditioning68, AirConditioning69, AirConditioning7, AirConditioning70, AirConditioning71, AirConditioning72, AirConditioning73, AirConditioning74, AirConditioning75, AirConditioning76, AirConditioning77, AirConditioning78, AirConditioning79, AirConditioning8, AirConditioning80, AirConditioning81, AirConditioning82, AirConditioning83, AirConditioning84, AirConditioning85, AirConditioning86, AirConditioning87, AirConditioning88, AirConditioning89, AirConditioning9, AirConditioning90, AirConditioning91, AirConditioning92, AirConditioning93, AirConditioning94, AirConditioning95, AirConditioning96, AirConditioning97, AirConditioning98, AirConditioning99

### Architectural (49)

AmericanFlag, Blueprints, Bricks, Bridge, ConcreteBarrier1, ConcreteBarrier2, ConcreteBarrierWithRailing, ConcreteSlab, DecorativePole, DoorClosed, DoorOpen, DoorsWithCrashbarsClosed, DoorsWithCrashbarsOpen, DoorWithCrashbarClosed, DoorWithCrashbarOpen, ExitSign, Fence, FireHydrant, FlagPole, GarageDoorClosed, GarageDoorOpen, HangingLamp1, HangingLamp2, Hardhat, HighMastPole, IBeam, IBeamShort, LightFixtureWithGuard, LightPole, Lumber, PaneOfGlass, RollUpDoorClosed, RollUpDoorOpen, ShelvingUnit1, ShelvingUnit2, ShelvingUnit3, Shower1, Shower2, Shower3, Sink1, Sink2, StorageCabinet, StreetAndRoadwayPole, StructuralBeam, SuspensionBridge, TrashCan, TSquare, WindowClosed, WindowOpen

### Arrows (63)

3DOppositeArrows, AcceleratingArrowThick, AcceleratingArrowThin, Arrowhead, ArrowSign, BentArrow, ByPassArrow, CurvingArrow, DecreasingArrow, DiagonalBalloon, DiagonalCallOut, DiagonalCallOutFar, DiagonalLeaderLarge, DiagonalLeaderSmall, DirectionalArrows, DoubleArrow, FeatheredArrow, FilledArrow, FlipArrow, FullCrescentArrow, GenericArrow, GenericArrowDiagonal, GenericArrowDiagonalThick, GenericArrowStretched, HalfCrescentArrow, HalfRoundedCrescentArrow, HorizontalBalloon, HorizontalCallOut, HorizontalCallOutFar, HorizontalLeaderLarge, HorizontalLeaderSmall, IndianArrowhead, InsetArrow, InvertedVee, MotionArrow, NoCrescentArrow, OppositeArrows, OppositeArrowsDiagonal, PerpendicularArrows, PointingFinger, PointingFingerThick, RapidArrow, RippleArrow, SimpleArrow, SleekArrow, SnappedArrow, SplittingArrow, StraightArrow, StraightArrow1, StraightArrow2, StraightArrow3, StraightArrow4, StraightHalfArrow, ThickFeatheredArrow, ThinFeatheredArrow, TurnArrow, VerticalBalloon, VerticalCallOut, VerticalCallOutFar, VerticalLeaderLarge, VerticalLeaderSmall, WeatherVane1, WeatherVane2

### ASHRAE Controls & Equipment (99)

ActuatorSpringReturn, ActuatorSpringRetWithPositioner, Add, AirCompressor, AirFlowElement, AirFlowStation, AnalogControlledDigitalOutput, AnalogInputFunction, AnalogOutputFunction, AnalogPressureIndicator, AnalogPressureTemperatureIndica, And, Averager, CentralComputerWithKeyboardCRT, CentrifugalFan, CentrifugalFanWithVariableInlet, Chiller, CompressedAirFilter, ComputerPC, CoolingCoil, CoolingTower, DifferentialPressureController, DifferentialPressureSensor, DigitalControlledAnalogOutput, DigitalInputFunction, DigitalOutputFunction, Divide, DualFunctionTemperatureControll, DuctHumidifier, DuctMountedAveragingTempSensor, DuctMountedAveragingThermostat, DuctMountedHumidityController, DuctMountedHumiditySensor, DuctMountedSmokeDetector, DuctMountedTemperatureSensor, ElectricDuctHeatingCoil, EnthalpyController, Equal, ExclusiveOr, Filter, FlowSwitchLeft, FlowSwitchRight, GreaterThan, HeatExchanger, HeatingCoil, HighSignalSelector, LessThan, LightningProtector, LowSignalSelector, MaintainedContactPushbutton, ManuallyResetHighLimitThermosta, ManuallyResetLowLimitThermostat, ManualSwitch, MinimumPositionSwitch, MoistureTrap, MomentaryPushbutton, Multiply, OperatorConsoleCRTKeyboard, ParallelBladeDamper1, ParallelBladeDamper2, PipeTemperatureSensorWellMounte, PipeThermostatWellMounted, PlateHeatExchanger, PneumaticLine, PneumaticLineRestrictor, PressureController, PressureSensor, Printer, PropellerFan, ProportionalManualController, Pump, RatioFunction, RemoteBulbThermostat, RemoteBulbThermostatInWell, SequencerRatioRelay, SignalReverser, SinglePhaseManualMotorStarter, SmokeDetector, SoftwareAnalogPoint, SoftwareCommandableAnalogPoint, SoftwareCommandableDigitPoint, SoftwareDigitalPoint, SquareRoot, Subtract, SurfaceOrStrapOnThermostat, TelephoneOutlet, TemperatureAndHumidityControlle, TemperatureSensor, TimeClock, TotalizerPulseCountInput, TwoPositionSwitch, UnitHeater, VaneAxialFan, VaneAxialFanVariablePitch, VoltageTransformer, WallMountedHumidityController, WallMountedHumiditySensor, WallMountedTemperatureSensor, WallMountedThermostat

### ASHRAE Ducts (86)

AngleElbow1, AngleElbow10, AngleElbow11, AngleElbow12, AngleElbow13, AngleElbow14, AngleElbow15, AngleElbow16, AngleElbow2, AngleElbow3, AngleElbow4, AngleElbow5, AngleElbow6, AngleElbow7, AngleElbow8, AngleElbow9, BranchTakeoff1, BranchTakeoff2, BranchTakeoff3, BranchTakeoff4, ChangeInDuctElevationDrop1, ChangeInDuctElevationDrop2, ChangeInDuctElevationDrop3, ChangeInDuctElevationRise1, ChangeInDuctElevationRise2, ChangeInDuctElevationRise3, ConicalBranch1, ConicalBranch2, Damper1, Damper2, DuctAirFlowDirection, DuctElbowTurningAwayExhaustDuc2, DuctElbowTurningAwayExhaustDuc3, DuctElbowTurningAwayExhaustDuct, DuctElbowTurningAwayReturnDuct1, DuctElbowTurningAwayReturnDuct2, DuctElbowTurningAwayReturnDuct3, DuctElbowTurningAwaySupplyDuct1, DuctElbowTurningAwaySupplyDuct2, DuctElbowTurningAwaySupplyDuct3, DuctElbowTurningTowardExhaustD2, DuctElbowTurningTowardExhaustD3, DuctElbowTurningTowardExhaustDu, DuctElbowTurningTowardReturnDu2, DuctElbowTurningTowardReturnDu3, DuctElbowTurningTowardReturnDuc, DuctElbowTurningTowardSupplyDu2, DuctElbowTurningTowardSupplyDu3, DuctElbowTurningTowardSupplyDuc, DuctLining1, DuctLining2, DuctSectionExhaust, DuctSectionReturn, DuctSectionSupply, DuctWithBottomAccessDoor1, DuctWithBottomAccessDoor2, DuctWithSideAccessDoor1, DuctWithSideAccessDoor2, DuctWithTopAccessDoor1, DuctWithTopAccessDoor2, ElbowWithoutTurningVanes1, ElbowWithoutTurningVanes2, ElbowWithTurningVanes1, ElbowWithTurningVanes2, FlexibleConnection1, FlexibleConnection2, FlexibleDuct, ManualDamper1, ManualDamper2, ManualSplitter1, ManualSplitter2, RadiusElbow1, RadiusElbow2, RadiusElbow3, RadiusElbow4, RadiusElbow5, RadiusElbow6, RadiusElbow7, RadiusElbow8, SoundActuator1, SoundActuator2, TerminalUnitForDualDuct, TerminalUnitForSingleDuct, Transition, Wye1, Wye2

### ASHRAE Piping (49)

45Elbow, AirSeparator, AutomaticAirVent, AutomaticAirVentWithManualRelea, BasedSupportedElbow, BellAndSpigotJoint, ButterflyValve, ClosedButterflyValve, ClosedDiaphragmValve, ClosedPlugValve, ConcentricReducer, Cross, DiaphragmValve, DoubleBasketStrainer, EccentricReducer, ElbowFacingDown, ElbowFacingUp, FlangedPipeJoint, FloorDrain, FootballGoalpost, FunnelDrain, GroovedMechanicalJoint, Lateral, PipeAnchor, PipeCap, PipeUnion, PipingBallJoint, PipingExpansionJoint, PipingFlexibleConnection, PitotDevice, PlugValve, PressureGaugeWithPigtailSteamSi, PressureGaugeWithShutoffCock, PressureGaugeWithSnubberShutoff, ProprietaryJoint, RoundElbow, ScrewedPipeJoint, ShutoffCock, SolderedPipeJoint, SpringHanger, SquareElbow, Tee, TeeDown, TeeUp, TemperatureAndPressureTap, ThermometerInAWell, ThermometerWell, WeldedPipeJoint, YTypeStrainer

### Basic Shapes (86)

3DCube1, 3DCube2, 3DCube3, 3DCube4, 3DCylinderShort, 3DCylinderTall, 3DFunnel, 3DHexagon1, 3DHexagon2, 3DOctagon1, 3DOctagon2, 3DParallelogram1, 3DParallelogram2, 3DParallelogram3, 3DParallelogram4, 3DPentagon1, 3DPentagon2, 3DRectangle1, 3DRectangle2, 3DRectangle3, 3DRhombus1, 3DRhombus2, 3DRoller1, 3DRoller2, 3DTower, 3DTriangle1, 3DTriangle2, 3DTriangle3, 4By4Grid, 5SidedPolygon, 8By4Grid, Banner, Chart, Cone, CrescentTriangle, Diamond, EquilateralTriangle, Eye, Flowcharting1, Flowcharting10, Flowcharting2, Flowcharting3, Flowcharting4, Flowcharting5, Flowcharting6, Flowcharting7, Flowcharting8, Flowcharting9, Frame, Funnel, Hexagon, HexagonIsh, InvertedTriangles, MirroredRectangles, Octagon, OneEighthPie, OneFourthPie, OneHalfOpenPie, OneHalfOpenPieNoLine, OneHalfPie, Parallelogram, Parchment1, Parchment2, PartyHat, Pentagon, Plank1, Plank2, Polygon, PuzzleCut, Pyramid1, Pyramid2, Pyramid3, Rectangle, RectangleNoCorners, RectangleRoundedBites, ReportGrid, Rhombus, RightTriangle, RoundedIsoscelesTriangle, RoundedPentagon, RoundedRectangle, RoundedRhombus, SplitDiamond, ThreeFourthsPie, Top, Trough

### Blowers (34)

3DISABlower, AirCompressor1, AirCompressor2, AirCompressor3, AirCompressor4, Blower1, Blower2, CentrifugalAirBlower, CentrifugalSquareInlineFan, CoolFanAnimationFrame1, CoolFanAnimationFrame2, FanPoweredTerminalUnit, FiberglassFan, FumeExhauster, GasPump, GrayShadedFan, HVACCompressor, InlineAirFilter, MixedFlowInlineFan, NaturalGasCompressor, PlasticBlower, PressureBlower, RadialFumeExhauster, ReciprocatingCompressor, RegenerativeBlower, SimpleBlower, SimpleCompressor, SimpleCompressor1, SimpleFan1, SimpleFan2, SingleStageCompressor, TurboBlower, VaneaxialFan, VortexBlower

### Boilers (36)

Boiler1, Boiler10, Boiler11, Boiler2, Boiler3, Boiler4, Boiler5, Boiler6, Boiler7, Boiler8, Boiler9, BoilerControl1, BoilerControl2, BoilerControl3, BoilerPerspectiveView, BoilerSymbol, BoilerWithFlames, BoilerWithFlamesAndAPipe, BoilerWithSmallFire, ElectricHotWaterAndSteamBoiler, FireboxBoiler, FlexibleWaterTubeBoiler, FlexibleWaterTubeBoilerCutaway, FourPassBoiler, GasFiredBoiler1, GasFiredBoiler2, LowEmissionBoiler, OilFiredBoiler1, OilFiredBoiler2, PackagedFiretubeBoiler, PulseCombustionBoiler, SkidMountedBoiler, SteamBoiler1, SteamBoiler2, ThermalRecyclingBoiler, WaterBoiler

### Buildings (42)

ArchStyleBuilding, CommercialBuilding1, CommercialBuilding2, CommercialBuilding3, CommercialBuilding4, Factory1, Factory2, Factory3, Factory4, Factory5, Factory6, Factory7, Factory8, Factory9, IndustrialBuilding1, IndustrialBuilding10, IndustrialBuilding11, IndustrialBuilding12, IndustrialBuilding13, IndustrialBuilding14, IndustrialBuilding15, IndustrialBuilding16, IndustrialBuilding17, IndustrialBuilding2, IndustrialBuilding3, IndustrialBuilding4, IndustrialBuilding5, IndustrialBuilding6, IndustrialBuilding7, IndustrialBuilding8, IndustrialBuilding9, IndustrialBuildingWithSlantedRo, IndustrialBuildingWithSmokeStac, ModularOffice1, ModularOffice2, ModularOffice3, ModularOffice4, ModularOffice5, OutdoorEnclosure, Shelter, UtilityBuildingGray, UtilityBuildingGreen

### Chemical (55)

AirScrubber, AirStripper1, AirStripper2, BurnTower, ChemicalMixingTank, ChemicalProcess, ChemicalProcessingTower, CrudeUnit, Crystallizer, Digester1, Digester2, Digester3, Digester4, DistillationColumn1, DistillationColumn2, DistillationColumn3, DistillationColumn4, DryerTower, DryerUnit, ElectronicFlowhood1, ElectronicFlowhood2, EvaporationProcess, Evaporator1, Evaporator2, Evaporator3, ExhaustHood, Filter, FilterSystem1, FilterSystem2, Fractionator, FumeHood, GasAndLiquidSeparator, GasProcessor, HeatedDesiccantDryer, HeatlessDesiccantDryer, ProcessColumn1, ProcessColumn2, ProcessColumn3, ProcessColumn4, ProcessColumn5, ProcessColumn6, ProcessColumn7, ProcessColumn8, ProcessMixer, RefineryTower, RibbonBlender, SegmentedFluxCapacitor, SimpleAirStripper, SimpleDraftTubeBaffleCrystalliz, SimpleFluidizedBedCrystallizer, Stripper, ThermalOxidizer, ThermalOxidizerForPaperIndustry, ThermalProcessingTower, TwoStageChiller

### Computer Hardware (42)

AngledPC, BigOlPrinter, BlackRadioModem, BoxyComputer, Computer, ComputerChip, DesktopPC, Diskette, DotMatrixPrinter, ExpansionCard, FloppyDisk, IBMAS400, IndustrialMouse, LaptopFacingLeft, LaptopFacingRight, LaserJet, LaserPrinter, MainframeHorizontal, MainframeVertical, MainFrameVerticalBeige, Microchip, MiniComputer, Modem, Monitor, Mouse, Network, OfficePC, OldDotMatrixPrinter, PC1, PC2, PCMonitor, PCTerminal, PCWhite, RadioModem, SatelliteDishBlue, SatelliteDishWhite, SimpleMicrochip, SurgeProtector, TapeCartridge, TowerCase, TowerCaseWhite, UPS

### Computer Keys (68)

1, 2, 3, 4, 5, 6, 7, 8, 9, A, Alternate, B, C, Control, D, Delete, DownArrow, E, End, Enter, Escape, F, F1, F10, F11, F12, F2, F3, F4, F5, F6, F7, F8, F9, G, H, Home, I, Insert, J, K, L, LeftArrow, M, N, O, P, PageDown, PageUp, Q, R, RectangularBlankKey, ReturnArrow, RightArrow, S, Shift, SquareBlankKey, T, Tab, TheArtistFormerlyKnownAsPrince, U, UpArrow, V, W, X, Y, Z, Zero

### Containers (56)

2LiterBottle, 3DCardboardBoxSealed, BlueBarrel, Bottle, BoxSealedWithOSHATape, Bucket, BulkContainer, Can, CardboardBox1Sealed, CardboardBox2Sealed, CardboardBoxClosed, CardboardBoxNoFlaps, CardboardBoxOpen, CardboardBoxTopViewClosed, CardboardBoxTopViewOpen, CardboardBoxTopViewSealed, CardboardBoxWithUpArrowsClosed, CardboardBoxWithUpArrowsSealed, Container1, Container2, Crate1, Crate2, FiberglassSquareMeshGratingPers, FiberglassSquareMeshGratingTopV, GrayBarrel, GreenBarrel, HeavyBarrel, LousyBarrel, OpenHeadShippingContainer, PackagingIcon, Pallet, PillBottle, PlasticContainer1, PlasticContainer2, PlasticContainer3, PlasticPallet1FrontView, PlasticPallet1PerspectiveView, PlasticPallet2PerspectiveView, PlasticPallet2SideView, PlasticPallet3PerspectiveView, PlasticPallet3SideView, PlasticPallet4PerspectiveView, PlasticPallet4SideView, PlasticPallet5PerspectiveView, PlasticPallet5SideView, PolyethyleneJar, PrescriptionBottle, SealedBoxWithBarCode, SimpleBoxSealedWithOSHATape, SimpleBoxTopViewClosed, SimpleBoxTopViewOpen, SimpleBoxTopViewSealed, SimpleSealedBoxWithBarCode, SpillDeckPerspectiveView, SpillDeckSideView, YellowBarrel

### Controllers (35)

BasicLoopController, DataAccumulator, DataStorageUnit, DeviceNetIOModule, IOModule1, IOModule2, IOModule3, IOModule4, MicroPLC1, MicroPLC2, MicroPLC3, MicroPLC4, MicroPLC5, MotionController, PCCard, PIDController, PIDLoopController1, PIDLoopController2, PLC1, PLC2, PLC3, PLCController, PumpController, ServoController, SetpointController, Simatic505, SimpleController, SimpleIOModule, SimplePLC1, SimplePLC2, SimplePLC3, SLCController, SmallPLC, TemperatureLimitController, WeighStation

### Conveyors Belt (40)

45Curve1, 45Curve2, 45Curve3, 45Curve4, 45Curve5, 45Curve6, 45Curve7, 45Curve8, 90Curve1, 90Curve2, 90Curve3, 90Curve4, LongDiagonalSegment1, LongDiagonalSegment2, LongHorizontalSegment, LongVerticalSegment, MediumDiagonalSegment1, MediumDiagonalSegment2, MediumHorizontalSegment, MediumVerticalSegment, Merge1, Merge2, Merge3, Merge4, Merge5, Merge6, Merge7, Merge8, ShortDiagonalSegment1, ShortDiagonalSegment2, ShortHorizontalSegment, ShortVerticalSegment, StraightSpur1, StraightSpur2, StraightSpur3, StraightSpur4, StraightSpur5, StraightSpur6, StraightSpur7, StraightSpur8

### Conveyors Misc (26)

AggregatePlant, ExtendedPusher1, ExtendedPusher2, ExtendedPusher3, ExtendedPusher4, HorizontalConveyorSegment, HorizontalConveyorWithPerspecti, InclinedConveyor, InclinedConveyorWithPerspective, LargeWeighBelt, RetractedPusher1, RetractedPusher2, RetractedPusher3, RetractedPusher4, SimpleExtendedPusher1, SimpleExtendedPusher2, SimpleExtendedPusher3, SimpleExtendedPusher4, SimpleHorizontalConveyor, SimpleRetractedPusher1, SimpleRetractedPusher2, SimpleRetractedPusher3, SimpleRetractedPusher4, SmallWeighBelt, SpiralChute, SpiralConveyor

### Conveyors Simple (56)

45Curve1, 45Curve2, 45Curve3, 45Curve4, 45Curve5, 45Curve6, 45Curve7, 45Curve8, 90Curve1, 90Curve2, 90Curve3, 90Curve4, CurvedSpur1, CurvedSpur2, CurvedSpur3, CurvedSpur4, CurvedSpur5, CurvedSpur6, CurvedSpur7, CurvedSpur8, LongDiagonalSegment1, LongDiagonalSegment2, LongHorizontalSegment, LongVerticalSegment, MediumDiagonalSegment1, MediumDiagonalSegment2, MediumHorizontalSegment, MediumVerticalSegment, Merge1, Merge2, Merge3, Merge4, Merge5, Merge6, Merge7, Merge8, ShortCurvedSpur1, ShortCurvedSpur2, ShortCurvedSpur3, ShortCurvedSpur4, ShortCurvedSpur5, ShortCurvedSpur6, ShortCurvedSpur7, ShortCurvedSpur8, ShortDiagonalSegment1, ShortDiagonalSegment2, ShortHorizontalSegment, ShortVerticalSegment, StraightSpur1, StraightSpur2, StraightSpur3, StraightSpur4, StraightSpur5, StraightSpur6, StraightSpur7, StraightSpur8

### Ducts (51)

135DuctJoint, 1Piece135Duct, 1Piece135DuctWithoutJoints, 1Piece45Duct, 1Piece45DuctWithoutJoints, 1PieceHorizontalDuct, 1PieceHorizontalDuctWithoutJoin, 1PieceVerticalDuct, 1PieceVerticalDuctWithoutJoints, 2Piece135Duct, 2Piece45Duct, 2PieceHorizontalDuct, 2PieceVerticalDuct, 45BendDuct1, 45BendDuct2, 45BendDuct3, 45BendDuct4, 45BendDuct5, 45BendDuct6, 45BendDuct7, 45BendDuct8, 45DuctJoint, 45SplitDuct1, 45SplitDuct2, 45SplitDuct3, 45SplitDuct4, 45SplitDuct5, 45SplitDuct6, 45SplitDuct7, 45SplitDuct8, 4Piece135Duct, 4Piece45Duct, 4PieceHorizontalDuct, 4PieceVerticalDuct, 90BendLeftBottomDuct, 90BendLeftTopDuct, 90BendRightBottomDuct, 90BendRightTopDuct, ADuckWeighsTheSameAsAWitch, DuctIntersection, DuctIntersectionWithoutJoints, DuctTeeDown, DuctTeeLeft, DuctTeeRight, DuctTeeUp, HorizontalDuctJoint, VerticalDuctJoint, WyeBottomDuct, WyeLeftDuct, WyeRightDuct, WyeTopDuct

### Electrical (83)

3PhaseACMotor, 5PositionSelectorSwitch, AdjustableResistor, AlarmHorn, ANDGate, Battery1, Battery2, BridgeRectifier, Capacitor1, Capacitor2, Capacitor3, ChassisGround, CircuitBreaker, Clock, Crystal, DCMotor, DCMotorWithShunt, Diode1, Diode2, Disconnect, DPDTSwitch, EarthGround, ElectricalPlug1, ElectricalPlug2, EmergencyStopPushbutton, Fan, Fuse1, Fuse2, Ground, HandOffAutoSelectorSwitch, Inductor, Jumper, Lamp1, Lamp2, LED, MotorControlCenterStabs, MotorOverload, NormallyClosedFloatSwitch, NormallyClosedFlowSwitch, NormallyClosedHeldOpenLimitSwit, NormallyClosedLimitSwitch, NormallyClosedPressureVacuumSwi, NormallyClosedProximitySwitch, NormallyClosedPushbutton, NormallyClosedRelayContact, NormallyClosedTemperatureSwitch, NormallyClosedTimedToClose, NormallyClosedTimedToOpen, NormallyOpenFloatSwitch, NormallyOpenFlowSwitch, NormallyOpenHeldClosedLimitSwit, NormallyOpenLimitSwitch, NormallyOpenPressureVacuumSwitc, NormallyOpenProximitySwitch, NormallyOpenPushbutton, NormallyOpenRelayContact, NormallyOpenTemperatureSwitch, NormallyOpenTimedToClose, NormallyOpenTimedToOpen, NOTGate, OnOffSelectorSwitch, ORGate, PilotLight, Potentiometer, RelayCoil, RelayStyle1, RelayStyle2, Resistor, ShieldedPlug, Solenoid, SPDTSwitch, Speaker, SPSTSwitch, Thermocouple, ThreePhaseCircuitBreaker, ToggleSwitch, Transformer, VariableCapacitor1, VariableCapacitor2, VariableResistor, XORGate, ZenerDiode1, ZenerDiode2

### Finishing (45)

AirBlastEquipment, Anode1, Anode2, AnodeBasket, AnodizingAndPlatingChiller, AqueousConveyorWasher, AutomatedHoist1, AutomatedHoist2, BasketStrainer, BatchOven1, BatchOven2, BatchOven3, Bin1, Bin2, BlackOxideSystem, Clarifier, CleaningSystem, Coil, CompactAirDryer1, CompactAirDryer2, CompressedAirRackingMachine1, CompressedAirRackingMachine2, ConveyorWashSystem, DualCylinderPump, EvaporativeTank, FinishingIcon, FinishingStation, FinishingTank, HeatExchanger, HighEnergyVibratoryBowl, HighTemperatureBenchtopFurnace, ManualDipOperation, MetalCoatingSystem1, MetalCoatingSystem2, OilWaterSeparator, Oven, PolyproplyeneCarbonCartridge, Rack, SemiAutomaticPowderSystem, StrippingSystem, TubeHopperMaterialReceiver, UltrafiltrationMembraneSystem, WalkInOven, WastewaterReductionSystem, ZincPlatingFilterSystem

### Flexible Tubing (24)

45DegreeBend1, 45DegreeBend2, 45DegreeBend3, 45DegreeBend4, 45DegreeBend5, 45DegreeBend6, 45DegreeBend7, 45DegreeBend8, 90DegreeBend1, 90DegreeBend2, 90DegreeBend3, 90DegreeBend4, HorizontalFitting, LongHorizontalFlexibleTubing, LongVerticalFlexibleTubing, Medium135DegreeFlexibleTube, Medium45DegreeFlexibleTube, MediumHorizontalFlexibleTubing, MediumVerticalFlexibleTubing, Short135DegreeFlexibleTube, Short45DegreeFlexibleTube, ShortHorizontalFlexibleTubing, ShortVerticalFlexibleTubing, VerticalFitting

### Flow Meters (35)

3DFlowNozzle, 3DVenturiTube, AnalogOutputFlowSensor, CyclonicFlowMeter, FlowElement1, FlowElement2, Flowmeter2, Flowmeter3, Flowmeter4, Flowmeter5, Flowmeter6, Flowmeter7, Flowmeter8, FlowMeterWithCone, FlowSystem, FlowTotalizer, FlowTube, MagneticFlowMeter1, MagneticFlowmeter2, MagneticFlowmeter3, MassFlowmeter, MultiPointFlowMeter, SimpleFlowmeter1, SimpleFlowmeter2, SimpleFlowRateController, SmartCoriolisMassFlowmeter, SmartMagneticFlowmeter, ThermalMassFlowmeter, TurbineMeter1, TurbineMeter2, TurbineMeter3, UltrasonicFlowTransmitter, VenturiFlowMeter, VenturiFlowMeter1, VortexMeter

### Food (72)

BatchFluidBedProcessor, BeerBottle, BeerCan, BenchtopHomogenizer, Box, Can, CanLowDetail, Centrifugation, Clarification, Closer, ColloidMill, ConcentrateDispenser, ContaminationFreePositiveDispla, CrossBeltSeparator, Decanter, DehydrationLine, Dehydrator, Distillation, DrumMagnet, Fermentation, FillingSystem1, FillingSystem2, FilterSystem, FoodProcessing, FoodProcessingAndProductionIcon, GlassBottleNoCap, GlassBottleWithCap, GrainSilo, GrateMagnet, InlineMixerEmulsifier1, InlineMixerEmulsifier2, MagneticLiquidTrap, MetalDetector, MicroFlowmeter, MilkCarton, Mixer, MixingHopper, NitrogenGenerator, OnlineMoistureAndConstituentAna, OvenSystem, Packaging, PlasticBottle, PlasticTray, PowerAndLiquidMixer, SanitaryAirFilter, SanitaryHeater, SanitaryInlineMixer, SanitaryTransferPump, ScreenSeparator, Separator1, Separator2, Separator3, ShellAndTubeHeatTransfer, Slicer, StainlessSteelBlender1Closed, StainlessSteelBlender1Open, StainlessSteelBlender2Closed, StainlessSteelBlender2Open, StainlessSteelBlender3, StainlessSteelHopper, StainlessSteelSpeedReducer1, StainlessSteelSpeedReducer2, StandardRibbonMixer, Storage, TraySealer, TubeInTubeHeatTransfer, TurboEmulsifier, VacuumMixerBlender, VacuumStuffer, VacuumSystem, VerticalBlender, ViscosityMeter

### General Mfg (68)

Assembly, AtomicPower, Bauxite, BlowMolding, Calendering, Casting, CastingMoldingAndMetallurgy, Ceramic, Chemical, Chrome, City, Closing, CoalMining, CompressionMolding, Copper, CuttingShearing, Diamond, ElectricAppliances, ElectricTransmission, EndSealing, EngineeringMaterials, Extrusion, FactoryDistrict, FinishingAndCoating, Gear, Gold, HeatSealing, HeavyManufacturing, ImpulseOrBeadSealing, InjectionMolding, InspectionAndQualityControl, Iron, IronSymbol, Laminating, Lead, LongitudinalSealing, Lumber, Magnesium, Maintenance, Manganese, MaterialForming, MaterialRemoval, Metalworking, Mining, Nickel, Oil, Paper, Printing, ProductGeneralized, Registering, RotationalCasting, Silver, Sluice, Splicing, Spreading, SteamPower, Sulphur, TearTape, Textile, TextileProcessing, Thermoforming, Tin, Tungsten, Uranium, WaterPower, WrappingInnerPackage, WrappingOuterPackage, Zinc

### Heating (108)

Heating1, Heating10, Heating100, Heating101, Heating102, Heating103, Heating104, Heating105, Heating106, Heating107, Heating108, Heating11, Heating12, Heating13, Heating14, Heating15, Heating16, Heating17, Heating18, Heating19, Heating2, Heating20, Heating21, Heating22, Heating23, Heating24, Heating25, Heating26, Heating27, Heating28, Heating29, Heating3, Heating30, Heating31, Heating32, Heating33, Heating34, Heating35, Heating36, Heating37, Heating38, Heating39, Heating4, Heating40, Heating41, Heating42, Heating43, Heating44, Heating45, Heating46, Heating47, Heating48, Heating49, Heating5, Heating50, Heating51, Heating52, Heating53, Heating54, Heating55, Heating56, Heating57, Heating58, Heating59, Heating6, Heating60, Heating61, Heating62, Heating63, Heating64, Heating65, Heating66, Heating67, Heating68, Heating69, Heating7, Heating70, Heating71, Heating72, Heating73, Heating74, Heating75, Heating76, Heating77, Heating78, Heating79, Heating8, Heating80, Heating81, Heating82, Heating83, Heating84, Heating85, Heating86, Heating87, Heating88, Heating89, Heating9, Heating90, Heating91, Heating92, Heating93, Heating94, Heating95, Heating96, Heating97, Heating98, Heating99

### HVAC (76)

Actuator1, Actuator2, AirCaptureHood, AirCleaner, AirConditioner1, AirConditioner2, AirConditioner3, AirCurtain, AirHandlingUnit1, AirHandlingUnit2, AirHandlingUnit3, AirHandlingUnit4, AirHandlingUnit5, BoyzInTheVentHood, BTUTotalizer, BuildingChiller, BuildingHeatMakeUpUnit, CarbonFilter, ChilledWaterCoolingCoils, Chiller, ChillerHeater, ChillerSystem, CommercialStorageTank, Compressor, Condenser, ContaminentBarrier1, ContaminentBarrier2, Deaerator1, Deaerator2, Deaerator3, Dehumidifier, Diffuser, DoubleDamper, ElectronicFlowhood, EnergyRecoveryVentilator1, EnergyRecoveryVentilator2, ExhaustFan, ExpansionJoint, Furnace, GasElectricWallMount, GasFiredInfraredHeater1, GasFiredInfraredHeater2, GrilledHeatExchanger, HeaterDamper, HeatingAndCoolingUnit1, HeatingAndCoolingUnit2, HeatingCoil, HeatPump, HeavyDutyWaterHeater, HighVelocityExhaustSystem, HVACUnit, IndirectFiredIndustrialHeater1, IndirectFiredIndustrialHeater2, NaturalGasCompressor, PortableAirConditioner, PressurizationUnit, RadiatorCoil, RooftopAirConditioner, RooftopUnit, RoofVent, RoundDamper, SimpleAirHandingUnit, SimpleFilter1, SimpleFilter2, SingleDamper, ThermalPurgeUnit, TripleDamperClosed, TripleDamperFullyOpen, TripleDamperPartiallyOpen, TripleDamperWithCircularOpening, UnitVentilator, VentHood, VentilationSystem, Ventilator, WaterHeater, WindowAirConditioner

### Icons and Bitmaps (161)

AccessIcon, ActionIcon, AttentionIcon, AttentionIconExplosive, BackupToFloppyIcon, BarGraphIcon1, BarGraphIcon2, BarrelWithLabel, BarrelWithNoLabel, BeakerIcon, BigBlueInformationIcon, BigGreenQuestionMark, BigRedHand, BigYellowExclamationPoint, BookshelfIcon, BooksIcon, BorlandAbortButton, BorlandCancelButton, BorlandHelpButton, BorlandIgnoreButton, BorlandNoButton, BorlandOKButton, BorlandRetryButton, BorlandYesButton, CalculatorIcon1, CalculatorIcon2, CalculatorIcon3, CameraIcon, CDIcon, CDROMDriveIcon, ChartIconLarge, ChartIconSmall, CheckedBox, CheckedDiamond, ClaspEnvelopeIcon, ClockIcon, ColinAfterHeTastedTheExperiment, CombinationLockIcon, ComputerIcon, ConstructionIcon, ControlPanelIcon, CoolUpArrow, CPUIcon, DangerIcon, DiagnosticsIcon, DocumentIcon1, DocumentIcon2, DocumentIcon3, DocumentIcon4, DonTForgetIcon, DownArrow, DXFFileViewerIcon, DynamiteIcon, ElevatedTankIcon, EmergencyShowerIcon, ExcelIcon, ExitSignIcon, ExternalModemIcon, FastForwardArrows, FaxIcon, FileManagerIcon, FilingCabinetIcon, FireIcon, FlowmeterIcon, FolderIcon, FoldersIcon, GlobeIcon, GraphIcon1, GraphIcon2, GreenCheckMark, HandshakeIcon, HangingKey, HardDiskIcon, HardDriveIcon1, HardDriveIcon2, HelpIconBlue, HelpIconYellow, HistDataIcon, InternationalNoIcon, JeanLucPicard, KeyboardIcon, KeySlot, LeftArrow, LightningBoltIcon1, LightningBoltIcon2, MapIcon, MediaPlayerIcon, MoneyIcon, MouseIcon, MouseIconLarge, MouseIconSmall, MSDOSIcon, MulticoloredFoldersIcon, NetworkedDriveIcon, NetworkIcon, NotepadIcon, NoticeIcon, NovellNetworkIcon, OpenFolderIcon, PaperclipIcon, PCCardIcon, PCExpansionCardIcon, PCIcon, PCMonitorIcon, PLCDataMonitorIcon, PLCIcon, PointingFinger, PortIcon, PrinterIcon1, PrinterIcon2, PrinterIcon3, PumpGreen, PumpIcon, PumpRed, QuestionIcon, RainbowIcon, RedNoSymbol, RedX, RegisterIcon, ReminderIcon, RemovableHardDiskIcon, ReportIcon, RestoreFromFloppyIcon, RewindArrows, RightArrow, SadFaceIcon, SafeIcon, SatelliteDishIcon, SelectorSwitchTurnedLeft, SelectorSwitchTurnedRight, SlotWithKeyTurnedHorizontal, SlotWithKeyTurnedVertical, SmileyFaceIcon, SolitaireIcon, SpeakerIcon, SpreadsheetIcon, SteelBall, StopSignIcon, StopwatchIcon, SwissArmyKnifeIcon, SyringeIcon, TapeCartridgeIcon, TapeDriveIcon, ToolboxIcon, ToolIcon, ToolkitIcon, ToolsIcon, TrafficSignalGreen, TrafficSignalRed, TrafficSignalYellow, TrumpetIcon, UncheckedBox, UncheckedDiamond, UpArrow, USAFlagIcon, ValveWithActuator, VoltageMeterIcon, WastebasketIcon, WordIcon, WorldIcon, WriteIcon

### Industrial Misc (27)

AssemblyWorker, Barcode, Barcode2, BarCodeScanner, Blueprints, Bolt1, Bolt2, Bricks, CautionTag, ChainLinks, Gears, Hardhat, HeavyDutySpring, Lumber, MayorMcCheese, Pills, PlasticsAndRubberIcon, Robot, RobotGray, RobotOrange, Roller, SteelRoll, SymbolFactoryCreator, TestTubes, TextilesIcon, TSquare, UtilityImages

### International Symbols (41)

Airport, AtomicEnergy, Biohazard, BlankBlackSign, BlankWhiteSign, Danger, DangerHighVoltage, DangerSign1, DangerSign2, DangerSignYellow, Decrease, Empty, FirstAid, Fragile, Full, Handicapped, Hotel, Increase, Information, Large, Men, NoParking, NoSmoking, Off, Parking, PeopleCrossing, PicnicArea, Pound, Radioactive, Restaurant, SignWithDownArrow, SignWithLeftArrow, SignWithRightArrow, SignWithUpArrow, Small, Stop, Time, WhiteFlag, Women, YellowSignWithRightArrow, Yen

### ISA Symbols (183)

3WaySolenoidValveWithReset, 4WaySolenoidValve, AdsorptionColumn, AdsorptionDryer, AgitatedBatchCrystallizer, Agitator, AgitatorBlade, AngleBlowdownValve, AngleValve, AtmosphericTank, AutogenousGrinder, AveragingPitotTube, BagFilter, BallValve, BatchDryer, BeltConveyor, BeltDryer, Bin, BlowdownValve, Blower, ButterflyValveOrDamper, CapillaryTubeLong, CapillaryTubeShort, CheckValve, CircuitBreaker, Compressor, ComputerFunctionAuxiliaryLocati, ComputerFunctionFieldMounted, ComputerFunctionPrimaryLocation, ConeRoofTank, ControlValveWithHandActuator, Conveyor, CoolingTower, Cyclone, CycloneSeparator, CylinderActuatedValveDoubleActi, DeltaConnection, DiaphragmActuatedValveWithPosit, DiaphragmValve, DiscreteInstrumentAuxiliaryLoca, DiscreteInstrumentFieldMounted, DiscreteInstrumentPrimaryLocati, DistillationColumnWithTrays, DistillationPackedColumn, DistillationTower, DrumDryer, DrumMixer, ElectricBinarySignalLong, ElectricBinarySignalShort, ElectricSignalLong, ElectricSignalShort, ElectromagneticOrSonicSignalGu2, ElectromagneticOrSonicSignalGui, ElectromagneticOrSonicSignalNo2, ElectromagneticOrSonicSignalNot, ElectrostaticPrecipitator, Elevator, Evaporator, Evaporator1, EvaporatorForcedCirculation, EvaporatorNaturalConvection, FinnedExchanger, FloatingRoofTank, FloatingRoofVessel, FlowNozzle, FlowRegulatorSelfContained, FlowStraighteningVane, Flume, ForcedAirExchanger, FourWayValve, Furnace, Fuse, GasHolder1, GasHolder2, GateValve, GyratoryCrusher, HandControlValve, HelicalMixer, Hopper, HorizontalVessel, HydraulicSignalLong, HydraulicSignalShort, Hydroscreen, InlineMixer1, InlineMixer2, InternalSystemLinkSoftwareOrDa2, InternalSystemLinkSoftwareOrDat, JacketedKettle, JacketedVessel, JawCrusher, Kettle, LiquidFilter, ManualContactorClosed, ManualContactorOpen, MechanicalLinkLong, MechanicalLinkShort, Mill, MixingTee, Motor, OpenStoragePile, OpenTank, OrificePlateInQuickChangeFittin, PachucaCrystallizer, PackedAdsorptionColumn, PackedColumn, PlateAndFrameFilterPress, PlugValve, PneumaticBinarySignalLong, PneumaticBinarySignalShort, PneumaticSignalLong, PneumaticSignalShort, PositiveDisplacementTypeFlowTot, Precipitator, PressureBalancedDiaphragmActuat, PressureSafetyValve, ProgrammableLogicControlAuxilia, ProgrammableLogicControlFieldMo, ProgrammableLogicControlPrimary, Pump, RackClassifier, Reactor, ReciprocatingCompressor, RegulatorSelfContained, RegulatorWithExternalPressureTa, RestrictionOrifice, RestrictionOrificeDrilledInValv, RibbonBlender, RodBallMill, RollBlender, RollCrusher, RollStand, RotaryActuated, RotaryCalciner, RotaryDryer, RotaryFeeder, RotaryFilter, RotaryKiln, RotaryPlugValve, RotarySeparator, RotaryShelfDryer, RuptureDiscPressure, RuptureDiscVacuum, ScrewConveyor1, ScrewConveyor2, Scrubber, Scrubber1, SettlerThickener, SharedDisplaySharedControlAuxil, SharedDisplaySharedControlField, SharedDisplaySharedControlPrima, SinglePortPitotTubeOrPitotVentu, SolidBowlCentrifuge, Sphere, SprayDryer1, SprayDryer2, StaticMixer, StopCheckValve, TargetTypeSensor, ThreeWayValve, Transformer, Trap, Turbine, TurbineOrPropellerTypePrimaryEl, UndefinedSignalLong, UndefinedSignalShort, VacuumCrystallizer, VacuumFilter, VacuumSafetyValve, Valve, ValveFailIndeterminate, ValveFailLocked, ValveWithActuator, ValveWithBleedOrPurgeConnection, ValveWithLongShaft, VariableAreaFlowIndicator, VenturiTube, VerticalCentrifuge, Vessel, VibratingScreen, VortexSensor, WeighHopper, Weir, WYEConnection

### Laboratory (23)

Beaker1, Beaker2, Beaker3, BenchtopFumeHood, ChemicalIcon, ElectronicFlowhood1, ElectronicFlowhood2, ExhaustHood, Flask1, Flask2, FumeHood, Funnel1, Funnel2, GlassBowl, GraduatedCylinder, Microscope, MortarAndPestle, Pills, Report, SimpleCanopyHood, SimpleTankHood, TestTubes, Thermometer

### Machining (88)

AutomaticChucker1, AutomaticChucker2, AutomaticScrewMachine, AutomaticUniversalGrinder, BallMill, BedTypeHorizontalSpindleProduct, CenterlessGrinder, CMM1, CMM2, CNCChucker, CNCCoordinateMeasuring, CNCTurretPunch, CNCTurretPunchPress, CNCVerticalMachiningCenter, CNCVerticalMill, CompactCNCTurningCenter, ComputerAssistedLathe, CorrectiveRollerLeveler, DeburringMachine, DiscGrinder, DrillBit, DrillTapMachine, EngineLathe, FloorPlate, GangTooledTurningMachine, GearAnimationFrame1, GearAnimationFrame2, Grinder, GrindingMachine, GrindingMill, HeavyDutyBandSawingMachine, HighSpeedFlyingOpticLaserSystem, HobSharpener, HorizontalHydraulicHone, HorizontalJigMill, HorizontalMachiningCenter1, HorizontalMachiningCenter2, HorizontalMill, HorizontalSpindleGrinder, HorizontalSpindleSurfaceGrinder, HydraMechanicalPressBrake, HydraulicPressBrake1, HydraulicPressBrake2, HydraulicPressBrake3, IndustrialOven, IndustrialVacuumSystem, InternalGrindingMachine, KneeMachiningCenter, LappingAndPolishingSystem, MechanicalIronworker, MechanicalPressFrontView, MechanicalPressSideView, MistCollector, MultipleSpindleDrill, PartsWasher, PowerMetalPress, PowerSquaringShear, PressFrontView, PressSideView, ProductionBandSaw, ProductionMachiningCenter, PunchPress, RadialDrill1, RadialDrill2, RollingMill, RotarySurfaceGrinder, RotaryTransferMachine, SawBlade, SeamWelder, SprayNozzle, StampingMachine, StationaryPipeThreader, StraightSidePress, SwissTypeAutomatic, ThreadInspectionDevice, TransferPress, TurningCenter, UniversalTurningCenter, VerticalAutomaticCuttingToolPre, VerticalBandSaw, VerticalCompressionHydraulicPre, VerticalLathe, VerticalMachiningCenter1, VerticalMachiningCenter2, VerticalMachiningCenter3, VerticalSpindleRotarySurfaceGri, VibratoryDeburringMachine, WireEDMMachine

### Maps and Flags (23)

Earth, FlagOfAustralia, FlagOfBelgium, FlagOfCanada, FlagOfFrance, FlagOfGermany, FlagOfItaly, FlagOfJapan, FlagOfNetherlands, FlagOfNorway, FlagOfPoland, FlagOfRussia, FlagOfSingapore, FlagOfSweden, FlagOfTaiwan, FlagOfUnitedKingdom, FlagOfUSA, MapOfAfrica, MapOfAsia, MapOfAustralia, MapOfCanada, MapOfEurope, MapOfUSA

### Material Handling (119)

8YearDustCollector, AdvancedClassificationSystem, AeroMechanicalConveyor1, AeroMechanicalConveyor10, AeroMechanicalConveyor11, AeroMechanicalConveyor12, AeroMechanicalConveyor2, AeroMechanicalConveyor3, AeroMechanicalConveyor4, AeroMechanicalConveyor5, AeroMechanicalConveyor6, AeroMechanicalConveyor7, AeroMechanicalConveyor8, AeroMechanicalConveyor9, AGIMixer, AirSweptPulverizer, AirsweptTubularDryer, BagDumpStation, BaghouseDustCollector, BallMill, BulkBagDischarger, BulkBagFeeder, BulkBagFiller, BulkBagFillingStation, BulkBagLoader, BulkRailcar, CartridgeDustCollector, CentrifugalTypeSifter, Centrifuge, Clarifier, ColloidMixer, CompactSprayDryer, ConeCrusher, ConicalScrewProcessor, Cyclone1, Cyclone2, DiscPulverizer1, DiscPulverizer2, DoubleRollCrusher, DryerCooler, DustCollector1, DustCollector2, DustCollector3, DustCollector4, DustCollector5, DustCollector6, DustReclaim, ElevatorForPowdersAndPellets, Feeder, FlowMeter, FluidizingConveyor, GravimetricFeeder1, GravimetricFeeder2, Grinder, GrindingMill, Hammermill1, Hammermill2, HighVacuumConveyor, Homomixer, Hopper1, Hopper2, Hopper3, Hopper4, Hopper5, JawCrusher1, JawCrusher2, LossInWeightFeeder, MillClassificationSystem, ModularFeeder, Particles, PipelineMixer, PlantVacuumSystem, PowderApplicator, PowderMixer, Refiner, RotaryAirlockFeeder1, RotaryCutter, RubberGranulator, SelfDumpingHopper, Shredder1, Shredder2, Silo1, Silo2, Silo3, Silo4, SimpleAgglomeration, SimpleAirClassifier, SimpleBagDump, SimpleBulkBagFiller, SimpleCentrifugalScalper, SimpleClassifierMill, SimpleDynaSlideFeeder, SimpleFeeder, SimpleFilter, SimpleFineGrindingMill, SimpleHammermill1, SimpleHammermill2, SimpleHopperWithMaterial, SimpleRollerMill, SimpleRotaryAirlockFeeder, SimpleScreener, SimpleShredder, SimpleSilo, SimpleSolidsProcessing, SimpleTransporter, SimpleVibratingScreen, SimpleWeighHopper, SpiralConveyorWithHopper, StainlessSteelHeavyDutyMixer, ThreeStageWetCollector, Truck, TruckLoader, VacuumBoost, VacuumPressureUnloader, VerticalShaftImpactor, VibratingBinDischargerWithDualO, VolumaticFeederMachine, VolumetricFeeder, WireMeshContainer

### Mining (63)

Briquetter, BulkCarrier, CarbideBlades, CarbideToolAnimationFrame1, CarbideToolAnimationFrame2, CoalCar, CoalConveyor3, CoalCrusher, CoalPile1, CoalPile2, CoalPile3, CoalPulverizer, ContinuousMiner, Conveyor1, Conveyor2, Crusher, CutterDrum, Cyclone1, Cyclone2, Cyclone3, DewateringPump, DirectDriveCrusher, DirtPile1, DirtPile2, Drill, DualPurposeHauler, ExcavatorRig, Hauler1, Hauler2, HaulerComingAtYou, HaulerWithLoad, HighPressurePump, HydraulicExcavatorDown, HydraulicExcavatorUp, HydraulicExcavatorWithLoadUp, IndustrialDrive, LongwallSystem, LongwallSystemSideView, MiningBit1, MiningBit2, MiningToolAnimationFrame1, MiningToolAnimationFrame2, MiningToolAnimationFrame3, OverburdenHauler, Pump, QuadrollCrusher, Separator, Shearer1, Shearer2, ShuttleCar, SimpleCrane1, SimpleCrane2, SimpleExcavator1, SimpleExcavator2, SimpleExcavator3, SimpleHauler1, SimpleHauler2, SimpleHauler3, Sizer1, Sizer2, Sizer3, Sizer4, SurfaceDrillingTool

### Misc Pipes (39)

CopperPipe90Curve1, CopperPipe90Curve2, CopperPipe90Curve3, CopperPipe90Curve4, CopperPipeJunction, CopperPipeTee1, CopperPipeTee2, CopperPipeTee3, CopperPipeTee4, GasPipe90Curve1, GasPipe90Curve2, GasPipe90Curve3, GasPipe90Curve4, GasPipeJunction, GasPipeTee1, GasPipeTee2, GasPipeTee3, GasPipeTee4, LongHorizontalCopperPipe, LongHorizontalGasPipe, LongVerticalCopperPipe, LongVerticalGasPipe, SegmentedGasPipe90Curve1, SegmentedGasPipe90Curve2, SegmentedGasPipe90Curve3, SegmentedGasPipe90Curve4, SegmentedGasPipeJunction, SegmentedGasPipeTee1, SegmentedGasPipeTee2, SegmentedGasPipeTee3, SegmentedGasPipeTee4, SegmentedLongHorizontalGasPipe, SegmentedLongVerticalGasPipe, SegmentedShortHorizontalGasPipe, SegmentedShortVerticalGasPipe, ShortHorizontalCopperPipe, ShortHorizontalGasPipe, ShortVerticalCopperPipe, ShortVerticalGasPipe

### Misc Symbols 1 (71)

3DBlock, 5PointAsterisk, 6PointAsterisk, 7PointAsterisk, Add, Apostrophe, Applause, Asterisk, Automobile, Beaker, Briefcase, Bulb, Button, CallOutArrow, CallOutCloud, CallOutEllipse, CallOutRectangle, CallOutThought, Camera, CheckeredFlag, Clipboard, CloseBracket, Coffee, CoffeeCup, Coin, Coins, CornerFrame, Cutaway, Dollar, DownEscalator, Envelope, Equals, Flowcharting, Folder, FrownFace, GlassBowl, Important, Laboratory1, Laboratory2, Laboratory3, Laboratory4, Laboratory5, Magnifier, Man, Multiply, NewBanner, Notice, Omega, OpenBracket, OpenFolder, Pad, Parentheses, People, PieChart1, PieChart2, ShadedTextbox, SmileFace, SolidBorder, Squiggle, StatisticsPicture, Stopwatch, Sunbather, Tag, TwinBorder, UJoint, UpEscalator, VideoCamera, WayToGo, WelcomeGuy, Window, Wow

### Misc Symbols 2 (82)

12PointStar, 6PointStar, 7PointStar, ABomb, Arch, Banner, BigX, Bottle, BrightCallOut, Buildings1, Buildings2, Buildings3, CallOut, Candle, Castle, CellularTelephone, Checkmark, CheckmarkInBox, Chess, Church, Circles, Clock, CombinationLockClosed, CombinationLockOpen, CrescentArc, DeskCalendar, DigitalTelephone, EnvelopeClosed, EnvelopeOpen, ExplodingStar, FilingCabinetClosed, FilingCabinetOpen, Fortress, Fuzzball, GoldBell, GoldKey, GoldStar, GreenCheckmark, Hammer, HandWithPencil, Headphones, Highway, House1, House2, IdeaLightBulb, Impact, Infinity, Interstate, Key, Mailbox, MusicNote, North, Not, Package, Padlock1, Padlock2, Paintbrush, Pencil, PushPin1, PushPin2, RedX, Ribbon, Safe, Scissors1, Scissors2, Screwdriver, SimpleBell, SineWave, Skyline, Spotlights, Stapler, Star, Starburst, StarFlash, Telephone, Thumbtack, TrackLights, Trophy, TwinklingStar, Watermelon, Windows, Wrench

### Mixers (24)

3DISAAgitator, 3DISAInlineMixer, 3DMixer, CondensateCollectionTank, Impeller, ISAAgitator, ISAInlineMixer, MagneticMixer, Mixer1, Mixer2, Mixer3, Mixer4, Mixer5, MixerBlade, PneumaticMixer1, PneumaticMixer2, PortableMixer, ScrewTypeMixer, SimpleMixer, SubmersibleMixer, TankWithAgitator, TurbineAgitator1, TurbineAgitator2, TurbineAgitator3

### Motors (39)

3DISAMotor1, 3DISAMotor2, 3DMotor, Actuator, BrakeMotor, BrushlessMotor, Compressor, ExplosionProofMotor, InverterDrive, ISAMotor, Motor1, Motor10, Motor11, Motor12, Motor13, Motor14, Motor15, Motor16, Motor17, Motor18, Motor19, Motor2, Motor3, Motor4, Motor5, Motor6, Motor8, Motor9, PneumaticBrake, ServoMotor1, ServoMotor2, ShaftEncoder, SimpleMotor1, SimpleMotor2, SimpleMotor3, SimpleMotor4, SmartMotor, SpeedReducer, SteppingMotorDriverUnit

### Nature (74)

BlueFire1, BlueFire2, BlueFlame1, BlueFlame2, Bubbles1, Bubbles2, Bubbles3, Cactus1, Cactus2, ChristmasTree, ChristmasTreeDecorated, CloudGray, Clouds, CloudWhite, CoalPile, CoolSun, CrescentMoon, DarkCloud1, DarkCloud2, DarkCloud3, DirtMound1, DirtMound2, DirtMound3, DirtPile, Duck, Eagle, Evergreen, EvergreenTree, Fire1, Fire2, Fire3, Fire4, Fire5, Fire6, Fire7, Fish, Flame1, Flame2, Flame3, FlamesWithSmoke, FlamingMoe, FlowerGreen, FlowerYellow, Houseplant, LeafLightBrown, LeafReddishBrown, LegoTreeIcon, LightCloud1, LightCloud2, LightCloud3, LightCloud4, LightCloud5, LightningBoltLeft, LightningBoltRight, LightWispyClouds, MapleLeaf, Moon, Mountain, OilDrop, PalmTree, PalmTrees, Plant1, Plant2, Rockscape1, Rockscape2, SimpleTree, Snowflake, Stick, Tree, TreeStump, TropicalBackground, Water, WaterDrop, WispyDarkClouds

### Operator Interface (28)

Annunciator, BlackCursorArrow, Clipboard, HandheldProgrammer, HandHeldScope, IndustrialPanel, IndustrialPC1, IndustrialPC2, IndustrialPC3, IndustrialPC4, IndustrialPC5, InstrumentCalibrator, Keypad1, Keypad2, LightSwitchOff, LightSwitchOn, LongFaceplateWithBolts, MultiLineLongFaceplateWithBolts, OperatorInterface1, OperatorInterfacePanel1, OperatorInterfacePanel2, OperatorInterfacePanel3, PanelView1, PanelView2, RedBeacon, ShortFaceplateWithBolts, SimpleOperatorInterface, WhiteCursorArrow

### Panels (14)

ControlCabinet1, ControlCabinet2, ControlPanel1, ControlPanel2, ControlPanel3, ElectricalPanel, GenericPanel, MotorControlCenter, PanelBank, PlasticEnclosure, StainlessSteelControlPanel, StainlessSteelEnclosure1, StainlessSteelEnclosure2, TerminationPanel

### Pipes (82)

120StraightLong, 120StraightShort, 135StraightShort, 150StraightLong, 150StraightShort, 180Angle1, 180Angle2, 180Angle3, 180Angle4, 30Angle1, 30Angle2, 30Angle3, 30Angle4, 30Angle5, 30Angle6, 30Angle7, 30Angle8, 30StraightLong, 30StraightShort, 45Angle1, 45Angle2, 45Angle3, 45Angle4, 45Angle5, 45Angle6, 45Angle7, 45Angle8, 45StraightShort, 60Angle1, 60Angle2, 60Angle3, 60Angle4, 60Angle5, 60Angle6, 60Angle7, 60Angle8, 60StraightLong, 60StraightShort, 90Curve1, 90Curve2, 90Curve3, 90Curve4, CrackedPipeHorizontal, CrackedPipeVertical, CutEnd1, CutEnd2, DoubleFlangeWithBoltsHorizontal, DoubleFlangeWithBoltsVertical, FlangeHorizontal, FlangeVertical, FlangeWithBoltsOnBottom, FlangeWithBoltsOnLeft, FlangeWithBoltsOnRight, FlangeWithBoltsOnTop, FlangeWithPipeExtendingDown, HairpinTurnDown, HairpinTurnLeft, HairpinTurnUp, Intersection1, Intersection2, Intersection3, LongHorizontalPipe, LongVerticalPipe, OpenEnd1, OpenEnd2, Reducer1, Reducer2, Reducer3, RightAngle1, RightAngle2, RightAngle3, RightAngle4, ShortHorizontalPipe, ShortVerticalPipe, Tee1, Tee2, Tee3, Tee4, Tee5, Tee6, Tee7, Tee8

### Plant Facilities (52)

AccessLadder, BrickExhaustStack, BrickExhaustStackWithDeck, ChainLinkFence, ChainLinkFenceGreen, ChainLinkFenceWithBarbedWire, ChainLinkFenceWithBarbedWireGre, CommunicationsTower, Crane, DarkSmoke1, DarkSmoke2, EmergencyShower, EnclosedLadder, ExhaustStack, ExhaustStackWithWarningStripes, ExposedLadder, GuardScreen, HorizontalRailing, IndustrialPlatform1, IndustrialPlatform2, IndustrialPlatform3, IndustrialPlatform4, IndustrialPlatform5, IndustrialStairs1, IndustrialStairs2, IndustrialStairs3, IndustrialStructure1, IndustrialStructure2, IndustrialStructure3, Ladder, LightSmoke1, LightSmoke2, LiveMezzanineDecking, MezzanineDecking, MezzanineWithOffice, OilRig1, OilRig2, OilRig3, OilRig4, OilWell, ProcessingPlant1, ProcessingPlant2, PulpMill, PyramidCommunicationTower, Refinery1, Refinery2, SmoothExhaustStack, SplitIndustrialStairs, SteelGrating1, SteelGrating2, VerticalStairs, WeighBridge

### Power (61)

3PhaseSwitchingEnclosure, ACDrive1, ACDrive2, ACDrive3, AceExplorer, BoxPad, Bushing, CarBattery, CircuitBreaker, CombustionTurbine, DCPowerSupply, DieselBackedUPSSystem, DieselGenerator, Generator, Insulator, Meter, MeterGauge, NuclearPowerPlant, NuclearReactors, Outlet, PadMountedGear, Pedestal, PorcelainInsulator, PowerMonitor, PowerPlant, Recloser, Rectifier1, Rectifier2, Rectifier3, SCRAssembly1, SCRAssembly2, SimpleMotorDrive, SimpleRecloser, SimpleSubstation, SolarPowerPanel, SpliceBox, Starter, SurgeArrestor, Transformer, Transformer1, Transformer3, TransformerComponent, TransformerMonitor, TransmissionTower, TransmissionTower3, TransmissionTower4, TransmissionTower5, UninterruptablePowerSupply, UtilityImages, UtilityPole, UtilityPole1, UtilityPole2, UtilityPole3, UtilityPole4, UtilityPole5, UtilityPole6, UtilityPole7, UtilityPoleWithCables, UtilityPoleWithTwoSetsOfCables, VacuumSwitch, VariableSpeedDrive

### Process Cooling (20)

AbsorptionChiller, Chiller1, Chiller2, Chiller3, ColdGeneratorChiller, CoolingTower1, CoolingTower2, CoolingTower3, CoolingTower4, CoolingTower5, CoolingUnit, EngineDrivenChiller, EngineDrivenRefrigerationSystem, ExplosionProofIndustrialRefrige, LargePortableChiller, NaturalGasChiller, NaturalGasRefrigerationSystem, SimpleCoolingTower, TemperatureControlUnit, WaterCooledChiller

### Process Heating (72)

BatchOven1, BatchOven2, BatchOven3, Boiler1, Boiler2, Boiler3, Boiler4, BoilerWithFlames, BoilerWithFlamesAndAPipe, BoilerWithSmallFire, Calender, CirculationHeater, Compensator, Condenser1, Condenser2, Condenser3, ConveyorizedOven, Evaporator, ExpansionLoop, FlamelessThermalOxidizer, HeatExchanger1, HeatExchanger10, HeatExchanger11, HeatExchanger12, HeatExchanger13, HeatExchanger2, HeatExchanger3, HeatExchanger4, HeatExchanger5, HeatExchanger6, HeatExchanger7, HeatExchanger8, HeatExchanger9, HeatingElement1, HeatingElement2, HeatRecoverySystem1, HeatRecoverySystem2, HeatTransferSystem, HotOilHeater, HotOilSystem, ImmersionHeater, IndirectLargeVolumeWaterHeater, LowEmissionBurner, OilFiredBoiler1, OilFiredBoiler2, PowerBurner, ProcessHeater1, ProcessHeater2, ProcessHeater3, ProcessHeater4, ProcessHeater5, ProcessHeater6, RecirculatingSteamGenerator, ShellAndTubeCondenser, SimpleCondenser, SimpleHeatExchanger, SimpleSteamGenerator1, SimpleSteamGenerator2, SteamBoiler, SteamGenerator, SteamGenerator1, SteamGenerator2, SteamGenerator3, SteamMixer, SteamTrap, SteamTrap2, ThermalFluidHeater1, ThermalFluidHeater2, ThermalRecyclingBoiler, TurbocoilHotOilHeater, WarmingOven, WaterHeaterSystem

### Pulp & Paper (35)

AutomaticGuidedVehicleSystem, Baler, BiodegradableDescaler, Calendering, CorrugatedRoll, DebalingSystem, DefiberingSystem, Deionizer, DetrashingSystem, DewiringSystem, DuplexLubeOilFilter1, DuplexLubeOilFilter2, FilterSkid, FineSlottedScreeningSystem, GravityFilter, HydraulicSkid, MillWinder, PaperCoatingMachine1, PaperCoatingMachine2, PaperRoll1, PaperRoll2, PaperRoller1, PaperRoller2, ParticleCounter, PressureScreen, PulpAndPaperIcon, ScrewPress, Separator, SheetBreakDetectionSystem, ShoePress, ShowerDriver, ThermalOxidizer, UhleBox, VacuumPump, WaterRemoval

### Pumps (99)

3DISAPump, 3DPump, AirOperatedDiaphragmPump, AirPoweredPump, CentrifugalPump1, CentrifugalPump2, CentrifugalPump3, CentrifugalPump4, CentrifugalPump5, CentrifugalPump6, CentrifugalPump7, CentrifugalPumpWithIntegralPump, CentrifugalThermoplasticPump, ChemicalPump1, ChemicalPump2, ClassicPump1, ClassicPump2, ClassicPump3, ClassicPump4, ClassicPump5, CoolPump, CorrosionResistantContinuousDut, CorrosionResistantSubmersiblePu, DiaphragmPump1, DiaphragmPump2, EndSuctionCentrifugalPump, ExplosionProofPump, FlangedPump, FlexMountedCentrifugalPump, HeavyDutyPlasticCentrifugalPump, HighTempHeatTransPump, HighViscosityPump, HighVolumePump, HorizontalPump1, HorizontalPump2, HorizontalPump2Left, HorizontalPump2Right, HorizontalPump3, HorizontalPump4, HorizontalPump5, HorizontalPump6, HorizontalPump7, HorizontalPumpLeft, HorizontalPumpRight, HorizontalSolidsHandlingVortexP, HorizontalSplitCasePump, IsolatingDiaphragmPump, LargeVolumeChemicalAndSubmersib, MagDriveNonMetallicPump, MagDrivePump1, MagDrivePump2, MagDrivePump3, MeteringPump, MeteringPump2, MeteringPump3, MeteringPump4, OilPump, OilWellPump, PlungerPump, PositiveDisplacementGearPump, Pump, PumpForHighlyCorrosiveApplicati, PumpingTrap, RotaryVacuumPump, SeallessPump, SelfPrimingCentrifugalPump, SewagePump, SimplePump1, SimplePump2, SimplePump3, SimplePump4, SimpleVerticalPump1, SimpleVerticalPump2, SolidsHandlingSelfPrimingPump, SRHPump, StandardFlangePositiveDisplacem, SubmersibleSumpPump, SubmersibleSumpPump2, SumpPump, ThreadedGear, TubePump, VacuumPump, VerticalPump1, VerticalPump10, VerticalPump11, VerticalPump12, VerticalPump13, VerticalPump2, VerticalPump3, VerticalPump4, VerticalPump5, VerticalPump6, VerticalPump7, VerticalPump8, VerticalPump9, VerticalPumpDown, VerticalPumpUp, WhitePump, YellowPump

### Safety (27)

Barricade1, Barricade2, DoNotEnterSign, LockoutTag, LockoutTagBackground, LongHairedFreakyPeopleNeedNotAp, OrangeDiamondCautionSign, OrangePylon, OrangeWarningSign, OSHATapeBlackWhiteChecked, OSHATapeBlackWhiteStriped, OSHATapeRedWhiteChecked, OSHATapeRedWhiteStriped, OSHATapeYellowBlackChecked, OSHATapeYellowBlackStriped, SmallCautionSign, SmallDangerSign, SmallWarningSign, StopSign, WhiteDangerSign, WhiteFloorStandSign, YellowCautionSign, YellowDiamondCautionSign, YellowFloorStandSign, YellowPylon, YellowWarningStripe, YieldSign

### Scales (36)

BatteryPoweredBenchScale, LowProfileDrumScale, Scale1, Scale2, ScaleFrom0To100Style1, ScaleFrom0To100Style2, ScaleFrom0To10Style1, ScaleFrom0To10Style2, ScaleFrom0To120Style1, ScaleFrom0To120Style2, ScaleFrom0To140Style1, ScaleFrom0To140Style2, ScaleFrom0To150Style1, ScaleFrom0To150Style2, ScaleFrom0To160Style1, ScaleFrom0To160Style2, ScaleFrom0To180Style1, ScaleFrom0To180Style2, ScaleFrom0To200Style1, ScaleFrom0To200Style2, ScaleFrom0To20Style1, ScaleFrom0To20Style2, ScaleFrom0To30Style1, ScaleFrom0To30Style2, ScaleFrom0To40Style1, ScaleFrom0To40Style2, ScaleFrom0To50Style1, ScaleFrom0To50Style2, ScaleFrom0To60Style1, ScaleFrom0To60Style2, ScaleFrom0To70Style1, ScaleFrom0To70Style2, ScaleFrom0To80Style1, ScaleFrom0To80Style2, ScaleFrom0To90Style1, ScaleFrom0To90Style2

### Segmented Pipes (41)

1Piece135DegreeSegmentedPipe, 1Piece45DegreeSegmentedPipe, 1PieceHorizontalSegmentedPipe, 1PieceVerticalSegmentedPipe, 3Piece135DegreeSegmentedPipe, 3Piece45DegreeSegmentedPipe, 3PieceHorizontalSegmentedPipe, 3PieceVerticalSegmentedPipe, 45DegreeBend1, 45DegreeBend2, 45DegreeBend3, 45DegreeBend4, 45DegreeBend5, 45DegreeBend6, 45DegreeBend7, 45DegreeBend8, 6Piece135DegreeSegmentedPipe, 6Piece45DegreeSegmentedPipe, 6PieceHorizontalSegmentedPipe, 6PieceVerticalSegmentedPipe, 90DegreeBend1, 90DegreeBend2, 90DegreeBend3, 90DegreeBend4, SegmentedPipeIntersection, SegmentedPipeSplit1, SegmentedPipeSplit2, SegmentedPipeSplit3, SegmentedPipeSplit4, SegmentedPipeSplit5, SegmentedPipeSplit6, SegmentedPipeSplit7, SegmentedPipeSplit8, SegmentedPipeTeeDown, SegmentedPipeTeeLeft, SegmentedPipeTeeRight, SegmentedPipeTeeUp, WyeDownSegmentedDuct, WyeLeftSegmentedDuct, WyeRightSegmentedDuct, WyeUpSegmentedDuct

### Sensors (55)

Accelerometer, AnalogGauge, BinLevelMonitor, CircularChartRecorder, DigitalIndicator, DigitalPressureController, DissolvedOxygenMeter, FiberOpticTemperatureSensor, FluidSensor, GasDetector1, GasDetector2, GasMonitor, GenericTransmitter, HandHeldMeter, HumiditySensor, InfraredCO2Analyzer, LevelSwitch, LevelTransmitter1, LevelTransmitter2, LinescanCamera, LoadCell, MachineVisionCamera1, MachineVisionCamera2, MachineVisionCameraOnBoom, MicrowaveLevelSensor, MicrowaveSludgeDensityMeter, NoncontactThermometer, OxygenTransmitter, PressureGuage, PressureTransmitter, RadarLevelTransmitter, RFCapacitanceLevelMeter, RTDWithIndustrialWeatherproofAl, Sensor1, Sensor2, Sensor3, Sensor4, Sensor5, Sensor6, Sensor7, Sensor8, Sensor9, SimpleCamera, SimpleChromatograph, SimpleTransmitter, SimpleVisionSystem, SmartGasChromatograph, SolarThermometer, StripChartRecorder, TankGauge, TankMeter, TankRadarTransmitter, TemperatureTransmitter1, TemperatureTransmitter2, UltrasonicProximitySensor

### Tank Cutaways (23)

CrackedCutAway, CutAway1, CutAway2, CutAway3, CutAway4, CutAwayArrayOfCircles1, CutAwayArrayOfCircles2, CutAwayDiamondGrating, CutAwayWithThickLine, EllipticalCutAway, EllipticalCutAwayWithThickLine, FreeformCutAway1, FreeformCutAway2, JaggedCutAway1, JaggedCutAway2, JaggedCutAway3, JaggedCutAway4, JaggedCutAway5, LEDStyleCutAwayWith10Segments, LEDStyleCutAwayWith20Segments, RectangularCutAway, RoundedRectangleCutAway, TriangularCutAway

### Tanks (145)

5GallonBucket, AirCylinder, AirTank, Barrel, BatchTank, Bolt, BrewKettle, ChamberWithFlange, Container, CorrosionResistantTankMedium, CorrosionResistantTankShort, CorrosionResistantTankTall, DayTank, Drum, EllipticalBulkStorageTank, FlatVessel1, FlatVessel2, FlatVessel3, FlatVessel4, FlatVessel5, FlatVessel6, FlatVessel7, FlatVessel8, FreeStandingLegTank, GlassLinedTank, GreenCylinder, GreenVessel, Hatch, HeatExchanger, Hopper, HydropneumaticTank, LargeConeBottomPolyethyleneTank, LiquidStorageDrum, MixTank, MoldedPolyethyleneTank, PolyethyleneChemicalMixTank, PolyethyleneMixAndFillTank, PolyethyleneStorageTank, PolyethyleneStorageTankWithTwin, PolyethyleneTank1, PolyethyleneTank2, PolyethyleneTankWithMixer, Pond, PondWithPlantLife, PressureVessel, Reactor1, Reactor2, Reactor3, Reactor4, Reactor5, Reactor6, Reactor7, ReactorTank, ReactorWithAgitator, ReactorWithHatchAndLadder, ReinforcedTankWithMixer, RoundReactorWithLegs, SiloWithSpiralLadder, SiloWithStraightLadder, SimpleProcessTank, SimpleReactor, SimpleTank1, SimpleTank2, SimpleTank3, SimpleTank4, SimpleTank5, SimpleTankSystem1, SimpleTankSystem2, SimpleTankSystem3, SmoothSilo, SphericalTank1, SphericalTank2, SphericalTankWithRivets, StabilizationTank, StainlessSteelCylinder, StorageFacility1, StorageFacility10, StorageFacility11, StorageFacility12, StorageFacility13, StorageFacility2, StorageFacility3, StorageFacility4, StorageFacility5, StorageFacility6, StorageFacility7, StorageFacility8, StorageFacility9, StorageTanks, StorageTankWithLadder, Tank1, Tank10, Tank11, Tank12, Tank13, Tank14, Tank15, Tank16, Tank17, Tank18, Tank19, Tank2, Tank20, Tank21, Tank22, Tank23, Tank24, Tank25, Tank26, Tank27, Tank28, Tank29, Tank3, Tank30, Tank31, Tank32, Tank33, Tank34, Tank35, Tank36, Tank37, Tank38, Tank39, Tank4, Tank40, Tank5, Tank6, Tank7, Tank8, Tank9, TankBank, TankSupport1, TankSupport2, TankWithCutaway, TankWithHatch, TankWithRivets1, TankWithRivets2, TankWithRivets3, TankWithRivetsAndLadder, UndergroundStorageTankOrButterf, VerySmoothTank1, VerySmoothTank2, VerySmoothTank3, VerySmoothTank4, WeldedTank

### Textures (181)

3DCircles, 3DCirclesLarge, 3DSquares, 3DSquaresLarge, Barcode, Bars, BasketWeave, Blend, Blocks, Bricks1, Bricks2, Bricks3, Bricks4, ChainLinkConveyorLargeLinksOnBl, ChainLinkConveyorLargeLinksOnDa, ChainLinkConveyorLargeLinksOnLi, ChainLinkConveyorLargeLinksOnWh, ChainLinkConveyorSmallLinksOnBl, ChainLinkConveyorSmallLinksOnDa, ChainLinkConveyorSmallLinksOnLi, ChainLinkConveyorSmallLinksOnWh, ChainLinkFenceLarge, ChainLinkFenceSmall, CheckerboardMetallic, Clouds, ConveyorBeltHorizontal, Diamonds, Fiber, Foliage, Fungus, GradientHorizontal, Granite, Grass1, Grass2, Grid, GridLarge, GridSmall, HolyMetal, LegalPadGray, LegalPadYellow, LunarSurface, MarbleRoyalBlue, Mineral, Noise, NoiseBlendedDark, NoiseBlendedLight, NoiseTeal, OrangeWarningStripesNarrow, OrangeWarningStripesWide, OSHAStripesNarrow, OSHAStripesWide, Pattern1, Pattern2, Pattern3, Pattern4, PittedMetal, Pizza, PizzaNoMushrooms, RectangularPanels, RecycledPaper, RedBrick, RivetsDarkGray, RivetsLightGray, Rock, RollersHorizontal, RollersVertical, Shingles, SidingNarrow, SidingWide, Sky2, SkyLightBlue, Soil1, Soil2, SplattersGray, SquarePanels, StarrySky, SteelBalls, SteelFloorWithTractionLarge, SteelFloorWithTractionSmall, SteelGirderOOO, SteelGirderVVV, SteelGirderXXX, SteelGrating, SteelGratingLargeDiamonds, SteelGratingLargeRectangles, SteelGratingLargeSquares, SteelGratingMediumRectangles, SteelGratingSmallDiamonds, SteelGratingSmallRectangles, SteelGratingSmallSquares, SteelPlatesWithRivets, SteelPlatesWithScrews, StoneWallLarge, StoneWallSmall, Surface, Texture147, Texture148, Texture149, Texture150, Texture151, Texture152, Texture153, Texture154, Texture155, Texture156, Texture157, Texture158, Texture159, Texture160, Texture161, Texture162, Texture163, Texture164, Texture165, Texture166, Texture167, Texture168, Texture169, Texture170, Texture171, Texture172, Texture173, Texture174, Texture175, Texture176, Texture177, Texture178, Texture179, Texture180, Texture181, Texture182, Texture183, Texture184, Texture185, Texture186, Texture187, Texture188, Texture189, Texture190, Texture191, Texture192, Texture193, Texture194, Texture195, Texture196, Texture197, Texture198, Texture199, Texture200, Texture201, Texture202, Texture203, Texture204, Texture205, Texture206, Texture207, Texture208, Texture209, Texture210, Texture211, Texture212, Texture213, Texture214, Texture215, Texture216, Texture217, Texture218, Texture219, Texture220, Texture221, Texture222, Texture223, Texture224, Texture225, Threads1, Threads2, Vegetation, Vent, WaterDarkBlue, WaterLightBlue, YellowFoil

### Valves (73)

3D3WaySolenoidValveWithReset, 3D3WayValve, 3D4WaySolenoidValve, 3D4WayValve, 3DAngleBlowdownValve, 3DAngleValve, 3DBallValve, 3DBlowdownValve, 3DButterflyValveOrDamper, 3DCheckValve, 3DControlValveWithHandActuator, 3DCylinderActuatedValveDoubleAc, 3DDiaphragmActuatedValveWithPos, 3DDiaphragmValve, 3DFlowRegulatorSelfContained, 3DGateValve, 3DHandControlValve, 3DPlugValve, 3DPressureBalancedDiaphragmActu, 3DPressureSafetyValve, 3DRegulatorSelfContained, 3DRegulatorWithExternalPressure, 3DRestrictionOrificeDrilledInVa, 3DRotaryActuated, 3DRotaryPlugValve, 3DStopCheckValve, 3DVacuumSafetyValve, 3DValve, 3DValveFailIndeterminate, 3DValveFailLocked, 3DValveWithActuator, 3DValveWithBleedOrPurgeConnecti, 3DValveWithLongShaft, AirOperatedShutoffValve, BallValve, BallValve2, BlueControlValveWithFlange, BlueControlValveWithNoFlange, CheckValveHorizontal, CheckValveVertical, CompactValve, ControlValue, ControlValve2, ControlValve3, ControlValveHorizontal, ControlValveVertical, ControlValveWithDiaphragmActiva, ControlValveWithGrayFitting, DrainValve, GlobeControlValve, HandValve1, HandValve2, HandValve3, HandValve4, HandValveHorizontal, HandValveVertical, HighResolutionValvePositioner, Knob, MotorValve, PinchValve, PlasticControlValve, PlasticDiaphragmValve, PlasticSwingCheckValve, PVCCheckValve, PVCTwoWayBallValve, RotaryPlugValve, SafetyShutoffValve, SafetyValve, SimpleValve, SolenoidValve, ValveHandle1, ValveHandle2, ValveWheel

### Vehicles (44)

18WheelerTruck, 18WheelerTruck2, 18WheelerTruck3, AirplaneRight, AirplaneUp, Bicycle, Bulldozer, Car1, Car2, Car3, Car4, DumpTruck, DumpTruckLowered, DumpTruckRaised, FlatbedTruck1, FlatbedTruck2, FlatShelfCart, ForkLift1, Forklift2, Helicopter, IndustrialTire, LiquidVacuumTanker, Loader, Locomotive, PlatformTruck, RailroadBoxCar1, RailroadBoxCar2, RailroadCrossingSignal, RailroadTankerCar1, RailroadTankerCar2, RailroadTankerCar3, RailroadTrack, RailroadTracks, Ship, Simple18WheelerTruck, Simple18WheelerTruck2, SimpleTruck1, SimpleTruck2, SteeringWheel, TankerTruck1, TankerTruck2, Tire, TruckCominAtYa, TruckForHaulin

### Water & Wastewater (112)

Absorber, AerationBasin, AerationBasin2, AerobicDigester1, AerobicDigester2, AirDiffuserSystem, AnaerobicSequencingBatchReactor, BagFiltrationSystem, BeltFilterPress1, BeltFilterPress2, BiologicalTreatmentPlant, BlueFilter, BubbleDiffuserInSludgeTank, CarbonAbsorber, ChemicalFeeder1, ChemicalFeeder2, Chlorinator, Clarifier1, Clarifier2, Clarifier3, Clarifier4, Clarifier4Cutaway, ClarifierAndThickenerDrive, ClarifierAndThickenerDrive2, ClarifierSideView, ClarifierWithRecarbTank, CloseCoupledSelfPrimer, ContainmentBasin, CoveredDomeTank1, DewateringSystem, Digester1, Digester2, DigesterGasTanks, DiscAndDrumFilter, DissolvedAirFlotation, DryingSystem, ElevatedTank1, ElevatedTank10, ElevatedTank11, ElevatedTank2, ElevatedTank3, ElevatedTank4, ElevatedTank5, ElevatedTank6, ElevatedTank7, ElevatedTank8, ElevatedTank9, EnvironmentalGasProcess, ExplosionProofEnclosure, FeederAndDisintegrator, Filter, FilterHousing, FilterPress1, FilterPress2, Flocculators, FlowGateClosed, FlowGateOpen, Flume, FlutedElevatedTank, GiantSkeeter, GravityBeltThickener, GritChamber, Incinerator, InclinedPlateClarifier, LiquidSolutionFeeder, LowSpeedAeratorDriveForWastewat, Membranes, MicroScreen, MotorizedFlowGateClosed, MotorizedFlowGateOpen, OilSkimmer, OilWaterSeparator, OilWaterSeparator2, OilyWaterSeparationAndRecycling, OxygenGenerator, PaddleDryer, PlateClarifier, PolymerInjectionSystem, PolymerMixingSystem, PrimayClarifier, RotaryDrumThickener, Screen, ScrewDrive, ScrubberModule, SimpleElevatedTank, SimpleEvaporator, SimpleFilter, SimpleFilter2, SludgeDigester, SludgeLagoon, SphericalStorageTank, Spigot1, Spigot2, SubmersibleMixer, TreatmentBasin1, TreatmentBasin2, TreatmentBasin3, TreatmentBasin4, TreatmentBasin5, TreatmentBasin6, TreatmentTanks, VacuumFilter, WashWaterTreatmentAndRecoverySy, WastewaterEvaporator, WastewaterGrinder, WastewaterTank, WaterFilter, WaterTreatmentBasinsTopView, WaterTreatmentPlant, WaterTreatmentStorage, WaterTreatmentSystem, WetDustCollector

### Wire & Cable (21)

AdditiveInjectionSystem, AutomaticWinder, BalingPress, Coil, Extruder1, Extruder2, Extruder3, Extruder4, ExtrusionBoosterPump, HorizontalBaler, HorizontalBalerSlateBlue, MembraneBundle, SimpleAutomaticCablePrefeeder, SimpleExtruder, SimpleWireStacker, SimpleWireStripper, TowCutter, WireMachine, WireSpool1, WireSpool2, WoodenSpool

