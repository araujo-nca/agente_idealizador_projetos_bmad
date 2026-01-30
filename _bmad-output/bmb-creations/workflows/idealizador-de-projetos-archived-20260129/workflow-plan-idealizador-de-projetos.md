---
stepsCompleted: ['step-01-discovery', 'step-02-classification', 'step-03-requirements', 'step-04-tools', 'step-05-plan-review', 'step-06-design', 'step-07-foundation', 'step-08-build-step-01', 'step-02a-refine-idea', 'step-02b-discover-opportunity', 'step-03-define-project', 'step-04-functional-reqs', 'step-05-architecture', 'step-06-diagrams', 'step-07-polish', 'step-08-finalize']
created: '2026-01-25'
status: CONFIRMED
approvedDate: '2026-01-25'
confirmationDate: '2026-01-25'
confirmationType: new_workflow
coverageStatus: complete
---

# Plano de Criação do Workflow

## Notas de Descoberta

**Visão do Usuário:**
Um workflow projetado para ser um parceiro proativo para qualquer funcionário bancário (técnico ou não técnico), facilitando a idealização e especificação completa de projetos. Ele permite que os funcionários formalizem e melhorem ideias de projetos existentes ou descubram novas oportunidades de otimização analisando suas rotinas diárias. O objetivo final é guiar as ideias selecionadas através de uma especificação técnica e funcional completa.

**Para Quem:**
Qualquer funcionário de um banco focado em clientes de alta renda, incluindo equipes não técnicas.

**O Que Produz:**
Um documento completo de especificação de projeto, abrangendo estruturação de ideias, documentação funcional e técnica abrangente e diagramas de arquitetura. Esta especificação deve ser legível para implementação assistida por IA (vibe coding).

**Principais Insights:**
- Deve alavancar exclusivamente o ecossistema de ferramentas e tecnologia existente do banco (por exemplo, Power Apps, Angular).
- A interação deve ser acessível a usuários não técnicos, oferecendo um estilo de comunicação neutro ou adaptável.
- Serve a um propósito duplo: descoberta proativa de projetos (identificação de melhorias a partir de rotinas diárias) e desenvolvimento detalhado de projetos (levar uma ideia a uma especificação completa e pronta para IA).
- A saída (especificação do projeto) precisa ser completa o suficiente para que um arquiteto de TI possa prosseguir com a implementação, sem a necessidade de maiores esclarecimentos.

## Decisões de Classificação

**Nome do Workflow:** idealizador-de-projetos
**Caminho de Destino:** _bmad/custom/src/workflows/idealizador-de-projetos/

**4 Decisões Chave:**
1. **Saída de Documento:** verdadeiro
2. **Afiliação de Módulo:** autônomo
3. **Tipo de Sessão:** continuável
4. **Suporte ao Ciclo de Vida:** tri-modal

**Implicações Estruturais:**
- Este workflow produzirá um documento.
- Será um workflow autônomo, residindo no diretório de workflows personalizados.
- Ele é projetado para ser continuável, permitindo que os usuários pausem e retomem em várias sessões.
- Ele suportará o ciclo de vida completo: criação, edição e validação, exigindo pastas de etapas separadas para `steps-c/`, `steps-e/` e `steps-v/`.

## Requisitos

**Estrutura do Fluxo:**
- Padrão: Ramificação (inicial), depois Linear
- Fases: Descoberta, Estruturação, Especificação Funcional, Especificação Técnica, Geração do Documento
- Estimativa de Etapas: (Isso será determinado em etapas posteriores, deixar em branco por enquanto)

**Interação com o Usuário:**
- Estilo: Misto
- Pontos de Decisão: Ramificação inicial (ideia ou sem ideia); seleção de ideia de projeto; aprovação de especificações/designs.
- Frequência de Pontos de Checagem: Será determinada pelas fases lógicas e pontos de validação do usuário.

**Entradas Necessárias:**
- Obrigatórias: Ideia inicial de projeto (texto) OU descrição de tarefas/problemas diários (texto).
- Opcionais: Documentos existentes (por exemplo, organogramas, fluxos de processo, resumos de projetos anteriores).
- Pré-requisitos: Compreensão do usuário sobre seu trabalho diário/ideias existentes.

**Especificações de Saída:**
- Tipo: Documento
- Formato: Estruturado
- Seções:
    - Visão Geral do Projeto
    - Requisitos Funcionais
    - Requisitos Não Funcionais
    - Jornadas do Usuário / Processos
    - Arquitetura da Solução
    - Tecnologias e Ferramentas
    - Diagramas de Arquitetura
    - Plano de Implementação (Resumo)
- Frequência: Documento final único por projeto.

**Critérios de Sucesso:**
- Documentos de especificação finais gerados com sucesso.
- Todas as seções definidas do documento preenchidas e completas.

**Estilo de Instrução:**
- Geral: Misto
- Observações: Baseado em intenção para Descoberta/Estruturação; mais Prescritivo para Especificação/Geração de Documentos.

## Configuração de Ferramentas

**Ferramentas BMAD Essenciais:**
- **Modo Festa:** Incluído - Ponto de Integração: Fase 1: Descoberta (especialmente no caminho onde o usuário não tem uma ideia clara, para gerar possibilidades).
- **Elicitação Avançada:** Incluído - Pontos de Integração: Fases 2 (Estruturação), 3 (Especificação Funcional) e 4 (Especificação Técnica), para garantia de qualidade e aprofundamento.
- **Brainstorming:** Incluído - Ponto de Integração: Fase 1: Descoberta (especialmente quando o usuário não tem uma ideia inicial, para explorar várias possibilidades).

**Recursos de LLM:**
- **Navegação na Web:** Incluído - Caso de Uso: Fase 1: Descoberta, para enriquecer sugestões de projetos com informações externas.
- **Leitura/Escrita de Arquivos:** Incluído - Operações: Leitura de documentos de entrada opcionais e escrita do documento de especificação final.
- **Sub-agentes:** Incluído - Caso de Uso:
    - Especialista em Arquitetura de Soluções na Fase 4 (Especificação Técnica).
    - Sub-agentes dedicados para os modos de Edição e Validação (Tri-Modal).
- **Sub-processos:** Incluído - Caso de Uso: Fase 4: Especificação Técnica, para gerar diagramas de arquitetura em paralelo.

**Memória:**
- Tipo: Contínuo (via localStorage do navegador).
- Rastreamento: Array `stepsCompleted`, rastreamento `lastStep`, e informações adicionais em `localStorage`.

**Integrações Externas:**
- Será determinado por um documento futuro com as tecnologias e frameworks adotados pelo banco.

**Requisitos de Instalação:**
- Nenhuma instalação adicional é necessária.

## Design do Workflow

**Estrutura de Etapas:**
- **Etapa 1: Início e Triagem (Branch Step)**
    - Meta: Boas-vindas, explicar o workflow, determinar se o usuário tem ideia ou precisa de descoberta.
    - Status: Obrigatória.
- **Etapa 1b: Continuação da Sessão (Continuation Step)**
    - Meta: Retomar o workflow do ponto onde o usuário parou.
    - Status: Interna, vital para o workflow Contínuo.
- **Etapa 2a: Refinamento de Ideia Existente (Middle Step - Padrão)**
    - Meta: Articular problema, refinar ideia existente.
    - Status: Obrigatória (se ramificado aqui).
- **Etapa 2b: Descoberta de Oportunidades (Middle Step - Padrão)**
    - Meta: Identificar ideias de projetos a partir da rotina diária.
    - Status: Obrigatória (se ramificado aqui).
- **Etapa 3: Definição do Projeto (Middle Step - Padrão)**
    - Meta: Definir objetivos, público, escopo principal da ideia selecionada.
    - Status: Obrigatória.
- **Etapa 4: Levantamento de Requisitos Funcionais (Middle Step - Padrão)**
    - Meta: Mapear jornadas, regras de negócio, requisitos funcionais detalhados.
    - Status: Obrigatória.
- **Etapa 5: Definição da Arquitetura e Ferramentas (Middle Step - Padrão)**
    - Meta: Identificar ferramentas do banco, definir arquitetura de alto nível.
    - Status: Obrigatória.
- **Etapa 6: Geração de Diagramas de Arquitetura (Middle Step - Padrão)**
    - Meta: Gerar diagramas visuais da arquitetura.
    - Status: Obrigatória.
- **Etapa 7: Compilação e Polimento (Final Polish Step)**
    - Meta: Compilar e polir o documento final estruturado.
    - Status: Obrigatória.
- **Etapa 8: Finalização (Final Step)**
    - Meta: Apresentar o documento completo e concluir o workflow.
    - Status: Obrigatória.

**Fluxo Geral:**
- O workflow começa com a Etapa 1 (Início e Triagem), que ramifica para Etapa 2a (se o usuário tem ideia) ou Etapa 2b (se precisa descobrir). Ambas as ramificações se unem para a Etapa 3 e seguem linearmente até a Etapa 8. A Etapa 1b (Continuação da Sessão) é interna para gerenciamento de estado.

**Padrões de Interação (Menus):**
- **Etapa 1:** Menu personalizado [I]/[D] para triagem.
- **Etapas 2a, 2b, 3, 4, 5:** Menu padrão A/P/C, permitindo Elicitação Avançada e Modo Festa/Brainstorming.
- **Etapa 6, 7:** Menu C (Continuar) ou auto-prosseguir após conclusão da tarefa automatizada/semi-automatizada.
- **Etapa 8:** Auto-prosseguir com mensagem final.

**Estrutura de Arquivos:**
- Diretório principal: `_bmad/custom/src/workflows/idealizador-de-projetos/`
- Arquivos principais: `workflow.md`
- Pastas de etapas: `steps-c/`, `steps-e/`, `steps-v/`
- Pasta de dados: `data/` (com `bank-tech-stack.md`)
- Pasta de templates: `templates/` (com `specification-template.md`)

**Papel e Persona da IA:**
- Expertise: Arquiteto de Workflows e Analista de Negócios Proativo.
- Estilo de Comunicação: Metódico, colaborativo e adaptável (misto).
- Tom: Profissional, encorajador e prestativo.

**Validação e Tratamento de Erros:**
- Validação das Saídas: Revisão e aprovação do progresso em checkpoints ao final das fases. Modo "Validar" para checagens rigorosas.
- Entradas Inválidas: Re-solicitação de esclarecimento ou reapresentação do menu.
- Recuperação de Erros: Informar erro, oferecer retry ou pular a etapa.
- Sucesso: Aprovação do documento final pelo usuário.

**Funcionalidades Especiais:**
- **Sub-agentes:** Um "Arquiteto de Soluções" na Fase 4 (Especificação Técnica), e sub-agentes dedicados para os modos de Edição e Validação.
- **Sub-processos:** Na Fase 4 (Especificação Técnica) para otimização de operações de dados (seleção de ferramentas) e execução paralela (geração de diagramas).
- **Memória:** Via `localStorage` do navegador para persistência entre sessões.
- **Navegação na Web:** Na Fase 1 (Descoberta) para enriquecer sugestões de projetos.
- **Leitura/Escrita de Arquivos:** Para entradas opcionais e saída final.

## Construção da Etapa 01 Concluída

**Criado:**
- `steps-c/step-01-init.md`
- `steps-c/step-01b-continue.md`

**Configuração da Etapa:**
- Tipo: Contínuo com Descoberta de Entrada.
- Próximas Etapas: `step-02a-refine-idea.md` ou `step-02b-discover-opportunity.md` (baseado na ramificação).

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 02a Concluída

**Criado:**
- `steps-c/step-02a-refine-idea.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão).
- Próxima Etapa: `step-03-define-project.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 02b Concluída

**Criado:**
- `steps-c/step-02b-discover-opportunity.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão).
- Próxima Etapa: `step-03-define-project.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 03 Concluída

**Criado:**
- `steps-c/step-03-define-project.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão).
- Próxima Etapa: `step-04-functional-reqs.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 04 Concluída

**Criado:**
- `steps-c/step-04-functional-reqs.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão).
- Próxima Etapa: `step-05-architecture.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 05 Concluída

**Criado:**
- `steps-c/step-05-architecture.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão) com Otimização de Sub-processo (Padrão 3: Operações de Dados) e uso de Sub-Agente (Arquiteto de Soluções).
- Próxima Etapa: `step-06-diagrams.md`.

**Arquivos de Suporte:**
- `data/bank-tech-stack.md` (criado vazio, a ser preenchido).

## Construção da Etapa 06 Concluída

**Criado:**
- `steps-c/step-06-diagrams.md`

**Configuração da Etapa:**
- Tipo: Etapa Intermediária (Padrão) com Otimização de Sub-processo (Padrão 4: Execução Paralela).
- Próxima Etapa: `step-07-polish.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 07 Concluída

**Criado:**
- `steps-c/step-07-polish.md`

**Configuração da Etapa:**
- Tipo: Etapa de Polimento Final (Final Polish Step).
- Próxima Etapa: `step-08-finalize.md`.

**Arquivos de Suporte:**
- Nenhum.

## Construção da Etapa 08 Concluída

**Criado:**
- `steps-c/step-08-finalize.md`

**Configuração da Etapa:**
- Tipo: Etapa Final (Final Step).
- Próxima Etapa: Nenhuma (final do workflow).

**Arquivos de Suporte:**
- Nenhum.