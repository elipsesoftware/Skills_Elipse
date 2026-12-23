---
name: elipse-tags-dataserver
description: >
  Elipse E3/Power DataServer + Tags (NÃO comunicação; IOTag em elipse-io-drivers).
  **Criar E CONFIGURAR tags por /runscript headless SÓ com CreateDomain (DOMAIN-LESS
  falha).** **"Dados" é CONVENÇÃO, não path fixo — pode haver VÁRIOS DataServers;
  valide GetObject.** Tags vivem LOCAIS em Screen/Viewer também. **DBServer/Hist/
  Historian = EcoFiles top-level (CreateFile), NÃO filhos da DataServer; AddObject dá
  E_FAIL.** 4 tipos: InternalTag (**Retentive design-time only — inicialize por
  OnStartRunning**), DemoTag, **CounterTag = CRONÔMETRO em SEGUNDOS, Value R/O, NÃO
  contador de eventos**, **TimerTag = AGENDADOR cron-like, sem Preset/Value**. **WriteEx
  ORDEM: Value, TimeStamp, Quality.** Quality/WriteEx só Internal/IOTag; Bit/Scaling só
  IOTag. Triggers: "DataServer", "DataFolder", "InternalTag", "DemoTag", "CounterTag",
  "TimerTag", "WriteEx", "Quality", "Retentive", "OnPreset", "criar tag",
  "headless tags", "CreateDomain", "Multiple DataServers", "EcoFile".
---

# Elipse E3 / Power — DataServer & Tags (data model)

The foundation of the Elipse data model: the **DataServer** is the root container for **non-communication tags** (InternalTag/DemoTag/CounterTag/TimerTag). These are the tags you create to hold internal state, simulated values, counters, and timers — distinct from `IOTag` (which lives under a driver, covered by [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)).

> ✅ **Criar E CONFIGURAR tags por `/runscript` headless FUNCIONA — desde que COM `CreateDomain`/`OpenDomain`** (refuta claim antiga "folha não-configurável headless"; validado empírico 2026-06-26, Water 550). O engano era o **discriminador**: `VarType(tag)` devolve o tipo da propriedade **DEFAULT (`Value`)**, NÃO 9 — `DemoTag`→5, `InternalTag`→0/2, `IOTag`→1, `DrawString`→8 — então o retorno do `AddObject`/`For Each`/`.Item` parecia "não-objeto" mas NÃO era. **Padrão CERTO:** `ds.AddObject "DemoTag",True,"T1"` → **`Set t = ds.Item("T1")`** (ou `GetObject("Dados.T1")` com Domínio carregado) → **gate `IsObject(t)`** (NUNCA `VarType=9`) → `t.Type=1`/`t.Maximum=100`/`t.Retentive=True` → `Err=0`, lê de volta e **PERSISTE** após `SaveAll`+reabrir (provado: DemoTag Type/Max/Min; InternalTag Value/Retentive). 🔴 **DOMAIN-LESS é que NÃO serve** (o próprio `CreateFile`/`GetObject` falha pelo "último Domínio ativo") → use `CreateDomain` (caminho-feliz). Tag-heavy também segue OK por CSV. Cross: [`elipse-project-installer`](../elipse-project-installer/SKILL.md) (Path D).

> **Companion skills:**
> - [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) — communication tags: IOTag, IOBlock, IOBlockElement, OPCTag, UATag (with scaling, Bit00..Bit31, etc.)
> - [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md) — historizing these tags via Hist/Historian
> - [`elipse-dbserver`](../elipse-dbserver/SKILL.md) — database connection used by Hist
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — orchestration pattern for creating tags via VBS
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts on tag events (OnPreset, OnStartRunning)

---

## Structure

```
DataServer (root)                  ObjectType: "DataServer" — PODE haver VÁRIOS por aplicação (Dados, Dados1, Dados2, …); o wizard cria 1 chamado "Dados" (ver ⚠ abaixo)
  ├── DataFolder                   ObjectType: "DataFolder" — organizational nesting
  │   └── (more folders + tags)
  ├── InternalTag                  Storage tag, no comm, optional Retentive (Value/Quality/TimeStamp/WriteEx)
  ├── DemoTag                      Simulated waveform (Type 0-6) + Reset()
  ├── CounterTag                   Time counter (segundos) — Preset/CounterType/Increment + OnPreset
  └── TimerTag                     Scheduler — TriggerType (Single/Continuous/Daily/Monthly) + OnPreset
```

> The DataServer itself has no specific properties/methods — it's just a container. The action is in the tags.

> 🟢 **Tags não vivem só na DataServer.** Os mesmos tipos (`InternalTag`/`DemoTag`/`CounterTag`/`TimerTag`) também podem ser **filhos locais de uma `Screen`** (confirmado empiricamente 2026-06-24: `Screen.AddObject("DemoTag", True, "x")` = Err=0, criado como filho da Tela) e — segundo a tabela oficial — de `Viewer`/`ViewerFolder`. Diferença = **escopo**: tag na DataServer é do **servidor** (compartilhada por todos os clientes); tag dentro de uma Screen/Viewer é **local** àquele contexto de visualização. Use tags locais para estado de tela; tags de servidor para dados de processo.

> 🔴 **Fronteira da DataServer — o que É e o que NÃO é filho dela.** A DataServer aceita como filhos: **tags** (InternalTag/DemoTag/CounterTag/TimerTag/IOTag), **DataFolders** e objetos de **consulta/filtro** (`E3Query`/`AppXQuery`/`AlarmFilter` — ver [`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md)). **NÃO** são filhos da DataServer — são **EcoFiles top-level** (irmãos no projeto, criados via `Application.CreateFile` em design-time): `DBServer` (`DB.DBServer`), `Hist` (`DB.Hist`), `Historian` (`DB.Historian`), `AlarmConfig` (`DB.AlarmConfig`), `AlarmServer` (`DB.AlarmServer`), `Formula` (`DB.Formula`).
>
> Tentar criar um desses via `AddObject` num DataServer **FALHA**: `Application.GetObject("Dados").AddObject("DBServer", True, "Banco")` → **`-2147467259` (E_FAIL)** *"Não é permitido adicionar um objeto do tipo 'DBServer' como filho de 'Dados'"* (confirmado empiricamente). Para esses, use `Application.CreateFile "MeuPrj", "DB.DBServer", "Banco"` (ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md)).

> 🔴 **`"Dados"` é nome-CONVENÇÃO, NÃO um caminho garantido (leia antes de copiar exemplos):** `Application.GetObject("Dados")` aparece em todos os exemplos abaixo porque **"Dados" é o nome que o assistente "Aplicação Padrão" dá ao 1º DataServer**. Mas uma aplicação **pode ter VÁRIOS DataServers** (`Dados`, `Dados1`, `Dados2`, …, ou nomes livres), e um projeto criado de outra forma pode ter o DataServer com **outro nome** — ou nenhum. **NUNCA** trate `"Dados"` como path fixo; é um **placeholder**. Padrões seguros:
> - **Em instalador (você cria o projeto):** crie o DataServer com nome conhecido e use esse nome. Idempotente:
> ```vb
> Dim ds : Set ds = Application.GetObject("Dados")
> If ds Is Nothing Then
>     Application.CreateFile "MeuPrj", "Panel.DataServer", "Dados"   ' classe oficial
>     Set ds = Application.GetObject("Dados")
> End If
> ```
> - **Antes de qualquer `.AddObject`/`.GetObject` num DataServer existente:** valide `Is Nothing` e pare cedo (robustez básica — não pule):
> ```vb
> Dim ds : Set ds = Application.GetObject("Dados")
> If ds Is Nothing Then MsgBox "DataServer 'Dados' nao encontrado — confira o nome real do projeto." : Exit Sub
> Set t = ds.AddObject("InternalTag", True, "Nivel")
> ```
> Nos exemplos a seguir, troque `"Dados"` pelo nome real do DataServer do seu projeto.

---

## `Value` / `TimeStamp` / `Quality` — o que cada tag realmente expõe

> ⚠️ **Atenção:** o "trio universal" é um **mito**. Só `Value` e `TimeStamp` são comuns. **`Quality` e `WriteEx` existem APENAS em `InternalTag`** (e em IOTag — outra skill). `DemoTag`, `CounterTag` e `TimerTag` **não expõem** Quality nem WriteEx nas suas interfaces.

| Membro | InternalTag | DemoTag | CounterTag | TimerTag |
|--------|:-----------:|:-------:|:----------:|:--------:|
| `Value` | ✅ R/W | ✅ R/O (calculado) | ✅ **R/O** (LONG, segundos) | ❌ (não há) |
| `TimeStamp` | ✅ R/W | ✅ R/O | — | — |
| `Quality` | ✅ R/W | ❌ | ❌ | ❌ |
| `WriteEx` | ✅ | ❌ | ❌ | ❌ |

```vb
Set tag = Application.GetObject("Dados.MeuInternalTag")   ' InternalTag

' Read:
v   = tag.Value
q   = tag.Quality       ' 0..255 (OPC byte) — só InternalTag/IOTag
ts  = tag.TimeStamp     ' VBS Date

' Write atômico (Value+TimeStamp+Quality) — só InternalTag/IOTag:
tag.WriteEx 42.5, Now, 192   ' Value=42.5, TimeStamp=Now, Quality=Good (0xC0)

' Ou individual:
tag.Value = 42.5
```

### `Quality` byte (OPC standard)

| Value | Hex | Constant | Meaning |
|-------|-----|----------|---------|
| `192` | `0xC0` | Good | Default — value is reliable |
| `64` | `0x40` | Uncertain | Stale/last-known-good — use with caution |
| `0` | `0x00` | Bad | Bad value — communication failure, sensor fault |

You can compose more granular OPC quality codes (Bad+Comm Failure = 0x0C, etc.) — see OPC DA spec for full table.

### `WriteEx(Value, [TimeStamp], [Quality])` — preferred over direct `Value =`

> **Retorna `Boolean Success`** (confirmado via typelib): `True` se a escrita teve sucesso, `False` caso contrário. Útil pra checar se o write foi aceito (ex.: tag read-only / bloqueado). Quality default = `192` (Good) se omitido.
>
> 🔴 **ORDEM (não troque): `Value, Timestamp, Quality`** — `Timestamp` é o **2º** argumento e `Quality` o **3º** (validado na typelib). O erro clássico é inverter p/ `Value, Quality, Timestamp`, gravando o carimbo no campo de qualidade sem erro aparente. `Quality`: **`192`**=Good, `0`=Bad (DWORD inteiro). Os tags de I/O (`IOTag`) têm ainda `WriteStatus`+`eWriteSyncMode` depois — ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) (a assinatura **difere** em `OPCTag`/`UaTag`).

```vb
' Atomic — Value + TimeStamp + Quality num só call:
tag.WriteEx 75, Now, 192

' Marca como Bad sem mudar Value (sinaliza erro):
tag.WriteEx tag.Value, Now, 0

' Checar o retorno Boolean:
If Not tag.WriteEx(75, Now, 192) Then MsgBox "Falha ao escrever no tag"
```

---

## InternalTag — in-memory storage

The workhorse tag for internal state, setpoints, status flags. Read/write, optionally `Retentive` (persists across server restart).

| Property | Default | Meaning |
|----------|---------|---------|
| `Value` | empty | Current value (read/write, **Variant — qualquer tipo**: número, string, data). ⚠️ Tem também um **overload `propputref`** (via typelib): pode guardar uma **referência a objeto / IDispatch**, não só escalares — use `Set tag.Value = objeto` para armazenar a referência (vs `tag.Value = escalar` para valor por cópia). |
| `Quality` | 192 (Good) | OPC quality (read/write via `WriteEx`) |
| `TimeStamp` | last write | Last update time |
| `Retentive` | **False** | If True, value persisted to disk; restored on server restart / hot-standby takeover |
| `EU` | `""` | Engineering unit label (`"°C"`, `"bar"`). ⚠️ `EU` é propriedade de **scaling (origem `IOTag`)** — **não consta na interface `IInternalTag`**; em InternalTag pode não estar disponível. Confirmar empiricamente antes de depender de `internalTag.EU`. |
| `DocString` | `""` | Description (propriedade genérica de qualquer objeto) |

### Examples

> 🔴 **`tag.Value = 50` em design-time pode NÃO sobreviver ao F9 (reinicia p/ Empty silenciosamente) — semeie valor inicial confiável via `OnStartRunning`. Ver callout detalhado abaixo do exemplo.**

```vb
' Criar via script (Studio context — CustomConfig):
Set ds = Application.GetObject("Dados")
Set tag = ds.AddObject("InternalTag", True, "Setpoint1")
tag.Value = 50            ' ⚠️ valor de design-time pode NÃO persistir no runtime (F9) — ver callout abaixo
tag.Retentive = True       ' persist across restarts
tag.EU = "%"
tag.DocString = "Setpoint da bomba 1"
```

```vb
' Atribuir valor de setpoint via botão:
Sub BtnSet75_Click()
    Application.GetObject("Dados.Setpoint1").WriteEx 75, Now, 192
End Sub
```

> **`Retentive` é read-only em runtime** — só pode ser ajustado em design-time / via `AddObject`. Não tente mudar no runtime.

> 🔴 **Gotcha (empírico) — `Value` setado em design-time pode NÃO sobreviver ao F9 (runtime).** Setar `tag.Value = 5` num script de design-time (CustomConfig/`AddObject`) configura o objeto, mas ao subir o runtime a `InternalTag` pode reinicializar e o valor **não** persistir como inicial (visto: a leitura em runtime voltou `Empty`, e `mPi * Empty * Empty = 0`). **Para um valor inicial CONFIÁVEL em runtime, semeie via `OnStartRunning`:**
>
> ```vb
> Dim evt : Set evt = tag.ObjectEvents.Item("OnStartRunning")
> evt.RemoveAll
> Set evt = tag.ObjectEvents.Item("OnStartRunning")   ' RE-OBTER: RemoveAll invalida o handle em design-time (corrigido no 7.0.549 — mantenha como default cross-version p/ builds < 549)
> evt.AddScript "Value = 5"      ' roda toda vez que a tag inicia no runtime
> ```
>
> Alternativa: `Retentive = True` (persiste o último valor entre restarts), mas o `OnStartRunning` é o mais **determinístico** para um valor inicial fixo. Ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) (AddScript) e [`elipse-project-installer`](../elipse-project-installer/SKILL.md) (setup completo).

---

## DemoTag — waveform simulator

Gera valores sintéticos pra testar a aplicação sem hardware. Útil pra desenvolvimento, demos, gravação de cenários.

| Property | Default | Meaning |
|----------|---------|---------|
| `Type` | `1` (Sine) | Forma da onda — ver enum abaixo |
| `Enabled` | True | Liga/desliga geração |
| `Period` | `10000` ms | Período da onda (ciclo completo) |
| `Scan` | `1000` ms | Intervalo de atualização (granularidade) |
| `Minimum` | 0 | Amplitude mínima |
| `Maximum` | 100 | Amplitude máxima |
| `Value` | — | **Read-only** — calculado |
| `TimeStamp` | — | Read-only |

**Método:** `Reset()` — reinicia a geração da onda (confirmado via typelib). **DemoTag NÃO tem `Quality` nem `WriteEx`.**

### `DemoTag.Type` enum

| Value | Tipo | Comportamento |
|-------|------|---------------|
| `0` | `Random` | Aleatório entre Min e Max |
| `1` | `Sine` | Senoide (**default**) |
| `2` | `Square` | Onda quadrada |
| `3` | `CurrentTime` | Hora atual (Value vira `Date`, não `Double`!) |
| `4` | `RampUp` | Rampa crescente (Min → Max → Min → ...) |
| `5` | `RampDown` | Rampa decrescente |
| `6` | `RampUpDown` | Rampa bidirecional (sobe e desce simétrico) |

### Exemplos

```vb
' DemoTag senoidal 0..100 com período 30s:
Set tag = ds.AddObject("DemoTag", True, "Temperatura")
tag.Type    = 1            ' Sine
tag.Period  = 30000        ' 30s ciclo completo
tag.Scan    = 200          ' atualiza a cada 200ms (suave)
tag.Minimum = 20
tag.Maximum = 80
tag.EU      = "°C"
```

```vb
' Relógio (CurrentTime — Value vira Date!):
Set tag = ds.AddObject("DemoTag", True, "Relogio")
tag.Type = 3       ' CurrentTime
' tag.Value retorna Date object — use E3Format(tag.Value, "HH:mm:ss") pra mostrar
```

> ⚠️ **Type=3 (CurrentTime) muda o tipo do `Value`** de Double pra Date. Pega de surpresa quem espera número.

---

## CounterTag — contador de TEMPO (cronômetro em segundos)

> ⚠️ **Atenção (ICounterTag):** NÃO é contador de eventos discretos. É um **cronômetro** que conta **segundos** enquanto `Enabled=True`, e dispara `OnPreset` ao atingir `Preset`. **`Value` é READ-ONLY** (LONG, segundos) — você NÃO pode fazer `Value = Value + 1`.

| Property | Tipo | Meaning |
|----------|------|---------|
| `Enabled` | Bool | Liga/desliga a contagem |
| `Value` | LONG **R/O** | Valor atual do contador, **em segundos** |
| `Preset` | LONG | Valor-alvo (segundos) que dispara `OnPreset` |
| `CounterType` | enum | `Preset`=0 (para no preset) / `Infinite`=1 (conta indefinidamente) |
| `AutoRestart` | Bool | Se True, reinicia ao atingir o Preset |
| `ResetCounterWhenEnabled` | Bool | Se True, zera o contador toda vez que é habilitado |
| `Increment` | LONG | Refresh time da propriedade `Value`, em segundos |
> 🔴 **Defaults de um `CounterTag` NOVO** (criado por `AddObject`, medido 2026-10-20, Power 7.0.647): `Enabled=True`, `CounterType=0` (Preset), **`Preset=10`**, `Increment=1`, **`AutoRestart=True`**, `ResetCounterWhenEnabled=True`. Ou seja: sem configurar nada ele já conta, mas o **`Value` GIRA de 0 a 10 e volta a zero**. Consequência que falha MUDA: um `UserEvent`/link sobre `Value >= N` com **N maior que o `Preset`** nunca dispara (ex.: com `Value >= 12` não dispara; com `>= 8` funciona). Para disparar algo após X segundos, configure `Preset = X` e use o evento **`OnPreset`**, ou `CounterType = 1` (Infinite).

### `CounterTypeFlags` enum (confirmado via typelib)

| Value | Constant | Comportamento |
|-------|----------|---------------|
| `0` | `Preset` | Conta até o Preset e dispara OnPreset |
| `1` | `Infinite` | Conta indefinidamente |

### Eventos

| Evento | Quando |
|--------|--------|
| `OnPreset()` | `Value` atinge `Preset` |
| `OnStartRunning()`, `OnStopRunning()` | Comuns a todos os objetos |

### Exemplo — horímetro com alarme a cada 1h

```vb
Set tag = ds.AddObject("CounterTag", True, "HorimetroBomba")
tag.Preset      = 3600       ' 3600 segundos = 1 hora
tag.CounterType = 0          ' Preset (para/dispara no alvo)
tag.AutoRestart = True       ' reinicia a contagem
tag.Enabled     = True
```

```vb
Sub HorimetroBomba_OnPreset()
    MsgBox "Bomba completou mais 1 hora de operação!"
End Sub
```

> Para **contar eventos discretos** (peças, pulsos), use um **InternalTag** + script (`tag.Value = tag.Value + 1`) — CounterTag NÃO serve para isso (Value é R/O e conta tempo).

---

## TimerTag — AGENDADOR (dispara OnPreset por horário/intervalo)

> ⚠️ **Atenção (ITimerTag):** NÃO é countdown de segundos. É um **agendador** (estilo cron) que dispara `OnPreset` conforme `TriggerType`. **NÃO tem `Preset` nem `Value`.**

| Property | Tipo | Meaning |
|----------|------|---------|
| `Enabled` | Bool | Liga/desliga o agendador |
| `TriggerType` | enum | Modo de disparo — ver enum abaixo |
| `StartTime` | DATE | Horário de início |
| `RepeatInterval` | DATE | Intervalo de repetição (h:min:s) — só quando `ttContinuous` |
| `NextExecTime` | DATE **R/O** | Próximo horário de execução (calculado) |

### `TriggerTypeFlags` enum (confirmado via typelib)

| Value | Constant | Disparo |
|-------|----------|---------|
| `0` | `ttSingle` | Uma única vez em `StartTime` |
| `1` | `ttContinuous` | Repetidamente a cada `RepeatInterval` |
| `2` | `ttDaily` | Diariamente no horário de `StartTime` |
| `3` | `ttMonthly` | Mensalmente |

### Eventos

| Evento | Quando |
|--------|--------|
| `OnPreset()` | A cada disparo do agendamento |

### Exemplo — relatório diário às 06:00

```vb
Set tag = ds.AddObject("TimerTag", True, "AgendaRelatorioDiario")
tag.TriggerType = 2                         ' ttDaily
tag.StartTime   = TimeValue("06:00:00")     ' horário do disparo
tag.Enabled     = True
```

```vb
Sub AgendaRelatorioDiario_OnPreset()
    ' dispara todo dia às 06:00 — ex: exportar relatório
    Application.GetObject("Dados.FlagGerarRelatorio").Value = True
End Sub
```

### Exemplo — pulso periódico a cada 5s

```vb
Set tag = ds.AddObject("TimerTag", True, "PulsoPeriodico")
tag.TriggerType    = 1                       ' ttContinuous
tag.RepeatInterval = TimeValue("00:00:05")   ' a cada 5 segundos
tag.Enabled        = True
```

> **Watchdog de comunicação?** Como TimerTag não é countdown, use **CounterTag** (`Preset=30`, `AutoRestart`) ou um InternalTag incrementado por script.

---

## DataFolder — organização hierárquica

Container para agrupar tags logicamente. Sem propriedades específicas (só `Name`, `DocString`).

```vb
' Estruturar Dados/Motor1/{Velocidade, Status, Temperatura}:
Set folder = Application.GetObject("Dados").AddObject("DataFolder", True, "Motor1")
folder.AddObject "InternalTag", True, "Velocidade"
folder.AddObject "InternalTag", True, "Status"
folder.AddObject "InternalTag", True, "Temperatura"

' Acesso depois:
v = Application.GetObject("Dados.Motor1.Velocidade").Value
```

DataFolders podem ser aninhados arbitrariamente:
```
Dados/
├── Motor1/
│   ├── Velocidade
│   └── Eletricos/
│       ├── Tensao
│       └── Corrente
└── Motor2/...
```

---

## Bit access (Bit00..Bit31)

> ⚠️ **NÃO disponível em InternalTag/DemoTag/CounterTag/TimerTag.** Apenas em `IOTag`/`IOBlock`/`IOBlockElement`/`OPCTag`/`UATag` — ver skill [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md).

Se você precisa de acesso a bits individuais num valor inteiro, há 3 opções:

1. **Usar IOTag** (vem do driver — bits diretos do PLC)
2. **Compor bits em script** com operadores bit-a-bit do VBScript:
   ```vb
   v = Application.GetObject("Dados.MeuTagInt").Value
   bit0 = v And 1
   bit3 = (v And 8) \ 8
   ```
3. **Múltiplos InternalTag** — um por bit (mais fácil de mapear pra UI)

---

## Common tag events

Todos os tags (na verdade, todos os objetos) herdam:

| Event | Quando |
|-------|--------|
| `OnStartRunning()` | Servidor inicia / objeto entra em execução |
| `OnStopRunning()` | Servidor para / objeto sai de execução |

Específicos por tipo:

| Tag | Event | Quando |
|-----|-------|--------|
| `CounterTag` | `OnPreset()` | `Value` (segundos) atinge `Preset` |
| `TimerTag` | `OnPreset()` | A cada disparo do agendamento (`TriggerType`) |
| `IOTag` | `OnRead()` | Cada leitura do driver (covered by `elipse-io-drivers`) |

> Tags **não têm** `OnValueChange` no Elipse Power. Para reagir a mudanças de valor, use **Links** + scripts no objeto que recebe o link, ou crie um trigger em outro lugar (ex: Formula).

> 🔵 **Evento que reescreve o próprio valor (escrita reentrante) — corrigido no 7.0.636.** Quando um
> Evento de Usuário disparado pela mudança de `Tag.Value` escreve de novo no mesmo tag, **todos os links** para
> essa propriedade recebem **todos os valores, na ordem em que foram escritos** — inclusive links que chegam ao
> tag por caminhos diferentes (`Dados.Tag` e `Dados.Tag.Value`). A escrita feita dentro do script continua
> síncrona: quando ela retorna, o valor novo já foi entregue a todos. **Antes do 7.0.636**, parte dos links
> ficava com o valor intermediário até a próxima mudança (um Display mostrava o valor velho e outro o novo), e
> um alarme ou evento que testa o valor intermediário podia não vê-lo. Contorno em build antigo: referenciar a
> propriedade sempre pelo mesmo caminho, ou não reescrever dentro do evento o valor que o disparou.

---

## Programmatic creation patterns

### Bulk-create tags via VBS (preferred over CSV)

```vb
Sub XSetup_CustomConfig()
    Dim ds, i, names
    Set ds = Application.GetObject("Dados")

    ' Cria 10 tags numerados:
    For i = 1 To 10
        Set tag = ds.AddObject("InternalTag", True, "Setpoint" & i)
        tag.Value     = 0
        tag.EU        = "°C"
        tag.Retentive = True
        tag.DocString = "Setpoint do reator " & i
    Next

    MsgBox "10 InternalTags criados em Dados"
End Sub
```

### Mix de DemoTags por tipo

```vb
Sub CriaSimuladores()
    Dim ds, defs, i, t
    Set ds = Application.GetObject("Dados")

    ' Array de [nome, type, period, min, max]:
    defs = Array( _
        Array("TempReator",  1, 30000, 60, 90),   _
        Array("PressaoLinha", 0, 200,    0, 10),   _
        Array("ContagemDig",  2, 5000,   0, 1),    _
        Array("Hora",         3, 0,      0, 0))

    For i = 0 To UBound(defs)
        Set t = ds.AddObject("DemoTag", True, defs(i)(0))
        t.Type    = defs(i)(1)
        t.Period  = defs(i)(2)
        t.Minimum = defs(i)(3)
        t.Maximum = defs(i)(4)
        t.Scan    = 200
    Next
End Sub
```

### Estrutura hierárquica para um equipamento

```vb
Sub CriaPastaMotor(nomeMotor)
    Dim ds, folder
    Set ds = Application.GetObject("Dados")
    
    ' Cria a pasta:
    Set folder = ds.AddObject("DataFolder", True, nomeMotor)
    
    ' Tags dentro da pasta:
    folder.AddObject "InternalTag", True, "Comando"        ' liga/desliga
    folder.AddObject "InternalTag", True, "Status"         ' feedback
    folder.AddObject "InternalTag", True, "Velocidade"     ' setpoint
    folder.AddObject "DemoTag",     True, "VelocidadeReal" ' simulado
    folder.AddObject "CounterTag",  True, "HorasOperacao"
End Sub

' Uso:
CriaPastaMotor "Motor1"
CriaPastaMotor "Motor2"
CriaPastaMotor "Motor3"
```

---

## Linking patterns — como amarrar tag a outro objeto

Tag-to-tag link:
```vb
' DisplayNivel (DrawString) recebe Value de Dados.Nivel:
Screen.Item("DisplayNivel").Links.CreateLink _
    "Value", ":Dados.Nivel.Value", 0      ' BindType 0=Simple
```

Bidirectional (setpoint que o operador pode editar):
```vb
Screen.Item("SetTexto").Links.CreateLink _
    "Value", ":Dados.Setpoint.Value", 1    ' BindType 1=Bidirectional
```

> Para detalhes de Links e BindType, ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) e [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md).

---

## Common patterns

### Toggle (botão liga/desliga)

```vb
Sub BtnLigarMotor_Click()
    Set tag = Application.GetObject("Dados.Motor1.Comando")
    tag.Value = Not tag.Value      ' inverte
End Sub
```

### Setpoint com limites

```vb
Sub TextoSetpoint_Validate(Cancel, NewValue)
    If NewValue < 0 Or NewValue > 100 Then
        MsgBox "Setpoint deve estar entre 0 e 100"
        Cancel = True
    End If
End Sub
```

### Marcar tag como Bad quando comunicação falha

```vb
Sub Driver_OnCommErrorEx(ErrorInfo)
    Set tag = Application.GetObject("Dados.Motor1.VelocidadeReal")
    tag.WriteEx tag.Value, Now, 0       ' marca Quality=Bad
End Sub
```

### Contagem com reset por botão

```vb
Sub BtnZerarContador_Click()
    Application.GetObject("Dados.PecasProduzidas").Value = 0
End Sub
```

---

## Notes & gotchas

- **`DataServer` não tem propriedades específicas** — todo o comportamento vem dos tags filhos.
- **`Retentive` só em `InternalTag`** — DemoTag/CounterTag/TimerTag não persistem entre restarts. Se você precisa contar peças persistentemente, use InternalTag + script em vez de CounterTag.
- **`DemoTag.Value` só é gravável com `Enabled = False`** ( — não é read-only absoluto): com `Enabled = True` (gerando a onda) o `Value` é gerado automaticamente; desligando `Enabled` você pode atribuir `Value` manualmente.
- **`DemoTag.Type=3 (CurrentTime)`** muda o tipo de `Value` de Double pra Date. Use `E3Format(Value, "HH:mm:ss")` pra exibir.
- **Não existe `OnValueChange`** em tags do DataServer — use Links + scripts no objeto que consome o valor.
- **`Quality=192` é Good padrão** — sempre passe explicitamente em `WriteEx` se importa controle de qualidade.
- **`Bit00..Bit31` é só de IOTag/IOBlock** — não use em InternalTag.
- **`Scaling` (EnableScaling/DeviceLow/EULow)** é só de IOTag — InternalTag/DemoTag não escalam.
- **Tags são case-sensitive** no path: `"Dados.Nivel1"` ≠ `"Dados.nivel1"`. Sempre confirme nome exato.
- **Tags em `Screen.ViewerFolder`** vs `Dados` — tags podem morar dentro de Telas também (objeto local), com mesmo path syntax `Tela1.MeuTag`.

