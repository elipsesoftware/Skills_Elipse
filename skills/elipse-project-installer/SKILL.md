---
name: elipse-project-installer
description: >
  ORCHESTRATION PATTERN p/ CRIAR/instalar aplicacoes Elipse Power/Water/E3 por
  script (VBS) — NAO e object API ref. CustomConfig dual context (Studio+Viewer),
  CreatePRJ/CreateFile/CreateFolder/AddObject/CreateLink/AddScript, idempotencia,
  error accumulation. VBS > CSV. **Path D = /runscript headless (SEM XControl): o
  PROPRIO script CRIA ou ABRE o Dominio via Application.CreateDomain / OpenDomain /
  CloseDomain (7.0.548+). Ao criar um app por script o DEFAULT e criar o Dominio
  JUNTO — NAO peca um Dominio ao usuario.** Path A Studio-only / B Viewer-only / C
  hibrido (checkpoints GUI-only). Combine com as skills especializadas (tags, hist,
  alarms, screen-objects, io-drivers, security, creating-scripts-by-scripts, etc). Triggers:
  "criar aplicacao por script", "/runscript", "CreateDomain", "OpenDomain",
  "headless", "instalador", "Setup.vbs", "CustomConfig",
  "CreatePRJ", "AddObject", "Path C hibrido", "Path D", "path com espaço aspas",
  "arquivo-bandeira", "mudou por fora",
  "App Paths E3Studio.exe", "Bin Bin32 x86 x64".
---

# Elipse Project Installer Pattern

> 🔴🔴 **Nunca invente nada: sempre confira e utilize as skills de criação de aplicações. Se ainda assim houver
> dúvida, aí sim pergunte. O guia são as skills!**
>
> Antes de escrever um nome de objeto, propriedade, método ou valor, confira na skill. Antes de perguntar ao
> usuário, procure a resposta nas skills (hub → produto → especializada): o que elas já decidem não se pergunta.

This skill captures a battle-tested pattern for **one-shot installer scripts** in Elipse Power: a single VBS file that, when triggered from a temporary XControl's `CustomConfig` event, programmatically builds the entire data model and wires up scripts on existing screen objects. The pattern is idempotent (safe to re-run), self-reporting (final MsgBox with OK/Warn/Error counts), and resilient (`On Error Resume Next` everywhere, accumulating errors instead of aborting).

> **Companion skills:** [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) for `AddScript`/`AddObject`/`CreateLink` API reference, [`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md) for bulk CSV pre-loading **when truly needed** (see priority order below).

> 🟢 **Criando um app por `/runscript` (linha de comando, headless)? VOCÊ (o script) cria o Domínio — NÃO peça um Domínio ao usuário.** Desde o **7.0.548** o próprio VBS cria/abre/fecha o Domínio: `Application.CreateDomain` (do zero) ou `Application.OpenDomain` (existente) → editar → `SaveAll` → `CloseDomain`. **Caminho-feliz ao montar um app por script = criar o Domínio JUNTO** (com Domínio carregado o `GetObject` de top-level resolve e tudo persiste). Não assuma que precisa de um Domínio pronto nem pergunte ao usuário. Detalhe e esqueleto na seção **Path D** (mais abaixo nesta skill, callout "🟢 CAMINHO FELIZ"). Domain-less é **exceção consciente** — se usar, avise o que NÃO funciona (`GetObject` de top-level falha; objetos caem no "último Domínio ativo").

---

## 🚨 PRIORITY ORDER — VBS first, CSV as last resort

**Para qualquer demanda de criar Telas, Viewer, Pastas de Dados, Tags, Scripts, ou qualquer outro objeto Elipse:**

| Prioridade | Método | Quando usar |
|------------|--------|-------------|
| **1️⃣ PRIMEIRO — máx. automação** | **`/runscript` headless** (Path D) — o **próprio script cria o Domínio** (`Application.CreateDomain`, ≥7.0.548) e monta TUDO (`CreateFile`/`AddObject`/`CreateLink`/`AddScript`), sem abrir o Studio | **1ª escolha ao criar app/objetos do zero.** Zero passo manual; reproduzível; serve CI / instalador / geração em lote. NÃO peça um Domínio ao usuário. |
| **2️⃣ DEPOIS** | **VBS via CustomConfig** (esta skill) — o MESMO VBS disparado por um carrier num projeto/XControl já aberto (Path A/C) | Quando o contexto **já é** um projeto aberto, ou há **checkpoint GUI inevitável** (híbrido). Também 100% via script, idempotente, rastreável. |
| **3️⃣ ÚLTIMO RECURSO** | **CSV import** ([`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md)) | Apenas se: (a) centenas/milhares de objetos repetitivos onde gerar VBS ficaria absurdamente longo; (b) usuário já tem planilha pronta; (c) limitação técnica genuína impede o VBS. |

### Por quê VBS-first

- ✅ **Independente de encoding** (CRLF vs LF, UTF-8 com/sem BOM, ANSI)
- ✅ **Independente de separador regional** (`,` no en-US vs `;` no pt-BR — fonte comum de falhas silenciosas)
- ✅ Roda Studio + Viewer no mesmo script → cria containers E filhos numa execução só
- ✅ Idempotente nativo via `If Not exists Then ... End If`
- ✅ Logging passo-a-passo via Trace/MsgBox/FileSystemObject
- ✅ Reaproveita estado intermediário (variáveis `Set obj = ...`)
- ✅ Errors acumulados (não para no primeiro erro)
- ❌ Não exige usuário abrir Studio e fazer "botão direito → Importar" para cada CSV
- ❌ Não exige Excel/LibreOffice instalado para editar templates

### Quando CSV pode fazer sentido (raro)

```
Você tem 800 sinais analógicos vindo de uma planilha do cliente,
todos com a mesma estrutura. Gerar VBS de 800 AddObject seria
prolixo. Aceitável usar CSV NESSE caso específico.

Ainda assim, considere: pode-se ler o XLSX/CSV de dentro do
VBScript via FileSystemObject + loop + AddObject. Isso preserva
os benefícios do VBS-first sem perder a flexibilidade da planilha.
```

---

## ⭐ Two delivery modes — Studio vs Viewer

The same `CustomConfig` event of the same XControl can be triggered from **two different contexts**, and the `Application` object exposes **different APIs** in each:

| Mode | Trigger | `Application` exposes | What you can create |
|------|---------|------------------------|---------------------|
| **Studio (design-time)** | Right-click XControl instance **in Studio editor** of a Screen → **Configurar** | `CreatePRJ`, `CreateFile`, `CreateFolder`, `DeleteFile`, `ListFiles`, `RenameFolder`, `BlockUndo`, `Verify`, `Trace` | **Top-level objects** of a `.prj`: DataServer, Screen, AlarmConfig, DBServer, Hist, Historian, AlarmServer, E3SectionReport, Viewer, drivers, Power objects (FrameSet existe mas NÃO via CreateFile — só GUI) |
| **Viewer (runtime)** | Right-click XControl instance **in running Viewer** → **Configurar** | `GetObject`, `AddObject` (on children), `LoadReport`, `Login`, `Logout`, `GetFrame`, `ShowScreen` | **Children inside containers**: tags inside DataServer, fields inside Hist, AlarmSources inside Area, screen objects inside Screen, links, script picks |

> **Critical naming:** despite the documentation calling these "`IE3StudioApplication`" methods, you invoke them as **`Application.CreateFile(...)`** — **not** `E3StudioApplication.CreateFile(...)`. The `Application` object is the same identifier; it just exposes different methods based on which context fired the script.

### Why this matters

Combining both modes unlocks **fully-automated project creation from a blank `.prj`**:

```
1. User creates empty project: File → New → Standard Application
2. User adds LibSetup.lib library and registers it
3. User adds XSetupCompleto XControl from LibSetup, instances it on a Screen
4. User right-clicks instance IN STUDIO → Configurar
   → Application.CreatePRJ, Application.CreateFile (Studio API) builds containers
5. Same script then uses Application.GetObject + AddObject (runtime API) for children
   → all tags, alarms, fields, links, button scripts created in one shot
6. User saves the project. Done.
```

No more "manually create DataServer, AlarmConfig, DBServer, Hist before running installer."

---

## When to use this pattern

- ✅ Delivering a "single-file installer" to a customer or another engineer
- ✅ Provisioning identical project structure across multiple machines/customers
- ✅ Bootstrap **from a blank `.prj`** (with Studio-mode entry point — see above)
- ✅ Filling in details that CSV import can't handle (scripts, links to user properties)
- ✅ As a post-CSV completion step after bulk-importing screens/tags
- ⚠️ E3SectionReport Sections/controls: GUI-only **up to 7.0.580**; from **7.0.654** (it entered in 7.0.581 and was adjusted up to 7.0.654) they are scriptable in Studio (`Application.LoadReport` + `Sections.Item("Detail").AddItem`) — see `elipse-e3report`. (XControl definitions: see the Path table below — scriptable since 7.0.562.)

---

## 🎯 Padrão "Manual primeiro, depois automação" (assisted workflow)

Quando uma parte do setup envolve APIs que **não estão expostas** (ex: criação de XControl + XProperty, criação de E3SectionReport), em vez de tentar e falhar silenciosamente, use o padrão:

```
1. Script DETECTA o pré-requisito (objeto existe? estrutura OK?)
2. Se FALTA: MsgBox com instruções manuais CLARAS (~30s-1min) + Exit Sub
3. Se OK:    Script roda a automação que sobra
4. Resultado: workflow PREVISÍVEL em 2-3 rodadas, sem chutes
```

### Por que esse padrão é melhor que "probe" (tentar tudo e reportar erros)

| | Probe (tentar e falhar) | Manual primeiro |
|---|---|---|
| Previsibilidade | Baixa — usuário não sabe o que esperar | Alta — instruções claras |
| Mensagens de erro | Técnicas (`Err.Description`) | Acionáveis (passo-a-passo) |
| Iteração | Demanda análise do log | Round-trip natural com o Studio |
| Risco de estado inconsistente | Médio (criação parcial) | Baixo (cada rodada é atômica) |
| UX | Frustrante | Guiado |

### Template do padrão

```vb
Sub XSetup_CustomConfig()
    Dim obj
    
    ' ETAPA 1: detectar pré-requisito
    ' Set obj = Nothing ANTES: se o GetObject falhar, obj fica Nothing; sem isso fica Empty e o
    ' "If obj Is Nothing" abaixo (já sem OERN) estoura erro 424 em vez de mostrar o ajuste manual
    Set obj = Nothing
    On Error Resume Next
    Set obj = Application.GetObject("NomeDoObjetoNecessario")
    Err.Clear
    On Error GoTo 0
    
    If obj Is Nothing Then
        MsgBox _
            "🔧 AJUSTE MANUAL — Passo X de Y (~30s)" & vbCrLf & vbCrLf & _
            "Antes da automação rodar, faça:" & vbCrLf & vbCrLf & _
            "  1. [instrução clara passo 1]" & vbCrLf & _
            "  2. [instrução clara passo 2]" & vbCrLf & _
            "  3. Salve (Ctrl+Shift+S)" & vbCrLf & _
            "  4. Volte aqui e rode CONFIGURAR de novo." & vbCrLf & vbCrLf & _
            "→ Por quê manual? [explicar limitação da API]", _
            vbInformation, "Setup XX — N/M: ajuste manual"
        Exit Sub
    End If
    
    ' ETAPA 2: pré-requisito OK — automação rolar
    ' ... AddObject, CreateLink, etc ...
    
    MsgBox "🎉 Tudo configurado!", vbInformation
End Sub
```

---

## 🔁 Construir em ITERAÇÕES por etapa — rodar, verificar, ajustar

Ao criar uma aplicação por `/runscript`, **não** escreva tudo às cegas para uma rodada única, **nem** abra o Studio
a cada detalhe. O padrão é **um gerador único, idempotente, dividido em etapas**, rodado **etapa a etapa** e
**verificado entre uma rodada e outra**.

**Etapas** (a ordem das skills de produto, ver [`elipse-power`](../elipse-power/SKILL.md) / [`elipse-water`](../elipse-water/SKILL.md)):

1. Domínio, drivers e tags.
2. Modelo no CAD (Power/Water), com layout legível.
3. `SyncDataObjects` (+ `AddDefaultMeasurements` no Power) + `SaveAll` + `ImportToScreen`.
4. `fonte.Tag` das medidas.
5. Complementos: alarmes, Hist, telas extras, `Viewer`/`InitialScreen`, ajustes nas Telas geradas.

**Cada rodada** executa até uma etapa e termina com **verificação**: log por passo, `Chk` de erro e um **dump do
que foi criado** (objetos, contagens, coordenadas); quando há layout (CAD, Telas, posição de equipamentos), também
uma **captura de tela** do resultado. Só então ajuste o gerador e siga para a próxima etapa ou corrija a atual.

**Por quê:**

- O passo 3 entrega símbolos, comandos e Telas. Os complementos precisam ser escritos **depois de ver o que veio**;
  às cegas, você redesenha ou duplica o que o import já trouxe.
- Posicionamento de equipamento, ligações tortas e símbolo fora do lugar só aparecem olhando o resultado.
- Um erro no meio de uma rodada única contamina tudo o que vem depois; por etapa, ele aparece onde nasceu.

**Limites (o que NÃO é iteração):**

- 🔴 **Rodada de SONDA de API é proibida quando a skill responde.** Nome de objeto, propriedade, método, valor:
  confira na skill. Se ainda faltar algo, junte **todas** as dúvidas numa sonda só.
- 🔴 **Nada de uma rodada para cada detalhe trivial.** Itere por etapa ou por correção visível, não por tentativa
  e erro.
- 🔴 **O gerador precisa ser idempotente** (ver *Idempotency rules*): rodar de novo uma etapa não pode duplicar
  objetos.
- ✅ **Fechamento:** ao final, rode o gerador **inteiro, do zero** (Domínio novo), uma vez, e verifique. É a prova
  de que ele reproduz a aplicação sozinho.

### ✅ Verificação em runtime (o que prova e o que engana; medido no Power x86 7.0.699)

- 🔴 **Contagem de objetos não prova que a Tela aparece.** Uma Tela pode passar no dump com dezenas de objetos e sair
  vazia no Viewer: retângulos de fundo fora de ordem cobrem os textos (z-order, ver
  [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)). **Abra cada Tela uma vez já na primeira rodada com Telas** e
  olhe a captura.
- **Qualidade dos tags de fora do Viewer:** `E3DataAccess.E3DataAccessManager` (`Server = "localhost"`, `Connect`,
  `ReadValue(caminho, ts, q, v)`) num `.vbs`, contando o tempo desde o `E3Admin /Start` até cada tag chegar a
  qualidade 192. Use o `cscript` da **mesma arquitetura do produto** (`SysWOW64\cscript.exe` no x86). Ao terminar,
  grave o resultado e encerre o processo do `cscript` **sem chamar `Disconnect`** (a chamada pode não retornar). Gere a
  lista de tags **no próprio gerador** (um arquivo `tag;tipo`), separando os de leitura dos que só recebem escrita, que
  não chegam a 192 por polling.
- **Captura da janela do Viewer:** `CopyFromScreen` do retângulo da janela com `SetProcessDPIAware` antes (sem
  isso o retângulo sai escalado), e só depois de achar a janela **pelo título da aplicação** (espere até ~20 s):
  a primeira janela do processo, logo após abrir, pode ser outra (pequena, ex.: 237 × 50 px).
- 🔴 **Depois de cada rebuild, FECHE o Viewer e abra um novo.** Um Viewer que fica aberto durante `E3Admin /Stop`,
  `/Close`, rebuild e `/Start` reconecta sozinho, mas **segue com as Telas que já tinha carregado** (medido no
  7.0.699); um Viewer novo, no mesmo Domínio, mostra a versão nova. Captura tirada no antigo parece "a correção não
  pegou".
- 🔴 **Captura só com o Viewer em PRIMEIRO PLANO.** `CopyFromScreen` copia o que estiver na tela naquele
  retângulo: sem conferir `GetForegroundWindow() = janela do Viewer`, a captura pode gravar outra janela do usuário,
  inclusive conteúdo privado. Traga o Viewer à frente (`ShowWindow` + `SetForegroundWindow`; de processo em segundo
  plano o Windows recusa, e um toque de ALT por `keybd_event` antes libera) e, se ele não vier, **não capture**. Com a
  sessão do Windows bloqueada a captura sai em branco.
- 🔴 **Elevação:** no 7.0.699 o `E3Studio.exe` e o `E3Viewer.exe` pedem `requireAdministrator` no manifesto; o
  `E3Admin.exe` é `asInvoker`. Com UAC ligado, um processo de automação de integridade média depende da aprovação do
  UAC a cada execução e **não consegue clicar, mandar mensagem nem capturar por `PrintWindow`** num Viewer elevado
  (UIPI); só o `CopyFromScreen`, com a conferência de primeiro plano acima, funciona. A saída limpa é rodar a automação já elevada (terminal
  aberto com "Executar como administrador").
- **Licença:** sem hardkey, o Domínio executado pelo **modo Studio** para depois de **6 horas** e o **modo demo**
  depois de **2 horas** (e só 1 driver); daí o Viewer passa a mostrar `???`. Em teste longo, isso não é defeito da
  aplicação.
- Ao final, **pare só o que você iniciou** (Viewer pelo PID; Domínio com `E3Admin /Stop` e depois `/Close`).
  🔴 **O E3Admin NÃO tem `-Wait`**: `E3Admin /Stop -Wait` abre a caixa modal *"O parâmetro 'Wait' não é uma opção
  válida"* e o script chamador fica esperando. Espere pelo processo (`Start-Process ... -PassThru` +
  `WaitForExit(ms)`) e depois até não haver `E3Run`.

---

## 🧱 Nome de contêiner e PRJ: dois gotchas que só aparecem depois (Power/Water)

Ao gerar a aplicação a partir de um modelo (`SyncDataObjects` + `ImportToScreen`):

- 🔴 **Falta um passo na ordem canônica — no Power, `SyncDataObjects` NÃO deixa a aplicação funcional.** As
  medidas geradas nascem com `StudyInputSource = -1` e **não alimentam o PowerEngine**: o instalador termina
  sem erro, a aplicação parece completa e **todos os estudos elétricos ficam sem entrada**. A ordem correta é
  `cfg.SyncDataObjects False, True` → **`raiz.AddDefaultMeasurements <estudo>`** (≥ `7.0.611`;
  recursivo, idempotente, **só no Power Studio**) → `Application.SaveAll` → `cfg.ImportToScreen`. Detalhe e
  medições em [`elipse-power`](../elipse-power/SKILL.md). *(O Water não tem esse método.)*
- 🔴 **`SyncDataObjects` com AutoCreate cria UM PRJ POR CONTÊINER.** Uma Planta chamada `Pl` produz
  `Pl.prj` ao lado do PRJ principal, e a Tela gerada nasce lá dentro. Se o seu instalador conta arquivos,
  varre o DOMDIR ou empacota o projeto, conte com isso.
- 🔴 **Nome de contêiner longo quebra o acesso à Tela.** A Tela nasce como `Tela_<contêiner>`; passando de
  ~32 caracteres o nome é truncado e `Application.GetObject("Tela_<contêiner>")` passa a falhar com
  `0x80004005` — parece defeito do importador e é só o limite de identificador. Visto com
  `P_SedimentationTankWithScumRemoval`. **Use nomes curtos nos contêineres** (o nome bonito vai no
  `DocString`/`Caption`).

## ⌨️ Atalhos do Studio — `F9` executa, NÃO F5

**Gotcha empírico 2026-06-08** (confirmada via screenshots dos tooltips dos botões da toolbar): no Elipse Power Studio, F5 **NÃO** roda a aplicação. Os atalhos corretos:

| Atalho | Ação |
|--------|------|
| **`F9`** | **Executar Aplicativo** ← USAR para subir o Viewer e testar |
| `Shift+F9` | Executar/Parar Domínio |
| `Ctrl+F9` | Executar/Parar Elipse E3 Viewer |
| `F5` | **Atualizar Domínio** (refresh — apenas recarrega a árvore do projeto, NÃO executa) |
| `Ctrl+Shift+S` | Salvar Tudo |
| `Ctrl+Shift+L` | Registrar Bibliotecas |

**Regra para documentação/instruções:** sempre escrever **"F9 (Executar Aplicativo)"** explicitamente, não só "F5" ou "F9", para evitar confusão com IDEs comuns (VS Code/Visual Studio onde F5 = Run/Debug).

```
✅ "Salvar tudo (Ctrl+Shift+S) → F9 (Executar Aplicativo) → Viewer abre"
❌ "Salvar → F5 → testa" (F5 não executa o app no Elipse!)
```

---

## 🚨 ANTES de qualquer template — armadilhas do CustomConfig

> ⚠️ **PRÉ-REQUISITO OBRIGATÓRIO:** antes de gerar qualquer Setup.vbs, **CARREGUE TAMBÉM a skill [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md)** — ela é a autoridade sobre a estrutura de código em eventos (Case A vs Case B). Sem ela, você vai gerar código que não compila.

### ⚠️ REGRA DEFAULT — Case A inline (NUNCA quebrar sem confirmar)

**Todo template Setup.vbs gerado por esta skill DEVE ser Case A inline** — ou seja:

- ❌ **NÃO declare** `Option Explicit`
- ❌ **NÃO declare** `Sub [N Nome_CustomConfig]() ... End Sub`
- ❌ **NÃO declare** helpers `Sub LogOk(msg)`, `Sub CriarBotao(...)`, `Function ScriptX()`
- ✅ **Inline tudo** — código direto, sem wrappers
- ✅ Use **arrays + loops** para evitar repetição quando houver múltiplas operações similares
- ✅ Use **counters inline** (okN, errN, logTxt) em vez de helpers Log*

**Case B só se o usuário CONFIRMOU explicitamente** que o editor está totalmente vazio. Default: Case A.

### ⚠️ Erro `800A03EA` — não declare `Sub`/`Function` aninhados

O **corpo do `CustomConfig` já é o corpo de um `Sub`** aberto pelo Elipse (auto-wrap). Declarar `Sub Pass(msg)`, `Sub Log(msg)`, `Function Find(x)`, etc. **DENTRO** gera erro de compilação:

```
Script error on "XSetup" line N: Syntax error: Sub Pass(msg)
(Microsoft VBScript compilation error) (error 800A03EA)
Error E00507: Failed to initialize class XSetup: Failed to compile class
```

**Soluções:**
- **Inline tudo** (recomendado pra installer simples) — sem helpers
- **OU** abrir com `Sub [0 XSetup_CustomConfig]()` explícito → daí pode declarar helpers no nível módulo

Skill [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) tem a explicação completa de **Case A (paste body — auto-wrap)** vs **Case B (write full Sub)**.

### ⚠️ APIs INVENTADAS — não use!

| ❌ Inventada (não existe) | ✅ Correta |
|---------------------------|-----------|
| `Screen.OpenScreen "X"` | `Application.GetFrame("_top").OpenScreen "X", 0` (Arg obrigatório) |
| `Screen.Navigate(...)` | `Application.GetFrame(...).OpenScreen(...)` |
| `Application.OpenScreen(...)` | precisa `GetFrame(...)` primeiro |
| `Application.CreatePRJ()` sem argumento | exige nome do PRJ |
| `tela.AddObject "DemoTag"` em runtime Viewer | só funciona em containers permitidos |

Ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) e [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) pra listas completas de APIs reais vs inventadas.

### ⚠️ Confira o nome do evento no editor antes de colar

O editor de CustomConfig em XControl pode mostrar **2 formatos**:
- **Case A** (corpo só): cabeçalho `Sub XSetup_CustomConfig()` fixo na linha 1, `End Sub` fixo no fim → cole **apenas o corpo** (sem `Sub` declaração)
- **Case B** (Sub completo): editor vazio → escreva `Sub XSetup_CustomConfig() ... End Sub` (ou `Sub [N Nome_Evento]() ... End Sub` com índice)

**Olhe o editor antes de pastar.** Se você está em A e cola B, ou vice-versa, o engine reclama. (Detalhe completo em `creating-scripts-by-scripts`.)

---

## The delivery mechanism: XSetup XControl (two paths)

### Path A — Studio-only installer (recommended for greenfield projects)

Triggers `CustomConfig` from the Studio editor. Best for creating a project from scratch.

**Passo-a-passo correto (validado em campo 2026-06-08):**

1. **Organizador → Bibliotecas de Objetos → XControls** → botão direito no nó "XControls" → **Inserir XControl em: Nova Biblioteca** → informar nome da lib: `LibSetup` (cria lib + XControl numa única ação)
2. **Adicionar um DrawRect (retângulo)** ao XControl recém-criado — qualquer elemento visual basta. **Sem isso, a instância na Tela fica invisível e você não consegue clicar com botão direito nela** ⚠️
3. **Renomear o XControl** para `XSetupCompleto` (ou nome equivalente do seu instalador)
4. Aba **Scripts** do XControl → criar Script no evento **`CustomConfig`** → colar o instalador VBS
5. **Salvar** (`Ctrl+Shift+S`)
6. **Registrar bibliotecas** (`Ctrl+Shift+L`) — garante que a lib fica visível ao projeto
7. **Criar Tela temporária** `TelaSetup` no projeto → na área de design, **botão direito → Inserir → selecionar o XControl `XSetupCompleto`**. A instância é criada como `TelaSetup.XSetupCompleto1` (sufixo `1` automático)
8. Na `TelaSetup` (no **editor do Studio**, NÃO Viewer): **botão direito na instância `XSetupCompleto1` → Configurar**
9. Aguardar MsgBox final
10. Após sucesso: salvar tudo, descartar XControl/Tela/Lib temporários

> **The trick:** the "Configurar" menu IS available in the Studio editor (right-click in the design view of a Screen containing an XControl instance with `CustomConfig` script). Most people forget this — they assume Configurar is Viewer-only.

> 💡 **Por que o retângulo é crítico:** sem elemento visual, a instância tem `Width/Height = 0` ou área invisível na Tela. Mesmo aparecendo no Organizador, você não consegue clicar com botão direito nela porque não há nada pra clicar. Um simples `DrawRect 100×100` resolve.

> 💡 **Iterando o script:** se precisar mudar o instalador depois de colar, lembre-se: o `.vbs` em disco e o código DENTRO do XControl são cópias INDEPENDENTES. Editar o `.vbs` não atualiza o XControl — você precisa re-copiar e re-colar no CustomConfig, salvar com `Ctrl+Shift+S`, então disparar `Configurar` novamente.

### Path B — Viewer-only installer (legacy, requires manual container setup)

Triggers `CustomConfig` from the running Viewer. Limited to filling in existing containers.

1. Create XControl as in Path A.
2. **Before** running, the user must manually create top-level containers in Studio: DataServer "Dados", AlarmConfig, DBServer, Hist, Screens.
3. Save, run the application in Viewer.
4. Right-click `XSetup` instance in Viewer → **Configurar**.
5. Script uses only runtime API (`GetObject`, `AddObject` on children, `CreateLink`, `AddScript`).
6. Stop Viewer, save in Studio.

> **Why this works:** runtime changes via `AddObject`/`CreateLink`/`AddScript` **persist** when you save the project in Studio after the run.

### Path C — Hybrid VBS + Manual (recomendado quando o projeto contém componentes GUI-only)

A maioria dos projetos não-triviais **NÃO** é 100% automatizável via Path A — o Elipse tem componentes que **só podem ser criados/configurados via GUI do Studio**. O padrão híbrido resolve isso com 3 fases sequenciais.

#### Quando usar Path C — decision matrix

| Cenário do projeto | Use… |
|--------------------|------|
| Projeto NOVO sem usuários, só Tags/Telas/DBServer/Hist/Alarmes | **Path A** (Studio-only, 100% script) |
| Projeto existente que precisa só de finishing touches | **Path B** (Viewer-only) |
| **Projeto novo COM `[?Server].Security`** (qualquer Login no Setup) | **Path D / script** desde o **7.0.698**: o 1º usuário de Domínio vazio sai por `CreateUser` num script de **runtime** (tag `OnStartRunning` ou botão), desde que seja admin E3 (Type 0, IsAdmin True; senão `0x8004F415`) — ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md). Até o **7.0.697**, **Path C** (bootstrap admin manual + resto script) |
| **Projeto COM ElipseX** (XControl/XObject/XFolder) **SEM** pontos de conexão | **Path D / script** — desde o 7.0.562 a definição é criável por script (`CreateLIB` + `CreateFile` em `.lib` + `def.Properties`) |
| **Projeto COM XControl que tem PONTOS DE CONEXÃO** (terminais) | **Path D / script** desde o **7.0.614**: `def.Slots.AddSlot` + `IsAnchorPoint`/`ConnectTo` criam os terminais por script — ✅ verificado em Power x64 7.0.618. Em builds **< 7.0.614**, **Path C** (slots herdados por duplicação na GUI + resto script; medido no 7.0.579) |
| **Projeto COM E3SectionReport** com layout customizado | **Path D / script** desde o **7.0.654** (entrou no 7.0.581 e foi ajustado até o 7.0.654): `CreateFile` do report + `Application.LoadReport` + `Sections.Item(...).AddItem` e propriedades, no Studio — ver `elipse-e3report`. Em builds **anteriores ao 7.0.654**, **Path C** (arquivo do report + Sections manuais + uso script) |
| **Projeto COM FrameSet** estruturado | **Path C** (FrameSet manual + resto script) |
| Projeto COM permissões granulares (Reconhecer Alarmes etc.) | **Path C** (permissions manuais + resto script) |

Se o seu projeto cai em qualquer linha "manual + script" da tabela → Path C.

#### Os 3 momentos do Path C

```
┌──────────────────────────────────────────────────────────────┐
│  FASE 1 — Operador faz checkpoints MANUAIS (~5 min)         │
│  ─────────────────────────────────────────────              │
│  • Cria admin via Arquivo → Usuários (Security, ≤ 7.0.697)   │
│  • Cria XControl/XObject/XFolder na .lib via GUI             │
│  • Cria E3SectionReport com Sections desenhadas (≤ 7.0.580)  │
│  • Cria FrameSet se necessário                               │
│  • Salva tudo (Ctrl+Shift+S)                                 │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│  FASE 2 — Setup_Studio.vbs PRE-FLIGHT CHECK (~1 s)          │
│  ───────────────────────────────────────────                │
│  Detecta pré-requisitos via GetObject. Se faltar:           │
│  → MsgBox listando EXATAMENTE o que falta + Exit Sub        │
│  Se OK → segue para FASE 3                                   │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│  FASE 3 — Setup_Studio.vbs AUTOMAÇÃO (~30 s)                │
│  ──────────────────────────────────────                     │
│  • Cria DataServer/Tags/Telas/Botões                         │
│  • Instancia XControls em Telas (.AddObject)                 │
│  • AddScript em eventos das instâncias                       │
│  • Configura Hist/Alarms/DBServer                            │
│  • Cria 50+ usuários e grupos via Security API               │
│  • MsgBox final com checklist do que foi feito               │
└──────────────────────────────────────────────────────────────┘
```

#### Checkpoints manuais canônicos (lista exaustiva)

| # | Checkpoint manual | Por que GUI-only | Tempo | Detecção via script |
|---|-------------------|------------------|-------|---------------------|
| 1 | **1º admin do Domínio** — **extinto desde o 7.0.698**: `CreateUser "admin", 0, True, "<nome>", "<senha>"` num script de runtime cria o 1º admin E3 num Domínio sem usuários | Até o **7.0.697**: num Domínio sem usuários `CreateUser` dava `0x80004005` (sem coleção de usuários no servidor) | ~30s (≤ 7.0.697) | `If Application.GetObject("[?Server].Security.Users") Is Nothing Or .Count = 0` |
| 2 | ~~**Definições ElipseX** — só os PONTOS DE CONEXÃO (slots/terminais)~~ **CHECKPOINT EXTINTO** | ~~`CreateFile "Panel.XControl"` rejeitado (`0x8004F018`); sem API p/ AddXProperty~~ → obsoleto desde o **7.0.562**. ~~**Resta GUI-only:** os slots — `def.Slots` → `438` (medido no 7.0.579)~~ → **obsoleto desde o 7.0.614:** `def.Slots.AddSlot` + `IsAnchorPoint`/`ConnectTo` criam os terminais por script (✅ verificado em Power x64 7.0.618). 🕰️ Em builds **< 7.0.614** o checkpoint ainda vale: duplicar pela GUI um XControl que já tenha os slots | ~~~3-10min cada~~ **0** (≥ 7.0.614) | `If Application.GetObject("MinhaLib.XMotor") Is Nothing` |
| 3 | **E3SectionReport Sections + Controls** — **extinto desde o 7.0.654** (entrou no 7.0.581 e foi ajustado até o 7.0.654): `Application.LoadReport` no Studio + `Sections.Item(...).AddItem`/propriedades montam o relatório por script (ver `elipse-e3report`) | Até **7.0.580**: `CreateFile` cria o arquivo, mas não há `Sections` por script nem `LoadReport` no Studio; entre 7.0.581 e 7.0.653 o contrato não está garantido | ~5-15min cada (< 7.0.654) | ≥ 7.0.654: `Set r = Application.LoadReport("Relatorio")` + `r.Sections.Item("Detail").Count`; o relatório não é resolvido por `GetObject` |
| 4 | **Split com 2+ painéis visíveis** (só o `SplitDockPosition`) | `SplitDockPosition` retorna `E_FAIL` (`0x80004005`) para painel novo — ver nota abaixo. **Extinto desde o 7.0.652:** `Divisor.Split(Dock, [Value])` monta o par por script — ver `elipse-frame-viewer-setup`. O checkpoint vale só até o 7.0.651 | ~2min (≤ 7.0.651) | `If Application.GetObject("FrameSetPrincipal") Is Nothing` |
| 5 | **Permissões granulares** ("Reconhecer Alarmes", "Editar Tag", etc.) | Sem API runtime — só Permissions tab do GroupNode na GUI | ~1min/grupo | Não detectável via script — documentar em docs/ |
| 6 | **"Gerar tabela" do Hist** (materializa estrutura no DB) | Sem método VBScript exposto na API oficial — só o botão da aba "Histórico" do Hist em Propriedades | ~30s | Tentar `Application.GetObject("HistName")` + ler `.TableName` não confirma existência da tabela; tem que tentar query e capturar erro |
| 7 | **Config física de driver IO** (Modbus mode RTU/ASCII/TCP, IP, porta, serial, **addressing from 0/1**) | os property-names IOKit EXISTEM (`IO.Ethernet.MainIP/MainPort`, `IO.Type`, `ModiconModbus.ModbusMode`) e podem ser escritos **offline** via `Driver.Write`, mas isso se mostrou **não-confiável via `/runscript`** (setar no `OnStartRunning` do driver não aplicou). NÃO é "sem API" — é "instável por script" | ~3-5min/driver | ler/escrever as props não prova a config; conferir na aba Modbus/Físico do Studio — ver [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) |

#### Template — pre-flight check completo

```vb
' Cole no INÍCIO do Setup_Studio.vbs (após o Dim global, antes da primeira FASE)
On Error Resume Next

Dim faltam, secUsers
faltam = ""

' Checkpoint 1: admin do Domínio (Set ... = Nothing antes: falhando o GetObject, a variável
' fica Nothing e não Empty -- "Empty Is Nothing" dá erro e, sob OERN, entraria no Then)
Dim nUsers : nUsers = -1
Set secUsers = Nothing
Set secUsers = Application.GetObject("[?Server].Security.Users")
If Err.Number = 0 And Not (secUsers Is Nothing) Then nUsers = secUsers.Count
If Err.Number <> 0 Then nUsers = -1
Err.Clear
If nUsers < 0 Then
    faltam = faltam & "- [?Server].Security inacessível (Server parado?)" & vbCrLf
ElseIf nUsers = 0 Then
    ' >= 7.0.698: da para criar o 1o admin E3 por script de runtime em vez de pedir
    faltam = faltam & "- 1º admin: Arquivo → Usuários... → Novo → Administrador" & vbCrLf
End If

' Checkpoint 2: XControls necessários (ajuste a lista para seu projeto)
' 🔴 NÃO escreva "If Application.GetObject(x) Is Nothing Then" sob OERN: se o GetObject der
'    erro, a CONDIÇÃO falha e o OERN ENTRA no Then. Capture em variável, leia o Err, decida.
Dim libsNecessarias, lname, o, e
libsNecessarias = Array("LibMotores.XMotor", "LibTanques.XTanque")
For Each lname In libsNecessarias
    Err.Clear
    Set o = Nothing
    Set o = Application.GetObject(lname)
    e = Err.Number : Err.Clear
    If e <> 0 Or o Is Nothing Then
        faltam = faltam & "- XControl " & lname & " (criar via GUI na .lib)" & vbCrLf
    End If
Next

' Checkpoint 3: Reports (ajuste a lista)
Dim reportsNecessarios, rname
reportsNecessarios = Array("RelatorioVendas", "RelatorioOperacao")
For Each rname In reportsNecessarios
    ' GetObject de report dá Empty se o objeto existe mas é design-time (o Set falha) —
    ' este checkpoint NÃO prova o report; para conferir o conteúdo, abrir no Studio antes
    Err.Clear
    Set o = Nothing
    Set o = Application.GetObject(rname)
    e = Err.Number : Err.Clear
    If e <> 0 Or o Is Nothing Then
        faltam = faltam & "- E3SectionReport " & rname & vbCrLf
    End If
Next

If faltam <> "" Then
    MsgBox "ABORTADO — Crie os pré-requisitos via GUI antes de re-rodar:" & vbCrLf & _
           vbCrLf & faltam & vbCrLf & _
           "Detalhes em docs/checkpoints_manuais.md", _
           vbCritical, "Setup_Studio - Pre-flight check falhou"
    Exit Sub
End If

' Se chegou aqui, todos pré-requisitos OK — segue automação
Application.Trace "[OK] Pre-flight check passou - iniciando automação"
```

#### Padrão de MsgBox de saída (checklist visual)

Ao final do Setup_Studio.vbs, mostre **o que foi automatizado** + **o que ainda exige operação manual** (se houver):

```vb
Dim resumoOk, resumoTodo
resumoOk = "✓ Pré-flight: 1 admin + 2 XControls + 1 Report (manuais OK)" & vbCrLf & _
           "✓ FASE 1: DataServer Dados + 50 tags" & vbCrLf & _
           "✓ FASE 2: 8 Telas com instâncias XMotor" & vbCrLf & _
           "✓ FASE 3: AddScript em 30 botões" & vbCrLf & _
           "✓ FASE 4: 5 grupos + 12 usuários via Security API" & vbCrLf

resumoTodo = "→ Configurar permissão 'Reconhecer Alarmes' no grupo Operacao" & vbCrLf & _
             "  (Studio → Arquivo → Usuários → Grupos → Operacao → Permissões)" & vbCrLf

MsgBox "Setup CONCLUÍDO." & vbCrLf & vbCrLf & _
       "AUTOMATIZADO:" & vbCrLf & resumoOk & vbCrLf & _
       "RESTA MANUAL:" & vbCrLf & resumoTodo, _
       vbInformation, "Setup_Studio - Resumo"
```

#### Por que Path C > 100% manual

| | 100% manual | 100% script (impossível) | **Path C híbrido** |
|---|-------------|--------------------------|---------------------|
| Tempo total | 2-4h | — | 5min manual + 30s script |
| Repetível? | ❌ erro humano | — | ✅ re-rodar Setup OK |
| Documentável? | ⚠️ docs separadas | — | ✅ checklist no MsgBox |
| Version-controllable? | ❌ | — | ✅ `.vbs` + `docs/` no git |

> 🔗 **Cross-refs:** este path combina com [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) (admin manual até o 7.0.697; por script de runtime desde o 7.0.698), [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) (definições manuais + instâncias script), [`elipse-e3report`](../elipse-e3report/SKILL.md) (Sections manuais até 7.0.580, por script a partir do 7.0.654 + `LoadReport` script), [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) (FrameSet manual).

### Path D — linha de comando `/runscript` (NOVO no 7.0 — SEM XControl carrier!)

> 🟢 **Good builds — a partir de qual build dá pra usar (7.0):**
> | Feature | Disponível a partir de |
> |---------|------------------------|
> | `Application.SaveAll()` | **7.0.542** (acusa falha de gravação só a partir do **7.0.631**) |
> | `Application.Exit(...)` | **7.0.545** |
> | linha de comando `/runscript` | **7.0.545** |
> | `Application.LoginUser`/`Login`/`Logout` (Studio) | **7.0.546** |
> | `Application.CreateDomain(path,[AddStdLibs],[IncludeOpenFiles])` | **7.0.548** |
> | `Application.OpenDomain(path)` / `CloseDomain([SaveOption])` | **7.0.548** |
>
> Use builds **≥** esses. Paths A/B/C funcionam em qualquer 7.0.
>
> 🟢 **Todos os recursos desta tabela estão liberados.** O `/runscript` está em versão liberada a partir do **7.0.560** — validado no **Water 7.0.569** e revalidado no **Power 7.0.569/7.0.586**.
>
> 📌 **Regra do "good build":** é sempre o primeiro build em que o recurso ficou **completo**. Ex.: o `Exit` básico já aparece no 7.0.544, mas o **comportamento completo está a partir do 7.0.545**.

A partir do **7.0.545** dá pra rodar um installer VBS **direto da linha de comando**, sem o XControl temporário + "Configurar":

```
E3Studio  /runscript "C:\caminho\Setup.vbs:StudioMain"  [/SILENT]  [-LEGACYACTIVEX]
```

> 🟢 **"Configurar" de uma instância existente, por script:** `inst.RunEvent "CustomConfig"` — validado no `/runscript` numa instância **`hpXMLCatalog`** (XObject de pacote); o resultado persistiu após `SaveAll` (medido em E3 x64 7.0.633, 08/10/2026). Não existem `obj.CustomConfig`, `FireEvent`, `RaiseEvent` nem `Application.RunEvent` (`RunEvent` só existe no objeto). ⚠️ Validado só nessa classe — teste na sua antes de remover um checkpoint de GUI que dependa do "Configurar". Detalhe em [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) § RunEvent.

> 🔴 **Path do `.vbs` (ou do `.dom`) com ESPAÇO → SEMPRE entre aspas — e `/SILENT` como PRIMEIRO argumento.** Se o caminho passado ao `/runscript` tem espaço e **não** está entre `"..."` (ou há um switch desconhecido), o E3Studio abre a caixa **"Erro na Linha de Comando"**. **A partir do 7.0.664** um `/SILENT` em **qualquer posição** vale e o Studio sai com **exit 1** sem caixa. **Até o 7.0.663**, se esse erro vem **antes** do `/SILENT` na linha, o `/SILENT` ainda não vale e o startup fica parado esperando a caixa; com o `/SILENT` **antes** do erro, sai com **exit 1** sem caixa. `/SILENT` primeiro continua sendo a forma portável. No PowerShell, monte o `-ArgumentList` com `/SILENT` primeiro e o path já entre aspas: `'/SILENT', '/runscript', ('"'+$path+':StudioMain"')`. Sintoma quando esquece, só **até o 7.0.663** (erro antes do `/SILENT`): o processo fica **vivo sem rodar nada** (cheque *liveness*, não exit-code).

> 🟢 **MÁXIMA AUTOMAÇÃO PRIMEIRO — Path D (`/runscript` headless) é o DEFAULT, ANTES do CustomConfig (Path A/C).** Regra geral: sempre prefira fazer o **máximo automaticamente** — o `/runscript` cria o Domínio + monta tudo sem GUI e sem passo manual; o CustomConfig exige um projeto/XControl já aberto. Só caia p/ CustomConfig quando o contexto já é um projeto aberto (ou há checkpoint GUI inevitável).
>
> 🟢 **CAMINHO FELIZ (DEFAULT ao montar um app por script) — comece com `Application.CreateDomain`.** Pedido de "criar uma aplicação X por script" ⇒ **crie um Domínio JUNTO** (`CreateDomain`, ≥ 7.0.548), NÃO rode domain-less. Com Domínio carregado: `GetObject` de top-level **resolve in-session** (DataServer/Screen/Power-WaterConfig — validado 5/5), `SaveAll`/`CloseDomain` persistem, e você tem o **contexto real** (o mesmo de um CustomConfig). **Esqueleto canônico:**
> ```vb
> Sub StudioMain()
>   On Error Resume Next
>   Application.CreateDomain "C:\App\MeuApp.dom", True, False   ' 2o arg True = copia *Controls/*Display do produto (Power/Water)
>   Application.CreatePRJ "C:\App\Proj"
>   Dim ds : Set ds = Application.CreateFile("Proj","Panel.DataServer","Dados","",False,False)  ' VarType=9
>   ' a partir daqui GetObject("Dados") JA resolve (Dominio carregado) — monte os conteineres
>   Application.SaveAll
>   Application.CloseDomain 1          ' 1 = salva tudo
> End Sub
> ```
> ⚠️ **Domain-less é EXCEÇÃO consciente** (teste rápido / criar 1 `.prj` solto): aí **AVALIE e AVISE explicitamente o que NÃO funciona** — `GetObject` de top-level **falha** (`0x80004005`), objetos caem no "último Domínio ativo" (não no seu app), e o `OpenDomain` é a forma de reabrir um Domínio já existente. **Regra prática: se o pedido é "uma aplicação", o default é `CreateDomain`; se optar por domain-less, diga o que fica fora.** ⚠️ Limitação ortogonal (vale nos DOIS modos): objetos-**FOLHA** (tags/DrawString) seguem não-configuráveis headless — ver bullets abaixo.

> 🔎 **Onde está o `E3Studio.exe`? (DESCUBRA — não hardcode o caminho)** — o exe fica em **`<InstallLocation>\Bin\E3Studio.exe`**, **não** está no PATH, e o usuário pode instalar fora do default (ex.: `C:\automacao`). **Defaults:** x64 `C:\Program Files\Elipse Software\Elipse {Power|Water|E3}\Bin`; x86 sob `C:\Program Files (x86)\Elipse Software\…` (E3/Power/Water são mutuamente exclusivos → 1 por máquina, ver abaixo). **3 formas, da mais simples à mais robusta:**
> - **① (mais simples) `App Paths\E3Studio.exe`** → o valor `(Default)` dessa chave **JÁ é o caminho completo do exe** (mecanismo padrão do Windows; o instalador registra). Validado 2026-06-26 (Water x86 550): `(Default)=C:\Program Files (x86)\Elipse Software\Elipse Water\Bin\E3Studio.exe`. Está nos **dois hives**:
> ```powershell
> $k='HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\E3Studio.exe'   # ou ...\WOW6432Node\...
> $exe=(Get-ItemProperty $k -EA SilentlyContinue).'(default)'
> ```
> - **② chave fixa do GUID, lida DIRETO** (sem enumerar) — `…\WOW6432Node\…\Uninstall\{2AB29F8F-4BC8-4C43-93F9-4C580B428EB8}` → `DisplayName` (produto+arch+versão) + `InstallLocation`. Funciona porque esse GUID é **FIXO e compartilhado** por E3/Power/Water (ver fato abaixo).
> - **③ (fallback robusto) enumerar `DisplayName` + `Test-Path` do exe** — use se ① e ② falharem (legado, esquema novo). ⚠️ **Gotcha A: o SCADA registra sob `WOW6432Node`** (instalador 32-bit) MESMO x64 — varra os 2 hives. ⚠️ **Gotcha B: filtrar só por "Elipse" traz ~80 entradas** (Event Log/SDK, E3DataAccess, License Manager…) → filtro decisivo: **`DisplayName` ~ `Elipse (Power|Water|E3)` E `<InstallLocation>\Bin\E3Studio.exe` EXISTIR**. Snippet (validado 7.0.550):
> ```powershell
> $hives = @('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
>            'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall')
> $exe = foreach($h in $hives){ if(Test-Path $h){ Get-ChildItem $h | ForEach-Object {
>     $p = Get-ItemProperty $_.PSPath -EA SilentlyContinue
>     if($p.DisplayName -match '^Elipse (Power|Water|E3) ' -and $p.InstallLocation){
>       $e = Join-Path $p.InstallLocation 'Bin\E3Studio.exe'
>       if(Test-Path $e){ $e }        # <- só o produto SCADA passa neste teste
>     } } } }
> $exe = @($exe)[0]                    # instaladores mutuamente exclusivos -> 1
> ```
> - `InstallLocation` é a **RAIZ** (sem `\Bin`); **o `DisplayName` é o ÚNICO discriminador de produto/arch** (ex.: `"Elipse Power (x64) v7.0 Build 550 - PTB"` / `"Elipse Water (x86) v7.0 Build 550 - PTB"`).
> - ✅ **FATO:** o GUID **`{2AB29F8F-4BC8-4C43-93F9-4C580B428EB8}` é o ProductCode FIXO e compartilhado por Elipse E3, Power e Water (FULL e VIEWER), em todas as versões/builds da geração atual do instalador** (visto idêntico p/ Power x64 e Water x86 550). É por isso que os 3 são **mutuamente exclusivos** (mesma chave de Uninstall → reinstalar substitui) e dá p/ ler a chave **direto** (método ②). ⚠️ **MAS o GUID NÃO diz QUAL produto nem a arquitetura** (é o mesmo p/ Power x64 e Water x86) — pra isso use o `DisplayName`. ⚠️ **Legado:** E3 **bem antigo** usava `{C0639F83-BFE1-4925-8697-175AF4A123FF}` (o instalador ainda checa essa chave p/ migrar). **Sub-produtos têm chave PRÓPRIA** (não o GUID): `…\Uninstall\E3DataAccess`, `…\Uninstall\E3 WebViewer`.
> - ⚠️ **Nem o `VersionInfo` do exe identifica o produto:** `E3Studio.exe` reporta `ProductName="Elipse E3"` e `FileDescription="E3Studio Module"` p/ os 3 produtos (binário de engine compartilhado) — serve só p/ a **versão** (`7.0.0.550`). Para saber se é Power/Water/E3 use o `DisplayName` do registro.
> - **Fallback se o registro não achar:** teste os 3 defaults x64 e os 3 x86 e use o 1º cujo `…\Bin\E3Studio.exe` exista.

> 🔴 **NÃO existe argumento de Domínio — o `/runscript` é DOMAIN-LESS.** A sintaxe oficial é **só** `[-RUNSCRIPT <vbs>[:Sub]] [-SILENT] [-LEGACYACTIVEX] [-HELP]` (até o 7.0.690 a 3ª opção era `-KEEPMSFORMS`). **`E3Studio "X.dom" /runscript "x.vbs"` está ERRADO**: o `.dom` vira parâmetro solto e o **script NÃO roda** (confirmado empiricamente 2026-06-25: COM o `.dom` nenhum log é gravado; SEM o `.dom` o script roda e loga). Param solto também daria *"Parâmetro de linha de comando inválido"*. Chame **sem nenhum `.dom`**.
> - **Nenhum Domínio fica carregado:** `Application.GetObject("<objeto existente>")` falha — você cria do zero com `CreatePRJ`/`CreateFile` (ver gotcha de captura de referência abaixo).
> - 🟢 **ATUALIZADO (7.0.548) — já dá p/ CRIAR/ABRIR/FECHAR Domínio por script:** o `/runscript` NASCE domain-less, mas dentro do VBS você pode **`Application.CreateDomain`** (do zero), **`Application.OpenDomain`** (abrir um Domínio **EXISTENTE**) e **`Application.CloseDomain`**. Então o fluxo "abrir projeto existente → editar → salvar → fechar" **passou a ser possível por script**. Ver assinaturas na seção "Ciclo de vida de Domínio" abaixo. ⚠️ **Em builds < 7.0.548 esses métodos não existem** (`0x1B6`) — aí sim é só "criar do zero" domain-less.
> - **Onde os objetos vão parar (causa nº 1 de "rodou sem erro e não criou nada NO MEU projeto"):** `CreatePRJ`/`CreateFile` gravam o `.prj` na pasta do **último Domínio ativo** (local default de escrita), mas esse Domínio **não está carregado**. Se um script faz `CreatePRJ "outro_nome"`, os objetos vão para ESSE `.prj` paralelo — não para o projeto aberto na GUI. **Nomeie explicitamente o `.prj` alvo** e confira onde o `.prj` foi gravado.

> 🟢 **Outro E3Studio aberto não impede o `/runscript`:** mesmo com outra instância do Studio aberta (inclusive parada num script ou numa caixa de startup), uma nova chamada `E3Studio.exe /runscript "x.vbs:StudioMain" /SILENT` roda o script e sai normalmente. Encerrar instâncias que sobraram de execuções anteriores é higiene, mas não explica um `/runscript` que "não rodou" — procure a causa no roteiro (Sub de entrada, sintaxe, nome do arquivo). Diagnóstico de "nada carregado": `Application` é `IE3StudioApplication`, `Application.GetObject(...)` devolve `0x80004005` e `ListFiles` = 0 — o `/runscript` nasce sem Domínio; para **operar um Domínio EXISTENTE** use `Application.OpenDomain` (a partir do 7.0.548) ou o Studio com o Domínio aberto + `CustomConfig` (Path A / callout "Iteração de DEV de verdade" abaixo).

> ⚠️ **Encoding ao REGERAR um `.vbs` (falha silenciosa) — empírico:** reescrever um `.vbs` que já estava em **UTF-16** pode gerar **dupla codificação** (o editor preserva o encoding antigo) → **erro de compilação silencioso** (`exit=1` sem nenhuma mensagem sob `/SILENT`; sintoma diagnóstico: bytes com espaçamento triplo). **Delete o arquivo ANTES de regerar.** ASCII puro pode ser gravado como UTF-8 sem BOM (= cp1252); com acentos use UTF-8 **com BOM** ou UTF-16 (ver regra de encoding aceito acima).

- O VBS roda em **design-time** com o objeto **`Application` exposto** (`CreatePRJ`/`CreateFile`/`CreateFolder`/`ListFiles`/`Verify`/`SaveAll`/`Exit`…), **fora** de qualquer objeto/`IEcoContainer`. Todas as `Sub`/`Function` do arquivo ficam acessíveis.
- 🔴🔴 **Sub inicial: PASSE SEMPRE — `"Setup.vbs:StudioMain"`** (sem parâmetros). Outra: `"Setup.vbs:MinhaSub"`; com espaço/caractere especial use colchetes + aspas na spec inteira: `"Setup.vbs:[My Sub]"`. Até **7.0.626** a omissão caía em `StudioMain`; **a partir do 7.0.627 não cai mais:** a Sub é opcional — sem `:Sub` roda só o código global, a Sub **não é chamada** e o Studio sai com **exit 0 sem log** (validado no Power 7.0.642 x64/x86). E erro não tratado (ou `Application.Exit`) no código global **reprova** a execução e a Sub não roda. `:StudioMain` explícito funciona em todo build ≥ 7.0.545. Detalhe em [`elipse-studio`](../elipse-studio/SKILL.md) §1.
- ⚠️ **Encoding do `.vbs`:** aceitos **UTF-16 (com BOM)**, **UTF-8 COM BOM** e **ANSI/Windows-1252 (sem BOM)**. **UTF-8 SEM BOM NÃO é suportado** (lido como cp1252 → acentos trocados). *(Difere do "UTF-8 sem BOM" de outros contextos — aqui, se for UTF-8, ponha BOM.)* ⚠️ Mas a pré-checagem com **`cscript` recusa UTF-8 com BOM** (*"Invalid character"* em (1,1)) — se for pré-validar, grave em **UTF-16 LE**, que serve aos dois (reproduzido no `cscript`; `/runscript` em UTF-16 medido em E3 x64 7.0.633, 08/10/2026).
- **`/SILENT`** — não exibe caixas de erro (inclusive de compilação) e, ao terminar o script, **fecha o Studio automaticamente** (sem precisar de `Application.Exit`; mudanças não salvas são descartadas). 🔑 **Domínio em execução é preservado** (≥ **7.0.627**): o término sem `Application.Exit` equivale ao `Exit` padrão no eixo Domínio (`DomainOption=0`) — Domínio **rodando** continua rodando (mesmo PID do E3Run), Domínio **carregado e parado** é fechado; vale também em erro de runtime (exit 1) e no Studio x86 (validado no Power 7.0.642). **Até 7.0.626** o fim implícito do `/SILENT` **parava o Domínio em execução** — em build antigo, termine com `Application.Exit 0, 1, -1`. Para parar de propósito: `Application.Exit 0, 1, 1`. Ideal p/ automação/agentes. 🆕 **No 7.0.550 (validado empírico 2026-06-26):** (a) **`/SILENT` agora EXIGE `/runscript`** — `E3Studio /SILENT` sozinho sai com **exit 1**; (b) **`/runscript` NÃO roda em modo de demonstração** (sem licença) → **exit 1**, script não executa; (c) o `/SILENT` passou a **suprimir as caixas internas do E3** → erros viram `exit 1`/`Err` capturável em vez de abrir o modal (testado: `1/0` → exit 1). 🔴 O `MsgBox` do **próprio** script continua aparecendo e deixa a execução parada esperando o OK. O que o `/SILENT` responde em cada caso está em [`elipse-studio`](../elipse-studio/SKILL.md) §2.
- **`-LEGACYACTIVEX`** (até o **7.0.690** chamava-se `/KEEPMSFORMS`; não há alias entre os dois nomes) — NÃO substitui os ActiveX do MSForms 2.0 nem o TreeView, o ImageList e o ListView do MSComctlLib pelos nativos equivalentes (por padrão, ao abrir, o Studio troca pelos nativos E3Controls — ver [`elipse-msforms`](../elipse-msforms/SKILL.md)). Só vale se o ActiveX estiver registrado na máquina; sem ele o Studio usa o nativo e registra *"...despite -LEGACYACTIVEX"* no log.
- **Exit code do processo:** `0`=rodou / `1`=não rodou ou erro / ou o valor de `Application.Exit`. ⚠️ `E3Studio.exe` é GUI → quem chama precisa **aguardar o término** p/ ler o código (`Start-Process -Wait`/`WaitForExit`; `start /wait` no cmd lendo `%ERRORLEVEL%` em linha separada).

> 🟢 **Contrato verificado end-to-end (em versão liberada a partir do 7.0.560).** Validado no **Water 7.0.569** e revalidado no **Power 7.0.569/7.0.586**. O que a bateria fixou, além do já descrito acima:
> - 🔴 **Em build anterior ao 7.0.569, rode o `/runscript` com o Script Profiling/Debugging DESLIGADO no registro** (`HKLM:\SOFTWARE\Elipse Software\E3\Profiling` **e o `WOW6432Node`**). A partir do 7.0.569 (x64 e x86) ele roda com profiling e/ou debug ligados.
> - 🔴 **Quoting no PowerShell:** `Start-Process -ArgumentList @(...)` **quebra** argumentos com espaço (`"Setup.vbs:[My Sub]"`) → a Sub "não é encontrada" (falso-negativo). Use `ProcessStartInfo.Arguments` com **string BRUTA** e as aspas escritas à mão.
> - ✅ O **`:` da unidade** (`C:\...`) **não** é confundido com o separador da Sub — `"C:\cam\x.vbs:DoWork"` resolve certo.
> - ⚠️ **Cold-start:** o **1º** lançamento de uma sequência pode demorar (handshake de licença/HASP) e estourar timeouts curtos — TIMEOUT **isolado** é flaky de ambiente, **não defeito**: use timeout ≥ **90 s**, descarte o 1º disparo e mate órfãs entre execuções.
> - ⚠️ **`Application.Trace` não é observável headless** — para veredito determinístico, grave marcadores em arquivo via `FileSystemObject` (padrão usado nos testes de validação).
> - 🟢 **Caminho interativo — erro na Sub de entrada mostra caixa a partir do 7.0.590:** **até o 7.0.589** (medido em 7.0.569 e 7.0.586), **fora** de `/SILENT`, um erro devolvido **no retorno do `Invoke`** da Sub de entrada — típico de **Sub de entrada declarada COM parâmetro** (`error(800A01C2)`, VBScript 450) — **não exibia caixa**: o Studio abria e ficava aberto, e o erro ia só para o **log (canal STUDIO)**. **A partir do 7.0.590**, fora de `/SILENT`, cada falha antes ou durante a chamada da Sub de entrada mostra **caixa própria**: arquivo não encontrado (`80070002`), caminho inválido (`80070003`), acesso negado (`80070005`), falha genérica de leitura, falha ao criar o script (mecanismo de VBScript não registrado), *"A Sub 'StudioMain' não pode exigir argumentos."* (`800A01C2`, vale também para `Function`) e *"Não foi possível chamar a Sub '…' do script"* para as demais (ex.: `Dim StudioMain` → `80070057`). Erro de compilação ou de runtime do próprio script continua com **uma só** caixa "Erro de Script", que passou a trazer *"Código de erro %08X."*. Sob `/SILENT` nada muda (**exit 1**, sem caixa, encerramento ordenado). Em build ≤ 7.0.589: se o `/runscript` sem `/SILENT` "abriu o Studio e não fez nada", **leia o `.etl`** — ver [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md).

```vb
' Setup.vbs — entry point StudioMain (rode: E3Studio /silent /runscript "Setup.vbs:StudioMain")
Sub StudioMain()
    On Error Resume Next              ' só porque cada operação é conferida (Err.Number logo depois)
    Application.CreatePRJ "AppNovo"
    If Err.Number <> 0 Then Application.Trace "CreatePRJ: " & Hex(Err.Number) : Err.Clear
    Application.CreateFile "AppNovo", "Panel.DataServer", "Dados", , False, False
    If Err.Number <> 0 Then Application.Trace "CreateFile Dados: " & Hex(Err.Number) : Err.Clear
    ' ... cria tags/telas/etc, cada uma com a sua checagem ...
    Application.SaveAll               ' salva tudo (>= 7.0.542) — dispensa Ctrl+Shift+S manual
    Application.Exit 0, 1, 0          ' fecha salvando tudo (>= 7.0.545)
End Sub
```

**`Application.SaveAll()`** (>= 7.0.542) — salva **todos** os projetos/bibliotecas/pacotes abertos. É o **equivalente scriptável do `Ctrl+Shift+S`**: onde os templates pediam "Salvar tudo (Ctrl+Shift+S)" manual, agora dá pra chamar `Application.SaveAll`.

> **`SaveAll` passou a ACUSAR falha de gravação (a partir do 7.0.631).** O comportamento foi medido no **Power x64 7.0.640**.
> - **7.0.542 a 7.0.630:** o `SaveAll` devolve **sempre `Err=0`**, mesmo quando um arquivo é recusado (`.prj` somente-leitura, arquivo gravado por outra sessão do Studio, modelo do Power acima do limite em modo demo). A alteração se perde e nada avisa. Nesses builds, para saber se gravou, use `obj.Save()` arquivo a arquivo (devolve `False` na recusa) ou termine com `Application.Exit 0, 1, -1`.
> - **≥ 7.0.631:** o `Err.Number` traz o HRESULT **da causa**, e o `Err.Description` traz "Falha ao salvar as alterações.". Dois casos medidos: `.prj` somente-leitura → `&H80030005` (STG_E_ACCESSDENIED); arquivo gravado antes por outra sessão → `&H80070057` (E_INVALIDARG). Com **mais de uma** recusa, vale o código da **primeira** (os volumes são gravados na ordem em que estão no Domínio). Os demais `.prj` continuam sendo gravados mesmo depois de uma recusa. A pendência recusada **não se perde**: libere o arquivo, chame `SaveAll` de novo e ela é gravada. Sem nada pendente, ou sem Domínio aberto, o resultado é `Err=0`.
> - **Como aplicar:** em script headless, capture o `Err` **logo depois** do `SaveAll`, antes de logar qualquer coisa (`e = Err.Number : Err.Clear`), e trate `e <> 0` como "não gravou". Um `Application.SaveAll : Err.Clear` joga fora exatamente o que o `SaveAll` passou a reportar.

**`Application.Exit([ReturnLevel=0], [SaveOption=0], [DomainOption=0])`** (>= 7.0.545) — fecha o Studio por script:
- `ReturnLevel`: exit code do processo (**≠ 259** = STILL_ACTIVE, reservado).
- `SaveOption`: `0`=falha se houver pendências (não fecha) · `1`=salva tudo (falha se não conseguir) · `-1`=descarta tudo e sempre fecha.
- `DomainOption`: `0`=fecha o Domínio só se NÃO estiver rodando (padrão) · `1`=força parar+fechar · `-1`=mantém aberto.
- **Aborta o script** chamador (e aninhados) — nenhuma linha após `Exit` roda, nem com `On Error Resume Next`. Se o `Exit` **falhar** (pendências c/ SaveOption 0; falha ao salvar c/ 1; param inválido), o script NÃO é abortado e o erro é tratável.
- ⚠️ É o `Exit` do **Studio** (`IE3StudioApplication`, 3 params); o do **Viewer** é `Exit()` **sem parâmetros** (fecha a janela). Não confundir. **Ambos abortam o script chamador** — o do Studio desde o 7.0.544/545, o do **Viewer só a partir do 7.0.545** (antes o script seguia após o Exit). Detalhe do Viewer em [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).

**Ciclo de vida de Domínio por script (≥ 7.0.548; VALIDADO end-to-end 2026-06-25: `CreateDomain`→`CreatePRJ`→`CreateFile`→`SaveAll`→`CloseDomain` todos `Err=0`):** o `/runscript` deixou de ser só "criar do zero" — dá p/ criar/abrir/fechar Domínio dentro do VBS.
- **`Application.CreateDomain(DomainPathName, [AddStdLibs=False], [IncludeOpenFiles=False])`** — cria Domínio **NOVO**. `.dom` anexado se faltar; **falha se o arquivo já existe** (`0x80070050`) ou **se já houver Domínio aberto**; caminho relativo resolvido no Studio (`GetFullPathName`). `AddStdLibs=True` copia as libs padrão (`PowerControls.lib`/`PowerDisplay.lib` no Power; `WaterControls`/`WaterDisplay` no Water). `IncludeOpenFiles=True` agrega os PRJs/LIBs abertos (False os fecha — falha se houver alteração pendente). Validação *early* no Studio (path vazio → `0x80070057`).
- **`Application.OpenDomain(DomainPathName)`** — **abre um Domínio EXISTENTE** (`.dom` auto-anexado; resolve caminho relativo; erros distintos p/ não-encontrado × caminho inválido). Serve p/ **gerenciar o Domínio + criar a ESTRUTURA** num projeto real (contêineres: PRJ/DataServer/Screen/IODriver via `CreateFile`/`AddObject`).
> ✅ **CORRIGIDO 2026-06-26 (refuta a claim antiga "folha não-usável headless"): com Domínio carregado, FOLHAS (tags/DrawString) SÃO configuráveis no `/runscript` headless.** O erro de 2026-06-25 foi o **discriminador**: media `VarType=9`, mas `VarType(obj)` devolve o tipo da prop DEFAULT (`Value`), NÃO 9 — `DemoTag`→5, `DrawString`→8, `InternalTag`→0/2, `IOTag`→1 (contêineres não têm default → 9). **Padrão CERTO:** `AddObject` → **re-obter via `pai.Item("nome")`** (ou `GetObject("Pai.Filho")` com Domínio) → **gate `IsObject()`** (NUNCA `VarType=9`) → setar props (`tag.Value`/`Retentive`/`Type`, `DrawString.Value`/`TextColor`) → `Err=0` e **PERSISTE** após `SaveAll`+reabrir (provado Water 550). Ver o bullet detalhado na seção `/runscript headless` abaixo. (Domain-less é que não serve — aí o `CreateFile`/`GetObject` falham.)
- **`Application.CloseDomain([SaveOption])`** — fecha. `SaveOption`: **`0`=falha se houver pendências (padrão)** · `1`=salva tudo · `-1`=descarta. Checa a permissão de parada do Domínio ANTES de qualquer efeito; **no-op com sucesso se nenhum Domínio aberto**. 🔴 **Domínio com usuários cadastrados** (medido no E3 7.0.696): faça `Application.LoginUser` com um usuário autorizado antes de fechar; sem isso, fechar um Domínio **rodando** dá **`0x8004F605`** (sem caixa). O `E3Admin /Start`/`/Stop`/`/Close` nesse Domínio abre a caixa "Acesso Restrito". Um Domínio criado por `CreateDomain` nasce **sem usuários**: crie o 1º admin pela janela Usuários do Studio ou, a partir do 7.0.698, por script de runtime — ver [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md).
- **Fluxo headless completo p/ projeto EXISTENTE:** `Application.OpenDomain "C:\App\Proj.dom"` → editar → `Application.SaveAll` → `Application.CloseDomain 1` (ou `Application.Exit 0,1,1`).
- 🟢 **NOVO (7.0): bibliotecas `.lib` + definições ElipseX POR SCRIPT.** `Application.CreateLIB("Lib.lib")` cria uma lib; `Application.CreateFile("Lib.lib","Panel.XControl"|"Panel.XObject"|"Panel.XFolder","Nome")` cria a **definição** ElipseX dentro dela (antes `CreateFile` só operava em `.prj`); `Application.GetElipseX("Lib.Classe")` edita uma existente (`def.Properties` = coleção de XMethods); `Application.RegisterLibraries([0/1/-1])` = "Registrar Bibliotecas" não-interativo (sem MsgBox). 🔴 **`GetElipseX` só resolve DEPOIS de `RegisterLibraries`**; **`IODriver` em `.lib` → `0x8004F018`** (a lib só aceita ElipseX, não driver); `Application.ListFiles` **FUNCIONA e enumera ElipseX** (`ListFiles("Panel.XControl"|"Panel.XObject"|"Panel.XFolder")` → `Err=0`, `Count>0`) — 🔴 **o parâmetro é CLASSE, não volume** (`"MinhaLib.lib"` → `0x80004005`); ✅ medido no **7.0.579**. **Fecha a maior lacuna do provisionamento por script** (a definição ElipseX deixa de ser etapa manual da GUI → o "Path C híbrido" deixa de ser obrigatório nesse ponto). 🔴 **A definição por script, sozinha, NÃO cobre os PONTOS DE CONEXÃO (slots)** — eles vieram depois. 🟢 **LIBERADO (≥ `7.0.614`, ✅ verificado em Power x64 7.0.618):** `def.Slots` acrescenta `AddSlot(Objeto, NomeOuÍndiceDoSlot, [Nome])`, `DeleteSlot`, `Name` renomeável, `IsAnchorPoint` (1 por XControl), `ConnectTo` (re-cola — é assim que o ponto se move), `X`/`Y` só leitura, base 1; colagem é obrigatória (não existe slot solto nem `Disconnect`) e `Application.BlockUndo()` evita sujar o undo. **Com isso o checkpoint GUI de ElipseX deixou de existir** e o XControl COM terminais sai 100% por script. ⚠️ O piso é o **7.0.614** (que já traz o undo do `ConnectTo`), não um build anterior com a implementação parcial. 🕰️ Em builds **< 7.0.614** a definição não expunha os slots (`def.Slots`/`def.ConnectionPoints` e 7 outros nomes → `438`, com `def.Properties` respondendo `Err=0` na mesma def, medido no 7.0.579) e o XControl com terminais exigia duplicar pela GUI um que já os tivesse. O complemento (`Obj.Slots` somente leitura em qualquer objeto de tela, para descobrir em que colar) também saiu: ≥ `7.0.623` — ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md). 🟢 **A definição ElipseX por script** (sem os slots) está liberada **a partir do 7.0.562**; validado no Power x64 7.0.569 PTB e fundação reexercitada no 7.0.580/582. 🔴 **Instanciar exige `RegisterLibraries` DEPOIS da última alteração da definição**: com pendências, `AddObject("Lib.Classe")` falha com `0x8004F00A`. Detalhe: [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) → seção "🟢 NOVO …".
- 🟢 **VALIDADO 7.0.568: `Application.OpenFile(FilePathName, [AddToDomain=False]) → AddedToDomain`** (DISPID `0x1C`) — abre um **PRJ/LIB/PKG EXISTENTE** por script (espelha Arquivo→Abrir); `.dom` é **delegado ao `OpenDomain`**. 🔴 **NÃO exige Domínio aberto** (abre standalone, sem a guarda "Domínio já aberto" — ao contrário de `OpenDomain`/`CreateDomain`). `AddToDomain=True` (com Domínio aberto) **registra** o arquivo no Domínio; `False` (default) só abre p/ editar. Retorno **`AddedToDomain`** (Boolean) = True **só se realmente adicionou** (False p/ `.dom`, sem Domínio, `AddToDomain=False`, ou add pulado — ex.: LIB/PKG com ID duplicado). Erros distintos: vazio `0x80070057` · não-encontrado `0x80070002` · caminho inválido `0x80070003` · tipo não suportado. Divergências do Arquivo→Abrir GUI: **NÃO** mexe em Recentes, **NÃO** acrescenta `.dom` (tipo vem da extensão), **NÃO** aborta o script; `/SILENT`-safe (LIB dup → `AddedToDomain=False` sem modal). 🟢 **VALIDADO no 7.0.568** (abriu `.prj` standalone → `AddedToDomain=False`; inexistente → `0x80070002`). 🟢 **Liberado a partir do 7.0.565**; validado no Power x64 7.0.569 PTB. Achados da bateria: **(a)** re-adicionar um **PRJ já presente** devolve `AddedToDomain=True` (idempotente, não duplica — divergente de LIB/PKG, que devolvem `False` na colisão); **(b)** pasta chamada `dir.prj` → `0x80030005`, arquivo danificado → `0x80030050` (≠ not-found); **(c)** sem `/SILENT` a modal "Biblioteca Duplicada" **volta a aparecer** — a supressão é só do `/SILENT`, não do método. 🔴 **Gotcha de medição:** `On Error Resume Next` **zera o `Err`** — capture `Err.Number`/`.Description` na MESMA linha da chamada.
- 🟢 **VALIDADO 7.0.568: gerenciar RECURSOS (imagens/ícones) e renomear ARQUIVOS de PRJ/LIB por script.** Pacote design-time (exige o volume ABERTO no Studio; sem MsgBox, `/SILENT`-safe): `Application.InsertResource(Volume, FilePathName, [Name], [Folder]) As String` insere um recurso a partir de um arquivo; `Application.RenameResource(Volume, CurrentName, NewName, [Folder]) As String`; `Application.RenameFile(Volume, CurrentName, NewName, [Folder]) As String`; `Application.DeleteResource(Volume, Name, [Folder])`. **Os 3 que retornam String devolvem o nome REALMENTE gravado** (pode diferir do pedido por sanitização/truncamento/desambiguação de colisão) — **capture o retorno**. 🔴 **Validação de nome divergente:** RECURSO é permissivo (sanitiza/trunca/desambigua em silêncio; só nome vazio falha; nomes reservados — Application/Null/Empty/True/False/Nothing — são aceitos, pois recurso é referenciado como `[~nome]`, não como identificador de script); **ARQUIVO** (`RenameFile`) usa a mesma validação do `CreateFile` (reservados/inválidos rejeitados). Guarda de tipo: `RenameResource`/`DeleteResource` exigem um **recurso**; `RenameFile` exige um **arquivo**. 🔴 **LIB NÃO tem pastas** — `CreateFolder` numa LIB e o parâmetro `Folder` apontando p/ pasta em LIB são rejeitados (PRJ mantém pastas). **Habilita configurar o `IconPath` de classes ElipseX 100%-script** (o ícone é um recurso do volume). 🟢 **VALIDADO no 7.0.568** (os 4 métodos Err=0, retornam o nome final `MeuIcone`/`IconeRenom`/`TelaRenom`; `InsertResource` funciona em PRJ **e** LIB). 🟢 **Liberado a partir do 7.0.567**; validado no Power x64 7.0.569 PTB — "válido para criar = válido para renomear" **confirmado**: `CreateFile` e `RenameFile` rejeitam `Application` do mesmo jeito (`0x80070057`) e sanitizam igual. Detalhes medidos: **`*` NÃO é sanitizado** (passa intacto em `[ ] \ / : ?`→`_`) — comportamento **pré-existente** da validação de nomes, coerente entre criar e renomear; `Name` longo trunca em **31** chars (entrada do EFS tem 32 posições); colisão desambigua (`MeuIcone`→`MeuIcone2`); `Name=""` no `InsertResource` **não falha** (deriva do arquivo) — a regra "vazio falha" é do `RenameResource`; fonte inexistente → `0x80070002`.
- 🟢 **7.0.568: a assimetria recurso × arquivo agora vale TAMBÉM no rename in-place da GUI.** Renomear um **recurso** pela árvore do Organizer (F2) rejeitava as 6 palavras reservadas (`true`/`false`/`nothing`/`null`/`empty`/`application`) que a **inserção** sempre aceitou — incoerência corrigida no 7.0.568: o rename de um **recurso** **pula a validação de identificador** e só recusa **nome vazio**. 🔴 **Continua valendo a validação** para **arquivo / pasta / objeto / classe ElipseX / volume** — e os filtros que **permanecem** no recurso: sanitização, limite de 32 (trunca em 31), colisão e nome vazio. Ou seja: o comportamento permissivo do `InsertResource`/`RenameResource` por script (acima) é **intencional** e agora bate com a GUI.
> ⚠️ **Concorrência — o e3Server é SINGLETON por máquina: 1 Domínio aberto por vez (cross-process).** Por isso só dá p/ rodar VÁRIOS `E3Studio /runscript` em **paralelo** se: (a) TODOS operarem no MESMO Domínio (um já aberto/criado), **ou** (b) NENHUM abrir/criar Domínio (só PRJs avulsos / domain-less). Dois processos concorrentes que criam/abrem Domínios **DIFERENTES** brigam pelo e3Server → **ASSERTs** (debug) e **contaminação cruzada** do `ListFiles` (os PRJs auto-criados caem no caminho padrão compartilhado, então um Domínio chega a enxergar Telas do outro). Para testar **múltiplos Domínios/produtos** → rode **SEQUENCIALMENTE**: lance um, finalize/feche o Studio, só então lance o próximo. (Validado 2026-06-29: Water e Power cada um SOZINHO geraram só a própria Tela, zero asserts; rodando os dois em paralelo = asserts + cross-listing.)

**Login por script no Studio** (≥ 7.0.546): `Application.LoginUser(user, pwd, [OpStatus], [WarnDays])` / `Login()` (interativo — não abre em `/SILENT`) / `Logout([Mode])` / 🟢 **`Application.User`** (R/O = login de quem está logado, `""` se nenhum — validado 7.0.568) — autentique **antes** de operar e a permissão vale para o resto do script. Detalhe + valores de `OpStatus` em [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md).

> **Impacto no pattern:** Path D é a forma mais limpa para **agente/CI** criar um projeto do zero — sem carrier XControl. `/SILENT` + `Application.Exit <code>` = installer "headless" com código de saída verificável. Paths A/C seguem úteis quando você precisa do contexto de uma Tela/Viewer ou de checkpoints manuais.

#### Esperar um evento EXTERNO no meio da sessão (arquivo-bandeira)

🧪 **Testar algo que muda POR FORA no meio da sessão** (o Domínio trocado pelo E3Admin, um arquivo reescrito por outro processo, um servidor que cai): o `/runscript` é **síncrono** e a sessão dura só o script, então o jeito de observar o antes/depois **na mesma instância** é o script **esperar por um sinal** e o ator externo dar o sinal. Um arquivo-bandeira resolve, sem precisar de IPC:

```vb
Sub StudioMain()
  Dim fso, t0, bTimeout, sFlag
  sFlag = "C:\Temp\go.flag"                  ' combinado com o lado de fora
  Set fso = CreateObject("Scripting.FileSystemObject")
  If fso.FileExists(sFlag) Then fso.DeleteFile sFlag   ' bandeira VELHA = falso sinal
  ' ...primeira medida (o "antes")...
  t0 = Timer : bTimeout = False
  Do While Not fso.FileExists(sFlag)
    If Timer < t0 Then t0 = Timer                      ' virou meia-noite (Timer zera)
    If Timer - t0 > 90 Then bTimeout = True : Exit Do  ' teto, p/ nao pendurar a sessao
  Loop
  Application.Trace "sinal recebido=" & CStr(Not bTimeout), True, True
  ' ...segunda medida (o "depois")...
End Sub
```

- 🔴 **Registre o estouro do teto.** Sem o `bTimeout` no log, o `Exit Do` cai direto na "segunda medida" como se o sinal tivesse chegado → **falso PASS silencioso**, justamente no script cuja função é medir.
- 🔴 **Apague a bandeira ANTES de medir** — sobra de uma rodada anterior faz o loop sair na hora.
- ⚠️ **A espera consome 100% de um core:** não existe `Sleep`/`DoEvents` scriptável no E3 (nenhum `Sleep` na API do produto) e o `FileExists` roda milhares de vezes por segundo. Para ceder CPU: `CreateObject("WScript.Shell").Run "timeout /t 1 /nobreak", 0, True` dentro do loop (custa 1 processo por segundo).
- **Do lado de fora:** dispare o Studio **sem** esperar (`Start-Process` sem `-Wait`), faça a mudança externa, crie a bandeira, e só então espere o processo terminar para ler o log do script.
- ⚠️ **Depois de uma troca de Domínio por fora, os nomes mudam com ele:** um `CreateFile("Prj1", ...)` que funcionava antes falha com `0x800A01A8` (424, "objeto requerido") porque aquele projeto não existe no Domínio novo — use um nome que exista do outro lado, ou meça algo que não dependa do projeto.
- **Os padrões de compatibilidade acompanham o Domínio trocado por fora** (≥ **7.0.597**): depois de `E3Admin /Start`, `/Load` ou `/Close` — ou de editar a opção de compatibilidade no E3Admin com o Studio aberto —, objetos novos (tags, DBServer) nascem com o padrão do Domínio **carregado**. **Até 7.0.596** nasciam com o do Domínio anterior (contorno: fechar e reabrir o Domínio no Studio). Sem Domínio, a tag nova nasce no padrão **legado** (o DBServer Oracle segue regra própria e nasce no padrão novo). Validado no E3 x64 7.0.642.
- ❓ **Eventos do servidor DURANTE a espera — não assuma que chegam.** A thread principal do Studio é **STA**, não há free-threaded marshaler no produto, e o loop **não bombeia mensagens** — uma chamada COM entrante (como a notificação de evento do servidor) só é entregue quando a thread bombeia. E, ao ser notificado de que o Domínio foi modificado, o Studio limpa o cache de projetos e, ≥ 7.0.597, republica as opções de compatibilidade do Domínio: uma segunda leitura "fresca" pode vir de **RPC ao E3Server**, não do evento. Se o teste depende de o evento ter chegado, **prove** (compare a mesma leitura antes/depois na MESMA sessão) — não deduza.

#### Amostras de VBS para `/runscript` — padrões reais

Exemplo básico (acessa `Application`, faz `Trace`, fecha):

```vb
' E3Studio /silent /runscript "x.vbs:StudioMain"
Sub StudioMain()
    Application.Trace "StudioMain running", True, True          ' (msg, timestamp, breakline)
    Application.Trace "Product = " & Application.ProductString, True, True
    Application.Exit 0, -1, 1    ' exit 0 + descarta pendências (-1) + força fechar o Domínio (1)
End Sub
```

> 💡 **Padrão de fechamento "headless":** `Application.Exit 0, -1, 1` = código de saída `0`, `SaveOption=-1` (descarta pendências), `DomainOption=1` (força fechar o Domínio). Num installer que CRIA e SALVA, use `Application.SaveAll` antes e `Application.Exit 0, 1, 1` (`SaveOption=1` = salva tudo).

**Subs nomeadas** — vários entry points no mesmo arquivo, escolhidos por `:Sub`:

```vb
Sub StudioMain() : Application.Exit 0,-1,1 : End Sub   ' /runscript "x.vbs:StudioMain"  (passe sempre)
Sub DoWork()     : Application.Exit 0,-1,1 : End Sub   ' /runscript "x.vbs:DoWork"
Sub [My Sub]()   : Application.Exit 0,-1,1 : End Sub   ' /runscript "x.vbs:[My Sub]"  (aspas na spec inteira)
```

> 🔴 **`/runscript` headless — estado NÃO sobrevive entre runs; e `GetObject` de top-level só resolve COM Domínio carregado (`CreateDomain`/`OpenDomain`), NÃO domain-less.** Cada invocação de `E3Studio.exe /runscript` é uma **sessão de design-time isolada**:
> - **Objetos de um run anterior não são acessíveis no run seguinte** via `Application.GetObject("Nome")` (retorna `Nothing`/`Empty`, mesmo aparecendo no Organizador — o `.prj` foi salvo, mas a referência viva não cruza processos). NÃO divida o setup em `/runscript` separados que dependam do output um do outro.
> - 🟢 **`GetObject` de EcoFile TOP-LEVEL (DataServer/Screen/WaterConfig/…) — DEPENDE de haver Domínio carregado (validado empírico 2026-06-26, Water 550):**
>   - 🔴 **DOMAIN-LESS (sem `CreateDomain`/`OpenDomain`): `GetObject("Nome")` de top-level FALHA — `Empty` + `0x80004005`, DETERMINÍSTICO (3/3).** Não há namespace de Domínio carregado p/ navegar. (Corrige a nota antiga "não-determinístico": é **sempre** falha domain-less.)
>   - ✅ **COM `CreateDomain`/`OpenDomain`: `GetObject` RESOLVE top-level IN-SESSION, logo após o `CreateFile`, DETERMINÍSTICO (`VarType=9`, ref usável) — 5/5 + WaterConfig, SEM precisar de Refresh.** Ex.: `CreateDomain` → `CreatePRJ` → `Set ds = CreateFile(PRJ,"Panel.DataServer","Dados",…)` → `GetObject("Dados")` = `VarType=9 DataServer`. **Logo, p/ montar um app de verdade, dê `CreateDomain` primeiro e o `GetObject` funciona normal**. ⚠️ Vale p/ **contêineres** top-level (`VarType=9`). **FOLHAS (tags/DrawString) TAMBÉM são acessíveis e CONFIGURÁVEIS** — mas re-obtidas via `pai.Item("nome")` e medidas com **`IsObject()`**, NÃO `VarType` (ver bullet abaixo).
>   - Capturar o **RETORNO** do `CreateFile`/`AddObject` é alternativa equivalente p/ contêineres (`DataServer`/`IODriver`/`IOFolder`/`IOBlock` → `VarType=9`):
> ```vb
> Dim drv : Set drv = Application.CreateFile(PRJ, "IODrv.IODriver", "Drv", "", False, False)  ' VarType=9
> If VarType(drv) = 9 Then
>     Dim pasta : Set pasta = drv.AddObject("IOFolder", True, "Analog")   ' container -> VarType=9, usavel
> End If
> ```
> - 🟢 **Driver de comunicação — configure o FÍSICO (IP/porta/modo) POR SCRIPT via `drv.ExtraConfig`, NÃO deixe manual.** Array de pares chave/valor (`"Generic Config Data v1.00"`): **clone** de um driver já configurado (`drvNovo.ExtraConfig = drvFonte.ExtraConfig`) OU **construa do zero** — ex.: `drv.ExtraConfig = Array("Generic Config Data v1.00","IO.Type","Ethernet","IO.Ethernet.Transport","TCP","IO.Ethernet.MainIP","1.2.3.4","IO.Ethernet.MainPort",CLng(502),"ModiconModbus.ModbusMode",CLng(2),"ModiconModbus.Olderaddr",CLng(0))` → `SaveAll` → **confirme relendo**. Validado 7.0.551 (refuta "físico = GUI-only/Path C"). Receita em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md). ⚠️ o `, False, False` no `CreateFile` do driver (acima) é o que impede o wizard "Configuração..." de abrir e deixar o `/runscript` esperando.
> - 🔴 **Viewer — ao criar o `Viewer` (`Panel.Viewer`), SEMPRE set `viewer.InitialScreen = "<NomeDaTela>?1??"`** — nome do objeto Tela **+ sufixo de Zoom (use SEMPRE)** p/ a tela ocupar o Viewer: `?1??`=Toda tela / `?2??`=Largura / `?3??`=Altura / `?4??`=Preencher / `?100??`=100% (sem Zoom abre em tamanho nativo = pequena). SENÃO o **F9 sobe o Viewer VAZIO** (sem tela) — falha silenciosa que passa batido (o wizard "Aplicação Padrão" faria isso na GUI; por script é você que tem de setar). Funciona design-time + persiste no `SaveAll` (validado 7.0.551: `[]`→`"Tela_Principal"`). Ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).
> - ✅ **TAGS-FOLHA (e DrawString) SÃO configuráveis no `/runscript` headless COM `CreateDomain`.** Cuidado com o **discriminador**: `VarType(tag)` devolve o tipo da propriedade **DEFAULT (`Value`)**, NÃO 9 — `InternalTag`→0/2, `DemoTag`→5, `DrawString`→8, `IOTag`→1 — então o `VarType` do retorno do `AddObject`/`For Each`/`.Item` **engana** (não significa "não-usável"). **Padrão CERTO:** crie (`ds.AddObject "DemoTag",True,"T1"`) → **re-obtenha via `ds.Item("T1")`** (ou `GetObject("Dados.T1")` com Domínio carregado) → **gate em `IsObject()`** (NUNCA `VarType=9`) → **sete as props** → `Err=0`, lê de volta e **PERSISTE** após `SaveAll`+reabrir. Provado: InternalTag `Value`/`Retentive`; DemoTag `Type`/`Maximum`/`Minimum`; DrawString `Value`/`TextColor`. 🔴 **O que NÃO serve é DOMAIN-LESS** (aí o próprio `CreateFile`/`GetObject` falha por causa do "último Domínio ativo") → por isso **CreateDomain** (caminho-feliz). Detalhe em [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) / [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md).
> - ⚠️ NUNCA teste "objeto usável?" com `VarType(obj)=9` — objetos Elipse com propriedade default (tags=`Value`, DrawString=`Value`) retornam o `VarType` do `Value` (0/1/2/5/8), não 9. Use **`IsObject(obj)`** + **`TypeName(obj)`** (que dá a classe real) e **tente a operação** (cheque `Err`).
> - Use um **nome de PRJ único por run** (ex.: derivado de `Timer`) ao re-executar — recriar objetos com nomes já existentes faz o `CreateFile` falhar.
> - **Regra: um app inteiro = um run**, encadeando as referências retornadas.

> 🔁 **Re-execução / reuso do `.prj` (iterar → ajustar → rodar de novo) — confirmado empírico 2026-06-25 (Power 7.0.548):**
> - 🟢 **7.0 (VALIDADO 7.0.568): `Application.OpenFile(path,[AddToDomain])` ABRE um `.prj`/`.lib`/`.e3pkg` individual já no disco** (standalone; `.dom`→`OpenDomain`; ver a família acima). 🔴 **Só em builds < 7.0.565** vale a limitação antiga: `LoadFile`/`OpenFile`/`OpenPRJ`/`LoadPRJ` → `0x1B6` (438), e o `/runscript` domain-less só **cria do zero** (objeto de run anterior não volta por `GetObject`).
> - ✅ **7.0.550 (validado empírico 2026-06-26): o modal não aparece mais headless.** Na 550 entrou a parte da supressão de modais que faltava na 549 (incl. o caminho usado pelo `CreatePRJ`). Em `/SILENT`, re-rodar com o `.prj` já existente retorna **`Err 0x3A` ("File already exists"), SEM modal** — testado domain-less E com `OpenDomain` (Domínio carregado); criar um 2º `.prj` de mesmo nome em pasta diferente deu até `Err 0`. Erro de runtime também é suprimido (exit 1); o `MsgBox` do próprio script **não** (aparece e espera o OK, por projeto).
> - 🔴 **Builds < 550 (ex.: 549, onde a supressão de modais estava só PARCIAL): o modal `0x80030050` ainda aparecia** em `/SILENT` e o script ficava esperando (visto na 549). Por isso o delete-first abaixo **deixa de ser obrigatório no 550+, mas mantenha-o como padrão idempotente cross-version** (cobre builds < 550). **A partir do 7.0.701** a supressão está completa: `.lib` apagada ou danificada, `.lib` fora do Domínio, ID duplicado, aviso de compatibilidade ao salvar, `EnableTagBehavior`, Fórmula com banco inexistente e perda da conexão com o E3Server também não abrem caixa em `/SILENT`. Do 7.0.550 ao 7.0.700 parte dessas caixas ainda aparece (ex.: a da `.lib` fora do Domínio, vista no 7.0.691): nesses builds, rode com timeout.
> - ✅ **Padrão recomendado p/ iterar headless — DELETE-FIRST no disco + caminho ABSOLUTO** (o modal nunca dispara; provado: 2 runs seguidas, exit=0, sempre 1 `.prj` limpo):
> ```vb
> Sub StudioMain()
>   Dim fso : Set fso = CreateObject("Scripting.FileSystemObject")
>   Dim prjPath : prjPath = "C:\App\MeuProjeto"          ' ABSOLUTO, sem .prj (controla onde cai)
>   If fso.FileExists(prjPath & ".prj") Then fso.DeleteFile prjPath & ".prj", True   ' limpa ANTES
>   Application.CreatePRJ prjPath                          ' cria do zero -> sem modal 0x80030050
>   Dim ds : Set ds = Application.CreateFile(prjPath, "Panel.DataServer", "Dados", "", False, False)
>   If VarType(ds) = 9 Then ds.AddObject "DemoTag", True, "Sensor1"   ' use o RETORNO, nao GetObject
> End Sub
> ```
> - **Alternativa:** nome único por run (`PRJ = "App" & CStr(Int(Timer*100))`) — também evita o modal, mas **acumula** `.prj` de lixo a cada execução.
> - **Iteração de DEV de verdade (não provisionamento do zero):** faça **no Studio com o Domínio aberto** (script no `CustomConfig`), não no `/runscript` — lá a árvore está carregada e `GetObject`/`DeleteFile`/re-aplicar propriedades funcionam idempotentes.
> - 🔴 **`ListFiles` NÃO recebe volume — recebe CLASSE.** ✅ **Medido no 7.0.579:** o parâmetro é `ClassName` (`ListFiles([ClassName])`); **nome de `.prj` falha do mesmo jeito, relativo OU absoluto** → `0x80004005` *"A classe 'X' é inválida ou não está disponível."* Uso certo: `ListFiles("Panel.Screen")` (filtra por classe), `ListFiles()` sem argumento (arquivos dos `.prj`; **não** traz defs de `.lib`), `ListFiles("Panel.XControl")` (**enumera as definições ElipseX**). Detalhe completo em [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md).

> 🔴 **Gotcha VBScript "exit=1 SEM log nenhum" no `/SILENT` (erro de compilação silencioso) — `&` colado em `H`/`O`:** `"texto"&Hex(x)` (sem espaço) é lido pelo lexer do VBScript como `"texto"` + literal **hexadecimal `&H`** (`&He` = 0x0E) + lixo → **erro de compilação**. Em `/SILENT` isso sai com **exit=1 e NENHUMA saída** (nem o log abre — `StudioMain` nem chega a rodar). Mesma armadilha com prefixo **octal `&O`** (`"x"&Output`). **Regra: SEMPRE espaço em volta do `&` de concatenação** — `"texto" & Hex(x)`. (Provado A/B 2026-06-25: `"v=0x"&Hex(n)` → exit 1 sem log; `"v=0x" & Hex(n)` → exit 0, loga `0xFF`.) **A vírgula-vazia de argumento opcional — `CreateFile(p,"cls","nome", , False, False)` — NÃO é problema, parseia normal.**
>
> 🔴 **Mais causas do mesmo sintoma "exit 1 e nenhum log":**
> **(a) isole ambiente × roteiro primeiro.** Um `.vbs` mínimo ("escreve um arquivo e sai") é o teste de 10 segundos
> que separa os dois. Outra instância do Studio aberta **não** causa esse sintoma.
> **(b) erro de SINTAXE do VBScript** — use `cscript //Nologo <arquivo>.vbs` como pré-validação: como o
> roteiro só tem `Const`/`Dim`/`Sub`/`Function` no topo, o cscript **compila sem executar** e aponta
> linha e coluna. ⚠️ Cuidado especial com **`oR` como nome de variável**: VBScript é case-insensitive e
> `oR` **é o operador `Or`** (*"Expected identifier"*).
>
> ⚠️ **O Studio abre o Domínio carregado no E3Server ao iniciar, antes do `/runscript` — com ou sem `/SILENT`**
> (medido no 7.0.618 sem `/SILENT` e no 7.0.699 com `/SILENT`, depois de um `E3Admin /Stop` sem `/Close`). Se o roteiro cria o
> próprio Domínio, o `CreateDomain` falha com *"Já existe um Domínio aberto. É necessário fechá-lo
> primeiro"* (`0x80004005`) — e, sem uma guarda que **aborte** aí, o roteiro segue e deixa uma **caixa
> modal** aberta segurando o foco. Comece com `Application.CloseDomain -1` e aborte se a criação falhar.
> (Rodar **sem** `/SILENT` é o normal quando o roteiro precisa **deixar o Studio aberto** para um gesto de
> GUI depois — por exemplo um teste de undo.)

**Validar a codificação do arquivo** (acento tem que sobreviver — UTF-16/UTF-8-BOM/cp1252):

```vb
Dim s : s = "çãé"
Application.Trace "codepoints=" & AscW(Mid(s,1,1)) & "," & AscW(Mid(s,2,1)) & "," & AscW(Mid(s,3,1)), True, True
' deve dar 231,227,233 — se vier outro, o arquivo é UTF-8 SEM BOM (lido como cp1252) -> reSALVE com BOM
```

**Erro de runtime tratado** (não abre caixa, sai 0): `On Error Resume Next` + `Err` + `On Error Goto 0`.

**Matriz de comportamento das amostras de teste (exit code; comportamento sem `/SILENT`)** — exit codes **reconfirmados empíricamente na 7.0.550** (2026-06-26: basic→0, exitcode→42, runtimeerror→1); `basic`→0 também reconfirmado na **7.0.551** (máquina **licenciada**, `/runscript` roda limpo):

| Amostra | Testa | Exit | Sem `/SILENT` |
|---------|-------|------|---------------|
| basic | Application + Trace + `Exit 0` | 0 | roda |
| exitcode | `Application.Exit 42` | **42** | — |
| noexit | termina SEM `Exit` | 0 (auto-close em `/SILENT`) | Studio fica aberto |
| **/SILENT sozinho** (sem `/runscript`) | 🆕 7.0.550: `/SILENT` exige `/runscript` | **1** | — |
| **modo demo** (sem licença) | 7.0.550: `/runscript` recusa demo; **7.0.551** refina (ver nota ↓) | **1** (não roda) | — |
| namedsubs | seleção de Sub `:Sub` / `:[My Sub]` | 0 | — |
| compileerror | erro de **compilação** | 1 | caixa de erro aparece |
| runtimeerror | divisão por zero (sem `On Error`) | 1 | caixa de erro de script |
| onerror | runtime tratado com `On Error` | 0 | sem caixa |
| subwithparam | Sub inicial COM parâmetro (inválido) | 1 | caixa "nº de args inválido" |
| empty | arquivo vazio → `StudioMain` não achada (até 7.0.626, com a Sub implícita; passe `:StudioMain`) | 1 | caixa "Sub não encontrada" |
| enc_cp1252 / utf8bom / utf16le / utf16be | acento sobrevive → codepoints 231,227,233 | 0 | — |
| enc_**utf8nobom** | ⚠️ UTF-8 **sem BOM NÃO** suportado → acento trocado | (lido como cp1252) | — |

**Erros de parsing da linha de comando:** `/runscript` sem arquivo (ou seguido de outro switch) → "requer o caminho de um arquivo (.vbs)"; switch desconhecido → "Opção inválida ou desconhecida"; Sub inexistente → exit 1 + "Sub não encontrada"; arquivo inexistente → exit 1 + "não foi possível ler o arquivo".

> 🔎 **Refinamento da recusa-demo na 7.0.551:** é um polimento sobre a recusa em modo DEMO já introduzida no 7.0.550; **o contrato observável NÃO muda** (demo → não roda; exit `1` com `/SILENT`, caixa de erro sem `/SILENT`). Em detalhe: (1) a recusa passa a usar o HRESULT específico **`E3_E_DEMOMODE`** (registrado no log); (2) a inicialização **propaga** o HRESULT real em vez de mascará-lo; (3) esse retorno passa a ser tratado também na verificação de erro de conexão e no **loop do diálogo de conexão** → se a recusa por demo ocorre durante o loop de reconexão, o Studio **encerra limpo (exit 1)** em vez de reabrir o diálogo num loop. 🟢 **A partir do 7.0.560** a recusa-demo faz parte do contrato liberado.

---

## Script skeleton (template)

Use the explicit `Sub [N Name_EventName]()` pattern so you can declare helpers at module level. See `creating-scripts-by-scripts` skill, section "Event-handler scripts: auto-wrap vs. explicit Sub".

```vb
' <BEGIN_BODY> Cole no CustomConfig do XSetup
Option Explicit

Dim g_log, g_ok, g_warn, g_err

Sub [0 XSetup_CustomConfig]()
    On Error Resume Next
    g_log = "" : g_ok = 0 : g_warn = 0 : g_err = 0

    LogSec "FASE 1: Tags"
    CriarOuConfigurarTag "Dados.Temperatura", 100, 0, 1000, 0
    CriarOuConfigurarTag "Dados.Pressao",     50,  0, 1000, 0

    LogSec "FASE 2: Alarmes"
    ' ... use helpers ...

    LogSec "FASE N: Scripts dos botoes"
    InjetarBotao "Tela1.BtnLogin", "Application.Login(True)"

    ' Final report
    Dim titulo, resumo
    If g_err = 0 And g_warn = 0 Then
        titulo = "Setup OK"
        resumo = g_ok & " operacoes OK."
    Else
        titulo = "Setup com " & g_err & " erros, " & g_warn & " avisos"
        resumo = g_ok & " OK, " & g_warn & " avisos, " & g_err & " erros."
    End If
    MsgBox resumo & vbCrLf & vbCrLf & g_log, vbInformation, titulo
End Sub

' --- Module-level helpers ---

Sub LogOk(msg)
    g_log = g_log & "  [OK] " & msg & vbCrLf
    g_ok = g_ok + 1
End Sub

Sub LogWarn(msg)
    g_log = g_log & "  [!]  " & msg & vbCrLf
    g_warn = g_warn + 1
End Sub

Sub LogErr(msg)
    g_log = g_log & "  [ERRO] " & msg & vbCrLf
    g_err = g_err + 1
End Sub

Sub LogSec(titulo)
    g_log = g_log & vbCrLf & "=== " & titulo & " ===" & vbCrLf
End Sub

' Cada helper com risco tem o SEU On Error Resume Next (o do Sub principal NAO vale aqui dentro:
' sem ele, um erro interrompe o helper em silencio e o log nao registra nada). E, antes de cada
' "Set x = GetObject(...)", um "Set x = Nothing": falhando a chamada, x fica Nothing e nao Empty
' (com Empty, "x Is Nothing" da erro -- e sob OERN o If ENTRA no Then).

Sub CriarOuConfigurarTag(caminho, maxVal, minVal, scanMs, tipoDemo)
    On Error Resume Next
    Dim parts, parentPath, tagName, parent, tag
    parts = Split(caminho, ".")
    tagName = parts(UBound(parts))
    parentPath = Replace(caminho, "." & tagName, "")

    Err.Clear
    Set parent = Nothing
    Set parent = Application.GetObject(parentPath)
    If Err.Number <> 0 Or parent Is Nothing Then LogErr "Pai nao encontrado: " & parentPath : Err.Clear : Exit Sub

    Set tag = Nothing
    Set tag = Application.GetObject(caminho)
    Err.Clear                                   ' nao existir ainda e o caso normal
    If tag Is Nothing Then
        Set tag = parent.AddObject("DemoTag", True, tagName)
        If Err.Number <> 0 Or tag Is Nothing Then
            LogErr "Falha criar " & caminho & " (" & Err.Description & ")"
            Err.Clear : Exit Sub
        End If
    End If
    tag.Maximum = maxVal : tag.Minimum = minVal
    tag.Scan = scanMs : tag.Type = tipoDemo
    If Err.Number <> 0 Then
        LogErr "Falha configurar " & caminho & " (" & Err.Description & ")" : Err.Clear
    Else
        LogOk caminho & " (max=" & maxVal & ", min=" & minVal & ")"
    End If
End Sub

Sub InjetarBotao(caminho, codigo)
    On Error Resume Next
    Dim btn, evt
    Set btn = Nothing
    Set btn = Application.GetObject(caminho)
    If Err.Number <> 0 Or btn Is Nothing Then LogWarn "Botao nao encontrado: " & caminho : Err.Clear : Exit Sub
    Set evt = Nothing
    Set evt = btn.ObjectEvents.Item("Click")
    If Err.Number <> 0 Or evt Is Nothing Then LogErr "Click nao encontrado em " & caminho : Err.Clear : Exit Sub
    evt.RemoveAll
    Set evt = btn.ObjectEvents.Item("Click")   ' RE-OBTER: RemoveAll invalida o handle em design-time
    Err.Clear
    evt.AddScript codigo
    If Err.Number = 0 Then LogOk "Script injetado: " & caminho _
    Else LogErr "AddScript falhou: " & caminho & " (" & Err.Description & ")" : Err.Clear
End Sub

Sub CriarLink(caminhoObj, propriedade, fonte)
    On Error Resume Next
    Dim obj, lnk, eLnk
    Set obj = Nothing
    Set obj = Application.GetObject(caminhoObj)
    If Err.Number <> 0 Or obj Is Nothing Then LogWarn caminhoObj & " nao encontrado" : Err.Clear : Exit Sub
    ' Links.Item de associacao INEXISTENTE da erro: sem o "Set lnk = Nothing" e a leitura do Err,
    ' o "If Not lnk Is Nothing" daria erro, o OERN entraria no Then e o link NUNCA seria criado
    Set lnk = Nothing
    Set lnk = obj.Links.Item(propriedade)
    eLnk = Err.Number : Err.Clear
    If eLnk = 0 And Not (lnk Is Nothing) Then LogOk caminhoObj & "." & propriedade & " ja linkado" : Exit Sub
    obj.Links.CreateLink propriedade, fonte, 0
    If Err.Number = 0 Then LogOk caminhoObj & "." & propriedade & " <- " & fonte _
    Else LogErr "Link " & caminhoObj & "." & propriedade & " falhou: " & Err.Description : Err.Clear
End Sub
' <END_BODY>
```

> 🔴 **CADA `Sub`/`Function` helper acima precisa do SEU PRÓPRIO `On Error Resume Next` no topo.** O OERN do `Sub` principal **NÃO se propaga** para helpers chamados (`CriarOuConfigurarTag`/`InjetarBotao`/`CriarLink`…) — sem o seu próprio OERN, um erro no helper aborta o resto dele **silenciosamente** (sintoma: o cabeçalho de fase loga, mas nada é criado). Detalhe em "Error handling pattern" abaixo.

---

## Idempotency rules

A good installer can run **N times safely** — each run reconverges to the same end state.

1. **Always check existence before creating.** Use `Application.GetObject(path)` first. If `Nothing`, create with `AddObject`. If exists, just re-apply properties.
2. **`RemoveAll`, then `AddScript`.** Otherwise scripts accumulate as separate "picks". Before **7.0.549** `RemoveAll` invalidated the event handle in design-time and the new script didn't persist unless you re-obtained it (`ObjectEvents.Item` again); fixed in 7.0.549 (same-handle measured OK on 7.0.652). Re-obtaining is harmless, keep it if the installer must also run on older builds. Confirm by reading back **after** saving.
3. **Check `Links.Item(prop)` before `CreateLink`.** If `Nothing`, create. Otherwise leave alone (or remove and recreate if forcing).
4. **Use `On Error Resume Next` + `Err.Clear`** between each operation. Don't abort on first error — log and continue.

### 🟢 Alterar uma aplicação que o usuário JÁ editou no Studio (em vez de reconstruir)

Fluxo que funcionou em várias rodadas de ajuste numa aplicação real (E3 7.0.633–655):

1. **Backup** do `.prj`/`.lib`/`.dom` em `_versoes\<data-hora>\` antes de cada rodada.
2. **Script de atualização idempotente** (`Update_IHM_<n>.vbs`): só altera o que mudou, testa existência antes de
   criar e termina o log com **`RESULTADO: OK`** ou **`RESULTADO: ERROS (<n>)`**.
3. **Roteiro de leitura** (`Probe_*.vbs`) que relê do projeto o que foi alterado (propriedades, `GetScript`,
   `Links`, geometria `X/Y/Width/Height`) e grava em log. Sem acesso ao Viewer, é **a** forma de validar: ajuste
   visual vira comparação de números, e a foto do usuário só confirma.

🔴 **Antes de QUALQUER `/runscript`, até de um roteiro só de leitura, veja se há um E3Studio VISÍVEL aberto**
(`Get-Process E3Studio`, janela com título). O roteiro fecha e reabre o Domínio, e **edições não salvas do usuário
se perdem**. Peça para salvar e fechar. `E3Admin /Stop` **retorna antes** de liberar os arquivos: espere os
processos saírem antes de copiar o backup.

🔴 **Nunca chame `E3Admin.exe`/`E3Studio.exe` com opções `/…` pelo Git Bash (MSYS).** Ele converte `/Start` em
`C:/Program Files/Git/Start`, e o E3 Admin mostra um erro **na tela do usuário**. Use PowerShell (ou
`MSYS_NO_PATHCONV=1` no Bash).

⚠️ **Não procure texto nos `.prj`/`.lib` com grep:** são arquivos compostos OLE, e as strings ficam quebradas entre
setores (falso "não achei"). Para conferir conteúdo, **leia o projeto por script no Studio** (passo 3).

🔎 **Fonte de pesquisa** antes de inventar API: os manuais `.chm` instalados (`Help\*_manual_script_ptb.chm`)
descompactam com `hh.exe -decompile <pasta> <arquivo.chm>` (chamado por `Start-Process -Wait`) e viram texto
pesquisável.

---

## Error handling pattern

> ⚠️ **Este `On Error Resume Next` no topo é do PATTERN DE INSTALLER** (multi-fase, não abortar na 1ª falha, **com checagem `Err.Number` por operação** + log acumulado). **NÃO** copie esse OERN para um script de evento simples (um `Click` que faz 1-2 coisas): lá ele **engole o erro de diagnóstico** e o botão falha mudo — prefira deixar a caixa de erro do Elipse estourar. Regra completa em [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md) ("RESSALVA — runtime/eventos").

```vb
On Error Resume Next      ' top of Sub

Err.Clear                 ' before each risky op
Set obj = parent.AddObject("DemoTag", True, "MyTag")
If Err.Number <> 0 Or obj Is Nothing Then
    LogErr "Falha (" & Err.Description & ")"
    Err.Clear             ' clear so next op starts clean
Else
    ' configure obj
End If
```

> 🔴 **`On Error Resume Next` é POR-PROCEDIMENTO — NÃO se propaga p/ Subs/Functions chamadas.** Se um helper não tem o seu próprio `On Error Resume Next` no topo, um erro nele **sobe** para o chamador (que faz resume-next) e o **resto do helper é abortado silenciosamente** — sintoma clássico: os cabeçalhos de fase logam, mas as operações dos helpers não logam nada e nada é criado. **Regra: todo helper `Sub`/`Function` precisa do próprio `On Error Resume Next` no topo.** (Confirmado na prática: helpers sem OERN abortaram um sweep inteiro até cada um ganhar o seu.)
>
> 🔴 **Checagem de existência confiável — `Set x = Nothing` ANTES do `GetObject`.** Sob OERN, se `Set x = Application.GetObject("Nome")` falha (objeto não existe), o `x` **mantém o valor anterior**; se veio só de `Dim x` (=`Empty`), `Empty Is Nothing` dá **False** → o `If x Is Nothing` não entra e você **pula a criação** achando que "já existe". Faça `Set x = Nothing` antes do `GetObject` para que `Is Nothing` funcione de verdade.

**Common errors and meanings:**
| `Err.Number` | Cause |
|--------------|-------|
| `438` | Object doesn't support this property/method (wrong class) |
| `424` | Object required (forgot `Set` or got `Nothing`) |
| `91` | Object variable not set |
| `7` | Out of memory (rare) — usually means infinite recursion |
| `5` | Invalid procedure call — bad argument types |
| `-2147xxxxxx` | Elipse-specific COM errors — check `Err.Description` |

---

## ⭐ Design-time API recipes (`Application.CreatePRJ`, `CreateFile`, `CreateFolder`)

> **Only available when CustomConfig fires from Studio's Screen editor** (not Viewer runtime).
> Calling these in Viewer raises an error — guard with `On Error Resume Next` and check `Err.Number`.

### Concepts: EcoFile vs EcoFolder

The Elipse Power data model has two top-level kinds inside a `.prj`:

- **EcoFile** — any object that can be inserted directly into a PRJ (DataServer, Screen, DBServer, Hist, Historian, AlarmConfig, AlarmServer, E3SectionReport, Viewer, Driver, Power objects). Created via `Application.CreateFile`. **Exceção: FrameSet existe no `.prj` mas NÃO é criável via `CreateFile`** (erro `0x80070057`, teste 2026-05-26) — porque **o Divisor não nasce solto**: crie o **Quadro** (`CreateFile "Panel.Frame"`, funciona) e o Divisor vem dentro dele, como `Item(1)`. Corrigido 2026-09-02, medido no 7.0.604 — ver `elipse-frame-viewer-setup`.
- **EcoFolder** — a folder for **organizing** EcoFiles inside the PRJ. Created via `Application.CreateFolder`.

Both share the same naming rules (see below).

### Create a new `.prj` from scratch

```vb
' Application.CreatePRJ(Filename)
' Adiciona ao Dominio corrente automaticamente.
' Extensao .prj eh adicionada se faltar.
' Sem caminho absoluto: relativo ao .DOM, ou caminho padrao do Windows registry.
Application.CreatePRJ "Mineracao"
```

> **⚠️ Dependencia obrigatoria:** `CreateFile` exige que o `.prj` ja exista e esteja **carregado no Studio**. Sem isso, voce vai ver erro `#-2147467259` ("O arquivo PRJ 'X.prj' eh invalido ou nao existe") em CADA chamada de CreateFile. Sempre comece o installer com `Application.CreatePRJ`:
>
> ```vb
> ' Padrao seguro - cria .prj se nao existir, REUTILIZA se ja existe:
> On Error Resume Next
> Application.CreatePRJ PRJ_NAME
> If Err.Number = 0 Then
>     ' criado agora
> Else
>     ' .prj ja existe -> reutiliza e segue. (Err 0x3A = arquivo solto no disco, capturavel; modal 0x80030050 = Dominio ja referencia o .prj -> ate o 7.0.549 o /SILENT headless fica esperando a caixa)
>     Err.Clear
> End If
>
> ' Agora CreateFile encontra o .prj (existente OU recem-criado):
> Application.CreateFile PRJ_NAME, "Panel.DataServer", "Dados", , False, False
> ```

> 🔔 **Re-run com `.prj` existente: o comportamento depende da BUILD.** Quando o `.prj` já existe no disco e há um Domínio que o referencia, `Application.CreatePRJ` *podia* mostrar o modal nativo `0x80030050` ("Não foi possível criar o projeto '…' … código de erro 80030050") que **`On Error Resume Next` não suprime** — mas em `/SILENT` headless isso MUDOU no 7.0.550.
> - ✅ **Headless `/runscript /SILENT`, a partir do 7.0.550:** a caixa do `CreatePRJ` e a de erro de runtime do script não
>   aparecem mais, e `CreatePRJ` devolve **`Err 0x3A` capturável** (sem Domínio e com `OpenDomain`). A supressão
>   **completa** das caixas internas é **a partir do 7.0.701**: em build anterior, rode sempre com timeout.
> - **Falhas que voltam como `Err`, sem parar o script:** `CreateDomain` em `.dom` existente (`0x80070050`),
>   `OpenDomain` inexistente/danificado (`0x80070002`/`0x80004005`), `CreatePRJ`/`CreateFile` com nome inválido `*`,
>   classe inexistente (`0x80004005`), `DeleteFile` inexistente (`0x80070057`), `AddObject` inválido, `Verify`, falta de
>   pilha do VBScript (`0x1C`), `CreateObject` de ActiveX inexistente (`0x1AD`) e `CloseDomain(0)` com pendência. A
>   partir do 7.0.701, também `EnableTagBehavior`, Fórmula com banco inexistente, `.lib` ausente e aviso de
>   compatibilidade de versão. Não medidos: ActiveX não registrado na Tela, provider Oracle legado e "Gerar tabela" da
>   página de propriedades. ⚠️ Evite recursão muito profunda (milhares de níveis) nos scripts do Studio.
> - ✅ **`MsgBox`/`MsgBoxEx` do PRÓPRIO script em `/SILENT`: SEMPRE aparece e SEMPRE bloqueia.** NÃO é intermitente nem suprimido. É **by design**: `MsgBox`/`MsgBoxEx` do script **continuam funcionando** (só as MsgBox INTERNAS do E3 é que são suprimidas). Logo **não é bug** — é o comportamento esperado. **Consequência prática: NUNCA use `MsgBox` em script headless** — ele SEMPRE deixa a automação parada esperando o OK; use log em arquivo.
> - ⚠️ **Para saber se uma automação parou numa caixa:** o exit code sozinho não prova; confira se o processo do Studio
>   terminou no tempo esperado e use timeout.
> - 🔴 **Builds < 550 (ex.: 549, com a supressão de modais só parcial): o modal aparecia** em `/SILENT` e o processo ficava esperando alguém clicar OK (visto na 549). Nessas builds → delete-first/nome único OBRIGATÓRIO (ver Path D).
> - **Studio interativo (qualquer build):** o diálogo aparece, você **clica OK**, o `Err.Number` é setado e o script segue — inofensivo.
> - **⚠️ `0x3A` ≠ `0x80030050`:** `CreatePRJ` num `.prj` solto no disco SEM Domínio que o referencie (ou 2× no mesmo run) **sempre** deu `Err 0x3A` (58, "File already exists"), capturável, SEM modal — em qualquer build. O modal `0x80030050` só surgia no caminho "Domínio já referencia o `.prj`" e só bloqueava headless em builds < 550.
> - 🔴 **Rebuild que apaga e recria `.dom/.prj/.edb`:** antes de apagar, **espere o runtime sair de verdade**. Depois de `E3Admin /Stop` + `/Close`, aguarde (com teto, ex.: 120 s) até não haver mais `E3Run` nem `E3IoServer`, e confira que **nenhum `E3Studio`** está com o Domínio aberto (inclusive o do usuário). Se algum continuar vivo, aborte. Com o arquivo ainda preso, o `CreatePRJ` dá `0x3A` e o resto do gerador falha em cascata.
> - ⚠️ **Regra geral:** mesmo no 550, **NUNCA use `MsgBox` em script headless** — ele SEMPRE aparece e espera o OK (ver achado acima) além de não comunicar nada num run automatizado (use log em arquivo). E prefira delete-first como padrão idempotente cross-version (cobre builds < 550, e o arquivo existente nunca é sobrescrito em `/SILENT`).

### 🔑 Descobrir o nome do PRJ corrente por script (`PathVolume`)

`CreatePRJ`/`CreateFile` exigem o **nome do `.prj`** — e nem sempre você o conhece (ex.: um instalador genérico que roda em qualquer projeto). **Solução confirmada empiricamente:** qualquer objeto de Tela expõe **`PathVolume`**, que é o **caminho completo do `.prj`** dono dele. Basta extrair o basename sem `.prj`:

```vb
' Dentro de um CustomConfig/Click numa Tela — pega o PRJ dono da Tela:
Dim prjPath, prjName
prjPath = Screen.Item("QualquerObjetoDaTela").PathVolume   ' ex.: E:\App\WaterCAD\projeto1.prj
prjName = prjPath
If InStrRev(prjName, "\") > 0 Then prjName = Mid(prjName, InStrRev(prjName, "\") + 1)
If LCase(Right(prjName, 4)) = ".prj" Then prjName = Left(prjName, Len(prjName) - 4)
' prjName = "projeto1" -> usa em CreateFile/CreatePRJ:
Application.CreateFile prjName, "Panel.DataServer", "Dados", , False, False
```

> Fecha o gap "preciso do nome do PRJ mas não tenho API pra obtê-lo". `PathVolume` também aparece no objeto `Screen` e nos demais objetos do projeto. **Confirmado empiricamente:** `PathVolume` → `…\projeto1.prj` → `CreateFile "projeto1", "Panel.DataServer", "Dados"` retornou `Err=0` e criou o DataServer.

### Add top-level objects to a `.prj`

```vb
' Application.CreateFile(prjName, className, fileName, folderName, runWizard=True, openView=True)
'   prjName     : nome do .prj (sem extensao). Deve estar aberto no Studio. NAO PODE SER VAZIO.
'   className   : classe EcoFile (ver tabela abaixo). Tem que estar LICENCIADA na versao em uso.
'   fileName    : nome do objeto. Vazio = usa default da classe ("DataServer1", etc., varia com idioma).
'   folderName  : caminho de pasta (use [colchetes] para nomes com espaco/acento/cedilha).
'   runWizard   : DEFAULT True. False para automacao silenciosa.
'   openView    : DEFAULT True. Idealmente igual a runWizard.
'                 Em MASSA passe SEMPRE False: cada vista aberta so e liberada ao fechar o
'                 Dominio e esgota USER/GDI do Studio (~171 Subestacoes com os 2
'                 argumentos omitidos; nao e defeito, e o que o script pediu).

' Cria os 9 containers principais sem dialogos:
Application.CreateFile "Mineracao", "Panel.DataServer",     "Dados",           , False, False
Application.CreateFile "Mineracao", "DB.AlarmServer",       "AlarmServer1",    , False, False
Application.CreateFile "Mineracao", "DB.AlarmConfig",       "ConfigAlarmes",   , False, False
Application.CreateFile "Mineracao", "DB.DBServer",          "BancoDados",      , False, False
Application.CreateFile "Mineracao", "DB.Hist",              "HistoricoNivel",  , False, False
Application.CreateFile "Mineracao", "Panel.Screen",         "TelaPrincipal",   , False, False
Application.CreateFile "Mineracao", "Panel.Screen",         "TelaGrafico",     , False, False
Application.CreateFile "Mineracao", "Panel.E3SectionReport","RelatorioNivel",  , False, False
Application.CreateFile "Mineracao", "Panel.Viewer",         "Viewer1",         , False, False
```

### ⚠️ Regras críticas (silenciosamente quebram referências se ignoradas)

| Regra | Consequência se violar |
|-------|------------------------|
| **`fileName` ≤ 32 caracteres** | Truncado silenciosamente. `Application.GetObject("NomeMaisLongoQue32CharsContinua")` retorna `Nothing`. |
| **Nome duplicado → auto-incremento** | `CreateFile` SEM checar existência cria "Dados", depois "Dados1", "Dados2"... — quebra idempotência. **Sempre faça `GetObject` antes.** |
| **`prjName` vazio** | Falha imediata. Mensagem clara. |
| **`className` não licenciado** | Ex: `Power.PowerFeeder` em E3 normal falha. Guarde chamadas Power com `On Error Resume Next` + `Err.Number` check. |
| **Tela nasce `20000×15000` Himetric (PEQUENA)** | Aparece minúscula vs a resolução real. Após `CreateFile "Panel.Screen"`, **redimensione** (`scr.Width`/`scr.Height` pela resolução-alvo; ex. 1920×1009 → `50800×26696`) e distribua objetos com layout em grade (cursor+gap, largura-pelo-texto, fontes explícitas). **não existe recurso de AutoSize** (`DrawString` nem tem a prop=438, nasce `1×1`; `CommandButton.AutoSize` aparece mas é no-op/inócuo) → dimensione `Width`/`Height` manualmente. Ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) §📐. |
| **`folderName` com caracteres especiais sem colchetes** | Path inválido. Use `"[Minha Pasta]"`, `"Pai.[Sub Pasta]"`. |
| **`runWizard=True` sem `openView=True`** | Wizard precisa do editor aberto. Mantenha ambos iguais. |

### Padrão idempotente correto

```vb
Sub CriarContainer(className, nome)
    ' Pre-checa existencia — auto-increment do CreateFile quebra idempotencia.
    Dim existente
    Err.Clear
    Set existente = Application.GetObject(nome)
    If Not existente Is Nothing Then
        LogOk nome & " ja existia"
        Exit Sub
    End If

    ' Valida tamanho do nome
    If Len(nome) > 32 Then
        LogErr "Nome '" & nome & "' tem " & Len(nome) & " chars (>32), seria truncado"
        Exit Sub
    End If

    Err.Clear
    Application.CreateFile PRJ_NAME, className, nome, , False, False
    If Err.Number = 0 Then
        LogOk nome & " criado (" & className & ")"
    Else
        LogErr "CreateFile " & nome & " falhou: " & Err.Description
        Err.Clear
    End If
End Sub
```

> 🔴 **Telas: use o objeto NATIVO de cada forma** (retângulo arredondado = `DrawTank`, nível = `VerticalPercentFill`,
> medidor = `DrawScale`, ligação = `DrawConnector`, símbolo = Galeria/bibliotecas) — nunca uma forma montada com
> vários primitivos. Tabela "preciso de X → use Y" em [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md).

### ClassName table

**Tabela OFICIAL e COMPLETA do `CreateFile`** — do Manual de Scripts do E3. São as **14 classes file-level (EcoFiles)** do E3. Os rótulos são os do próprio manual ("Objeto a ser Criado").

| Objeto a ser Criado | `ClassName` | Status empírico |
|---------------------|-------------|-----------------|
| Servidor de Dados | `Panel.DataServer` | ✅ teste 2026-05-26 |
| Tela | `Panel.Screen` | ✅ teste 2026-05-26 |
| Viewer | `Panel.Viewer` | ✅ teste 2026-05-26 |
| Relatório de Seção | `Panel.E3SectionReport` | ✅ teste 2026-05-26 |
| Quadro | `Panel.Frame` | ✅ **criável via CreateFile** (7.0.604) — nasce já com o seu Divisor como único filho (`Item(1)`) |
| Divisor (FrameSet) | `Panel.FrameSet` | ❌ não criável **solto** (`0x80070057`) — não nasce fora de um Quadro. **≥ 7.0.652:** dividir com `Divisor.Split(Dock, [Value])`, desfazer com `Unsplit` (só Studio); `AddObject "FrameSet"` num Divisor é recusado (`0x8004F018`) e `DeleteObject` de Divisor retorna `False`. **≤ 7.0.651:** acrescente painéis com `Divisor.AddObject "FrameSet"` (✅); só o `SplitDockPosition` fica na GUI |
| Banco de Dados | `DB.DBServer` | ✅ teste 2026-05-26 |
| Histórico | `DB.Hist` | ✅ teste 2026-05-26 |
| Storage | `DB.Historian` | doc oficial |
| Fórmula | `DB.Formula` | doc oficial |
| Configuração de Alarmes | `DB.AlarmConfig` | doc oficial |
| Servidor de Alarmes | `DB.AlarmServer` | doc oficial |
| Driver de Comunicação | `IODrv.IODriver` | doc oficial |
| Driver de Comunicação OPC | `IODrv.OPCDriver` | doc oficial |
| Driver de Comunicação OPC UA | `IODrv.UaDriver` | doc oficial |

#### Classes adicionais do **Power** (✅ Manual de Scripts do Power)
A tabela do Power lista, ALÉM das 14 do E3, estes objetos file-level Power:

| Objeto a ser Criado | `ClassName` |
|---------------------|-------------|
| Configuração do Power | `Power.PowerConfig` |
| Alimentador | `Power.PowerFeeder` |
| Subestação | `Power.PowerSubstation` |
| Linha de Transmissão | `Power.PowerTransmissionLine` |
| Parque Eólico | `Power.WindPowerPlant` |
| Planta Fotovoltaica | `Power.PhotovoltaicPowerPlant` |

> ✅ **Confirmados na tabela oficial do Manual de Scripts do Power:** os CONTÊINERES de topo do Power SÃO EcoFiles criáveis via `CreateFile`.
> ⚠️ **Distinção file-level vs item de modelo:** os contêineres (Alimentador/Subestação/Linha/Parque/Planta) + `PowerConfig` são **file-level** (`CreateFile`); os **equipamentos internos** (breakers, transformadores, bombas, válvulas…) são adicionados via **`CAD.AddItem(ParentId, Type)`** (Type SEM prefixo: `"Breaker"`, não `"PowerBreaker"`) — NÃO via `CreateFile`. Ver [`elipse-power`](../elipse-power/SKILL.md).
>
> 🟠 **Caminho de baixo nível (validado 2026-06-24):** os **data-objects `Power*` (prefixados)** nas Pastas do Power também aceitam **`AddObject`** — equipamento multi-instância OK; sub-componentes de nome fixo (grupos, fontes, estudos) entram **sem ObjectName**, um por pai; terminais e a fonte `Operator` nascem sozinhos. Mas o **canônico** é modelar no CAD (EDB) + `SyncDataObjects`. Ver [`elipse-power`](../elipse-power/SKILL.md).

#### Classes adicionais do **Water**

| Objeto a ser Criado | `ClassName` |
|---------------------|-------------|
| Configuração do Water | `Water.WaterConfig` |
| Sistema/Rede de Distribuição de Água | `Water.WaterDistributionNetwork` |
| Planta de Tratamento de Águas | `Water.WaterTreatmentPlant` |
| Estação | `Water.WaterStation` |
| Grupo de Tratamento | `Water.WaterTreatmentGroup` |

> Esses objetos Water são file-level (EcoFiles). Ainda NÃO constam na tabela oficial do Manual de Scripts (documentação em andamento).
> 🔑 **Duas camadas (resolve o `WDB` que aparece no painel):**
> - **Data object file-level** (criável por `CreateFile`): `Water.WaterConfig` + os contêineres acima.
> - **Elemento do modelo/CAD** (o que `WaterConfig.CAD.AddItem(ParentId, "WaterPump")` cria, e o que o painel de Propriedades mostra ao selecionar um item no editor do modelo): prefixo `Water.WDBWater…` (ex. `Water.WDBWATERDISTRIBUTIONNETWORK`). NÃO é a classe do `CreateFile`.
>
> ⚠️ Mesma regra do Power: contêineres + `WaterConfig` = file-level (`CreateFile`); equipamentos internos (bombas/válvulas/tanques) = `WaterConfig.CAD.AddItem`. Ver [`elipse-water`](../elipse-water/SKILL.md).

### 🧭 As 3 formas de CRIAR um objeto no E3 — `CreateFile` vs `AddObject` vs Agregado

Toda criação de objeto por script cai em **um de três mecanismos**. Escolher o errado = erro (`0x80004005`/`0x80070057`) ou falha silenciosa. (Base: tabela de ~243 classes de `AddObject`; 16 classes agregadas; + testes empíricos 2026-06-24, E3 7.0.547.)

| Mecanismo | O que cria | Como | Exemplo |
|---|---|---|---|
| **1. `CreateFile`** | **EcoFiles top-level** (14 do E3 + Power/Water — tabela acima) | `Application.CreateFile(prj, ClassName, nome, "", False, False)` | `CreateFile "Prj","DB.AlarmConfig","Alm","",False,False` |
| **2. `AddObject`** | **Classes-filho** (tags, objetos de tela, fontes de alarme, grupos/tags OPC, dynamics…) | `Set o = pai.AddObject(ClassName, True, nome)` | `area.AddObject("AnalogAlarmSource",True,"A1")` |
| **3. Agregado** | **Links/Binds, conexões de BD, AÇÕES de Pick** | criado **pelo objeto-pai** (coleção própria) — **NÃO** por `AddObject` | `obj.Links.CreateLink "Value","Dados.T.Value",0` |

#### Mecanismo 2 — `AddObject`: o que foi CONFIRMADO e o que é REJEITADO (testes 2026-06-24)

✅ **Funciona** (`Err=0`, filho criado e enumerado):
- `Screen.AddObject("DemoTag"/"E3Query"/"AppXQuery"/"DynamicMove"/"DynamicRotate"/"DrawRect", …)`
- `DataServer.AddObject("E3Query"/"AppXQuery"/"DemoTag"/"DigitalAlarmSource", …)` ← E3Query **persiste** em DataServer
- `AlarmConfig`/`Area`/`DataServer.AddObject("AnalogAlarmSource"/"DeadBandAlarmSource"/"DigitalAlarmSource"/"DiscreteAlarmSource"/"ROCAlarmSource", …)` — TypeName runtime = genérico `AlarmSource`; **free-insert**
- `OPCDriver.AddObject("OPCGroup", …)` → `OPCGroup.AddObject("OPCFolder"/"OPCTag", …)`

❌ **Rejeitado** (`-2147467259`/`-2147155975` "não permitido como filho" / "classe não encontrada"):
- `Viewer.AddObject("FrameSet", …)` → rejeitado (`0x8004FFF9`) porque **o Viewer já tem o seu Divisor raiz `_top`** (singleton auto-criado) — e não porque FrameSet seja GUI-only. Painéis num Divisor: `Divisor.AddObject "FrameSet"` funciona **até o 7.0.651**; **desde o 7.0.652 é recusado** (`0x8004F018`): use `Divisor.Split` — ver [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md). A tabela de classes, que lista Viewer como pai, está certa quanto à **hierarquia** (`_top` É filho do Viewer).
- `OPCDriver.AddObject("OPCFolder", …)` → OPCFolder é filho do **OPCGroup**, não do driver.
- `AlarmConfig.AddObject("AlarmFilter", …)` → AlarmFilter não é filho do AlarmConfig (vive numa Screen).
- `AddObject("AnalogLevelAlarm"/"DigitalAlarm"/"ROCAlarm", …)` → esses são **rótulos de família**, não ClassNames; use `*AlarmSource`.
- `DataServer.AddObject("DBServer"/"Hist"/"Historian"/"AlarmConfig"/"AlarmServer"/"Formula", …)` → são EcoFiles top-level → use `CreateFile`.

> ⚠️ **`DynamicMove`/`DynamicRotate` via `AddObject` num Screen FUNCIONAM** (confirmado por enumeração: `DM1(DynamicMove) DR1(DynamicRotate)`). **Ficam intencionalmente FORA da tabela de classes** (são transformações/comportamentos, não objetos no escopo da tabela). **Não é lacuna.** Nota empírica (não é item de tabela): `DrawRect.AddObject("DynamicMove")` foi **rejeitado** neste probe — como uma dynamic se acopla a um objeto de desenho específico precisa de re-verificação.

#### Mecanismo 3 — Agregados: criados pelo PAI, nunca por `AddObject`

São 16 classes cujo construtor é interno ao objeto-pai. **Tentar `AddObject` nelas falha.**

- **Links / Binds (5):** `AgSimple`, `AnalogBind`, `AnimationBind`, `MultiSourceBind`, `TableBind` — criados pela coleção de **Associações/Links** do objeto: `obj.Links.CreateLink "PropDestino", "Fonte", TipoBind`.
- **Conexões de BD ADO (5):** `DBAccessConnection`, `DBMySQLConnection`, `DBOracleConnection`, `DBPostgresConnection`, `DBSqlConnection` — uma por `SourceType`, criadas dentro de um objeto de acesso a BD (`DBServer`).
- **AÇÕES de Pick (6):** `PickOpenScreen`, `PickDoModal`, `PickSetValue`, `PickToggleValue`, `PickPrintReport`, `PickLaunchApp` — criadas na **configuração de Pick** de um objeto de Tela.

> 🔴 **"Pick" no E3 tem DOIS sentidos — não confundir:**
> - **(a) Pick de SCRIPT** = "Executar Script" — criado por `Event.AddScript`/`RemoveAll` (a armadilha do handle órfão pós-RemoveAll; skill [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md)).
> - **(b) AÇÃO de Pick** = ação configurável (Abrir Tela, Carregar/Inverter Valor, Imprimir Relatório, Executar Aplicação) — as 6 classes acima.
>
> ⚠️ **Lacuna conhecida:** o **API exato para criar uma AÇÃO de Pick por script** (provavelmente via a `PickList` do objeto, distinta do `AddScript`) **ainda não foi confirmado empiricamente** — não chutar. Documentar quando probado.

#### 📋 `AddObject` por classe: os três comportamentos (medido no Power 7.0.681)

Cada classe foi testada criando um **pai novo** e chamando `pai.AddObject(Classe, True)` **duas vezes, sem
ObjectName**, e depois uma vez com nome próprio. São **três comportamentos**:

| Comportamento | Como chamar | Exemplos |
|---|---|---|
| **Multi-instância** | `AddObject(Classe, True[, Nome])`, quantas vezes quiser | tags, objetos de tela, `Area`, `*AlarmSource`, `IO*`/`OPC*`/`Ua*`, `HistField`/`HistIndex`/`HistIndexField`/`HistPrimaryKeyField`, equipamentos e **medidas** do Power, comandos (`PowerDiscreteCommand`, `PowerStepCommand`…) |
| **Nome fixo, um por pai** | `AddObject(Classe, True)` **sem ObjectName** (ou com o próprio nome fixo) | `HistPrimaryKey` (`"PrimaryKey"`), grupos (`"Measurements"`, `"Commands"`, `"Protections"`, `"Interlocks"`), fontes de medida (`"Scada"`, `"Calculated"`…), os `*Study` do PowerConfig, internos da turbina eólica |
| **Criado automaticamente com o pai** | **nunca** por `AddObject`; acesse com `pai.Item("Nome")` | `FrameSet` raiz do Viewer (`_top`), `Fields`/`Indexes` do Hist, `Fields` do Historian, `PowerTerminal`/`WindTerminal`, `TopologyProcessorStudy`, fonte `Operator` de toda medida, `LoadSheddingEvents`, `PowerScenarioCommandGroup` |

- 🔴 **Nome fixo:** um ObjectName diferente do fixo dá **erro `0x5`**, e uma 2ª chamada no mesmo pai dá
  **`0x80004005`** ("Não é permitido adicionar um objeto do tipo … como filho de …"). O manual diz que um nome repetido
  "é automaticamente incrementado"; para essas classes isso **não vale**.
- 🔴 **Erro `0x5` com um nome próprio não quer dizer "classe não criável":** repita sem o ObjectName. É assim que
  entram `HistPrimaryKey`, as fontes, os grupos, os estudos e a cadeia de descarte de cargas (`LoadShedding*`). A lista
  por classe está em [`elipse-power`](../elipse-power/SKILL.md).
- O **2º argumento é o Boolean `Activate`**: `AddObject(Classe, True)` funciona; `AddObject(Classe, "Nome")` dá erro 13.
- **Objetos de topo** (Screen, Viewer, DataServer, servidores, Drivers, raízes Power/Water) = `CreateFile`, não `AddObject`.
- `OPCGroup`: o pai é o **Driver OPC** (`OPCDriver`); o "Driver de Comunicação" (`IODriver`) recusa.
- **Water: não revalidado** com a regra do nome fixo. Pelo padrão do Power, as fontes `Water*Source` e os grupos devem
  entrar sem ObjectName e o `WaterTerminal` deve ser automático; confirme com um teste antes de depender disso.

**Pais aceitos além dos documentados:**

| Classe | Pais extras aceitos (não declarados) | Peso |
|---|---|---|
| **E3Query** | `DataServer, Viewer, DataFolder, ViewerFolder` | **alto** — a lista documentada traz só `DrawGroup/E3SectionReport/Screen`; na prática aceita os mesmos contêineres dos tags |
| **AlarmFilter / AppXQuery / LinePrinter** | `DrawGroup` | menor (DrawGroup está contido numa Screen) |

> ✅ **Pais confirmados:** objetos gráficos (`DrawRect/DrawString/CommandButton/…`) **só** em `DrawGroup/Screen`; tags (`Demo/Internal/Counter/Timer`) nos 5 containers `DataFolder/DataServer/Screen/Viewer/ViewerFolder`; `*AlarmSource` free-insert (qualquer obj de servidor); `Area` só em `AlarmConfig/Area`; `ViewerFolder`; toda a hierarquia `OPC*`/`Ua*`/`IO*`; campos-folha (`HistField/HistIndex/HistIndexField/IStorageField`) inseridos nas suas coleções. **`OPCFolder` = filho de `OPCFolder/OPCGroup`**, não do `OPCDriver`.

> ⚠️ **Gotcha do retorno do `AddObject`:** algumas classes retornam um valor com `VarType=5` (não 9) **mesmo criando o filho com sucesso** (visto em `DemoTag`). O sinal confiável de criação é **`Err=0` + aumento na contagem de filhos do pai**, NÃO o `VarType` do retorno. Para usar o objeto recém-criado, re-obtenha-o via `pai.Item("Nome")` em vez de confiar no retorno do `AddObject`.

### Create folders for organization (EcoFolder)

```vb
' Application.CreateFolder(prjName, folderName, parentFolder)
'   prjName      : NAO pode ser vazio.
'   folderName   : vazio = "Pasta1" (default, varia com idioma). Truncado em 32 chars.
'                  Se existir, auto-incrementa.
'   parentFolder : caminho de pasta pai. Vazio = raiz. Use [colchetes] em nomes especiais.

Application.CreateFolder "Mineracao", "Tanques"               ' pasta na raiz
Application.CreateFolder "Mineracao", "Sensores", "Tanques"   ' subpasta de Tanques

' Pasta com caracteres especiais — colchetes obrigatorios no parentFolder:
Application.CreateFolder "Mineracao", "Detalhes", "[Acoes de Manutencao]"
```

### Delete objects (EcoFile)

```vb
' Application.DeleteFile(prjName, fileName, folderName)
'   prjName    : .prj existente carregado no Studio (caminho relativo ao .dom ou absoluto).
'   fileName   : nome do EcoFile a apagar.
'   folderName : omitido = raiz. Use [colchetes] para caracteres especiais.

Application.DeleteFile "Mineracao", "TelaAntiga"                ' da raiz
Application.DeleteFile "Mineracao", "SensorObsoleto", "Tanques" ' de dentro de pasta

' Filho de um objeto (ex.: pasta/tag dentro do DataServer) -- retorna Boolean de sucesso
ok = ds.DeleteObject("Silos")
```

> 🟢 **Remover antes de recriar (validado por `/runscript` em E3 x64 7.0.633, 08/10/2026):** `Application.DeleteFile "apptaginfo", "Viewer1"` (PRJ **sem extensão**, relativo ao Domínio) e `DataServer.DeleteObject "Silos"`. Assinaturas: `DeleteFile(PRJName, FileName, [Folder=""])`; `DeleteObject(ChildName) As Boolean`.

### Other design-time helpers

```vb
' Listar objetos do dominio
Dim files, f
Set files = Application.ListFiles("Panel.Screen")     ' so as Telas
For Each f In files
    Application.Trace "Tela encontrada: " & f.Name
Next

' Verificar erros do dominio
Application.Verify "C:\Mineracao\verify-log.csv", , 1   ' 1 = corrige automaticamente

' Bloquear undo durante operacao em massa (performance)
Application.BlockUndo

' Renomear pasta
Application.RenameFolder "Mineracao.Tanques", "TanquesMineracao"
```

### Detection helper — choose API based on context

Since `Application.CreatePRJ` errors out in Viewer runtime, you can detect the context defensively:

```vb
Dim ehStudio
On Error Resume Next
Err.Clear
' Tenta uma chamada inofensiva de design-time:
Dim ps : ps = Application.ProductString
ehStudio = (Err.Number = 0)
Err.Clear

If ehStudio Then
    ' Estamos no Studio editor - pode chamar CreatePRJ, CreateFile etc
    Application.CreateFile "MeuProj", "Panel.DataServer", "Dados", , False, False
Else
    ' Estamos no Viewer - usar API runtime
    Dim dados : Set dados = Application.GetObject("Dados")
    ' ... etc
End If
```

> **Caveat:** `ProductString` pode existir em ambos contextos — confira no seu ambiente. Alternativamente, declare uma flag manual no topo do script: `Const MODO_STUDIO = True`.

---

## Full project creation from scratch — example flow

```vb
Sub [0 XSetupCompleto_CustomConfig]()
    On Error Resume Next
    g_log = "" : g_ok = 0 : g_warn = 0 : g_err = 0

    Const PRJ = "Mineracao"

    LogSec "FASE 0: Containers (design-time API)"

    ' Cria containers - so funciona no Studio editor!
    Err.Clear
    Application.CreateFile PRJ, "Panel.DataServer",      "Dados",          , False, False
    Application.CreateFile PRJ, "DB.AlarmServer",        "AlarmServer1",   , False, False
    Application.CreateFile PRJ, "DB.AlarmConfig",        "ConfigAlarmes",  , False, False
    Application.CreateFile PRJ, "DB.DBServer",           "BancoDados",     , False, False
    Application.CreateFile PRJ, "DB.Hist",               "HistoricoNivel", , False, False
    Application.CreateFile PRJ, "Panel.Screen",          "TelaPrincipal",  , False, False
    Application.CreateFile PRJ, "Panel.Screen",          "TelaGrafico",    , False, False
    Application.CreateFile PRJ, "Panel.E3SectionReport", "RelatorioNivel", , False, False

    If Err.Number <> 0 Then
        LogErr "CreateFile falhou (" & Err.Description & "). Voce esta no Viewer? Dispare do Studio editor."
        Exit Sub
    End If
    LogOk "Containers criados via Application.CreateFile"

    LogSec "FASE 1: Tags Demo (runtime API)"
    ' Agora usa API runtime (AddObject) para criar filhos dentro dos containers:
    Dim dados, i, tag
    Set dados = Application.GetObject("Dados")
    For i = 1 To 4
        Err.Clear
        Set tag = Nothing
        Set tag = dados.AddObject("DemoTag", True, "Nivel" & i)
        If Err.Number = 0 And Not (tag Is Nothing) Then
            tag.Maximum = 100 : tag.Minimum = 0 : tag.Scan = 1000 : tag.Type = 0
        End If
        If Err.Number = 0 And Not (tag Is Nothing) Then
            LogOk "Nivel" & i
        Else
            LogErr "Nivel" & i & " (" & Err.Description & ")"
        End If
        Err.Clear
    Next

    ' ... continua: alarmes, historian fields, links, scripts ...
End Sub

' Helpers no nivel de modulo (LogOk, LogErr, etc.)
```

---

## Common AddObject + property recipes

> ⚠️ **Estas são receitas MÍNIMAS de esqueleto** para o instalador. Para configuração detalhada de cada objeto, **carregue as skills especializadas em paralelo**:
> - **Tags / DataServer** (InternalTag/DemoTag/CounterTag/TimerTag) → [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md)
> - **Historian / Hist** (HistField/HistIndex + Historian/Storage) → [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md)
> - **DBServer** (connection strings + SourceType) → [`elipse-dbserver`](../elipse-dbserver/SKILL.md)
> - **Alarmes** (5 tipos, severidades, AckArea, Shelve) → [`elipse-alarms`](../elipse-alarms/SKILL.md)
> - **E3Chart** (Pens/Axes/Legend/Queries) → [`elipse-e3chart`](../elipse-e3chart/SKILL.md)
> - **E3Browser** (FieldCollection, OnDrawRow/OnFormatCell) → [`elipse-e3browser`](../elipse-e3browser/SKILL.md)
> - **E3Query** (qtDBServer/qtStorage/qtOpcUa, FunctionType) → [`elipse-e3query`](../elipse-e3query/SKILL.md)
> - **E3SectionReport** (PDF/Excel export, FetchData) → [`elipse-e3report`](../elipse-e3report/SKILL.md)
> - **Controles de Tela** (DrawString/DrawPicture/animations) → [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md)
> - **MS Forms** (TextBox/ComboBox/ListBox) → [`elipse-msforms`](../elipse-msforms/SKILL.md)
> - **Viewer/Frame** (OpenScreen, navegação) → [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md)
> - **Drivers IO** (Modbus/OPC) → [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)
> - **Usuários/Grupos** ([?Server].Security) → [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md)
> - **XControl/Library** → [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)
> - **Cores/Unidades** → [`elipse-color-units-reference`](../elipse-color-units-reference/SKILL.md)

### Tag Demo with simulation
```vb
Set tag = Application.GetObject("Dados").AddObject("DemoTag", True, "Sensor1")
tag.Maximum = 100 : tag.Minimum = 0
tag.Period = 5000 : tag.Scan = 1000
tag.Type = 0     ' 0=Random, 1=Sine, 2=Square, 3=CurrentTime, 4=RampUp, 5=RampDown
```

### Internal Tag (storage)
```vb
Set tag = Application.GetObject("Dados").AddObject("InternalTag", True, "Status")
tag.Value = 0
tag.Retentive = True   ' persist across restarts
tag.DocString = "Status interno do sistema"
```

### Area + AnalogAlarmSource — esqueleto mínimo

```vb
Set cfg  = Application.GetObject("ConfigAlarmes")
Set area = cfg.AddObject("Area", True, "AreaSensores")
Set alm  = area.AddObject("AnalogAlarmSource", True, "AlmTemperatura")
alm.Source = "Dados.Temperatura.Value"
alm.Enabled = True
' ... configurar HiHi/Hi/Lo/LoLo + Limit + Severity + MessageText ...
```

> ⚠️ **Para configuração completa de alarmes** (5 tipos de AlarmSource —
> AnalogLevelAlarm/DeadBandAlarm/DigitalAlarm/DiscreteAlarm com SubConditions/ROCAlarm —
> + AlarmServer + AlarmFilter + E3Alarm display + 60+ counters + Severity assimétrico
> + AckArea com prefix match + Shelve/RemoveFromService), **carregue a skill
> [`elipse-alarms`](../elipse-alarms/SKILL.md)**. Esta seção mostra só o esqueleto AddObject mínimo
> para o instalador, não a configuração detalhada.

### Historian + HistField
```vb
Set hist = Application.GetObject("HistoricoDados")
hist.DBServer = "BancoDados"
hist.TableName = "TabelaSensores"
hist.ScanTime = 2000          ' grava a cada 2s

Set fld = hist.Fields.AddField("CampoTemp")
fld.Field = "Temperatura"     ' nome da coluna no banco
fld.Link = "Dados.Temperatura.Value"
fld.Type = 5                  ' 5=Double, 1=Integer, 7=String, 8=DateTime, 11=Boolean
fld.PrimaryKey = False
```

### DBServer Access
```vb
Set db = Application.GetObject("BancoDados")
db.UseCustomConnectionString = True
db.CustomConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;" & _
    "Data Source=C:\Projeto\Dados.accdb;Persist Security Info=False;"
db.ReconnectDelay = 5000
db.TimeOutCommand = 30
db.TimeOutConnection = 15
```

### Link `:` prefix for absolute paths
```vb
' Better performance for many links — `:` means "absolute from root":
obj.Links.CreateLink "Value", ":Dados.MeuTag.Value", 0

' Without `:` — relative to context (slower lookup):
obj.Links.CreateLink "Value", "Dados.MeuTag.Value", 0
```

**BindType values:** `0`=Simple, `1`=Bidirectional, `2`=Analog, `3`=Digital, `4`=Table, `5`=Reverse, `6`=Multiple.

> **BindType=3 (Digital) — `IAnimationBind`, friendly "Conexão Digital"** (validado empírico 2026-06-26): source **BOOLEANO** + 2 valores fixos `bind.OnValue` (True) / `bind.OffValue` (False), ambos `VARIANT`; **sem `InsertRow`/`Item`/`Count`** (≠ `TableBind`). `bind.Type` lê o tipo, `bind.Source` o caminho. Friendly dos demais: 2=`AnalogBind` "Conexão Analógica", 4=`TableBind` "Conexão por Tabela", 6=`MultiSourceBind` "Conexão Múltipla". Detalhe + exemplo em [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md). (O coclass interno é `AnimationBind`/`bsAnimation` e a aba de config no Studio é "Animação", mas o nome do tipo p/ o usuário é "Conexão Digital".)

---

## What this pattern CANNOT do (limitations)

These require Studio (design-time tooling), not runtime scripts:

- Creating Screens (the Tela objects themselves)
- Creating XControl **definitions** with XProperties in a library
- Creating E3SectionReport with Sections, Field positioning, and DataField mappings (from 7.0.654 also scriptable in Studio via `Application.LoadReport` + `Sections.Item(...).AddItem`)
- Configuring FrameSet → Screen mappings in the Viewer
- Adding image files to project Resources

E o inverso, o que um script **do Studio** (CustomConfig no Studio, `Setup_Studio.vbs`, `/runscript`) não pode fazer:

- 🔴 **Ativar/desativar objetos — mudança de comportamento a partir do 7.0.654.** `Obj.Activate`/`Obj.Deactivate` dá `0x8004F018` ("Este método não pode ser usado em scripts executados no Studio.") e o objeto continua inativo, inclusive o recém-criado pelo script. Receita antiga que "ativava para testar" no Setup_Studio (ex.: `driver.Activate` antes de um `Refresh`) para de funcionar; o `On Error Resume Next` esconde a recusa, então confira o `Err`. Até o 7.0.653 o objeto rodava dentro do Studio. O teste do objeto rodando vai para o runtime.
- **Chamar métodos de runtime do Viewer — a partir do 7.0.660.** `DoModal`, `GetFrame`, `Exit`, `IsWebViewer` e os demais métodos que dependem do ambiente de execução dão `0x8004F018` ("Este método só pode ser usado em scripts executados no Viewer."). Até o 7.0.659 essas chamadas não eram recusadas no Studio: não use o retorno de `DoModal` ali (devolvia 2 sem abrir nada) nem chame `Viewer.Exit` num script do Studio (fecha o Studio). Propriedades de configuração como `InitialScreen` continuam editáveis.

Detalhe em [`elipse-studio`](../elipse-studio/SKILL.md) §3.

**Workflow recommendation:** **prefira gerar via VBS sempre que possível** — combinando este pattern com as skills especializadas (alarms, screen-objects, frame-viewer-setup, etc.). Use **CSV import** ([`import-and-export-e3objects`](../import-and-export-e3objects/SKILL.md)) **apenas como fallback** quando há centenas/milhares de objetos repetitivos OU planilha já pronta do cliente. A recomendação atual é VBS-first.

---

## Multi-phase + self-reporting structure

A good installer has clearly delineated phases with a final report. Recommended phases (adapt as needed):

```
=== FASE 1: Tags ===
=== FASE 2: DBServer ===
=== FASE 3: Historian ===
=== FASE 4: Alarmes ===
=== FASE 5: Validacao de pre-requisitos ===     (warn if missing)
=== FASE 6: Links nas Telas ===
=== FASE 7: Scripts dos botoes ===
=== FASE 8: Validacao de objetos manuais ===     (warn if missing)
=== FASE 9: Usuarios e Grupos ===                (ver skill elipse-security-users-groups)
```

> **FASE 9** uses the runtime security API (`[?Server].Security.Users/Groups`) to create users, groups, set passwords and manage membership. See [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) for the full reference. Note: per-permission overrides (e.g., "deny AckAlarms for Manutencao") are NOT scriptable and remain manual.

Each phase calls helpers like `CriarOuConfigurarTag`, `CriarLink`, `InjetarBotao` and logs OK/Warn/Err. Final MsgBox shows aggregate counts + full log — copy-pastable for diagnostics.

**Title formatting based on result:**
- `0 errors, 0 warnings` → "Setup OK"
- `0 errors, N warnings` → "Setup OK com N avisos" (missing screens/manual objects)
- `N errors, M warnings` → "Setup falhou (N erros)" — actionable

---

