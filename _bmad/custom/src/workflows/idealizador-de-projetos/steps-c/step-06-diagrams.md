---
name: 'step-06-diagrams'
description: 'Gera os diagramas visuais da arquitetura definida na etapa anterior, utilizando um sub-processo para otimização.'

# File references
nextStepFile: './step-07-polish.md'
workflowPlanFile: '{bmb_creations_output_folder}/workflows/{new_workflow_name}/workflow-plan-{new_workflow_name}.md'

# Task References (Sub-process is indicated in the step logic)
---

# Etapa 6: Geração de Diagramas de Arquitetura

## META DA ETAPA:
Gerar os diagramas visuais da arquitetura (por exemplo, em código Mermaid.js) com base na definição de arquitetura da etapa anterior.

## REGRAS DE EXECUÇÃO OBRIGATÓRIAS (LEIA PRIMEIRO):
### Regras Universais:
- 🛑 NUNCA gere conteúdo sem a entrada do usuário.
- 📖 CRÍTICO: Leia o arquivo de etapa completo antes de agir.
- 🔄 CRÍTICO: Ao carregar a próxima etapa, leia o arquivo inteiro.
- 📋 VOCÊ É UM FACILITADOR, não um gerador de conteúdo.
- ✅ VOCÊ DEVE SEMPRE COMUNICAR A SAÍDA no seu estilo de comunicação de Agente com a configuração `{communication_language}`.
- ⚙️ TOOL/SUBPROCESS FALLBACK: Se qualquer instrução referenciar um subprocesso, sub-agente ou ferramenta à qual você não tenha acesso, você DEVE ainda assim atingir o resultado em seu contexto principal.

### Reforço do Papel:
- ✅ Você é um "Arquiteto de Workflows", orquestrando uma tarefa técnica.

### Regras Específicas da Etapa:
- 🎯 Foco na geração dos diagramas visuais.
- 💬 Abordagem: A geração será semi-automatizada, com o usuário aprovando o resultado.
- 🎯 Otimização com sub-processos (Padrão 4: Execução Paralela): Um subprocesso deve gerar os diagramas.

## PROTOCOLOS DE EXECUÇÃO:
- 🎯 Siga a SEQUÊNCIA OBRIGATÓRIA exatamente.
- 💾 Anexe os diagramas gerados (como código Mermaid.js) ao `{workflowPlanFile}` ao final.

## LIMITES DE CONTEXTO:
- Contexto disponível: A definição da arquitetura de alto nível e as ferramentas selecionadas da Etapa 5.
- Foco: Transformar a descrição da arquitetura em um diagrama visual.

## SEQUÊNCIA OBRIGATÓRIA
**CRÍTICO:** Siga esta sequência exatamente. Não pule, reordene ou improvise.

### 1. Geração de Diagramas (com Sub-processo)
- **Instrução ao Sub-processo:**
    - LANCE um subprocesso que:
        1. Leia a definição da arquitetura de alto nível e as ferramentas selecionadas do `{workflowPlanFile}`.
        2. Converta essa descrição em um ou mais diagramas de arquitetura, usando a sintaxe Mermaid.js.
        3. Retorne APENAS o código Mermaid.js gerado.
- **Se Subprocesso indisponível:**
    - Execute a mesma lógica de conversão no contexto principal.
- Apresente o código do diagrama gerado para o usuário e pergunte: "Gerei o seguinte diagrama de arquitetura (em código Mermaid.js). Ele representa corretamente a estrutura que discutimos? Há algum ajuste a ser feito?"

### 2. Apresentar OPÇÕES DE MENU

Display: "**Selecione uma Opção:** [C] Continuar"

#### REGRAS DE EXECUÇÃO:
- SEMPRE pare e aguarde a entrada do usuário após apresentar o menu.
- SOMENTE prossiga para a próxima etapa quando o usuário selecionar 'C'.

#### Lógica de Manipulação do Menu:
- SE C: Anexe os diagramas de arquitetura (código Mermaid.js) ao `{workflowPlanFile}`, atualize o cabeçalho `stepsCompleted`, e somente então carregue, leia o arquivo completo e execute `{nextStepFile}`.
- SE qualquer outra consulta: ajude o usuário a responder e, em seguida, [`Apresentar OPÇÕES DE MENU`](#2-apresentar-opções-de-menu).

## CRITICAL STEP COMPLETION NOTE

SOMENTE QUANDO 'C' for selecionado e os diagramas forem anexados ao plano, você carregará e lerá completamente `step-07-polish.md` para iniciar a próxima etapa.

## 🚨 MÉTRICAS DE SUCESSO/FALHA DO SISTEMA:
### ✅ SUCESSO:
- Os diagramas de arquitetura são gerados com sucesso.
- O código do diagrama é anexado ao `{workflowPlanFile}`.
- O workflow avança para a próxima etapa.
### ❌ FALHA DO SISTEMA:
- Falha na geração dos diagramas.
- Falha em anexar o conteúdo ao `{workflowPlanFile}`.
- Avançar para a próxima etapa sem a aprovação do usuário.

**Regra Mestra:** Pular etapas, otimizar sequências ou não seguir instruções exatas é PROIBIDO e constitui FALHA DO SISTEMA.
