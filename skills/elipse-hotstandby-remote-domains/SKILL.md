---
name: elipse-hotstandby-remote-domains
description: >
  Elipse E3/Power Hot-Standby (redundância) + Domínios Remotos — CONFIG/OPERAÇÃO;
  runtime [?Server] ver elipse-server-runtime-info. **Quase tudo é GUI-only** (E3
  Admin → Domínio-Opções). Único scriptável (server-side E3Run):
  ReportFailure/ClearFailure/AckFailure + **Application.TrackEvent** (audit-log).
  Gotchas: ativação 15s default (baixo = trocas extras); desempate ALFABÉTICO
  pelo nome (não o papel); parar UM servidor = Em Manutenção, NUNCA
  Domínio-Parar (afeta TODOS). **EnableSynchronization=True FORÇA o BD do perfil de
  pré-ativação a ON.** Domínios Remotos DOMINIO:CAMINHO: na queda Links
  AUTO-reconectam mas **GetObject NÃO — re-executar**; alias local sem licença.
  **NADA funciona em modo DEMO.** Triggers: "Hot-Standby", "redundância",
  "failover", "servidor backup", "Domínio Remoto", "ReportFailure",
  "EnableSynchronization", "troca de servidor", "alias local", "Standby",
  "TrackEvent", "auditoria de failover", "GetObject vs Links", "reconexão remota",
  "Em Manutenção", "modo Demo".
metadata:
  type: reference
---

# Elipse E3 / Power — Hot-Standby + Domínios Remotos (operação e configuração)

Esta skill cobre o lado **operacional/arquitetural** da redundância de servidores (Hot-Standby) e da comunicação entre Domínios (Domínios Remotos): conceitos, configuração via GUI do E3 Admin, estratégias de banco de dados, operação correta (iniciar/parar/chavear) e troubleshooting.

> **Companion skills:**
> - [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md) — o lado **API**: monitorar tudo isso via `[?Server]` em runtime (`Domain.HotStandby`, `Domain.State`, `Domain.Servers`, `Domain.RemoteDomains.Connected/LastError`). **Esta skill = configurar; aquela = monitorar.**
> - [`elipse-dbserver`](../elipse-dbserver/SKILL.md) — o objeto Banco de Dados cuja propriedade `EnableSynchronization` sincroniza BDs locais entre Hot e Standby.
> - [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md) — usuários usados na autenticação de Domínios Remotos + permissões "Acesso remoto ao Domínio".
> - [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md) — propriedade `Retentive` (preserva valor na troca de servidor).
> - [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md) — diagnóstico via logs quando o failover não se comporta como esperado.

> ⚠️ **Quase tudo aqui é configuração via GUI do E3 Admin** (ícone na Área de Notificações → **Domínio - Opções**), não via script. O que É scriptável: `Application.ReportFailure/ClearFailure/AckFailure` + `Application.TrackEvent` (server-side) e a monitoração via `[?Server]` (runtime-only — ver skill companion).

---

# PARTE 1 — Hot-Standby

## Conceito

**Failover** com dois servidores — **principal** e **backup** — um como contingência do outro. Se o ativo falha, o backup assume **sem perda de continuidade**. A troca pode ser:

- **Manual**: E3 Admin do servidor Standby → menu **Servidor - Ativar**
- **Automática**: o Standby detecta que o ativo parou de responder e assume

### Os 4 estados de um servidor

| Estado | Significado |
|--------|-------------|
| **Ativo** | Executa a aplicação (`E3Run`). Só UM por Domínio por vez |
| **Standby** | `E3Run` carregado em espera, monitorando o ativo. Só UM por vez. Assume se o ativo não responde |
| **Inativo** | Declarado no Domínio mas não selecionado como principal nem backup. Monitora mudanças no `.dom` — pode virar Ativo/Standby se o Domínio for reconfigurado |
| **Em Manutenção** | Marcado na config do servidor. **Não participa de nenhum evento do Domínio** — é a forma CORRETA de tirar um servidor do ar |

### Ícones na Área de Notificações

| Ícone | Estado |
|-------|--------|
| Barra amarela circulante | Domínio carregando |
| Seta verde | Servidor ATIVO executando |
| Duas barras amarelas | Servidor em STANDBY |

## Pré-requisitos (checklist canônico)

1. ☐ **Mesma versão** do E3/Power em todos os servidores (5.6 ou anterior com 7.0: ver "Criptografia da conexão REC")
2. ☐ **Cópia local atualizada** dos arquivos do Domínio (`.prj`, `.lib`, etc.) em cada servidor, na **mesma árvore de diretórios** (ex: ambos em `C:\Projeto1`)
3. ☐ O `.dom` deve existir **no mesmo caminho** em todos os servidores — ele é **sincronizado automaticamente** pelo E3 Server (mudanças num servidor replicam para os outros)
4. ☐ `E3 Server` iniciado em todos os computadores (Hot-Standby usa conexão **REC**)
5. ☐ Licença válida — **REDUNDÂNCIA NÃO FUNCIONA EM MODO DEMO**
6. ☐ Bancos de dados tratados separadamente (ver "Estratégias de BD" abaixo)

## Configuração (E3 Admin → Domínio - Opções)

### Passo 1 — Aba Servidores

Cadastrar principal e backup:
- **Nome do servidor**: nome lógico livre (ex: `Servidor1`)
- **Identificação do servidor na rede**: nome do computador (ex: `\\Computer1`)
- **Pasta raiz dos arquivos do Domínio**: se customizada, a cópia local deve usar esse caminho

### Passo 2 — Aba Hot-Standby

| Opção | Descrição |
|-------|-----------|
| **Habilitar** | Liga o modo Hot-Standby. Desabilitado = Domínio roda no servidor onde foi carregado, sem redundância |
| **Ping** | Método de verificação de integridade: **Padrão (ICMP Echo)** ou **E3 Server (REC Echo)** — REC Echo dispensa ICMP liberado no firewall (feature recente) |
| **Servidor principal** | Servidor cadastrado na aba Servidores |
| **Servidor de backup** | Idem — fica em espera com app carregada no E3Run |
| **Ativar backup em caso de falha local** | Troca automática quando `Application.ReportFailure` reporta falha no principal. Só troca se o backup estiver SEM falhas |
| **Endereços para verificação de integridade da rede** | **3ª entidade de rede** (além dos 2 servidores) — ver algoritmo abaixo. Aceita vários endereços (separadores: espaço, vírgula, ponto-e-vírgula, tab, quebra de linha); basta UM responder para a rede ser considerada OK |
| **Tempo para ativação do servidor reserva** | Default **15 s**. ⚠️ Valor muito baixo (ex: 1 s com timeout de integridade de 160 ms) causa **trocas espontâneas** por micro-falhas de rede |
| **Perfil de pré-ativação do servidor reserva** | O que o Standby mantém "quente": **Mínimo** (só serviços básicos), **Máximo** (Associações + Drivers + scripts + BD) ou **Definido pelo usuário** |

#### Perfil de pré-ativação "Definido pelo usuário" (4 serviços individuais)

| Serviço | Default | Efeito quando habilitado no Standby |
|---------|---------|--------------------------------------|
| Associações (Links) | OFF | Links e props tipo Link de XFolders/XObjects avaliadas em espera |
| Drivers de E/S (sem comunicação) | OFF | IOServers criados em espera — **importante em apps com muitos Drivers** (ativação mais rápida) |
| Scripts | OFF | Todos os scripts compilados/ativados em espera |
| Banco de Dados | **ON** | Conexão BD criada em espera. Forçado ON quando `EnableSynchronization = True` |

### Algoritmo de integridade da rede (por que a 3ª entidade)

- Servidor **principal** não acessa nem o endereço de integridade nem o backup → assume que SUA interface de rede falhou → **termina imediatamente** a execução do Domínio
- Servidor **Standby** acessa a integridade mas NÃO acessa o principal → conclui que o principal caiu → **assume** a execução

### 🟡 Gotcha — desempate ALFABÉTICO

Quando um Domínio entra em execução e mais de um servidor se candidata, o E3 Server seleciona o ativo **por ordem alfabética do nome do servidor** — independente de qual está marcado como "principal". Nomeie os servidores com isso em mente (ex: `A-Principal`, `B-Backup`).

## Estratégias de Banco de Dados

| Estratégia | Como | Trade-off |
|------------|------|-----------|
| **BD único na rede** | Ambos os servidores configuram o objeto Banco de Dados com os mesmos parâmetros, apontando para um **3º computador** | BD vira ponto único de falha — coloque-o em máquina fora do par redundante |
| **2 BDs locais sincronizados** | Um BD em cada servidor + **`EnableSynchronization = True`** no objeto Banco de Dados | O Hot grava local E replica pro Standby quase instantaneamente. Acesso ao BD sempre disponível |

> 💾 **Atenção ao perfil de pré-ativação:** `EnableSynchronization = True` **FORÇA o item Banco de Dados do perfil de pré-ativação a ON** no Standby — sobrepõe-se ao perfil "Mínimo"/custom que você tenha escolhido (ver tabela "Definido pelo usuário" acima). Não é configurável em separado.

> 💾 **Buffer de sincronização:** se o Hot não consegue enviar dados ao Standby, eles ficam **armazenados em disco localmente** e são enviados quando a comunicação volta — garantindo igualdade entre as tabelas.

## `Retentive` e a troca de servidor

Tag com `Retentive = True` → valor preservado na troca (o Standby assume com o último valor do Hot). `Retentive = False` → valor volta ao inicial a cada execução do Domínio **ou troca de servidor ativo**.

**Propriedades de alarme (limites, severidades etc.) alteradas em execução** — a partir do **7.0.696**,
`AlarmSource.RetentiveProperties = True` as preserva na troca planejada: o E3Server replica o registro de cada fonte para o
Standby, e a fonte já avalia com o limite retido depois da troca. Opcionalmente persistidas em disco
(`retentivealarmproperties.e3ret`, opção de Domínio "Persistir propriedades de alarme retentivas"). Até o 7.0.695,
ligue os limites a Tags `Retentive`. Detalhe em [`elipse-alarms`](../elipse-alarms/SKILL.md) § Propriedades retentivas das
fontes.

## Falha local via script — `ReportFailure` / `ClearFailure` / `AckFailure`

Único pedaço genuinamente scriptável do failover. **Server-side only** (E3Run), assinaturas confirmadas no manual:

```vb
' ReportFailure(FailureName, FailureDescription, FailureWeight)
'   FailureWeight: 0 = aviso sem gravidade; >0 = falha (maior = mais grave)
' Em evento de Tag que monitora a serial (corpo do evento — Case A inline):
If Value Then
    Application.ReportFailure "FALHA_COM1", "Falha de comunicação na porta COM1", 100
Else
    Application.ClearFailure "FALHA_COM1"   ' falha não está mais ativa
End If
' AckFailure("FALHA_COM1") — reconhece e remove da lista do E3 Admin
```

- Ícone do E3 Admin **pisca em vermelho** enquanto houver falha reportada
- **O próprio E3Server também reporta falhas de sistema na mesma lista.** Medido no Power x64 7.0.675: encerrar o
  `E3Run` à força gera `E3Run.exe` / "O processo E3Run (id=<hex>) foi terminado de maneira inesperada." /
  **peso 10000** (log `FAILURELIST__ Failure reported`), Estado Ativa, Reconhecida = Não, em *E3 Admin → Falhas*.
  Essa falha **não** impede o `E3Admin /Stop` (ver a skill elipse-frame-viewer-setup sobre o `/Stop` que vira bandeja).
  Não há confirmação de que `AckFailure "E3Run.exe"` reconheça uma falha de sistema: use **Reconhecer/Limpar** na GUI.
- Com "Ativar backup em caso de falha local" habilitado, o gerenciador de Hot-Standby usa essas falhas para decidir **qual servidor está mais apto**
- Casos de uso típicos: porta serial morta, link de rede do CLP caído, BD sem conexão — coisas que o Server não detecta sozinho

> 📝 **Método companheiro `Application.TrackEvent(EventMessage, [EventComment], [EventTimestamp])`** (server-side, confirmado via typelib) — registra um evento de rastreamento (tracking event) no log do Domínio. Fica ao lado de `ReportFailure/ClearFailure/AckFailure` como o outro pedaço genuinamente scriptável do server-side; útil para anotar trocas de servidor, intervenções manuais ou marcos de operação que você queira ver na trilha de auditoria.
>
> ```vb
> Application.TrackEvent "Servidor reserva ativado manualmente", "Manutencao programada"
> ```

## Operação do Domínio redundante

| Ação | Como fazer | ⚠️ |
|------|-----------|----|
| **Iniciar** | Iniciar UM servidor — os demais sobem automaticamente. Atalho: `e3admin start <Caminho_do_Domínio>` (ou Executar no Studio) | |
| **Parar UM servidor** | Marcá-lo **Em Manutenção** (aba Servidores). Se for o Ativo, o Standby assume. Desmarcar para retornar ao Domínio | É a forma CORRETA |
| **Parar o Domínio** | E3 Admin → **Domínio - Parar** | 🔴 **AFETA TODOS OS SERVIDORES**, não só o local |
| **Fechar o Domínio** | **Domínio - Fechar** — para e fecha; E3 Servers ficam livres p/ outros Domínios | idem: todos |
| **Chavear manualmente** | E3 Admin do **Standby** → **Servidor - Ativar** | |

## Workflow de edição com Studio (cópia mestre + cópias locais)

1. Diretório **compartilhado na rede** com a cópia principal dos arquivos — em máquina **fora** do par redundante
2. Cada servidor mantém **cópia local** (o E3Run usa a local)
3. Abrir o Domínio sempre **pelo caminho de rede** (`\\server\folder\Dominio.dom`)
4. Editar projetos/libs sempre **na cópia mestre da rede**; depois copiar os alterados para os diretórios locais dos servidores; então **Executar Aplicativo** no Studio para aplicar no E3Run

## Reconexão de Viewers na troca

Na troca de servidores, os Viewers entram em **reconexão alternada** (tenta backup ↔ ativo). O usuário pode: esperar a reconexão, cancelar e fechar, ou abrir nova sessão direto no novo servidor.

## Monitorar via script (cross-ref)

`[?Server].Domain.HotStandby` (bool), `Domain.State` (-1 fechado / 0 parado / **1 = Hot-Standby** / 2 executando), `Domain.Servers.[nome].Disabled` (= Em Manutenção, gravável via E3Run como usuário System) — tudo em [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md). Lembrete: `[?Server]` é **runtime-only**.

---

# PARTE 2 — Domínios Remotos

## Conceito

Comunicação **entre Domínios diferentes**: o que fornece dados é o **Domínio Servidor**; o que consome é o **Domínio Cliente**. Um Domínio pode ser ambos ao mesmo tempo. **Não disponível em modo Demo.**

## Configuração (no Domínio CLIENTE)

E3 Admin → Domínio - Opções → aba **Domínios Remotos** → Adicionar:

| Campo | Descrição |
|-------|-----------|
| **Nome do Domínio** | Apelido (alias) usado na sintaxe `DOMINIO:CAMINHO`. Case-insensitive |
| **Arquivo de Domínio** | Caminho de rede do `.dom` remoto (compartilhamento). O Studio usa o caminho completo p/ enumerar objetos; em runtime só o NOME do arquivo valida se conectou no Domínio certo |
| **Servidor principal** | Servidor que executa o Domínio remoto |
| **Servidor de backup** | (opcional) p/ Domínios remotos com Hot-Standby |
| **Usuário no Domínio** | "Não especificar (anônimo)" ou "Utilizar a seguinte conta" (login + senha de usuário do Domínio REMOTO) |

> 💡 **Trabalho offline no Studio:** pode-se manter uma cópia local do `.dom` remoto e digitar o caminho local no campo Arquivo de Domínio — o Studio usa a cópia p/ enumerar objetos. A cópia deve ter o **mesmo nome** do `.dom` remoto.

> ⚙️ O lado SERVIDOR **não precisa de configuração nenhuma** para aceitar conexões — basta o E3 Server estar rodando (e ter licença).

## Sintaxe de acesso — `DOMINIO:CAMINHO`

```vb
' Em Associações (Links), fontes de Alarmes, campos de Hist/Storage, ElipseX:
Remoto:Dados.Nivel1.Value

' Misturando local + remoto numa expressão:
Driver1.Tag1 + Remoto:Driver2.Tag1 * 2

' Em script:
Set tagRemota = Application.GetObject("Remoto:Dados.Nivel1")

' Alias com caracteres especiais exige colchetes (mesmas regras de nomes de objetos):
[Meu-Dominio]:Dados.Tag1
```

Colchetes obrigatórios quando o alias: começa com não-letra, OU contém caractere que não seja letra/número/underscore.

## Opções avançadas de conexão (botão "Avançado")

| Opção | Default | Descrição |
|-------|---------|-----------|
| Tempo limite de conexão | 2000 ms | Máximo p/ estabelecer a conexão REC (≈ chave `ConnectionTimeout` do E3 Tweak) |
| Tempo limite de chamada | 0 (desabilitado) | Máximo p/ retorno de uma chamada; excedido → desconecta |
| Verificar PING | habilitado | Testa integridade ANTES de conectar + durante a conexão |
| Tempo limite de PING | 2000 ms | |
| Utilizar heartbeat na conexão | habilitado | Mensagens periódicas via REC; 2× o período sem mensagem → desconexão imediata |
| Período de heartbeat | 2000 ms | |
| Utilizar criação assíncrona de links | desmarcado | Links criados em paralelo entre Domínios, sem trancar o tratamento geral. ⚠️ Versões < 3.2 falham com erro `8004F108` (protocolo REC incompatível) |

> 🔴 **Desmarcar PING + heartbeat simultaneamente** torna a detecção de queda **extremamente lenta**. Mantenha ambos ligados.

## Criptografia da conexão REC: obrigatória por padrão (a partir do 7.0.711)

🔴 **Muda para quem atualiza: com a configuração padrão, o E3 Server 7.0 só aceita clientes da versão 6.0 em diante.** Vale para
Viewer, Studio, Domínio Remoto, o outro servidor do Hot-Standby e E3DataAccess.

O modo fica no DWORD `EncryptionOption`, em `HKLM\SOFTWARE\Elipse Software\E3\REC`, **na máquina do E3 Server** (também no
E3Tweak, "Opção de Criptografia"). Só vale depois de **reiniciar o serviço E3Server**.

| `EncryptionOption` | 6.0 em diante | 5.6 | 5.5 ou anterior |
|---|---|---|---|
| ausente, `2` ou inválido (**padrão**) | criptografado | **recusado** | **recusado** |
| `1` | criptografado | criptografado (negociação antiga) | sem criptografia |
| `0` (não recomendado) | sem criptografia | sem criptografia | sem criptografia |

- Valor gravado como **texto** conta como inválido, e vale o padrão (obrigatório). O tipo correto é DWORD.
- Quem já tinha um valor válido gravado não é afetado: confira o valor depois de atualizar.
- **A opção vale para quem recebe a conexão:** o 7.0 conecta num servidor 5.6 com o padrão; o 5.6 só conecta no 7.0 com `1`.
- **Sintomas:** Viewer com *"Versão incompatível (requer v7.0 (build ...))"*, cliente com `8004F108` e, no log do E3Server,
  `Connection refused: client E3 v5.6 (build 74) supports encryption version 1, but this server requires at least version 2`.
- 🔴 **Atualizar um par Hot-Standby a partir da 5.6:** use `1` no 7.0 até os dois servidores estarem na versão nova. Com o
  padrão, o 5.6 ativo segue ativo, mas **sem reserva**; se reiniciar, fica em espera e não assume enquanto a máquina do 7.0
  responder ao ping, mesmo sem ninguém rodando o Domínio. Terminada a atualização, **volte ao padrão**.

## Conexão e desconexão — comportamento

- Protocolo **REC** (o mesmo de Studio/Viewer) — mesma porta TCP/IP e mesmas regras de firewall
- Estatísticas visíveis na janela **Estatísticas** do E3 Admin
- **Causas de falha de conexão**: máquina fora da rede; E3 Server parado; Domínio errado/não iniciado; usuário recusado; **falta de licença de Domínios Remotos (em qualquer um dos lados)**; versão antiga (≤2.5, ou 5.6 e anteriores contra um servidor 7.0 a partir do 7.0.711; ver "Criptografia da conexão REC"); firewall/porta REC divergente; alias inexistente na config
- Quando a conexão cai: **Links** referenciando o Domínio desconectam e **reconectam sozinhos** quando o problema é resolvido; já **`Application.GetObject` falha com erro de script e precisa ser re-executado** — não reconecta sozinho
- 🟢 **Duas opções de Domínio para links externos (a partir do 7.0.684; validadas no Power x64 7.0.685 com Domínio
  Remoto real em duas máquinas).** Ficam em **E3 Admin › Opções do Domínio › Compatibilidade**
  (chaves `DomainLinksDeferDisconnections` e `DomainLinksKeepUnused` no `.dom`). **Domínio novo nasce com as duas
  habilitadas**; Domínio existente fica com as duas **desabilitadas** (comportamento anterior), inclusive depois de
  salvar as Opções num build que já as tem.
  - **"Não desconectar links durante atualizações do Domínio":** ao atualizar o Domínio em execução (E3 Admin
    › Atualizar, ou `E3Admin /Refresh`), os links para objetos recarregados, ou para propriedades deles, **mantêm o
    último valor sem passar por desconectado** — Viewers, Domínios Remotos e chamadas externas deixam de ver valor e
    qualidade piscando. Só desconectam, **ao fim** da atualização, os links cujo alvo deixou de existir (objeto
    apagado ou renomeado; numa troca de classe com o mesmo nome, só a propriedade que a classe nova não tem). Log do
    E3Run: `Domain update: N of M deferred disconnections notified`. A opção é lida a cada atualização. Desabilitada,
    tudo desconecta e reconecta como antes, e um link bidirecional escreve de volta o último valor com qualidade 20.
  - **"Manter links externos criados, mesmo sem uso":** link externo sem uso (Tela fechada, Viewer fechado,
    objeto desativado no E3Run) **continua criado e recebendo valores enquanto estiver conectado**, e só é descartado
    quando desconecta. Vale no Viewer, no E3 Server (links mantidos para Viewers e outros E3 Servers) e no E3Run (links
    para Domínios Remotos). **Até o 7.0.683** (e com a opção desabilitada) esses links são descartados em 12 a 17 s,
    e voltar a uma Tela ou abrir um Viewer novo recria tudo. Medido: voltar a uma Tela de 2003 links depois
    de 65 s fora não cria nem remove link e recebe ~0,1 KB (desabilitada: os 2003 recriados, 176 KB); o Viewer novo
    reaproveita os links mantidos no E3 Server.
    - 🔴 **Só vale junto com a opção anterior:** o E3 Admin pede confirmação e muda as duas juntas quando a
      dependência é quebrada, e o runtime exige as duas (só `DomainLinksKeepUnused=1` no `.dom` não liga nada).
    - **Exceção AdviseWhenLinked:** links cuja fonte é tag de E/S, OPC ou OPC UA (inclusive elemento de bloco) com
      AdviseType efetivo *AdviseWhenLinked* **não** são mantidos: o tag sai de varredura ~15 s depois de fechar a Tela,
      como antes. Contra um servidor de build anterior, que não informa o AdviseType, o cliente mantém todos.
    - Desabilitar a opção com o Domínio rodando libera os links mantidos em menos de 2 s
      (`Released N unused links (errors=0)` no E3 Server e no E3Run). O Viewer lê a opção ao carregar.
    - 🔑 **Como conferir:** a estatística por minuto do `ServerLinkManager` no log do E3 Server
      (`KeptLinks= Kept= KeptReused= KeptReleased=`) e, para a exceção, o `ScanActive` do log IOData. Ler o `.Value`
      do tag por script **não** prova varredura (o valor continua mudando com `ScanActive=0` em fonte que notifica).
- 🔴 **Domínio Remoto com avalanche de alarmes: use AlarmFilter COM área no cliente.** Sem área, cada evento
  chega a todos os filtros de cada Viewer e a comunicação remota acumula atraso; com um filtro por área a mesma
  avalanche fica dentro do normal. Até o 7.0.577 uma rajada retinha a thread `E3Server.RemoteDomain` do cliente
  por 100+ s (`W00550` com pilha `... stub_OnEvent`, `RPC_E_SYS_CALL_FAILED`); a partir do 7.0.578 a rajada é
  tratada em passadas curtas, mas sob sobrecarga **contínua** (não há back-pressure) a fila ainda acumula minutos
  de atraso e os `RPC_E_SYS_CALL_FAILED` voltam. Diagnóstico pelo log: procure a linha `LongThreadOp` no `.etl`.

## Hot-Standby em Domínios Remotos

Suporte **nativo**: basta preencher Servidor principal + backup na aba Domínios Remotos com **os mesmos nomes** configurados no Domínio remoto. O E3 Server cliente direciona `GetObject` e Links para o primeiro servidor acessível que esteja executando o Domínio. Mudar os nomes com o Domínio Cliente executando → desconecta e reconecta nos novos.

## Licenças

- Cliente **E** Servidor precisam de **licença específica de Domínios Remotos**
- Com licença: conexões ilimitadas (ambas as direções)
- **Loopback/alias local NÃO consome licença** e não aparece em Licenças/Estatísticas

## Alias local (Loopback)

Configuração de Domínio Remoto apontando para o **próprio Domínio local**: basta o servidor ser `localhost` (precisa resolver para `127.0.0.1`) ou o nome da própria máquina. No Studio, o campo Arquivo de Domínio pode ser o caminho local do `.dom`. Útil p/ desacoplar apps que um dia serão distribuídas.

> **Desempenho:** a partir do **7.0.658**, a 1ª abertura de uma Tela com muitos Links para o alias local (`Loop:...`)
> leva o mesmo tempo que com Links locais (~1×), com leitura e escrita pelo alias. Até o **7.0.657** ela é bem mais
> lenta (medido com 20 mil Links: 3,5× com o E3Run ocioso e 6,1× ocupado): nesses builds, em Telas com muitos Links,
> prefira Links locais.

> 🔴 **Gotcha:** **reconfigurar um alias local com o Domínio executando NÃO é suportado** — Links já resolvidos como locais CONTINUAM locais mesmo apontando o alias para máquina remota. **Reinicie o Domínio.** (Comportamento Studio vs Runtime também diverge.)

## Permissões de usuário (lado Servidor)

Controle **por usuário** (não por IP/chave como no Viewer), na aba Permissões do usuário, item **Domínio**:

| Permissão | Efeito quando negada |
|-----------|----------------------|
| **Acesso remoto ao Domínio** | Bloqueia COMPLETAMENTE o acesso remoto desse usuário |
| **Acesso remoto de escrita ao Domínio** | Acesso vira **Somente Leitura** (mesmas limitações do Viewer Only) |

> A 1ª permissão **tem precedência**: negada, a 2ª não vale nem se explicitamente permitida. Configure sempre as permissões de acesso remoto (e o usuário da conexão) antes de pôr o Domínio em produção.

## Monitorar via script (cross-ref)

`[?Server].Domain.RemoteDomains.[alias]` → `Connected` (bool), `LastError`/`LastErrorBackup` (vazios quando conectado). **Não confundir** com `[?Server].Clients.RemoteDomains` (conexões DE ENTRADA). Tudo em [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md).

---

## Troubleshooting

| Sintoma | Causa provável |
|---------|----------------|
| Trocas de servidor espontâneas/aleatórias | Tempo de ativação muito baixo vs timeout de integridade (ex: 1 s / 160 ms) — suba o tempo (default 15 s) |
| Servidor "errado" assume ao iniciar o Domínio | Desempate é **alfabético** pelo nome do servidor, não pelo papel principal/backup |
| Failover não dispara com porta serial morta | Falha local não é detectável pelo Server — implemente `Application.ReportFailure` + habilite "Ativar backup em caso de falha local" |
| Standby demora demais para assumir | Perfil de pré-ativação Mínimo em app grande — use Máximo ou habilite Drivers de E/S no perfil custom |
| Viewer, Studio, Domínio Remoto ou o par 5.6/5.5 não conecta mais depois de atualizar o servidor para o 7.0 | Criptografia REC obrigatória por padrão. Atualize o cliente ou, durante a migração, grave `EncryptionOption` = 1 (ver a seção própria) |
| Ping ICMP bloqueado por firewall corporativo | Use **E3 Server (REC Echo)** como método de verificação |
| Tabelas divergem entre os 2 BDs locais | `EnableSynchronization` desabilitado, ou buffer de disco ainda reenviado — verifique conexão entre servidores |
| Valores zerados após troca de servidor | Tags sem `Retentive = True` |
| Domínio inteiro parou ao "parar só um servidor" | **Domínio - Parar afeta TODOS os servidores** — o correto era marcar o servidor Em Manutenção |
| Domínio fechou sozinho e o log do E3Server traz `Domain closed by loadfromfile error` | O E3 Server não conseguiu ler o `.dom` ao recarregá-lo. **Desde o 7.0.706** ele mantém o Domínio, tenta de novo a cada ~10 s (`keeping the current Domain (error N of 3)`) e só fecha na 3ª falha seguida (~25 a 30 s): aí o arquivo está mesmo danificado ou preso. Restaure o `.dom` e reabra o Domínio. No par, falha passageira de 13 s, no ativo ou no reserva, não troca o servidor ativo (medido no 7.0.707). **Até o 7.0.705** bastava uma falha passageira: não deixe outro programa abrir o `.dom` em modo exclusivo |
| Redundância não funciona em teste | **Modo Demo não suporta** Hot-Standby nem Domínios Remotos |
| `GetObject("Remoto:...")` falha mesmo após rede voltar | `GetObject` não reconecta sozinho (diferente de Links) — re-execute o comando |
| Conexão remota cai e detecção demora minutos | PING e heartbeat desmarcados simultaneamente |
| Erro `8004F108` ao conectar | "Criação assíncrona de links" habilitada contra Domínio em versão < 3.2 (protocolo REC incompatível), ou cliente 5.6 ou anterior contra um servidor 7.0 (ver "Criptografia da conexão REC") |
| Alias local continua resolvendo local após reconfigurar p/ remoto | Não suportado com Domínio executando — reinicie o Domínio |
| Acesso remoto vira somente-leitura inesperadamente | Permissão "Acesso remoto de escrita ao Domínio" negada para o usuário da conexão |
| Conexão recusa usuário | Conta especificada na aba Domínios Remotos não existe/senha errada NO DOMÍNIO REMOTO |
| Lentidão no Studio/runtime com Domínios Remotos | Avaliar links assíncronos, PING/heartbeat, qualidade da rede |

---

## Histórico de problemas relevantes

| Assunto |
|---------|
| Hot-standby sem PING ICMP (método REC Echo) — implementado |
| Logar erros de configuração dos servidores de hot-standby |
| Falha ao chavear manualmente entre servidores |
| Desmarcar Hot-Standby e servidor retornava para Standby |
| Contagem de licenças Power = 4294967295 com hot-standby (fixed) |
| Falha eventual de conexão ao trocar estado do HotStandby |
| Alias local: comportamento Studio ≠ Runtime; exige atualização |
| Acesso a domínio remoto nos objetos indicadores de alarmes |
| TrendAnalysis requisitava licença de Domínio Remoto indevidamente (fixed) |
| Lentidão relacionada a domínios remotos |

---

## Cross-reference

- Monitoração runtime de tudo isso (`[?Server].Domain/Servers/Clients/RemoteDomains/License`) → [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md)
- `EnableSynchronization` e objeto Banco de Dados → [`elipse-dbserver`](../elipse-dbserver/SKILL.md)
- Pasta da fila do DBServer (`.e3i`/`.e3o`, opção de Domínio `DBQueuePath`, a partir do 7.0.659): o servidor de reserva usa a **mesma pasta e o mesmo nome de arquivo** do principal, e na comutação com fila pendente tudo é entregue. Pasta **de rede** é recusada (`E3_E_NOT_ALLOWED`) quando o motor sobe no reserva → use disco local. Detalhe em [`elipse-dbserver`](../elipse-dbserver/SKILL.md) → "Pasta dos arquivos de fila"
- Usuários/permissões da conexão remota → [`elipse-security-users-groups`](../elipse-security-users-groups/SKILL.md)
- `Retentive` em Tags → [`elipse-tags-dataserver`](../elipse-tags-dataserver/SKILL.md)
- Redundância no NÍVEL DE DRIVER (UaDriver EndPointURL2, MProt Backup 1/2/3 + IPSelect/IPSwitch) → [`elipse-io-drivers`](../elipse-io-drivers/SKILL.md) (§Gotchas por driver → MProt) — **camada diferente**: driver redundante ≠ servidor redundante
- Diagnóstico de logs `.etl` do failover → [`elipse-debug-scripts`](../elipse-debug-scripts/SKILL.md)
