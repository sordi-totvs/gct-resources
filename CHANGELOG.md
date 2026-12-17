# Changelog

Todas as mudanças relevantes deste projeto são registradas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o
versionamento segue [Semantic Versioning](https://semver.org/lang/pt-BR/).
As datas das versões publicadas usam o formato mensal `YYYY-MM`.

## [Não publicado]

### Adicionado
- Skill `gr-dt` (`ai-resources/gr/skills/gr-dt`): cria o Documento Técnico no TDN para produtos que não são Protheus, lendo os links de PR do Azure DevOps nos comentários da issue em vez de changesets do TFS. Baseada em `tdn-technical-doc-writer`.
- Pasta `ai-resources/gr/` para os recursos de IA de Gestão de Receitas (ainda sem
  skills ou agentes).
- `AGENTS.md`: seção "Harmonia com as skills do repositório engpro-ia", indicando
  que skills e agentes daqui devem funcionar em harmonia com as skills de
  `engpro-ia/agent-skills`.

- `AGENTS.md`: regra de limite de 1024 caracteres no campo `description` de skills
  (`skills/*/SKILL.md`) e de agentes (`agents/*.agent.md` e `agents/*.json`), com
  orientação para priorizar as frases de acionamento ao resumir.

### Modificado
- `gr-dt` 1.1.0: sem arquivo com os dados do TDN, passa a ler `gr/dt.instructions.md` do repositório `grr/instructions`; informa o usuário se não tiver acesso.
- Recursos de IA separados por domínio: skills e agentes existentes passaram de
  `ai-resources/skills` e `ai-resources/agents` para `ai-resources/gr-protheus/skills` e
  `ai-resources/gr-protheus/agents`. `README.md` (tabelas, estrutura e instruções de
  instalação) e `AGENTS.md` (estrutura e convenções) atualizados.
- `AGENTS.md`: a seção "Git e segurança" passa a exigir commit ao concluir um
  conjunto de alterações; tags, releases e publicações continuam exigindo pedido
  explícito.

- Descrições encurtadas para respeitar o limite de 1024 caracteres do Kiro, sem
  perder as frases de acionamento: `mario` (1.3.1), `gct-new-browse` (1.1.1),
  `advpl-tlpp-performance-analysis` (1.1.1) e `gct-pr-text` (1.0.1).
- Skill `mario` (1.3.0) e agente MARIO (`mario.agent.md` e `mario.json`): a
  verificação de branch deixa de exigir o nome `mario/{ISSUE}` e passa a aceitar
  qualquer nome de branch que contenha o código da issue, independentemente de
  prefixo. Quando o nome não contém o código da issue, o usuário é notificado e
  precisa aprovar explicitamente para o fluxo prosseguir. O estado da árvore (limpa
  ou suja) deixa de influenciar essa verificação. Reforçado que a skill não cria
  branch, não faz stash, descarte nem commit.

## [1.0.0] - 2026-10

### Adicionado
- Skill `gr-dt` (`ai-resources/gr/skills/gr-dt`): cria o Documento Técnico no TDN para produtos que não são Protheus, lendo os links de PR do Azure DevOps nos comentários da issue em vez de changesets do TFS. Baseada em `tdn-technical-doc-writer`.

- `CHANGELOG.md` na raiz do repositório, para registrar o histórico de mudanças.
- `AGENTS.md` com as instruções de agente deste repositório: escopo (repositório de
  skills, sem código de produto), idioma, estrutura, convenções de autoria de skills,
  precisão de conteúdo e manutenção de `README.md` e `CHANGELOG.md`.
- Skill `gct-sdd` — orquestra em paralelo a documentação de múltiplas issues do JIRA,
  criando `bug-spec.md` e `rca.md` em branches isoladas, uma por issue.
- Skill `gct-tests` — cria caso de teste de regressão (Kanoah / Adaptavist) e script
  AdvPR a partir de uma issue do módulo Gestão de Contratos (SIGAGCT).
- Skill `advpl-tlpp-performance-analysis` — análise comparativa de performance entre
  relatório legado (AdvPL/TLPP) e Smart View / TReports, a partir de LogProfiler e
  plano de execução da query do objeto de negócio.
- Skill `gct-pr-text` — redige o texto do Pull Request a partir das alterações da
  branch atual em relação à master, incluindo o resumo para check-in no TFS.
- Skill `mario` — conduz a resolução de uma issue de manutenção (bug) do Protheus em
  6 fases, executando refinamento de negócio, refinamento técnico e codificação com
  aprovação humana ao final de cada fase, gravando todos os artefatos em
  `.specs/mario/{ISSUE}` e delegando às skills `advpl-tlpp-sdd`, `gct-tests`,
  `tdn-technical-doc-writer` e `gct-pr-text`.
- Pasta `agents/` na raiz, novo tipo de recurso do repositório, com o agente
  `mario.agent.md` (identidade, fluxo das 6 fases e gates). A instalação é manual,
  por cópia para `.kiro/agents/` do repositório alvo, porque a extensão Dex
  sincroniza somente a pasta `skills`.
- `agents/mario.json` — versão em JSON do agente MARIO Agent, formato exigido pelo
  Kiro, equivalente ao `mario.agent.md` (campos `name` e `description` mais o corpo
  Markdown no campo `prompt`).
- Steering `mario-agent-sync` (em `.kiro/steering/`) instruindo a manter
  `mario.agent.md` e `mario.json` sempre sincronizados na mesma tarefa.
- Documento `docs/protheus-ia.excalidraw` com o fluxo de uso do Dex.
- Fluxo de apoio na skill `mario` (1.2.0), para issues de issuetype `Apoio` e
  `Apoio - Cliente`: 2 fases, cada uma com gate humano, sem alterar código-fonte.
  A fase 1 gera `support-request.md` (o que foi entendido, o que não foi entendido,
  dúvidas ao usuário e, só quando o código-fonte não basta, uma seção de testes a
  serem feitos no sistema); a fase 2 gera `support-response.md` (parecer técnico e
  a seção "Sugestão de resposta" em tom de e-mail corporativo pouco formal e
  amigável). Reference nova `references/flow-support.md`. As skills de bug não são
  bloqueantes neste fluxo, e o MARIO nunca publica a resposta no JIRA nem por
  e-mail.
- Skill `gct-new-browse` (1.1.0) — implementa ou faz code review minucioso da
  ativação do novo browse Smart X em rotinas legadas que usam a função `mBrowse` ou a
  classe `FWMBrowse`. A implementação não prossegue sem a rotina informada; o code
  review compara, por padrão, a branch atual com a branch principal do git e avalia
  regras comuns (NB) e específicas de cada tipo (MB para `mBrowse`, FB para
  `FWMBrowse`). References `references/mbrowse-smartx.md` e
  `references/fwmbrowse-smartx.md`, com as transcrições das páginas do TDN "mBrowse -
  Abertura do browse utilizando Smart X" e "FWMBrowse - Abertura do browse utilizando
  Smart X" (versão de 25/08/2026); a segunda resume o que é igual e o que difere
  entre os dois tipos.

### Modificado

- `README.md`: catálogo de skills e árvore de estrutura atualizados para incluir
  `advpl-tlpp-performance-analysis` e `gct-pr-text`.
- `README.md`: catálogo de skills, árvore de estrutura e exemplos de acionamento
  atualizados para incluir `gct-new-browse`.
- `README.md`: seção de agentes, skill `mario` no catálogo, pasta `agents/` na árvore
  de estrutura e instruções de instalação do agente.
- Skill `gct-pr-text` (1.1.0): a gravação do texto do PR em arquivo, quando pedida
  explicitamente, deixa de ser contrariada pela tabela de escopo e pelo checklist
  final — o arquivo passa a ser adicional à entrega no chat, não substituto dela.
- Agente renomeado de `MARIO` para `MARIO Agent` no `mario.agent.md` e no
  `mario.json`, para que o agente tenha nome distinto da skill `mario`. `README.md`
  atualizado (catálogo de agentes, árvore de estrutura e instalação).
- Skill `mario` (1.1.0): passa a ler as steerings do repositório alvo
  (`.kiro/steering/*.md`) no preflight, classificá-las por `inclusion` (antecipando
  as `fileMatch`), extrair as regras concretas para a nova seção "Steerings
  aplicáveis" do `mario.status.md` e repassá-las às skills delegadas (`gct-tests`,
  `advpl-tlpp-sdd`, `tdn-technical-doc-writer`) em bloco de regras que prevalece
  sobre os defaults delas. A declaração do `ancestor_id` no `technical-doc.md`
  passou a ser condicional: resolvido pela convenção quando uma steering o fixa, só
  pendência quando nenhuma steering resolve o valor.
- Skill `mario` (1.2.0): deixa de ser exclusiva de manutenção (bug) e passa a
  escolher entre dois fluxos pelo issuetype do JIRA, decidido no preflight (novo
  item "Seleção do fluxo"). As seis fases viraram o "fluxo de manutenção"; o
  preflight de skills bloqueantes, a branch de trabalho e as delegações passaram a
  ser explicitamente escopados a esse fluxo; o `mario.status.md` ganhou a linha
  `Fluxo` e a árvore de artefatos passou a listar os arquivos de cada fluxo. A
  `description` do frontmatter e os gatilhos foram ampliados para cobrir apoio.
- Agente MARIO Agent (`mario.agent.md` e `mario.json`) atualizado em paralelo à
  skill: `description`, tabela de fluxos, pré-requisitos, proibições e acionamento
  passam a refletir os dois fluxos.

### Corrigido

- Agente MARIO Agent (`mario.agent.md` e `mario.json`) não enxergava as ferramentas
  do MCP `advpl-tlpp-mcp-docs`, embora o servidor funcione no agente default. Como
  agente customizado, ele não herda os servidores do `mcp.json` sem declaração
  explícita. Adicionados os campos `includeMcpJson: true` e `tools: ["*"]` em ambos
  os formatos, mantendo a paridade. O auto-aprovar das tools do MCP continua vindo do
  bloco `autoApprove` do `mcp.json`, sem `allowedTools` no agente — esse campo fazia o
  Kiro deixar de listar o agente no IDE.
