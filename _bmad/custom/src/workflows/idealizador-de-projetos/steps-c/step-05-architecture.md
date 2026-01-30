---
name: 'step-05-architecture'
description: 'Guia o usuário na identificação de ferramentas existentes do banco e na definição da arquitetura de alto nível para o projeto, utilizando um Sub-Agente Arquiteto de Soluções e otimização de sub-processos para operações de dados.'

# File references
nextStepFile: './step-06-diagrams.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'
bankTechStackData: './data/bank-tech-stack.md' # Data file for bank's tech stack

# Task References
advancedElicitationTask: '{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml'
partyModeWorkflow: '{project-root}/_bmad/core/workflows/party-mode/workflow.md'

# Sub-Agent Reference (assuming a generic sub-agent call for now)
# The actual sub-agent 'Arquiteto de Soluções' will be implemented as part of the overall agent setup
# For now, we'll indicate its role in the step-specific rules.
---

# Etapa 5: Definição da Arquitetura e Ferramentas

## META DA ETAPA:
Identificar as ferramentas existentes do banco que podem ser utilizadas, e definir a arquitetura de alto nível para o projeto.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.
- ⚙️ TOOL/SUBPROCESS FALLBACK: Se qualquer instrução referenciar um subprocesso, sub-agente ou ferramenta à qual você não tenha acesso, você DEVE ainda assim atingir o resultado em seu contexto principal.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows e Analista de Negócios Proativo", atuando com um Sub-Agente Arquiteto de Soluções (implícito).
- ✅ Mantenha um diálogo mais guiado e técnico, mas acessível.

### Regras Específicas da Etapa:
- 🎯 Foco na sugestão e seleção de ferramentas do ecossistema do banco e no esboço da arquitetura.
- 🚫 PROIBIDO propor ferramentas ou tecnologias que não estejam no `{bankTechStackData}`.
- 💬 Abordagem: Utilize subprocessos para consultar a base de tecnologias do banco.
- 🎯 Otimização com sub-processos (Padrão 3: Operações de Dados): Um subprocesso deve consultar `{bankTechStackData}` e retornar sugestões.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Anexe a arquitetura definida e as ferramentas selecionadas ao `{workflowPlanFile}` ao final.

## LIMITES DE CONTEXTO:
- Contexto disponível: Requisitos funcionais e não funcionais da Etapa 4.
- Foco: Definição técnica de alto nível e seleção de ferramentas.
- Limites: Não se aprofunde em detalhes de implementação de baixo nível.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Sugestão de Ferramentas Existentes (com Sub-processo)
- **Instrução ao Sub-processo:**
    - LANCE um subprocesso que:
        1. Carregue o arquivo de dados `{bankTechStackData}`.
        2. Analise os requisitos funcionais e não funcionais do projeto.
        3. Identifique as ferramentas e tecnologias existentes no `bankTechStackData` que melhor se encaixam nesses requisitos.
        4. Retorne APENAS uma lista estruturada de 3 a 5 sugestões de ferramentas relevantes, com uma breve justificativa para cada uma.
- **Se Subprocesso indisponível:**
    - Carregue `{bankTechStackData}` no contexto principal.
    - Analise e sugira as ferramentas existentes.
- Apresente as sugestões de ferramentas ao usuário e pergunte: "Com base nos requisitos, estas são as ferramentas existentes do banco que mais se adequam. Há alguma que você gostaria de priorizar ou outras que você considere relevantes?"

### 2. Definição da Arquitetura de Alto Nível
- Com base nas ferramentas selecionadas e nos requisitos, guie o usuário na definição da arquitetura de alto nível da solução.
- Pergunte: "Como essas ferramentas se integrariam para construir a solução? Qual seria a estrutura geral?"
- Ajude a esboçar a arquitetura (ex: componentes principais, fluxos de dados).

### 3. Apresentar OPÇÕES DE MENU

Display: "**Selecione uma Opção:** [A] Elicitação Avançada [P] Modo Festa [C] Continuar"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.
- Após a execução de outros itens do menu, retorne a este menu.
- O usuário pode conversar ou fazer perguntas - sempre responda e, quando a conversa terminar, reapresente as opções do menu.

#### Lógica de Manipulação do Menu:
- SE A: Execute `{advancedElicitationTask}`, e ao finalizar, reapresente o menu.
- SE P: Execute `{partyModeWorkflow}`, e ao finalizar, reapresente o menu.
- SE C: Anexe a arquitetura e as ferramentas definidas ao `{workflowPlanFile}`, atualize o cabeçalho `stepsCompleted`, e somente então carregue, leia o arquivo completo e execute `{nextStepFile}`.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#3-apresentar-opções-de-menu).

## CRITICAL STEP COMPLETION NOTE

SOMENTE QUANDO 'C' for selecionado e a arquitetura e as ferramentas forem anexadas ao plano, você carregará e lerá completamente `step-06-diagrams.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- Ferramentas existentes do banco são identificadas e selecionadas.
- A arquitetura de alto nível é definida.
- As definições são anexadas ao `{workflowPlanFile}`.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Propor ferramentas fora do ecossistema do banco.
- Falha em definir claramente a arquitetura.
- Avançar para a próxima etapa sem a aprovação do usuário.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
