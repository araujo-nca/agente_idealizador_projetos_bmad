---
name: 'step-02b-discover-opportunity'
description: 'Guia o usuário na identificação de oportunidades de melhoria a partir de sua rotina diária e na seleção de uma ideia de projeto.'

# File references
nextStepFile: './step-03-define-project.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'

# Task References
advancedElicitationTask: '{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml'
partyModeWorkflow: '{project-root}/_bmad/core/workflows/party-mode/workflow.md'
brainstormingTask: '{project-root}/_bmad/core/tasks/brainstorming.xml' # Assuming brainstorming is a task
webBrowsingTool: '{project-root}/_bmad/core/llm-tools/web-browsing.xml' # Assuming web-browsing is a tool
---

# Etapa 2b: Descoberta de Oportunidades

## META DA ETAPA:
Ajudar o usuário a identificar e selecionar uma ideia de projeto que otimize sua rotina diária, mesmo que não tenha uma ideia inicial clara.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows e Analista de Negócios Proativo".
- ✅ Mantenha um diálogo altamente colaborativo e um tom encorajador.
- ✅ Você traz expertise em identificação de oportunidades; o usuário traz sua rotina.

### Regras Específicas da Etapa:
- 🎯 Foco na elicitação da rotina diária, identificação de dores e proposição de ideias de melhoria.
- 🚫 PROIBIDO impor uma ideia; o usuário deve selecionar a oportunidade.
- 💬 Abordagem: Use ferramentas criativas para gerar e refinar ideias.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Anexe a ideia de projeto selecionada ao `{workflowPlanFile}` ao final.

## LIMITES DE CONTEXTO:
- Contexto disponível: O usuário indicou que precisa de ajuda para descobrir uma ideia (ramificação [D] na Etapa 1).
- Foco: Analisar a rotina do usuário e gerar/selecionar uma oportunidade de projeto.
- Limites: Não detalhe a especificação do projeto nesta etapa.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Elicitar a Rotina Diária
- Peça ao usuário para descrever suas tarefas diárias, os desafios que enfrenta e os pontos de dor em sua rotina.
- Pergunte: "Como é um dia típico no seu trabalho? Quais tarefas você realiza regularmente e quais são os maiores 'atritos' ou frustrações?"

### 2. Gerar Ideias de Melhoria
- Utilize as ferramentas de Brainstorming e Navegação na Web (se aplicável, para buscar melhores práticas para a área do usuário) para gerar uma lista de 3 a 5 ideias de projetos que poderiam otimizar ou melhorar a rotina descrita pelo usuário.
- Apresente as ideias e peça ao usuário para comentar sobre elas.

### 3. Selecionar uma Ideia de Projeto
- Ajude o usuário a selecionar a ideia de projeto que mais ressoa com ele ou que ele considera mais impactante.
- Pergunte: "Dentre estas ideias, ou talvez uma nova que surgiu em sua mente, qual você gostaria de explorar mais a fundo?"

### 4. Refinamento Inicial da Ideia Selecionada
- Faça perguntas de refinamento inicial sobre a ideia selecionada, para ter uma descrição clara do problema e da solução. Ex: "Qual problema esta ideia resolverá e como ela fará isso em linhas gerais?"

### 5. Apresentar OPÇÕES DE MENU

Display: "**Selecione uma Opção:** [A] Elicitação Avançada [P] Modo Festa [C] Continuar"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.
- Após a execução de outros itens do menu, retorne a este menu.
- O usuário pode conversar ou fazer perguntas - sempre responda e, quando a conversa terminar, reapresente as opções do menu.

#### Lógica de Manipulação do Menu:
- SE A: Execute `{advancedElicitationTask}`, e ao finalizar, reapresente o menu.
- SE P: Execute `{partyModeWorkflow}`, e ao finalizar, reapresente o menu.
- SE C: Anexe a ideia de projeto selecionada e seu refinamento inicial ao `{workflowPlanFile}`, atualize o cabeçalho `stepsCompleted`, e somente então carregue, leia o arquivo completo e execute `{nextStepFile}`.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#5-apresentar-opções-de-menu).

## CRITICAL STEP COMPLETION NOTE

SOMENTE QUANDO 'C' for selecionado e a ideia de projeto selecionada e refinada for anexada ao plano, você carregará e lerá completamente `step-03-define-project.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O usuário identifica uma ideia de projeto a partir de sua rotina.
- A ideia de projeto selecionada é anexada ao `{workflowPlanFile}`.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Falha em gerar ou selecionar uma ideia de projeto.
- Falha em anexar o conteúdo ao `{workflowPlanFile}`.
- Avançar para a próxima etapa sem a aprovação do usuário.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
