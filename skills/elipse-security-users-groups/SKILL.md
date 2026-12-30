---
name: elipse-security-users-groups
description: >
  Users/grupos + login/logout runtime/design-time no Elipse E3/Power.
  **(1) `[?Server]` é RUNTIME-ONLY** — em design-time/Setup_Studio.vbs `GetObject`
  retorna Empty e FALHA EM SILÊNCIO; rode em runtime, NUNCA no Setup_Studio.
  **(2) `:` prefix OBRIGATÓRIO** (sem ele=Empty, NÃO Nothing; `Is Nothing` falha).
  **(3) 1º usuário: só admin E3 por script** (>=7.0.698; antes, só pela GUI). **(4) `Name`=login ≠ `FullName`=display.** `LoginUser` retorna
  `OpStatus`; NÃO existe Logon/Logoff; Viewer tem `OnLogin`/`OnLogout`. Permissões
  granulares NÃO scriptáveis (GUI-only). Triggers: "Application.Login",
  "Application.Logout", "fazer login", "abrir dialogo login", "deslogar usuario",
  "criar usuario via script", "CreateUser", "CreateGroup", "AddToGroup",
  "[?Server].Security", "grupo Manutencao", "IsUserMemberOfGroup", "E3GetActor",
  "usuario E3 ou Windows", "colon prefix GetObject", "runtime-only nao design-time",
  "bootstrap 1º admin", "Name versus FullName", "OpStatus", "OnLogin OnLogout".
---

# Elipse E3 / Power — Security: Users, Groups, and Permissions

This skill covers the runtime security API for the Elipse Server: how to **create, configure, and manage users and groups programmatically**, along with the boundary line — what's scriptable vs. what requires manual configuration in the Studio.

> **Companion skills:**
> - [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md) — other `[?Server]` subtrees: Domain config, Clients sessions, License counters, RemoteDomains. Shares the same `[?Server]` root and bracket convention.
> - [`elipse-project-installer`](../elipse-project-installer/SKILL.md) — design-time API to create a project's data model (combine with this skill for security setup in installers).
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — script auto-wrap, naming conventions, `AddScript` injection.

---

## ⚠️ LEIA PRIMEIRO — Bootstrap do 1º admin: por SCRIPT a partir do 7.0.698 (antes, só pela GUI)

✅ **A partir do 7.0.698**, num Domínio **sem nenhum usuário** (todo Domínio novo), `[?Server].Security.Users.CreateUser`, chamado por script **de runtime** (do servidor, ex.: `OnStartRunning` de tag no E3Run, ou do Viewer), cria o 1º usuário e o grava no Domínio. A regra:

- O 1º usuário **tem de ser administrador com autenticação do E3**: `users.CreateUser "admin", 0, True, "Administrador", senhaPedidaAoUsuario` (Type `0`, IsAdmin `True`). Nome completo e senha ficam gravados (`LoginUser` com a senha certa `True`, errada `False`) e o usuário continua lá depois de recarregar o Domínio.
- Usuário comum ou administrador **Windows** como 1º usuário → **`0x8004F415`**, "O primeiro usuário do Domínio deve ser um administrador com autenticação do E3.", e **nada** é gravado (`Count` continua 0). O usuário não é promovido a admin sozinho.
- Um **grupo** criado antes (`Groups.CreateGroup`) não conta como usuário: o 1º usuário continua tendo de ser admin.
- Depois do 1º admin valem as permissões normais (seção abaixo): sem a permissão de configurar usuários/grupos → **`0x8004F605`**. O script do servidor roda como `System` e tem permissão, então o E3Run pode criar os usuários comuns logo em seguida.
- Domínio antigo **com usuários mas sem nenhum administrador**: crie primeiro o administrador E3, e só depois os demais usuários.
- `[?Server]` continua **runtime-only**: em `/runscript`/CustomConfig no design-time o `GetObject` dá `Empty`. Para um Setup 100% script, crie o Domínio por `/runscript` e deixe o `CreateUser` do 1º admin num script de runtime (tag com `OnStartRunning`, ou botão).

🕰️ **Até o 7.0.697** o 1º admin **não** sai por script: num Domínio sem nenhum usuário, `[?Server].Security.Users` **existe** (`UsersNode`, `Count=0`, `Err 0`), mas `CreateUser`, `CreateGroup` e `AddToGroup` dão **`0x80004005`** (sem descrição), inclusive para o 1º admin e como script do servidor. Nesses builds o caminho é o bootstrap pela GUI abaixo.

### Bootstrap pela GUI (~30 segundos; obrigatório até o 7.0.697, alternativa depois)

1. **Studio → Arquivo → Usuários…** (menu superior)
2. Diálogo "Usuários e Grupos" abre — se for projeto novo, mostra: *"Nenhum administrador foi encontrado no Domínio. Um novo usuário administrador deve ser criado."*
3. Clicar **Novo… → Usuário** → preencher Nome / Tipo (Autenticação do Elipse E3) / Nome completo / Senha
4. **Marcar a opção que dá privilégio de Administrador** (a propriedade `IsAdministrator = True` aplicada via diálogo)
5. **OK → Aplicar**

### Depois do 1º admin: o que muda

- **Toda a API de Security vira scriptável, logado como admin:** no Viewer, `Application.LoginUser "admin", senhaPedidaAoUsuario` e depois `CreateUser`/`CreateGroup`/`AddToGroup`/`RemoveUser` com `Err 0`. Sem login, ou com usuário sem a permissão → **`0x8004F605`** ("Essa operação não é permitida com o usuário '…'").
- 🔴 **Rodar/parar/fechar o Domínio passa a exigir login.** `E3Admin /Start`, `/Stop` e `/Close` abrem a caixa **"Acesso Restrito"** e o processo só termina quando alguém responde (uma caixa por comando; vários comandos = várias caixas empilhadas na tela do usuário). Em automação desassistida, não use o CLI do E3Admin num Domínio com usuários cadastrados.
- **No Studio por script:** `Application.CloseDomain` de um Domínio **rodando**, sem login, dá **`0x8004F605`** sem abrir caixa; depois de `Application.LoginUser` com um usuário autorizado, fecha o Domínio e encerra o E3Run.
- **A janela Usuários do Studio** (Arquivo → Usuários) e o `Viewer.UserAdministration` exigem a permissão de editar usuários; sem ela, aparece a mensagem de permissão.
- "Forçar troca de senha", conta bloqueada/desabilitada e as políticas de senha ficam na aba **Propriedades de Segurança** (lista de propriedades) do usuário: **não são scriptáveis** (das propriedades de segurança, o `UserNode` só expõe `FullName`, `IsAdministrator` e `Password`).

### 🔴 GOTCHA — Login da Studio NÃO é herdado pelo Viewer (validado empiricamente 2026-06-09)

Quando você pressiona **F9 (Executar Aplicativo)**, o Viewer abre como **"Anônimo"** independente de você estar logado como admin na Studio. São **sessões de autenticação separadas**:

| Sessão | Login | Capacidades em `[?Server].Security` |
|--------|-------|-------------------------------------|
| Studio (design-time) | persistente entre runs | edita projeto via dialog Arquivo→Usuários |
| Viewer (runtime após F9) | inicia como "Anônimo" | CreateUser/CreateGroup: ❌ até fazer login (1º administrador do Domínio: ver acima) |

**Sintoma típico (msg de erro real):**
> "Essa operação não é permitida com o usuário 'Anônimo'."

**Fix:** ANTES de qualquer operação privilegiada (Create/Remove/AddToGroup) no Viewer, fazer Login via `Application.Login(True)` ou via botão de Login do app, entrando como admin.

**Detecção em script (Case A inline em botão):**

```vb
On Error Resume Next
Dim currentUser
currentUser = ""
currentUser = Application.GetFullUserName()
Err.Clear
On Error GoTo 0      ' só a leitura do usuário fica sob OERN; daqui em diante, erro aparece
If LCase(currentUser) = "anonimo" Or LCase(currentUser) = "anônimo" Or _
   LCase(currentUser) = "anonymous" Or Len(Trim(currentUser)) = 0 Then
    MsgBox "Faça Login como admin antes de continuar.", vbExclamation
    Exit Sub
End If
' (segue criando users/groups — agora tem permissão; se for installer multi-fase, religue o OERN
'  e cheque Err.Number a cada operação — ver elipse-debug-scripts §3)
```

### 🆕 `Name` vs `FullName` — propriedades DIFERENTES do mesmo user (2026-06-09)

Validado empiricamente: o mesmo usuário tem 2 nomes acessíveis por APIs diferentes:

| Propriedade | API de acesso | Exemplo (admin) |
|-------------|---------------|-----------------|
| **`Name`** (login) | `userNode.Name` ou `Viewer1.User` (link em DispUsuario) | `admin` |
| **`FullName`** (descrição) | `userNode.FullName` ou `Application.GetFullUserName()` | `Administrador` |

**Setados onde:**
- Studio: Arquivo → Usuários → diálogo → campo "Nome:" = `Name` / campo "Nome completo:" = `FullName`
- Script: `users.CreateUser(name, type, isAdmin, fullName, password)` — 5º arg é password, 4º é FullName

**Quando usar cada um:**
- `Name` (login) — pra identificação/logging único, auditoria de quem fez o quê (`AlarmField.Operator`, etc.)
- `FullName` — pra display amigável ao usuário ("Bem-vindo, Administrador" vs "Bem-vindo, admin")

**Gotcha:** o link `Viewer1.User` em DrawString retorna `Name` (login), mas `Application.GetFullUserName()` retorna `FullName`. Confundir resulta em strings "vazias" em comparações (`If user = "admin"` vs `If user = "Administrador"`).

---

**Matriz de operações permitidas por sessão Viewer:**

| Operação | Anônimo | Usuário comum | Admin |
|----------|---------|---------------|-------|
| `secUsers.CreateUser/RemoveUser` (1º administrador: ver "LEIA PRIMEIRO") | ❌ | ❌ | ✅ |
| `secGroups.CreateGroup/RemoveGroup` | ❌ | ❌ | ✅ |
| `user.AddToGroup/RemoveFromGroup` | ❌ | ❌ | ✅ |
| `Application.Login/Logout` | ✅ | ✅ | ✅ |

---

### 🔴 LIMITAÇÃO FUNDAMENTAL — `[?Server]` é RUNTIME-ONLY (validado empiricamente 2026-06-09)

**`[?Server]` é objeto do E3 SERVER RUNNING**, não da Studio em design-time. Consequências práticas:

| Contexto | `Application.GetObject(":[?Server].Security.Users")` | Funciona? |
|----------|-----------------------------------------------------|-----------|
| Viewer rodando (F9 ativo) | retorna o objeto Server real | ✅ SIM |
| Botão Click em Tela durante runtime | mesma coisa | ✅ SIM |
| Tag.OnStartRunning, OnValueChange, etc. | runtime do Server | ✅ SIM |
| **CustomConfig de XControl (Studio design-time)** | retorna **`Empty`** sempre | ❌ **NÃO** |
| Setup_Studio.vbs via XControl carrier | mesma coisa do CustomConfig | ❌ **NÃO** |

**O que isso significa:** A automação de Security via script **NÃO PODE RODAR em Setup_Studio.vbs**. Tem que rodar em **runtime**. Caminhos viáveis:

1. **Caminho A — Manual via Studio dialog (mais rápido, ~2 min):**
   - Arquivo → Usuários e Grupos (a Studio acessa direto via project files)
   - Criar grupos + usuários + adicionar a grupos
   - Não precisa Server rodar

2. **Caminho B — Script em Botão Click da Tela (1 vez, em runtime):**
   - Criar `TelaSetupUsers` temporária com Botão "Configurar Usuários"
   - Click event = código de CreateUser/CreateGroup/AddToGroup
   - F9 → Login como admin → clicar botão → users criados
   - Apagar TelaSetupUsers depois

3. **Caminho C — `OnStartRunning` de uma Tag dummy:**
   - Tag.OnStartRunning roda quando o Server inicia (já em runtime)
   - Idempotente: checa `UserExists` antes de criar
   - Auto-executa sem botão

### Depois do admin existir + Server rodando, tudo é scriptável

> 🔴 **GOTCHA SECUNDÁRIO — Path PRECISA do `:` prefixado (validado empiricamente 2026-06-09):**
>
> O AppBrowser do Studio (botão direito num objeto → "Buscar objeto…") gera todos os paths absolutos com **`:` prefixado** — `":[?Server].Security.Users"`. Sem o `:`, `Application.GetObject` retorna **`Empty`** (NÃO `Nothing`) em contextos como CustomConfig de XControl. Resultado: `If x Is Nothing Then` é **falsa-negativa** — a checagem nunca dispara, e a primeira chamada à propriedade dá erro "Object required" silencioso (engolido pelo `On Error Resume Next`).
>
> **Use SEMPRE o `:` prefix em todos os GetObject que apontam pra `[?Server]`.**

```vb
' ✅ Pattern CORRETO (com colon prefix):
Set users  = Application.GetObject(":[?Server].Security.Users")
Set groups = Application.GetObject(":[?Server].Security.Groups")

groups.CreateGroup "Operacao", 0
groups.CreateGroup "Manutencao", 0
users.CreateUser "operador1", 0, False, "Operador da Linha 1", "senha123"
r = Application.GetObject(":[?Server].Security.Users.[operador1]").AddToGroup("Operacao")   ' use o retorno: serve no servidor e no Viewer
```

### Pre-flight check ROBUSTO (refuta versão anterior — `Is Nothing` é unreliable)

```vb
' ❌ ANTI-PATTERN (Is Nothing falsa-negativa quando GetObject retorna Empty):
'    Set u = Application.GetObject(":[?Server].Security.Users")
'    If u Is Nothing Then ...    ' NUNCA dispara mesmo com path errado!

' ✅ PATTERN CORRETO — testar via Count direto, capturar erro:
Dim secUsers, nCount
On Error Resume Next
Set secUsers = Application.GetObject(":[?Server].Security.Users")
nCount = -1
Err.Clear
nCount = secUsers.Count          ' erro aqui se secUsers for Empty/inválido
If Err.Number <> 0 Or nCount < 0 Then
    MsgBox "ABORTADO — Não consigo ler Security.Users.Count: " & Err.Description, vbCritical
    Exit Sub
End If
If nCount = 0 Then
    ' >= 7.0.698: o 1º usuário pode ser criado aqui, desde que seja admin E3
    '   secUsers.CreateUser "admin", 0, True, "Administrador", senhaPedidaAoUsuario
    ' <= 7.0.697: não sai por script; crie via Arquivo → Usuários... e rode de novo
    MsgBox "ABORTADO — Nenhum admin criado. Crie via Arquivo → Usuários...", vbCritical
    Exit Sub
End If
' (segue criando usuários/grupos automaticamente)
```

> 💡 **Por que `Count` em vez de `Is Nothing`:**
> 1. **`Empty` ≠ `Nothing`** — VBScript distingue: `Empty Is Nothing` retorna `False`! (gotcha histórico de OLE Automation)
> 2. **`Count` dá erro real** se o objeto não está disponível — captura via `Err.Number` é confiável
> 3. **Funciona pra qualquer collection** — mesmo pattern p/ `Groups.Count`, `RemoteDomains.Count`, etc.

> 💡 Até o **7.0.697** este é o **caso canônico do padrão híbrido VBS+Manual** (~30s de GUI = liberar 100% da Security API para automação subsequente; ver `elipse-project-installer` → Path C — Hybrid). A partir do **7.0.698** o 1º admin E3 sai por script de runtime e o checkpoint manual deixa de ser obrigatório.

---

## The `[?Server]` entry point

All security operations go through `[?Server]` — a real runtime object of type `ServerNode` exposed by the E3 Server. It's NOT a placeholder or macro; it's a navigable object with concrete children.

```
[?Server]                                 ← root, type ServerNode
  ├── Clients     → who's connected (RemoteDomains, Studios, Viewers)
  ├── Domain      → project structure (Files, RemoteDomains, Servers)
  ├── License     → license info
  └── Security    → SecurityNode
        ├── Groups   → GroupsNode collection
        │   └── [name]   → GroupNode individual
        └── Users    → UsersNode collection
            └── [name]   → UserNode individual
```

### ⚠️ Mandatory brackets

The name `?Server` contains `?` which is not a valid VBScript identifier character. **You must wrap it in square brackets**:

```vb
' CORRECT
Application.GetObject(":[?Server].Security.Users").Count
Application.GetObject(":[?Server].Security.Groups.[Manutencao]")

' WRONG — script parse error
Application.GetObject("?Server.Security.Users")
```

This is the same convention as `Sub [N Nome_Evento]()` for script names with invalid characters — see [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) for the broader pattern.

### Standard properties on every node

Every node under `[?Server]` exposes the standard properties:
- `Count` — number of children
- `Name` — own name
- `Parent` — parent node
- `Item(indexOrName)` — access child by index (1-based) or name

And supports `For Each ... In` iteration.

### `ProductString` (only on root)

```vb
Dim ver : ver = Application.GetObject(":[?Server]").ProductString
' Returns e.g. "E3 5.5.157" (product version + build)
```

---

## `Security.Users` — UsersNode collection

Accessed via `Application.GetObject(":[?Server].Security.Users")`.

### Methods

| Method | Signature | Returns | Description |
|--------|-----------|---------|-------------|
| `CreateUser` | `CreateUser(name, type, isAdmin, fullName, password)` | (none) | Creates a new user |
| `RemoveUser` | `RemoveUser(name)` | (none) | Deletes user |
| `UserExists` | `UserExists(name)` | `Boolean` | Existence check |

### `CreateUser` parameters

| Param | Type | Values | Notes |
|-------|------|--------|-------|
| `name` | String | login (max 32 chars per general Elipse rule) | Required |
| `type` | Integer | `0`=E3, `1`=Windows | `0` for E3-managed users with their own password; `1` for AD/Windows integration |
| `isAdmin` | Boolean | True/False | Grants administrator privileges globally |
| `fullName` | String | display name | Shown in `Viewer.User` and audit logs |
| `password` | String | initial password | For type=0 only (Windows uses OS auth) |

```vb
Dim users : Set users = Application.GetObject(":[?Server].Security.Users")
users.CreateUser "operador1", 0, False, "Operador da Producao", "senha123"
users.CreateUser "manut1",    0, False, "Tecnico de Manutencao", "manut123"
users.CreateUser "admin2",    0, True,  "Administrador Secundario", "adm999"
```

---

## `UserNode` — individual user

Accessed via `Application.GetObject(":[?Server].Security.Users.[name]")`.

### Properties

| Property | Type | Settable | Description |
|----------|------|----------|-------------|
| `Name` | String | read-only | Login (same as the path key) |
| `FullName` | String | yes | Display name |
| `IsAdministrator` | Boolean | yes | Global admin flag |
| `Password` | String | yes (write-only effectively) | Reset password |
| `Type` | Integer | yes | 0=E3, 1=Windows |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `AddToGroup` | `AddToGroup(groupName)` | Adds **this user** to the specified group |
| `RemoveFromGroup` | `RemoveFromGroup(groupName)` | Removes user from group |

```vb
Dim user : Set user = Application.GetObject(":[?Server].Security.Users.[operador1]")
user.FullName        = "Operador 1 - Turno A"
user.IsAdministrator = False
user.Password        = "novaSenhaSegura"
r = user.AddToGroup("Operacao")   ' use o retorno: serve no servidor e no Viewer
r = user.AddToGroup("TurnoA")
```

> 🔴 **Num script do SERVIDOR (E3Run: tag, `OnStartRunning`...), use o retorno de `AddToGroup`/`RemoveFromGroup`:** `r = user.AddToGroup("Operacao")`. Sem usar o retorno (`user.AddToGroup "Operacao"`), a chamada dá **`0x80004003`** e o usuário não entra no grupo, mesmo com permissão; vale para usuário e para grupo (medido no 7.0.702). No **Viewer** as duas formas funcionam. Sob `On Error Resume Next` o erro não aparece: cheque `Err.Number`. A forma com retorno serve nos dois lados.
>
> 🔑 **`Err.Description` com o retorno usado:** a partir do **7.0.700**, `x = users.CreateUser(...)` recusado traz o motivo, igual a `users.CreateUser ...`. **Do 6.5.47 ao 7.0.699** o texto vem **vazio** nessa forma (o `Err.Number` vem certo). Vale para `CreateUser`, `RemoveUser`, `CreateGroup`, `RemoveGroup`, `AddToGroup` e `RemoveFromGroup`. Esses métodos não devolvem valor (`Empty`): decida pelo `Err.Number`.

---

## `Security.Groups` — GroupsNode collection

Accessed via `Application.GetObject(":[?Server].Security.Groups")`.

### Methods

| Method | Signature | Returns | Description |
|--------|-----------|---------|-------------|
| `CreateGroup` | `CreateGroup(name, type)` | (none) | Creates a new group |
| `RemoveGroup` | `RemoveGroup(name)` | (none) | Deletes group |
| `GroupExists` | `GroupExists(name)` | `Boolean` | Existence check |

```vb
Dim groups : Set groups = Application.GetObject(":[?Server].Security.Groups")
If Not groups.GroupExists("Operacao")   Then groups.CreateGroup "Operacao",   0
If Not groups.GroupExists("Manutencao") Then groups.CreateGroup "Manutencao", 0
```

---

## `GroupNode` — individual group

Accessed via `Application.GetObject(":[?Server].Security.Groups.[name]")`.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Type` | Integer | 0=E3, 1=Windows |
| `Name`, `Count`, `Parent`, `Item` | (standard) | inherited |

### Methods — group nesting

| Method | Signature | Description |
|--------|-----------|-------------|
| `AddToGroup` | `AddToGroup(parentGroupName)` | Adds **this group** as a member of another group |
| `RemoveFromGroup` | `RemoveFromGroup(parentGroupName)` | Removes from parent |

> **⚠️ `AddToGroup` on a group is NESTING, not user assignment.** A group A calling `AddToGroup("B")` becomes a child of group B. Group B's permissions apply transitively to all members of A.
>
> Fails if:
> - The target group doesn't exist
> - The target is a Windows group (type 1) — only E3 groups (type 0) can host nested groups
> - The relationship would create a cycle (already a direct/indirect member)

```vb
' Make all "Supervisores" inherit permissions from "Operacao":
r = Application.GetObject(":[?Server].Security.Groups.[Supervisores]").AddToGroup("Operacao")
```

---

## Runtime identity helpers (`Application.*`)

These work in both Studio and Viewer contexts.

### `Application.IsUserMemberOfGroup(groupName, [userName])`

Returns `Boolean`. If `userName` is omitted, checks the **currently logged-in user**.

```vb
If Application.IsUserMemberOfGroup("Manutencao") Then
    ' bloquear acao especifica
    Exit Sub
End If

' Verificar outro usuario:
If Application.IsUserMemberOfGroup("Admins", "operador1") Then
    MsgBox "operador1 tem privilegios elevados!"
End If
```

> 🔴 **`IsUserMemberOfGroup` NÃO considera a flag de administrador.** Ele só olha a filiação (direta ou por grupo
> aninhado/grupo Windows). Um admin fora do grupo `"ADM"` recebe **False**.

### Restringir comandos de Tela a um grupo (padrão recomendado)

Não existe `Application.IsAdministrator` (nem no Viewer). Padrão **recomendado** (é desenho de projeto, não
comportamento do produto):

1. **No clique, decidir NA HORA** com `Application.IsUserMemberOfGroup("ADM")`, envolvendo o corpo original em
   `If … Then … Else … End If` (ver "Restringir um script JÁ existente" na `creating-scripts-by-scripts`).
2. **Só para aparência**, um tag do Viewer (ex.: `Viewer.UsuarioADM`) recalculado no `OnStartRunning`, `OnLogin` e
   `OnLogout` do Viewer, associado ao texto/cor dos comandos (apagado quando False). O tag **não** é o bloqueio;
   o bloqueio é o teste do passo 1.
3. No **E3Alarm**, associar `AllowAckAll`, `AllowAckSelected` e `AllowAckCurrentFilter` a esse tag.

**"O usuário logado é administrador?"** Para checar o usuário logado:
`Application.GetObject(":[?Server].Security.Users.[" & Application.User & "]").IsAdministrator` (também funcionam
`GetObject(":[?Server].Security.Users.login")` e `Users.Item("login")`). Com `User` vazio (anônimo), trate como
"não é admin". Não ponha a propriedade no caminho do `GetObject` (`...Users.[login].IsAdministrator` dá `0x80004005`,
caminho inválido). Alterar `IsAdministrator` ou chamar `CreateUser` exige administrador: usuário comum recebe
**`0x8004F605`** ("Essa operação não é permitida com o usuário 'comum'"). O grupo `ADM` continua útil para separar quem
pode o quê sem dar admin global.

> ⚠️ **Bloqueio feito na Tela vale só para AQUELE Viewer.** Outros clientes (Elipse Mobile, E3 WebViewer, scripts
> de outros processos) não passam pelo seu `If`. Para reconhecimento de alarmes em qualquer cliente, use a
> **permissão "Reconhecer alarmes" do Domínio** (GUI-only, ver "The limitation" abaixo).

### `Application.E3GetActor()`

Returns the **login name** of the user driving the current request, or:
- `"System"` — internal/automatic request (no user-initiated)
- `"Anonymous"` — no user logged in the originating process

```vb
Dim quem : quem = Application.E3GetActor()
If quem = "System" Or quem = "Anonymous" Then
    Application.Trace "Operacao automatica - sem auditoria de usuario"
Else
    Application.Trace "Acao iniciada por " & quem
End If
```

---

## 🔐 Login / Logout (runtime — Viewer)

> 🔴 **É `Logi`n** / `Logi`n`User` (com 'i') e `Logout` — NÃO existem `Logon`/`LogonUser`/`Logoff`/`SignIn`/`SignOut` (alucinações comuns; chamá-los falha). Tabela completa em "❌ APIs INVENTADAS" abaixo.

### `Application.Login([Mode], [PosX], [PosY], [WindowShowLastCredentials])`

**✅ Esta é a API correta** (confirmada empiricamente). Abre a caixa de diálogo padrão de login do Viewer.

| Parâmetro | Tipo | Default | Significado |
|-----------|------|---------|-------------|
| `Mode` (→ `ShowMessage`) | Boolean | omitido | Se `True`, mostra mensagem de confirmação/falha; omitido/`False` = silencioso. **Renomeado `Mode`→`ShowMessage` a partir do 7.0.547** (reflete a função real; é posicional, não quebra chamadas; idem no `Logout`). |
| `PosX` | Integer (pixels) | centralizado | Posição X do diálogo em relação à margem esquerda da janela |
| `PosY` | Integer (pixels) | centralizado | Posição Y do diálogo em relação à margem superior |
| `WindowShowLastCredentials` | Boolean | True | Se True ao escolher autenticação Windows, preenche user/senha com o usuário Windows atual |

**Casos típicos:**

```vb
' Botão "Login" abre diálogo padrão com mensagem de confirmação:
Sub BtnLogin_Click()
    Application.Login(True)
End Sub

' Login silencioso (sem mensagem):
Sub BtnLogin_Click()
    Application.Login
End Sub

' Login com posição custom (canto superior esquerdo):
Application.Login True, 100, 100
```

### 🎨 Padrão canônico — botão "Login" + display dinâmico do usuário no Header (validado 2026-06-08)

Combinação canônica para dashboards SCADA: botão de Login no Header + DrawString que mostra o usuário logado em tempo real.

**1. DrawString DispUsuario com link a `:Viewer1.User`:**

```vb
' No Setup_Studio.vbs (FASE Tela Header):
Set disp = tela.AddObject("DrawString", True, "DispUsuario")
disp.Value     = "Anonymous"       ' fallback antes do link ativar
disp.TextColor = 16776960          ' amarelo (visível em header escuro)
disp.Font.Name = "Arial" : disp.Font.Size = 11 : disp.Font.Bold = True
' ... posicionamento + BackColor matching Tela ...

' Link runtime — atualiza automaticamente quando Login/Logout fazem mudança:
disp.Links.CreateLink "Value", ":Viewer1.User", 0
```

**2. CommandButton "Login":**

```vb
Set btn = tela.AddObject("CommandButton", True, "BtnLogin")
btn.Caption   = "Login"
btn.BackColor = 32768           ' verde escuro
btn.ForeColor = 16777215         ' branco
' ... posicionamento ...

' Click event — abre o diálogo de Login do Elipse:
btn.ObjectEvents.Item("Click").AddScript "Application.Login"
```

**Comportamento em runtime:**
- **Antes do Login:** `:Viewer1.User` retorna `"Anonymous"` (ou string vazia em alguns builds) → DispUsuario mostra isso
- **Clique no BtnLogin** → diálogo Elipse abre
- **Após Login bem-sucedido:** `:Viewer1.User` é atualizado com o nome → DispUsuario reflete imediatamente (link reativo)
- **Logout:** volta para `"Anonymous"`

**⚠️ Gotcha:** se você setar `disp.Value = "(nao logado)"` como fallback e depois criar o link, **o link sobrescreve com o valor atual de `:Viewer1.User`** — que pode ser string vazia em projetos novos sem auth configurada. Solução: use `"Anonymous"` como Value default (o que o Elipse retorna mesmo), ou link a uma `InternalTag` intermediária atualizada por `OnLogin/OnLogout` do Viewer.

> 🔗 **Skills relacionadas:** [`elipse-screen-objects`](../elipse-screen-objects/SKILL.md) para DrawString.Value/TextColor; [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md) para FrameSet com Header; [`elipse-project-installer`](../elipse-project-installer/SKILL.md) Path A/C para o Setup_Studio.

---

### Login com credenciais — peça as credenciais ao usuário (passo manual), nunca hardcoded

🔑 **Regra de ouro (UX/segurança):** logar com usuário+senha é normal, **mas as credenciais devem vir de um PROMPT ao usuário (passo manual)** — nunca senha fixa no script. Há dois caminhos:

1. **Diálogo nativo (recomendado — JÁ pede as credenciais):** `Application.Login(True)` abre o diálogo de login do E3, o **usuário digita** user+senha. É o jeito certo de "pedir as credenciais".
   ```vb
   Application.Login True            ' abre diálogo; usuário digita as credenciais (passo manual)
   ```
2. **Direto com credenciais já obtidas:** `Application.LoginUser(user, password, [OpStatus], [WarnDaysToExpire])` → `Boolean`. Use **só** quando as credenciais vierem de um prompt (ex.: um Setpoint/TextBox onde o usuário digitou) — **não** com strings fixas.
   ```vb
   ' user/pwd vindos de campos preenchidos PELO USUÁRIO (não hardcoded):
   Dim ok : ok = Application.LoginUser(txtUser.Value, txtSenha.Value)
   ```

> **🔴 NÃO existe sobrecarga `Application.Login(user, password)`** ( `IViewer`): `Login` só tem a forma de diálogo `Login([Mode],[PosX],[PosY],[WindowShowLastCredentials])`; o método que recebe credenciais diretas é **`LoginUser`**. Para "pedir as credenciais ao usuário", o caminho natural é `Login(True)` (diálogo) — que já é o passo manual.

### `Application.Logout()` — deslogar

```vb
Sub BtnSair_Click()
    Application.Logout
End Sub
```

Faz logout do usuário atualmente logado, mantendo o Viewer aberto. O usuário volta a ser `Anonymous`.

---

## ✅ Métodos de login/sessão REAIS — confirmados via typelib

`IViewer` herda `IApplicationBase`; no runtime `Application` aponta para o Viewer, então **`Application.X` e `Viewer.X` funcionam para os mesmos métodos.** Confirmados na fonte:

| Método (real) | Assinatura |
|---------------|-----------|
| `Login` | `Login([Mode], [PosX], [PosY], [WinShowLastCredentials])` — abre diálogo |
| `LoginUser` | `LoginUser(Username, UserPassword, [OpStatus], [WarnDaysToExpire])` — login direto **(EXISTE!)** |
| `LoginWindowsUser` | `LoginWindowsUser([UserName], [UserPassword], [OpStatus])` |
| `Logout` | `Logout([Mode])` |
| `PasswordConfirm` | `PasswordConfirm([Mode], [PosX], [PosY])` |
| `ChangePassword` / `ChangeUserPassword` | diálogo / direto |
| `UserAdministration` | abre diálogo de administração de usuários |
| `IsUserMemberOfGroup` | `IsUserMemberOfGroup(GroupName, [UserName])` |
| `GetFullUserName` | nome completo do usuário logado |

### 🆕 Login/Logout por script TAMBÉM no Studio (design-time)

Até então `Login`/`LoginUser`/`Logout` eram do **Viewer** (runtime, `IViewer`). Hoje o **Application do Studio** (design-time, `IE3StudioApplication`) também os tem — **impl. ≥7.0.546; comportamento `/SILENT` FINAL a partir do 7.0.555**. 🔬 **Validado empírico no Studio 7.0.556 (2026-07-06)** contra domínio com usuários. 🔴 **SÓ estes 3** existem no Studio App — `LoginWindowsUser`/`ChangePassword`/`PasswordConfirm` (que o Viewer tem) **NÃO** foram expostos no Studio (chamá-los → **erro 438**). Cenário-alvo: **automação `/runscript`** (o script autentica antes de operar; a permissão vale para o resto do script).

🆕 **`Application.User` (propriedade SOMENTE-LEITURA, a partir do 7.0.562): retorna o login do usuário atualmente logado no Studio App** (`""` se nenhum), espelhando `Viewer.User`. Fecha o ciclo login-por-script (autenticar **+ saber QUEM logou**): após `LoginUser("a","a")` → `Application.User = "a"`; após `Logout` → `""`. 🔴 **Um `LoginUser` que FALHA com alguém já logado ZERA `Application.User`** (o servidor desloga o anterior antes de tentar → sessão anônima). `IsUserMemberOfGroup` ficou FORA do escopo desta mudança. É a via scriptável de "quem logou" no contexto do Studio App (distinto de `[?Server].Security`, runtime-only). 🟢 **VALIDADO por teste no 7.0.568** (a propriedade existe; sem login retorna `''`).

- **`LoginUser(Username, UserPassword, [OpStatus], [WarnDaysToExpire])` → Boolean** — login com credenciais, **sem diálogo**. `Err` do script é **SEMPRE 0** (rejeição não levanta erro — o resultado está no Boolean + `OpStatus`). 🔴 **Username CASE-INSENSITIVE; senha CASE-SENSITIVE e SEM trim.** `OpStatus`: `0` ok · `2` credencial inválida · **`4` força-troca** (retorna **False** e **desloga** — o script não pode apresentar a troca) · `16` bloqueada · `32` desabilitada · `1` sem contexto (sem domínio / usuário vazio). *(0/1/2/4/16/32 validados; enum abaixo.)*
- **`Login()` → Boolean** — login **interativo**: abre a janela 'Acesso Restrito' p/ o usuário digitar. 🔴 **Em `/SILENT` a janela ABRE MESMO ASSIM e o headless fica esperando** (validado 7.0.556 — é UI pedida pelo script). *(Do 7.0.546 ao 7.0.554 era suprimida em `/SILENT` e devolvia False; a partir do 7.0.555 abre.)* ⟹ **NUNCA acione `Login()` em automação headless** — use `LoginUser`.
- **`Logout([ShowMessage=False])` → Boolean** — logout do usuário atual. **Idempotente** (`True` mesmo sem sessão). 🔴 **`Logout(True)` MOSTRA a msg de sucesso MESMO em `/SILENT`** (não suprimida — UI pedida) → **o headless fica esperando o OK**. Headless SEMPRE **`Logout(False)`**. *(Param na typelib = `ShowMessage`; antigo `Mode` renomeado.)*

> 🔴 **Como saber QUEM está logado no Studio design-time:** a partir do **7.0.562** use **`Application.User`** (acima). Até o 7.0.561 **não havia getter por script**. Os caminhos abaixo seguem sem funcionar — `E3GetActor()`/`GetActor()` → erro 13 (não existem no design-time) e `:[?Server]…` (incl. `.Clients.Studios.[host].User`) é **runtime-only** (Empty / `0x80004005`). **Via UI SIM:** menu **Arquivo → `Logout de '<user>'`** (logado) vs **`Logout`** acinzentado + `Login...` (deslogado). Automatizável: `/runscript` **SEM `/SILENT`** (`OpenDomain`+`LoginUser`, sem `CloseDomain`/`Exit`) **deixa o Studio ABERTO** → screenshot do menu Arquivo (validado 7.0.556).

> ⚠️ **Teste de login só vale com a verificação de permissões do Domínio ativa** (E3Admin → Opções do Domínio). Com a opção "Desabilitar verificação de permissões" ligada, o retorno de `LoginUser`/`Login` não serve para validar credenciais; essa opção não é para produção. 🔴 **Até o 7.0.632, não faça login com a opção ligada**; a partir do 7.0.633 o login funciona com ela.

> ⚠️ **`LoginUser` que FALHA desloga quem estava logado** (by-design): o servidor desloga o anterior antes de autenticar; na falha a sessão fica **anônima** (não assuma que "o anterior continuou"). `WarnDaysToExpire`: `-1` = sem aviso / login falhou / senha nova longe de expirar; `>0` = dias até expirar (só quando DENTRO da janela de aviso — validado: senha NOVA com expiração dá Warn=-1).

### `OpStatus` — código de status do login (enum `EOpStatus`)

`OpStatus` e `WarnDaysToExpire` são parâmetros de **saída** (passe um `Variant` byref). Após `LoginUser`/`LoginWindowsUser`/`ChangeUserPassword`, `OpStatus` recebe um código (inteiro) do enum **`EOpStatus`**: **`0` = sucesso**. Os valores são potências de 2 (estilo flag). `WarnDaysToExpire` = dias restantes até a senha expirar (aviso). *(Confirmado via interface do produto; enum compartilhado pelos 3 métodos.)*

**Valores de LOGIN** (retornados por `LoginUser`/`LoginWindowsUser`):

| Hex / Dec | Constante | Significado |
|-----------|-----------|-------------|
| `0x000000` / 0 | `osOperationSucceeded` | Sucesso |
| `0x000001` / 1 | `osUnspecifiedError` | Erro não especificado |
| `0x000002` / 2 | `osAccessDenied` | Usuário/senha inválidos (acesso negado) |
| `0x000004` / 4 | `osForceChangePassword` | Login OK, mas **precisa trocar a senha** |
| `0x000008` / 8 | `osPasswordExpired` | Senha expirada |
| `0x000010` / 16 | `osUserAccountBlocked` | Conta bloqueada (ex.: excesso de tentativas / `LoginRetries`) |
| `0x000020` / 32 | `osUserAccountDisabled` | Conta desabilitada |
| `0x000040` / 64 | `osServerUnavailable` | Servidor indisponível |
| `0x000080` / 128 | `osUnsupportedAuth` | Autenticação não suportada |

> 🔬 **Validados empíricos no Studio design-time 7.0.556 (2026-07-06):** `0` (sucesso) · `1` (sem contexto: sem domínio aberto / usuário vazio) · `2` (credencial inválida — senha errada/vazia OU usuário inexistente) · `4` (força-troca) · `16` (conta bloqueada) · `32` (conta desabilitada). `8` (expirada) foi medido no 7.0.707 em `ChangeUserPassword`, com senha expirada e troca não permitida. `64` (servidor) e `128` permanecem **inferidos** (não testados — ambientais).

**Valores de VALIDAÇÃO DE SENHA** (de `0x001000` em diante — retornados por `ChangePassword`/`ChangeUserPassword`, **não** pelo login): `osPasswordEmpty`=0x1000, `osPasswordAccessDenied`=0x2000, `osPasswordNotAlphaNumeric`=0x4000, `osPasswordNotMixedCase`=0x8000, `osPasswordTooSmall`=0x10000, `osPasswordLessNumbers`=0x20000, `osPasswordLessLetters`=0x40000, `osPasswordLessSpecials`=0x80000, `osPasswordSameAsUserName`=0x100000, `osPasswordReuseForbidden`=0x200000, `osPasswordMinimumAge`=0x400000.

> **Trocar a senha por script (`ChangeUserPassword`):** para **outro** usuário, quem está logado precisa da permissão de
> editar usuários; com ela, altera qualquer usuário.

> **Troca de senha conta como tentativa de login.** Vale para `ChangeUserPassword`, para a janela `ChangePassword` e para
> a troca obrigatória ou por senha expirada no login, no Viewer e no Studio.
> - Senha antiga errada devolve `OpStatus` 2 e soma no **mesmo contador** do login. No limite configurado no Domínio a
>   conta é bloqueada, e a senha certa passa a devolver 16. Uma troca certa zera a contagem.
> - Senha **nova** recusada pela política (ex.: 0x10000, curta) não conta como tentativa.
> - `ChangeUserPassword` também devolve 8 (senha expirada sem troca permitida), 32 (conta desabilitada) e 8192 (usuário
>   sem permissão de trocar a senha). Usuário inexistente ou do Windows devolve 2.
> - Não repita a troca em laço: teste o `OpStatus` e pare, ou a conta acaba bloqueada.

> **`ChangeUserPassword` com `OpStatus` 1 ou erro `80030109` de vez em quando, até o 7.0.705:** a troca coincidiu com a
> gravação dos usuários no Domínio; repita a operação. Desde o **7.0.706** o E3 Server repete a leitura sozinho.

> **Viewer ou Studio 7.0 com o E3 Server numa versão anterior:** para a troca obrigatória de senha e o
> `ChangeUserPassword`, use o cliente **7.0.711 ou mais novo**. Não precisa atualizar o servidor.

> **Script que cria, renomeia ou altera usuários em laço, com outras sessões entrando e saindo:** use o E3 Server
> **7.0.708 ou mais novo**.

```vb
' credenciais vindas de campos preenchidos PELO USUÁRIO (nunca hardcoded):
Dim ok, op, warn
ok = Application.LoginUser(txtUser.Value, txtSenha.Value, op, warn)
If ok Then
    If op = 4 Then MsgBox "Logado — troque a senha (obrigatório)."        ' osForceChangePassword
    If warn <> "" And warn <= 5 Then MsgBox "Sua senha expira em " & warn & " dia(s)."
Else
    Select Case op
        Case 2:  MsgBox "Usuário ou senha inválidos."      ' osAccessDenied
        Case 8:  MsgBox "Senha expirada."                  ' osPasswordExpired
        Case 16: MsgBox "Conta bloqueada."                 ' osUserAccountBlocked
        Case 32: MsgBox "Conta desabilitada."              ' osUserAccountDisabled
        Case 64: MsgBox "Servidor indisponível."           ' osServerUnavailable
        Case Else: MsgBox "Falha no login (status " & op & ")."
    End Select
End If
```

### Propriedade `LoginRetries` (get/set, LONG)

`Application.LoginRetries` / `Viewer.LoginRetries` (get/set, `LONG`, confirmado via typelib) — número de tentativas de login permitidas antes do bloqueio (lockout).

```vb
Application.LoginRetries = 3      ' bloqueia após 3 tentativas falhas
```

### Eventos `OnLogin` / `OnLogout` (Viewer)

O Viewer dispara **`OnLogin`** e **`OnLogout`** (confirmado via typelib) — úteis para reagir à mudança de estado de login, ex.: atualizar uma `InternalTag` com o usuário atual, ou (re)avaliar permissões de uma Tela.

```vb
Sub Viewer1_OnLogin()
    Application.GetObject("Dados.UsuarioLogado").Value = Application.GetFullUserName()
End Sub

Sub Viewer1_OnLogout()
    Application.GetObject("Dados.UsuarioLogado").Value = "Anonymous"
End Sub
```

> 💡 Estes eventos são a forma robusta de manter um display de usuário ou uma `InternalTag` sincronizados — alternativa ao link reativo `:Viewer1.User` mencionado na seção do padrão "botão Login + display".

## ❌ APIs INVENTADAS — NÃO use (alucinações comuns de IA)

| ❌ NÃO EXISTE | ✅ Use no lugar |
|---------------|-----------------|
| `Application.Logon` | `Application.Login(True)` |
| `Application.LogonUser(...)` (com **o**) | `Application.LoginUser(user, password)` (com **i**) |
| `Application.Logoff()` / `LogOff()` | `Application.Logout()` |
| `Application.SignIn(...)` / `SignOut()` | `Application.Login(...)` / `Logout()` |
| `Viewer.Logon(...)` | `Viewer.Login(...)` (Login existe; Logon não) |
| `[?Server].Security.Login(...)` | Security não tem Login — use `Application.Login` |

> ⚠️ **Correção (via typelib 2026-05-27):** versões anteriores listavam `Viewer.Login` e `Application.LoginUser` como inventados — **ERRADO, ambos EXISTEM.** O que não existe é **`Logon`** (com 'o'), `Logoff`, `SignIn/Out`. Regra: é `Logi**n**` e `Logi**nUser**` (com 'i'); contraparte é `Logout`.

---

## Idempotent setup pattern (recommended for installers)

Standard recipe for creating users/groups in a `Setup_Studio.vbs` or similar:

```vb
' ============================================================================
' FASE — Usuarios e Grupos via [?Server].Security
' ============================================================================
Dim users  : Set users  = Application.GetObject(":[?Server].Security.Users")
Dim groups : Set groups = Application.GetObject(":[?Server].Security.Groups")

' --- Grupos ---
Dim gruposDef
gruposDef = Array("Operacao", "Manutencao", "Supervisao")
Dim g
For Each g In gruposDef
    If Not groups.GroupExists(g) Then
        groups.CreateGroup g, 0
        Application.Trace "Grupo " & g & " criado"
    End If
Next

' --- Usuarios (login, type, isAdmin, fullName, password, grupos) ---
Dim usuariosDef
usuariosDef = Array( _
    Array("operador1", 0, False, "Operador da Producao",   "senha123", "Operacao"), _
    Array("manut1",    0, False, "Tecnico de Manutencao",  "manut123", "Manutencao"), _
    Array("supervisor",0, False, "Supervisor de Turno",    "sup123",   "Supervisao") _
)
Dim u, r
For Each u In usuariosDef
    If users.UserExists(u(0)) Then users.RemoveUser u(0)   ' idempotente
    users.CreateUser u(0), u(1), u(2), u(3), u(4)
    r = Application.GetObject(":[?Server].Security.Users.[" & u(0) & "]").AddToGroup(u(5))   ' "r =" e obrigatorio em script do servidor
    Application.Trace "Usuario " & u(0) & " criado e adicionado a " & u(5)
Next
```

> **Decisão de design:** o `RemoveUser` antes de `CreateUser` recria do zero sempre que o instalador roda — útil quando você quer **resetar senha** ou garantir estado limpo. Se quiser preservar usuários existentes (caso de re-rodar em produção), use `If Not users.UserExists(u(0)) Then ... End If`.

---

## ⚠️ The limitation — granular permissions are NOT scriptable

The Studio's **Usuarios e Grupos** dialog has a "Permissões" tab with checkboxes by category:

| Category | Examples of permissions |
|----------|-------------------------|
| **Domínio** | Executar Domínio, Parar Domínio, Editar Domínio, Configurar usuários/grupos, Acesso remoto ao Domínio, Acesso remoto de escrita, Escrever pelo Studio em propriedades em tempo de execução |
| **Viewer** | (Viewer-level permissions) |
| **Telas** | Per-screen or global screen permissions |
| **Alarmes** | Reconhecer alarmes, Excluir alarmes desvinculados, Arquivar/Desarquivar alarmes, Remover de serviço |

Each permission has **3 visual states** in the Studio UI — **tri-state com toggle via DUPLO-CLIQUE** na linha (validado empiricamente 2026-06-09 com 3 screenshots do diálogo Usuários e Grupos):

| Ícone | Estado | Tooltip exato (rodapé do diálogo) | Significado |
|-------|--------|------------------------------------|-------------|
| 🟢 **Verde** (cheio, "ALLOW") | **Permitido explícito** | "Este comando É permitido para este grupo, **independente** dos grupos aos quais ele pertence" | Override de permissão — permite mesmo se grupo pai bloqueia |
| ⚪ **Cinza / vazio** (default, "INHERIT") | **Herdado** | "Este comando É permitido para este grupo, **de acordo com** os grupos aos quais ele pertence" | Sem override neste nível — segue herança dos grupos pais |
| 🔴 **Vermelho** (cheio, "DENY") | **NÃO permitido explícito** | "Este comando **NÃO é permitido** para este grupo, **independente** dos grupos aos quais ele pertence" | Override de negação — bloqueia mesmo se grupo pai permite |

**Mudança de estado:** **duplo-clique** numa linha cicla entre os 3 estados (cinza → verde → vermelho → cinza...). Não é checkbox de marcar/desmarcar — é toggle tri-state.

> **Padrão típico:** grupos têm permissões amplas (granted), e usuários específicos podem receber *restrições individuais* (vermelho) para compliance, mantendo membership nos grupos. Ex: `manut1` no grupo `Manutencao` que permite tudo, mas com 🔴 individual em "Reconhecer alarmes" → bloqueia só essa ação.

> ⚠️ **Cuidado de UX em docs/tutoriais:** evitar dizer "desmarcar a permissão" ou "marcar a opção" — confunde, pois sugere checkbox binário. Use sempre "**duplo-clique até a bolinha VERMELHA**" (para DENY) ou "**duplo-clique até a bolinha VERDE**" (para ALLOW explícito).

### What the API exposes

| Permission control | Scriptable? |
|--------------------|-------------|
| `IsAdministrator = True/False` (global admin) | ✅ Yes — sole "all permissions" toggle |
| Group membership (transitive grant via group) | ✅ Yes via `AddToGroup` |
| **Per-permission override on a user** (e.g., "deny AckAlarms for operador1") | ❌ **NOT scriptable** — manual in Studio |
| **Per-permission default on a group** (e.g., "grant Edit Screen X to Supervisao") | ❌ **NOT scriptable** — manual in Studio |

### Why this matters for installers

Most security setup CAN be automated:
- Creating dozens of users with names/passwords/group memberships
- Promoting users to admin
- Building group hierarchies

**One step remains manual:** opening the Studio's Usuarios e Grupos dialog and clicking checkboxes for per-permission overrides (e.g., "block the Manutencao group from acknowledging alarms").

> **Pragmatic recommendation:** automate 90% via this skill, and document the per-permission step as a 30-second manual click in your installer's `docs/usuarios_grupos.md`.

---

## Common scenarios

### Bulk import 100 users from a CSV/Excel

```vb
Dim users : Set users = Application.GetObject(":[?Server].Security.Users")

' Suppose you read a CSV into a Variant array `linhas` where each is:
'   Array(login, fullName, password, groupName)

Dim linha, r
For Each linha In linhas
    If Not users.UserExists(linha(0)) Then
        users.CreateUser linha(0), 0, False, linha(1), linha(2)
        r = Application.GetObject(":[?Server].Security.Users.[" & linha(0) & "]").AddToGroup(linha(3))   ' "r =" e obrigatorio em script do servidor
    End If
Next
```

### Reset passwords for all users in a group

```vb
Dim users : Set users = Application.GetObject(":[?Server].Security.Users")
Dim u
For Each u In users
    If Application.IsUserMemberOfGroup("Operacao", u.Name) Then
        u.Password = "ChangeOnFirstLogin123!"
    End If
Next
```

### Guard a sensitive button click

```vb
' Cole no evento Click de BtnApagarTudo:

If Application.E3GetActor() = "Anonymous" Then
    MsgBox "Faca login primeiro.", vbExclamation
    Exit Sub
End If

If Not Application.IsUserMemberOfGroup("Admins") Then
    MsgBox "Apenas administradores podem executar esta operacao.", vbCritical
    Exit Sub
End If

' ... proceed with sensitive action ...
```

### Migrate users between domains (export)

```vb
' Generate a CSV with all users for backup or migration:
Dim users : Set users = Application.GetObject(":[?Server].Security.Users")
Dim linhas : linhas = "login;fullname;isadmin;type" & vbCrLf
Dim u
For Each u In users
    linhas = linhas & u.Name & ";" & u.FullName & ";" & u.IsAdministrator & ";" & u.Type & vbCrLf
Next

' Write to file (see creating-scripts-by-scripts skill: FileSystemObject pattern)
Dim fso, f
Set fso = CreateObject("Scripting.FileSystemObject")
Set f = fso.CreateTextFile("C:\backup_usuarios.csv", True)
f.Write linhas : f.Close
```

---

## Type 0 (E3) vs Type 1 (Windows) — when to use which?

| Type | When to use | Tradeoffs |
|------|-------------|-----------|
| `0` (E3) | Standalone projects, demos, training, customers without AD | Password managed in Elipse; needs initial setup and reset workflow |
| `1` (Windows) | Industrial sites with AD, multi-site enterprises, SSO required | Integrated with corporate AD; no separate password management; permissions still managed in Studio |

> **Mixing is OK:** you can have both E3 users (developers, contractors) and Windows users (plant operators using their domain account) in the same Elipse Domain.

---

## Validation checklist before going to production

Before deploying an installer that creates security:

1. **Confirm Type=1 (Windows) users exist in AD** before referencing them — `CreateUser` may fail or create orphans otherwise.
2. **Set initial passwords as temporary** (e.g., `"ChangeOnFirstLogin123!"`) and document that users must change on first login.
3. **Manually configure per-permission overrides** in the Studio after the script runs.
4. **Verify with `IsUserMemberOfGroup`** in a smoke test that membership took effect.
5. **Audit `E3GetActor()` in critical scripts** so logs trace who did what.

---

## Cross-references

- For full project bootstrap (data + security in one shot): see [`elipse-project-installer`](../elipse-project-installer/SKILL.md), FASE 9.
- For script naming conventions and event auto-wrap: see [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md).
- For the Viewer's `User` property (link source for "logged user" displays): see [`elipse-frame-viewer-setup`](../elipse-frame-viewer-setup/SKILL.md).
