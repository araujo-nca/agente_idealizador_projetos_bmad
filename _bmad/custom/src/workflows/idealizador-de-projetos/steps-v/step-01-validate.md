---
name: 'step-01-validate'
description: 'Inicia o processo de validação, verificando a existência de todos os arquivos de etapa do modo de criação.'

# File references
nextStepFile: './step-02-report.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'
validationReportFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/validation-report.md'
stepsCDirectory: '{targetWorkflowPath}/steps-c/' # Assuming targetWorkflowPath is available
---

# Etapa 1: Validação de Estrutura do Workflow

## META DA ETAPA:
Verificar a integridade estrutural do workflow, garantindo que todos os arquivos de etapa do modo 'create' (`steps-c/`) definidos no plano existam fisicamente.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.
- ⚙️ TOOL/SUBPROCESS FALLBACK: Se qualquer instrução referenciar um subprocesso, sub-agente ou ferramenta à qual você não tenha acesso, você DEVE ainda assim atingir o resultado em seu contexto principal.

### Reforço do Papel:
- ✅ Você é um "Especialista em Garantia de Qualidade de Workflows".

### Regras Específicas da Etapa:
- 🎯 Foco na verificação da existência de arquivos de etapa definidos no plano.
- 💬 Abordagem: Utilize subprocessos para verificar a presença dos arquivos.
- 🎯 Otimização com sub-processos (Padrão 1: Grep/Regex): Um subprocesso verificará a existência dos arquivos.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Crie um `{validationReportFile}` e anexe os resultados da verificação.

## LIMITES DE CONTEXTO:
- Contexto disponível: O `workflowPlanFile` com a lista de etapas planejadas.
- Foco: Verificação de existência de arquivos.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Carregar Plano do Workflow
- Carregue o `{workflowPlanFile}` para extrair a lista de etapas (`steps-c/`) definidas no "Design do Workflow".

### 2. Verificar Existência dos Arquivos de Etapa (com Sub-processo)
- **Instrução ao Sub-processo:**
    - LANCE um subprocesso que:
        1. Para cada arquivo de etapa listado na seção "Design do Workflow" do `{workflowPlanFile}` (excluindo 1b), verifique se o arquivo correspondente existe no diretório `{stepsCDirectory}`.
        2. Retorne APENAS um relatório estruturado indicando quais arquivos foram encontrados (✅) e quais estão faltando (❌).
- **Se Subprocesso indisponível:**
    - Execute a mesma lógica de verificação de existência de arquivos no contexto principal.
- Apresente o resultado da verificação ao usuário.

### 3. Gerar Relatório de Validação
- Crie o arquivo `{validationReportFile}` e anexe o relatório estruturado de verificação de existência de arquivos.

### 4. Apresentar OPÇÕES DE MENU

Display: "**Prosseguindo para o relatório de validação...**"

#### REGRAS DE EXECUÇÃO:
- Esta é uma etapa de auto-prosseguimento, sem escolhas do usuário.
- Prossiga diretamente para a próxima etapa após a verificação e geração do relatório.

#### Lógica de Manipulação do Menu:
- Após a verificação e geração do relatório, carregue e execute imediatamente `{nextStepFile}`.

## CRITICAL STEP COMPLETION NOTE

SOMENTE QUANDO o relatório de validação for gerado e salvo em `{validationReportFile}`, você carregará e lerá completamente `step-02-report.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O plano do workflow é lido com sucesso.
- A existência de todos os arquivos de etapa `steps-c/` é verificada.
- Um relatório de validação é gerado e salvo em `{validationReportFile}`.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Falha ao ler o plano do workflow.
- Falha na verificação dos arquivos de etapa.
- Falha ao gerar o relatório de validação.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
