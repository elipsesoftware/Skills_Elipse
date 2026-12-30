---
name: elipse-alarms
description: >
  Elipse E3/Power Alarms runtime API. Hierarchy AlarmConfig (so container), Area, AlarmSource (5
  condition families, 1 runtime class TypeName AlarmSource). **Criar fontes POR SCRIPT
  (AddObject):** o ClassName e o alias *AlarmSource (Analog/DeadBand/Digital/Discrete/ROC +
  AlarmSource); os rotulos de familia (AnalogLevelAlarm/DigitalAlarm) FALHAM. **Free-insert:** a
  fonte pode ser filha DIRETA de qualquer objeto de servidor. **E3Alarm por script**
  (tela.AddObject "E3Alarm", AlarmServer como STRING). **Colunas: FieldId 1-49 (enum EFieldID;
  21=DataHora Entrada, 25=Valor formatado, 43=AlarmState); `MoveAlarmField posicao, novaPosicao`
  (NAO FieldId); script nao acrescenta coluna.** AckArea faz prefix match. Triggers:
  AlarmServer, E3Alarm, colunas E3Alarm, FieldId, MoveAlarmField, AddObject, *AlarmSource,
  AnalogAlarmSource, AckAllAlarms, AckArea, Shelve, RemoveFromService, AlarmFilter,
  LogTrackingEvent, Severity.
---

# Elipse E3 / Power — Alarms runtime API

The complete runtime model for alarms: configuration tree, server, programmatic filter, and visual display.

> **Companion skills:**
> - [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) — `ActorID` parameter accepts the logged-in user from `Application.User` / `E3GetActor`. "Reconhecer Alarmes" permission still configured only via Studio UI.
> - [`elipse-e3query`](../elipse-e3query/SKILL.md) — query the historical alarms table (default name `"Alarms"`).
> - [`elipse-e3browser`](../elipse-e3browser/SKILL.md) — display historic alarms in a grid.
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — scripts that call `Ack*`, `Shelve*`, `LogTrackingEvent`.
> - [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md) — color encoding for `ColorActiveAlarm`, `ColorAckedAlarm`, etc.

---

## Object hierarchy

```
AlarmConfig                              container (only generic props/methods)
  └── Area (alarm area, can be nested)
        ├── Folder (optional grouping)
        └── AlarmSource                  ONE runtime class (TypeName "AlarmSource")
              create via AddObject ClassName alias — picks the condition family:
              ├── "AnalogAlarmSource"    Hi/HiHi/Lo/LoLo + LevelDeadBand
              ├── "DeadBandAlarmSource"  DeadBandSetpoint + DeadBandLimit (variation)
              ├── "DigitalAlarmSource"   single 0/1 condition
              ├── "DiscreteAlarmSource"  collection of named SubConditions
              └── "ROCAlarmSource"       rate-of-change per second

AlarmServer                              storage + global counters (separate object)
AlarmFilter                              programmatic alarm filter (no UI)
E3Alarm                                  ActiveX visual display in a Screen
```

> **AlarmConfig is just a container** — its members live at the generic-object level (Name, Enabled, etc.). All the action is in `AlarmServer`, `Area`, and `AlarmSource`.

> 🔴 **Criar fontes de alarme por script — o ClassName do `AddObject` é `*AlarmSource`** (validado empiricamente 2026-06-24, E3 7.0.547, via `/runscript`):
> ```vb
> Set src = area.AddObject("AnalogAlarmSource", True, "AlmNivel")   ' ✅ Err=0
> ' aliases válidos: AnalogAlarmSource | DeadBandAlarmSource | DigitalAlarmSource | DiscreteAlarmSource | ROCAlarmSource
> ' Todos instanciam um objeto cujo TypeName de runtime é o genérico "AlarmSource".
> ```
> - ❌ **`AddObject("AnalogLevelAlarm")` / `"DigitalAlarm"` / `"DeadBandAlarm"` / `"DiscreteAlarm"` / `"ROCAlarm"` FALHAM** com *"AddObject não encontrou a classe …"*. Esses nomes (usados como títulos das seções abaixo) são **rótulos das famílias de condição**, **não** ClassNames criáveis.
> - **Free-insert:** a fonte pode ser filha **direta de qualquer objeto de servidor** (ex.: `DataServer.AddObject("DigitalAlarmSource", …)` = Err=0), não só de uma `Area`/`AlarmConfig`/`AlarmServer`.
> - 🔴 **`Source` é PROPRIEDADE-LINK**: atribua o **caminho entre aspas** (`src.Source = "Dados.Temperatura.Value"`), como se digita no Studio. Não use `Links.CreateLink` nem atribua o valor (`GetObject(...).Value`): um número sem aspas vira constante. Mesmo mecanismo do `Tag` das medidas do Power (ver `elipse-power`, seção *Fonte de uma medida*).
> - 🔴 **O nome pode mudar sem erro (medido 7.0.699):** fora de uma `Area`, a fonte recém-criada perde o **`1` final** quando o caractere anterior não é dígito (`cf_cap1` → `cf_cap`, `Alarme_1` → `Alarme_`; `z11`, `z01`, `z2` e `cf_cap7` ficam). Nome repetido ganha outro número (`SOE` → `SOE2`) e `/` vira `_`. Guarde o objeto devolvido pelo `AddObject` em vez de chamar `GetObject` com o nome pedido, e prefira nomes de função (`SOE`, `Alarme`, `Trip`).
> - **No Power, a fonte pode ficar DENTRO da medida** (`PowerDiscreteMeasurement`/`PowerAnalogMeasurement`), com `Source` no `Value` da medida e `AreaNameOverride` para manter o filtro de área do E3Alarm. Medido no Power x64 7.0.699: o alarme disparou e saiu em runtime. Receita em [`elipse-power`](../elipse-power/SKILL.md), seção *Alarme DENTRO da medida*.
> - ⚠️ `AlarmConfig.AddObject("AlarmFilter")` é **rejeitado** ("não permitido como filho") — o `AlarmFilter` **não** é criado dentro do AlarmConfig (vive numa `Screen`; ver seção AlarmFilter).

---

## Quick patterns

### Acknowledge all alarms (e.g. global "Reconhecer Tudo" button)

```vb
Sub BtnReconhecerTudo_Click()
    Application.GetObject("ServidorAlarmes").AckAllAlarms(Application.User)
End Sub
```

### Acknowledge alarms in an area (prefix match!)

> 🔴 **`AckArea` faz PREFIX match (não match exato):** `AckArea "Niveis"` reconhece também "Niveis.Tanque1", "NiveisCriticos", etc. String vazia == `AckAllAlarms`. Para escopo exato, use o caminho completo (ver detalhe abaixo).

```vb
Sub BtnReconhecerNiveis_Click()
    ' Matches Area "Niveis", "Niveis.Tanque1", "NiveisCriticos", etc.
    Application.GetObject("ServidorAlarmes").AckArea "Niveis", Application.User
End Sub
```

> **Prefix match warning:** `AckArea("ANA")` reconhece "ANALOGICOS", "ANA.AREA2", "ANALISADOR" — qualquer área cujo nome **comece com** a string. Para escopo exato, use o caminho completo. String vazia == `AckAllAlarms`.

### Acknowledge a single source

```vb
Sub BtnReconhecerNivel1_Click()
    Application.GetObject("Config1.Niveis.Nivel1").Ack(Application.User)
End Sub
```

### Shelve an alarm for 30 minutes

```vb
Set src = Application.GetObject("Config1.Niveis.Nivel1")
src.Shelve 30, "Em manutenção", Application.User
' ... later
src.Unshelve Application.User
```

### Take a source out of service

```vb
Sub BtnFinaisDeServico_Click()
    Application.GetObject("Config1.Niveis.Nivel1") _
        .RemoveFromService "Aguardando reparo", Application.User
End Sub

Sub BtnVoltarAoServico_Click()
    Application.GetObject("Config1.Niveis.Nivel1") _
        .ReturnToService Application.User
End Sub
```

### Manually log an event into the alarm DB (no display)

```vb
Application.GetObject("ServidorAlarmes").LogTrackingEvent _
    "Operador apertou Botão Reset", _
    Application.User, _
    "Operacao", _
    2, _                           ' severity (Low)
    Now, _
    "BtnReset", , , _
    Array("Tag1", 42, "Comentário"), _
    "BtnReset", _
    "Config1.Niveis.BtnReset"
```

### Check current state of a source

```vb
Set src = Application.GetObject("Config1.Niveis.Nivel1")
If src.Alarm Then
    MsgBox "Em alarme! Severidade: " & src.CurrentSeverity & _
           " | Subcondicao: " & src.CurrentSubConditionName
End If
```

---

## AlarmServer — methods & properties

### Methods

| Method | Purpose |
|--------|---------|
| `AckAllAlarms([ActorID])` | Acknowledge **every** alarm. Returns Boolean. |
| `AckArea(Area, [ActorID])` | Acknowledge alarms in areas matching the **prefix** `Area`. Empty `Area` == `AckAllAlarms`. |
| `LogTrackingEvent([Message], [ActorID], [Area], [Severity], [EventTime], [Source], [EventCategory], [EventType], [UserFields], [AlarmSourceName], [FullAlarmSourceName])` | Inject a synthetic event straight into the DB (won't appear in E3Alarm, can't be acknowledged). Fails if the server isn't configured to store alarms. |
| `ListUnboundRetentiveProperties()` | ≥ 7.0.696. Array com os caminhos das fontes cujo registro retentivo está **unbound** (vazio, `UBound = -1`, se não houver). Ver § Propriedades retentivas. |
| `DeleteUnboundRetentiveProperties(Source, [ActorID])` | ≥ 7.0.696. Apaga o registro de **um** caminho, só se ele continuar unbound; retorna quantos apagou (0 ou 1). |
| `DeleteAllUnboundRetentiveProperties([ActorID])` | ≥ 7.0.696. Apaga **todos** os registros unbound; retorna quantos apagou. |

> **`ActorID` semantics:** if omitted, uses the logged-in viewer user (`Application.User`), `"Anonymous"` if nobody is logged in, or `"System"` when called from the server.

### Storage configuration properties

| Property | Default | Meaning |
|----------|---------|---------|
| `DataSource` | `""` | DBServer object name |
| `TableName` | `"Alarms"` | Table name in the DB |
| `Logging` | False | Persist alarms to DB |
| `EnableDiscard` | False | Auto-discard old alarms |
| `DiscardInterval` / `DiscardTimeUnit` | 1 / 2 (Month) | Main table retention |
| `EnableBackupTable` | True | Keep a backup table |
| `BackupDiscardInterval` / `BackupDiscardTimeUnit` | 12 / 2 (Month) | Backup retention (**must be > main**) |
| `VerificationInterval` / `VerificationUnit` | 1 / 2 (Month) | How often E3 checks for stale records |
| `SuppressedAlarmsLogging` | True | Persist updates to suppressed alarms |
| `ExcludeSuppressedAlarmsOnCounters` | False | Counters ignore suppressed alarms |

> 🔴 **Tamanho de campo de usuário do AlarmServer: 0 a 65535 (a partir do 7.0.635).** Na página
> **Campos do usuário**, um tamanho fora dessa faixa (ex.: 70000, 65536, -1) é **recusado na edição** e o valor
> anterior volta; o *Substituir tudo* também não troca para um valor inválido. **Antes do 7.0.635** o valor era
> aceito e **truncado em silêncio ao gravar** (70000 voltava como 4464 ao reabrir o projeto) — em aplicação
> antiga, confira o tamanho real dos campos de usuário antes de confiar na coluna do banco.

### User fields definitions — `AlarmServer.UserFields` (≥ 7.0.644)

O Servidor de Alarmes expõe a coleção **`UserFields`**, que **define** os campos de usuário: é o conteúdo da página
**Campos do usuário**, agora por script. A coleção de mesmo nome na **Fonte** e na **Área** expõe os **valores**.

| Membro | O que faz |
|---|---|
| `Count` / `Item(ÍndiceOuNome)` / `For Each` | percorrer e localizar; índice **base 0**, igual ao da coleção da fonte |
| `AddField([Nome])` | acrescenta um campo no fim e o devolve (sem `Nome`, gera um) |
| `DeleteLastField()` | remove o último campo |
| `Campo.Name` | leitura e escrita; nome repetido ou vazio dá **erro por script** |
| `Campo.Index` | somente leitura |
| `Campo.Type` / `Size` / `Link` / `Propagate` | tipo (0 Texto, 1 Inteiro, 2 Duplo, 3 DataHora, 6 Simples…), tamanho, fonte e propagar |

- **Só se altera com o Domínio parado.** Em execução a leitura funciona, mas `AddField`, rename, setters e
  `DeleteLastField` são **recusados** (`E3_E_OBJECT_ACTIVE`).
- ⚠️ **A página do Studio difere do script:** renomear para nome repetido ou vazio **na página** volta o nome
  **sem aviso**; por script, dá erro.
- ⚠️ `Size` em campo **não-Texto** foi **aceito** no 7.0.649. Não conte com a recusa.
- **Exportar/Importar CSV do AlarmServer passa a levar os campos de usuário** (nome, tipo, tamanho, fonte e
  propagar), inclusive com fonte filha e nome acentuado. Antes do 7.0.644 só saíam os campos da fonte filha, e a
  importação falhava. A importação é **mesclagem** (nunca remove campos) e a seleção de quais campos vão ao banco
  não viaja no CSV.

### Propriedades retentivas das fontes — `RetentiveProperties` (≥ 7.0.696)

`AlarmSource.RetentiveProperties` (Boolean, **padrão False**) faz a fonte **reter as propriedades de alarme
alteradas em execução** (por Link, script ou operador) ao parar/executar o Domínio, ao reiniciar o E3Run e na troca
de Hot-Standby. Antes do 7.0.696 não havia recurso nativo: o contorno era associar os limites a Tags internos
`Retentive` ou montar um XObject com XProperties retentivas.

- **Como funciona:** cada mudança vai do E3Run ao E3Server, que guarda **um registro por fonte (chave = caminho da
  fonte)** e o replica para o Standby. Na ativação, a fonte restaura os valores **antes da primeira avaliação**.
- **O valor guardado prevalece sobre o do projeto.** Para voltar ao valor do projeto, desligue e religue
  `RetentiveProperties`: em execução o registro é apagado na hora; alterando pelo Studio, só na próxima ativação da
  fonte com a propriedade desligada. Fonte sem a opção volta ao valor do projeto, como antes.
- **Propriedades retidas:** em todas as famílias, `Event` e `AlarmVerify`. Analógico: `LoLo/Lo/Hi/HiHiLimit`, os
  habilitadores `LoLo/Lo/Hi/HiHi`, `*Severity`, `*Event`, `*AllowShelving` e `LevelDeadBand`. Digital:
  `DigitalLimit`, `Digital`, `DigitalSeverity`, `DigitalAllowShelving`. ROC: `ROCLimit`, `ROC`, `ROCSeverity`,
  `ROCAllowShelving`. Banda Morta: `DeadBandLimit`, `DeadBand`, `DeadBandSeverity`, `DeadBandAllowShelving`.
  Discreto, por subcondição: `Limit`, `Enabled`, `Severity`, `Kind`, `AllowShelving`.
- **Link com origem Null** mantém o valor restaurado até chegar o 1º valor válido. Origem **Empty** vira 0/False (e
  é guardado) nos limites, severidades, `Event` e `AllowShelving`; o `DigitalLimit` recusa Empty e mantém o valor.
- **Persistência em disco (E3 Admin → Domínio - Opções → Alarmes → "Persistir propriedades de alarme
  retentivas"):** Habilitar (padrão **desabilitado**) e Intervalo em minutos (padrão **1**, aceita 1 a 999). Grava
  `retentivealarmproperties.e3ret` na pasta do Domínio, que sobrevive a fechar/abrir o E3Server. Alteração ainda não
  gravada se perde numa queda; ao fechar o Domínio, grava na hora. Arquivo inválido, truncado ou vazio é
  descartado (valem os do projeto). Ligar/desligar a opção e o apagamento do `.e3ret` vão para o log do E3Server.
- **Unbound:** registro que nenhuma fonte com aquele caminho acessou desde o início do E3Run, na prática fonte
  **apagada, renomeada ou movida**. Os métodos do `AlarmServer` (tabela acima) listam e apagam esses registros; o de
  uma fonte em uso nunca é apagado. Durante a **ativação do Domínio** os três são **recusados** (`0x8004F01B`, "O
  domínio ainda está sendo ativado..."). `ActorID` vai para o log.
- **Log:** sessão `RetentiveAlarmConfig` no E3Tweak, desligada por padrão (`Logs\RetentiveAlarmConfig = 1`, ou
  `RetentiveAlarmConfig.E3Run`/`.E3Server`). O `LogStats` do E3Server tem o campo `RetentiveAlarmProperties`.
- Referência de volume (Power x64 7.0.699): 4.995 fontes, gravação em 62 ms e carga em 50 ms.

### Counter properties (read-only)

> 🔴 **`LogTrackingEvent` exige banco.** Sem banco conectado, ou com `Logging = False` no AlarmServer, a gravação do evento devolve `E_FAIL` (`0x80004005`). Numa aplicação sem banco, não chame.

All counters: `ActiveAlarms`, `ActiveNACKAlarms`, `ActiveCritAlarms` / `ActiveCritNACKAlarms`, `ActiveHighAlarms` / `ActiveHighNACKAlarms`, `ActiveMedAlarms` / `ActiveMedNACKAlarms`, `ActiveLowAlarms` / `ActiveLowNACKAlarms`, `InactiveNACKAlarms` (+ Crit/High/Med/Low variants), `OutOfServiceAlarms`, `ShelvedAlarms`, `SuppressedAlarms`, `SuppressedByDesignAlarms`.

→ Same counter list exists on **Area** and **AlarmFilter** (scoped).

### Time unit enum (`*TimeUnit`)

| Value | Constant | Unit |
|-------|----------|------|
| `0` | `dtHour` | Hours |
| `1` | `dtDay` | Days |
| `2` | `dtMonth` | Months (**default**) |
| `3` | `dtMinute` | Minutes |

---

## AlarmSource — common methods

| Method | Purpose |
|--------|---------|
| `Ack([ActorID])` | Acknowledge **this source's** alarm. |
| `Shelve(Duration, Reason, [ActorID])` | Park the alarm for `Duration` minutes. |
| `Unshelve([ActorID])` | Cancel shelving. |
| `RemoveFromService(Reason, [ActorID])` | Out-of-Service suppression (longer-term than Shelve). |
| `ReturnToService([ActorID])` | Restore from OOS. |
| `GetAlarm()` | Returns a type-specific alarm config object (legacy — most properties are now directly accessible on the source itself). |

**Retorno (Boolean) — `True` só quando a operação foi feita** (`Ack`, `Shelve` e `RemoveFromService` desde o **7.0.701**;
`Unshelve` e `ReturnToService` sempre foram assim). `False` **não** gera erro de script:

| Método | Devolve `False` quando |
|---|---|
| `Ack` | não há o que reconhecer (sem alarme, já reconhecido ou `*AckRequired = False`), ou a fonte está arquivada, fora de serviço ou suprimida por projeto |
| `Shelve` | já arquivada, fora de serviço ou suprimida por projeto; `*AllowShelving = False`; `*ShelveMaxCount` atingido; `Duration` acima de `*ShelveMaxDuration` |
| `RemoveFromService` | já fora de serviço, arquivada ou suprimida por projeto |
| `Unshelve` / `ReturnToService` | a fonte não estava arquivada / não estava fora de serviço |

- Parâmetro inválido (duração 0, motivo vazio) é **erro de script**, não `False`.
- Depois do `Unshelve` o alarme volta **já reconhecido** (`Ack` devolve `False`); depois do `ReturnToService`, volta **não**
  reconhecido (`Ack` devolve `True`).
- ⚠️ **Até o 7.0.700** os três primeiros devolviam `True` em quase toda situação. Script que precisa rodar nas duas
  versões confere o **estado** (`Shelved`, `OutOfService`, `ActiveNACKAlarm`), não o retorno. Ao atualizar, revise os scripts
  que testam o retorno: eles passam a receber `False` nos casos acima.

```vb
If Not src.Shelve(30, "Em manutenção", Application.User) Then
    MsgBox "O alarme não foi arquivado. Verifique a duração e o limite de arquivamentos."
End If
```

### Common AlarmSource properties

| Property | Meaning |
|----------|---------|
| `Source` | Expression evaluated to determine the alarm |
| `Value`, `FormattedValue`, `Format` | Current value (formatted per `Format`) |
| `AlarmVerify` | Enable/disable evaluation (no more alarms fired) |
| `Event` | Treat as event-only — `Acked` always implicit, no counter impact |
| `DoubleAckRequired` | True: ack twice (active + inactive). False: ack once → drops from list |
| `AreaNameOverride` | Override the area name shown |
| `Alarm` (RO) | Currently in alarm? |
| `ActiveNACKAlarm` (RO) | Active + unacked? |
| `RawAlarm` (RO) | Alarm state ignoring delay |
| `CurrentSeverity` (RO) | See severity enum below |
| `CurrentSubConditionName` (RO) | See subcondition enum below |
| `Shelved`, `OutOfService` (RO) | Suppression flags |
| `ShelveMaxDuration` | Max shelve duration in minutes (**default 60**; **hard ceiling 5999999** since 7.0.582 — see below) |
| `SuppressCondition` | Data source for "Condition" suppression |
| `SuppressedAlarmsConfigured` (RO) | True if suppression is configured |
| `SuppressedAsEvent` | Treat suppressed alarms as events |
| `ExcludeSuppressedOnAreaCounters` | Counters ignore suppression for this source |
| `UserFields` | User-defined fields collection (the **values**; the definitions are `AlarmServer.UserFields`, ≥ 7.0.644) |
| `RetentiveProperties` | ≥ 7.0.696, padrão False: retém as propriedades de alarme alteradas em execução (reinício e Hot-Standby). Ver § Propriedades retentivas das fontes |

### `CurrentSeverity` enum

| Value | Severity |
|-------|----------|
| `-2` | Crítica (`asCritical`) |
| `-1` | `asInvalid` — severidade inválida/indefinida (: o nome é `asInvalid`, não "Inactive") |
| `0` | Alta (`asHigh`) |
| `1` | Média |
| `2` | Baixa |

> Note the asymmetric numbering: **Critical is `-2`**, not `3`.

### `CurrentSubConditionName` values

Built-in (Analog/DeadBand/RoC/Digital):
| String | Source type & condition |
|--------|------------------------|
| `LOLO` | AnalogLevelAlarm — Muito Baixa |
| `LO` | AnalogLevelAlarm — Baixa |
| `HI` | AnalogLevelAlarm — Alta |
| `HIHI` | AnalogLevelAlarm — Muito Alta |
| `BM` | DeadBandAlarm |
| `TV` | ROCAlarm (Taxa de Variação) |
| `DIG` | DigitalAlarm |

For `DiscreteAlarm`, this is the user-defined subcondition name.

### `ConditionName` strings

`"BandaMorta"`, `"Digital"`, `"Discreto"`, `"Nível"`, `"TaxaDeVariação"`.

---

## The 5 AlarmSource condition families

> These are the five **condition families** of the single `AlarmSource` class — **not** five separate classes. The section titles below are the family labels; the **AddObject ClassName** to create a source pre-set to each family is the `*AlarmSource` alias:
>
> | Family label (below) | AddObject ClassName | Enable boolean |
> |---|---|---|
> | AnalogLevelAlarm | `"AnalogAlarmSource"` | `src.Hi/.HiHi/.Lo/.LoLo` |
> | DeadBandAlarm | `"DeadBandAlarmSource"` | `src.DeadBand` |
> | DigitalAlarm | `"DigitalAlarmSource"` | `src.Digital` |
> | DiscreteAlarm | `"DiscreteAlarmSource"` | per-`SubCondition.Enabled` |
> | ROCAlarm | `"ROCAlarmSource"` | `src.ROC` |

### `AnalogLevelAlarm` family — 4 thresholds  · create with `AddObject("AnalogAlarmSource", …)`

```vb
src.HiLimit       = 80
src.HiSeverity    = 1     ' Média
src.HiMessageText = "Nível alto"
src.Hi            = True  ' enable HI condition

src.HiHiLimit     = 95
src.HiHiSeverity  = -2    ' Crítica
src.HiHiAckRequired = True
src.HiHi          = True

src.LevelDeadBand = 0.5   ' hysteresis for all levels
src.LevelReturnMessageText = "Nível normalizado"
```

Per-level props: `Hi/HiHi/Lo/LoLo`, `*Limit`, `*Severity`, `*MessageText`, `*AckRequired`, `*AllowShelving`, `*ShelveMaxCount`, `*ShelveMaxDuration`, `*Event`.

`LevelDeadBand` and `LevelReturnMessageText` apply to all four levels.

### `DeadBandAlarm` family — value deviates beyond `Limit` from `Setpoint`  · create with `AddObject("DeadBandAlarmSource", …)`

```vb
src.DeadBandSetpoint   = 100      ' reference value
src.DeadBandLimit      = 5        ' fire when |value - 100| > 5
src.DeadBandSeverity   = 1
src.DeadBandMessageText = "Desvio do setpoint"
src.DeadBand           = True     ' enable
```

Props: `DeadBand`, `DeadBandLimit`, `DeadBandSetpoint`, `DeadBandSeverity`, `DeadBandMessageText`, `DeadBandReturnMessageText`, `DeadBandAckRequired`, `DeadBandAllowShelving`, `DeadBandShelveMaxCount`, `DeadBandShelveMaxDuration`.

### `DigitalAlarm` family — binary  · create with `AddObject("DigitalAlarmSource", …)`

```vb
src.DigitalLimit       = 1        ' fire when source == 1
src.DigitalSeverity    = 0        ' Alta
src.DigitalMessageText = "Emergência acionada"
src.Digital            = True
```

Same `*AckRequired` / `*AllowShelving` / `*Shelve*` family.

### `DiscreteAlarm` family — multiple named subconditions  · create with `AddObject("DiscreteAlarmSource", …)`

```vb
Set sc = src.SubConditions.Item("Operacional")
sc.Limit    = 1
sc.Severity = 2
sc.Message  = "Em operação"
sc.Kind     = 1                   ' 0=Alarme, 1=Evento, 2=Retorno
sc.Enabled  = True
```

Each `DiscreteAlarmSubCondition` has: `AckRequired`, `AllowShelving`, `Caption`, `Enabled`, `Kind` (enum below), `Limit`, `Message`, `Name`, `Severity`, `ShelveMaxCount`, `ShelveMaxDuration`.

#### `SubCondition.Kind`

| Value | Meaning |
|-------|---------|
| `0` | Alarme |
| `1` | Evento (acked automatically by `System`) |
| `2` | Retorno (normalization marker) |

### `ROCAlarm` family — rate of change  · create with `AddObject("ROCAlarmSource", …)`

```vb
src.ROCLimit      = 10            ' fire when value changes > 10 per second
src.ROCSeverity   = 1
src.ROCMessageText = "Variação rápida"
src.ROC           = True
```

---

## Area — alarm hierarchy node

Areas can nest. Aggregates the counters of all sources below it (same counter list as AlarmServer + `AlarmVerify`, `Alarm`, `UserFields`).

`Alarm` (RO) = True if any source in the area is in alarm. `AlarmVerify` enables/disables the whole sub-tree.

---

## AlarmFilter — programmatic filter

Lives in a Screen (no UI of its own — read it from scripts).

> 🔴 **Criar por script: o `AlarmFilter` SÓ vive numa `Screen`** — `AlarmConfig.AddObject("AlarmFilter")` é **rejeitado** ("não permitido como filho"). Use `tela.AddObject("AlarmFilter", …)`, nunca dentro do AlarmConfig.

```vb
Set flt = Screen.Item("FiltroAlarmes1")
For i = 0 To flt.AlarmCount - 1
    Set ev = flt.GetEventByIndex(i)
    Debug.Print ev.AlarmSourceName & " | " & ev.Message & _
                " | sev=" & ev.Severity & " | " & ev.EventTime
Next
```

| Property | Meaning |
|----------|---------|
| `AlarmServer` | The server it points at |
| `AreaFilter`, `SimpleAreaFilter` | Restrict to areas |
| `Connections` | Multi-server connection set |
| `CustomFilter` | Arbitrary expression filter |
| `FilterType` | 1=OnlyAlarms (default), 2=OnlyEvents, 3=AlarmsAndEvents |
| `Filters` | Sub-filter collection |
| `ShowCriticalPriority`/`ShowHighPriority`/`ShowMediumPriority`/`ShowLowPriority` | Toggle per severity |
| `PrimarySortField`+`PrimarySortAscending` ... `FourthSortField`+`FourthSortAscending` | 4-level sort (field names in English) |
| `AlarmCount` (RO) | Total filtered events |
| `Events` | `EventStatusCollection` of matched events |
| All counters (`ActiveAlarms`, etc.) | Scoped to this filter |
| `GetEventByIndex(Index)` | Returns `EventStatus` at index |

### `FilterType` enum

| Value | Constant | Behavior |
|-------|----------|----------|
| `1` | `OnlyAlarms` | Only alarms (**default**) |
| `2` | `OnlyEvents` | Only events |
| `3` | `AlarmsAndEvents` | Both |

---

## E3Alarm — visual ActiveX display

The standard alarm grid widget for screens.

### Methods (22)

3 trios for batch operations — All / CurrentFilter / Selected:

| Action | Methods |
|--------|---------|
| Acknowledge | `AckAll`, `AckCurrentFilter`, `AckSelected` |
| Delete unbound | `DeleteUnboundAll`, `DeleteUnboundCurrentFilter`, `DeleteUnboundSelected` |
| Remove from service | `RemoveFromServiceAll`, `RemoveFromServiceCurrentFilter`, `RemoveFromServiceSelected` |
| Return to service | `ReturnToServiceAll`, `ReturnToServiceCurrentFilter`, `ReturnToServiceSelected` |
| Shelve | `ShelveAll`, `ShelveCurrentFilter`, `ShelveSelected` |
| Unshelve | `UnshelveAll`, `UnshelveCurrentFilter`, `UnshelveSelected` |

Plus: `AboutBox`, `GetEventByIndex(Index)`, `GetFocusedEvent()`.

### Key properties

| Category | Properties |
|----------|------------|
| Connection | `AlarmServer`, `Connections`, `Domain`, `ConnectionStatusBarColor`, `ShowConnectionStatusBar`, `PictureConnected`, `PictureNotConnected`, `PictureUnknown` |
| Filtering | `AreaFilter`, `SimpleAreaFilter`, `CustomFilter`, `Filters`, `FilterType`, `Events` |
| Priority filter | `ShowCriticalPriority`, `ShowHighPriority`, `ShowMediumPriority`, `ShowLowPriority` |
| Sorting (4 levels) | `Primary/Secondary/Third/Fourth` × `SortField` (English name) + `SortAscending` |
| Permissions | `AllowAckAll`, `AllowAckCurrentFilter`, `AllowAckSelected`, `AllowDeleteUnboundAlarms`, `AllowRemoveFromServiceAlarms`, `AllowShelveAlarms`, `AllowColumnClick` |
| Display | `BannerMode`, `BorderColor`, `BorderThickness`, `ColumnHeader`, `Fields`, `Font`, `LegacyFontSize` (≥ 7.0.675), `GridBkColor`, `EnableSortMarker`, `ShowIcon` |
| Row colors | `ColorActiveAlarm`, `ColorAckedAlarm`, `ColorActiveEvent`, `ColorNAckAlarm` (cada um indexado por `EAlarmSeverity`) |
| Counters | Full set, same as AlarmFilter |
| Menu | `PopupMenu` |

> 🔤 **Tamanho da fonte do E3Alarm — `LegacyFontSize` (≥ 7.0.675).** Até o **7.0.674** o E3Alarm
> desenhava a `Font` **menor** que o tamanho configurado (cerca de 75%;
> nesses builds, configure a fonte ~33% maior). Desde o **7.0.675**:
> - `LegacyFontSize = False`: a fonte sai no tamanho configurado, igual à amostra da aba **Fonte** e a outros
>   programas (também com a tela a 125% e 150%).
> - `LegacyFontSize = True`: desenho idêntico ao das versões anteriores.
> - E3Alarms **já existentes** ficam em `True`. Os **novos** (Studio ou `AddObject` em runtime) seguem a opção de
>   Domínio **"Novos E3Alarms usam o tamanho de fonte legado"** (E3 Admin → Compatibilidade): **desabilitada** em
>   Domínio novo (nascem `False`) e **habilitada** em Domínio existente (nascem `True`, iguais aos que já estão lá).
> - Mudar a opção do Domínio só afeta os E3Alarms criados depois; o valor individual de cada um fica gravado.
> - Como no E3Chart e no E3Browser, a fonte do E3Alarm **não** acompanha o zoom da Tela (tamanho fixo em pixels).

### Events (via typelib — 7)

`Click`, `DblClick`, `KeyDown(KeyCode,Shift)`, `KeyPress(KeyAscii)`, `KeyUp(KeyCode,Shift)`, `MouseDown(Button,Shift,X,Y)`, `MouseMove(Button,Shift,X,Y)`.

> **Tab no `KeyDown` (`KeyCode` 9):** Tab e Shift+Tab geram um `KeyDown` por toque no E3Alarm, **depois** que o foco já
> passou ao próximo objeto. 🕰️ Do 7.0.687 ao 7.0.704 o foco troca sem o evento: trate o `KeyCode` 9 no `KeyDown` da
> **Tela**.

### Criando E3Alarm via script (CustomConfig em Studio design-time)

**Validado empiricamente 2026-06-09:** `tela.AddObject("E3Alarm", True, "<nome>")` cria o controle. Setar `AlarmServer` como **string** (nome do objeto AlarmServer no Domínio) — o engine resolve a referência.

> 💡 **PADRÃO VISUAL CANÔNICO — E3Alarm em FULL-WIDTH na BASE da Tela (validado empiricamente 2026-06-09):**
>
> Pattern SCADA clássico: o E3Alarm vai na **base da Tela ocupando largura total** (faixa horizontal de ~4cm), separado do processo principal por margem. Permite ao operador **escanear alarmes sem desviar a vista** do mapa de processo (tanques/equipamentos no centro).
>
> ```
>  ┌───────────────────────────────────────────┐
>  │  [Título]   [tanques + valores]   [BotõesTopo]  │  ← processo
>  │                                            │
>  │       ⚙️  Mapa do processo  ⚙️            │
>  │                                            │
>  │  [Usuario:_____ Login Ver Gráfico]        │  ← rodapé de ações
>  │  ┌──────────────────────────────────────┐ │
>  │  │ DataHora  Operador  Área  Mensagem ⬛│ │  ← E3Alarm full-width
>  │  │ 12:03:21  joao      A1    Nível Hi  │ │
>  │  │ 12:04:55  ana       A2    Pressão   │ │
>  │  └──────────────────────────────────────┘ │
>  └───────────────────────────────────────────┘
> ```
>
> **Pattern de coordenadas (Tela 50800 × 30500):**
> - `X = 500` (margem esquerda ~5mm)
> - `Y = 26200` (logo abaixo da linha de botões/rodapé)
> - `Width = 49800` (largura total menos 1000 de margens laterais)
> - `Height = 4000` (~4cm — 4-5 linhas visíveis + header)
>
> **Anti-pattern:** colocar E3Alarm lateral (X=30000 estreito), em popup separado, ou no topo. Faz operador alternar foco entre processo e lista.

```vb
' CustomConfig de um XControl temporario (Case A inline):
Dim tela : Set tela = Application.GetObject("TelaPrincipal")
Dim alm  : Set alm  = tela.Item("E3Alarm1")
If alm Is Nothing Then Set alm = tela.AddObject("E3Alarm", True, "E3Alarm1")

' Posicao e tamanho — pattern canonico full-width base (Himetric, 1cm = 1000)
alm.X = 500 : alm.Y = 26200
alm.Width = 49800 : alm.Height = 4000

' CRITICO: aponta o controle para um AlarmServer existente no Dominio
alm.AlarmServer = "AlarmServer1"   ' string com o nome do objeto criado via DB.AlarmServer

' Fonte e display
alm.Font.Name = "Tahoma" : alm.Font.Size = 11
' alm.GridBkColor = 16777215   ' branco (default)
' alm.ColumnHeader = True       ' default
' alm.ShowIcon = True           ' default

' Filtro (AlarmFilterType): 1=OnlyAlarms (default), 2=OnlyEvents, 3=AlarmsAndEvents (NÃO existe 0)
' alm.FilterType = 1

' Severities visiveis (todas True por default):
' alm.ShowCriticalPriority = True : alm.ShowHighPriority = True
' alm.ShowMediumPriority = True   : alm.ShowLowPriority  = True

' Permissoes (todas True por default — bloqueio fino vem via grupos):
' alm.AllowAckAll = True : alm.AllowAckSelected = True
' alm.AllowShelveAlarms = True : alm.AllowRemoveFromServiceAlarms = True
```

**Pré-requisito:** o `AlarmServer1` deve existir no projeto **antes** desse script rodar. Crie-o com `Application.CreateFile prjName, "DB.AlarmServer", "AlarmServer1", , False, False` na fase de containers.

**Conexões adicionais (avançado):** a coleção `Connections` permite conectar o E3Alarm a múltiplos `AlarmServer`s (cenário multi-domínio). Para o caso comum (1 AlarmServer), usar só a propriedade `AlarmServer` é suficiente. A aba "Conexões" da GUI de Propriedades manipula essa coleção visualmente.

### Objetos de cor por severidade — `IE3AlarmColorObject` (via typelib)

> 🔴 **O E3Alarm NÃO tem `TextColor`** (nem cor de texto única): no controle só há `GridBkColor`, `BorderColor` etc.;
> `TextColor` existe só no objeto de cor. A cor das linhas, fundo **e texto**, sai só destes
> objetos por severidade. **`-1` (`asInvalid`) acessa a cor PADRÃO do estado** (que vale para
> toda severidade sem `Override*` ligado); `-2`/`0`/`1`/`2` acessam o override daquela severidade.
> Num tema, troque o `-1` e desligue os overrides que não quiser. Para tema claro/escuro, reaplique por script
> (`OnPreShow` + evento de usuário da Tela), como no E3Chart.

`ColorActiveAlarm`/`ColorAckedAlarm`/`ColorNAckAlarm`/`ColorActiveEvent` recebem uma `EAlarmSeverity` e retornam um objeto de cor:

```vb
Set c = e3alm.ColorActiveAlarm(-2)        ' cor de alarme ativo, severidade Crítica
c.BackgroundColor = 255                    ' vermelho (BGR)
c.TextColor = 16777215                     ' branco
c.BlinkMode = 1                            ' ver enum abaixo
c.OverrideBackgroundColor = True           ' 🔴 sem os Override* a lista mantém as cores padrão
c.OverrideTextColor = True
c.OverrideBlinkMode = True
c.SetConfig 255, 16777215, 1, 0            ' BackColor, TextColor, BlinkMode, TextColor2 (liga os Override* sozinho)
```
Props: `BackgroundColor`/`TextColor`/`TextColor2`/`BlinkMode` + `Override*` de cada + `SetConfig(...)`.

> 🔴 **Setar a cor por propriedade NÃO liga o override da severidade.** Atribuir `BackgroundColor` só grava a cor; quem liga o override é o `SetConfig` com severidade válida — ou o `Override*` explícito. Sem isso a lista mostrou as cores padrão (medido em E3 x64 7.0.633, 08/10/2026).

### Enums do E3Alarm (via typelib)

| Enum | Valores |
|------|---------|
| `AlarmStatusConstants` | `asActive`=0 / `asAcked`=1 / `asNAck`=2 / `asEvent`=3 |
| `BlinkModeConstants` | `bmBlinkNone`=0 / `bmBlinkAll`=1 / `bmBlinkEraseText`=2 / `bmBlinkText2Colors`=3 |

> coclass E3Alarm é **`licensed`** (requer licença para uso).

---

## AlarmField — colunas do E3Alarm (`EFieldID`, 1 a 49)

`E3Alarm.Fields` é uma `AlarmFieldCollection` de `AlarmField`. Cada campo tem `FieldId`, `Name`, `Index`, `Width`,
`Format`, `UseFormat`, `Visible`, `AckOnClick` e `AllowBlink`. A coleção tem só `Count`, `Item(Índice)`,
`MoveAlarmField` e `For Each`.

> 🔴 **Fonte da verdade:** o enum público `EFieldID` (`AF_*`), na tabela abaixo. Edições anteriores desta skill traziam
> outra numeração, errada do **21 em diante** (ex.: `29 = FormattedValue` e `52 = AlarmState`): revise os scripts
> escritos com ela. Sempre que precisar de um FieldId, **leia em runtime** (`f.FieldId` / `f.Name`) em vez de confiar em
> número de memória.

| ID | `AF_*` | ID | `AF_*` | ID | `AF_*` |
|---:|---|---:|---|---:|---|
| 1 | ACKREQUIRED | 18 | CV (valor) | 35 | SHELVEMAXDURATION |
| 2 | ACKED | 19 | AREA | 36 | SHELVECOUNT |
| 3 | ACTORID | 20 | ALARMSOURCENAME | 37 | SHELVEMAXCOUNT |
| 4 | CHANGEMASK | **21** | **INTIME** | 38 | SHELVEREASON |
| 5 | CONDITIONNAME | **22** | **OUTTIME** | 39 | SHELVEACTORID |
| 6 | CONDITIONACTIVE | **23** | **ACKTIME** | 40 | E3TIMESTAMP |
| 7 | COOKIE | **24** | **FULLSOURCENAME** | 41 | SUPPRESSED |
| 8 | ENABLED | **25** | **FORMATTEDVALUE** | 42 | SUPPRESSEDTIME |
| 9 | EVENTCATEGORY | **26** | **ACTIVESOURCE** | **43** | **ALARMSTATE** |
| 10 | EVENTTYPE | **27** | **DOMAINNAME** | 44 | SHELVEDEXPIRATIONTIME |
| 11 | MESSAGE | 28 | UNBOUND | 45 | OUTOFSERVICE |
| 12 | QUALITY | 29 | DELETED | 46 | OUTOFSERVICETIME |
| 13 | SEVERITY | 30 | ALLOWSHELVING | 47 | RETURNTOSERVICETIME |
| 14 | SOURCE | 31 | SHELVED | 48 | OUTOFSERVICEREASON |
| 15 | SUBCONDITIONNAME | 32 | SHELVEDTIME | 49 | OUTOFSERVICEACTORID |
| 16 | EVENTTIME | 33 | SHELVEDOUTTIME | ≥ 1000 | campos de usuário (`AF_USERFIELDFIRST`) |
| 17 | EVENTTIMEUTC | 34 | SHELVEDURATION | | |

**Colunas de um E3Alarm novo** (`AddObject "E3Alarm"`, 21 campos, todos `Visible=True`; medido no E3 e no Power
7.0.699 PTB, nomes do PTB). `Posição: FieldId Nome`:
`0:2 Reconhecido · 1:3 Operador · 2:19 Área · 3:5 Nome da Condição · 4:6 Condição Ativa · 5:9 Categoria · 6:10 Tipo ·
7:11 Mensagem · 8:12 Qualidade · 9:13 Severidade · 10:14 Fonte · 11:15 Nome da SubCondição · 12:18 Valor ·
13:20 Nome da Fonte · 14:21 DataHora (Entrada) · 15:22 DataHora (Saída) · 16:23 DataHora (Reconhecido) ·
17:24 Nome da Fonte (Completo) · 18:25 Valor formatado · 19:26 Fonte da Medida · 20:27 Domínio de Origem`.

**O que o script pode e não pode fazer:**

| Operação | Como | Observação |
|---|---|---|
| Reordenar | `Fields.MoveAlarmField Índice, NovaPosição` | `Índice` = **posição base 0 ou nome** da coluna (como em `Item`); `NovaPosição` base 0. **Não aceita FieldId:** `MoveAlarmField 0, 52` dá **erro 5** (`E_INVALIDARG`, posição fora de `0..Count-1`). |
| Esconder/mostrar | `f.Visible = False/True` | só nas colunas que já estão na lista |
| Renomear o título | `f.Name = "..."` | o nome é ajustado: **`/` vira `_`** (e tem de ser um nome válido) |
| Largura, formato | `f.Width`, `f.Format` + `f.UseFormat = True` | `Format` usa o formatador do E3 — `MM` mês, `mm` minuto, `HH` 24 h (ver `elipse-screen-objects`) |
| Trocar o campo de uma coluna | — | `f.FieldId = x` devolve **`E_ACCESSDENIED`** (somente leitura) |
| **Acrescentar ou remover coluna** | — | **não há método de script**: a seleção de campos só existe na página de propriedades do E3Alarm no Studio. Para um campo fora das 21 padrão (ex.: `43 AlarmState`), selecione-o no Studio. |

```vb
' Achar uma coluna pelo FieldId (nunca por posicao fixa) e leva-la para o inicio:
Dim f
For Each f In e3alm.Fields
    If f.FieldId = 21 Then Exit For          ' 21 = DataHora (Entrada)
Next
e3alm.Fields.MoveAlarmField f.Index, 0       ' 1o arg = posicao atual; 2o = posicao nova
' Renomear: faca fora de um For Each que dependa da ordem (renomear/mover durante a iteracao pula itens).
```

---

## EventStatus — the per-event record

Returned by `GetEventByIndex` (filter or display). Read-only snapshot of one event.

Key properties (mirror most of the FieldIds above): `Acked`, `AckRequired`, `AckTime`, `ActiveSource`, `ActorID`, `AlarmSourceName`, `AlarmState`, `AllowShelving`, `Area`, `ConditionActive`, `ConditionName`, `CurrentValue`, `Deleted`, `DomainName`, `E3TimeStamp`, `Enabled`, `EventCategory`, `EventCLSID`, `EventTime`, `EventTimeUTC`, `EventType`, `FormattedValue`, `FullAlarmSourceName`, `InTime`, `Message`, `OutOfService`, `OutOfServiceActorID`, `OutOfServiceReason`, `OutOfServiceTime`, `OutTime`, `Quality`, `ReturnToServiceTime`, `Severity`, `ShelveActorID`, `ShelveCount`, `Shelved`, `ShelvedExpirationTime`, `ShelvedOutTime`, `ShelvedTime`, `ShelveDuration`, `ShelveMaxCount`, `ShelveMaxDuration`, `ShelveReason`, `Source`, `SubConditionName`, `Unbound`, `UserField`.

---

## Notes & gotchas

- **`AckArea` does prefix matching** — `AckArea("ANA")` reconhece tudo que começa com "ANA". Pass empty string == ack everything.
- **`ActorID` defaults** — passes `Application.User` (Viewer), `"Anonymous"` (no login), or `"System"` (server-side caller).
- **`CurrentSeverity` is non-linear** — Critical is **`-2`** (`asCritical`), then 0/1/2 = High/Med/Low; **`-1` = `asInvalid`** (severidade inválida/indefinida).
- **`Event = True` on Analog/Discrete** locks `HiEvent`/`LoEvent`/Subcondition `Kind` — all sub-states act as events.
- **Backup retention must exceed main** — `BackupDiscardInterval` is auto-adjusted to 2× `DiscardInterval` if you set it smaller.
- **`LogTrackingEvent` bypasses E3Alarm** — entries appear only in the DB, can't be acked.
- **`AreaNameOverride`** doesn't change counter aggregation — area counters keep counting the original area.
- **"Reconhecer Alarmes" permission** is **not scriptable** — it's set in Studio per group via "Reconhecer Alarmes" override on the user/group permission node.
- **Sort fields use English names** — `PrimarySortField = "EventTime"`, not `"DataHora"`.
- **ShelveMaxDuration default 60 min** for sources; for Discrete active alarms, configure on the **SubCondition** instead.
- **`DiscreteAlarm.SubCondition.Kind = 2 (Retorno)`** is a normalization marker, not a real alarm/event.

### 🔴 `ShelveMaxDuration` — the ceiling, and why the fix is invisible from script (≥ 7.0.582)

There is a **hard global ceiling** on shelve duration, not just the `60`-minute default. It applies to the
source *and* to every per-subcondition `*ShelveMaxDuration` (`Hi`/`HiHi`/`Lo`/`LoLo`, `DeadBand`, `Digital`,
`ROC`, and each `DiscreteAlarmSubCondition`) — the property is the same one, so document it once:

| build | ceiling (minutes) | formatted |
|---|---|---|
| up to 7.0.581 | **599999** | `9999:59` (≈ 1 year) |
| **≥ 7.0.582** | **5999999** | `99999:59` (≈ 11,4 years) |

- Above the ceiling the write is **rejected with an error and the previous value is preserved** — no partial
  write, no side effect. Below/at it, the value round-trips and survives save + reload.
- 🔴 **From script the fix is invisible.** Reading the property gives the **raw LONG** (`5999999`) in both
  builds. What the fix actually changed is the **formatting/parsing** of hours from `WORD` to `DWORD`,
  which only the **Studio property grid** and the **E3Alarm columns** exercise. Before the fix, `5999999` rendered as
  **`34463:59`** — `99999` truncated to 16 bits. So a script-only probe cannot tell the builds apart: to
  verify the fix you must read the *formatted* value (grid/column) or the Shelve dialog.
- **`Shelve(Duration, …)` above the ceiling returns `False`** and shelves nothing (≥ **7.0.701**). Up to 7.0.700 it
  returned `True`; there the real signal is `Shelved = False`. See the return-value table in
  *AlarmSource — common methods*.
- Old projects keep working when opened in the new version: the ceiling only widens what is accepted.

> Verified on **7.0.598** by two independent sources: a `/runscript` script across all
> 9 properties (599999 / 600000 / 5999999 accepted; 6000000 and −1 rejected; `ShelvedExpirationTime`
> 4166,67 days ahead with no DATE overflow), and the Studio grid + Shelve dialog.

