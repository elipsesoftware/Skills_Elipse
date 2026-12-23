---
name: elipse-plantmodel
description: >-
  Biblioteca PlantModel do Elipse E3/Power - objetos xf*/xo* p/ equipamento, medidas, estados,
  setpoint, comando, intertravamento, Faceplates, EPM/FlexControl. Libs PMBasic/Resources/PMXRef.
  **AddObject; TUDO nasce de um DataServer.** **xfSetPointsFolder SEM "P"** (com P erro 424).
  **Tag/WriteTag/FaceplateTemplate = STRING do caminho atribuída DIRETO** (CreateLink: erro 5 /
  Class not registered). **Por script o CustomConfig NÃO roda: xf* fica sem link com o
  xoScadaSource filho (qualidade ruim) → CreateLink Value/Quality/TimeStamp à mão.** **MultiState
  True no PAI E em CADA xoScadaSource.** **AuthorizedGroups HIERÁRQUICO, o mais restritivo.**
  xfAnalogInfo SÓ em xfMeasuresFolder. **xoLogger obrigatório (Logger.LogSvc) + script drenando dicProps.** Triggers: PlantModel,
  PMBasic, Faceplate, Intertravamento, Setpoint, EPM, FlexControl, xfSetPointsFolder, erro 424,
  Tag STRING, erro 438, CustomConfig, RunEvent, qualidade ruim, xoLogger, dicProps, MultiState,
  AuthorizedGroups.
---

# Elipse E3 / Power — Biblioteca PlantModel

A **PlantModel** é uma biblioteca de objetos que padroniza como uma aplicação **Elipse E3** / **Elipse Power** (e o **Elipse FlexControl**) modela uma planta industrial: equipamentos, medidas, estados, setpoints, comandos e intertravamentos. Em vez de cada projeto inventar sua própria estrutura de Tags, a PlantModel oferece objetos prontos (`XFolder` especializados) com **semântica conhecida**, o que traz quatro ganhos:

- **Unificar** o desenvolvimento de aplicações no E3/Power e no FlexControl.
- **Acelerar** a construção de Telas e XControls — em especial *pop-ups*/**Faceplates** montados dinamicamente a partir do `xmlData` do objeto.
- **Dar significado aos dados** quando enviados a outros sistemas, principalmente o **EPM (Elipse Plant Manager)**.
- **Facilitar o retorno** de informações processadas pelo EPM (consultas, cálculos) de volta para o E3/Power.

> **Fonte:** Manual do Usuário da Biblioteca PlantModel (Elipse Software, rev. 1.0.20) — **leia-o antes de deduzir**: HTML `plantmodelmanual_ptb\` (`plantmodel_object_*.html`, uma página por objeto — numa distribuição 2.5.164 da HighPerformance veio em `HighPerformance\Help\plantmodelmanual_ptb\`); na distribuição 2.6 vem como `HighPerformance\PlantModel\Manual_PlantModel.pdf`, junto com os `.lib` e o `PlantModel.e3pkg`. Os arquivos `.lib` são *Compound Files* binários — esta skill documenta o que o manual expõe (propriedades, enums, comportamento de eventos). Assinaturas de método de baixo nível além do manual **não** são cobertas; confirme empiricamente no Studio se precisar de algo fora desta lista.

> **Companion skills:**
> - [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) — DataServer/DataFolder onde os objetos PlantModel são instanciados; InternalTag/IOTag por trás das Associações `Value`/`WriteTag`/`Tag`.
> - [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) — `IOTag` referenciado por `xoScadaSource.Tag`, `xfCommandUnit.WriteTag`, `xfParameter.WriteTag`.
> - [`elipse-alarms`](../elipse-alarms/SKILL.md) — o `AlarmSource` que vive como filho de `xfAnalogInfo`/`xfDiscreteInfo`/`xfParameter`; `AlarmSeverity` do `xfPlantFolder`.
> - [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) — `EnableHistorian`/`HistorianDeadband` definem o que o EPM/Historian grava.
> - [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) — grupos verificados por `AuthorizedGroups`/`EnableAuthControl`.
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) + [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — criar/instanciar os objetos via VBS (`AddObject`) e amarrar eventos (`CustomConfig`, `OnStartRunning`).
> - [`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md) — criação em massa via CSV (fallback).
> - [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) — abrir as Telas de Faceplate apontadas por `FaceplateTemplate`.

---

## Instalação da biblioteca

A PlantModel é formada por **3 arquivos de biblioteca**:

| Lib | Conteúdo |
|-----|----------|
| `PMBasic.lib` | Núcleo — todos os objetos `xf*` e `xo*` (exceto a referência) |
| `PMBasicResources.lib` | Recursos (textos, imagens, definições auxiliares) usados pelo PMBasic |
| `PMXRef.lib` | Apenas o objeto `xfPMRef` (referência cruzada a outro objeto) |

**No E3/Power:** copie os 3 `.lib` para o diretório da aplicação e **adicione-os ao Domínio**. Os objetos são então instanciados **a partir de um `DataServer`** (não soltos no projeto). **No FlexControl:** ao copiar a aplicação padrão, as libs já vêm dentro do `FlexControl.e3pkg` — nada a instalar.

---

## Hierarquia dos objetos

```
DataServer (raiz — tudo é instanciado a partir daqui)         ← ver elipse-tags-dataserver
└── xfPlantFolder ............ equipamento / estrutura genérica (vira Bomba, Motor, ...)
      ├── xfMeasuresFolder ... agrupa medidas analógicas/parâmetros
      │     ├── xfAnalogInfo .......... medida analógica  ┐
      │     ├── xfDiscreteInfo ........ medida discreta   │ filhos opcionais (fontes):
      │     ├── xfParameter ........... setpoint          │   xoScadaSource (tempo real)
      │     └── xfStringInfo .......... texto             │   xoOperatorSource (manual)
      │              └─ (fontes) ......................... ┘   xoSimulationSource (simulação)
      │                                                        AlarmSource (alarme nativo)
      ├── xfStatusFolder ..... agrupa xfDiscreteInfo (indicadores binários)
      ├── xfSetPointsFolder .. agrupa xfParameter (separados das medidas)
      ├── xfCommandFolder .... agrupa comandos
      │     └── xfCommand ............. estrutura de comando (CommandMode: Modo/Favorito/Jog)
      │           ├── xfCommandUnit ... ação concreta (Ligar, Desligar, Auto, ...)
      │           │     └── xfInterlockGroup → xfInterlockUnit (bloqueia ESTA unidade)
      │           └── xfInterlockGroup → xfInterlockUnit (bloqueia o xfCommand inteiro)
      └── xfInterlockGroup ... → xfInterlockUnit (bloqueia TODOS os comandos do PlantFolder)

Logger (Pasta de Dados dedicada)
└── xoLogger ............... ÚNICO, nome "LogSvc" → caminho "Logger.LogSvc"

xfPMRef (lib PMXRef) ....... ponteiro p/ qualquer objeto; evita duplicar definições
```

**Regras de aninhamento (do manual):**

- `xfAnalogInfo` **só** pode existir dentro de `xfMeasuresFolder`. `xfParameter` pode ficar em `xfMeasuresFolder` **ou** `xfSetPointsFolder`.
- `xfPlantFolder` **não** aceita Medidas (`xfAnalogInfo`/`xfDiscreteInfo`) diretas — coloque-as sempre dentro de uma pasta. Aceita Pastas de Dados, `xfCommandFolder`, `xfMeasuresFolder`, `xfParameter`, `xfStatusFolder` e `xfInterlockGroup`.
- Para **especializar** (uma "Bomba", um "Motor"), crie um `XFolder` próprio com as mesmas propriedades do `xfPlantFolder` — ou use o `xfPlantFolder` e diferencie via `TypeInfo`.
- Um `xfInterlockGroup` pode pendurar em `xfCommandUnit` (bloqueia a ação), em `xfCommand` (bloqueia o comando) **ou** em `xfPlantFolder` (bloqueia todos os comandos filhos).

---

## Propriedades comuns a TODOS os objetos PlantModel

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `AuthorizedGroups` | Texto | Lista de grupos autorizados a comandar, separados por `;` (ex.: `"ADMIN;OPERADORES"`). Verificada contra o grupo do usuário logado. **Hierárquica** — ver abaixo. |
| `Caption` | Texto | Texto de exibição / significado do objeto (usado nas Telas de Faceplate). |
| `FaceplateTemplate` | Associação | Template que define o conteúdo da Tela de Faceplate (objetos da lib **HighPerformance Template Extensions**, instanciáveis no servidor). A propriedade `PopUpCode` do template informa as **abas** exibidas no Faceplate. |
| `FlexControlRef` | Texto | Referência ao objeto do FlexControl que originou este objeto. |
| `xmlData` | Texto | Código **XML** que descreve o conteúdo do objeto e dos filhos. Usado em runtime para o Viewer fazer **busca rápida por conteúdo** sem múltiplas idas ao servidor (essencial nos Faceplates). |

### `AuthorizedGroups` é hierárquico e usa a condição MAIS restritiva

A permissão é avaliada nos níveis **PlantFolder → CommandFolder → Command**. Se um nível está vazio (`""`), herda-se o nível superior. O resultado é a interseção mais restritiva. Exemplo do manual:

```
PlantFolder   : "Engenharia"
CommandFolder : "Gerentes;Supervisores"
Command1      : "Operadores"
Command2      : ""               ' herda Command/CommandFolder/PlantFolder
```
→ um **operador** consegue executar `Command1` (listado lá), mas **não** `Command2` (que herda "Gerentes;Supervisores;Engenharia"). Ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) para grupos/usuários.

---

## Objetos de PONTO (medidas e informações)

Os quatro tipos abaixo compartilham `ActiveSource`, `Quality`, `TimeStamp`, `Value`, `UserInfo1`/`UserInfo2` e aceitam como filhos `xoScadaSource`, `xoOperatorSource`, `xoSimulationSource` e `AlarmSource`.

### `ActiveSource` (enum, comum a xfAnalogInfo/xfDiscreteInfo/xfParameter/xfStringInfo)

| Valor | Constante | Fonte ativa |
|-------|-----------|-------------|
| `0` | `stActiveSource` | **Padrão** (a fonte que estiver ativa) |
| `1` | `stScada` | Fonte de tempo real (`xoScadaSource`) |
| `2` | `stOperator` | Entrada manual do operador (`xoOperatorSource`) |
| `3` | `stCCLink` | Simulação (`xoSimulationSource`) |

### xfAnalogInfo — medida analógica

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `ActiveSource` | Enum | Ver tabela acima |
| `AnalogType` | Texto | Sub-tipo livre da medida |
| `EnableHistorian` | Booleano | Indica ao EPM se historiar este objeto |
| `EU` | Texto | Unidade de engenharia |
| `EUPrefix` | Texto | Prefixo multiplicador da unidade (se houver) |
| `EURangeHigh` / `EURangeLow` | Variant | Faixa máx/mín da unidade de engenharia |
| `ExtraQualityInfo` | Número | Bits extras de qualidade fornecidos pelo PLC |
| `Format` | Texto | Formatação no padrão Elipse E3 |
| `Hidden` | Booleano | Oculta o objeto no Faceplate / Telas específicas |
| `HistorianDeadband` | Número | Banda morta (percentual ou absoluta) para historização |
| `InputRangeHigh` / `InputRangeLow` | Variant | Faixa válida para entrada de dados |
| `OperatingRangeHigh` / `OperatingRangeLow` | Variant | Faixa operacional para gráficos |
| `Quality` | Número | Qualidade no padrão OPC |
| `SimulationValue` | Variant | Valor-base para simulação |
| `TimeStamp` | Data/hora | Última estampa de tempo |
| `UserInfo1`, `UserInfo2` | Variant | Campos de uso livre |
| `Value` | Variant | Valor corrente, em unidades de engenharia |

> O evento **`CustomConfig`** do `xfAnalogInfo` cria automaticamente a Associação para o `xoScadaSource` filho (se existir) — `plantmodel_object_xfanaloginfo.html`. 🔴 **`AddObject` por script NÃO dispara esse `CustomConfig`**: o `xf*` fica sem vínculo com o `Scada` filho e sai com qualidade ruim ("???"/NULL). Ver "Vínculo xf* ← xoScadaSource por script" abaixo.

### xfDiscreteInfo — medida discreta / digital

Propriedades próprias além das comuns:

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `DiscreteType` | Texto | Sub-tipo livre |
| `EnableHistorian` | Booleano | Historiar no EPM |
| `Hidden` | Booleano | Oculta no Faceplate |
| `MultiState` | Booleano | Se `True`, representa **mais** que 0/1/2/3 → obrigatório usar `xoScadaSource` por estado |
| `RawMask` | Variant | Com `MultiState=True`, valor bruto que os `xoScadaSource` testam para achar a condição ativa |
| `StateColor` | Cor | Cor do estado atual |
| `StateText0..StateText3` | Texto | Texto p/ valor 0/1/2/3 (ou Falso/Verdadeiro) |
| `ValueCaption` | Texto | Texto correspondente ao valor atual |
| `Value`, `Quality`, `TimeStamp`, `ActiveSource`, `UserInfo1/2` | — | Comuns |

**Como usar (do manual):**
- Valor já Booleano ou 0/1 → associe direto em `Value`. Para textos por estado, preencha `StateText0`/`StateText1` (e `StateText2`/`StateText3` para 2 bits).
- Valor que precisa ser processado → use um `xoScadaSource` filho com `BitOperation` (0 sem operação / 1 extração de bit / 2 máscara).
- **Múltiplos estados:** ponha `MultiState=True` neste objeto **e** em cada `xoScadaSource` filho; o **primeiro** `xoScadaSource` avaliado como Verdadeiro vira o estado corrente (copia `Value` e `StateColor`).

### xfParameter — setpoint

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `AnalogType` | Texto | Sub-tipo do setpoint |
| `Interlocked` | Booleano | `True` = bloqueado para alteração |
| `NewValueRequest` | Variant | **Solicitação** de novo valor (dispara verificação de permissão + log) |
| `WriteTag` | Associação | `IOTag` de escrita |
| (+ `EU`, `EUPrefix`, `EURange*`, `InputRange*`, `OperatingRange*`, `Format`, `Hidden`, `EnableHistorian`, `HistorianDeadband`, `Quality`, `TimeStamp`, `ActiveSource`, `UserInfo1/2`, `Value`) | — | como em `xfAnalogInfo` |

**Três formas de operar um `xfParameter` (do manual):**
1. **Associação Bidirecional** em `Value` → objetos gráficos leem e escrevem direto.
2. **Associação Simples** em `Value` + `WriteTag` → escreve pelo `WriteTag`, retorno chega em `Value` (tratamento do comando personalizável na aplicação).
3. Igual ao item 2, **mas** o novo valor vai em **`NewValueRequest`** → executa verificações de permissão e envia o resultado da ação ao `xoLogger`.

### xfStringInfo — informação de texto

Só `ActiveSource`, `Hidden`, `Quality`, `TimeStamp`, `Value` (além das comuns). Para valores textuais sem faixa/unidade.

---

## Objetos de PASTA (organização)

| Objeto | Agrupa | Propriedades próprias |
|--------|--------|------------------------|
| `xfMeasuresFolder` | `xfAnalogInfo`, `xfParameter` | nenhuma (só comuns) |
| `xfSetPointsFolder` | `xfParameter` | nenhuma (só comuns) |
| `xfStatusFolder` | `xfDiscreteInfo` | `ActiveCount` (nº de filhos ativos), `CheckActiveCount` (Booleano — dispara a contagem), `TypeInfo` (sub-tipo) |
| `xfCommandFolder` | `xfCommand` | `CheckInterlock`, `Interlocked` (obtido dos `xfInterlockGroup` filhos; senão sempre `False`). Contexto **`CmdFolder`**. |

> 🔴 **A classe registrada é `xfSetPointsFolder` (SEM "P") — confirmado empírico no E3 7.0.547.** `AddObject("xfSetPointsFolder", …)` → OK (`TypeName` = `xfSetPointsFolder`); `AddObject("xfPSetPointsFolder", …)` → **erro 424 ("Objeto necessário")**. O manual é inconsistente (grafa "xfPSetPointsFolder" no cabeçalho 3.4 e "xfSetpointsfFolder" nas tabelas FlexControl), mas a classe real e a "Lista de Objetos" canônica usam `xfSetPointsFolder`. Sempre instancie com esse nome.

### xfPlantFolder — equipamento / estrutura

Objeto genérico que representa um equipamento ou agrupador. Pai de `xfCommandFolder`, `xfMeasuresFolder`, `xfParameter`, `xfStatusFolder`, `xfInterlockGroup` e de Pastas de Dados.

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `AlarmSeverity` | Número | Maior severidade de alarme entre os filhos — `0` sem alarme, `1` alta, `2` média, `3` baixa, `-2` **crítica** |
| `BaseFolder` | Associação | Pasta auxiliar (ex.: pasta de um Driver) para mapeamento automático de Tags |
| `BatchID` | Texto | Código da batelada em produção |
| `EnableAuthControl` | Número | `0` verifica todos os comandos, `1` permite todos, `2` bloqueia todos |
| `IgnoreInterlocks` | Booleano | Ignora intertravamentos de comando deste objeto (outras verificações ainda valem) |
| `LastCommandNameAndUnit` | Texto | `"CmdName.CmdUnit"` do último comando |
| `LastCommandResult` | Número | `0` OK / `1` Falha / `2` Não autorizado / `3` Intertravado |
| `LastCommandTime` | Data/hora | Data/hora do último comando |
| `TrainName` | Texto | Nome do conjunto de produção (*train*) |
| `TypeInfo` | Texto | Sub-tipo do objeto (ex.: "Bomba", "Motor") |

---

## Objetos de COMANDO

### xfCommand — estrutura de comando

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `CheckInterlock` | Booleano | Solicita atualização do estado de intertravamento |
| `CommandMode` | Número | `0` Padrão / `1` Modo / `2` Favorito / `3` Jog (ver abaixo) |
| `CommandType` | Texto | Sub-tipo livre do comando |
| `CurrentState` | Variant | Referência de valor atual |
| `Interlocked` | Booleano | Situação de intertravamento (a partir dos `xfInterlockGroup` filhos) |
| `TabOrder` | Número | Ordenação em janela |
| `UserInfo1`, `UserInfo2` | Variant | Uso livre |

`CommandMode` orienta o Faceplate / objeto de Tela:
- **1 (Modo):** botão de modo de operação (ex.: Manual/Automático).
- **2 (Favorito):** botão em destaque.
- **3 (Jog):** envia comando de **início** ao pressionar e de **fim** ao soltar.

> Contexto **`Cmd`** — chamável de qualquer filho para Associação direta via método `Context`.

### xfCommandUnit — ação de comando

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `CheckInterlock` | Booleano | Solicita atualização de `Interlocked` |
| `DirectBit` | Número | Bit a operar quando `UseDirectBitWrite=True` |
| `Exec` | Booleano | Executa o comando |
| `HasConfirmation` | Booleano | Abre janela de confirmação na aplicação |
| `HasESign` | Booleano | Exige assinatura eletrônica |
| `Interlocked` | Booleano | Situação de intertravamento (dos filhos) |
| `InterlockMode` | Enum | `0` cimDoNothing / `1` cimWarning / `2` cimBlockCommand (**padrão**) — o que fazer ao executar intertravado |
| `InterlockModeStatus` | Enum | Resultado da verificação (mesmos valores) |
| `LastCommandResult` | Número | `0` OK / `1` Falha / `2` Não autorizado / `3` Intertravado |
| `Order` | Número | Ordenação padrão para Tela |
| `UseDirectBitWrite` | Booleano | Escreve no bit `DirectBit` em vez do valor inteiro |
| `UserComment` | Texto | Comentário digitado na janela de Assinatura Eletrônica |
| `WriteTag` | Associação | `IOTag` de escrita |
| `WriteValue` | Variant | Valor a escrever em `WriteTag` |

**Comportamento:** se `UseDirectBitWrite=True`, `WriteValue` é enviado ao bit `DirectBit` do `WriteTag`; senão, `WriteValue` é atribuído direto ao `WriteTag`. Para **duas ações no mesmo bit** (ligar e desligar), crie **um `xfCommandUnit` por ação**.

---

## Objetos de INTERTRAVAMENTO

### xfInterlockGroup — grupo de intertravamento

Agrupa `xfInterlockUnit`. Bloqueia um `xfCommandUnit`, um `xfCommand` ou (em `xfPlantFolder`) **todos os comandos filhos**.

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `CheckInterlock` | Booleano | Solicita atualização de `Interlocked` |
| `Interlocked` | Booleano | Estado do intertravamento do grupo |
| `Quality` | Número | Qualidade OPC |
| `Value` | Booleano | = `Interlocked` |

> Contexto **`ILockGroup`** — chamável de qualquer filho via método `Context`.

### xfInterlockUnit — condição de bloqueio

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `ComparisonOperator` | Número | `0` `=` / `1` `<>` / `2` `<` / `3` `>` / `4` `<=` / `5` `>=` |
| `ComparisonValue` | Variant | Valor de comparação |
| `Interlocked` | Booleano | Resultado da comparação |
| `RTExpression` | Texto | Texto amigável explicando a comparação |
| `Value` | Variant | Valor a comparar |

> A lógica é: `Interlocked = (Value <ComparisonOperator> ComparisonValue)`. Vários `xfInterlockUnit` num grupo compõem a condição do `xfInterlockGroup`.

---

## Objetos de FONTE de dados (`xo*`)

Ficam como **filhos** de `xfAnalogInfo`/`xfDiscreteInfo`/`xfParameter`/`xfStringInfo`. A fonte ativa é escolhida por `ActiveSource` no objeto pai.

### xoScadaSource — fonte de tempo real

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `Tag` | Associação | `IOTag` de origem (ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)) |
| `BitOperation` | Número | `0` nenhuma / `1` extração de bit / `2` máscara |
| `Bit` | Número | Bit (0–31) usado quando `BitOperation=1`; padrão `0` |
| `Mask1` | Número | Máscara de comparação quando `BitOperation=2` |
| `MaskX` | Número | Máscara de AND lógico quando `BitOperation=2` |
| `MultiState` | Booleano | Habilita processamento de estados múltiplos |
| `StateColor` | Cor | Cor do estado atual |
| `TextValue` | Texto | Texto da condição em estados múltiplos |
| `Value`, `Quality`, `TimeStamp` | — | Correntes |

**Ao iniciar a execução OU no `CustomConfig` (Studio)**, cria-se a Associação entre `Tag` e `Value`/`Quality`/`TimeStamp`, conforme `BitOperation`:
- `0` → `Value = Tag.Value`
- `1` → `Value = GetBit(Tag.Value, Bit)`
- `2` → `Value = ((Tag.Value AND MaskX) = Mask1)`

Se o pai (`xfDiscreteInfo`) tem `MultiState=True`, o **primeiro** `xoScadaSource` filho com `MultiState=True` (e avaliado Verdadeiro) é a condição corrente.

> Esse vínculo é **Tag → `xoScadaSource`** só. O vínculo do **pai** (`xfAnalogInfo`/`xfDiscreteInfo`/`xfStringInfo`) com o `Scada` filho é outro — nasce no `CustomConfig` do pai, não no arranque (ver "Criação programática").

### xoOperatorSource — entrada manual do operador

Só `Value`, `Quality`, `TimeStamp`. Representa um valor digitado pelo operador (sobrepõe a fonte SCADA quando `ActiveSource=stOperator`).

### xoSimulationSource — fonte de simulação

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `Tag` | Associação | `IOTag` simulado |
| `Value`, `Quality`, `TimeStamp` | — | Correntes |

Valor calculado por um simulador interno/externo; pode coexistir com um `xoScadaSource`.

---

## xoLogger — registro central de eventos

Concentra as notificações dos demais objetos para **registro/auditoria**. Deve ser **único**, com nome **`LogSvc`** dentro de uma Pasta de Dados chamada **`Logger`** → caminho **`Logger.LogSvc`**.

> 🔴 **`dicProps` PRECISA ser drenado.** Criar o `xoLogger` não basta — é OBRIGATÓRIO um script de tempo que drene `dicProps` (`RemoveAll`) periodicamente, senão o dicionário (e a memória que ele ocupa) cresce indefinidamente. Ver "Padrão obrigatório" logo abaixo.

Propriedade única: **`dicProps`** (Variant) — um dicionário (**VBScript Dictionary**) onde cada item é um *array* (tamanho variável por tipo de objeto que gerou o evento):

| Origem | Tam. | Conteúdo do array |
|--------|:----:|-------------------|
| `xfCommandUnit` | 8 | `"xfCommandUnit"`, `PathName`, `E3GetActor`, `LastCommandResult`, nome do PC, `WriteValue`, `TimeStamp`, `UserComment` |
| `xfDiscreteInfo` | 7 | `"xfDiscreteInfo"`, `PathName`, `MultiState`, `Value`, `ValueCaption`, `Caption`, `TimeStamp` |
| `xfInterlockUnit` | 5 | `"xfInterlockUnit"`, `PathName`, `Value`, `RTExpression`, `TimeStamp` |
| `xfParameter` | 8 | `"xfParameter"`, `PathName`, `E3GetActor`, resultado (0/1/2/3), nome do PC, `TimeStamp`, `Value`, `NewValueRequest` |

**Padrão obrigatório:** um script de tempo (ex.: a cada 10 s) drena `dicProps` e registra cada evento (via `Application.TrackEvent` ou `AlarmServer.LogTrackingEvent`):

```vb
Set dic = dicProps
For i = 1 To dic.Count
    Entry = dic.Item(i)
    strEvent = ""
    For j = 0 To UBound(Entry)
        strEvent = strEvent & ";" & Entry(j)
    Next
    Call Application.TrackEvent("PlantModel:", strEvent)
Next
Call dic.RemoveAll()
dicProps = dic
```

> Ver [`elipse-alarms`](../elipse-alarms/SKILL.md) para `LogTrackingEvent` e [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) para scripts de tempo.

**Na prática o `xoLogger` é obrigatório, não opcional** (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026):
- Cada mudança de `Value` num `xfDiscreteInfo` grava em `Logger.LogSvc`. Sem ele, o servidor registra "O caminho de objeto 'Logger.LogSvc' é inválido" **a cada mudança** (220 erros em poucos minutos).
- `Logger.LogSvc` é caminho absoluto → `Logger` validado como **Servidor de Dados de topo**: `Application.CreateFile <prj>, "Panel.DataServer", "Logger"`, com o `xoLogger` "LogSvc" dentro (manual: "Pasta de Dados chamada Logger" — `plantmodel_object_xologger.html`).
- No arranque ainda saem alguns "Object required: '…dicProps'" (os `xfDiscreteInfo` partem antes do `LogSvc`); depois não se repetem.
- Drenagem validada num `TimerTag` (de fora do objeto, iterando `dic.Keys` — não o `dic.Item(i)` do exemplo do manual):

```vb
' criação: tmr.TriggerType = 1 : tmr.RepeatInterval = TimeValue("00:00:10") : tmr.Enabled = True
' evento OnPreset do TimerTag:
Set lg = Application.GetObject("Logger.LogSvc") : Set dic = lg.dicProps
For Each k In dic.Keys
    Entry = dic.Item(k) : strEvent = ""
    For j = 0 To UBound(Entry) : strEvent = strEvent & ";" & Entry(j) : Next
    Application.TrackEvent "PlantModel:", strEvent
Next
dic.RemoveAll : lg.dicProps = dic
```

---

## xfPMRef — referência a outro objeto (lib PMXRef)

Mantém um **ponteiro** para outro objeto, evitando repetir toda a definição (ex.: um equipamento que precisa exibir uma medida que "mora" em outro lugar).

| Propriedade | Tipo | Significado |
|-------------|------|-------------|
| `ItemObject` | Associação | Associação para um objeto qualquer |
| `ItemPath` | Texto **(R/O)** | Caminho do objeto referenciado — **preenchido automaticamente** após setar `ItemObject` |

> `ItemPath` é processado no evento **`OnStartRunning`** caso esteja vazio (`""`).

---

## Uso no Elipse FlexControl

Ao editar/salvar uma **Entidade** no FlexControl, a Pasta de Dados do PLC (propriedade `strProcessDataServer`) recebe o objeto em uma destas pastas:

| Pasta | Tipo | Contém |
|-------|------|--------|
| `ANA` | `xfAnalogInfo` (+ `AlarmSource`) | Medidas Analógicas |
| `PAR` | `xfParameter` | Parâmetros |
| `DIG` | `xfDiscreteInfo` (+ `xoScadaSource`/`AlarmSource`) | Medidas Digitais |
| `EQP` | `xfPlantFolder` | Equipamentos (subpastas abaixo) |
| `PID` | `xfPlantFolder` | PIDs (subpastas: `CMD`/`MEAS`/`PAR`/`ST`) |
| `TOT` | `xfPlantFolder` | Totalizadores e Medidas |

**Subpastas de um Equipamento (`EQP`):** `WRN` (Alertas), `ANA` (refs analógicas via `xfPMRef`), `CMD` (comandos), `PAR` (refs de parâmetros via `xfPMRef`), `FLT` (Defeitos), `FFLT` (Primeiro Defeito), `ILK` (Intertravamentos), `FILK` (Primeiro Intertravamento), `PERM` (Permissivos), `ST` (Estados), `HRM` (Horímetro + reset). As de tipo "status" são `xfStatusFolder` de `xfDiscreteInfo`; `ANA`/`PAR` são `xfMeasuresFolder`/`xfSetPointsFolder` de `xfPMRef`.

---

## Criação programática (VBS) — padrão recomendado

Instanciar via script (`AddObject` em `CustomConfig`) é preferível a CSV. Ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md) para o orquestrador e [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) para o cuidado com o nome do `DataServer` (`"Dados"` é convenção, não garantia).

### Esqueleto de um equipamento (Bomba) com medida, comando e intertravamento

```vb
' Corpo do evento CustomConfig (Case A inline: o editor ja fornece o Sub — NAO declare Sub/End Sub,
' ver creating-scripts-by-scripts). Exit Sub vale porque o codigo roda dentro do Sub do evento.
Dim ds, bomba, mf, ana, sca, cf, cmd, ligar, ig, iu, p

Set ds = Application.GetObject("Dados")          ' confira o nome real do seu DataServer
If ds Is Nothing Then MsgBox "DataServer nao encontrado" : Exit Sub

' Equipamento
Set bomba = ds.AddObject("xfPlantFolder", True, "Bomba01")
bomba.Caption  = "Bomba 01"
bomba.TypeInfo = "Bomba"
bomba.AuthorizedGroups = "OPERADORES"

' Medida analógica (pressão) com fonte SCADA
Set mf  = bomba.AddObject("xfMeasuresFolder", True, "Medidas")
Set ana = mf.AddObject("xfAnalogInfo", True, "Pressao")
ana.Caption = "Pressão de recalque"
ana.EU = "bar" : ana.EURangeLow = 0 : ana.EURangeHigh = 10
ana.EnableHistorian = True
Set sca = ana.AddObject("xoScadaSource", True, "Scada")
sca.Tag = "Dados.Driver.PressaoBomba01"   ' Tag = caminho STRING: atribuição direta (NÃO CreateLink — ver nota)
' 🔴 por script o CustomConfig NÃO roda: amarrar Scada<-IOTag e xf*<-Scada à mão (ver nota abaixo)
For Each p In Array("Value", "Quality", "TimeStamp")
    sca.Links.CreateLink p, "Dados.Driver.PressaoBomba01." & p, 0
    ana.Links.CreateLink p, ana.PathName & ".Scada." & p, 0
Next

' Comando Ligar/Desligar
Set cf  = bomba.AddObject("xfCommandFolder", True, "Comandos")
Set cmd = cf.AddObject("xfCommand", True, "LigaDesliga")
cmd.CommandMode = 1                               ' Modo (Manual/Auto, p.ex.)
' 🔴 Ligar E Desligar = DOIS xfCommandUnit distintos (não um só com DirectBit). Aqui só "Ligar".
Set ligar = cmd.AddObject("xfCommandUnit", True, "Ligar")
ligar.WriteValue = 1                              ' valor a escrever
ligar.HasConfirmation = True
ligar.WriteTag = "Dados.Driver.CmdLigaBomba01"  ' WriteTag = caminho STRING: atribuição direta

' Intertravamento: não ligar se pressão < 0.5
Set ig = ligar.AddObject("xfInterlockGroup", True, "Travas")
Set iu = ig.AddObject("xfInterlockUnit", True, "PressaoMinima")
iu.ComparisonOperator = 2                         ' < (menor que)
iu.ComparisonValue    = 0.5
iu.RTExpression       = "Pressão abaixo do mínimo (0,5 bar)"

MsgBox "Bomba01 criada."
```

> ⚠️ **`Tag`/`WriteTag` ≠ `Value` — mecanismos de associação DIFERENTES (confirmado empírico, E3 7.0.547):**
>
> | Propriedade | Como associar | O que NÃO funciona |
> |-------------|---------------|--------------------|
> | `xoScadaSource.Tag`, `xfCommandUnit.WriteTag`, `xfParameter.WriteTag` | **Atribuição direta de STRING** com o caminho do IOTag: `obj.Tag = "Dados.Driver.Tag1"` | `Links.CreateLink "Tag", …` → **erro 5**; `Set obj.Tag = Application.GetObject(…)` → **erro 438** |
> | `xfParameter.Value` e demais propriedades comuns | `Links.CreateLink "Value", ":Dados.Tag1.Value", 0` | atribuir string crua na propriedade |
> | `FaceplateTemplate` (Associação) | **Atribuição de STRING** com o caminho do template (ex.: `"hpXObjects.FaceplateTemplates.<tpl>"`); em runtime resolve p/ o objeto (`TypeName = hpXFaceplateTemplate`) | `Links.CreateLink "FaceplateTemplate", …` → **"Class not registered"** (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026) |

### Vínculo xf* ← xoScadaSource por script

O manual separa dois vínculos: o `xoScadaSource` cria **Tag → `Value`/`Quality`/`TimeStamp`** "ao iniciar a execução" **ou** no `CustomConfig` (`plantmodel_object_xoscadasource.html`); o `xfAnalogInfo` cria o vínculo **dele com o `Scada` filho** no `CustomConfig` (`plantmodel_object_xfanaloginfo.html`). `CustomConfig` = menu **Configurar** do Studio — `AddObject` não o dispara. Montado por script sem mais nada, `xfAnalogInfo`/`xfDiscreteInfo`/`xfStringInfo` ficaram com qualidade ruim ("???" nas barras, NULL nos textos) (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026).

- ✅ **Validado:** `CreateLink` manual de `Value`/`Quality`/`TimeStamp` nos dois níveis (`sca` ← IOTag e `xf*` ← `<xf>.Scada`) — o laço `For Each p` do esqueleto acima.
- 🟡 **Não testado em `xf*`:** `obj.RunEvent "CustomConfig"` dispara o `CustomConfig` da instância como o menu Configurar e persiste após `SaveAll` — **validado só no `hpXMLCatalog`** (XObject de pacote, por `/runscript`). Em `xfAnalogInfo` deve dar o mesmo, mas ninguém mediu; se usar, confira `Quality` depois. Não existem `obj.CustomConfig`, `obj.FireEvent`, `obj.RaiseEvent`, `Application.RunEvent` (mesma medição).

Ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) e [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md).

### Tokens de classe no `AddObject`

`"xfPlantFolder"` (curto) e `"PMBasic.xfPlantFolder"` (lib.classe) funcionam; `"plantmodel.xfPlantFolder"` (nome do **pacote**) → **erro 5**. Idem `PMBasic.xoScadaSource`, `PMBasic.xoLogger` etc. (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026).

### Alarme como filho de estado

`xfDiscreteInfo.AddObject("DigitalAlarmSource", …)` funciona, com `Source` no `Value` do próprio objeto. Com `IsAlarmArea = True` no `xfPlantFolder`, a área do alarme sai como o nome do equipamento (`Silo01`…) (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026; `IsAlarmArea` **não** consta no manual rev. 1.0.20). Classe de fonte → [`elipse-alarms`](../elipse-alarms/SKILL.md).

### Faceplate (lado PlantModel)

- `xfPlantFolder.StoreXML = True` — guarda o XML em `xmlData`, lido pela Tela `hpFaceplate` na abertura (CHM HP, `hp_object_screen_hpfaceplate_generate_xml_code_store_xml_code.html`; `StoreXML` não consta no manual PlantModel 1.0.20).
- `FaceplateTemplate` = **texto** (tabela acima). O XML do `hpXMLCatalog` tem de ser gerado **no Studio** (`cat.RunEvent "CustomConfig"` + `SaveAll`); gerado em runtime sai sem o atributo `F` → "No faceplate template found" (medido em E3 x64 7.0.633 + HP 2.5.164, 08/10/2026). Pipeline completo do lado HP → [`elipse-highperformance`](../elipse-highperformance/SKILL.md).
- Atributos observados no XML (`XMLTemplate=3`, mesma medição): nó do equipamento `R N P T D H W X C K` (+ `F` só quando gerado no Studio); analógico `C M`; discreto `MS IMS S0..S3 VC`. Pelo CHM HP (`hp_object_xml_generating_code.html`): `R` sequencial, `N` nome, `P` PathName, `T` tipo, `H` nº de filhos, `D` DocString, `W` = `-1` objeto do Power (parâmetro **descontinuado**), `X` reservado. Observado (mesma medição): com `W='-1'` a Faceplate lê o template de `D`. Bom p/ diagnosticar Faceplate vazia.
- `StateText0`/`StateText1` alimentam `ValueCaption` e a aba Status da Faceplate.

---

## Notas & armadilhas

- **Tudo nasce de um `DataServer`.** Os objetos PlantModel não vão soltos no projeto — instancie-os sob um `DataServer` (ou suas `DataFolder`s).
- **`xfSetPointsFolder` (SEM "P")** é a classe registrada — confirmado via `AddObject` no E3 7.0.547 (`xfPSetPointsFolder` → erro 424). O manual grafa de 3 formas distintas; use sempre `xfSetPointsFolder`.
- **Faceplate** = `FaceplateTemplate` (template da lib HighPerformance Template Extensions) + `xmlData` (descrição do conteúdo lida pelo Viewer). Para abrir a Tela, ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).
- **`xmlData` é cache de conteúdo** para o Viewer evitar idas ao servidor — não edite à mão sem entender o efeito nos Faceplates.
- **Permissão é hierárquica e restritiva** (`AuthorizedGroups` em PlantFolder→CommandFolder→Command). `EnableAuthControl` no PlantFolder pode forçar permitir/bloquear tudo.
- **Intertravamento** flui de baixo p/ cima: `xfInterlockUnit` → `xfInterlockGroup.Interlocked` → `xfCommand`/`xfCommandUnit`/`xfPlantFolder`. Sem `xfInterlockGroup`, `Interlocked` é sempre `False`. `IgnoreInterlocks` no PlantFolder anula os travamentos de comando.
- **Duas ações no mesmo bit** (ligar/desligar) → **dois** `xfCommandUnit`, não um só (cada um com seu `WriteValue`/`DirectBit`).
- **`MultiState`** exige `xoScadaSource` por estado, com `MultiState=True` no pai E nos filhos; o 1º filho Verdadeiro vence.
- **`EnableHistorian`/`HistorianDeadband`** controlam o que o **EPM/Historian** grava — ver [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md).
- **`xoLogger` precisa do script de drenagem** de `dicProps`; sem ele o dicionário cresce indefinidamente. **Sem o `xoLogger`**, cada mudança de `xfDiscreteInfo` gera erro de caminho inválido `Logger.LogSvc`.
- **Montado por script, `xf*` não se liga ao `Scada` filho** (o `CustomConfig` não roda) → `CreateLink` manual de `Value`/`Quality`/`TimeStamp`; `RunEvent "CustomConfig"` não testado em `xf*`.
- **`xfPMRef`** evita duplicar definições — referencie em vez de copiar. `ItemPath` é read-only (vem de `ItemObject`).
- **`AlarmSource`** (filho de medidas) é objeto **nativo** do Elipse, não da PlantModel — ver [`elipse-alarms`](../elipse-alarms/SKILL.md). A maior severidade aparece em `xfPlantFolder.AlarmSeverity` (`-2` crítica).
- **Especializar equipamento:** crie um `XFolder` próprio com as mesmas propriedades, ou use `xfPlantFolder` + `TypeInfo`.
