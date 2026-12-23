---
name: elipse-debug-scripts
description: >
  Elipse E3/Power — debug de scripts VBS (Click/CustomConfig/OnPreShow +
  Setup_Studio.vbs). Ferramentas: `Application.Trace`/.etl, log FSO,
  OERN+`Err.Clear`, `outErrors` do XQuery.
  **Resultado errado: PARE de chutar e INSPECIONE as Propriedades
  ANTES do fix.** **Evento não dispara, sem erro = cabeçalho com
  args de outro evento.**
  **Objeto novo em projeto pronto: mini-script + carrier NOVO — re-rodar o
  Setup principal FALHA silenciosamente.** **OERN reflexivo é
  ANTI-PATTERN: esconde a falha e DESVIA o fluxo (For Each/If em
  erro entram).**
  **Script travado no Studio: a janela de Scripts em Execução ABORTA o
  script pelo Esc sem matar o processo; `SetScriptProgress` publica
  progresso (sondar 438).** Triggers: "Application.Trace",
  "debugar script", "eeLogs", ".etl", "On Error Resume Next", "800A03EA",
  "outErrors XQuery", "XControl não atualiza", "Exit Sub pre-flight",
  "OERN trap reflexivo", "runscript nao roda sem log", "limite Sub mito",
  "script travado", "abortar script", "SetScriptProgress", "pick muda".
---

# Elipse E3 / Power — Debug & Troubleshooting de Scripts VBS

Skill consolidando técnicas de debugging quando "meu script não roda" / "não vejo o erro" / "o resultado tá errado e não sei por quê".

> **Companion skills:**
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — estrutura de eventos (Case A inline, auto-wrap)
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — Setup_Studio.vbs pattern com OK/Warn/Err counters
> - `eeLogExport` (Elipse Event Log) — leitura de arquivos `.etl` do Elipse Event Logger
> - [`elipse-xquery`](../elipse-xquery/SKILL.md) — `outErrors` da função `XQuery()`

---

## 🎯 Onde olhar primeiro — árvore de decisão

```
Meu script não roda / não vejo o que está acontecendo
├── Script é VBScript (Click/CustomConfig/OnPreShow/etc)?
│   ├── Erro na COMPILAÇÃO? (janela "Compilação do(s) Script(s)" mostra erro vermelho)
│   │   → Ler erro literal (ex: "Name redefined", "Expected end of statement")
│   │   → Procurar na tabela de códigos abaixo
│   │
│   ├── Compila OK mas não faz nada visível em runtime?
│   │   → Adicionar Application.Trace("CHECKPOINT 1 — entrei no Click") nas linhas críticas
│   │   → Salvar Studio → F9 → ver Studio "Trace" window OU eeLog .etl
│   │
│   ├── Compila OK mas o EVENTO NEM DISPARA (nem o Trace do topo aparece), sem erro?
│   │   → Cabeçalho gravado com a lista de argumentos de OUTRO evento:
│   │     o VBScript só liga <obj>_<evento> se a QUANTIDADE de argumentos bate; senão ignora, mudo
│   │   → Diagnosticar: evt.GetScript(i, True) mostra o Sub gravado; comparar com o evento
│   │   → Corrigir: Verificação de Domínio (Ctrl+Shift+V) ≥ 7.0.639 oferece a correção
│   │     (antes: editar a pick para forçar regerar). NÃO reabra a pick antes de conferir no Viewer:
│   │     selecioná-la no Studio regera o cabeçalho e a evidência some
│   │   → Mesma quantidade, nomes diferentes: dispara, mas os scripts SEGUINTES do evento leem os
│   │     argumentos vazios (o evento roda como um Sub só, com o cabeçalho do 1º item)
│   │
│   └── Compila OK mas resultado errado?
│       → Antes de chutar fixes: ABRIR PAINEL DE PROPRIEDADES do objeto e ver os valores
│       → Padrão "Debug-by-inspection" (ver seção abaixo)
│
├── Script é XQuery?
│   → Sempre passar Variant byref como outErrors:
│     xml = XQuery(obj, script, errs)
│     If Len(xml) = 0 Then MsgBox "Falhou: " & CStr(errs)
│
├── Script longo parece TRAVADO no Studio ("(Não Está Respondendo)")?
│   → Janela "Scripts em Execução" (a partir do 7.0.618; contrato final no 7.0.653): origem, Sub/linha corrente e decorrido
│   → Esc ou botão Abortar MATA O SCRIPT sem matar o processo (Dominio aberto sobrevive)
│   → Application.SetScriptProgress "Etapa 3 de 8" publica o seu progresso (sondar 438 antes)
│
└── Setup_Studio.vbs grande não finaliza?
    → Adicionar log em arquivo (não só MsgBox — limite ~1024 chars)
    → g_log + FileSystemObject + escrever em C:\Temp\Setup_X.log
```

---

## 🔧 5 ferramentas de debug

### 1. `Application.Trace(msg)` — o workhorse

Função global da `Application` que escreve uma linha no buffer de log do Elipse. **Não interrompe** a execução, é assíncrono e barato.

```vb
Application.Trace "Entrei na FASE 2 - criando DataServer"
Application.Trace "[BTN] BtnSalvar.Click() disparado com Tag.Value=" & dados.Nivel1.Value
Application.Trace "[ERR] AddObject falhou: " & Err.Description
```

**Onde aparece:**

| Contexto | Local |
|----------|-------|
| **Studio (design-time)** | Janela "Saída/Output" do Studio (View → Output) OU "Eventos" |
| **Viewer (runtime)** | eeLogs `.etl` em `C:\Users\<user>\AppData\Local\Elipse Software\Elipse E3\eeLogs\` |
| **E3Server (runtime)** | eeLogs `.etl` do servidor (mesmo path, conta SYSTEM ou serviço) |

**Padrões úteis:**

```vb
' Marcador entrada/saída de função:
Application.Trace ">>> FASE 5 inicio"
' ... corpo ...
Application.Trace "<<< FASE 5 fim - " & g_ok & " OK / " & g_err & " erros"

' Dump de objeto:
Application.Trace "[STATE] obj.Width=" & obj.Width & " obj.X=" & obj.X & " obj.Value=" & obj.Value

' Conditional trace (não polui em prod):
If ENABLE_DEBUG Then Application.Trace "checkpoint A: i=" & i
```

> 💡 Use prefixos consistentes (`[OK ]`, `[ERR]`, `[!!!]`, `>>> FASE X`) para facilitar `grep` posterior nos `.etl`.

### 2. Log em arquivo — contorna limite ~1024 chars do MsgBox

**Sintoma:** `MsgBox` trunca textos longos no Windows moderno (a partir de ~1024 chars). Setup_Studio.vbs com 50+ FASES gera log de 5000+ chars — MsgBox corta.

**Pattern canônico:**

```vb
Dim g_log : g_log = ""
Dim g_ok, g_err
g_ok = 0 : g_err = 0

' ... ao longo do código:
g_log = g_log & "  [OK] DataServer Dados criado" & vbCrLf : g_ok = g_ok + 1
g_log = g_log & "  [ERR] CreateFile falhou: " & Err.Description & vbCrLf : g_err = g_err + 1

' ... no fim:
Dim fso, ts
Set fso = CreateObject("Scripting.FileSystemObject")
If Not fso.FolderExists("C:\Temp") Then fso.CreateFolder "C:\Temp"
Set ts = fso.CreateTextFile("C:\Temp\Setup_X.log", True)
ts.Write g_log
ts.Close

' MsgBox curto + path do log completo:
If g_err > 0 Then
    MsgBox "Setup CONCLUIDO COM ERROS (" & g_err & "). Veja C:\Temp\Setup_X.log", vbExclamation
Else
    MsgBox "Setup OK! " & g_ok & " operacoes. Log: C:\Temp\Setup_X.log", vbInformation
End If
```

**Helper VBScript para escrever logs:** use `FileSystemObject.CreateTextFile(path, overwrite)` + `.Write(text)` + `.Close`. Cria pasta `C:\Temp` se não existir.

### 3. `On Error Resume Next` + `Err.Clear` — error accumulation

> 🔴 **RESSALVA (runtime/eventos) — NÃO ligue o OERN reflexivamente.** O `On Error Resume Next` tem um **contrato**: só vale se você checar `Err.Number` **IMEDIATAMENTE** após cada operação de risco (e tratar/logar). Sem essa checagem, ele **engole os erros de diagnóstico** e transforma falhas reais em no-ops silenciosos — ex.: um `Click` que cria/configura um objeto falha com `'caminho de objeto inválido' (80004005)`, mas com um OERN "cobrindo" o script inteiro o botão simplesmente **não faz nada** e você fica sem pista do porquê. No script de evento, a **caixa de erro do Elipse (linha + mensagem + HRESULT) é o melhor diagnóstico** — não a esconda.
>
> | Contexto | Recomendação |
> |----------|--------------|
> | **Evento simples** (Click de botão, `OnPreShow`…) que faz 1-2 coisas | **Sem OERN** — deixe o erro estourar. OU envolva **só** a linha de risco com OERN + `If Err.Number <> 0 Then MsgBox …` logo em seguida. |
> | **Installer multi-fase** (`Setup.vbs`, CustomConfig) que NÃO pode abortar na 1ª falha | OERN no topo **+ checagem `Err.Number` por operação + log acumulado** (padrão abaixo). É a **exceção**, não a regra. |
>
> **Regra de bolso:** se você não vai checar `Err.Number` logo depois, **não ligue o OERN**. OERN sem checagem ≠ "robustez" — é falha invisível.

**Padrão para Setup scripts que NÃO devem abortar no 1º erro** (com checagem por operação):

```vb
On Error Resume Next   ' no topo do script

Set obj = Nothing      ' falhando o GetObject, obj fica Nothing — com Empty, o "Is Nothing" daria erro (e entraria no Then)
Set obj = Application.GetObject("DataServer1.Tag1")
If Err.Number <> 0 Or obj Is Nothing Then
    g_log = g_log & "  [ERR] DataServer1.Tag1 nao encontrado: " & Err.Description & vbCrLf
    g_err = g_err + 1
    Err.Clear   ' ⚠ CRITICO — sem isso, o próximo If Err.Number <> 0 ainda vê o erro anterior
Else
    obj.Value = 42
    If Err.Number <> 0 Then
        g_log = g_log & "  [ERR] Write Tag1.Value: " & Err.Description & vbCrLf
        g_err = g_err + 1
        Err.Clear
    Else
        g_log = g_log & "  [OK] Tag1.Value = 42" & vbCrLf : g_ok = g_ok + 1
    End If
End If
```

**Regra de ouro:** **sempre `Err.Clear` após testar `Err.Number`**. Sem isso, erros "vazam" para checks seguintes e você fica perseguindo bugs fantasmas.

**Pattern Set + Err.Clear combinados (idempotente):**

```vb
Set obj = Nothing : Err.Clear           ' reset estado
Set obj = Application.GetObject(...)    ' tentar
If obj Is Nothing Then
    Err.Clear                            ' limpar antes de tentar AddObject
    Set obj = parent.AddObject(...)
End If
If Not obj Is Nothing Then
    ' configurar obj
End If
```

#### 🔴 O OERN não só esconde o erro — ele DESVIA O FLUXO

✅ Medido no motor VBScript (`cscript`, o mesmo do E3) e no Power 7.0.664. Sob `On Error Resume Next`, a
"próxima instrução" depois de um erro pode ser **dentro** de um bloco que não devia rodar:

| Construção | O que acontece quando dá erro | Consequência |
|---|---|---|
| `For Each ch In x` com `x` **não enumerável** | **entra no corpo UMA vez com `ch = Empty`** (Err 9 ou 438) | um percurso recursivo que desce em `ch` repete o `For Each` sobre `Empty` sem fim e **esgota a pilha** — o E3Studio fecha sem caixa de erro de script |
| `If <condição que dá erro> Then` | **entra no `Then`** (Err 438) | o ramo "verdadeiro" roda com a condição nunca avaliada |
| erro dentro de uma `Sub` **sem** OERN próprio | a `Sub` **para ali, em silêncio**, e o chamador recebe o `Err` | o resto da `Sub` não roda e nada avisa |

**Regras:**
- **Escopo curto.** Ligue o OERN em volta da operação de risco e leia `Err.Number` **na linha seguinte**. Em evento simples, prefira deixar o erro estourar (tabela acima).
- **Laço sob OERN:** `Err.Clear` antes do `For Each` e `If Err.Number <> 0 Then Exit For` na **primeira linha** do corpo. Se o item pode não ser objeto: `If Not IsObject(x) Then Exit Sub`.
- **Recursão** (percorrer árvore de objetos, modelo elétrico, Organizer): além das guardas do laço, ponha **limite de profundidade** e **visitados por ID**. Um ciclo sem guarda não dá erro de script: esgota a pilha e fecha o Studio.
- **Condição que pode falhar:** calcule-a numa variável, cheque o `Err` e **só então** faça o `If`.
- No Power, o modelo elétrico tem itens que **não são coleção** — ver `elipse-power` (*item do modelo que não enumera*).

### 4. XQuery `outErrors` byref

A função global `XQuery(ContextObject, strQuery, outError)` retorna `""` (string vazia) em caso de erro. Mensagens detalhadas vão para o 3º parâmetro **byref**:

```vb
Dim xml, errs
errs = Empty   ' Variant — receber via byref
xml = XQuery(Application.GetObject("Dados"), xqScript, errs)

If Len(xml) = 0 Then
    Application.Trace "[XQ-ERR] " & CStr(errs)
    ' Mensagens típicas em errs:
    '   "[Error] Line 3 column 4: variable/property '$Type' not found"
    '   "[Error] Line 5 column 1: @vbscript must be the first statement"
    '   "@recurse outside @foreach"
    '   "Multiple xml root elements"
Else
    ' usar xml
End If
```

> ⚠️ Se omitir `outErrors`, `XQuery()` **dispara erro VBScript** em vez de retornar string vazia. Sempre passe um `Variant` byref para conseguir tratar.

Ver [`elipse-xquery`](../elipse-xquery/SKILL.md) → "Tabela de erros" para lista completa de mensagens.

### 5. eeLogs `.etl` (Event Trace Log)

Quando o Studio não está aberto / o Server está rodando sem UI, **todos os `Application.Trace`, eventos do sistema e erros internos** vão para arquivos binários `.etl` em:

```
C:\Users\<user>\AppData\Local\Elipse Software\Elipse E3\eeLogs\
└── (vários .etl com timestamps)
```

**Como ler:**
1. Decodifique o `.etl` para `.log` texto com o **`eeLogExport`** do Elipse Event Log: `eeLogExport -s "<arquivo.etl>" -d <pasta> -qn` (saída `ProcessedEvents.log`; o `-qn` evita a janela).
2. Filtrar por:
   - `Application.Trace` que você escreveu (prefixos custom como `>>> FASE` ou `[OK ]`)
   - Erros do Server (categorias `E3Server`, `Driver`, `Storage`)
   - Performance (tempos de operação, latências)
   - Licença HASP, hot-standby, OPC UA
3. Analise o `.log` exportado: erros, performance, licenças.

Exemplo de uso (já no Claude):

> "Analise o arquivo `C:\Users\<user>\AppData\Local\Elipse Software\Elipse E3\eeLogs\E3Server_2026-06-08.etl` — quero ver os Traces meu da FASE 2 do Setup_Studio."

---

## ⚙️ `/runscript` headless: "não roda e não loga" — NÃO é limite de tamanho de Sub

**Mito desfeito empiricamente (Power/Water 7.0.552, 2026-06-30):** o `/runscript` **não tem limite de tamanho de procedimento nem de módulo**. Testado e RODOU: um único `Sub` de **208 KB / 16.000 statements**; 78 KB num Sub; UTF-8 **sem BOM** com acentos; **17 continuações `_`** numa instrução. O E3 entrega o arquivo inteiro ao motor VBScript como um único módulo, sem validar tamanho; **não há limite imposto pelo E3** (o limite clássico de ~64 KB/procedimento do VBScript NÃO apareceu — passou de 200 KB). Então, se um `/runscript /SILENT` "sai sem rodar e sem log", **NÃO fatie o script achando que é "limite de Sub"**. Investigue nesta ordem:

1. **Outro E3Studio aberto NÃO é a causa.** Mesmo com outra instância do Studio aberta (parada num script ou numa caixa de startup), um novo `/runscript "x.vbs:StudioMain" /SILENT` roda o script e sai normalmente. Encerrar as instâncias `E3Studio` que sobraram de execuções anteriores é higiene (se houver OUTRA sessão usando o Studio na mesma máquina, encerre só o PID do seu `Start-Process -PassThru`), não diagnóstico — siga para os itens 2–4.
2. **Erro de compilação genuíno escondido pelo `/SILENT`.** Em silent o engine **suprime a caixa de erro de compilação**, então o módulo não roda e parece "mudo". **Pré-valide a sintaxe com o WSH ANTES:** `cscript //Nologo seu.vbs` — com a `Sub StudioMain` sem chamada top-level, o WSH só compila e sai: `ExitCode≠0` + nº da linha = sintaxe inválida; `ExitCode=0` = sintaxe OK, o problema é outro (vá aos itens 3/4).
3. 🔴🔴 **A Sub de entrada não foi passada.** A partir do **7.0.627** `/runscript "x.vbs"` **sem** `:StudioMain` roda só o código global: a Sub **não é chamada**, exit **0**, nenhum log (verificado no Power 7.0.642 x64/x86). Indício: a janela de Scripts em Execução mostra `(código global)` em vez de `(Sub StudioMain)`. Até 7.0.626 a omissão caía em `StudioMain`. **Passe sempre `"x.vbs:StudioMain"`** — vale em todo build. Ver [`elipse-studio`](../elipse-studio/SKILL.md) §1.
4. **Olhe o log CERTO.** A falha do `/runscript` é registrada no **`.etl` (eeLogs)** do E3 — **não** no arquivo FSO do seu próprio script (que nunca rodou). Olhar só o log do script dá a falsa impressão de "nada aconteceu". Veja o `.etl` (seção eeLogs acima).

> ⚠️ Causa rara à parte: **dupla codificação** (reeditar um `.vbs` que já estava em UTF-16 salvando UTF-16-sobre-UTF-16) inutiliza o arquivo todo → compilação muda. Encoding seguro: **UTF-16 LE com BOM**. UTF-8 **sem** BOM o E3 lê como cp1252 — acentos em comentário/string não quebram a sintaxe (testado), mas prefira o BOM.

---

## Script longo no Studio: progresso na própria janela — e o botão **Abortar**

**A janela "Scripts em Execução" e `SetScriptProgress`/`BlockScriptWindow` existem a partir do 7.0.618; o
contrato da janela descrito aqui vale a partir do 7.0.653.** Sondagem: `SetScriptProgress` dá `438` no Power 7.0.617 e `Err=0` no Power 7.0.618 x64.
**Até o 7.0.617 (e com `BlockScriptWindow` ligado) vale o que está escrito no resto desta skill:** script
longo deixa o Studio com "(Não Está Respondendo)", sem retorno nenhum, e o único canal de progresso é o log em
arquivo (FSO) ou o `Application.Trace`.

**O que muda.** Depois de ~2 s de script, o Studio levanta a janela **"Scripts em Execução"** com a origem do
script, a **Sub/linha corrente**, o tempo decorrido e uma linha de estado — e o Studio **deixa de ser marcado
como "(Não Está Respondendo)"**. Ou seja, a pergunta "isto está trabalhando ou travou?" passa a ter resposta
sem instrumentar nada.

🔑 **Você pode ABORTAR o script pela janela, sem matar o processo** — `Esc`, `Espaço`, `Enter` ou o botão
`Abortar` matam o script em ~0,3 s; o `X`/`Alt+F4` pergunta antes, na própria janela (a pergunta expira em
10 s). O script abortado mostra **"Script Abortado"** em vez de `Erro de Script ... 80004004`, e em `/SILENT` a
caixa é suprimida. **Isso substitui o Gerenciador de Tarefas** no laço infinito / script que não termina: o
processo continua vivo, o Domínio aberto sobrevive e você lê o log do que já rodou. A janela não arma a
pergunta enquanto o script está parado numa caixa dele (`MsgBox`) — responda a caixa primeiro.

⚠️ **"Parou" pode ser um diálogo esperando resposta.** Diálogo aberto pelo script (MsgBox, assistente,
seletor de arquivo, diálogos de `SyncDataObjects`/`ImportToScreen` com `Quiet=False`) nasce por cima da janela,
que mostra *"O script está aguardando resposta do usuário."* com o `Abortar` desabilitado. **Até o 7.0.652** os
diálogos de Sync/Import podiam nascer **atrás** da janela: mova a janela antes de concluir que o script não responde.

**Publicar o próprio progresso** (substitui o log em arquivo feito só para "ver que avançou"):

```vb
' em /runscript: Sub auxiliar. Em evento (CustomConfig/Click), inline — sem declarar Sub.
Sub Prog(t)
  If gTemProg Then Application.SetScriptProgress t   ' "" limpa a linha
End Sub
```

🔴 **Sonde a capacidade UMA vez e degrade** (`On Error Resume Next` + `Err.Number = 0`): build sem o recurso
(até o 7.0.617) responde **438**, e os dois métodos são **só do Studio** — no Viewer, o mesmo `438`. `Application.BlockScriptWindow`
desliga a janela até os scripts terminarem (e aí `SetScriptProgress` vira no-op silencioso).

📖 Contrato completo, tabela de linhas da janela e numeração das picks: **`elipse-studio`, seção 8**.

### Qual script/pick e qual linha deu erro (evento com vários scripts)

Os scripts/picks de um mesmo evento rodam como **um `Sub` só**. A partir do **7.0.702**:

- **Erro em execução:** a caixa mostra `<objeto>_<evento> (script/pick N)` e o log `Script error on
  '<objeto>_<evento>' pick N line L`. `N` é a posição do item na lista do evento (picks prontas contam) e `L` é a
  linha do editor, com o cabeçalho da `Sub` como linha 1. Evento com um script só: sem número.
- **Antes de rodar:** o Verificar Domínio, o Alt+F7 e o Ctrl+Alt+F7 compilam os scripts juntos e já acusam o `Dim`
  repetido entre picks. O **F7** compila só o script selecionado e não vê esse erro.

⚠️ **Até o 7.0.701** a linha informada é a do **texto mesclado** e não bate com nenhuma pick a partir do 1º `End Sub`
do 1º script. Nesses builds, não procure a linha ao pé da letra: isole com `Application.Trace` em cada pick, ou junte
os scripts num só. "Verificação sem erros, mas falha ao ativar" num evento com várias picks = suspeite de nome
declarado em duas delas.

---

## 🔍 Padrão "Debug-by-Inspection" — ANTES de chutar fixes

> Quando 2-3 hipóteses falharem, **pare de chutar** e abra o painel de Propriedades do objeto no Studio. **Ver os valores reais** revela coisas que a doc não cobre.

### Workflow recomendado

```
HIPÓTESE 1: "deve ser FillStyle"
  → mudo o código → testo → continua errado
HIPÓTESE 2: "deve ser BackgroundColor não BackColor"
  → mudo → testo → continua errado
HIPÓTESE 3: "deve ser Font.Color"
  → mudo → testo → continua errado

🛑 PARE. Ative o modo inspeção:

1. Abrir a Tela / objeto no Studio editor (design-time, NÃO Viewer)
2. Selecionar o objeto problemático (clicar nele)
3. Olhar o painel "Propriedades" à direita
4. Listar TODAS as propriedades visíveis (Aparência, Borda, Comportamento, etc.)
5. Comparar com o que você está setando no script
6. Procurar a propriedade que COMBINA visualmente com o que você quer
```

🆕 **A mesma inspeção por script, sem abrir o Studio (≥ 7.0.669):**
`Application.EnumMembers(obj, 1, True, True)` devolve **todas** as propriedades do objeto, com nome, tipo, flags e o
valor atual (`p.Value`) — também em execução (Servidor e Viewer) e em objeto que não é do E3. Despeje no
`Application.Trace` e compare com o que o script está setando. Receita, filtros e erros em
[`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) § *Application.EnumMembers*. Duas armadilhas: sem `True, True` o `Value`
de um `DemoTag` **não aparece** (é *nonbrowsable*), e no Viewer um objeto do Servidor volta como **vetor vazio**
(rode a inspeção no Servidor).

### Exemplo: "DrawString invisível"

| Hipótese | Reality |
|----------|---------|
| `obj.Caption = "X"` mostra texto | ❌ Caption não existe — propriedade real é **`Value`** |
| `obj.ForegroundColor = white` colore o texto | ❌ — propriedade real é **`TextColor`** |
| `obj.Font.Color = white` colore o texto | ❌ — mesma resposta |

O painel de Propriedades mostra as duas causas na hora: `Value` com o texto padrão e `TextColor: 0,0,0` (preto).

### Heurística "limite de chutes"

| Tentativas | Ação |
|-----------|------|
| 1ª falha | Tente outra hipótese baseada em doc |
| 2ª falha | Tente OUTRA hipótese baseada em padrões análogos |
| 3ª falha | **PARE de chutar**. Solicite inspeção do painel real |

> 🔗 Skill autoridade pra valores REAIS de propriedades visuais: [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) → Gotcha #0 (DrawString.Value + TextColor) e #1 (Tela BackgroundColor + FillStyle=11).

---

## ⚙️ Iteração de Setup_Studio.vbs no XControl carrier

**Armadilha comum:** editar o `.vbs` no disco **NÃO** atualiza o código dentro do XControl carrier.

```
Setup_Studio.vbs (em disco)              XControl XSetupStudio.CustomConfig (no .lib)
  ├── editado em 14:30                     ├── conteúdo de 14:15 (versão antiga)
  └── timestamp 14:30                      └── não muda automaticamente!
```

### Workflow correto para iterar

1. Abrir `Setup_Studio.vbs` no disco no Notepad/VS Code
2. **Editar** (suas correções)
3. **Salvar**
4. **Ctrl+A → Ctrl+C** (copiar TUDO)
5. No Studio: abrir o XControl → aba Scripts → evento `CustomConfig`
6. **Ctrl+A → Del → Ctrl+V** (substituir todo o código)
7. **Ctrl+Shift+S** ← **CRÍTICO** — salva o XControl
8. (opcional) Ctrl+Shift+L para registrar libs
9. Botão direito na instância → **Configurar** ← dispara o novo código

**Como saber se a versão certa rodou:** colocar um `Application.Trace "VERSION 2026-06-08 14:30"` no topo do `.vbs`, e procurar no eeLog se aparece. Se não aparece, é porque o XControl ainda tem a versão antiga.

> ⚠️ Outras coisas que NÃO atualizam o XControl automaticamente: salvar o `.vbs` em disco, recarregar o projeto sem re-pastear o código. **Sempre re-paste após editar.**

### 🆕 Padrão 2026-06-09 — mini-script + carrier NOVO p/ mudanças incrementais

**Validado empiricamente (adição de E3Alarm a um projeto pronto):** depois que o Setup_Studio.vbs principal já rodou uma vez (criou todo o projeto) e o carrier original foi descartado, **re-rodar o `.vbs` editado costuma falhar silenciosamente** — usuário cria novo XSetupStudio mas paste vai com falha, ou re-usa carrier velho cacheado.

**Solução robusta** quando precisa adicionar **UM objeto** a um projeto existente:

1. **Não tente re-rodar o Setup principal.** Em vez disso:
2. **Criar um `Setup_<Coisa>.vbs` MINI focado** — só faz a coisa nova (~30-80 linhas)
3. **Carrier NOVO com nome diferente:** `XAdd<Coisa>` (não reutilizar `XSetupStudio` antigo)
4. **Cole o body do mini-script** (entre marcadores BEGIN_BODY/END_BODY)
5. Salvar + Registrar libs + Drop instância + Configurar
6. **MsgBox confirma** com lista de [OK]'s explícita

**Por que funciona:**
- Mini-script = MsgBox cabe inteiro (sem truncar a 1024 chars)
- Carrier novo = zero cache, paste fresco garantido
- Pré-flight checks explícitos no início (`If TelaPrincipal Is Nothing Then ... Exit Sub`) — falha cedo e claro
- Idempotente: detecta objeto existente e reutiliza

**Anti-pattern:** "vou só re-rodar o Setup_Studio.vbs principal pra adicionar uma coisinha" — provavelmente vai falhar silenciosamente. **Use mini-script.**

**Exemplo canônico:** um `Setup_E3Alarm.vbs` (70 linhas, adiciona apenas o E3Alarm full-width na TelaPrincipal de um projeto já existente).

---

## 📋 Tabela de códigos de erro mais comuns

Capturados via `Err.Number` ou `Err.Description`. Use `Hex(Err.Number)` para casar com a coluna abaixo.

| Código | Hex | Descrição típica | Causa | Skill p/ solução |
|--------|-----|------------------|-------|------------------|
| `-2147467259` | `0x80004005` | "Classe X é inválida ou não está disponível" | ClassName **não existe** no registry COM | `elipse-project-installer` (ClassName table) |
| `-2147024809` | `0x80070057` | "Classe X não é válida para os métodos CreateFile ou ListFiles" | Classe RECONHECIDA mas **não é file-level** (ex: AppXQuery) — use `parent.AddObject` | `elipse-xquery`, `elipse-elipsex-xcontrol` |
| `-2147418088` | `0x8004F018` | (sem msg textual no IDE) | Reconhecido mas **rejeitado** p/ `.prj` (ex: Panel.XControl em CreateFile) | `elipse-elipsex-xcontrol` (GUI-only) |
| `438` | `0x1B6` | "Object doesn't support this property or method" | Chamou prop/método que **não existe** no objeto (ex: `Application.XQuery` — nome errado) ou contexto errado (`Application.LoadReport` em Studio **até 7.0.580** — a partir do 7.0.581 existe no Studio, contrato fechado no 7.0.654) | `elipse-xquery`, `elipse-e3report` |
| `800A03EA` | `0x800A03EA` | "Erro de sintaxe" | **`Sub` aninhado** dentro de CustomConfig (Case A foi quebrada). Tirar Sub/Function helpers do script de evento | `creating-scripts-by-scripts` |
| `800A03EE` | `0x800A03EE` | "Expected ')'" | Aspas, parênteses ou strings mal-fechadas no VBScript | — |
| `800A01CE` | `0x800A01CE` | "Object doesn't support this property or method" | Igual `0x1B6`, contexto diferente. Verifique TypeName(obj) e a doc da skill correspondente | — |
| `0x80030050` | `STG_E_FILEALREADYEXISTS` | "Não foi possível criar o projeto X" | Domínio já tem outra referência a esse `.prj` em outro caminho — duplicatas no Dom | `elipse-project-installer` |

**Como ler erro hex no script:**
```vb
On Error Resume Next
Application.CreateFile prj, "Panel.XControl", "Foo", , False, False
If Err.Number <> 0 Then
    g_log = g_log & "  [ERR] CreateFile XControl: " & Err.Description & _
            " [#" & Err.Number & " / 0x" & Hex(Err.Number) & "]" & vbCrLf
    Err.Clear
End If
```

---

## 🧰 Pre-flight check com abort claro

**Padrão usado nos scripts de Setup:** detectar pré-requisitos faltantes **antes** de iniciar e abortar com mensagem clara.

```vb
On Error Resume Next

Dim faltam : faltam = ""
' 🔴 Sob OERN, NUNCA "If Application.GetObject(x) Is Nothing Then": se a condição der erro, o OERN
'    ENTRA no Then; e o VBScript não faz curto-circuito ("o Is Nothing Or o.Count = 0" avalia o .Count
'    mesmo com o Nothing). Capture em variável (Set o = Nothing antes), leia o Err, e só então decida.
Dim o, e

' Checkpoint 1: FrameSet manual
Set o = Nothing : Set o = Application.GetObject("FramesPrincipal")
e = Err.Number : Err.Clear
If e <> 0 Or o Is Nothing Then
    faltam = faltam & "- FrameSet 'FramesPrincipal' (criar via GUI Studio: Inserir → Quadro)" & vbCrLf
End If

' Checkpoint 2: Lib externa registrada
Set o = Nothing : Set o = Application.GetObject("MinhaLib.XMotor")
e = Err.Number : Err.Clear
If e <> 0 Or o Is Nothing Then
    faltam = faltam & "- XControl LibMotores.XMotor (registrar a .lib + Ctrl+Shift+L)" & vbCrLf
End If

' Checkpoint 3: Admin do Domínio
Dim secUsers, nUsers : nUsers = -1
Set secUsers = Nothing
Set secUsers = Application.GetObject("[?Server].Security.Users")
If Err.Number = 0 And Not (secUsers Is Nothing) Then nUsers = secUsers.Count
If Err.Number <> 0 Then nUsers = -1
Err.Clear
If nUsers <= 0 Then
    faltam = faltam & "- 1 admin no Dominio (Studio → Arquivo → Usuarios)" & vbCrLf
End If

If faltam <> "" Then
    Dim msg
    msg = "ABORTADO — Pre-flight check falhou. Crie os pre-requisitos via GUI antes de re-rodar:" & vbCrLf & vbCrLf & faltam
    ' Gravar log em arquivo (caso a lista seja longa):
    Dim fsoP, tsP
    Set fsoP = CreateObject("Scripting.FileSystemObject")
    If Not fsoP.FolderExists("C:\Temp") Then fsoP.CreateFolder "C:\Temp"
    Set tsP = fsoP.CreateTextFile("C:\Temp\Setup_PreFlightFail.log", True)
    tsP.Write msg : tsP.Close
    MsgBox msg, vbCritical, "Setup - Pre-flight check"
    Exit Sub   ' ⚠ CRITICO sem isso o script continua e cria estado parcial
End If
```

> 💡 **Lição custosa:** num primeiro draft de um script de Setup, esqueci o `Exit Sub` após o `MsgBox vbCritical`. O script continuou rodando **depois** do aviso de pre-flight failure → criou estado parcial (Telas sem Viewer1 configurado). **Sempre `Exit Sub` após pre-flight abort.**

---

## 📝 Workflow consolidado de debugging

Quando algo dá errado, siga em ordem:

1. **Compilação OK?** Janela "Compilação do(s) Script(s)" do Studio (View → Erros). Se erro vermelho → ler msg literal, casar com a tabela acima.

2. **Adicionar Trace nos checkpoints** críticos:
   ```vb
   Application.Trace ">>> ENTROU no BtnSalvar.Click"
   Application.Trace "  Tag.Value=" & dados.Nivel1.Value
   ```

3. **Rodar (F9)** e olhar onde os Traces aparecem (Studio Output OU eeLog).

4. **Se Trace não aparece** onde esperado → o código não chegou lá. Adicionar mais Traces antes/depois para isolar.

5. **Se resultado visual está errado** (Telas/objetos com aparência inesperada) → **DEBUG-BY-INSPECTION**: abrir painel de Propriedades real, ver os valores, comparar com o que o script seta.

6. **Se Setup_Studio.vbs grande não termina** → usar log em arquivo (não MsgBox), revisar `C:\Temp\Setup_X.log` linha por linha.

7. **Se XQuery falha** → passar `outErrors` byref e ler mensagem.

8. **Se `.vbs` editado não roda atualizado** → você NÃO re-pasted o código no XControl carrier. Voltar para o "Workflow correto para iterar".

9. **Se ainda assim não conseguir** → exportar o `.etl` do eeLogs com o `eeLogExport` e analisar o `.log` (erros do Server, performance, licença).

