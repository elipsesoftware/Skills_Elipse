---
name: elipse-studio
description: >
  Como DIRIGIR o E3 Studio em DESIGN-TIME: linha de comando, superficie do
  Application e automacao de GUI. So 4 switches: /RUNSCRIPT "arq[:Sub]",
  /SILENT, -LEGACYACTIVEX, /HELP; parametro SOLTO e ERRO — .dom NAO abre pela
  linha de comando. PASSE SEMPRE "x.vbs:StudioMain" (>=7.0.627 sem :Sub
  a Sub nao roda, exit 0 mudo); Sub SEM PARAMETROS; Sub inexistente = DISP_E_UNKNOWNNAME. CreateFile:
  RunWizard/OpenView default TRUE — em headless passe False, False ou abre UI
  e o script espera. Volume .lib EXIGE a extensao no nome. E3Studio.exe e GUI: sem
  'start /wait' o exit code nao reflete o Application.Exit. Script longo
  levanta a janela de Scripts em Execucao: ABORTA pelo Esc/botao sem matar o
  processo, e aceita SetScriptProgress / BlockScriptWindow (sondar 438).
  🔴 Grade por LVM_GETITEMTEXT: ate o 7.0.618 so coluna dentro da
  faixa. Triggers: "/runscript", ":StudioMain",
  "harness do Studio", "headless design-time", "script travado no Studio",
  "abortar script", "LVM_GETITEMTEXT", "grade do Studio", "DefragVolume".
---

# Elipse E3 Studio — design-time

O Studio e um **executavel de GUI** que tambem aceita ser dirigido por script. Esta skill cobre as tres
camadas disso: a **linha de comando**, a **superficie do `Application`** em design-time, e o que fazer
**quando nao ha API** e so resta dirigir a interface.

Fora do escopo (use a skill certa): montar uma aplicacao inteira por script -> `elipse-project-installer`;
VBScript dentro de eventos (`CustomConfig`, `Click`) -> `creating-scripts-by-scripts`; objetos de tela ->
`elipse-screen-objects`; definicoes ElipseX -> `elipse-elipsex-xcontrol`.

## 1. Linha de comando

Quatro switches, nada mais:

| Switch | O que faz |
|---|---|
| `/RUNSCRIPT <arquivo:Sub>` | Carrega e roda um VBS. O arquivo e o **proximo token**. 🔴 Passe **sempre** a Sub (`x.vbs:StudioMain`) — ver abaixo. |
| `/SILENT` | Nenhuma caixa de mensagem — e o que torna a automacao viavel. Ao fim do script fecha o Studio e descarta edicoes pendentes; >= **7.0.627** um Dominio **em execucao** e preservado (ate 7.0.626 era parado). >= **7.0.645** a GUI abre **sem ativar**: o frame nasce maximizado e **atras** da janela em uso, sem pegar o foco do teclado, mesmo quando quem lanca esta em primeiro plano (console) ou o usuario parou de digitar; a tela de abertura deixa de ser *topmost* e Telas e Modeladores abertos por script tambem nao vem para a frente. O Studio volta ao normal ao ser chamado pela barra de tarefas ou clicado. Ate 7.0.644 o `/SILENT` roubava o foco como o modo normal. |
| `-LEGACYACTIVEX` | Mantem os ActiveX antigos do MSForms 2.0 e o TreeView, o ImageList e o ListView do MSComctlLib em vez de troca-los pelos nativos E3Controls, **se** o ActiveX estiver registrado na maquina; sem ele usa o nativo e registra no log LOADCONTEXT *"...despite -LEGACYACTIVEX"*. O Viewer lancado pelo Studio recebe a mesma opcao. **>= 7.0.691**; ate o **7.0.690** a opcao se chamava `/KEEPMSFORMS`, sem alias: cada build so aceita o nome da sua faixa. Medido no E3 x64 7.0.699: com a opcao, `MSFormsCompatibility` de um MSForms carregado da erro (continua ActiveX). |
| `/HELP` ou `/?` | Ajuda. |

Reconhecimento e **case-insensitive** e aceita `/` ou `-`.

**Qualquer parametro solto e ERRO** — inclusive um caminho de arquivo. Ou seja: **nao existe
`E3Studio.exe meuprojeto.dom`**. Se voce precisa que o Studio suba com um Dominio aberto, **carregue o
Dominio no E3Server antes** (`E3Admin.exe /Load <X.dom>`) e suba o Studio depois: ele reabre o Dominio
corrente do servidor. Esse detalhe costuma custar caro em automacao, porque a falha nao e obvia.

**`/runscript` seguido de outro switch** (ex.: `/runscript /SILENT`) e erro de "arquivo ausente": o parser
consome o token seguinte como nome de arquivo. Ponha o caminho imediatamente depois. A partir do **7.0.664**
esse erro respeita o proprio `/SILENT` consumido: `/runscript /silent` sai com **exit 1** sem caixa; ate o
7.0.663 abria a caixa "Erro na Linha de Comando" e o processo ficava esperando o OK.

🔴 **Em automação: `/SILENT` como PRIMEIRO argumento e o caminho do `.vbs` SEMPRE entre aspas** —
`E3Studio.exe /SILENT /runscript "C:\t\meu teste.vbs:StudioMain"`. É a forma **portável**, que vale em todo build.
Um erro na linha de comando (caminho com espaço sem aspas, switch desconhecido) termina assim:
- **A partir do 7.0.664**: um `/SILENT` em **qualquer posição** da linha vale, antes ou depois do erro. O Studio
  sai com **exit 1** sem caixa. Sem `/SILENT` a caixa continua aparecendo.
- **Até o 7.0.663**: um erro que venha **antes** do `/SILENT` para o Studio na caixa **"Erro na Linha de
  Comando"** e o `/SILENT` não vale (o processo fica vivo esperando o OK, sem rodar nada); com o `/SILENT`
  **antes** do erro, sai com **exit 1** sem caixa.

Oráculos para conferir: o exit code, a ausência de caixa `#32770` do processo e a linha
`Failed to parse command line:` do PID no log (`eeLogExport -s <arquivo.etl> -d <pasta> -qn`).

**Escolher a Sub de entrada:** `/runscript "C:\t\a.vbs:MinhaSub"`. O separador e o **ultimo `:` a partir do
indice 2** (o `:` do drive fica no indice 1 e e preservado). Nome com espaco ou caractere especial vai entre
colchetes: `"C:\t\a.vbs:[Minha Sub]"`.

🔴🔴 **PASSE SEMPRE A SUB DE ENTRADA — `"C:\t\a.vbs:StudioMain"`.** Nunca dependa de Sub implícita:
- **Até 7.0.626**, sem `:Sub` o Studio chamava **`StudioMain`**.
- **A partir do 7.0.627 isso ACABOU** (1º build liberado = **7.0.627**). A Sub de entrada
  passou a ser **opcional**: sem `:Sub` roda **só o código global** e a Sub **não é chamada**: exit **0**, nenhum
  erro, nenhum log. ✅ Medido no **Power x64 7.0.627** e confirmado no **7.0.642** (x64 e x86): a mesma sonda com
  `:StudioMain` grava o arquivo e sem `:Sub` não grava. Uma bateria inteira "passou" sem executar nada, e o bloco
  sem `/SILENT` ficou com o Studio aberto e parado. **Parece Studio parado, E3Server zumbi ou modal, mas o script
  nem foi chamado.** A janela de Scripts em Execução denuncia: `Executando: "...vbs" (código global)` sem `:Sub`,
  `(Sub StudioMain)` com ela; o `/HELP` não traz mais "padrão: StudioMain".
- `:StudioMain` explícito vale em **todo** build com `/runscript` (≥ 7.0.545). É a forma portável, e a única
  que funciona dos dois lados.
- Até o **7.0.660**, **não chame o arquivo de `StudioMain.vbs`**: naqueles builds o nome do arquivo não podia
  coincidir com nenhum nome global do script, senão nada rodava. A partir do 7.0.661 isso não ocorre (ver a seção 2).

**Pela interface: Arquivo ▸ Executar Script (>= 7.0.687).** É o `/runscript` no Studio interativo.
- Submenu **Arquivo ▸ Executar Script**: **Procurar...** (comando 32975) e, abaixo, até **10 recentes**
  (comandos a partir de 33000). Um recente que não pode mais ser lido é avisado e sai da lista.
  Como o `/runscript`, não funciona no modo de demonstração.
- O diálogo **Executar Script** lista as Subs e Functions **públicas** de nível global, lidas do **texto** do
  arquivo (nada roda só para listar; `Private`, membros de `Class` e `Property` ficam de fora; nome repetido vale a
  última declaração). O padrão **"(nenhuma: executar só o código global)"** equivale ao `/runscript` sem `:Sub`.
  Com uma Sub escolhida, ela é chamada **depois** do código global.
- **Incluir Subs com parâmetros** mostra as Subs com argumentos, que são preenchidos na grade **Argumentos** pelo
  editor de VARIANT. Argumento não preenchido chega **omitido**: `VarType(x) = vbError` (10), diferente de `Empty`
  e de `Null`. O VBScript não tem `Optional` nem `IsMissing`, então o script testa `VarType(x) = 10`. Na grade,
  **Omitido** (menu de tipos) volta ao omitido e `Del` grava `Empty`.
- **Modo silencioso** vale só para aquela execução e **não fecha** o Studio. É o mesmo modo do `/SILENT`: sem
  caixas de erro (vão para o log) e perguntas respondidas de forma conservadora (ver "O que o `/SILENT` responde", §2).
  O `MsgBox` do próprio script continua aparecendo, igual ao `/runscript /SILENT`.
- O diálogo lembra, **por arquivo**, os dois checkboxes, a Sub e os argumentos, e só ao **Executar**. A lembrança
  some quando o arquivo sai dos recentes. Boa prática: não passe senha nem token como argumento de script.
- `Application.Exit` no script fecha o Studio, como na linha de comando. Codificações lidas: ANSI, UTF-8 com BOM,
  UTF-8 sem BOM (lido como Windows-1252) e UTF-16 LE/BE.
- Na primeira execução de um build com o comando, a personalização de menus e barras do Studio volta ao padrão uma
  vez (o menu mudou).
- Em automação de GUI, o diálogo é operável por mensagem Win32 (camada 2 da seção 6).

### Qual Viewer o Studio abre: x86 ou x64 (>= 7.0.701)

O Full x64 traz os dois Viewers desde o **7.0.701** (`Bin` = x64, `Bin32` = x86). **Ferramentas > Opções > Geral**,
grupo *"Versão do Viewer executado pelo Studio"*, escolhe qual o Studio executa:

| Escolha | `ViewerVersion` |
|---|---|
| Executar o Viewer da mesma versão do Studio (**padrão**) | `0` ou ausente |
| Sempre executar o Viewer x64 | `1` |
| Sempre executar o Viewer x86 | `2` |

- Vale para F9, Ctrl+F9 e o botão de executar o Viewer com a Tela atual. Fica em
  `HKCU\Software\Elipse Software\E3\Studio\Options\Studio` (DWORD), comum aos Studios x64 e x86 do usuário. Valor
  inválido equivale a "mesma versão".
- Só habilita com os **dois** Viewers instalados. Num Full x86 aparece desabilitada com "Sempre x86" marcado. Se a
  versão escolhida não existir, o Studio abre a que houver, sem erro.
- 🔴 **Muda para quem atualiza:** o Studio x64 abria o Viewer x86 (era o único) e passa a abrir o x64. Aplicação com
  ActiveX só de 32 bits abre em branco no x64: marque "Sempre x86" (ver `elipse-frame-viewer-setup`).
- Não vale para o E3Admin nem para o "Novo Viewer" da caixa de reconexão: cada um abre a versão do próprio processo.
  No menu Atalhos do **E3Admin x64**, o clique abre Studio/Viewer x64 e **Ctrl+clique** abre os x86.
- **ActiveX no x64:** `E3Alarm`, `E3Browser`, `E3Chart` e `E2Controls` funcionam; os controles do MSForms que
  têm substituto, o TreeView, o ListView e o ImageList viram nativos (ver [`elipse-msforms`](../elipse-msforms/SKILL.md)). Um ActiveX só de 32 bits (ex.:
  `RMChart`, `MultiPage`) impede a Tela de abrir, e a Verificação de Domínio lista a Tela como *"Objeto sem suporte em
  64 bits"*: rode-a no Studio x64 antes de migrar.
- **Aviso "ActiveX Não Disponível" para `E3Alarm`, `E3Browser` ou `E2Controls`** (do 6.0.44 ao **7.0.710**): aparece
  quando um E3 antigo x86 está registrado na máquina. No 7.0.711 ou mais novo ele não aparece, sem precisar desregistrar
  nada. Antes disso, registre com `regsvr32` as DLLs x64 da pasta do E3 (`E3Alarm.dll`, `E3Browse.dll` e
  `E2Controls.dll`).

## 2. O contrato do script

- **O codigo top-level roda primeiro.** O que esta fora de qualquer Sub executa antes de invocar
  a Sub de entrada. 🔴 **>= 7.0.627: erro nao tratado nesse trecho, ou `Application.Exit` nele,
  REPROVA a execucao e a Sub de entrada NAO e chamada** — exit **1** no erro, ou o codigo pedido no `Exit`
  (`Application.Exit 7` -> exit 7); sem `/SILENT` aparece **uma so** caixa "Erro de Script" e nenhuma caixa no
  `Exit`. Confirmado no Power 7.0.642 x64/x86. **Ate 7.0.626** era o contrario: erro no top-level dava **exit 0** e a Sub
  **rodava assim mesmo**, e ate um `Application.Exit` no top-level deixava a Sub rodar (medido em 7.0.586 e
  7.0.618). Em qualquer build: top-level so com declaracoes, logica dentro da Sub.
- **A Sub de entrada tem de ser SEM PARAMETROS.** Declarada com argumentos, o Invoke devolve
  `VBSCRIPT_E_WRONGNUMBEROFARGUMENTS` e o script nao roda.
- **`DISP_E_UNKNOWNNAME`** = a Sub nao existe no arquivo; o script **nem chegou a comecar**. Se o seu teste
  "passou sem fazer nada", suspeite disto antes de suspeitar do produto.
- **`E_INVALIDARG`** = o nome existe mas nao e executavel (classico: `Dim StudioMain` sombreando a Sub).
- **Nome do arquivo x nomes globais do script:**
  - **A partir do 7.0.661:** o item nomeado que o `/runscript` registra no VBScript e um **GUID fixo**
    (`{59094648-EC16-470A-9D7B-90D10A5106DE}`); o nome do arquivo (com extensao) so aparece na exibicao. O nome
    do arquivo **nao colide** com Sub, Function, `Dim` ou `Const` do script: `abc.vbs:Abc`,
    `StudioMain.vbs:StudioMain` e `Application.vbs` rodam normalmente.
  - **Ate o 7.0.660 (desde o 7.0.545):** o item era o nome-base do arquivo (sem caminho e sem extensao), e
    **qualquer nome global igual**, sem diferenciar maiusculas, colidia: **nada rodava, nem o codigo global**.
    Sob `/SILENT` saia com exit **1** sem log do script; sem ele, aparecia a caixa "Erro de Script"
    *"Erro na linha 1: ''"* com `8002802B`, que nao cita o nome. Tambem colidiam `Application.vbs` e
    `StudioMain.vbs:StudioMain`. Em codigo que precise rodar nesses builds, escolha um nome de arquivo que o
    script nao use como nome global (ex.: `fase1.vbs` com `Sub StudioMain`); nome com hifen ou espaco
    (`meu-teste.vbs`) e seguro.
  - 🔴 **Em qualquer build, `Dim Application` no script sombreia o objeto global.** O script **roda**, mas
    `TypeName(Application)` da `Empty` e `Application.Exit 7` nao chega ao Studio: o processo sai com exit **1**.
    Nao declare variavel com o nome de um objeto global.
  - Diante de "exit 1 sem log", confira a sintaxe (`cscript`, abaixo) e, ate o 7.0.660, este conflito de nomes.
- **Conferir a sintaxe sem subir o Studio:** `cscript //nologo meu.vbs`. Um arquivo que so declara Subs e
  totalmente analisado e nada e executado — erro de sintaxe aparece com linha e coluna. Vale muito: um `.vbs`
  que nao compila faz o Studio sair com codigo 1 e **nenhum log**, o que parece defeito do produto.
- **Fora do `/SILENT`, falha antes da Sub aparece numa caixa** (>= **7.0.590**; antes o Studio saia
  mudo). Medido em Power x64 7.0.618, com controle no 7.0.586:

  | falha | caixa / codigo |
  |---|---|
  | arquivo nao encontrado / caminho invalido / acesso negado (ACL) | mensagens proprias, `80070002` / `80070003` / `80070005` |
  | arquivo com lock exclusivo | mensagem generica de leitura + `80070020` |
  | Sub/Function de entrada com parametro | *"nao pode exigir argumentos"* + `800A01C2` |
  | nome nao executavel (`Dim`/`Const`) | generica *"chamar a Sub"* + `80070057` |
  | Sub inexistente | *"Sub nao encontrada"* (sem linha de codigo) |
  | nome do arquivo = nome global do script (so ate o 7.0.660) | "Erro de Script" *"Erro na linha 1: ''"* + `8002802B` |

  A caixa **"Erro de Script"** do motor sai **uma vez so** e traz *"Codigo de erro %08X"*; o simbolo continua no
  log. Isso vale tambem no Viewer. Sob `/SILENT` nenhuma dessas caixas aparece e quem reporta e o exit code.
- **`On Error Resume Next` e POR PROCEDIMENTO** no VBScript: um `Sub` auxiliar sem o seu propaga o erro e
  aborta a chamada inteira, em silencio. E ler `Err.Number` depois de outra chamada ja o zerou — capture o
  erro na **mesma linha** da operacao.

**Invocacao headless.** `E3Studio.exe` e GUI, entao o CMD nao espera por ele:

```
start /wait "" "<Install>\Bin\E3Studio.exe" /SILENT /runscript "C:\t\meu.vbs:StudioMain"
```

Sem `start /wait` o `%ERRORLEVEL%` **nao reflete** o `Application.Exit`. Em PowerShell, o equivalente e
`Start-Process -Wait -PassThru` e ler o `.ExitCode`.

**Watchdog.** Ao dirigir o Studio de fora, nunca espere para sempre: use um timeout no wait e, se estourar,
mate o processo e **diga no log que foi o watchdog**. Um `/runscript` que abre uma caixa modal (ver secao 3)
fica esperando indefinidamente, e sem watchdog a espera vira "o teste ainda esta rodando".

**O que o `/SILENT` responde** (contrato completo a partir do **7.0.701**; incremental desde o 7.0.550):

- **Caixas inesperadas do E3** (Studio, banco, drivers, Power, Water, Telas, gráficos) não aparecem: aviso e erro vão
  para o log do E3. **Perguntas** recebem **Cancelar, Não ou Abortar, nunca "Sim"**; se a caixa define um botão padrão
  explícito, vale ele. O script que depende de um "Sim" tem de evitar a pergunta antes.
- **O que não foi salvo é descartado** sem perguntar (arquivos e modelo elétrico/hidráulico): chame `SaveAll`.
- **`.lib` que não abre:** os objetos entram com classe substituta (*dummy*), sem caixa e **sem erro ao script**. O log
  traz `Failed loading lib ... creating a dummy lib` e `... not found; dummy class created`, uma linha por classe:
  procure por elas antes de confiar no resultado.
- **`.lib` existente fora do Domínio:** a pergunta de incluir é respondida "Não" e nada é incluído (log `/SILENT:
  question suppressed (answered No)`). Inclua a biblioteca pelo script. Em builds anteriores (medido no 7.0.691) essa
  pergunta ainda **aparece** e o Studio fica esperando: inclua a biblioteca antes.
- **Perda da conexão com o E3Server durante o script:** o script é **abortado** na chamada que falha e o Studio sai com
  **exit 1** (log `Connection to E3Server lost during a /SILENT script: aborting the script`). Pelo menu com modo
  silencioso o script também é abortado, mas o Studio continua aberto. E3Server **suspenso** (não encerrado) não conta
  como perda de conexão: o Studio fica parado, e só o watchdog resolve.
- **A UI que o próprio script pede continua abrindo e bloqueia:** `MsgBox`/`MsgBoxEx`, `ShowFilePicker`, `CreateFile`
  com assistente, `Login`, `Logout(True)` e sincronismo do Power/Water com `Quiet:=False`.

**Saída do processo depois do script (Power e Water).** Desde o **7.0.711**, o Studio iniciado com `/runscript` (com ou
sem `/SILENT`) **não pré-carrega o CAD** e termina sempre. O CAD só é carregado quando o script usa `PowerConfig.CAD` ou
`WaterConfig.CAD`, por isso o primeiro uso demora um pouco mais. O Studio aberto normalmente continua pré-carregando.

🔴 **Em qualquer build, não confie só no fim do processo:** espere a saída com timeout. No Power e no Water **até o
7.0.710**, se o Studio não terminar em ~30–60 s depois do fim do script, encerre o processo (pelo PID do seu
`Start-Process -PassThru`). Leia o resultado do script por **arquivo/marcador** gravado pelo próprio script, não só
pelo exit code.

## 3. Superficie do `Application` em design-time

`IE3StudioApplication` herda `IApplicationBase` (de onde vem `ProductString`, `ProductVersion*`, `GetObject`,
`Trace`). Os **defaults da typelib** importam mais do que parece:

| Membro | Assinatura (defaults como na typelib) |
|---|---|
| `CreateDomain` | `(DomainPathName, AddStdLibs=False, IncludeOpenFiles=False)` — falha se ja houver Dominio aberto |
| `OpenDomain` | `(DomainPathName)` — falha se ja houver Dominio aberto |
| `CloseDomain` | `(SaveOption=0)` — **no-op com sucesso** se nao ha Dominio |
| `CreatePRJ` / `CreateLIB` | `(Nome)` |
| `CreateFile` | `(PRJName, ClassName, FileName="", Folder="", RunWizard=True, OpenView=True)` |
| `ListFiles` | `(FileClass="", Domain="")` |
| `Verify` | `(OutputFile, ObjectLink="", FixQuestionsDefault=0)` -> numero de erros |
| `SaveAll` / `BlockUndo` | `()` — o `BlockUndo` vale ate os scripts terminarem. `SaveAll` so acusa falha de gravacao a partir do **7.0.631**: ver abaixo |
| `SetScriptProgress` / `BlockScriptWindow` | `(Text)` / `()` — a janela de scripts em execucao e o **Abortar**; ver secao 8. Build sem a API (ate o 7.0.617) e o Viewer respondem `438` |
| `Exit` | `(ReturnLevel=0, SaveOption=0, DomainOption=0)` |
| `User` (propget) | login do usuario corrente (**nao** o FullName) |
| `ProductLanguageId` (propget) | idioma do produto instalado: 1046 PTB, 1033 ENU, 11274 ESN. >= **7.0.711**, tambem no Viewer e no E3Run; ver [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) |
| `OpenFile`, `InsertResource`, `RenameResource`, `DeleteResource`, `RenameFile`, `GetElipseX`, `RegisterLibraries`, `LoadReport` | ver secao 4 |
| `DefragVolume` | `(Volume, [SizeBefore], [SizeAfter])` — desfragmenta PRJ/LIB/PKG **aberto** no Studio (>= **7.0.633**); out-params `VT_R8`; ver secao 4 |
| `LoginUser`, `Logout`, `Login` | ver secao 5 |

**`CreateFile` abre UI por default.** `RunWizard` e `OpenView` valem **`-1` (VARIANT_TRUE)** na typelib. Em
headless, chamar `CreateFile(prj, classe, nome)` sem os dois ultimos argumentos **roda o wizard e abre a
view** — que e UI e deixa o `/runscript` esperando. Passe sempre `..., "", False, False` num script sem interacao.
Essa e a causa mais comum de "meu script headless parou".

**`SaveAll` e falha de gravacao (a partir do 7.0.631; medido no Power x64 7.0.640).** Do 7.0.542 ao 7.0.630 o
`SaveAll` devolve **sempre `Err=0`**, mesmo quando um arquivo e recusado: a alteracao se perde sem aviso. Nesses
builds a unica via de detectar e `obj.Save()` arquivo a arquivo (devolve `False`) ou `Exit 0, 1, -1`. A partir
do 7.0.631 o `Err.Number` traz o HRESULT **da causa** e o `Err.Description` traz "Falha ao salvar as
alteracoes.": `.prj` somente-leitura = `&H80030005` (STG_E_ACCESSDENIED); arquivo gravado antes por outra
sessao do Studio = `&H80070057` (E_INVALIDARG). Com duas recusas vale a **primeira** (os volumes sao gravados
na ordem do Dominio); os outros `.prj` continuam sendo gravados; a pendencia recusada continua pendente e um
`SaveAll` posterior grava. Sem pendencias ou sem Dominio: `Err=0`. Capture o `Err` logo apos o `SaveAll`.

**`Exit(ReturnLevel, SaveOption, DomainOption)`**:

- `SaveOption`: **0** falha se houver pendencias · **1** salva tudo · **-1** descarta e fecha sempre.
- `DomainOption`: **0** mantem o Dominio aberto so se estiver rodando · **1** forca parar e fechar · **-1**
  mantem aberto sempre.
- O `ReturnLevel` vira o **exit code do processo** — e como um script headless reporta veredito.
- `Exit` **aborta o script chamador**: nada depois dele executa. Deixe para a ultima linha, depois de gravar
  os seus logs.

`CloseDomain` usa os **mesmos** valores de `SaveOption`. `CloseDomain -1` e o jeito idempotente de garantir
"sem Dominio aberto" no inicio de um script: sem Dominio, ele nao reclama.

**O que o script do Studio NAO pode fazer com os objetos que o `GetObject` entrega.** Os dois limites abaixo
devolvem `0x8004F018` (`E3_E_NOT_ALLOWED`), entao confira o `Err` logo depois da chamada, mesmo dentro de
`On Error Resume Next`:

- **`Obj.Activate` / `Obj.Deactivate` (mudanca de contrato no 7.0.654).** Em script do Studio (CustomConfig,
  `/runscript`), a chamada e recusada com "Este metodo nao pode ser usado em scripts executados no Studio." e o
  objeto continua inativo. Vale para objetos de servidor, Telas e controles, inclusive os criados no proprio
  script — de DataServer e DBServer a IODriver, UaDriver, PowerConfig, Tela, XControl e Viewer. Ate o 7.0.653
  a chamada era aceita e o objeto passava a rodar dentro do Studio (tags mudando no editor, Tela animando no
  editor de Telas, scripts executando, arquivo de banco criado em disco). A ativacao do proprio Studio continua
  funcionando, porque nao passa por esses metodos: trabalhar online/offline dos drivers e Testar conexao/Gerar
  tabelas do DBServer. Para exercitar o objeto rodando, use o runtime (E3Run/Viewer).
- **Metodos do Viewer (a partir do 7.0.660).** Os metodos de `Application.GetObject("Viewer1")` que dependem do
  ambiente de execucao sao recusados com "Este metodo so pode ser usado em scripts executados no Viewer." —
  entre eles `DoModal`, `DoModalOp`, `GetFrame`, `Exit`, `IsWebViewer`,
  `GetFormulaUnitDataObj`/`GetFormulaValueDataObj`, `DownloadResource` e `LoadFormulaValuesQuiet`. Ate o
  7.0.659 essas chamadas nao eram recusadas e o resultado nao serve de sinal: `DoModal`/`DoModalOp` devolviam
  **2 sem abrir nada**, `Exit` **fechava o proprio Studio**, `GetFrame` abria uma janela dentro do Studio e os
  demais davam o generico "Class doesn't support Automation". Em qualquer build, nao chame metodos de runtime do
  Viewer em script do Studio. As propriedades de configuracao do Viewer (ex.: `InitialScreen`) continuam
  editaveis por script no Studio.

## 4. Volumes: PRJ, LIB e recursos

Um **volume** e um `.prj` (projeto) ou um `.lib` (biblioteca). Quase tudo que mexe em volume recebe o volume
como primeiro argumento, e ele aceita nome curto (`"MeuPrj"`) ou caminho.

**Para uma `.lib`, o volume EXIGE a extensao.** `CreateFile("C:\t\MinhaLib.lib", "Panel.XObject", ...)`
funciona; sem o `.lib` o Studio procura um **`.prj`** de mesmo nome e falha com *"O arquivo PRJ '...prj' e
invalido ou nao existe"* — mensagem que nao sugere a causa.

- **`CreateLIB(LibName)`** cria a `.lib` **e a adiciona ao Dominio**.
- **`OpenFile(FilePathName, AddToDomain=False)`** abre `.prj`/`.lib`/`.pkg` para edicao e **nao exige
  Dominio aberto**; um `.dom` e delegado ao `OpenDomain`. O **retorno diz se o volume foi REGISTRADO no
  Dominio** — ele pode abrir sem ser adicionado (ja estava la, ID duplicado). Logo: **julgue o sucesso pelo
  `Err`, e trate o retorno como informacao**, nao como criterio.
- **`RegisterLibraries(SaveOption)`** torna as classes das libs gravaveis do Dominio disponiveis na sessao.
  `0` falha se houver pendencias · `1` salva tudo e registra · `-1` registra o ultimo estado salvo. Por
  dentro ele **recarrega o TypeLib do arquivo** — ele nao regenera nada.
- **`GetElipseX("Lib.Classe")` ou `"Classe"`** devolve a definicao para leitura/edicao. Uma definicao
  **recem-criada so resolve depois do register**: o fluxo e mexer nas defs -> `RegisterLibraries 1` ->
  usar/instanciar. Do 7.0.519 ao **7.0.710**, uma definicao criada precisa ainda de uma segunda gravacao da lib antes do
  register (ver [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md)).
- **Recursos** (`InsertResource` / `RenameResource` / `DeleteResource`): o `InsertResource` aceita **um
  arquivo qualquer**, nao so imagem, e devolve o nome do recurso relativo ao volume (serve para
  `IconPath`/`PictureFile`). `RenameResource` e `RenameFile` **sanitizam caractere invalido, truncam nome
  longo e resolvem colisao em silencio** — por isso devolvem o **nome final**: leia o retorno em vez de
  assumir que ficou o que voce pediu.
- **`LoadReport("Nome")`** carrega um `E3SectionReport` (a classe se chama exatamente `E3SectionReport`, sem
  prefixo de modulo). Um relatorio **nao** e alcancavel por `Application.GetObject` — tem acessor proprio.
- **`DefragVolume(Volume, [SizeBefore], [SizeAfter])`** (a partir do **7.0.633**; medido no Power
  7.0.647 x64 e x86) e o item **"Desfragmentar"** do menu de
  contexto do Organizer. O lote de *Ferramentas > Desfragmentar...* nao tem API: chame o metodo por arquivo.
  - Exige o arquivo **ABERTO** no Studio (pelo Dominio ou avulso por `OpenFile`), **nao** um Dominio. Fechado,
    da `&H80004005` *"O arquivo PRJ '...' e invalido ou nao existe"* **mesmo existindo no disco**.
  - Mesma regra de extensao: `DefragVolume "LibA"` procura `LibA.prj` e falha; use `"LibA.lib"`.
  - **Grava antes** as pendencias do alvo; com alvo LIB, grava tambem os outros arquivos (inclusive a Tela que
    instancia o XControl da lib). Se a gravacao falha: `&H80030005` *"Falha ao salvar as alteracoes. O arquivo
    '...' nao foi desfragmentado."* e o arquivo fica intacto. Se a desfragmentacao em si falha (arquivo preso
    por outro processo): `&H80070020` *"Nao foi possivel desfragmentar o arquivo '...'"*.
  - Out-params (`VT_R8`, tamanho em bytes) batem com o disco; na falha voltam **`Empty`**. Arquivo ja
    compactado: `Err=0` e `SizeBefore = SizeAfter`.
  - PRJ protegido por senha desfragmenta (aberto avulso, sem pedir senha) e a protecao continua.
  - **Lib sem classe, lib com classe mas nao registrada, e pacote que contem uma lib assim** desfragmentam a
    partir do **7.0.672** -- pelo metodo, pelo menu do Organizer e pelo lote de *Ferramentas*. A lib nao
    registrada **continua** nao registrada depois (desfragmentar nao registra). Ate o **7.0.671** os tres
    caminhos davam `&H80004005` *"Nao foi possivel desfragmentar o arquivo"* com o arquivo intacto, e o lote
    de *Ferramentas* fechava sozinho, sem mensagem e sem desfragmentar nada: nesses builds, registre a lib
    antes de desfragmentar.
  - Uma copia da lib com o **mesmo LIBID** aberta de outro arquivo: a partir do 7.0.672, desfragmentar uma
    **nao** descarrega a outra (antes, descarregava a lib do Dominio). Com o Dominio **rodando**, lib
    carregada no E3Run da `&H80070020` (acesso exclusivo) e fica intacta; o Dominio segue rodando.
  - Chamado do **script da CLASSE de um ElipseX** (CustomConfig/Constructor) sobre a propria lib, ou junto
    com `DeleteFile`/`CloseDomain` que destroem a instancia: ate o 7.0.641, faca isso pelo `/runscript` ou
    pelo script da Tela, nunca pelo script da classe; a partir do **7.0.642** o chamador retoma e a operacao
    e feita. Ver `elipse-elipsex-xcontrol`.

## 5. Login, Logout e o usuario corrente

- **`LoginUser(Usuario, Senha, [OpStatus], [WarnDaysToExpire])`** autentica **sem abrir dialogo** e devolve
  True/False. Os dois ultimos sao de saida e opcionais — o `OpStatus` diz *por que* falhou.
- **`Logout(ShowMessage=False)`**: a mensagem de sucesso segue esse parametro e **apareceria mesmo em
  `/SILENT`**. Em headless passe `False`.
- **`Login()` abre o dialogo de logon do Studio — de proposito, e o `/SILENT` NAO o suprime.** O `/SILENT`
  cala os modais **internos** do E3; UI que o **proprio script pediu** continua aparecendo (mesma logica do
  `ShowFilePicker`). Pior: o dialogo fica num laco que so termina com interacao humana, entao em headless
  **fica esperando para sempre**. Ha uma guarda util: **sem Dominio aberto** o metodo devolve `False` sem abrir nada.
  Se precisar exercita-lo num teste, feche o Dominio antes e **so chame se o `CloseDomain` confirmou** —
  assim o pior caso e pular o cenario, nao pendurar a automacao.
- **`Application.User`** devolve o **login** do usuario corrente, vazio quando ninguem esta logado.

Criar usuarios/grupos **nao esta aqui**: e runtime, via `[?Server].Security` — ver
`elipse-security-users-groups`.

## 6. Quando nao ha API: dirigir a GUI

Alguns pontos do Studio so existem na interface. Dirigir GUI e legitimo, mas e o terreno onde uma automacao
**mede o nada e reporta sucesso**.

**Ordem de preferencia — desca de camada so quando a de cima nao alcanca:**

| camada | como | exige foreground/sessao ativa? |
|---|---|---|
| 1. Sem GUI | `/runscript` + `Application` (secoes 1-4): cria/abre o Dominio, objetos, links, scripts | nao |
| 2. Mensagem Win32 | `PostMessage`/`SendMessage` ao HWND certo: `WM_COMMAND` com id de comando, `WM_SETTEXT`/`WM_GETTEXT`, `TVM_*`/`LVM_*`, MSAA | nao (roda com o Studio em segundo plano) |
| 3. Input fisico | `keybd_event`, `SetCursorPos` + `mouse_event` na coordenada REAL lida na hora | sim |

A camada 1 monta a massa; a 2 aciona e le a interface; a 3 fica para o que o Studio decide pelo cursor
real (duplo-clique que abre Tela, menu de contexto do Organizer, submenu, arrastar-e-soltar OLE) e para o
teste cujo objeto **e** a interacao. Um robo que so usa a camada 3 funciona, mas depende de foco, idioma e
resolucao, e cada uma dessas vira falsa falha numa automacao desassistida.

As regras abaixo vem, todas, de erro real:

1. **Use o Studio x64** (`<Install>\Bin\E3Studio.exe`, nao `Bin32`). Automacao que le a arvore com
   `TVM_GETITEMW` monta `TVITEMW` com layout x64; contra o x86 o texto volta **vazio, sem erro**, e a
   automacao clica no vazio. Sintoma traicoeiro: a contagem de nos responde certo, mas nenhuma busca acha
   nada. O **App Paths** aponta para o `Bin32` — nao confie nele para escolher o executavel.
2. **Confirme o foreground, e aborte se nao conseguir.** `SetForegroundWindow` **falha em silencio**; o
   teclado e o clique sao globais e vao para a janela de cima. Faca um laco de tentativas comparando
   `GetForegroundWindow()` com o frame e **pare o teste** se nao confirmar — medido: o Studio so veio para
   frente na **terceira** tentativa. Feche antes os popups de menu remanescentes do processo.
3. **Espere o menu de contexto POPULAR.** O popup nasce antes de ter todos os itens; lido cedo devolve 3
   de 11 — e um menu parcial e **identico** ao menu da area vazia da arvore, entao o codigo conclui "cliquei
   fora do no" com o no certo debaixo do cursor. Espere a contagem de itens **estabilizar** em duas amostras.
4. **Ler uma GRADE do Studio por `LVM_*` exige tres cuidados.** (a) **Nem toda grade e do E3**: a janela do
   Studio tambem tem `CListCtrl` comuns; escolha o alvo **pelo CONTEUDO** (a grade que tem o proprio objeto
   na 1a linha), **nunca** "a maior visivel" — com varios editores no MDI a maior visivel e a do objeto
   ANTERIOR, e a automacao mede a grade errada e da como certo. (b) O layout de `LVITEMW` **depende da bitness
   do processo alvo**: x64 tem `pszText` em 24 e `cchTextMax` em 32 (struct de 88), x86 em 20 e 24 (struct
   de 60). Com o layout trocado a mensagem escreve nos campos errados, **nada e exercitado**, e o "nao
   reproduziu" e artefato do script. (c) Use **`SendMessageTimeout` com `SMTO_ABORTIFHUNG`** — uma grade que
   pendura a thread do Studio penduraria a automacao junto, sem log.

   🔴 **Ate o build 7.0.618, mande `iSubItem` SO DENTRO DA FAIXA de colunas.**
   A partir do **7.0.619**, a coluna
   inexistente volta a **responder, retornar 0 e devolver texto vazio**, como um `SysListView32` comum;
   idem indice negativo e linha inexistente. Em build anterior, nao faca sweep de colunas fora da
   faixa. *(Medido em Elipse Power x64 7.0.622, 2026-09-21.)*

5. **Prefira o COMANDO ao atalho de teclado.** Um `WM_COMMAND` com o id do comando, postado no frame, nao
   depende de quem esta com o foco; o atalho depende, e falha em silencio. Ids medidos no 7.0.622: **`ID_FILE_SAVEALL` = 9807** (Salvar Tudo, "Salva todos os
   projetos"), **`ID_TOOLS_CREATEPACKAGE` = 9920** (Criar Pacote de Bibliotecas), **`ID_TOOLS_REPORTVERSION`
   = 9841** (Relatorio de Versoes) e `ID_ADDTOQUICKACCESS` = 9924. Exemplo:
   mandando `Ctrl+Shift+S` pelo teclado, so **uma** de duas Pastas irmas modificadas era gravada -- o
   sintoma parece defeito do produto mas e falha do robo de interface. Com o comando 9807, as duas vao.
6. **A janela "Propriedades" e o caminho para o que nao tem API.** Titulo `Propriedades de '<nome>' (<Tipo>)`
   (`Folder` / `Project` / `Library` / `Package`), classe `#32770` top-level. Campos por id: **1007 =
   Documentacao (DocString)**, 1008 = Versao, 1009 = Formato. **`WM_SETTEXT` sozinho NAO grava**: sem a
   notificacao **`EN_CHANGE`** (`WM_COMMAND` com `HIWORD=0x0300` e o id do edit, mandada ao PAI do controle)
   a pagina do property sheet nao se da por modificada e o OK **descarta** o texto -- a releitura volta
   vazia, e parece defeito do produto. Abra a janela por **clique no rotulo do menu de contexto**, nao por
   `VK_APPS`: inserir um objeto **abre o editor dele** e rouba o foco do teclado.
7. **Gestos do Organizer, medidos.** *Renomear* poe a arvore em edicao in-place num `Edit` filho dela (o
   texto entra por `WM_SETTEXT` + Enter). *Excluir* abre "Confirmar Exclusao de Objeto", que traz **IDYES=6
   / IDNO=7** -- um fechador de modais que clica 1/2 **cancela** a operacao. *Inserir* abre um submenu
   **owner-drawn**, com todos os itens de string vazia: navega-se por setas ate a **posicao real** do item
   no menu pai (contada entre os nao-separadores, que muda com o estado do no), `Right`, `Down`, `Enter`.
8. **Grade que nao fala UIAutomation.** O `SysListView32` do Relatorio de Versoes devolve apenas dois `Pane`
   por UIA; o conteudo sai por **`LVM_GETITEMTEXT` com buffer alocado DENTRO do processo alvo**
   (`VirtualAllocEx` + `WriteProcessMemory` + `ReadProcessMemory`). Vale a regra de bitness do item 4(b).
9. **Como conferir "salvou" e "esta modificado".** O **`*`** no rotulo do no = modificado e nao salvo. Para
   PRJ, o texto gravado aparece como **UTF-16 nos bytes do `.prj`** -- procurar a marca ali separa "nao
   salvou" de "nao perdeu" sem API nenhuma. **Isso NAO vale para LIB e PKG**: la o DocString persiste sem
   aparecer nos bytes, e o teste tem de ser fechar o Dominio e reabrir. E **parar o Studio nao descarrega o
   Dominio** -- quem o segura e o E3Server; sem `E3Admin /Close` a releitura vem da memoria do servidor e o
   item passa sem ter tocado no disco.

   **Titulo da janela como oraculo de "qual Dominio esta aberto".** O titulo traz `- [<Dominio>.dom]` e, com
   um editor ativo, `- [<Editor>]`. A partir do **7.0.660** ele acompanha tambem a troca de Dominio feita
   **por fora** do Studio (E3 Admin `/Start`, `/Close`, `/Stop`): mostra o caminho novo, mantem o nome do
   editor e perde o `[x.dom]` quando o Dominio e fechado. Ate o 7.0.659 o titulo nao acompanha essa troca
   (o Organizer ja mostra o Dominio novo); nesses builds use o Organizer, ou o Dominio carregado no E3Server,
   como oraculo.
10. **Cada cenario com fixture e Studio novos.** Rodar um cenario sobre o PRJ que outro deixou produz um
   sintoma que parece defeito do produto (uma Pasta que nunca chega ao arquivo, com o `*` sumindo); isolado,
   o mesmo item passa. Antes de culpar o produto, **rode o item sozinho**.
11. **Sessao de console ATIVA e pre-requisito.** Com a sessao em `Disc` (RDP desconectado, tela bloqueada)
   `GetForegroundWindow()` devolve **0** e o gesto nao pode ser medido: a automacao deve **abortar** (falha de
   ambiente), nunca acusar o produto -- "nao deu para medir" nao e "o produto falhou".
12. **Ache janelas por PID, nao pelo desktop.** `EnumWindows` + `GetWindowThreadProcessId` filtrando o
   processo do Studio. Varrer a arvore UIA a partir da raiz e lento e casa janelas parecidas de OUTROS
   processos; clicar numa delas mede o vazio. Modais do Studio sao `#32770` do mesmo PID.
13. **Leia texto de outro processo com `WM_GETTEXT`, nunca `GetWindowText`.** Para controle filho de outro
   processo o `GetWindowText` devolve **vazio, sem erro** (por desenho do Windows) -- o campo esta
   preenchido e a automacao conclui que nao esta. `SendMessage(WM_GETTEXT)` faz o marshalling.
14. **Dialogo MFC se responde por mensagem, nao por UIA.** Visto de fora, o OK de caixas do Studio aparece
   por UIA como `Pane` **sem** `InvokePattern`, e clique/Enter nem sempre fecham. O caminho estavel e
   `PostMessage(hDlg, WM_COMMAND, IDOK, 0)` com guarda de que a caixa sumiu (`IsWindow` falso). 🔴 Na
   **caixa de mensagem so com OK** do E3 o botao e o **id 2 (IDCANCEL)**: `WM_COMMAND 1` e ignorado.
   🔴 `BM_CLICK` por **`PostMessage`**, nunca `SendMessage`: se o handler abrir outra caixa, o
   `SendMessage` prende a automacao dentro da window proc.
   🔴 **Nunca ache o botao pelo TEXTO.** O idioma do rotulo depende do caminho da caixa: as desenhadas pelo
   proprio Studio (estilo BCG) mostram Sim/Nao/Cancelar no idioma do **Studio** a partir do **7.0.658** (ate o
   7.0.657, no idioma do **Windows**: "Yes"/"No" num Windows en-US com Studio PTB); as caixas padrao do Windows
   (ex. "O Dominio atual esta sendo fechado...") **continuam** no idioma do Windows. Use os ids (IDYES=6,
   IDNO=7, IDCANCEL=2).
15. **O menu principal NAO e `#32768`.** E um popup proprio do BCG, sem `HMENU` (`GetMenu`=0); procurar o
   popup nao acha nada. Os ids de comando saem do proprio binario: `LoadLibraryEx(DATAFILE)` + `RT_MENU`
   (e `RT_ACCELERATOR` para os atalhos) num `HMENU` seu -- nao desatualiza, porque e o build sob teste.
   Depois e `WM_COMMAND` postado no frame (item 5). Abas de editor (`BCGPTabWnd`, owner-drawn) trocam por
   **MSAA `accDoDefaultAction(indice)`**; o clique na coordenada da aba deixou de ativar no 7.0.640.
16. **Organizer: carregar, depois filtrar.** (a) Num Dominio recem-aberto os nos de servidor/Tela declaram
   **zero filhos** ate *Carregar Todos os Objetos* (menu de contexto do no do Dominio) -- nenhum expandir
   revela nada antes disso. (b) Para chegar a um no, use o **Filtrar... (Ctrl+K)** e digite o nome **tecla a
   tecla** (colar ou `WM_SETTEXT` nao expandem a arvore); confirme antes que o foco esta no `Edit` do
   filtro -- com o foco na arvore, digitar **renomeia** o no. O atalho e **Ctrl+K** a
   partir do **7.0.688** (o texto de ajuda mostra "Filtrar... (Ctrl+K)") e **Ctrl+E** ate o 7.0.687; automacao que
   precisa rodar nos dois builds tenta os dois. O Ctrl+K leva o foco ao filtro vindo tambem da Galeria, do designer
   do Relatorio de Secao e do editor de scripts; **no editor de scripts o Ctrl+E continua sendo o Pick "Executar
   aplicacao"**. (c) Com o filtro ativo o Organizer exibe
   **outra** `SysTreeView32` e esconde a original: leia a que estiver `IsWindowVisible`. (d) Os `HTREEITEM`
   ficam invalidos a cada alteracao da arvore -- re-resolva antes de cada gesto. (e) Comportamento do filtro
   (medido no 7.0.690): o filtro so acha objetos **ja carregados** (desenho; carregue antes, item (a)); um **ESC**
   durante o "Filtrando..." cancela e limpa, e com o filtro montado tambem limpa; *Mostrar no Organizer* limpa o
   filtro e seleciona o objeto; trocar de Dominio ou fechar o Studio com filtro nao espera as visoes descartadas
   (sao esvaziadas em segundo plano). Em Dominio muito grande o "Filtrando..." leva segundos para aparecer e a
   filtragem dezenas de segundos -- espere o status sumir antes de ler a arvore. (f) Lote do Organizer
   (*Carregar/Mostrar/Salvar/Fechar Todos*, *Abrir Editores de Todos*) com o Dominio **fechado ou trocado por fora**
   (`E3Admin /Close`, `/Start` de outro, outro Studio): ate o **7.0.695**, nao feche nem troque o Dominio por fora
   enquanto o lote roda. **>= 7.0.696:** os eventos do servidor sao adiados ate o lote terminar;
   *Carregar*/*Mostrar*/*Abrir Editores* **param** no arquivo atual quando o Dominio fecha ou troca, *Salvar*/*Fechar
   Todos* **vao ate o fim** (nao perdem alteracoes), `/Refresh` deixa o lote terminar, e a perda do E3Server mostra "A
   conexao com o servidor foi perdida!" **uma vez**, depois de a janela de progresso fechar.
   (g) Ate o **7.0.707**, feche a janela de opcoes do Dominio (E3 Admin da bandeja) antes de chamar `E3Admin /Close`.
17. **Menu de contexto do Organizer: cursor real no no.** O Organizer escolhe o menu por `GetCursorPos`, nao
   pelo `lParam`: sem `SetCursorPos` sobre o no (rect por `TVM_GETITEMRECT` + `ClientToScreen`) vem o menu da
   area vazia (Procurar/Substituir/Verificacao). O rotulo de cada item sai por `MN_GETHMENU` +
   `GetMenuItemInfoW(MIIM_DATA)` lendo a memoria do processo (`GetMenuStringW` volta vazio, owner-drawn).
   Item que abre **submenu** so executa com **hover antes do clique** (~600 ms); setas e clique direto abrem
   o submenu e nao executam.
18. **Nunca clique em coordenada CALCULADA.** Ponto obtido por calibracao/geometria (centro estimado de
   objeto, offset fixo) ja produziu FAIL publicado que nao existia: a geometria mudou e o clique caiu fora.
   Use a coordenada lida na hora do proprio controle e tenha um **controle positivo** -- o mesmo gesto num
   alvo que sabidamente responde -- antes de afirmar que algo "nao abre".
19. **Feche dialogos como o operador fecha quando o proximo passo depende disso.** `WM_CLOSE` postado sem
   devolver o foco faz o `DoModal` seguinte nascer **sem owner**, e a janela abre em outra posicao --
   sintoma que so a automacao ve. Clique real no Cancelar + foco devolvido a janela do app.
20. **Editor de scripts ate o 7.0.654: rolagem e outlining enganam a verificacao visual.** Dois
   comportamentos desses builds (a partir do **7.0.655** nao ocorrem). (a) Ao trocar de evento com o script anterior rolado, o novo aparecia a partir
   da linha 2 (ou de 6 a 12, se o destino nao tinha blocos), com a barra no topo, e Ctrl+Home nao corrigia.
   (b) Com um bloco recolhido, editar perto dele fazia a barra vertical sumir e o fim do script ficar
   inacessivel. Num build anterior, uma automacao que julga pela linha visivel, por captura de tela ou pela
   barra de rolagem ve esses sintomas sem que o cenario dela tenha falhado: role o script ao topo antes de
   trocar de evento, ou desligue o Auto Outlining. Desde o 7.0.655 o script novo sempre comeca na linha 1, e
   ao voltar a um script longo ele tambem volta ao inicio.
21. **Procurar/Substituir ate o 7.0.678: nao digite no campo depois que a lista de historico fechar.** Os
   campos *Procurar por* e *Substituir por* tem lista de historico (a do *Substituir por* nasce de um
   *Substituir tudo*). Nesses builds, depois que a lista fecha -- por item, `Esc` ou clique fora --, alterar o
   texto do campo, tirar o foco dele ou fechar o Studio podia encerrar o Studio de forma intermitente. Numa
   automacao que dirige o painel nesses builds, digite o termo sem abrir a lista. A partir do **7.0.679** a
   lista pode ser usada livremente.
22. **Procurar/Substituir ate o 7.0.660: com o Organizer aberto, substitua o `Name` por ultimo.** Nesses
   builds, depois do **Substituir** (um a um) na linha do `Name`, as linhas seguintes do mesmo objeto
   (DocString, filhos de uma Tela, tags de uma pasta) falhavam com *"Substituicao Falhou: Nao foi possivel
   escrever ... no contexto da substituicao"*; o rename pelo F2 no Organizer fazia o mesmo. Use **Substituir
   tudo**, substitua as outras linhas **antes** do `Name`, ou refaca a busca depois do rename. A partir do
   **7.0.661** as outras linhas continuam validas. Apagar o objeto continua invalidando as linhas dele: o
   Substituir falha com mensagem e o Studio segue normal.
23. **Procurar/Substituir no Relatorio de Secao (a partir do 7.0.661).** A busca do Studio alcanca o conteudo
   dos Relatorios de Secao: propriedades de secoes e controles (Name, Text, DataField, Hyperlink e as demais da
   grade), associacoes e as linhas do script VB.NET. Clicar num resultado abre o editor e seleciona o controle
   (ou vai para a aba de Script). "Propriedades" inclui o `Name`; "Apenas nomes" so restringe a ele, como nas
   Telas. Substituir tudo que renomeia um controle tambem troca as outras propriedades dele. Limites: o Ctrl+Z
   do editor do relatorio **nao** desfaz a substituicao (para desfazer, substitua de volta ou feche o relatorio
   sem salvar); o contador conta por propriedade ou linha de script, nao por ocorrencia; a substituicao com
   regex nao aceita grupos (`$1`/`\1`) e "Palavra inteira" trata `_` como separador (motor geral, igual nas
   Telas). O relatorio usa o mesmo motor do PowerCAD/WaterCAD (item 24), que so ve as propriedades expostas na
   grade: pode achar **menos** que o 7.0.554.
24. **Procurar/Substituir no modelador eletrico (Power) e hidraulico (Water) (a partir do 7.0.658).** Marque
   *Incluir conteudo do modelador eletrico* (Power) ou *...hidraulico* (Water) no Avancado do painel (a opcao
   so aparece com o produto). A busca alcanca os elementos do modelo: texto, numero, cor (pelo tipo
   `ECO_COLOR`), booleano, enum, o `ID` do elemento (somente leitura: aparece e navega, nao substitui) e as
   referencias pelo **nome** do elemento referenciado (Power: `Substation`, `SourceBreaker`, `Cable`,
   `ItemType`; Water: `ItemType`). Substituir por um nome valido do combo grava a referencia; invalido da X
   vermelho e mantem o valor. Arrays de referencia ficam de fora. A localizacao mostra o caminho ate o
   elemento, com o dono dos terminais (ex.: `SE1_ALX.[B1-B2].Terminal1`, `SIS1.BOMBA1.2`); partes com mais de
   50 caracteres saem abreviadas no meio, entre colchetes. Fora da busca: Editor de Cabos, editor de itens
   genericos e as Visualizacoes esquematicas (nada de dentro delas aparece nem e alterado). No painel,
   Alt+G = *Agregar resultados* (antes *Acrescentar resultados*). Alt+E = a opcao do modelador visivel:
   **>= 7.0.689** o 1o Alt+E marca e o 2o desmarca; de **7.0.658 a 7.0.688** o Alt+E so move o foco e nao marca a
   opcao: marque-a com o mouse, ou com Tab ate ela e Espaco. Com Power **e** Water habilitados na mesma maquina, os
   dois checkboxes tem a mesma letra e o Alt+E alterna o foco.
25. **Procurar/Substituir ate o 7.0.689: nao mexa na janela de resultados durante uma busca.** Nesses builds, nao
   remova o grupo da busca em andamento (tecla `Delete` com o grupo selecionado, ou o botao Excluir) e espere a busca
   terminar antes de mandar qualquer tecla para a janela de resultados. A busca bombeia a fila de mensagens, entao
   teclas que ja estavam na fila (ex.: um `SendKeys` que limpa o filtro da grade, atrasado por uma filtragem de
   dezenas de milhares de linhas) chegam a grade no meio da busca. **>= 7.0.690:** a toolbar e o `Delete` da janela
   de resultados ficam bloqueados enquanto uma busca ou substituicao esta em andamento, e remover o grupo que ainda
   recebe resultados reabre o grupo.
26. **IntelliSense (autocompletar) no editor de scripts (>= 7.0.695) e nos campos de vinculo (>= 7.0.640): a lista
   intercepta teclas.** No **editor de scripts** a lista abre sozinha ao digitar `.` depois de um objeto e ao abrir as
   aspas de `Application.GetObject("`, `Item("` e `GetChildObject("`; `Ctrl+Espaco` reabre (com `me.Val` ela abre em
   `Value` e o trecho digitado e substituido; sem nada a sugerir, nao faz nada e nao insere espaco). Com a lista
   aberta, **Enter e Tab aceitam** o item e Esc fecha. Nos **campos de vinculo** (aba Associacoes, campos com "...",
   propriedades de vinculo da Lista de Propriedades) a lista abre no 1o caractere de um campo vazio, num `.` depois de
   um caminho e num `:` no inicio; **Tab** completa com o item destacado, **Enter so aceita item escolhido por seta ou
   clique** (senao confirma a celula), o 1o Esc fecha a lista e o 2o cancela a edicao. A lista de vinculo nao mostra
   metodos nem `GetObject`/`Item`/`GetChildObject`. Regras de nome: em `Item("...")` o nome entra **cru** (o ponto e o
   espaco sao do nome); em `GetObject`/`GetChildObject` o ponto **navega** e nome com espaco, ponto ou `?` entra entre
   colchetes (`[Pasta.Dados]`, `[?Server]`). `Application.` e `me.Application.` listam o lado do **arquivo** onde o
   objeto esta (Tela = Viewer; servidor de dados = servidor), nao o da classe. **Numa automacao que digita codigo ou
   caminho pelo teclado nesses editores**, a partir desses builds a lista pode trocar o texto no Enter/Tab: mande Esc
   antes, ou grave pela camada 1 (`AddScript`, `CreateLink`).

Ao sintetizar duplo-clique, **consulte `GetDoubleClickTime()`** em vez de fixar o intervalo: um par lento
demais vira dois cliques simples, e o sintoma (o alvo "nao abre") e igual ao de foreground perdido.

**Arvore do Organizer:** as raizes sao `Acesso Rapido`, `Dominio: <nome>` e `Explorer`. Sob o Dominio vem
`Configuracao`, `Bibliotecas de Objetos`, `Visualizacao` e `Objetos de Servidor` — e as definicoes ElipseX
ficam agrupadas **por tipo** (`XFolders` / `XObjects` / `XControls`), **nao** por arquivo de `.lib`.

## 7. Diagnostico

- **Script longo sem retorno:** a janela de "Scripts em Execucao" (secao 8) diz a origem, a
  Sub/linha corrente e o tempo decorrido, e **aborta o script pelo `Esc` ou pelo botao `Abortar`** sem
  matar o processo. Existe a partir do 7.0.618; contrato final da janela no 7.0.653.
- **`Application.Trace <texto>, True, True`** emite no ETW. Para conferir depois:
  `eeLogExport -s "<etl1;etl2>" -d <pasta> -qn` (saida de nome fixo `ProcessedEvents.log`). E
  **nunca** chame `eeLogExport -?`, que abre ajuda modal e deixa a automacao esperando.
- **A licenca em vigor** so se le com seguranca no ETL: a cada restart do E3Server sai um dump do modulo
  `LICENSER` (`Info I00191: License information: ...`) com o `Numero da Chave`. O sufixo `<Test Version>` do
  `ProductString` **nao** indica licenca de teste — e marcador de build beta e aparece ate em DEMO.
- **Verificar Dominio e "compilar todos" compilam o evento FUNDIDO (>= 7.0.702).** Os scripts/picks de um mesmo
  evento rodam como um `Sub` so. A partir do 7.0.702 o Verificar Dominio, o Alt+F7 (evento) e o Ctrl+Alt+F7 (objeto)
  compilam esse texto junto e apontam script/pick e linha; o duplo clique no erro abre o script certo. **Ate o
  7.0.701** cada pick e compilada sozinha: `Dim a` em duas picks passa e so falha ao ativar ("nome redefinido"), e um
  `If` numa pick com o `End If` em outra e acusado a toa. Em qualquer build:
  - o **F7** compila so o script selecionado, sem ver os outros;
  - `Sub` auxiliar repetida em duas picks nao da erro, mas so valem as do **1o** script (chamar uma `Sub` auxiliar
    declarada na 2a pick em diante passa na verificacao e da `Type mismatch` em execucao): declare as auxiliares no 1o;
  - o mesmo nome declarado fora da `Sub` em **eventos diferentes** do objeto so falha na ativacao;
  - bloco `If` dividido entre picks **mais** `Dim` repetido no mesmo evento: a verificacao aponta o bloco, que esta
    certo, e nao mostra o `Dim`.
- **Valor negativo no combo da Janela de Propriedades.** No Studio **x64** do 4.6.33 ao 7.0.699, escolher no combo um
  valor negativo (`AdviseType` = `-1 - atDefault`, `HiHiSeverity` = `-2 - asCritical`, `StudyInputSource` =
  `-1 - stNone`) nao tem efeito: nesses builds, de duplo clique no nome da propriedade ate chegar ao valor, ou atribua
  por script. A partir do **7.0.700** o combo aceita. O `SourceType` do DBServer recusa `-1 - stUnknown` por qualquer
  caminho, e isso nao e defeito.
- **A pasta dos `.etl` nao e fixa:** vem de
  `HKLM\SOFTWARE\Elipse Software\Logger\Storage\StorageFolder` mais uma subpasta com o nome do logger.
- **Nao identifique o produto pelo `ProductName` do `E3Studio.exe`**: ele diz "Elipse E3" mesmo no Power e no
  Water. Use o caminho da instalacao ou o `DisplayName` da chave de Uninstall.

## 8. A janela de "Scripts em Execucao" e o botao Abortar

**A janela e a API existem desde o 7.0.618** (sondagem propria de `SetScriptProgress`: o Power **7.0.617**
responde `438` e o **7.0.618** x64 responde `0`); o contrato da janela descrito aqui vale a partir do
**7.0.653** — ate o 7.0.652 um dialogo de Sync/Import aberto pelo script podia nascer **atras** da janela (ver
abaixo). **Ate o 7.0.617 nada disto existe:** um
script longo deixa o Studio com "(Nao Esta Respondendo)", sem retorno nenhum e sem como abortar, e a unica
forma de acompanhar o progresso e o proprio script gravar log em arquivo.

**O que a janela e.** Depois de **~2 s** de script rodando (script curto nunca pisca nada na tela), o Studio
mostra uma janela propria — thread e laco de mensagens proprios — com quatro linhas:

| Linha | Conteudo |
|---|---|
| origem | `Linha de comando: /runscript "<arquivo>" (Sub <nome>)`, `Objeto <caminho>, evento <nome>` ou `Script <arquivo>, procedimento <nome>` (um `CustomConfig` e **procedimento**, nao evento) |
| posicao atual | `Posicao atual: <script>, Sub <nome>, linha <n>` — lida da pilha do motor, entao funciona ate em laco aritmetico puro, sem chamada COM |
| tempo | `Inicio: <hh:mm:ss>   Decorrido: <m:ss>` — batido por um timer da thread da janela, continua contando com a thread principal ocupada |
| estado | o que o script informou por `SetScriptProgress`, ou `-` |

Ela aparece **tambem em `/SILENT`**, nunca espera interacao e se fecha sozinha ao fim do script; o titulo
acompanha o produto (`<Produto> Studio - Scripts em Execucao`). Com ela, a janela principal **deixa de ser
marcada como "(Nao Esta Respondendo)"**: o `QueryContinue` do motor de VBScript (~2 Hz) passa a bombear a
fila, descartando a entrada do usuario para o script nao ser reentrado.

🔑 **Da para ABORTAR o script pela janela — sem matar o processo.** E a resposta para "o script nao volta" ou
"esta demorando demais": antes disto so restava o Gerenciador de Tarefas, e ali se perde o Dominio aberto e
tudo o que o script ja tinha feito.

- **Botao `Abortar`, `Espaco`, `Enter` ou `Esc` abortam direto** (~0,3 s ate o script parar — o pedido e
  atendido no `QueryContinue` seguinte).
- **O gesto de FECHAR a janela pergunta antes**, dentro da propria janela — o "X", `Alt+F4`, `Ctrl+F4` e o
  `Fechar` do menu do sistema caem todos no mesmo caminho: a linha de estado vira "Clique em Abortar para
  confirmar." e o clique seguinte aborta. A pergunta **expira sozinha em 10 s**. **Nao existe fechar a janela sem decidir** — fechar deixando
  o script rodando devolveria o Studio ao estado cego que a janela veio resolver.
- **O script abortado mostra "Script Abortado"**, e nao mais a caixa `Erro de Script ... 80004004`. Em
  `/SILENT` essa caixa e suprimida (quem reporta e o exit code). O log registra os dois instantes:
  `cancel requested by the user` e `aborting the script`.
- A pergunta **nao e armada enquanto o script esta parado numa caixa dele** (`MsgBox`/`InputBox`): ali nao ha
  `QueryContinue` e o pedido nao teria como ser atendido — responda a caixa primeiro.
- **Dialogo aberto pelo script nasce POR CIMA da janela** (`MsgBox`, assistente do `CreateFile`, seletor de
  arquivo, caixas internas e os dialogos de `SyncDataObjects`/`ImportToScreen` com `Quiet=False`). Enquanto ele
  espera, a janela mostra *"O script esta aguardando resposta do usuario."* e o **`Abortar` fica desabilitado**;
  ao fechar o dialogo, volta a habilitar. ⚠️ **Ate o 7.0.652** os dialogos de Sync/Import podiam nascer
  **atras** da janela (no 7.0.647, os do 2o de dois syncs seguidos: sempre) e o script parecia parado — mova a
  janela antes de concluir que ele nao responde.
- **Barra de progresso nao e dialogo de resposta** (ex.: *"Sincronizando 'SE1'..."*): o `Abortar` continua
  habilitado, e a barra, cujo dono e o frame, fica **coberta** pela janela.
- 🔴 **Em teste automatizado isso muda o veredito de "sem resposta":** um Studio sem retorno pode estar apenas
  lento, e agora existe uma acao do usuario (abortar) que o produto registra no log.

**Alimentar a janela pelo proprio script** — `IE3StudioApplication`, DISPIDs `0x0022` e `0x0023`:

| Metodo | Contrato |
|---|---|
| `Application.SetScriptProgress(Text)` | escreve a linha de estado; `""` limpa (volta ao `-`). **Nao forca a janela a aparecer** — so guarda o texto; quando a janela nascer, nasce com o ultimo texto. Por isso um `CustomConfig` de 200 ms que informe progresso continua sem piscar nada na tela. |
| `Application.BlockScriptWindow()` | desliga a janela **ate o script MAIS EXTERNO terminar** (molde do `BlockUndo`: script aninhado herda). Fecha a janela mesmo que ela JA esteja na tela. Depois dele, `SetScriptProgress` e **no-op silencioso** (`Err=0`). **Recusa o bloqueio se ja ha cancelamento pendente**, para nao engolir um `Abortar` que o usuario acabou de pedir. |

`BlockScriptWindow` restaura o **comportamento antigo por completo**: sem janela, sem bombeamento da fila (o
Studio volta a poder ser marcado como "(Nao Esta Respondendo)" durante o script) e com a caixa do proprio
script voltando a ter o frame como dono. Serve a quem montou a propria interface de execucao de scripts. Como
o bloqueio nao sobrevive ao fim do script, quem quer o comportamento antigo **chama no inicio de cada ponto
de entrada**.

🔴 **Os dois metodos sao SO do Studio**, como o `BlockUndo()`: no Viewer e no servidor nao existe o que
alimentar nem o que desligar, e um script compartilhado entre design-time e runtime levanta **`438`** ali — o
mesmo `438` de um build sem essa API. **Sonde a capacidade UMA vez e degrade**, senao o script quebra em
toda instalacao que nao tem a API:

```vbscript
Dim gTemProg

Sub StudioMain
  gTemProg = TemProgresso()
  Prog "Etapa 1 de 5: lendo o CAD"
  ' ... trabalho ...
  Prog ""                         ' limpa a linha de estado
End Sub

Function TemProgresso()
  On Error Resume Next
  Application.SetScriptProgress ""
  TemProgresso = (Err.Number = 0)
  Err.Clear
End Function

Sub Prog(t)
  If gTemProg Then Application.SetScriptProgress t
End Sub
```

Num **evento** (`CustomConfig`, `Click`) nao se declara `Sub` — ali o gate vai inline, com `On Error Resume
Next` em volta da chamada. Ver `creating-scripts-by-scripts`.

🟢 **Padrao que funcionou bem:** chamar `Prog()` de dentro do helper que abre cada secao do script — cada
secao publica o seu nome sem espalhar codigo pelo arquivo. E exercitar o `BlockScriptWindow` **so no
encerramento**, senao ele apaga o progresso de tudo o que vem depois.

**Evento com mais de um script/pick (>= 7.0.702).** A `Posicao atual` e as mensagens de erro de script dizem **qual
script/pick** e a **linha que voce ve no editor**: na janela e na caixa, `Tela1_OnShow (script/pick 3)`; no log,
`Script error on '<objeto>_<evento>' pick N line L`. O numero e a posicao do item na lista do evento, contando tambem as
picks prontas ("Abrir Tela" em 1o conta como 1), e a linha 1 e o cabecalho da `Sub`. Evento com **um** script so: sem
numero. **Ate o 7.0.701** a linha e a do **texto mesclado** (as picks viram um unico `Sub` na ativacao) e pode nao
existir em nenhuma pick. A `Posicao atual` depende da `pdm.dll` (depurador de scripts da Microsoft) registrada na
maquina; sem ela a linha fica vazia.
