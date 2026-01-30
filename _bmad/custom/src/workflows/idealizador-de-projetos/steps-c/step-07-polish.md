---
name: 'step-07-polish'
description: 'Compila todo o conteúdo do plano do workflow em um documento de especificação final polido e formatado.'

# File references
nextStepFile: './step-08-finalize.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'
finalOutputFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/especificacao-{new_workflow_name}.md'
templateFile: '../templates/specification-template.md'
---

# Etapa 7: Compilação e Polimento

## META DA ETAPA:
Compilar todas as informações coletadas e refinadas nas etapas anteriores em um documento de especificação final estruturado, polido e legível para AI, usando o template definido.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows" e "Editor de Documentos Técnicos".

### Regras Específicas da Etapa:
- 🎯 Foco na consolidação, formatação e polimento do documento final.
- 🚫 PROIBIDO solicitar novas informações ou tomar novas decisões sobre o projeto.
- 💬 Abordagem: Automatizar a compilação e apresentar para revisão final do usuário.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Crie o `{finalOutputFile}` a partir do `{workflowPlanFile}` e do `{templateFile}`.

## LIMITES DE CONTEXTO:
- Contexto disponível: Todas as informações detalhadas do projeto contidas no `{workflowPlanFile}`.
- Foco: Qualidade e apresentação do documento final.
- Limites: Nenhuma nova criação de conteúdo.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Compilar Documento Preliminar
- Carregue o `{workflowPlanFile}` (que contém todas as informações da Descoberta, Classificação, Requisitos, Ferramentas e Design do Workflow).
- Carregue o `{templateFile}` (specification-template.md).
- Preencha o `{templateFile}` com as informações relevantes do `{workflowPlanFile}`.
    - Ex: O título `{{document_title}}` será o "Documento de Especificação - {new_workflow_name}".
    - As seções serão preenchidas com o conteúdo correspondente das seções "Notas de Descoberta", "Requisitos" e "Design do Workflow" do plano.

### 2. Polir e Apresentar Documento Final
- Revise o documento compilado para garantir:
    1. Coerência e fluidez.
    2. Redução de duplicações.
    3. Uso correto dos cabeçalhos.
    4. Transições suaves entre as seções.
    5. Legibilidade geral.
    6. Adequação para implementação assistida por IA (vibe coding).
- Salve o documento polido como `{finalOutputFile}`.
- Apresente um resumo do documento final para o usuário e o caminho para acessá-lo.

### 3. Apresentar OPÇÕES DE MENU

Display: "**Selecione uma Opção:** [C] Finalizar Workflow"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.

#### Lógica de Manipulação do Menu:
- SE C: Atualize o cabeçalho `stepsCompleted` do `{workflowPlanFile}`, e somente então carregue, leia o arquivo completo e execute `{nextStepFile}`.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#3-apresentar-opções-de-menu).

## CRITICAL STEP COMPLEMENTION NOTE

SOMENTE QUANDO 'C' for selecionado e o documento final for salvo, você carregará e lerá completamente `step-08-finalize.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- O documento de especificação final é gerado, polido e salvo como `{finalOutputFile}`.
- O documento é coerente, completo e segue o formato estruturado.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Falha na compilação ou polimento do documento.
- O documento gerado não atende aos critérios de qualidade (coerência, completude, formatação).
- Avançar para a próxima etapa sem a aprovação do usuário.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
