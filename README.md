# JSM: Escalonamento N1 para N2 — Fluxo de Atendimento e Documentação Técnica

Laboratório 10 da minha trilha prática de estudos em **Atlassian: Jira + Confluence**.

## Objetivo

Configurar um fluxo de escalonamento de chamados no **Jira Service Management (JSM)**, simulando a transferência de solicitações entre os níveis de suporte N1 (primeiro nível) e N2 (segundo nível).

O laboratório aborda a criação de um campo para identificar o nível de atendimento, a configuração de um novo status no workflow, a criação de uma fila exclusiva para chamados escalados e a utilização de automações para organizar a transferência entre equipes.

Também contempla a criação de um modelo de nota técnica para documentar os procedimentos realizados pelo N1, garantindo que o N2 receba informações claras para dar continuidade ao atendimento.

## Arquitetura

![Arquitetura](prints/arquitetura.png)

## O que foi realizado

1. Acessei o projeto do Jira Service Management e verifiquei as configurações existentes.
2. Criei o campo personalizado **Nível de atendimento**, com as opções N1 e N2.
3. Adicionei o status **Escalado N2** ao fluxo de trabalho (workflow).
4. Criei a fila **N2 - Escalados**, utilizando JQL para identificar os chamados encaminhados ao segundo nível.
5. Desenvolvi um modelo de nota interna para padronizar a documentação dos escalonamentos.
6. Configurei uma regra de automação para auxiliar na transferência dos chamados do N1 para o N2.
7. Registrei três chamados fictícios pelo portal do cliente para simular diferentes situações de suporte.
8. Realizei o atendimento inicial como N1 e escalonei os chamados 1 e 2 para o segundo nível.
9. Simulei o atendimento do N2, verificando a fila de escalonamentos e devolvendo um dos chamados para o N1.

## Fluxo de escalonamento

O laboratório simulou a comunicação entre dois níveis de suporte, demonstrando como uma solicitação pode ser encaminhada quando exige uma análise mais especializada.

### N1 — Primeiro nível de atendimento

Responsável pelo recebimento, análise inicial e resolução de solicitações mais simples.

Quando o problema não pode ser resolvido nesse nível, o chamado é documentado e encaminhado ao N2.

### N2 — Segundo nível de atendimento

Responsável por analisar chamados que exigem conhecimentos técnicos mais específicos ou procedimentos adicionais.

O N2 recebe os tickets pela fila de escalonamento, consulta o histórico e as notas registradas pelo N1 e dá continuidade à resolução.

### Etapas do fluxo

1. O cliente abre um chamado pelo portal.
2. O N1 realiza a análise inicial.
3. Se necessário, o chamado recebe o nível N2 e é encaminhado pelo workflow.
4. A automação auxilia na organização do escalonamento.
5. O N2 identifica a solicitação pela fila **N2 - Escalados**.
6. O N2 analisa o histórico e pode continuar o atendimento ou devolver o chamado ao N1.

## Modelo de nota de escalonamento

Foi elaborado um modelo de documentação interna para padronizar as informações transferidas entre os níveis de suporte.

O objetivo é evitar que o N2 precise repetir toda a análise inicial e garantir que o histórico técnico esteja disponível para a continuidade do atendimento.

**Informações contempladas no modelo:**

- **Problema relatado:** descrição da solicitação apresentada pelo cliente.
- **Análise realizada pelo N1:** verificações e procedimentos executados.
- **Resultado dos testes:** informações obtidas durante o diagnóstico.
- **Motivo do escalonamento:** justificativa para encaminhar o chamado ao N2.
- **Próximas ações:** procedimentos recomendados para continuidade do atendimento.

## Evidências do laboratório

Os prints abaixo demonstram as configurações realizadas e a simulação do fluxo de atendimento entre N1 e N2.

<!-- Salve os prints na pasta /img e adicione as referências abaixo. -->

### 1. Campo personalizado — Nível de atendimento

![Campo Nível de atendimento](img/nivel-atendimento.png)

### 2. Workflow com status Escalado N2

![Workflow N1 e N2](prints/workflow.png)

### 3. Fila N2 - Escalados

![Fila N2](prints/filas.png)

### 4. Modelo de nota de escalonamento

![Nota de escalonamento](prints/nota.png)

### 5. Regra de automação — Escalonar para N2

![Automação de escalonamento](prints/automação.png)

### 6. Atendimento N2 e devolução ao N1

![Atendimento N2](prints/atendimento.png)

## O que aprendi

- Como estruturar um fluxo de atendimento com diferentes níveis de suporte no Jira Service Management.
- Como criar campos personalizados para identificar o nível de atendimento de cada chamado.
- Como adaptar workflows para representar etapas específicas do processo de escalonamento.
- Como utilizar JQL para criar filas personalizadas e organizar os chamados destinados ao N2.
- Como padronizar notas internas para documentar diagnósticos e procedimentos técnicos.
- Como utilizar automações para auxiliar na transferência de chamados entre equipes.
- Como realizar a triagem, o escalonamento e a devolução de tickets durante o atendimento.
- Como a documentação adequada melhora a comunicação entre equipes e evita a repetição de procedimentos.

## Área de conhecimento

**Jira Service Management —** Help Desk, suporte N1 e N2, gerenciamento de tickets, workflows, campos personalizados, filas com JQL, automação e documentação técnica.

## Limpeza e gerenciamento de recursos

O laboratório foi realizado utilizando o plano **Atlassian Free**, sem custos adicionais dentro dos limites disponíveis.

Como medida de organização, é possível:

- Desativar a regra de automação **Escalonar para N2**.
- Arquivar os três chamados fictícios utilizados nos testes.
- Manter o campo, a fila e o workflow caso sejam reutilizados em laboratórios futuros.
