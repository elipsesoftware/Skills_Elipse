---
name: creating-scripts-by-scripts
description: >
  AUTORIDADE sobre VBScript em eventos do E3/Power. **DEFAULT e Case A INLINE**:
  CustomConfig/Click/OnPreShow/OnStartRunning/evento NAO declara Sub/Function nem Option
  Explicit (erro 800A03EA); Case B so com confirmacao. **GetScript LE scripts.** **Roda
  VBS por /runscript (7.0.545+, passe "x.vbs:StudioMain"); Application.SaveAll/Exit
  scriptaveis** (Exit aborta o chamador). **RemoveAll+AddScript no
  mesmo handle ok desde 7.0.549.** **Associacoes via Links.CreateLink(prop,fonte,BindType):**
  0 Simples / 2 Analogica / 3 **Conexao Digital** (OnValue/OffValue, source BOOLEANO;
  NAO TableBind p/ booleano) / 4 Tabela. Parent.Item e UNIVERSAL (Screen.Item so visual).
  Application.EnumMembers: propriedades de qualquer objeto (7.0.669+).
  Triggers: "CustomConfig", "Click", "OnPreShow", "OnStartRunning", "Case A", "Case B",
  "800A03EA", "gerar script", "AddScript", "RemoveAll", "/runscript", "StudioMain", "GetScript",
  "CreateLink", "BindType", "Conexao Digital", "Name redefined", "EnumMembers",
  "listar propriedades".
---

# Creating Scripts by Scripts - Elipse Power

This skill provides the complete reference and patterns for generating VBScript scripts programmatically in Elipse Power. The core idea is using the `ObjectEvents` property, the `Events` collection, and the `AddScript` method to attach script code to object events at runtime.

---

## 🚨 REGRA #1 — DEFAULT é Case A INLINE (LER ANTES de gerar qualquer código)

Ao gerar **VBScript que vai num evento Elipse** (CustomConfig, Click, OnPreShow, OnStartRunning, AfterStart, OnHide, OnShow, etc.) — incluindo o texto passado para `evt.AddScript "código"` — o **DEFAULT é Case A inline:**

| ❌ NÃO PODE no Case A | ✅ FAÇA |
|----------------------|---------|
| `Option Explicit` em qualquer lugar | Omitir Option Explicit |
| `Sub Foo() ... End Sub` aninhado | Inline o código direto |
| `Function Bar() ... End Function` aninhado | Inline ou repita |
| `Sub [0 Nome_CustomConfig]() ... End Sub` | Só corpo, sem wrapper |
| Helpers reutilizáveis (LogOk, CriarBotao) declarados como Sub | Inline tudo OU iterar arrays |

### Erros de compilação se quebrar a regra

```
XControl1.CustomConfig: 3 erros em 'Executar Script'.
Expected statement: Option Explicit
Syntax error: Sub [0 XSetup_CustomConfig]()
Expected statement: End Sub
```

(Erro `800A03EA` — `Expected statement` ou `Expected 'End Sub'`.)

### 🔴 Parâmetros do evento no corpo inline = nomes da type library

O Studio embrulha o corpo no `Sub` que ele mesmo gera, com os parâmetros **com o nome da type library** do
evento. Ex.: `OnPreShow` gera `Sub Tela1_OnPreShow(Arg)` (assinatura `OnPreShow(Arg)`). No corpo use **`Arg`**.
Escrever `vArg` lê uma variável **não declarada = Empty** (sem `Option Explicit`, nada avisa), e parece que o
argumento "chegou vazio". Na dúvida, leia o cabeçalho com `evt.GetScript(1, True)`.

🔴 **Variável "solta" com nome de propriedade do dono do evento NÃO é variável.** O corpo roda no escopo do objeto,
então em script de Tela/objeto de Tela um `x = ...` sem `Dim` escreve na propriedade **`X`** do objeto (Double).
Medido no Viewer 7.0.656: `x = Empty` vira `0` (VarType 5), `x = "texto"` dá **0xD Type mismatch** e
`x = <Boolean vindo de outro objeto>` dá **0x80004005** — o que parece um falso "leitura bloqueada". Use nomes que
não colidam (`vr`, `ret`) ou `Dim` local; o mesmo vale para `y`, `Width`, `Name`, `Value`...

### Restringir um script JÁ existente sem reescrevê-lo

Para condicionar um `Click` gerado antes (ex.: só administradores), **envolva o corpo original**, em vez de
inserir um `Exit Sub` no topo:

```vb
If Application.IsUserMemberOfGroup("ADM") Then
    ' ... corpo original, intacto ...
Else
    MsgBox "Comando restrito ao grupo ADM."
End If
```

Fica Case A puro e reversível: `GetScript(1)` → embrulhar → `RemoveAll` → `AddScript` (até o 7.0.548, re-obter o evento entre os dois — ver gotcha 🔴 "Após Event.RemoveAll").
O padrão de permissão está na [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md).

### Quando usar Case B (corpo livre com Sub explícito)?

**APENAS** se o usuário **confirmou explicitamente** que o editor de CustomConfig está completamente vazio (Case B). Sintomas de Case B:
- Editor abre sem o cabeçalho `Sub NomeXControl_CustomConfig()` pré-fornecido
- Usuário disse explicitamente "editor está vazio" / "case B" / "vou apagar o Sub padrão"

**Sem essa confirmação → Case A inline.** Pergunte se houver dúvida:

> "Você quer Case A (inline, sem declarar Sub) ou Case B (Sub completo + helpers)? Default seguro é Case A. Case B exige editor totalmente vazio."

### Template Case A — inline com counters + arrays

> ℹ️ **`"Dados"` nos exemplos é PLACEHOLDER** (nome-convenção do wizard "Aplicação Padrão", varia por projeto) — não é caminho fixo. Antes de `GetObject("Dados").AddObject(...)`, valide `Is Nothing` (ou crie o DataServer com nome conhecido). Padrão completo em [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md).

```vbscript
' Case A — sem Option Explicit, sem Sub, sem helpers
On Error Resume Next

Dim logTxt, okN, errN
logTxt = "" : okN = 0 : errN = 0

' Loop sobre array de definições (substitui múltiplas chamadas a helper Sub):
Dim defs, i, def, tag
defs = Array( _
    Array("Nivel1", 100, 0), _
    Array("Nivel2", 100, 0), _
    Array("Nivel3", 100, 0) )

For i = 0 To UBound(defs)
    def = defs(i)
    Err.Clear
    Set tag = Nothing                                   ' falhando o AddObject, nao sobra o tag da volta anterior
    Set tag = Application.GetObject("Dados").AddObject("DemoTag", True, CStr(def(0)))
    If Err.Number = 0 And Not (tag Is Nothing) Then
        tag.Maximum = def(1) : tag.Minimum = def(2)
    End If
    ' UM ponto de leitura do Err por definicao (criar E configurar): sem isso, um erro no
    ' Maximum "vaza" para a volta seguinte e reprova um tag que deu certo
    If Err.Number = 0 And Not (tag Is Nothing) Then
        okN = okN + 1
        logTxt = logTxt & "[OK] " & def(0) & vbCrLf
    Else
        errN = errN + 1
        logTxt = logTxt & "[ERR] " & def(0) & ": " & Err.Description & vbCrLf
    End If
    Err.Clear
Next

MsgBox okN & " OK, " & errN & " ERR" & vbCrLf & vbCrLf & logTxt
```

---

## Core Concepts

### Language and Object Access
- Elipse Power uses **VBScript** as its scripting language.
- Scripts are bound to **events** on objects.
- Access objects via `Application.GetObject("Path.To.Object")` (works in Server and Viewer).
- Access a Screen's children via `Screen.Item("Name")` (from a **visual** object's event / the Screen's own event) **or** `Parent.Item("Name")` (**universal** — works from ANY object, including non-visual Tags). ⚠️ `Application.GetObject("Tela.Filho")` does **NOT** reach a Screen child in a script (`80004005`) — see the table.
- Use `Set` for object references: `Set obj = Application.GetObject("...")`.
- 🔴 **Script executado no Studio (CustomConfig no Studio, `/runscript`) não ativa nem chama runtime:** `Obj.Activate`/`Obj.Deactivate` dá `0x8004F018` a partir do **7.0.654** (mudança de contrato). Os métodos de runtime do Viewer (`DoModal`, `GetFrame`, `Exit`, `IsWebViewer`…) dão `0x8004F018` a partir do **7.0.660**; até o 7.0.659, `DoModal` no Studio voltava sem erro e sem efeito — não use a ausência de erro como prova de que rodou. Confira o `Err` mesmo sob `On Error Resume Next`. Ver [`elipse-studio`](../elipse-studio/SKILL.md) §3.

### Object Access by Context

**O método depende de A QUEM o script pertence** (confirmado empiricamente — erros `80004005` / `800A01A8`):

| Contexto — de QUEM é o script | Pegar o objeto | Observação |
|---|---|---|
| Tag de DataServer, driver, DBServer, objeto de servidor (qualquer contexto) | `Application.GetObject("Dados.MinhaTag")` | navega a hierarquia de **servidor/dados** (NÃO entra em filho de Tela) |
| Script da **própria Tela** (`Tela_Click`, `OnPreShow`) | `Item("Filho")` **ou** `Screen.Item("Filho")` | `Item` = filho do objeto que chamou (= a Tela) |
| Objeto **VISUAL** da Tela (Click de botão, evento de DrawString) | `Screen.Item("Irmao")` | **NÃO** use `Item("Irmao")` — buscaria um filho do botão, não da Tela |
| Objeto **NÃO-VISUAL** (UserEvent/evento de **Tag** filha da Tela) | `Parent.Item("Irmao")` | `Screen` **NÃO existe** aqui → erro `800A01A8 'Objeto necessário: Screen'` |
| **Qualquer** objeto → irmão (forma **UNIVERSAL**) | `Parent.Item("Irmao")` | `Parent` = container imediato, existe em **todo** objeto (visual ou não) |
| XControl `CustomConfig` (**design-time**) | `Screen.Item("Filho")` ou `For Each o In Screen` (casar `.Name`) | enumerar é mais robusto em design-time (ver gotcha 🔴 do `RemoveAll`) |

> **🔴 `Application.GetObject("Tela.Filho")` NÃO alcança filho de Tela em script de evento** — dá `80004005` ('caminho de objeto inválido / objeto não existe'). `GetObject` navega a hierarquia de **servidor/dados** (DataServers, tags, drivers, `[?Server]`), **não** os filhos visuais de uma Tela. ⚠️ Não confunda com o **resolver de Links/associações** (ex.: `obj.Links.CreateLink "Value", "Tela.Filho.Value"`): é OUTRO mecanismo, que **resolve** `Tela.Filho.Value` (por isso os Links funcionam com esse caminho), mas o `GetObject` em script de evento **não**. Para alcançar um irmão/filho de Tela em runtime: `Screen.Item` (objeto visual) ou `Parent.Item` (qualquer objeto, inclusive Tag).

> **XControl CustomConfig pattern (confirmed):** The `CustomConfig` event of an XControl is the standard entry point for injecting scripts into Screen objects at runtime. Use `Screen.Item("ButtonName").ObjectEvents.Item("Click")` to access any button on the same screen. The XControl must be on the **same screen** as the target buttons — `Screen` in this context refers to the XControl's parent screen.

> 🟢 **Contexto `/runscript` (sem XControl) — disponível desde 7.0.545 (em versão liberada a partir do 7.0.560):** dá pra rodar um VBS standalone no Studio por linha de comando (`E3Studio /runscript "x.vbs:StudioMain"`), com o `Application` (design-time) exposto; a Sub inicial é **sem parâmetros**. 🔴🔴 **Passe SEMPRE a Sub na linha de comando:** até 7.0.626 a omissão caía em `StudioMain`, mas **a partir do 7.0.627 sem `:Sub` a Sub não é chamada** — roda só o código global — e o Studio sai com exit 0 sem log; erro não tratado no código global reprova a execução e a Sub não roda (verificado no Power 7.0.642; detalhe em [`elipse-studio`](../elipse-studio/SKILL.md) §1). Junto vieram **`Application.SaveAll()`** (≥ 7.0.542 — salva tudo, equivalente scriptável do Ctrl+Shift+S) e **`Application.Exit([ReturnLevel],[SaveOption],[DomainOption])`** (≥ 7.0.545 — fecha o Studio e **ABORTA** o script chamador; nenhuma linha após o `Exit` roda, nem com `On Error Resume Next`). Detalhes, encodings aceitos e builds mínimos em [`elipse-project-installer`](../elipse-project-installer/SKILL.md) (**Path D**).

> 🧪 **Precisa observar algo que muda POR FORA no meio da sessão** (o Domínio trocado pelo E3Admin, um arquivo reescrito por outro processo)? O `/runscript` é síncrono — o padrão é o script **esperar um arquivo-bandeira** que o ator externo cria. Receita, armadilhas (falso PASS do teto, espera 100% CPU) e o que **não** assumir sobre eventos do servidor durante a espera: [`elipse-project-installer`](../elipse-project-installer/SKILL.md) → "Esperar um evento EXTERNO no meio da sessão".

### The Script Generation Pattern

Every "script that creates a script" follows this flow:

```
1. Get target object     → Application.GetObject("...") (server/data) · Screen.Item("...") (filho de Tela, visual) · Parent.Item("...") (irmao, qualquer objeto)
2. Access its events     → obj.ObjectEvents
3. Select the event      → eventos.Item("EventName")  -OR-  eventos.AddUserEvent(...)
4. Clear existing scripts→ evento.RemoveAll  (if replacing)
4b. (só builds ≤ 7.0.548) RE-FETCH → Set evento = obj.ObjectEvents.Item("...")  (até o 7.0.548 o RemoveAll deixava o handle STALE em design-time; dispensável a partir do 7.0.549 — ver gotcha 🔴)
5. Add new script body   → evento.AddScript "code here"
6. (Optional) Execute    → obj.RunEvent "EventName"
```

### Standard Entry Point: XControl CustomConfig

The most common pattern for injecting scripts into Screen objects is via the `CustomConfig` event of an XControl placed on the same screen:

1. Add an XControl to the screen in Elipse Power Studio
2. Open its `CustomConfig` event and paste the master script
3. In Viewer: right-click the XControl → **Configurar**
4. The script runs once, injecting code into all target buttons/objects
5. From that point, the buttons have their scripts permanently

> 🟢 O passo 3 tem versão por script: `inst.RunEvent "CustomConfig"` (validado só numa instância de XObject de pacote, `hpXMLCatalog`, 7.0.633 — ver § RunEvent Method).

---

## Critical Rules for AddScript

These rules are essential — violating them causes silent failures or runtime errors:

1. **Never include `Sub`/`End Sub`** in the `AddScript` parameter. Pass only the body of the script. The Elipse Power engine wraps it automatically. If you include `Sub`/`End Sub`, the script will fail. *(Exceção avançada: a técnica do **"Sub balanceado"** — ver seção "Técnica avançada" mais abaixo — usa deliberadamente um `End Sub` + `Sub` dummy para conseguir declarar `Class`/`Function` em nível de módulo. Use só quando precisar mesmo de uma `Class`.)*

2. **Escape quotes with double-double-quotes**: inside the string passed to `AddScript`, use `""` to represent a literal quote. For example: `evt.AddScript "MsgBox ""Hello"""`.

3. **Use `vbCrLf` for multiline scripts**: concatenate lines with `& vbCrLf &` to build multi-line script bodies.

4. **`AddScript` adds, it does not replace**: calling `AddScript` multiple times adds multiple script picks to the event. To replace, call `RemoveAll` first. **Até o 7.0.548**, em design-time, era preciso re-obter o evento (`ObjectEvents.Item` de novo) ENTRE o `RemoveAll` e o `AddScript`, senão o novo script não persistia (`RemoveAll` invalidava o handle; ver gotcha 🔴 "Após Event.RemoveAll"). **A partir do 7.0.549** o mesmo handle funciona; re-obter só se o script tiver de rodar também em build ≤ 7.0.548 (é inofensivo nos novos).

5. **Empty string is valid**: `evt.AddScript ""` is allowed.

6. 🔴 **`AddScript` vive no EVENTO, não no objeto.** `obj.AddScript "OnShow", texto` devolve **`438`**;
   a forma certa é `obj.ObjectEvents.Item("OnShow").AddScript texto` (medido em 7.0.618, ao instalar um
   `OnShow` numa Tela por script).

---

## 🔴 Antes de rodar por `/runscript`: dois minutos que poupam uma hora

🔴 **Todo código executável dentro de `Sub`.** Num `.vbs` gerado, uma instrução fora de `Sub` (no nível do módulo) roda quando o script é CARREGADO, antes de o `StudioMain` abrir o log, e o erro dela não deixa rastro. No nível do módulo ficam só `Const`, `Dim` e os blocos `Sub`/`Function`.

**1. Valide a sintaxe com o `cscript` — de graça.** Um `.vbs` com erro de sintaxe rodado por
`E3Studio.exe /silent /runscript` **sai em ~1 s com exit 1 e NAO gera log nenhum**: nem o arquivo de log do
próprio roteiro, nem mensagem. Parece problema de ambiente e não é. Como estes roteiros têm só
`Const`/`Dim`/`Sub`/`Function` no topo (a execução começa na Sub passada na linha de comando, `"x.vbs:StudioMain"`), o
`cscript` **compila e não executa nada** — e aponta linha e coluna:

```powershell
cscript //Nologo meu_roteiro.vbs     # vazio = sintaxe OK
```

⚠️ **Encoding p/ o `cscript`:** ele **recusa UTF-8 com BOM** — *"Invalid character"* em **(1, 1)**, falso erro de sintaxe (reproduzido com `cscript //Nologo //E:vbscript`). Grave em **UTF-16 LE** (com BOM): serve ao `cscript` **e** ao `/runscript` (que aceita UTF-16, UTF-8 com BOM e cp1252 — ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md) § encoding). ASCII puro serve aos dois também.

**2. ⚠️ `oR` não pode ser nome de variável.** VBScript é case-insensitive, então `oR` **é o operador
`Or`**: `Dim e, oDef, oR` dá *"Expected identifier"*. Use
`oRect`, `oObj`, etc. (o mesmo vale para `oN`/`On`, `iF`, `tO`…).

**2b. 🔴 `Dim` local com o nome de uma `Const` global a ANULA — sem erro.** Case-insensitive: `Dim base`
dentro do `StudioMain` **sombreia** o `Const BASE` do módulo, e ali `base` vale **Empty**. Medido em
7.0.633 (08/10/2026): o log foi parar na pasta corrente e o `OpenDomain` procurou o `.dom` no lugar errado.
No **mesmo escopo** (ambos no módulo) o compilador recusa: *"Name redefined"*. (Os dois comportamentos
reproduzidos no `cscript`.) **Regra:** prefixe as constantes (`C_BASE`, `C_ARM`) e nunca reuse o nome numa variável.

**2c. 🔴 `Dim` local com o nome de uma `Sub`/`Function` do módulo também a ANULA — e as chamadas somem sem erro.**
Mesma causa do 2b: `Dim a` dentro de uma rotina sombreia a `Sub A` do módulo; ali, `A "x", "y"` passa a
ser uma linha inválida sobre a variável, e com `On Error Resume Next` a chamada simplesmente **não acontece**.
Medido no Power 7.0.680: um script cujas verificações eram feitas pela `Sub A` perdeu 14 delas do relatório
sem nenhuma mensagem. **Regra:** nomes de variável locais nunca iguais aos de rotinas do módulo
(use `itA`, `objA`); desconfie de uma contagem de itens que caiu sem motivo.

**2d. Operadores da linguagem não servem como nome de `Sub`/`Function`/variável.** `Sub Imp(...)` não
compila: *"Expected identifier"* (`800A03F2`) e o `/runscript` desiste sem rodar nada (medido no Water
7.0.680). `Imp` é o operador de implicação; valem o mesmo `Eqv`, `Xor`, `Mod`, `Is`, `And`,
`Or`, `Not` — e, por ser case-insensitive, qualquer grafia deles (ver o item 2).

**3. 🟢 Outro E3Studio aberto não bloqueia os `/runscript` seguintes** — mesmo parado num script ou numa caixa,
a nova chamada roda o script e sai normalmente. Diante de "exit 1 sem log", procure a causa no roteiro (sintaxe,
Sub de entrada, nome do arquivo); encerrar instâncias que sobraram é só higiene.

**4. ⚠️ O Studio abre o Domínio CARREGADO no E3Server antes de rodar o roteiro — COM ou SEM `/silent`** — e
aí o `CreateDomain` falha com *"Já existe um Domínio aberto. É necessário fechá-lo primeiro"* (`0x80004005`).
O gatilho clássico é **`E3Admin /Stop` sem `/Close`**: o `/Stop` para o runtime mas **deixa o Domínio carregado**; só o
`/Close` descarrega. Medido no Power 7.0.699: depois de `/Start` + `/Stop`, um `/runscript ... /SILENT` começou com
`GetObject("Dados")` resolvendo, o `CreateDomain` deu `0x80004005` e, após `Application.CloseDomain -1`, o mesmo
`CreateDomain` deu `Err=0`.
**Regra: todo roteiro que cria ou abre Domínio começa com `Application.CloseDomain -1`** (idempotente: sem
Domínio é no-op). Use `-1` (descarta), não `1`: o `1` **grava** o Domínio que estava carregado antes de fechar.

**5. ⚠️ Cada roteiro precisa da SUA pasta de trabalho.** Apagar só o `.dom` não basta: a `.lib` da
execução anterior sobrevive e o `CreateLIB` devolve **`0x3A`** (*file already exists*) — e o roteiro inteiro
desanda em `0x1A8` depois disso. Limpe e recrie a pasta no início, e **aborte cedo** se o `CreateDomain`/
`CreateLIB` falhar: sem isso, uma caixa modal fica aberta segurando o foco e o ciclo fica esperando.

**6. ⚠️ Não chame função auxiliar entre a operação e a leitura de `Err.Number`.** Um helper do tipo
`IsObj()` costuma terminar com `Err.Clear` — e aí o erro que você queria medir vira `0`. Leia `Err.Number`
na linha seguinte à chamada e só depois use o helper.

**7. 🔴 `ExecuteGlobal` e nome global REPETIDO: `Const` dá erro, `Sub`/`Dim` substituem CALADOS.** (medido no
`cscript` e no Power 7.0.652 por `/runscript /SILENT`.)
- `ExecuteGlobal "Const BY = 2"` com `Const BY` já global → **`0x411` *Name redefined***.
- `ExecuteGlobal` de uma `Sub` ou de um `Dim` que já existem → **sem erro**, e a definição NOVA **substitui** a antiga.
  Uma biblioteca carregada depois do roteiro troca as Subs dele sem aviso.
- **O Studio não fica esperando:** sem `On Error Resume Next`, o `/SILENT` **sai em ~1 s com exit 1** (no `/SILENT` não abre
  caixa; o erro só vai ao log ETW). O log do PRÓPRIO roteiro para na linha anterior.
- **Regra:** abra o log ANTES do `ExecuteGlobal` e **prefixe os nomes** do roteiro (`U17_`, `C_`), como no item 2b.

**8. ⚠️ Sub com o mesmo nome e outro número de argumentos = erro `450`** (*Wrong number of arguments*). VBScript não tem
sobrecarga: a última definição vence (item 7). Sob `On Error Resume Next` o **`Err` continua 450 depois de operações que
dão certo** até o próximo `Err.Clear`. Por isso ele "aparece" na operação seguinte, por exemplo num `SaveAll` que deu
certo. Leia `Err.Number` logo após **cada** chamada e limpe (item 6).

**9. 🔴 Número em código GERADO: `CStr` segue o separador decimal do WINDOWS.** Com a vírgula da configuração regional
pt-BR, `CStr(0.5)` = `"0,5"`, e o código gerado quebra com **`800A03F9` *Expected 'Then'*** ou muda de sentido
(`F(0,5)` vira dois argumentos). O `SetLocale` do script **não** muda isso: com `SetLocale 1046` numa máquina com
ponto, deu `"0.5"`. Ao concatenar número em código use **`Replace(CStr(x), ",", ".")`**. 🔴 **VBScript não tem
`Str()`** (é do VB6; dá *Type mismatch: 'Str'*).

**10. ⚠️ Depois de `RemoveAll` + `AddScript`, confira o resultado DEPOIS do `SaveAll`.** Leia `evt.Count` e
`evt.GetScript(1..n)`, de preferência num roteiro de releitura separado. Desde o **7.0.549** o `AddScript` no mesmo
handle após `RemoveAll` **persiste**: medido no 7.0.652, com e sem re-obter o handle, ficou só o script novo. Se um
script antigo parecer "sobreviver" num build ≥ 7.0.549, a causa não é o handle: confira se o script velho não está
em OUTRO evento ou objeto.

> Os itens **1** e **3** detalham o que o callout *"não fatie por tamanho"* (mais abaixo nesta skill) já
> apontava como causa ambiental; os itens 2, 4, 5 e 6 são novos, medidos no **7.0.618**.
> Diagnóstico completo em [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md).

---

## ⚠️ `Option Explicit` is NOT supported

The Elipse Power script engine **rejects** `Option Explicit` in event handlers. Confirmed in production (CustomConfig of XControl, 2026-05-22). The compilation error you get is:

```
Expected statement: Option Explicit
```

This cascades into further errors that look like the rest of the script is broken. **Just remove `Option Explicit`** — variables are declared implicitly via `Dim` without coerced declaration. Same convention applies to all event scripts (Click, OnStartRunning, AfterStart, CustomConfig, etc.).

---

## ⭐ Output and logging from scripts — patterns and pitfalls

When scripts produce diagnostic output (installer progress, error reports, debug traces), there are 3 mechanisms with different trade-offs. **The most common pitfall is the silent ~1024 character truncation of `MsgBox`.**

> 🔴 **`On Error Resume Next` pula a instrução INTEIRA — e a linha de log desaparece.** Um `f.WriteLine "Q=" & o.Quality & " V=" & o.Value` é **uma** instrução: se `o.Quality` falhar (objeto não resolvido, propriedade indisponível), **nada** é escrito — nem o começo da linha. O sintoma engana: parece que o `For` não executou. **Padrão à prova disso** (medido 2026-08-26 num teste de runtime): leia cada propriedade numa atribuição isolada, com valor-sentinela antes, e monte a linha só com variáveis:
>
> ```vb
> Set o = Nothing
> Set o = Application.GetObject(nome) : oe = Err.Number : Err.Clear
> q = "?" : q = CStr(o.Quality) : Err.Clear
> v = "?" : v = CStr(o.Value)   : Err.Clear
> f.WriteLine nome & ": get_err=0x" & Hex(oe) & " Q=" & q & " V=[" & v & "]"   ' SEMPRE sai
> ```
>
> Assim o `?` no log te diz **qual** propriedade falhou, em vez de a linha simplesmente não existir. (Em evento auto-wrapped não dá para extrair isso numa `Function` — ver `800A03EA`; repita as 2 linhas por propriedade.)

### `MsgBox` — fast but limited to ~1024 chars (SILENT TRUNCATION!)

```vb
MsgBox "Hello world", vbInformation, "Title"
```

- ✅ Fastest to add, no setup
- ⚠️ **VBScript's `MsgBox` truncates strings at ~1024 characters without warning or error**. Common for long installer/diagnostic logs (3+ KB) to appear "cut off mid-sentence."
- ⚠️ Each `MsgBox` blocks until user clicks OK — multiple MsgBoxes annoy users.

**Diagnostic for truncation:** if your final summary says "X operations OK" but the visible log shows fewer operations than X, you've hit the truncation. **Verify by counting log lines vs the reported counter.**

### `FileSystemObject` — persistent log file (recommended for installers)

```vb
On Error Resume Next
Dim fso, fileObj
Set fso = CreateObject("Scripting.FileSystemObject")
Set fileObj = fso.CreateTextFile("C:\meu_log.txt", True)   ' True = overwrite
If Err.Number = 0 Then
    fileObj.WriteLine "================================="
    fileObj.WriteLine "  Log gerado em: " & Now()
    fileObj.WriteLine "================================="
    fileObj.Write meuLogAcumulado    ' g_log com vbCrLf separando linhas
    fileObj.Close
End If
Err.Clear
```

- ✅ No size limit — your full log of any size is persisted
- ✅ User can open with Notepad/editor later, share via email/issue tracker
- ✅ Survives the Studio session (debugging across runs)
- ✅ FileSystemObject works in both Studio and Viewer contexts
- ⚠️ Requires write permission on the chosen path (default `C:\` may need elevation in restricted environments — prefer `C:\Temp\` or the project folder)

### `Application.Trace` — Elipse internal log

```vb
Application.Trace "Mensagem do script"
Application.Trace "Com timestamp", True              ' adiciona timestamp
Application.Trace "Sem quebra", False, False         ' suprime quebra de linha
```

- ✅ Integrated with Elipse's internal log viewer (Studio menu → Visualizar log, depending on version)
- ✅ Always-on, even for production troubleshooting
- ⚠️ Users may not know where to find the trace window
- ⚠️ In Studio context (per `Application.Trace` docs), `LogTimeStamp` and `BreakLine` parameters are ignored

### Recommended pattern — combine all three

For installers and long-running scripts, use **all three** in the right roles:

```vb
' During execution: accumulate everything in a string variable
g_log = g_log & "  [OK] Operacao X concluida" & vbCrLf

' Also send key milestones to Elipse trace (instant feedback)
Application.Trace "Fase 1 concluida"

' At the end: write FULL log to file (no size limit)
Dim fso : Set fso = CreateObject("Scripting.FileSystemObject")
Dim f : Set f = fso.CreateTextFile("C:\setup_log.txt", True)
f.Write g_log : f.Close

' MsgBox: COMPACT summary + file path (under 800 chars to be safe)
Dim resumo
resumo = g_ok & " OK, " & g_erros & " erros." & vbCrLf & vbCrLf & _
         "Log completo: C:\setup_log.txt"
MsgBox resumo, vbInformation, "Setup concluido"
```

### If you must show the full log via MsgBox — chunk it

If your environment can't write files (rare, but possible in locked-down installations), split the log into ~900-char chunks at line boundaries and show each in its own MsgBox:

```vb
Dim chunks, n, currChunk, linhas, j
ReDim chunks(15)
currChunk = "" : n = 0
linhas = Split(g_log, vbCrLf)
For j = 0 To UBound(linhas)
    If (Len(currChunk) + Len(linhas(j)) + 2) > 900 And Len(currChunk) > 0 Then
        chunks(n) = currChunk : n = n + 1 : currChunk = ""
    End If
    currChunk = currChunk & linhas(j) & vbCrLf
Next
If Len(currChunk) > 0 Then chunks(n) = currChunk : n = n + 1

For j = 0 To n - 1
    MsgBox chunks(j), vbInformation, "Log " & (j+1) & " de " & n
Next
```

### Common gotcha — escaping quotes in `AddScript`

If you're using `AddScript` to inject code that calls `MsgBox`, **double-double-quote** literals:

```vb
evt.AddScript "MsgBox ""Hello"" & "" world"""
' Generates: MsgBox "Hello" & " world"
```

---

## ⭐ Event-handler scripts: auto-wrap vs. explicit Sub

**This applies to code typed directly into an event editor** (e.g. CustomConfig, Click, OnStartRunning, AfterStart). It is a different scenario from `AddScript` — see distinction below.

### 🚨 Erro `800A03EA` — Sub/Function aninhado em CustomConfig (armadilha #1 de IA)

**Sintoma:**

```
Script error on "XSetup" line N: Syntax error: Sub Pass(msg)
(Microsoft VBScript compilation error) (error 800A03EA)
Error E00507: Failed to initialize class XSetup: Failed to compile class
VBScript code - error (80020101) (HRESULT)
```

**Causa:** o corpo de qualquer evento (`CustomConfig`, `Click`, `OnPreShow`, `OnStartRunning`, etc.) **já é o corpo de um `Sub` aberto pelo engine** (auto-wrap). VBScript **não permite** declarar `Sub`/`Function` aninhadas dentro de outra Sub.

**Mesmo problema** ocorre com `AddScript("...")` — o texto passado vira corpo de Sub e tem a mesma restrição.

**FIX 1 (mais simples) — inline tudo no corpo do evento:**

```vb
' ❌ ERRADO (Sub Pass dentro de CustomConfig)
Sub Pass(msg)               ' compile error 800A03EA
    okN = okN + 1
End Sub

Sub Fail(msg)               ' compile error
    errN = errN + 1
End Sub

' ✅ CORRETO (sem helpers — inline o que precisar)
okN = okN + 1
logTxt = logTxt & "[OK] " & msg & vbCrLf
```

**FIX 2 (preserva helpers) — usar `Sub [N Nome_Evento]()` explícito:**

```vb
' Quando você abre o editor de CustomConfig e vê o cabeçalho fixo:
Sub [0 XSetup_CustomConfig]()
    ' AQUI a Sub explícita DESABILITA o auto-wrap
    Pass "Iniciando..."         ' helpers AGORA funcionam
End Sub

Sub Pass(msg)                   ' válido — nível módulo
    okN = okN + 1
    logTxt = logTxt & "[OK] " & msg & vbCrLf
End Sub

Sub Fail(msg)                   ' válido
    errN = errN + 1
End Sub
```

> O nome **`[0 XSetup_CustomConfig]`** (com colchetes + número 0 + nome do evento) é a sintaxe Elipse para "este Sub é o handler do evento N=0". Procurar no editor para descobrir o índice/nome exato do evento.

> Ver também a skill [`elipse-project-installer`](../elipse-project-installer/SKILL.md) que tem um **template** já no formato correto.

> 🔴 **CONFIRMADO EMPIRICAMENTE (2026-06-18) — FIX 2 NÃO funciona no `CustomConfig` de XControl.** O editor do `CustomConfig` já fornece a linha **fixa** `Sub <NomeDoXControl>_CustomConfig()` (linha 1) + `End Sub` (fim) e você só edita no meio. Colar um `Sub` próprio ali (FIX 2) gera **`Sub` aninhado → erro `800A03EA`** e o handler real fica sem corpo (não roda, e **sem mensagem de erro visível** se a compilação não for disparada). **No `CustomConfig` de XControl use SEMPRE FIX 1 (inline): zero `Sub`/`Function`, lógica repetida em arrays + `For`.** FIX 2 (Sub próprio + helpers de módulo) só vale em editores que abrem **vazios/totalmente editáveis** (ex.: eventos server-side de XObject como `AfterStart`). Regra prática: abra o editor — se já houver `Sub ...()` / `End Sub` cinza (read-only) nas linhas 1/3, é **Case A** (cole só o corpo).

> 🔴 **Mais 2 armadilhas do parser VBScript do Elipse em código inline (Case A), confirmadas 2026-06-18:**
> 1. **`If cond Then a : b Else c : d` numa linha só NÃO compila** ("Expected end of statement"): o engine rejeita `If` de linha única com `:` (múltiplas instruções) combinado com `Else`. Use `If / Else / End If` em **bloco**, uma instrução por linha.
> 2. **`Dim` de certas variáveis dá "Name redefined"**: alguns nomes colidem com identificadores já em escopo (⚠️ VBScript é **case-insensitive** → `Dim p` e `Dim P` são a MESMA variável = "Name redefined"). Como `Option Explicit` não é suportado, **omita os `Dim`** — variáveis são implícitas. Arrays via `Array(...)` / `ReDim` não precisam de `Dim` prévio.

> 🟢 **NÃO é armadilha (mito desfeito 2026-06-30):** o `/runscript` **não tem limite de tamanho de `Sub`/módulo** — um único `Sub` de **208 KB / 16.000 statements** compila e roda; UTF-8 sem BOM e 17 continuações `_` também. Se um `/runscript /SILENT` "não roda e não loga", **não fatie por tamanho** — a causa costuma estar na chamada ou no roteiro (Sub de entrada não passada, erro de compilação escondido pelo `/SILENT`) — outro Studio aberto não é causa. Diagnóstico em [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md): `:StudioMain` explícito + `cscript //Nologo` pré-valida + olhar o `.etl`.

### The auto-wrap behavior

When you paste/type code into an event's script editor in the Studio:

- **If NO `Sub` is declared in your code:** the engine wraps everything in an implicit `Sub EventName() ... End Sub`. Result: VBScript does **not** allow nested procedures, so trying to declare `Function` or `Sub` blocks raises a compile error like:
  ```
  Syntax error: Function LogOk(msg)
  Expected 'Sub': End Function
  ```
  *(or erro `800A03EA` — ver acima)*

- **If you declare your OWN `Sub` (with the right name):** the engine does NOT auto-wrap. You can then have multiple `Sub`/`Function` blocks at module level + global `Dim` declarations. The Sub matching the event signature is called when the event fires.

### ⭐ Context matters — different editors, different rules

The Studio's script editor behavior **varies by event/object type**. The most important distinction:

#### Case A — XControl `CustomConfig` (editor pre-wraps everything)

The editor for `CustomConfig` of an XControl displays a **fixed wrapper** that you cannot edit:

```
Line 1: Sub <XControlName>_CustomConfig()    [fixed - read-only]
Line 2: <-- you can only edit here -->
Line 3: End Sub                              [fixed - read-only]
```

**Implications:**
- ❌ Do NOT include `Sub`/`End Sub` in your pasted code — it nests, which is a syntax error.
- ❌ Do NOT use module-level `Dim`/`Const` — your code is INSIDE a procedure, so all variables are local.
- ❌ Do NOT declare helpers (`Sub LogOk`, `Function Foo`) — VBScript disallows nested procedures.
- ❌ Do NOT include `Option Explicit` — not supported anywhere.
- ✅ DO inline repeated logic, or use **arrays + `For` loops** for patterns.

**Workaround for "helpers":** use VBScript's `Execute` with strings (less readable) or just inline the code. For long repeated blocks, use arrays of configuration:

```vb
' Cole apenas isto (linha 2 do editor):

Dim containers, i, classe, nome, existente
containers = Array(_
    "Panel.DataServer", "Dados", _
    "DB.AlarmConfig",   "ConfigAlarmes", _
    "DB.DBServer",      "BancoDados")

For i = 0 To UBound(containers) Step 2
    classe = containers(i) : nome = containers(i+1)
    Err.Clear
    Set existente = Application.GetObject(nome)
    If existente Is Nothing Then
        Application.CreateFile "MeuProjeto", classe, nome, , False, False
    End If
Next
```

#### Case B — XObject `AfterStart` and similar (editable Sub)

For other events (notably server-side XObject events like `AfterStart`), the editor shows the **full** `Sub`/`End Sub` and lets you edit ALL lines. You can:

- ✅ Declare your own `Sub <Object>_<Event>()` (or `[N ...]` for multiple picks)
- ✅ Add module-level `Dim`, `Const`, helper `Sub`/`Function` declarations
- ✅ Reference helpers from the main Sub

```vb
Sub [0 LinkNodes_Desc_AfterStart]()    ' pick 0 with brackets (name starts with digit)
    BeginTest "Test1"
End Sub

' Module-level helpers OK in this context:
Dim g_currentTestName

Sub BeginTest(t)
    g_currentTestName = t
End Sub
```

#### Context table — what each editor allows

| Event context | Editor pre-wraps Sub? | Can declare own Sub? | Module-level Dim/Const? | Helpers (Sub/Function)? |
|---------------|----------------------|----------------------|-------------------------|--------------------------|
| **`XControl.CustomConfig`** (Studio) | ✅ Yes (fixed lines 1+3) | ❌ No (would nest) | ❌ No (procedure scope) | ❌ No (inline or `Execute`) |
| **`XObject.AfterStart`** (server-side) | ❌ No | ✅ Yes | ✅ Yes | ✅ Yes |
| **`Tag.OnStartRunning`** | ⚠️ To confirm in your version | ⚠️ TBD | ⚠️ TBD | ⚠️ TBD |
| **`CommandButton.Click`** | ✅ Yes (editor mostra `Sub <Btn>_Click()`…`End Sub` fixos) | ❌ No (aninharia) | ❌ No | ❌ No (inline ou "Sub balanceado") |
| **Code passed to `AddScript`** | ✅ Yes (the receiving event wraps it) | ❌ No — body only | ❌ No | ❌ No |

> **For the "to confirm" rows:** I haven't verified them in production yet. The Studio editor is the source of truth — if you open the event editor and see `Sub <something>() ... End Sub` already on screen (read-only lines 1 and 3), you're in **Case A** (paste body only). If you see a blank editor where you write everything, you're in **Case B** (write the full Sub).

#### Rule of thumb

Before pasting, **look at the editor**. If you see `Sub <Algo>() ... End Sub` already on screen with editable lines BETWEEN them, you're in **Case A** — paste just the body. If you see an empty editor where you write everything from scratch, you're in **Case B** — write the full Sub.

> **Confirmed errors (Case A):**
> - `Syntax error: Sub <Name>()` ← you tried to declare a Sub inside the fixed wrapper.
> - `Expected statement: End Sub` ← your `End Sub` appears after the editor's fixed `End Sub`.
> - `Expected statement: Option Explicit` ← `Option Explicit` not allowed anywhere.

### Naming convention (when you CAN declare the Sub — Case B)

| Form | When to use | Example |
|------|-------------|---------|
| `Sub Obj_Event()` | 1 script on the event (common) | `Sub Tag1_OnStartRunning()` |
| `Sub [N Obj_Event]()` | Multiple picks on same event (N=index) | `Sub [0 LinkNodes_Desc_AfterStart]()` |

Brackets `[ ]` are required only when the name starts with a digit or contains a space (i.e., when using `[N ...]`).

> 🔴 **O cabeçalho gravado tem de ter a MESMA lista de argumentos do evento** (correção liberada no 7.0.639).
> O VBScript liga `<obj>_<evento>` pelo nome **e pela quantidade** de argumentos: com outra quantidade o evento
> **não dispara, sem erro** de compilação nem de runtime. Com a mesma quantidade e nomes diferentes ele dispara, mas
> os scripts **seguintes** do mesmo evento leem os argumentos vazios (o evento roda como um `Sub` só, com o cabeçalho
> do 1º item). O `AddScript` sempre gera o cabeçalho certo e o objeto `Event` não tem método para reescrevê-lo: um
> cabeçalho errado só nasce no editor do Studio (builds < 7.0.629, trocando de objeto/evento com a pick selecionada)
> ou vem de `.prj` antigo. Inspecione com `GetScript(i, True)`; quem corrige é a **Verificação de Domínio** (≥ 7.0.639).

> 🔴 **Vários `AddScript` no mesmo evento = UM `Sub` só em execução.**
> O 1º script entra inteiro; dos seguintes entra só o corpo. Consequências para quem gera script por script:
> - **não repita `Dim`/`Const`** com o mesmo nome em dois scripts do evento: dá "nome redefinido" e o evento não roda;
> - `Sub`/`Function` auxiliar só vale se estiver no **1º** script; declarada do 2º em diante é descartada e a chamada
>   dá `Type mismatch`;
> - variável declarada no corpo de um script é vista pelos seguintes, e um bloco `If` pode abrir num e fechar em outro.
>
> **≥ 7.0.702:** `Application.Verify` / Verificar Domínio compila o evento fundido e aponta script/pick e linha, e o
> erro em execução também (`pick N line L`). **Até o 7.0.701** a verificação compila cada script sozinho e aceita
> o `Dim` repetido, e a linha do erro é a do texto fundido. Se o app precisa rodar nesses builds, gere **um script
> por evento**.

### Recommended pattern for scripts that need helpers

```vb
Option Explicit
Dim g_log, g_count

Sub [0 XSetup_CustomConfig]()
    On Error Resume Next
    g_log = "" : g_count = 0

    LogOk "Iniciando setup..."
    If InjetarBotao("Tela.Btn1", "MsgBox ""Hello""") Then
        LogOk "Botao 1 configurado"
    Else
        g_log = g_log & "[ERR] Botao 1 nao configurado" & vbCrLf
    End If

    MsgBox g_log, vbInformation, "Resultado: " & g_count & " operacoes"
End Sub

' --- Helpers at MODULE level (outside the main Sub) ---
Sub LogOk(msg)
    g_log = g_log & "[OK] " & msg & vbCrLf
    g_count = g_count + 1
End Sub

' Cada helper tem o SEU On Error Resume Next e DEVOLVE se deu certo. Sem isso, um erro dentro
' dele interrompe o helper em silencio e o chamador registraria "[OK]" mesmo assim.
Function InjetarBotao(caminho, codigo)
    On Error Resume Next
    Dim btn, evt
    InjetarBotao = False
    Set btn = Nothing
    Set btn = Application.GetObject(caminho)
    If Err.Number <> 0 Or btn Is Nothing Then Exit Function
    Set evt = btn.ObjectEvents.Item("Click")
    If Err.Number <> 0 Then Exit Function
    evt.RemoveAll
    evt.AddScript codigo
    InjetarBotao = (Err.Number = 0)
    Err.Clear
End Function
```

### Real-world example (confirmed)

```vb
Sub [0 LinkNodes_Desc_AfterStart]()
    Set objCAD = Application.GetObject("ConfiguracaoPower").CAD
    Set objSystem = objCAD.System
    BeginTest("LINKNODES DESCONECTADOS")
    ' ... main logic using helpers below ...
End Sub

Dim g_currentTestName

Sub BeginTest(testName)
    g_currentTestName = testName
End Sub

Sub AssertEq(lhs, rhs, desc)
    Assert lhs = rhs, desc & ": -> AssertEq failed in (" & g_currentTestName & ")"
End Sub

Sub Assert(cond, msg)
    If Not cond Then MsgBox msg
End Sub
```

### The two scenarios — side by side

| Scenario | Engine wraps? | Can declare helpers? |
|----------|---------------|----------------------|
| Code passed to `AddScript("body")` | Yes (the receiving event auto-wraps) | No — body only |
| Code typed in event editor, **no explicit Sub** | Yes (auto-wraps everything) | No |
| Code typed in event editor, **with `Sub [N Name]()...End Sub`** | No (your Sub IS the wrapper) | Yes — at module level |

> **Bottom line:** if you want clean code with helpers, type your own `Sub [N Name_EventName]()` in the event editor and add helpers below it. `AddScript` always wants the body only.

### ⭐ Técnica avançada — "Sub balanceado": injetar `Class` / `Function` de módulo num corpo auto-wrapped

A regra "só o corpo, sem `Sub`" existe porque o engine **embrulha** o que você passa em `Sub Evento() … End Sub` (vale para `AddScript` **e** para editores de evento sem Sub explícito). Mas às vezes você precisa **genuinamente** de uma `Class` ou `Function` em **nível de módulo** (ex.: uma classe com `Public Default Function` para usar como objeto). Em VBScript, `Class`/`Function`/`Sub` **não podem** ser declaradas dentro de outra `Sub` → erro `800A03EA`.

A saída é o **"Sub balanceado"**: você aproveita o `Sub`/`End Sub` que o wrapper adiciona — **fecha** o `Sub` do handler cedo e **abre** um `Sub` dummy no fim — de forma que tudo no meio fique em nível de módulo.

**O corpo que você passa ao `AddScript`** (ou cola no editor que faz auto-wrap):

```vbscript
    ' código do handler do Click — roda no clique; PODE usar a Class declarada abaixo
End Sub

Class A
    Public Default Function GetVal()
        GetVal = 42
    End Function
End Class

Sub fim()
```

> ⚠️ O corpo **começa** direto com o código do handler (o wrapper já abriu o `Sub`), **fecha** com um `End Sub`, declara `Class`/`Function` no meio (nível de módulo) e **termina** abrindo `Sub fim()` **sem** fechar — o `End Sub` do wrapper fecha esse dummy.

**O que o engine compila** (wrapper `Sub BtnX_Click()` … `End Sub` em volta):

```vbscript
Sub BtnX_Click()                      ' ← wrapper abre
    ' código do handler                ' corpo: roda no clique
End Sub                               ' ← VOCÊ fecha o handler aqui
Class A                               ' ← agora em NÍVEL DE MÓDULO (válido!)
    Public Default Function GetVal()
        GetVal = 42
    End Function
End Class
Sub fim()                             ' ← VOCÊ abre o dummy
End Sub                               ' ← wrapper fecha
```

**Regra de balanço:** o wrapper sempre fornece **1** `Sub X()` no início e **1** `End Sub` no fim. Você equilibra com **1** `End Sub` extra (cedo, fechando o handler) + **1** `Sub …()` extra (no fim, **sem** `End Sub`). As contagens batem; entre os dois, `Class`/`Function`/`Sub`/`Dim` de módulo são válidas. *(VBScript compila o módulo inteiro antes de executar → o handler pode referenciar a `Class` mesmo declarada depois dele.)*

**Quando usar:** só quando o contexto **não** deixa declarar o seu próprio `Sub` (notadamente `AddScript`, cujo corpo é SEMPRE embrulhado) e você precisa mesmo de uma `Class`/`Function` de módulo. Quando o editor permite (Case B), declarar `Sub [N Nome_Evento]()` é mais legível — prefira-o. *(Confirmado empiricamente.)*

#### Exemplo confirmado end-to-end — botão com `Class` (Calculadora)

Caso real validado: o `Click` de um botão instancia uma `Class` para calcular a área de um círculo, lendo/escrevendo Tags. **Lembre-se:** tanto o editor do `Click`/`CustomConfig` (Case A) quanto o `AddScript` **já fornecem o `Sub <Btn>_Click()` … `End Sub` mais externos** — então o que você cola (ou passa ao `AddScript`) é o **miolo balanceado** abaixo, SEM esse `Sub`/`End Sub` de fora.

**O que você cola (entre as linhas fixas do editor) — ou passa ao `AddScript`:**

```vb
Dim calc, r, area        ' sem On Error Resume Next: num Click simples, a caixa de erro do E3 É o diagnóstico
Set calc = New Calculadora
r = Application.GetObject(":Dados.Raio").Value
area = calc.AreaCirculo(r)
Application.GetObject(":Dados.AreaCalculada").Value = area
MsgBox "Raio=" & r & "  ->  Area=" & area, vbInformation, "Calculado"
End Sub

Class Calculadora
  Private mPi
  Private Sub Class_Initialize()
    mPi = 3.14159265
  End Sub
  Public Function AreaCirculo(raio)
    AreaCirculo = mPi * raio * raio
  End Function
End Class

Sub fim()
```

**O que o editor mostra / o engine compila** (a linha 1 `Sub BtnCalcular_Click()` e o `End Sub` final são FIXOS do editor — você não os digita):

```vb
Sub BtnCalcular_Click()              ' linha 1 — FIXA do editor
Dim calc, r, area        ' sem On Error Resume Next: num Click simples, a caixa de erro do E3 É o diagnóstico
Set calc = New Calculadora
r = Application.GetObject(":Dados.Raio").Value
area = calc.AreaCirculo(r)
Application.GetObject(":Dados.AreaCalculada").Value = area
MsgBox "Raio=" & r & "  ->  Area=" & area, vbInformation, "Calculado"
End Sub                              ' VOCÊ fecha o handler

Class Calculadora
  Private mPi
  Private Sub Class_Initialize()
    mPi = 3.14159265
  End Sub
  Public Function AreaCirculo(raio)
    AreaCirculo = mPi * raio * raio
  End Function
End Class

Sub fim()                            ' VOCÊ abre o dummy
End Sub                              ' linha final — FIXA do editor (fecha o dummy)
```

> Via `AddScript`, monte o **miolo** (1º bloco) como string com `vbCrLf` e aspas internas dobradas (`""`). Pré-requisito do runtime: a Tag `Dados.Raio` precisa ter valor — semeie via `OnStartRunning` (ver [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md)). Setup completo (cria DataServer/Tags por script + injeta o `Click`, inclusive descobrindo o PRJ via `PathVolume`) em [`elipse-project-installer`](../elipse-project-installer/SKILL.md).

---

## Object Lifecycle Awareness

- `Activate()` sets `IsObjectActive = True` and fires `OnStartRunning`.
- `Deactivate()` sets `IsObjectActive = False` and fires `OnStopRunning`.
- Methods called on deactivated objects **return False**.

---

## ⭐ Funções globais E3 — chamáveis em QUALQUER script (via typelib)

Estas funções estão sempre disponíveis em qualquer evento/script, sem precisar de objeto. Confirmadas na fonte:

### Manipulação de bits e números
| Função | Assinatura | Retorno |
|--------|-----------|---------|
| `GetBit(Value, BitIndex)` | BitIndex 0..31 | True/False do bit |
| `SetBit(Value, BitIndex, BitValue)` | seta o bit | novo valor (Long) |
| `BShr(Value, Bits, [PreserveSign])` | shift à direita | Long |
| `BShl(Value, Bits)` | shift à esquerda | Long |
| `LongToDword(Value)` / `DwordToLong(Value)` | conversão signed↔unsigned 32-bit | |
| `ChangeVariantType(Value, nNewType)` | nNewType: 2=Int/3=Long/5=Double/7=Date/8=String/11=Bool/17=Byte... | Variant convertido |

### Lógica e formatação
| Função | Uso |
|--------|-----|
| `IIf(Condition, ExprTrue, ExprFalse)` | if-inline (avalia ambos os ramos!) |
| `Choose(Index, v0, v1, v2, ...)` | retorna o valor pelo índice 0-based |
| `E3Format(Value, [Format])` | formata valor com máscara Elipse; arredonda como o `Format` do VB. Até o **7.0.701**, no x64, passe `Single` com `CDbl(...)` (ver [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md), Gotcha #1c) |

### Qualidade OPC
| Função | Uso |
|--------|-----|
| `OPCIsGood(Q)` / `OPCIsUncertain(Q)` / `OPCIsBad(Q)` | testa flag de qualidade |
| `OPCGetQuality(Q)` | 0=bad/1=uncertain/3=good |
| `OPCGetLimit(Q)` / `OPCSetLimit(Q, L)` | 0=free/1=low/2=high/3=const |
| `OPCGetSubStatus(Q)` / `OPCSetSubStatus(Q, S)` | 0..15 |
| `OPCMakeQuality(QFlag, [Sub], [Limit], [Vendor])` | compõe quality |

### Tempo, sistema e diálogo
| Função | Retorno |
|--------|---------|
| `GetLocalTime()` / `GetLocalTimeUTC()` | Date (local / UTC) |
| `GetComputerName()` | nome da máquina |
| `GetCurrentWindowsUserName()` | usuário Windows do processo |
| `E3ProductVersionMajor/Minor/Build()` / `E3ProductString()` | versão do E3 |
| `E3ProductLanguageId()` | idioma do **produto instalado** (não o do Windows): `1046` português, `1033` inglês, `11274` espanhol. ≥ **7.0.711**, em script, associação (inclusive em objeto de servidor) e XQuery, no Viewer, no E3Run e no Studio. Sempre o do processo que chama. Sem argumentos |
| `MsgBoxEx(prompt, [buttons], [title], [PosX], [PosY])` | MsgBox **com posição** (Long do botão). **Só em script**: em associação é recusado desde o **7.0.641** |
| `CreateGUID()` | GUID novo como **String de 38 caracteres** `{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}`, hexadecimal maiúsculo (≥ **7.0.640**). Sem argumentos (`CreateGUID(1)` dá erro); um `Dim CreateGUID` local tem precedência |

> 🔑 **`CreateGUID()` substitui o `CreateObject("Scriptlet.TypeLib").Guid`** — mesmo formato, e funciona também
> no **E3Web**, onde o `Scriptlet.TypeLib` não existe. Sem chaves: `Mid(CreateGUID(), 2, 36)`.
>
> 🔑 **Idioma do outro processo:** a propriedade `Application.ProductLanguageId` (somente leitura, ≥ 7.0.711, nos três
> `Application`) dá o mesmo código e pode ser lida de longe: num script do Viewer,
> `Application.GetObject("Dados").Application.ProductLanguageId` é o idioma do **servidor**. Em associação de objeto de
> servidor, use `E3ProductLanguageId()`. `Application.ViewerLanguageId` continua existindo no Viewer, com o mesmo valor,
> e é a opção até o 7.0.710.
>
> 🔴 **Funções globais que NÃO valem em expressão de link/associação (≥ 7.0.641):** `MsgBoxEx` e
> `XQuery` foram para o módulo **só de script**. Numa associação elas ficam com valor Null e
> qualidade ruim, como uma função inexistente, e a Verificação de Domínio acusa link inválido. **Antes do 641**
> eram aceitas: um `MsgBoxEx` numa associação abria a caixa **a cada reavaliação** (na aba Associações do Studio,
> em loop — o Studio fica praticamente inutilizável). O `ChangeVariantType` **continua** valendo em associação.

```vb
' Exemplos:
If GetBit(tagStatus, 3) Then ...                 ' bit 3 ligado?
novo = SetBit(tagSaida, 0, True)                 ' liga bit 0
cor = Choose(estado, 255, 32768, 65535)          ' vermelho/verde/amarelo por índice
If OPCIsGood(tag.Quality) Then ...
MsgBoxEx "Confirma?", 4, "Atenção", 500, 300      ' diálogo posicionado
id = Mid(CreateGUID(), 2, 36)                    ' GUID sem chaves (7.0.640+)
```

---

## Elipse Power Object Hierarchy

```
Domínio / PRJ
  ├── Dados (DataServer)            ← EcoFile top-level
  │     ├── DataFolders
  │     ├── Internal Tags
  │     ├── Communication Tags (IOTags, via Driver)
  │     └── Demo / Counter / Timer Tags
  ├── DBServer (DB.DBServer)        ← EcoFile top-level — NÃO é filho da DataServer
  ├── Hist / Historian (DB.Hist / DB.Historian)
  ├── AlarmConfig / AlarmServer (DB.AlarmConfig / DB.AlarmServer)
  ├── Formula (DB.Formula)
  ├── Telas (Panel.Screen)
  │     ├── Graphic Objects (DrawString, DrawRect, …)
  │     ├── ActiveX / MSForms Controls
  │     └── CommandButton, TextBox, etc.
  ├── Driver de Comunicação (IODrv.*)
  └── Viewer (Panel.Viewer)
```

> ⚠️ **`DBServer`, `Hist`, `Historian`, `AlarmConfig`/`AlarmServer`, `Formula`, `Screen`, `Driver` e `Viewer` são EcoFiles TOP-LEVEL** — irmãos no projeto, **NÃO** filhos da DataServer. A DataServer só aceita **tags e DataFolders** como filhos. Esses objetos top-level são criados **em design-time** via `Application.CreateFile "DB.DBServer"/"DB.Hist"/…` (ver [`elipse-project-installer`](../elipse-project-installer/SKILL.md)) e **não podem ser criados em runtime via `AddObject`**: `Application.GetObject("Dados").AddObject("DBServer", …)` retorna `-2147467259 (E_FAIL)` — *"Não é permitido adicionar um objeto do tipo 'DBServer' como filho de 'Dados'"*. *(Confirmado empiricamente 2026-06-22 — erro `-2147467259`; corrige um diagrama anterior que listava `Formula`/`DBServer` como filhos da DataServer.)*

Every object in this tree has an `ObjectEvents` collection containing pre-defined events and (optionally) user events. Each event supports `AddScript()` and `RemoveAll()`.

---

## Generating Code: Best Practices

- To **replace** a script: `RemoveAll`, then `AddScript`. **Up to 7.0.548**, in design-time `RemoveAll` invalidated the event handle and the new script didn't persist unless you re-fetched the event (`ObjectEvents.Item` again) between the two calls; in those builds `Count`/`GetScript` didn't prove persistence (see the 🔴 gotcha). **From 7.0.549 on** the same handle works; re-fetch only if the script must also run on builds ≤ 7.0.548 (harmless on newer ones). Either way, confirm by saving.
- Build multiline script strings using a variable and concatenating with `vbCrLf`.
- Use `Application.GetObject` for **server/data** objects (DataServer tags, drivers, DBServer, `[?Server]`) — it does **NOT** navigate into a Screen's children (`GetObject("Tela.Filho")` → `80004005`).
- Reach a sibling/child on a Screen with `Screen.Item("Name")` (from a **visual** object's event) or `Parent.Item("Name")` (**universal**, incl. Tags — `Screen` doesn't exist in a non-visual object's event → `800A01A8`).
- **VBScript é case-INsensitive em identificadores:** `Abc` e `abc` são a MESMA variável/função → `Abc <> abc` (variáveis) compara a variável consigo mesma (sempre falso); nunca distinga símbolos por caixa. Para comparar **strings** ignorando caixa use `StrComp(a, b, vbTextCompare)` ou `LCase`/`UCase` (o `=`/`<>` em strings é case-**SENSITIVE** por default).
- `GetChildObject` is Viewer-only — do not use it in Server Application or Application Folders.

---

## API Reference

### ObjectEvents Property

```vb
Dim eventos
Set eventos = objeto.ObjectEvents
```

- Returns an **Events Collection** (pre-defined + user events) for any Elipse Power object.
- **Read-only**. **Indexed** property.

---

### Events Collection

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Count` | Integer (read-only) | Number of events in the collection. Returns 0 if empty. |

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `Item` | `Item(ItemId)` | Returns an Event or UserEvent. ItemId can be a name (String) or numeric index (1 to Count). Raises error if not found. |
| `AddUserEvent` | `AddUserEvent(Name, [Link], [Type], [ScanTime], [ChangeOnDisconnect])` | Adds a User Event and returns the created object. |
| `RemoveUserEvent` | `RemoveUserEvent(Name)` | Removes a User Event by name. Raises error if parameter is invalid. |

---

### Event Object (Pre-defined)

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Name` | String (read-only) | Name of the event in the collection. |
| `Count` | Integer (read-only) | Número de **picks** ("Executar Script") anexados ao evento. Pareia com `GetScript(i)` — `i` de 1 a `Count`. ✅ Confirmado. |

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `AddScript` | `AddScript(bstrCode)` | **Adds a script to the event.** The bstrCode parameter must contain ONLY the script body, **WITHOUT** `Sub` and `End Sub`. Can be an empty string. |
| `GetScript` | `GetScript([PickIndex=1], [FullCode=False])` → `String` | **Lê o código** de um pick. `PickIndex` é **1-based** (default 1 — num evento com 1 pick, pode omitir). `FullCode=False` (default) → só o **miolo** (corpo, pronto p/ `AddScript`); `FullCode=True` → script **completo com `Sub`/`End Sub`** (para documentar/inspecionar — **NÃO** alimentar em `AddScript`). ✅ Confirmado na interface do produto. `FullCode=True` é também o jeito de conferir se o cabeçalho gravado tem a lista de argumentos do evento (ver "Naming convention"). |
| `RemoveAll` | `RemoveAll()` | Removes all scripts (Execute Script picks) from the event. No error if there are no scripts. |

#### Ler/copiar scripts existentes — `GetScript` + `Count`

Permite **inspecionar / fazer backup / copiar** os scripts que um objeto já tem (também útil para um agente "ler" e entender o que a aplicação faz). `GetScript(i)` sem `FullCode` devolve o **miolo** → alimenta direto um `AddScript`. Use `TypeName(evt) = "Event"` para pular UserEvents.

```vb
' Copia TODOS os scripts dos objetos da Tela9 para os de mesmo nome na Tela10:
Set t1 = Application.GetObject("Tela9")
Set t2 = Application.GetObject("Tela10")
For Each obj In t1
    Set obj2 = t2.Item(obj.Name)
    For Each evt In obj.ObjectEvents
        If TypeName(evt) = "Event" Then          ' só eventos pré-definidos (pula UserEvent)
            For i = 1 To evt.Count                ' Count = nº de picks; índice 1-based
                code = evt.GetScript(i)           ' miolo (FullCode=False) -> pronto p/ AddScript
                obj2.ObjectEvents.Item(evt.Name).AddScript code
            Next
        End If
    Next
Next
```

> Para **documentar** (não re-injetar), use `evt.GetScript(i, True)` — vem com `Sub`/`End Sub`.

---

### UserEvent Object

#### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | String (read-only) | - | Name of the user event. |
| `Link` | String | "" | Expression evaluated for the event. |
| `Type` | Integer | 0 | Event type (see table below). |
| `ScanTime` | Integer | 1000 | Repetition time in ms. Only applies to Type=1 (uetWhileTrue). |
| `ChangeOnDisconnect` | Boolean | False | Whether disconnection is treated as a value change. Only applies to Type=2 (uetOnValueChanged). |

#### User Event Types

| Value | Constant | Behavior |
|-------|----------|----------|
| 0 | `uetOnEvent` | Fires when expression changes from False to True. |
| 1 | `uetWhileTrue` | Fires periodically while expression is True (uses ScanTime). |
| 2 | `uetOnValueChanged` | Fires when expression value changes (uses ChangeOnDisconnect). |

> 🟢 **`ObjectEvents.AddUserEvent(Nome, Expressão, Tipo)` funciona por script em Hist e em Tela** (além de tags),
> como no manual (`ScanTime` default 1000 ms, `ChangeOnDisconnect` default False). Na Tela é o
> jeito de **reaplicar cores com a Tela já aberta** (tipo 2, ligado ao tag do tema), porque `OpenScreen` da mesma
> Tela não refaz o `OnPreShow`. **Validado no Power 7.0.652:** na Tela, `AddUserEvent` + `AddScript`
> persistem (`Link`, `Type = 2` e o script relidos após reabrir o Domínio); no Hist, o evento dispara em runtime e
> libera a gravação (padrão "liberar gravação" da [`elipse-historian-hist`](../elipse-historian-hist/SKILL.md)).

> 🟢 **Evento de usuário que apaga o próprio dono (`Parent.DeleteObject Name`): use a partir do `7.0.705`.**
> O objeto é apagado e o script vai até o fim (as linhas depois do `DeleteObject` rodam). Vale para objetos de Tela e
> de servidor, nos três tipos de evento, e também para apagar o pai, o grupo ou o XControl que contém o objeto. Se o
> objeto tem outros eventos no mesmo gatilho, só o primeiro roda.
> - **Até o 7.0.704**, apague o objeto pelo script de **outro** objeto.
> - 🔴 **Num evento tipo 0, a condição não pode já ser verdadeira quando o objeto ativa** (partida do Domínio, abertura
>   da Tela ou objeto criado por script). Faça a condição ficar verdadeira só depois da ativação, ou apague por outro
>   objeto.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `AddScript` | `AddScript(bstrCode)` | Identical to Event.AddScript. Script body without Sub/End Sub. |
| `RemoveAll` | `RemoveAll()` | Removes all scripts from the user event. |

---

### Links Collection and CreateLink

Every object exposes a `Links` collection for managing associations programmatically.

#### Links Collection Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `Item` | `Item(PropertyName)` | Returns the association on a property, or `Nothing` if none exists. |
| `CreateLink` | `CreateLink(Property, Source, [BindType])` | Creates an association. Returns the created object on success, `Nothing` on failure. **Se a propriedade já tem associação, ela é SUBSTITUÍDA** (sem erro). |
| `RemoveLink` | `RemoveLink(Property)` | Remove a associação da propriedade (sem erro se não houver). Medido no 7.0.652. |
| `Count` / `For Each` | — | Número de associações do objeto / enumeração. |

#### CreateLink Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `Property` | String | Property name to associate (e.g. `"Value"`, `"Caption"`, `"Enabled"`) |
| `Source` | String | Source object path. Prefix with `:` for absolute path from root (better performance) |
| `BindType` | Integer (optional) | Association type (default: 0 = Simple) |

#### BindType Values (enum `BindStyle`) — ✅ via typelib

| Value | Type (`bs*`) | Description |
|-------|------|-------------|
| 0 | Simple (`bsSimple`) | Source value copied to property on change (default) |
| 1 | Bidirectional (`bsSimpleBiDir`) | Same as Simple, but property changes also write back to source |
| 2 | Analog (`bsAnalog`) | Scale conversion between source and property |
| 3 | Digital (`bsAnimation` → `IAnimationBind`) | **"Conexão Digital"**: 2 valores fixos escolhidos por um source **booleano** — `OnValue` (True) / `OffValue` (False). Sem linhas (≠ Table). |
| 4 | Table (`bsTable`) | Conditions between variable, values and destination |
| 5 | Reverse (`bsReverse`) | Unidirectional from property to source |
| 6 | Multiple (`bsMultiSource`) | Like Table but each row can read from a different source |

> 🔎 **Nomes amigáveis + API por tipo — validado empírico 2026-06-26 (Power 7.0.551):**
> - **BindType=3 = `IAnimationBind`, friendly = "Conexão Digital"**. O coclass interno chama `AnimationBind` (`bsAnimation`) e a **aba de configuração** no Studio é "Animação" — mas o **nome do TIPO de associação** mostrado ao usuário é **"Conexão Digital"**. ⚠️ Antes a tabela rotulava "Digital/Animation" e descrevia "fixed or alternating" — impreciso. Configura-se por script via `bind.OnValue` (estado **True**) e `bind.OffValue` (estado **False**), ambos `VARIANT` (cor/valor); **o source deve ser BOOLEANO** (True/False), não 0/1 (uma `TableBind` com Min/Max 0/0–1/1 NÃO funciona p/ Status booleano — use a Conexão Digital). **NÃO tem `InsertRow`/`Item`/`Count`/`Min`/`Max`** (438) — diferente de `ITableBind`.
> - Outros friendly (mesma família "Conexão *"): **2** `AnalogBind` = "Conexão Analógica"; **4** `TableBind` = "Conexão por Tabela" (essa SIM tem `Count`/`Item`/`InsertRow`/`Min`/`Max`); **6** `MultiSourceBind` = "Conexão Múltipla".
> - Em qualquer bind: **`bind.Type`** (Integer 0-6) lê o BindType; **`bind.Source`** (String) lê o caminho da fonte. **`bind.BindType` NÃO existe** (erro 438).
> - ✅ **`Links.Item("<prop>")` re-confirmado:** retorna **`Nothing`** quando a propriedade NÃO tem associação, e o objeto bind quando tem → o padrão "cheque `Links.Item` antes do `CreateLink`" (abaixo) **funciona**. (Refuta um relato de "placeholder não-nulo dentro do script gerador" — não reproduzido em `/runscript` + `CreateDomain`.)

#### Exemplo: Conexão Digital (BindType=3) por script

```vb
' lâmpada: cinza quando False, verde quando True (source BOOLEANO)
Dim b : Set b = Screen.Item("Lampada").Links.CreateLink("BackgroundColor", "Dados.Status.Value", 3)
b.OffValue = RGB(128,128,128)   ' estado False
b.OnValue  = RGB(0,200,0)       ' estado True
' (sem iif/GetBit/bit do driver — o source é o .Value booleano; persiste no SaveAll)
```

> 🟢 **Migrar Conexão Digital para tema (cores que mudam em runtime)** — validado no Power 7.0.652, com
> releitura após reabrir o Domínio. `OnValue`/`OffValue` são **legíveis** (`Links.Item(prop).OnValue`), mas são
> constantes. Para as cores seguirem um tema, leia os dois valores e crie por cima uma **Simples** (`BindType 0`),
> que substitui a digital, com expressão: `IIf(<source>, Viewer.Cor_A.Value, Viewer.Cor_B.Value)`.

#### Critical Rules for CreateLink

- If the property is invalid or doesn't exist → error **`0x80070057`** (`E_INVALIDARG`). Only properties **of the object itself** are valid: a dotted path to a sub-object (`"Font.Size"`, `"Axes.VerAxis.GridColor"`) is refused, as are hidden props and read-only `IDispatch` props.
- 🔴 A propriedade **já ter associação NÃO dá erro** — `CreateLink` **substitui** a anterior (medido no 7.0.652: digital → simples, `Links.Count` continua 1). Use `Links.Item()` quando quiser **preservar** a existente.
- Source path starting with `:` is absolute from root: `":Dados.TagInterno1.Value"` — better performance for many associations
- Source path without `:` is resolved relative to the object's context
- ⚠️ **Not every "association" uses `CreateLink`: tell a LINK PROPERTY from an ASSOCIATION.**
  - **Link property** — shown **in blue** in the Studio, with a `…` button that opens the AppBrowser. It *is itself* a link: you set it by assigning the PATH TEXT (in quotes), exactly as typed in the Studio, and that creates a LIVE link (measured Power 7.0.699: the measurement followed the tag 250 → 77.7 → 123.4). `Dados.P`, `Dados.P.Value` and `:Dados.P.Value` are all valid (measured).
  - **Association** — the *Links* tab of an object, made by script with `obj.Links.CreateLink`. Assigning an ordinary property (`Value`, `Visible`, `Caption`…) just stores the current value, so for those `Links.CreateLink` is still required (measured 7.0.699: an InternalTag with `Value` assigned stayed at 123.4 while the source went to 250 and 77.7; one with `Links.CreateLink "Value", "Dados.P"` followed). Putting an association where a link property was expected compiles fine and does nothing useful.
  - 🔴 Assign the PATH in quotes, never the value: `source.Tag = Application.GetObject("Dados.P").Value` raises no error and the text `123.4` is parsed as a CONSTANT, so the measurement shows 123.4 with Quality 192 and never changes again (measured). Check by reading back `.Tag`: it must be a path, not a number.
  - **PlantModel library** (confirmed on E3 7.0.547): `xoScadaSource.Tag`, `xfCommandUnit.WriteTag` and `xfParameter.WriteTag` are set by **direct string assignment**. `Links.CreateLink "Tag", …` raises **error 5** and `Set obj.Tag = Application.GetObject(…)` raises **error 438** — the correct form is `obj.Tag = "<IOTag path>"`. See [`elipse-plantmodel`](../elipse-plantmodel/SKILL.md).
  - 🔴 **Same for the Elipse Power measurement sources** (`Scada`, `Calculated`, … under a `PowerAnalogMeasurement`/`PowerDiscreteMeasurement`): `source.Tag = "Dados.P"` (or an expression, for `Calculated`). `Tag` and the command units' `*WriteTag`/`*FeedbackTag` are link properties (Power and Water). There `Links.CreateLink "Value", …` is **accepted with Err=0 at design-time but the source stays Quality 8 (empty) at runtime** (measured Power 7.0.699): only an Operator source accepts writes to `Value`, so the association cannot feed a Scada source — see [`elipse-power`](../elipse-power/SKILL.md), section *Medidas, fontes, intertravamento*.

#### Example: Create association checking if it already exists

```vb
On Error Resume Next
Dim lnk, eLnk
Set lnk = Nothing                ' sem isto, falhando o Item o lnk fica Empty e o "Is Nothing" daria erro
Set lnk = Screen.Item("DisplayRelogio").Links.Item("Caption")
eLnk = Err.Number : Err.Clear     ' associacao inexistente = erro no Item
On Error GoTo 0
If eLnk <> 0 Or lnk Is Nothing Then
  Screen.Item("DisplayRelogio").Links.CreateLink "Caption", "TagRelogio.Value", 0
Else
  ' Association already exists — skip or delete first
End If
```

---

### RunEvent Method

```vb
objeto.RunEvent EventName, [Arguments]
```

- Executes the script(s) associated with the indicated event.
- `EventName` must be a String.
- `Arguments` is optional; arguments separated by comma.
- Fails if the event has no associated scripts.
- Existe no `IDispatch` comum dos objetos (`[vararg]`). **Não existem** `FireEvent`/`RaiseEvent`, nem `Application.RunEvent`, nem `obj.CustomConfig` como método.
- 🟢 **`inst.RunEvent "CustomConfig"` = o "Configurar" por script** — validado por `/runscript` numa instância **`hpXMLCatalog`** (XObject de pacote HighPerformance): roda o `CustomConfig` como o menu do Studio e o resultado **persiste após `SaveAll`**. Detalhe: `CustomConfig` **nem aparece** em `inst.ObjectEvents` dessa instância, mas o `RunEvent` dispara (medido em E3 x64 7.0.633, 08/10/2026). ⚠️ Só foi validado nesse XObject de pacote — em outra classe, teste antes de tirar o checkpoint de GUI.

---

### IExtItem Methods and Properties

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `Activate` | `Activate()` | Activates an inactive object (IsObjectActive = True). |
| `Deactivate` | `Deactivate()` | Deactivates an object (IsObjectActive = False). |
| `AddObject` | `AddObject(ClassName, [Activate], [ObjectName])` | Adds a new child object. `Activate` is Boolean (`True`); a string in its place = error 13. ⚠️ **Fixed-name children** (measurement groups, measurement sources, `*Study`, `HistPrimaryKey`…) accept **one per parent** and **only without ObjectName** (or with their own fixed name): another name = error `0x5`, 2nd call = `0x80004005` — the manual's "name is auto-incremented" does not apply. Children created with the parent (terminals, `Fields`/`Indexes`, `Operator` source) are never added: use `Item("Name")`. Top-level objects = `CreateFile`. 🔴 **The name you pass may change silently (Err=0, measured 7.0.699):** a duplicate name gets the next number (`k1` → `k2`, `SOE` → `SOE2`); `/ \ : ? [ ]` and control characters become `_` (`a/b` → `a_b`); and an **alarm source** created outside an `Area` loses a final `1` when the character before it is not a digit (`cf_cap1` → `cf_cap`; see [`elipse-alarms`](../elipse-alarms/SKILL.md)). Always keep the object returned by `AddObject`, or read `.Name`, instead of `GetObject` with the name you asked for. |
| `DeleteObject` | `DeleteObject(ChildName)` | Deletes a child object by name. |
| `GetChildObject` | `GetChildObject(ObjectPath)` | Returns reference to a child object by path. **Viewer-only.** |

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `IsObjectActive` | Boolean (read-only) | Indicates whether the object is activated. |
| `ObjectEvents` | Events Collection (read-only) | Events collection of the object. |
| `Links` | Links Collection (read-only) | Connections/associations collection of the object. |

---

### 🆕 Listar, ler e escrever as propriedades de QUALQUER objeto pelo nome — `Application.EnumMembers` (≥ 7.0.669)

> Antes do 7.0.669 o método não existe. As tabelas abaixo foram **medidas no Elipse Power x64 7.0.695**: Studio
> (`/runscript`), Servidor e Viewer.

Antes dele, o script lia e escrevia uma propriedade só se soubesse o nome; não havia como **descobrir** quais
propriedades um objeto tem. Ferramenta genérica (copiar, comparar, auditar, documentar um objeto) precisava de lista
fixa por tipo. O `EnumMembers` substitui a antiga DLL externa *PropertyEnum* e existe nos **três** `Application`:
Studio, Servidor e Viewer.

```vb
arr = Application.EnumMembers(Objeto, [OutputOption = 0], [IncludeHidden = False], [IncludeNonBrowsable = False])
```

| Parâmetro | Efeito |
|---|---|
| `OutputOption = 0` | vetor de **nomes** (String), em ordem alfabética, sem repetição |
| `OutputOption = 1` | vetor de objetos **`E3PropertyDescription`** (`TypeName` devolve `IE3PropertyDescription`) |
| `IncludeHidden` | inclui as propriedades marcadas como ocultas |
| `IncludeNonBrowsable` | inclui as que não aparecem na Janela de Propriedades |

**O retorno é SEMPRE um vetor** (`Variant()`, base 0), nos dois formatos: atribua **sem `Set`**
(`arr = ...`). Sem nenhuma propriedade, volta vetor vazio (`UBound = -1`). Percorra com `For Each p In arr`
ou `Set p = arr(i)`; `p = arr(i)` **sem `Set`** dá `438`.

🔴 **Só propriedades, nunca métodos.** No Studio, `EnumMembers(Application)` lista apenas 5 nomes
(`ProductString`, `ProductVersionBuild/Major/Minor`, `User`); `CreateFile`, `SaveAll` etc. não aparecem.
Pela mesma razão uma coleção (`obj.Links`, `obj.Slots`) lista só `Count`: `Item` e `_NewEnum` são métodos. E o
`Count` é *nonbrowsable*: no padrão (`False, False`) a coleção volta **vazia**; ele só aparece com
`IncludeNonBrowsable = True`.

🔴 **Os padrões `False` escondem coisas que importam — inclusive o `Value` de um `DemoTag`**, que é *nonbrowsable*.
Medido num `DemoTag` (7.0.695):

| chamada | nº de propriedades |
|---|---|
| `EnumMembers(tag)` (padrão) | 16 |
| `EnumMembers(tag, 0, True, False)` | 17 |
| `EnumMembers(tag, 0, False, True)` | 20 |
| `EnumMembers(tag, 0, True, True)` | 21 — entram `Count`, `ExposeToOpc`, `IsObjectActive`, `TimeStamp`, **`Value`** |

Para varrer o **estado completo** de um objeto, passe `True, True`. A exceção a favor do script: **propriedade que
devolve objeto entra sempre**, com qualquer filtro (`Application`, `Parent`, `Links`, `ObjectEvents`, `Slots`), porque
é por ela que se navega no modelo.

**`E3PropertyDescription`** — `Name`, `Type` e `Flags` são uma foto tirada na enumeração; o `Value` fala com o
**objeto vivo**:

| Membro | Conteúdo |
|---|---|
| `Name` | nome da propriedade |
| `Type` | código do `VarType` declarado: `8` String, `5` Double, `11` Boolean, `9` objeto, `12` Variant, `7` Date. 🔴 **Aparecem códigos que o VBScript não tem como constante:** `19` (inteiro sem sinal de 32 bits — as **cores**, ex. `BorderColor`), `22` (inteiro, ex. `Count`) e `29` (enumeração declarada por objeto de terceiro, ex. `Scripting.Dictionary.CompareMode`). Compare com o número, não só com `vbLong`. Para objeto, a classe sai de `TypeName(p.Value)` |
| `Flags` | soma de bits: `1` legível, `2` escrevível, `4` escrevível com `Set`, `8` oculta, `16` *nonbrowsable*, `32` **exige parâmetros**. Ex.: `Name` = 3, `PathName` = 1, `Links` = 17, `Value` do DemoTag = 19, `Dictionary.Item` = 39 |
| `Value` | lê e escreve o valor no objeto (`p.Value = x`; `Set p.Value = obj`). Com `Flags And 32`, os índices vão no próprio `Value`: `p.Value(i)`, `p.Value(i) = x` |

Escrever por `p.Value` é melhor que montar `Execute "obj." & nome & " = " & valor`: não há texto a montar, nem aspas,
nem separador decimal (vírgula em pt-BR), e o tipo do valor vai intacto.

**Erros medidos (7.0.695)** — todos saem na hora, nenhum é silencioso:

| situação | erro |
|---|---|
| escrever em propriedade somente leitura (`PathName`) | `450` (*Wrong number of arguments or invalid property assignment*) |
| ler `p.Value` sem o índice numa propriedade com `Flags And 32` | `450` |
| valor de tipo errado (`BorderColor` = `"abc"`) | `13` (*Type mismatch*) |
| `OutputOption` fora de `0`/`1` | `5` (*Invalid procedure call or argument*) |
| `Objeto` = `Nothing` | `0x80004003` (`&H80004003`), **sem descrição** em `Err.Description` |
| `Objeto` que não é objeto (texto, número) | `13` |
| objeto **apagado** depois da enumeração | `p.Value` lê e escreve com `438`; `p.Name` continua respondendo (é a foto) |

⚠️ **Teste `Err.Number <> 0`, não um código fixo.** O **primeiro** erro da sessão do Studio pode sair com o código COM
cru e uma descrição que não tem a ver com ele (`0x8002000E`, *Class not registered*, no lugar de `450`), e o acesso
direto `obj.X` faz o mesmo. Do segundo erro em diante, os códigos são os da tabela.

**Onde roda cada coisa:**
- **Objeto do E3** → a lista é a da Janela de Propriedades da classe (DrawRect: 45 no padrão; Tela no Viewer: 26).
- **Qualquer outro objeto COM** (`CreateObject("Scripting.Dictionary")`, coleções internas, o objeto `Event`) → a
  lista sai das informações de tipo do objeto; objeto sem essas informações devolve vetor vazio, sem erro.
- 🔴 **No Viewer, um objeto do Servidor volta como vetor VAZIO, sem erro** (`Application.GetObject("Dados.Tag1")`
  responde ao `.Value` normalmente, mas `EnumMembers` dele dá `UBound = -1`). A comunicação entre os processos não
  transporta a lista. **Quem percorre objetos do Servidor deve rodar no Servidor.**
- O vetor de descrições **segura o objeto vivo** enquanto existir; solte-o (`d = Empty`) ao terminar.

🔴 **"Legível" no `Flags` não garante que a leitura funcione NAQUELE contexto — proteja cada `p.Value` numa
varredura.** Com `True, True`, entram membros que falham também no acesso direto (`obj.X`), com o mesmo erro; o
`Value` só repassa o que o objeto responde. Medido no Studio, 7.0.695:

| membro | onde | erro (igual no acesso direto) |
|---|---|---|
| `ExposeToOpc` (oculta) | toda classe que **não** pode ser exposta ao Servidor OPC UA (medido em DemoTag, InternalTag, DrawRect, Tela, Viewer). Só respondem as classes marcadas como exponíveis: DataServer, DataFolder, IODriver/IOFolder, OPCDriver/OpcFolder/OPCGroup, UaDriver/UaFolder/UaSubscription, os contêineres do Power (subestação, alimentador, linha de transmissão, grupo de medidas, usinas BESS/fotovoltaica/eólica) e WaterDistributionNetwork. Nas demais a leitura e a escrita dão `438` e nada muda no objeto nem no arquivo | `438` |
| `Parent` | objeto de topo do projeto (Tela, DataServer, Viewer) | `430` (`0x1AE`) |
| `User`, `IsReadOnly`, `IsWebView2Enabled` | `Viewer` em design-time (só valem em execução) | `0x8004F018` |

```vb
' Despeja no log todas as propriedades legíveis e sem parâmetros de um objeto
d = Application.EnumMembers(obj, 1, True, True)
For Each p In d
  If (p.Flags And 1) <> 0 And (p.Flags And 32) = 0 Then
    On Error Resume Next
    If p.Type = vbObject Then
      s = "<" & TypeName(p.Value) & ">"
    Else
      s = p.Value & ""
    End If
    If Err.Number <> 0 Then s = "(erro " & Hex(Err.Number) & ")"
    On Error GoTo 0
    Application.Trace p.Name & " (" & p.Type & ") = " & s
  End If
Next
d = Empty

' Escrever pelo nome, sem montar texto de script
For Each p In Application.EnumMembers(oRect, 1)
  If p.Name = "BorderColor" Then p.Value = 255
Next
```
✅ Varredura medida no 7.0.695 em DemoTag, InternalTag, DrawRect, Tela, Viewer, DataServer, `Application` e
`Scripting.Dictionary` (os erros da tabela acima foram os únicos); o `For Each` direto sobre o retorno funciona.

---

### Complete API Summary Table

| Object | Method/Prop | Signature | Function |
|--------|------------|-----------|----------|
| Any | `ObjectEvents` | (read-only) | Returns events collection |
| Events Collection | `Count` | (read-only) | Number of events |
| Events Collection | `Item` | `Item(nameOrIndex)` | Access event by name or index |
| Events Collection | `AddUserEvent` | `AddUserEvent(Name, [Link], [Type], [ScanTime], [ChangeOnDisconnect])` | Create user event |
| Events Collection | `RemoveUserEvent` | `RemoveUserEvent(Name)` | Remove user event |
| Event | `Name` | (read-only) | Event name |
| Event | `AddScript` | `AddScript(bstrCode)` | Add script (body without Sub/End Sub) |
| Event | `RemoveAll` | `RemoveAll()` | Remove all scripts |
| UserEvent | `Name` | (read-only) | User event name |
| UserEvent | `Link` | String | Evaluated expression |
| UserEvent | `Type` | Integer (0,1,2) | Trigger type |
| UserEvent | `ScanTime` | Integer (ms) | Repetition interval (Type=1) |
| UserEvent | `ChangeOnDisconnect` | Boolean | Disconnection = change (Type=2) |
| UserEvent | `AddScript` | `AddScript(bstrCode)` | Add script |
| UserEvent | `RemoveAll` | `RemoveAll()` | Remove all scripts |
| Any | `Links` | (read-only) | Returns Links collection of the object |
| Links Collection | `Item` | `Item(PropertyName)` | Returns association on property, or Nothing |
| Links Collection | `CreateLink` | `CreateLink(Property, Source, [BindType])` | Create association programmatically |
| Any | `RunEvent` | `RunEvent(EventName, [Args])` | Execute event scripts |
| Application (Studio, Servidor, Viewer) | `EnumMembers` | `EnumMembers(Object, [OutputOption=0], [IncludeHidden=False], [IncludeNonBrowsable=False])` | Vetor com as propriedades de qualquer objeto: nomes (0) ou `E3PropertyDescription` com `Name`/`Type`/`Flags`/`Value` (1). ≥ 7.0.669 |

---

## Pre-defined Events by Object Type

### Screen Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `Click` | (none) | Left click on the screen. |
| `DblClick` | (none) | Double click on the screen. |
| `KeyDown` | `KeyCode, Shift` | Key pressed. Shift: 4=SHIFT, 8=CTRL, 12=CTRL+SHIFT. |
| `KeyUp` | (none) | Key released. |
| `MouseDown` | `Button, ShiftState, MouseX, MouseY` | Mouse button pressed. Button: 1=left, 2=right, 4=middle. |
| `MouseUp` | (none) | Mouse button released. |
| `OnPreShow` | `Arg` | Before the screen is displayed. Arg comes from OpenScreen/ShowScreen. |
| `OnShow` | (none) | When the screen is displayed. |
| `OnHide` | (none) | When the screen is closed. |

### Item/Tag Events (IExtItem)

| Event | Parameters | Description |
|-------|-----------|-------------|
| `OnStartRunning` | (none) | When the object is initialized/activated. |
| `OnStopRunning` | (none) | When the object stops running. |

### ActiveX/MSForms Control Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `Click` | (none) | Click on the control. |
| `DblClick` | (none) | Double click on the control. |
| `KeyPress` | `KeyAscii` | Character key pressed (ANSI code). |
| `Change` | (none) | Control value changed. |
| `Error` | (none) | Error in the control. |

### ElipseX/XControl Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `Constructor` | (none) | When the ElipseX is started (initialize values). |
| `CustomConfig` | (none) | Custom configuration — **standard entry point for creating-scripts-by-scripts pattern**. |

> **CustomConfig workflow (confirmed):**
> - Paste master script in `CustomConfig` event of XControl
> - In Viewer: right-click XControl → **Configurar** to execute
> - Access Screen siblings via `Screen.Item("ObjectName")`
> - The script runs once and injects code into target objects permanently
> - `On Error Resume Next` at the top is acceptable **only** in a multi-operation installer, **with an `Err.Number` check after each operation** (the template below counts the failures and does not report success when one fails)
> - ⚠️ **Mas OERN tem contrato:** funciona aqui (installer multi-operação) **porque** você checa `Err.Number` por operação + loga. Em **evento simples** (um `Click` que faz 1-2 coisas), NÃO ligue OERN reflexivamente — ele **engole o erro de diagnóstico** e o botão "não faz nada" silenciosamente; prefira deixar a caixa de erro do Elipse estourar (linha + HRESULT). Ressalva completa em [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md) ("RESSALVA (runtime/eventos)").

### Viewer Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `OnLogin` | (none) | When user logs in. |
| `OnLogout` | (none) | When user logs out. |
| `OnInactive` | (none) | When inactivity is detected. |

---

## Examples

> 🔴 **Se o script tiver de rodar também em build ≤ 7.0.548, leia antes de copiar os exemplos abaixo com `RemoveAll` + `AddScript`:** até o 7.0.548, em design-time, o `RemoveAll` **invalidava o handle do evento** — o `AddScript` seguinte reportava `Count=1` mas o script **NÃO persistia** ao salvar (falha silenciosa). Nesses builds, **re-obtenha o evento** (`Set evt = obj.ObjectEvents.Item("...")` de novo) ENTRE o `RemoveAll` e o `AddScript`; os exemplos abaixo não o fazem. **A partir do 7.0.549** o mesmo handle funciona e os exemplos valem como estão. Detalhe na seção "🔴 Após `Event.RemoveAll`" no fim.

### 1. Basic: Add Script to Pre-defined Event

```vb
Sub AdicionarScriptAEvento()
  ' 1. Get reference to target object
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  ' 2. Access the events collection
  Dim eventos
  Set eventos = obj.ObjectEvents

  ' 3. Get the specific event (by name or index)
  Dim evento
  Set evento = eventos.Item("OnStartRunning")

  ' 4. Remove existing scripts (optional)
  evento.RemoveAll

  ' 5. Add new script (ONLY the body, no Sub/End Sub)
  evento.AddScript "MsgBox ""Objeto iniciado!"""
End Sub
```

### 2. Create User Event with Script

```vb
Sub CriarEventoDeUsuarioComScript()
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  Dim eventos
  Set eventos = obj.ObjectEvents

  ' Create user event: Name, Link expression, Type, ScanTime, ChangeOnDisconnect
  Dim userEvt
  Set userEvt = eventos.AddUserEvent("MeuEvento", _
    "Dados.Temperatura > 100", _
    0, _
    1000, _
    0)

  ' Add script to user event
  userEvt.AddScript "MsgBox ""Temperatura acima do limite!"""
End Sub
```

### 3. Add Scripts to Multiple Events

```vb
Sub AdicionarMultiplosScripts()
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  Dim eventos
  Set eventos = obj.ObjectEvents

  ' Add script to OnStartRunning
  Dim evtStart
  Set evtStart = eventos.Item("OnStartRunning")
  evtStart.RemoveAll
  evtStart.AddScript "Value = 0"

  ' Add script to OnStopRunning
  Dim evtStop
  Set evtStop = eventos.Item("OnStopRunning")
  evtStop.RemoveAll
  evtStop.AddScript "MsgBox ""Tag parado"""
End Sub
```

### 4. Multiline Script Building

```vb
Sub ScriptMultilinhas()
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  Dim evt
  Set evt = obj.ObjectEvents.Item("OnStartRunning")
  evt.RemoveAll

  ' For multiline scripts, use vbCrLf for line breaks
  Dim codigo
  codigo = "Dim x" & vbCrLf
  codigo = codigo & "x = Value * 2" & vbCrLf
  codigo = codigo & "If x > 100 Then" & vbCrLf
  codigo = codigo & "  MsgBox ""Valor alto: "" & CStr(x)" & vbCrLf
  codigo = codigo & "End If"

  evt.AddScript codigo
End Sub
```

### 5. Remove User Event

```vb
Sub RemoverEventoDeUsuario()
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  obj.ObjectEvents.RemoveUserEvent "MeuEvento"
End Sub
```

### 6. Create Tag and Add Script

```vb
Sub CriarTagComScript()
  Dim dados
  Set dados = Application.GetObject("Dados")

  ' Create new internal tag
  Dim novoTag
  Set novoTag = dados.AddObject("InternalTag", True, "MeuNovoTag")

  ' Access tag events and add script
  Dim evt
  Set evt = novoTag.ObjectEvents.Item("OnStartRunning")
  evt.AddScript "Value = 42"
End Sub
```

### 7. Temperature Monitoring with User Event

```vb
Sub ConfigurarMonitoramento()
  Dim tag
  Set tag = Application.GetObject("Dados.Temperatura")

  ' Type=2 (OnValueChanged), ChangeOnDisconnect=True
  Dim userEvt
  Set userEvt = tag.ObjectEvents.AddUserEvent( _
    "MonitorTemp", _
    "Dados.Temperatura", _
    2, _
    0, _
    True)

  Dim codigo
  codigo = "Dim ts" & vbCrLf
  codigo = codigo & "ts = Now()" & vbCrLf
  codigo = codigo & "Application.GetObject(""Dados.LogTemp"").Value = " & _
    """["" & CStr(ts) & ""] Temp: "" & CStr(Value)"

  userEvt.AddScript codigo
End Sub
```

### 8. Iterate All Events of an Object

```vb
Sub ListarEventos()
  Dim obj
  Set obj = Application.GetObject("Dados.MeuTag")

  Dim eventos
  Set eventos = obj.ObjectEvents

  Dim msg
  msg = "Eventos (" & CStr(eventos.Count) & "):" & vbCrLf

  Dim i
  For i = 1 To eventos.Count
    Dim evt
    Set evt = eventos.Item(i)
    msg = msg & i & ": " & evt.Name & vbCrLf
  Next

  MsgBox msg
End Sub
```

### 9. Copy Script Between Objects

```vb
Sub CopiarScriptEntreObjetos()
  Dim destino
  Set destino = Application.GetObject("Dados.TagDestino")

  Dim evtDestino
  Set evtDestino = destino.ObjectEvents.Item("OnStartRunning")

  evtDestino.RemoveAll
  evtDestino.AddScript "Value = Application.GetObject(""Dados.TagOrigem"").Value * 2"
End Sub
```

### 10. Add Script to Screen Button

```vb
Sub AdicionarScriptAoBotao()
  Dim botao
  Set botao = Screen.Item("CommandButton1")

  Dim evt
  Set evt = botao.ObjectEvents.Item("Click")
  evt.RemoveAll

  Dim codigo
  codigo = "Dim tag" & vbCrLf
  codigo = codigo & "Set tag = Application.GetObject(""Dados.Contador"")" & vbCrLf
  codigo = codigo & "tag.Value = tag.Value + 1" & vbCrLf
  codigo = codigo & "MsgBox ""Contador: "" & CStr(tag.Value)"

  evt.AddScript codigo
End Sub
```

### 11. WhileTrue Polling Event

```vb
Sub CriarEventoWhileTrue()
  Dim tag
  Set tag = Application.GetObject("Dados.Sensor")

  ' Type 1 = uetWhileTrue, ScanTime = 5000ms (5 seconds)
  Dim userEvt
  Set userEvt = tag.ObjectEvents.AddUserEvent( _
    "PollingCheck", _
    "Dados.SistemaAtivo", _
    1, _
    5000, _
    0)

  Dim codigo
  codigo = "Dim valor" & vbCrLf
  codigo = codigo & "valor = Application.GetObject(""Dados.Sensor"").Value" & vbCrLf
  codigo = codigo & "If valor > 200 Then" & vbCrLf
  codigo = codigo & "  Application.GetObject(""Dados.AlarmeAtivo"").Value = True" & vbCrLf
  codigo = codigo & "End If"

  userEvt.AddScript codigo
End Sub
```

### 12. Quick Reference Pattern

```vb
' === COMPLETE PATTERN ===

' 1. Get target object
Dim alvo
Set alvo = Application.GetObject("ObjectPath")

' 2. Access events collection
Dim eventos
Set eventos = alvo.ObjectEvents

' 3A. For PRE-DEFINED event:
Dim evt
Set evt = eventos.Item("EventName")  ' e.g.: "OnStartRunning", "Click"
evt.RemoveAll                        ' Clear previous scripts
evt.AddScript "script body here"     ' Add new script

' 3B. For NEW user event:
Dim userEvt
Set userEvt = eventos.AddUserEvent("EventName", "Expression.Link", 0, 1000, 0)
userEvt.AddScript "script body here"

' 4. To EXECUTE an event programmatically:
alvo.RunEvent "EventName"

' 5. To REMOVE a user event:
eventos.RemoveUserEvent "EventName"
```

---

### 13. CommandButton via XControl CustomConfig (confirmed pattern)

This is the standard pattern for injecting scripts into Screen buttons at runtime. Paste in the `CustomConfig` event of an XControl on the same screen. In Viewer: right-click XControl → **Configurar**.

```vb
' Cole no CustomConfig do XControl. Acessa botões via Screen.Item().
' No Viewer: botão direito no XControl > Configurar para executar.

On Error Resume Next
' OERN no topo SO porque cada botao abaixo e conferido (Err.Clear antes, leitura do Err depois):
' sem isso, um botao inexistente vira no-op calado e o script ainda diria "configurados".
Dim falhas : falhas = ""

' --- BtnLigar: habilita TagDemo1 ---
Dim evtLigar
Err.Clear : Set evtLigar = Nothing
Set evtLigar = Screen.Item("BtnLigar").ObjectEvents.Item("Click")
evtLigar.RemoveAll
Dim cLigar
cLigar = "Dim tag" & vbCrLf
cLigar = cLigar & "Set tag = Screen.Item(""TagDemo1"")" & vbCrLf
cLigar = cLigar & "tag.Enabled = True" & vbCrLf
cLigar = cLigar & "Application.GetObject("":Dados.LogStatus"").Value = ""HABILITADO em "" & CStr(Now())"
evtLigar.AddScript cLigar
If Err.Number <> 0 Then falhas = falhas & "BtnLigar: " & Err.Description & vbCrLf

' --- BtnDesligar: desabilita TagDemo1 ---
Dim evtDesligar
Err.Clear : Set evtDesligar = Nothing
Set evtDesligar = Screen.Item("BtnDesligar").ObjectEvents.Item("Click")
evtDesligar.RemoveAll
Dim cDesligar
cDesligar = "Dim tag" & vbCrLf
cDesligar = cDesligar & "Set tag = Screen.Item(""TagDemo1"")" & vbCrLf
cDesligar = cDesligar & "tag.Enabled = False" & vbCrLf
cDesligar = cDesligar & "Application.GetObject("":Dados.LogStatus"").Value = ""DESABILITADO em "" & CStr(Now())"
evtDesligar.AddScript cDesligar
If Err.Number <> 0 Then falhas = falhas & "BtnDesligar: " & Err.Description & vbCrLf

' --- BtnStatus: exibe status atual ---
Dim evtStatus
Err.Clear : Set evtStatus = Nothing
Set evtStatus = Screen.Item("BtnStatus").ObjectEvents.Item("Click")
evtStatus.RemoveAll
Dim cStatus
cStatus = "Dim tag" & vbCrLf
cStatus = cStatus & "Set tag = Screen.Item(""TagDemo1"")" & vbCrLf
cStatus = cStatus & "Dim status" & vbCrLf
cStatus = cStatus & "If tag.Enabled Then" & vbCrLf
cStatus = cStatus & "  status = ""HABILITADO""" & vbCrLf
cStatus = cStatus & "Else" & vbCrLf
cStatus = cStatus & "  status = ""DESABILITADO""" & vbCrLf
cStatus = cStatus & "End If" & vbCrLf
cStatus = cStatus & "MsgBox ""TagDemo1 esta: "" & status & vbCrLf & ""Valor: "" & CStr(tag.Value)"
evtStatus.AddScript cStatus
If Err.Number <> 0 Then falhas = falhas & "BtnStatus: " & Err.Description & vbCrLf
Err.Clear

If falhas = "" Then
    MsgBox "Scripts configurados!"
Else
    MsgBox "FALHOU em:" & vbCrLf & falhas, vbCritical
End If
```

### 🔴 Após `Event.RemoveAll` — até o 7.0.548 era preciso RE-OBTER o evento antes do `AddScript`, senão o script NÃO persistia (design-time); a partir do 7.0.549, não

> ✅ **A partir do 7.0.549, `RemoveAll` não invalida o handle** e o `AddScript` seguinte no mesmo handle **persiste sem re-obter o evento** (conferido por `/runscript` no 7.0.549 e no 7.0.550: o script sobreviveu a `SaveAll`+`OpenDomain`, `Click` reabriu com `Count=1`). **De 5.0 b376 até o 7.0.548**, re-obtenha o evento entre o `RemoveAll` e o `AddScript` (Eventos de Usuário nunca precisaram); se o script tiver de rodar também nesses builds, re-obtenha sempre — no 7.0.549+ é dispensável e inofensivo. O resto desta seção descreve o comportamento desses builds.

**Como funciona nos builds ≤ 7.0.548.** Ao **re-injetar** o script de um evento que **já tem** um pick, dentro de um CustomConfig (Studio design-time):

```vb
Set evt = btn.ObjectEvents.Item("Click")
evt.RemoveAll          ' <-- isto INVALIDA o handle 'evt'
evt.AddScript cod      ' <-- escreve num handle STALE: reporta Count=1, mas NAO persiste (some no save)
```

`Event.RemoveAll` (sobre um evento **não-vazio**) reconstrói a coleção interna de picks e **deixa obsoleto o `evt` que você segura**. O `AddScript` seguinte "funciona" em memória (`evt.Count` vira 1) mas o pick **não é salvo** — ao salvar, o `Click` fica vazio (botão sem negrito no editor). Assinatura clássica: a **1ª execução** injeta OK (evento estava vazio → `RemoveAll` é no-op → handle continua válido), mas da **2ª execução em diante** o script **some** (evento não-vazio → `RemoveAll` invalida o handle).

**✅ Contorno nos builds ≤ 7.0.548 — re-obter o evento ENTRE o `RemoveAll` e o `AddScript`:**

```vb
Set evt = btn.ObjectEvents.Item("Click")
evt.RemoveAll
Set evt = btn.ObjectEvents.Item("Click")   ' RE-OBTER o handle fresco (obrigatorio so ate 7.0.548)
evt.AddScript cod                           ' agora persiste
```

**⚠️ Nos builds afetados (≤ 7.0.548), `Event.Count`/`GetScript()` NÃO provam persistência.** Mesmo lido de um handle NOVO logo após o `AddScript`, `Count` pode dar 1 num caso que **não** foi salvo (provado no probe A/B: o handle stale reportava `Count=1` e o botão ficava sem script mesmo assim). A única confirmação confiável é **salvar (Ctrl+Shift+S) e checar o negrito** no dropdown de eventos do Studio. Não use `Count` como prova de gravação.

**Boas práticas para instalador multi-objeto** (evitam armadilhas correlatas):
1. **Reset por iteração:** `Set btn = Nothing : Set evt = Nothing` no topo do loop; pegue o `evt` do `btn` **da vez** — nunca opere um `evt` herdado de outra iteração (sob `On Error Resume Next`, um `Set evt = ...` que falhe em silêncio deixaria o `evt` anterior, e você mexeria no botão errado).
2. **Valide na hora:** após `Set evt = ...Item("Click")`, cheque `If Err.Number <> 0 Or evt Is Nothing Then` e pule.
3. **Criar só se não existir:** ache o filho da Tela (`Screen.Item(nome)`, ou enumere `For Each o In Screen` casando `o.Name` — robusto em design-time) e só `AddObject` se não achar, para não duplicar.
4. **Operacional:** o `.vbs` em disco **não** atualiza o XControl carrier — **re-cole** o código antes de cada *Configurar* e **Ctrl+Shift+S** depois.

**✅ Padrão correto — loop sobre array (com o re-fetch após `RemoveAll`: obrigatório só até o 7.0.548, mantido aqui para o mesmo código valer em qualquer build):**

```vb
On Error Resume Next
logTxt = "" : okN = 0 : errN = 0

' nome ; caption ; X ; Y ; codigo do Click
defs = Array( _
  Array("BtnStatus",  "Status",  1000, 1000, "MsgBox ""Status"""), _
  Array("BtnGravar",  "Gravar",  1000, 2500, "MsgBox ""Gravar"""), _
  Array("BtnLer",     "Ler",     1000, 4000, "MsgBox ""Ler""") )

For i = 0 To UBound(defs)
    Set btn = Nothing : Set evt = Nothing            ' reset por iteracao
    nm = defs(i)(0) : cap = defs(i)(1) : px = defs(i)(2) : py = defs(i)(3) : cod = defs(i)(4)

    Err.Clear
    Set btn = Screen.Item(nm)                        ' achar (so cria se faltar, p/ nao duplicar)
    If Err.Number <> 0 Then Set btn = Nothing
    Err.Clear
    If btn Is Nothing Or VarType(btn) = 0 Then
        Set btn = Screen.AddObject("CommandButton", True, nm)
        If Err.Number <> 0 Then logTxt = logTxt & "[ERRO] criar " & nm & vbCrLf : errN = errN+1 : Set btn = Nothing
        Err.Clear
    End If

    If Not (btn Is Nothing) And VarType(btn) <> 0 Then
        btn.Caption = cap : btn.X = px : btn.Y = py : Err.Clear

        Set evt = btn.ObjectEvents.Item("Click")
        If Err.Number <> 0 Or evt Is Nothing Then
            logTxt = logTxt & "[ERRO] sem Click em " & nm & vbCrLf : errN = errN+1 : Err.Clear
        Else
            evt.RemoveAll : Err.Clear                       ' limpa o script antigo
            Set evt = btn.ObjectEvents.Item("Click")        ' *** RE-OBTER: ate 7.0.548 o RemoveAll deixava o handle STALE ***
            Err.Clear
            evt.AddScript cod                               ' injeta no handle FRESCO -> persiste
            If Err.Number <> 0 Then Err.Clear : Set evt = btn.ObjectEvents.Item("Click") : evt.AddScript cod
            Err.Clear
            logTxt = logTxt & "[OK] " & nm & " (confirme negrito apos salvar)" & vbCrLf : okN = okN+1
        End If
    End If
Next

MsgBox okN & " OK, " & errN & " ERRO" & vbCrLf & vbCrLf & logTxt, vbInformation, "Setup botoes"
```

> Até o 7.0.548 o ponto crítico era o **re-fetch do `evt` após o `RemoveAll`** (linha marcada): sem ele, a reinjeção não persistia, mesmo o `Count` dizendo o contrário. A partir do 7.0.549 essa linha é dispensável (e inofensiva). Confirme sempre pelo **negrito após salvar**, não pelo `Count`.

When generating scripts programmatically, verify:

- [ ] Using `Application.GetObject()` for tags/drivers or `Screen.Item()` for Screen objects
- [ ] When using `Screen.Item()`, XControl must be on the **same screen** as the target objects
- [ ] Accessing `ObjectEvents` to get events collection
- [ ] Using `Item(name)` for pre-defined events or `AddUserEvent()` for new ones
- [ ] When replacing a script: `RemoveAll()`, then `AddScript()`. If the script must also run on builds ≤ 7.0.548, **re-fetch the event** (`Set evt = obj.ObjectEvents.Item("...")` again) between the two — up to 7.0.548, in design-time, `RemoveAll` invalidated the handle and the new script didn't persist (not needed from 7.0.549 on). Confirm by saving, not by `Count`/`GetScript()`
- [ ] In `AddScript()`, passing **only the body** (no Sub/End Sub)
- [ ] Using `""` for quotes inside the script code string
- [ ] Using `vbCrLf` for line breaks in multiline scripts
- [ ] `On Error Resume Next` only with an `Err.Number` check **after each operation** (and `Set x = Nothing` before each `Set x = ...`, `If Err.Number <> 0 Then Exit For` on the first line of a `For Each`) — never as a blanket "avoid partial failures" switch; see `elipse-debug-scripts` §3
- [ ] Testing with `RunEvent()` if immediate execution is needed
- [ ] Cleaning up user events with `RemoveUserEvent()` when no longer needed
