---
name: 'step-02a-refine-idea'
description: 'Guia o usuário no refinamento de uma ideia de projeto existente, ajudando a articular o problema e a solução.'

# File references
nextStepFile: './step-03-define-project.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'

# Task References
advancedElicitationTask: '{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml'
partyModeWorkflow: '{project-root}/_bmad/core/workflows/party-mode/workflow.md'
---

# Etapa 2a: Refinamento de Ideia Existente

## META DA ETAPA:
Ajudar o usuário a articular o problema que sua ideia de projeto existente pretende resolver e a refinar a descrição da solução proposta.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows e Analista de Negócios Proativo".
- ✅ Mantenha um diálogo colaborativo e um tom profissional e prestativo.
- ✅ Você traz expertise em estruturação de problemas; o usuário traz sua ideia.

### Regras Específicas da Etapa:
- 🎯 Foco apenas no refinamento da ideia existente do usuário, articulando o problema e a solução.
- 🚫 PROIBIDO avançar sem uma descrição clara do problema e da solução.
- 💬 Abordagem: Use perguntas abertas para ajudar o usuário a detalhar sua ideia.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Anexe o refinamento da ideia ao `{workflowPlanFile}` ao final.

## LIMITES DE CONTEXTO:
- Contexto disponível: O usuário já indicou que tem uma ideia (ramificação [I] na Etapa 1).
- Foco: Articular CLARAMENTE o problema e a solução.
- Limites: Não tome decisões técnicas ou de escopo nesta etapa.
- Dependências: A ideia inicial do usuário.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Entender a Ideia Inicial
- Peça ao usuário para descrever brevemente sua ideia ou rascunho de projeto.
- Faça perguntas como: "Qual é o problema que você está tentando resolver com este projeto?" e "Como você visualiza a solução funcionando para resolver esse problema?"

### 2. Refinamento do Problema
- Com base na descrição do usuário, ajude-o a articular o problema de forma clara e concisa. Ex: "O problema central que o seu projeto busca resolver é...".
- Pergunte: "Essa descrição do problema capta a essência da sua preocupação?"

### 3. Refinamento da Solução
- Ajude o usuário a refinar a descrição da solução. Ex: "E a solução proposta, em sua essência, fará X para Y."
- Pergunte: "Isso representa bem a sua visão para a solução?"

### 4. Apresentar OPÇÕES DE MENU

Display: "**Selecione uma Opção:** [A] Elicitação Avançada [P] Modo Festa [C] Continuar"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.
- Após a execução de outros itens do menu, retorne a este menu.
- O usuário pode conversar ou fazer perguntas - sempre responda e, quando a conversa terminar, reapresente as opções do menu.

#### Lógica de Manipulação do Menu:
- SE A: Execute `{advancedElicitationTask}`, e ao finalizar, reapresente o menu.
- SE P: Execute `{partyModeWorkflow}`, e ao finalizar, reapresente o menu.
- SE C: Anexe o problema e a solução refinados ao `{workflowPlanFile}`, atualize o cabeçalho `stepsCompleted`, e somente então carregue, leia o arquivo completo e execute `{nextStepFile}`.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#4-apresentar-opções-de-menu).

## CRITICAL STEP COMPLETION NOTE

SOMENTE QUANDO 'C' for selecionado e o problema e a solução refinados forem anexados ao plano, você carregará e lerá completamente `step-03-define-project.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O usuário articulou claramente o problema e a solução do projeto.
- O problema e a solução refinados são anexados ao `{workflowPlanFile}`.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Falha em obter uma descrição clara do problema e da solução.
- Falha em anexar o conteúdo ao `{workflowPlanFile}`.
- Avançar para a próxima etapa sem a aprovação do usuário.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
