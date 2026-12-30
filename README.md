# Skills Elipse E3 / Power / Water para IA

Pacote de **skills** (instruções especializadas) que ensinam ferramentas de IA, como o Claude, a
trabalhar com o **Elipse E3**, o **Elipse Power** e o **Elipse Water**: criar aplicações por script, configurar
objetos (tags, drivers, alarmes, histórico, telas, relatórios) e dirigir o E3 Studio.

As skills são texto (Markdown) e não precisam de acesso à rede da Elipse. O conteúdo está em
**português**, e os nomes de menus e janelas seguem a interface em português do produto.

## Ferramenta de IA

**As skills podem ser usadas em diferentes ferramentas de IA.** São arquivos de texto, no formato de skills do Claude
Code, onde são mais utilizadas. Em outras ferramentas, forneça o `SKILL.md` do assunto como instrução ou contexto.

O resultado pode variar conforme a ferramenta e o modelo. Seja qual for a IA, revise e teste o que ela gerar.

## Conteúdo do repositório

| Pasta / arquivo | Para quê |
|---|---|
| `skills/<nome>/SKILL.md` | As 33 skills, uma pasta por skill (formato do Claude Code). |
| `README.md` | Este arquivo. |

## Como instalar

### Claude Code (CLI, VS Code, JetBrains, app desktop na aba Code)
Baixe ou clone este repositório e copie as pastas de `skills/` para uma destas pastas:
- `%USERPROFILE%\.claude\skills\` — vale para todos os projetos do usuário;
- `<seu projeto>\.claude\skills\` — vale só para aquele projeto (e pode ir para o controle de versão).

Cada skill fica em `...\skills\<nome>\SKILL.md`. Abra uma sessão nova: o Claude Code carrega as skills
sozinho e escolhe qual usar pela descrição de cada uma.

### claude.ai e Claude Desktop (chat)
Em **Configurações > Capacidades > Skills**, envie um zip por skill:
compacte a pasta `skills\<nome>` inteira, para que o zip contenha `<nome>/SKILL.md`. Em planos
Team/Enterprise, o administrador pode publicar as skills para a organização inteira na área de
administração. A execução de código precisa estar habilitada na conta.

### API do Claude
Envie cada pasta pela Skills API (`/v1/skills`) e referencie as skills na requisição.

## Como a IA deve usar as skills

1. **Comece pela `elipse-hub`** quando o pedido for amplo ("criar uma aplicação", "por onde começo").
   Ela é o índice: aponta a skill especializada de cada assunto e traz as decisões de alto nível.
2. **Decida o produto primeiro.** E3, Power e Water são instalações diferentes (uma por máquina).
   Power e Water são o E3 mais o modelo elétrico/hidráulico (`elipse-power`, `elipse-water`).
3. **Prefira a automação total, nesta ordem:**
   1. **`/runscript` sem interface** — o próprio VBScript cria ou abre o Domínio, monta os objetos e
      salva, sem abrir o Studio (`elipse-project-installer`, `elipse-studio`);
   2. **VBScript no `CustomConfig`** de um objeto, com o Studio aberto (`creating-scripts-by-scripts`);
   3. **CSV** só como último recurso (`import-and-export-e3objects`).
4. **Respeite os passos manuais.** Algumas operações só existem na interface (ex.: "Gerar tabela" do
   histórico, as permissões detalhadas de usuários). As skills dizem quais são e o que fazer.
5. **Automação da interface do Studio:** se precisar dirigir a GUI (RPA), leia a seção 6 da
   `elipse-studio` antes. Ela explica as três camadas (script, mensagem Win32, input físico), quando
   usar cada uma e os erros que fazem um robô de interface reportar sucesso sem ter feito nada.

## Versão do produto

**Esta edição acompanha a versão 7.0** do Elipse E3, do Elipse Power e do Elipse Water.

- **As skills exigem a versão 7.0.** Recursos de automação como `/runscript`, `CreateDomain` e `OpenDomain` só
  existem a partir dela. Na 6.9 e anteriores, use o VBScript no `CustomConfig` ou o CSV, e vários comportamentos
  descritos aqui não se aplicam.

## Skills incluídas

**Ponto de partida**
| Skill | Do que trata |
|---|---|
| `elipse-hub` | Índice: qual skill usar para cada assunto e as decisões de alto nível. |

**Criar a aplicação por script**
| Skill | Do que trata |
|---|---|
| `elipse-project-installer` | Padrão para criar/instalar uma aplicação inteira por VBScript (`/runscript`, Domínio, idempotência). |
| `creating-scripts-by-scripts` | VBScript em eventos (`CustomConfig`, `Click`...), `AddScript`, associações (`CreateLink`). |
| `elipse-studio` | Dirigir o E3 Studio: linha de comando, objeto `Application` em design-time e automação da GUI. |
| `import-and-export-e3objects` | Importação/exportação em massa por CSV/INI (último recurso). |
| `elipse-debug-scripts` | Depurar VBScript: `Application.Trace`, logs `.etl`, erros comuns. |

**Produtos**
| Skill | Do que trata |
|---|---|
| `elipse-power` | Elipse Power: `PowerConfig`, modelo elétrico (CAD), sincronização e telas geradas. |
| `elipse-water` | Elipse Water: `WaterConfig`, modelo hidráulico (CAD), sincronização e telas geradas. |
| `elipse-model-explorer` | Janela PowerExplorer/WaterExplorer no Viewer. |

**Dados, comunicação e histórico**
| Skill | Do que trata |
|---|---|
| `elipse-tags-dataserver` | Servidor de Dados e tags (demo, internos, contadores, timers). |
| `elipse-io-drivers` | Drivers de comunicação (IODriver, OPC DA/UA), `ExtraConfig`, Modbus e Siemens. |
| `elipse-driver-opcua` | Cliente OPC UA (`UaDriver`) em detalhe. |
| `elipse-ua-server` | Servidor OPC UA do E3 (expor dados). |
| `elipse-dbserver` | Banco de Dados (Access, SQL Server, Oracle, PostgreSQL, MySQL). |
| `elipse-historian-hist` | Histórico (`Hist`) e Storage (`Historian`). |
| `elipse-e3query` | Consultas (`E3Query`) usadas por E3Browser e E3Chart. |
| `elipse-alarms` | Alarmes: configuração, áreas, fontes, E3Alarm, reconhecimento, shelving. |
| `elipse-hotstandby-remote-domains` | Redundância (Hot-Standby) e Domínios Remotos. |
| `elipse-server-runtime-info` | Informações do servidor em runtime (`[?Server]`). |
| `elipse-security-users-groups` | Usuários, grupos, login/logout. |

**Telas e controles**
| Skill | Do que trata |
|---|---|
| `elipse-screen-objects` | Telas e objetos de tela (texto, retângulo, tanque, animações), eventos. |
| `elipse-frame-viewer-setup` | Viewer, Quadros, Divisores e navegação entre telas. |
| `elipse-elipsex-xcontrol` | ElipseX em bibliotecas `.lib` (XControl, XObject, XProperties). |
| `elipse-msforms` | Controles de formulário (botão, caixa de texto, lista, árvore...): os nativos da 7.0 e os do Microsoft Forms. |
| `elipse-e2controls` | Controles ActiveX da família E2. |
| `elipse-e3chart` | Gráfico de tendência (E3Chart). |
| `elipse-e3browser` | Grade de consulta a banco (E3Browser). |
| `elipse-e3report` | Relatórios (E3SectionReport). |
| `elipse-symbol-factory` | Galeria de símbolos (Symbol Factory). |
| `elipse-highperformance` | Biblioteca HighPerformance (ISA-101). |
| `elipse-plantmodel` | Biblioteca PlantModel. |
| `elipse-xquery` | Consulta hierárquica (`XQuery`). |
| `elipse-color-units-reference` | Cores (BGR decimal), unidades de tela, fontes e dimensões. |
