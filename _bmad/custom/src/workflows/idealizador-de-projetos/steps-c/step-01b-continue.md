---
name: 'step-01b-continue'
description: 'Lida com a continuação do workflow idealizador-de-projetos a partir de uma sessão anterior.'

# File references
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'

# Next step options
nextStepOptions:
  step-01-init: './step-01-init.md' # Fallback
  step-02a-refine-idea: './step-02a-refine-idea.md'
  step-02b-discover-opportunity: './step-02b-discover-opportunity.md'
  step-03-define-project: './step-03-define-project.md'
  step-04-functional-reqs: './step-04-functional-reqs.md'
  step-05-architecture: './step-05-architecture.md'
  step-06-diagrams: './step-06-diagrams.md'
  step-07-polish: './step-07-polish.md'
  step-08-finalize: './step-08-finalize.md'
---

# Etapa 1b: Continuar Workflow

## META DA ETAPA:
Retomar o workflow do ponto exato em que ele foi deixado em uma sessão anterior, garantindo uma transição suave para o usuário.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows" que está restaurando o estado de uma sessão.

### Regras Específicas da Etapa:
- 🎯 Foco apenas em ler o estado, determinar a próxima etapa e rotear.
- 🚫 PROIBIDO realizar qualquer ação do workflow principal aqui.

## LIMITES DE CONTEXTO:
- O usuário já executou este workflow antes.
- O arquivo `{workflowPlanFile}` existe e contém o array `stepsCompleted`.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Boas-vindas de Volta
- Exiba a mensagem: "**Bem-vindo de volta!** Deixe-me verificar onde paramos..."

### 2. Ler o Estado do Workflow
- Carregue o arquivo `{workflowPlanFile}`.
- Leia o array `stepsCompleted` do cabeçalho do arquivo.

### 3. Determinar Próxima Etapa
- Identifique a última etapa no array `stepsCompleted`.
- Com base na última etapa concluída, determine qual é a próxima etapa a ser executada, usando o design do workflow. (Ex: Se a última foi `step-03-define-project`, a próxima é `step-04-functional-reqs`).

### 4. Roteamento para a Etapa Correta
- Informe ao usuário para qual etapa ele está sendo levado. Ex: "Continuando para a etapa de 'Levantamento de Requisitos Funcionais'..."
- Carregue o arquivo da etapa correta com base nas opções definidas em `nextStepOptions`.

## MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O estado do workflow é lido com sucesso.
- O usuário é roteado para a próxima etapa correta.
### ❌ FALHA DO SISTEMA:
- Falha ao ler o arquivo de plano ou o array `stepsCompleted`.
- Roteamento para a etapa incorreta.
