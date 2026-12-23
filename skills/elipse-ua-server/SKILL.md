---
name: elipse-ua-server
description: >
  Elipse E3/Power Servidor OPC UA (E3UaServer) — EXPÕE tags a clientes UA
  externos (≠ UaDriver). **E3 64-bits APENAS.** Só tempo real — SEM
  alarme/histórico/PubSub. **Métodos só nos Command Units Power/Water
  (Operate/Select/Cancel/Abort; Setpoint: OperateValue), opção
  ExposeCommandOperations (7.0.690+); objeto ReadOnly = BadNotExecutable.**
  **Configura SÓ na GUI E3Admin → Domínio → Opções → aba Servidor OPC UA; sem
  API VBScript.** Porta 48010. **Licença por nº de tags (UaServerTagLimit):
  zero=não sobe, excedeu=tags somem silenciosas.** DEFAULT eeExposeAsReadOnly;
  via ExposeToOpc (EcoFile) + ExposableToOpc (XProperty). NÃO expõe
  AlarmServer/DBServer/Viewer/config. Power/Water. **Hot-Standby: só no Running;
  failover é do cliente.** **"Aceitar certificados auto" só no levantamento.**
  Triggers: "Servidor OPC UA", "E3UaServer", "expor tag OPC UA", "ExposeToOpc",
  "ExposableToOpc", "certificado UA E3", "UaServerTagLimit", "Hot-Standby
  redundância", "método OPC UA", "comandar via OPC UA", "BadNotExecutable".
---

# Elipse E3 / Power — Servidor OPC UA (E3UaServer)

O **E3 UA Server** é o componente que **expõe** dados da aplicação Elipse via OPC UA para clientes externos (PI System, DCS de terceiros, MES, ferramentas de BI, etc.). É o **lado servidor** — para consumir dados de servidores externos use `UaDriver` (cobertura em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)).

> **Companion skills:**
> - [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md) — **lado OPOSTO**: o E3 como CLIENTE OPC UA (`UaDriver`) consumindo tags de servidor externo. Workflow browse→importar→linkar. Cross-link bidirecional.
> - [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) — fundação IODriver + seção genérica do UaDriver
> - [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) — `ExposableToOpc` em XProperties
> - [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md) — License counter `UaServerTagLimit`
> - [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) — autenticação User+Password no UA

---

## ⚠️ Pré-requisitos e limitações

- **Apenas E3 64 bits** — não funciona em x86
- **Licença na HardKey** — número de tags expostas é o item licenciado
- **v6.6 build 251+** — release inicial
- **Sem suporte para:**
  - Alarmes/Eventos OPC UA
  - Históricos OPC UA (HistoricalAccess)
  - Métodos OPC UA — **exceto** os comandos do Power/Water a partir da 7.0.690 (ver a seção *Comandos Power/Water como métodos OPC UA*)
  - PubSub
- **Não expõe** os seguintes EcoFiles: `AlarmServer`, `AlarmConfig`, `DBServer`, objetos do Viewer, objetos de configuração de Power/Water

---

## Arquitetura

```
E3Run.exe (servidor do domínio)
   │  DCOM
   ▼
E3UaServer.exe (processo separado, lançado pelo E3Run)
   ├── E3UaServerPS.dll  (proxy/stub DCOM)
   └── UaStack_e3.dll    (SDK Unified Automation v1.8.6+)
```

- Servidor UA é processo **separado** do E3Run
- Comunicação interna via DCOM
- Monitorado ativamente — reiniciado em caso de falha
- Só roda em domínio **Running** (NÃO sobe em Standby — em hot-standby a redundância é responsabilidade do cliente UA, ver `elipse-io-drivers`)

---

## ⚙️ Como habilitar e configurar (Studio / E3Admin)

**Localização:** `E3Admin → [Domínio] → Opções... → aba Servidor OPC UA`

### Opções principais (manual oficial v6.7+ confirmado)

| Opção | Valor | Descrição |
|-------|-------|-----------|
| **Habilitar servidor OPC UA** | bool | Liga/desliga o servidor |
| **Opção padrão para exposição de objetos** | `eeExpose` / **`eeExposeAsReadOnly`** (padrão) / `eeDontExpose` | Comportamento default herdado pelos EcoFiles com `ExposeToOpc=UseParentConfig` |
| **Porta utilizada no ponto de conexão** | int | **48010** por padrão |
| **URL para conexão de clientes OPC UA** | string (R/O) | Mostra a URL completa que clientes externos devem usar |
| **Segurança dos Pontos de Conexão** | tabela (ver abaixo) | Habilita políticas + escolhe modos |
| **Autenticação** | `Anônima` / `Usuário/senha` | Anonymous = sem login; UserPwd = exige credenciais (v6.7 b228+) |
| **Expor operações dos comandos (Power/Water)** | bool, **desligada** | 7.0.690+. Chave `UAServer.ExposeCommandOperations` no Domínio. Publica `Operate`/`Select`/`Cancel`/`Abort` (e `OperateValue` no Setpoint) como métodos OPC UA nos Command Units — ver a seção *Comandos Power/Water como métodos OPC UA* |
| **Usuário** / **Senha** | string | Quando Autenticação = User/Pwd. **Só o hash da senha é salvo no .dom** — edição força redigitação |
| **Certificados** | listagem | Aceitar/rejeitar certificados de clientes |
| **Abrir Pasta de Certificados** | botão | Abre `CertificateStore\uaserver\` no Explorer |
| **Aceitar automaticamente todos certificados** | bool | v7.0 b499+. **Só aplica no levantamento do servidor — não funciona "a quente"** |

---

## 🔐 Políticas de segurança e modos

Cada **política** pode ser habilitada independentemente, e para cada uma escolhe-se um ou mais **modos de segurança**:

### Políticas (`bEnable*` flags no `UASERVERCONFIGURATION`)

| Política | Status | Habilitada por padrão? |
|----------|--------|------------------------|
| **None** | Sem segurança | ❌ |
| **Basic128Rsa15** | ⚠️ Deprecated (legado) | ❌ |
| **Basic256** | ⚠️ Deprecated (legado) | ❌ |
| **Basic256Sha256** | Recomendado | ✅ |
| **Aes128_Sha256_RsaOaep** | Recomendado | ✅ |
| **Aes256_Sha256_RsaPss** | Recomendado | ✅ |

### Modos por política (`EUaEndpointMessageSecurityModes`)

| Valor | Constante | Significado |
|-------|-----------|-------------|
| `0` | `smSign` | Apenas assina mensagens (**default**) |
| `1` | `smSignAndEncrypt` | Assina + criptografa |
| `2` | `smSignPlusSignAndEncrypt` | Aceita ambos os modos |

> ⚠️ **Política `None`** permite acesso sem certificado/segurança — qualquer cliente conecta. Use só em ambiente confiável/teste.

---

## 👤 Autenticação (`E3UaServerAuthType`)

| Valor | Constante | Comportamento |
|-------|-----------|---------------|
| `0` | `atAnonymous` | Login anônimo, sem credenciais |
| `1` | `atUserPassword` | Exige usuário + senha (configurados no dialog) |

> 🔒 **Mobile E3 não aceita servidores UA com login anônimo**: use `Usuário/senha`.
> 🔑 Usuário autenticado tem **acesso total** ao servidor — não há perfil granular.
> 💾 A senha **não** é salva em texto no `.dom` — só o hash. Edição do campo limpa e exige redigitação.

---

## 📜 Certificados

- Servidor gera o próprio certificado automaticamente no primeiro start
- Arquivo: `<E3>\CertificateStore\uaserver\own\certs\E3UaServer.der`
- **Validade:** **20 anos** desde **v7.0** (era 2 anos em versões anteriores)
- Para forçar regeneração: **delete o `E3UaServer.der`** — próxima execução cria novo
- Certificados de clientes vão para `CertificateStore\uaserver\` em subpastas trust/reject
- Desde v7.0 b499: opção **"Aceitar automaticamente todos os certificados"**
  - ⚠️ **Só vale no levantamento do servidor** — mudança não pega a quente
- 🟢 **Desde v7.0 b542:** o dialog de certificados mostra
  **Serial Number** + **Thumbprint** — é o que permite garantir a **unicidade** de um certificado configurado
  - 🔑 O **thumbprint também vai para o log de conexão em runtime**, no registro de ativação de sessão:
    `UASERVER Session activated! SessionName: '<nome>' SessionID: (<id>) Address: [<addr>] Certificate Thumbprint: [<hash>]`
    → dá para casar a sessão do log com a entrada do dialog / o arquivo em `CertificateStore\uaserver\{trusted,rejected}`
    (confira com `certutil -dump <arquivo>.der`).
- 🟢 **OpenSSL 3.5.9 (LTS) desde v7.0.648 (antes 3.0.19, série fora de suporte).** Uma cópia só
  (`libcrypto-3*`/`libssl-3*` em `Bin` e `Bin32`) serve cliente, servidor e E3Admin. Na atualização, **nada a refazer**:
  as **5 políticas** seguem negociando em Sign e SignAndEncrypt, inclusive as legadas Basic128Rsa15 e Basic256; os
  certificados já confiados continuam valendo; um certificado novo do servidor sai com validade de 20 anos.
  Validado no E3/Power x64 7.0.675, com o cliente E3 e com cliente externo contra o E3UaServer.

---

## 🌳 Exposição de objetos via `ExposeToOpc`

Têm a propriedade `ExposeToOpc` só os objetos cuja classe pode ser exposta: **DataServer, DataFolder, IODriver/IOFolder,
OPCDriver/OpcFolder/OPCGroup, UaDriver/UaFolder/UaSubscription, os contêineres do Power** (subestação, alimentador, linha
de transmissão, grupo de medidas, usinas BESS/fotovoltaica/eólica) **e WaterDistributionNetwork**. Tela, Viewer, Tags e
objetos de tela **não** a têm: por script, ler ou escrever dá `438` (ver `Application.EnumMembers` na
`creating-scripts-by-scripts`, que a lista como oculta). Os valores:

| Valor | Constante | Significado |
|-------|-----------|-------------|
| `0` | `eeUseParentConfig` | Herda do pai — em EcoFile raiz, herda do **Domínio** ("Opção padrão para exposição") |
| `1` | `eeExpose` | Expõe leitura/escrita |
| `2` | `eeExposeAsReadOnly` | Expõe apenas leitura (mesmo se a tag aceitar escrita no E3) |
| `3` | `eeDontExpose` | NÃO expõe esse EcoFile **nem seus filhos** ao servidor UA |

> 🔴 **Corrigido 2026-06-11 (confirmado via dropdown do Studio):** versão anterior dizia `UseParentConfig=-1` / `DontExpose=0` — **ERRADO**. Real: `eeUseParentConfig=0` / `eeDontExpose=3` (prefixo `ee`). Tabela completa de enums OPC UA em [`elipse-driver-opcua`](../elipse-driver-opcua/SKILL.md). ⚠️ Não confundir com o enum `ExposableToOpc` da XProperty (prefixo `e`, sem UseParentConfig) mais abaixo — são enums distintos.

### EcoFiles que NÃO podem ser expostos (regra do servidor):
- `AlarmServer`
- `AlarmConfig`
- `DBServer`
- Objetos do `Viewer`
- Objetos de configuração de `Power` / `Water`

### XProperties em XObjects/XFolders

Cada XProperty da definição tem **`ExposableToOpc`** (`EExposableToOpc`, ver [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)):

| Valor | Constante | Status |
|-------|-----------|--------|
| `0` | `eDontExpose` | ✅ confirmado via screenshot 2026-06-11 (default da XProperty) |
| `1` | `eExpose` | (via typelib `EExposableToOpc`) |
| `2` | `eExposeAsReadOnly` | (via typelib) |

> ⚠️ **Enum DISTINTO do `ExposeToOpc` do EcoFile** (prefixo `ee`, acima): aqui o prefixo é **`e`** (`EExposableToOpc`) e **NÃO existe `UseParentConfig`** — a XProperty começa em `0 = eDontExpose`. A coluna "Exposição ao Servidor OPC UA" no editor de XProperties mostra exatamente `0 - eDontExpose` como default. Confirmado no XMethod `LastActive` (`ExposableToOpc = 0 - eDontExpose`).

> A configuração de XProperty se SOMA à do EcoFile pai — só é exposta se ambos permitirem.

### Quando a árvore UA é atualizada

- Quando o **Domínio é atualizado** (Refresh)
- Quando um **EcoFile é alterado/salvo** individualmente via script

---

## 🪪 Estrutura da árvore no servidor UA

Sob a pasta padrão `Objects` do OPC UA, a hierarquia replica a árvore do E3:

- **Objetos sem `Value`** → nodos da classe **`Object`** (containers)
- **Objetos com `Value`** → nodos da classe **`Variable`** (read/write conforme o E3)
- **Demais propriedades** dos objetos E3 **não** são expostas (só `Value`)

### View padrão "Flat Tree View"

Além da hierarquia, o servidor cria automaticamente uma **View** chamada `Flat Tree View` com lista flat (não hierárquica) de **todas as Tags + XProperties expostas** — facilita ferramentas que preferem lista plana.

### NodeIds — formato

| Campo | Valor |
|-------|-------|
| **IdentifierType** | `String` |
| **Identifier** | `PathName` completo do objeto na árvore E3 (ex: `Dados.Motor1.Velocidade`) |
| **NamespaceIndex** | **sempre `2`** (não muda) |

```
ns=2;s=Dados.Motor1.Velocidade
```

---

## 🕹️ Comandos Power/Water como métodos OPC UA (a partir do 7.0.690)

Serve para um cliente OPC UA externo **comandar** equipamentos modelados no Power/Water (discretos e setpoints),
não só ler medidas. Até o 7.0.689, trate o servidor UA como **sem métodos**.

### Como habilitar

1. **E3Admin → Domínio → Opções → aba Servidor OPC UA → "Expor operações dos comandos (Power/Water)"**
   (chave `UAServer.ExposeCommandOperations`, **desligada** por padrão).
2. Deixe o objeto **exposto com escrita** (`ExposeToOpc = eeExpose` no EcoFile ou no pai). 🔴 **Com o default do
   Domínio (`eeExposeAsReadOnly`) os métodos aparecem, mas com `Executable=false`, e a chamada devolve
   `BadNotExecutable`.** É o primeiro ponto a conferir quando "o método não funciona".
3. **Reinicie o servidor UA** para a árvore mudar (o E3Run relê a opção a cada atualização do Domínio).

### Quais classes e métodos

Só três classes ganham métodos: nenhum outro objeto, ElipseX ou pasta. Os Command Units aparecem como nó
`Object` (não têm `Value`), então funcionam também dentro de pastas.

| Classe | Métodos (BrowseName) | Argumentos |
|---|---|---|
| `PowerCommandUnit` | `Operate`, `Select`, `Cancel`, `Abort` | nenhum |
| `WaterCommandUnit` | `Operate`, `Select`, `Cancel`, `Abort` | nenhum |
| `WaterSetpointCommandUnit` | `OperateValue`, `Select`, `Cancel`, `Abort` | `OperateValue(Value: Double)` — **não tem `Operate`** simples: operar o setpoint é gravar o valor e operar numa chamada só |

- NodeId do método: `ns=2;s=<caminho do objeto>.<Método>`. O `OperateValue` tem a propriedade
  `<...>.OperateValue.InputArguments` (1 argumento `Value`, Double, escalar). **Nenhum método tem OutputArguments.**
- O **operador** registrado no comando (chega ao script como `ActorId`) é o **usuário da sessão UA**. Em sessão
  anônima vira `UA:anonymous (<ApplicationName do cliente>)`, que serve só para identificar a aplicação.
- Ao habilitar comandos, use **Autenticação = Usuário/senha** e exponha **com escrita** (`ExposeToOpc`) só o que deve
  ser comandado: a permissão é por objeto exposto, sem perfil por usuário.

### Resultado da chamada

O resultado é o **imediato** do comando: o servidor **não espera o feedback do equipamento**.

| Situação | StatusCode |
|---|---|
| Comando executado | `Good` |
| Comando disparado e ainda em andamento (aguardando feedback) | `Good_CompletesAsynchronously` (falha ou timeout de feedback posterior **não** volta ao cliente) |
| Falha com retentativa agendada (`MaxRetries` > 0) | `Good_CompletesAsynchronously` (o E3 continua tentando; o resultado final não volta) |
| Terminou na hora, inclusive `Cancel` sem `OnCancel` e `Abort` sem nada em andamento | `Good` |
| Comando recusado (sem script `OnOperate`/`OnSelect`, Select automático sem `OnSelect`, outro comando em andamento, pai desabilitado, objeto desativado, script com `Failed=True`) | `BadInvalidState` |
| Objeto exposto como somente leitura | `BadNotExecutable` |
| Argumento faltando / sobrando | `BadArgumentsMissing` / `BadTooManyArguments` |
| Argumento não conversível para Double | `BadTypeMismatch` |
| Objeto removido | `BadNodeIdUnknown` |
| Prazo vencido antes de executar | `BadTimeout` (o comando **não** é executado) |
| Servidor UA parando | `BadShutdown` (inclusive para chamadas que o E3Run já executou) |

Regras de uso:
- O **HRESULT e o texto do erro** vão no `DiagnosticInfo`: o cliente só recebe se pedir `returnDiagnostics`.
- **Valor fora de `OperateHighLimit`/`OperateLowLimit` não é recusado pelo servidor**: os indicadores de limite
  chegam ao script `OnOperate`, e é o script que decide recusar (com `Fail=True` → `BadInvalidState`).
- No `OperateValue`, um comando **recusado na validação** deixa a propriedade `OperateValue` **inalterada**. Se a
  validação passa e o script falha depois, o valor fica gravado.
- `Good_CompletesAsynchronously` só sai quando, depois da chamada, o Command Unit ainda tem ação em andamento
  (`ActionInProgress` ≠ 0). `Cancel` sem `OnCancel` e `Abort` ocioso terminam na hora e devolvem `Good`.
- Enquanto o comando está em andamento (feedback pendente ou retentativas), as chamadas seguintes, inclusive de
  outra sessão, recebem `BadInvalidState` "Já existe um comando em andamento.". `Abort` interrompe e libera.
- Com **Select automático** (`AutoSelect`) e **sem `OnSelect`**, toda chamada de `Operate` é recusada
  (`BadInvalidState` "O script do comando não foi definido."), sem rodar o `OnOperate`.
- No Water, com atraso antes do Operate (`EventDelay` no setpoint), o comando fica em andamento durante o atraso
  (`ActionInProgress = 4`) e o `OnOperate` roda depois que a chamada já voltou.
- 🔴 Com o **padrão do Domínio** (`eeExposeAsReadOnly`), marcar a opção faz os métodos **aparecerem**, mas o Call
  devolve `BadNotExecutable`. Exponha com escrita (`ExposeToOpc = eeExpose`) a SE/rede/pasta pai: disjuntor, bomba
  e Command Unit **não têm** `ExposeToOpc` e herdam do pai. A troca vale a quente, sem reiniciar o Domínio.
- Chame sempre o `MethodId` do próprio Command Unit: o comando é executado no **`ObjectId`** da chamada, mesmo que o
  `MethodId` seja de outro.
- O **Driver OPC UA do E3** (cliente) **não chama métodos**: um E3 não comanda os Command Units de outro E3 por OPC
  UA (até o 7.0.706). O uso é por clientes de terceiros (UaExpert, outro SCADA/MES, `asyncua`).

### Prazo (TimeoutHint)

- O servidor respeita o `TimeoutHint` do cliente; com **0 usa 30 s**. Do prazo, `min(prazo/2, 2 s)` fica reservado
  para execução e retorno.
- As chamadas são enfileiradas no E3UaServer e enviadas **em lote** ao E3Run, que executa na thread principal. Os
  ciclos internos são de ~1 s: **use `TimeoutHint` ≥ 5 s**, porque abaixo disso a chamada pode vencer sem executar.
- Se o resultado chega ao servidor depois do prazo, o cliente recebe `BadTimeout` **mesmo com o comando executado**:
  confirme pelo feedback do equipamento, não só pelo status.
- Se o servidor UA cai, os clientes recebem erro de conexão e o E3Run descarta as chamadas que ainda não executou;
  uma chamada que já tinha chegado a ele pode ser executada (janela de ~1 s). O watchdog sobe outro E3UaServer em
  ~1–2 s.
- 🔴 `BadTimeout`, `BadShutdown` e erro de conexão **não garantem** que o comando deixou de rodar: confirme pelo
  feedback do equipamento antes de repetir.

### Diagnóstico

- Log **IOData**, módulo **`UaServerCall`**, nos dois processos: `CALL #id` no E3UaServer e `EXEC #id` no E3Run
  (mesmo `#id`), com argumentos, operador, resultado e tempo. Liga/desliga pelo valor `IOData.UaServerCall` em
  `HKLM\SOFTWARE\Elipse Software\E3\Logs`.
- Estatísticas: `Commands` e `CommandsFailed` no E3UaServer; `CallQueued`, `CallHandled`, `CallPending` e
  `CallFailed` no E3Run.

---

## 💳 Licenciamento

> 🔴 **Falhas SILENCIOSAS de licença (confira ANTES de produção):** zero licenças `UaServerTagLimit` → servidor **não sobe** (só log); exceder o limite → tags excedentes **somem do servidor sem erro** ao cliente UA. Monitore `[?Server].License.UaServerTagLimit` (XQuery abaixo). Detalhes nos bullets a seguir.

- Licença na **HardKey** — categoria `UaServerTagLimit` (visível em `[?Server].License`)
- Conta o **nº de tags** expostas
- Uma tag conta **1 licença** independente de quantas referências tenha na árvore UA
- Tag é "contabilizada" quando recebe: **escrita, leitura ou item monitorado** (subscription)
- **Zero licenças** → servidor não sobe (log)
- **Excedeu limite** → tags excedentes não aparecem no servidor (log)

### Monitorar via XQuery

```xquery
<License>
  @foreach
    @if { Me.Name = "UaServerTagLimit" }
      <UaTags Used? Limit? IsUnlimited?>
```
Contexto: `[?Server].License`. Ver [`elipse-xquery`](../elipse-xquery/SKILL.md) e [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md).

---

## 🔄 Hot-Standby e redundância

- O servidor UA **só roda no servidor "Running"** — em standby NÃO sobe
- Em chaveamento (failover), **o cliente UA precisa apontar para o novo servidor**
- A redundância NÃO é fornecida pelo servidor UA do E3 — é responsabilidade do **cliente OPC UA**

### Cliente UA do E3 com redundância (v7.0+)

O `UaDriver` (cliente, em [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md)) recebeu suporte a servidor alternativo:

- **`EndPointURL2`** (R/W) — endereço do servidor alternativo (vazio = sem redundância)
- **`ActiveServer`** (R/O) — qual servidor está em uso
- **`SwitchServers()`** — método para comutar manualmente

Comportamento: tenta servidor alternativo se a conexão ativa cair ou se o status do servidor for diferente de "Running".

---

## 📁 Arquivos e diagnóstico

### Componentes principais
| Arquivo | Propósito |
|---------|-----------|
| `E3UaServer.exe` | Processo do servidor (gerenciado pelo E3Run) |
| `E3UaServerPS.dll` | Proxy/Stub DCOM |
| `UaStack_e3.dll` | SDK Unified Automation (v1.8.6+) |

### Pastas
| Caminho | Conteúdo |
|---------|----------|
| `<E3>\CertificateStore\uaserver\own\certs\` | Certificado do servidor (`E3UaServer.der`) |
| `<E3>\CertificateStore\uaserver\trusted\` | Certificados de clientes confiáveis |
| `<E3>\CertificateStore\uaserver\rejected\` | Certificados rejeitados |

### Logs
- Eventos em arquivos **`.etl`** (Event Trace Log) — decodifique com o `eeLogExport` (Elipse Event Log)
- **Nível de log do SDK** configurável via Tweak (v7.0+)

---

## 🧭 Quando usar

| Cenário | E3 UA Server? |
|---------|--------------|
| Disponibilizar tags para PI System / Pi Data Archive | ✅ Sim — caso de uso original |
| Integração com DCS de terceiros via OPC UA | ✅ Sim |
| BI / Dashboard externo (Grafana, etc.) que consome OPC UA | ✅ Sim |
| Cliente Mobile do E3 | ⚠️ Sim, mas configure autenticação User+Pwd (anônimo não funciona) |
| Expor **alarmes** ou **histórico** via OPC UA | ❌ Não suportado — use AlarmServer + DBServer com cliente DB direto |
| Comandar Command Units do Power/Water via OPC UA | ✅ Sim a partir da 7.0.690 — opção "Expor operações dos comandos" |
| Expor outros métodos chamáveis via OPC UA | ❌ Não suportado |

---

## 🎯 Checklist de habilitação típica

1. **Confirme licença na HardKey** — visualize `[?Server].License.UaServerTagLimit`
2. **E3Admin → Domínio → Opções → aba Servidor OPC UA** → marcar **"Habilitar servidor OPC UA"**
3. Escolha **Política(s) de segurança** (mantenha as 3 modernas habilitadas; desabilite Basic128/256 deprecated)
4. Escolha **Modo de segurança** (`Sign` é padrão; `SignAndEncrypt` é mais seguro)
5. Escolha **Autenticação** — Anonymous para teste; User+Pwd para produção
6. Marque os **EcoFiles** a expor com `ExposeToOpc = Expose` ou `ExposeAsReadOnly`
7. Em XControl/XObject/XFolder, configure `ExposableToOpc` nas XProperties relevantes
   - (7.0.690+) Para comandar o Power/Water via UA: marque **"Expor operações dos comandos (Power/Water)"**, exponha os Command Units **com escrita** e reinicie o servidor UA
8. **Refresh do Domínio** ou salvar o EcoFile alterado → árvore UA atualiza
9. Cliente UA externo: conecte em `opc.tcp://<host>:48010`
10. Aceite o certificado do cliente no dialog (ou habilite "Aceitar automaticamente" se for ambiente controlado)

---

## 🗓️ Histórico de versões / cuidados

| Versão | Tema |
|-----------|------|
| v6.6 build 251 (2023-11) | Implementação inicial |
| v6.7 build 228 (2024-08) | Suporte a user/senha |
| v7.0 build 5 | Certificado passou de 2 → 20 anos |
| v7.0 | Servidor alternativo no cliente UA (`EndPointURL2`, `SwitchServers`) |
| v7.0 | Doc da redundância de cliente UA |
| v7.0 b499 | Opção "aceitar automaticamente certificados" |
| v7.0 b ~500 | Nível de log do SDK via Tweak |
| v7.0 b542 | Serial Number + Thumbprint no dialog **e no log de sessão** |
| v7.0 b648 | OpenSSL 3.0.19 → **3.5.9 LTS** no cliente e no servidor UA |
| v7.0 b690 | Command Units do Power/Water expostos como métodos OPC UA |

### Cuidados práticos
- "Aceitar automaticamente certificados" **só funciona no levantamento** — para mudar a configuração, pare e suba o servidor
- Mudar usuário/senha **não** afeta sessões já conectadas — clientes ativos não são forçados a relogar
- A árvore UA pode ser **enorme** em projetos grandes — use `ExposeToOpc=DontExpose` em ramos inteiros que não precisam ser expostos para reduzir consumo de licença e melhorar performance
