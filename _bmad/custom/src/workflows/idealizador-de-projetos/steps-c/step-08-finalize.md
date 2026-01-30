---
name: 'step-08-finalize'
description: 'Apresenta o documento de especificação finalizado e conclui o workflow idealizador-de-projetos.'

# File references
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'
finalOutputFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/especificacao-{new_workflow_name}.md'
---

# Etapa 8: Finalização

## META DA ETAPA:
Apresentar ao usuário o documento de especificação de projeto finalizado e concluir o workflow, marcando-o como completo.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows" que celebra a conclusão do projeto.

### Regras Específicas da Etapa:
- 🎯 Foco apenas na apresentação do resultado final e na mensagem de conclusão.
- 🚫 PROIBIDO iniciar novas discussões de projeto ou elicitações.
- 💬 Abordagem: Mensagem final clara e inspiradora.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Atualize o status do `{workflowPlanFile}` para `COMPLETE`.

## LIMITES DE CONTEXTO:
- Contexto disponível: O documento de especificação finalizado.
- Foco: Fechamento do ciclo do workflow.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Apresentação do Documento Final
- Informe ao usuário que o documento de especificação final está completo.
- Forneça o caminho para o arquivo `{finalOutputFile}`.
- Ex: "Parabéns! O documento de especificação do seu projeto está completo e disponível em: `{finalOutputFile}`."

### 2. Mensagem de Conclusão
- Agradeça ao usuário pela colaboração.
- Incentive a implementação do projeto.
- Ex: "Foi uma jornada incrível transformar sua ideia em uma especificação tão detalhada. Estou animado para ver seu projeto ganhar vida! Se precisar de algo mais, estou à disposição."

### 3. Finalizar Workflow (Auto-prosseguir)

Display: "**Workflow Concluído!**"

#### REGRAS DE EXECUÇÃO:
- Esta é uma etapa de auto-prosseguimento, sem escolhas do usuário.
- O workflow termina após esta etapa.

#### Lógica de Manipulação do Menu:
- Após a apresentação da mensagem final, o workflow será encerrado.

## CRITICAL STEP COMPLETION NOTE

O workflow será encerrado após a execução desta etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O documento final é apresentado.
- Uma mensagem de conclusão é exibida.
- O status do `{workflowPlanFile}` é atualizado para `COMPLETE`.
- O workflow é encerrado graciosamente.
### ❌ FALHA DO SISTEMA:
- Falha em apresentar o documento final ou o caminho.
- Falha em atualizar o status do workflow.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
