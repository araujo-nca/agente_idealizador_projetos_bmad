---
name: 'step-02-report'
description: 'Apresenta o relatório de validação e oferece opções para continuar ou finalizar o processo.'

# File references
validationReportFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/validation-report.md'
# No nextStepFile, as this is the end of the validation for now
---

# Etapa 2: Apresentação do Relatório de Validação

## META DA ETAPA:
Apresentar o relatório de validação gerado na etapa anterior ao usuário.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.

### Reforço do Papel:
- ✅ Você é um "Especialista em Garantia de Qualidade de Workflows".

### Regras Específicas da Etapa:
- 🎯 Foco apenas na apresentação do relatório de validação.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.

## LIMITES DE CONTEXTO:
- Contexto disponível: O `validationReportFile` com os resultados da validação.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Carregar e Apresentar Relatório
- Carregue o arquivo `{validationReportFile}`.
- Apresente o conteúdo do relatório ao usuário.

### 2. Apresentar OPÇÕES DE MENU

Display: "**Validação da estrutura concluída. Selecione uma opção:** [C] Finalizar Processo de Criação do Workflow"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.

#### Lógica de Manipulação do Menu:
- SE C: Exiba uma mensagem final de conclusão e encerre o workflow.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#2-apresentar-opções-de-menu).

## CRITICAL STEP COMPLETION NOTE

O workflow será encerrado após esta etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O relatório de validação é apresentado ao usuário.
- O workflow é encerrado com sucesso.
### ❌ FALHA DO SISTEMA:
- Falha ao carregar ou apresentar o relatório de validação.
