# Feature Specification: Sistema de Gerenciamento de Tarefas

**Feature Branch**: `001-task-management`

**Created**: 2026-05-18

**Status**: Draft

**Input**: User description: "Sistema de gerenciamento de tarefas. O usuário pode criar tarefas com título e descrição, listar todas as tarefas, marcar como concluída e deletar. Cada tarefa pertence a um usuário."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Criar Tarefa (Priority: P1)

Um usuário autenticado deseja registrar uma nova tarefa informando um título e uma
descrição. Após confirmar, a tarefa é salva e aparece na sua lista pessoal.

**Why this priority**: Sem criação de tarefas, nenhuma outra funcionalidade faz sentido.
É o ponto de entrada de todo o fluxo de valor do sistema.

**Independent Test**: Pode ser testado criando uma tarefa via interface e verificando
que ela aparece na lista do usuário — entrega valor imediato sem depender de outras stories.

**Acceptance Scenarios**:

1. **Given** um usuário autenticado na página de tarefas, **When** ele preenche título e
   descrição e confirma, **Then** a nova tarefa aparece na sua lista com status "pendente".
2. **Given** um usuário autenticado, **When** ele tenta criar uma tarefa sem título,
   **Then** o sistema exibe uma mensagem de erro e não salva a tarefa.
3. **Given** dois usuários diferentes, **When** cada um cria suas próprias tarefas,
   **Then** cada usuário vê apenas as suas próprias tarefas.

---

### User Story 2 - Listar Tarefas (Priority: P2)

Um usuário autenticado quer ver todas as suas tarefas em uma única visualização,
distinguindo as pendentes das concluídas.

**Why this priority**: A listagem é o hub central de uso diário; sem ela o usuário não
consegue acompanhar o que criou.

**Independent Test**: Pode ser testado criando previamente tarefas via seed/fixture e
verificando que a lista retorna somente as tarefas do usuário autenticado.

**Acceptance Scenarios**:

1. **Given** um usuário com tarefas criadas, **When** ele acessa a lista de tarefas,
   **Then** vê todas as suas tarefas com título, descrição resumida e status.
2. **Given** um usuário sem tarefas, **When** ele acessa a lista, **Then** o sistema
   exibe uma mensagem indicando que não há tarefas cadastradas.
3. **Given** um usuário com tarefas de outro usuário no sistema, **When** ele acessa
   a lista, **Then** vê apenas as suas próprias tarefas.

---

### User Story 3 - Marcar Tarefa como Concluída (Priority: P3)

Um usuário quer registrar que finalizou uma tarefa, mudando seu status de "pendente"
para "concluída".

**Why this priority**: Complementa o ciclo de vida de uma tarefa; sem isso o usuário
não consegue distinguir o que já foi feito.

**Independent Test**: Pode ser testado marcando uma tarefa existente como concluída e
verificando que o status é atualizado na lista.

**Acceptance Scenarios**:

1. **Given** uma tarefa com status "pendente", **When** o usuário a marca como concluída,
   **Then** o status muda para "concluída" e essa alteração é persistida.
2. **Given** uma tarefa já concluída, **When** o usuário tenta marcá-la novamente,
   **Then** o sistema não altera o estado e pode indicar que já está concluída.
3. **Given** um usuário tentando marcar a tarefa de outro usuário, **When** faz a ação,
   **Then** o sistema rejeita a operação com mensagem de erro apropriada.

---

### User Story 4 - Deletar Tarefa (Priority: P4)

Um usuário quer remover permanentemente uma tarefa da sua lista.

**Why this priority**: Funcionalidade de limpeza essencial, porém não bloqueia o valor
central de criar e gerenciar tarefas.

**Independent Test**: Pode ser testado deletando uma tarefa existente e confirmando que
ela não aparece mais na lista do usuário.

**Acceptance Scenarios**:

1. **Given** uma tarefa existente do usuário, **When** ele confirma a exclusão,
   **Then** a tarefa é removida permanentemente e não aparece mais na lista.
2. **Given** um usuário tentando deletar a tarefa de outro usuário, **When** faz a ação,
   **Then** o sistema rejeita a operação com mensagem de erro apropriada.

---

### Edge Cases

- O que acontece quando o título ultrapassa o limite de caracteres?
- Como o sistema se comporta se a descrição for enviada em branco (campo opcional)?
- O que ocorre ao tentar acessar as tarefas de outro usuário diretamente por ID?
- Como o sistema lida com requisições simultâneas de deleção da mesma tarefa?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema DEVE permitir que um usuário autenticado crie uma tarefa
  informando título (obrigatório) e descrição (opcional).
- **FR-002**: O sistema DEVE associar automaticamente cada tarefa ao usuário que a criou.
- **FR-003**: O sistema DEVE impedir a criação de tarefas sem título.
- **FR-004**: O usuário DEVE poder listar todas as suas tarefas, visualizando título,
  descrição e status de cada uma.
- **FR-005**: A listagem DEVE exibir apenas as tarefas pertencentes ao usuário autenticado.
- **FR-006**: O usuário DEVE poder marcar uma tarefa como concluída.
- **FR-007**: O sistema DEVE persistir a mudança de status da tarefa.
- **FR-008**: O usuário DEVE poder deletar uma tarefa própria permanentemente.
- **FR-009**: O sistema DEVE rejeitar operações de alteração ou exclusão em tarefas que
  não pertencem ao usuário autenticado.
- **FR-010**: O título de uma tarefa DEVE ter no máximo 255 caracteres.

### Key Entities

- **Usuário**: Representa a pessoa autenticada no sistema; possui identificador único,
  credenciais de acesso e uma coleção de tarefas.
- **Tarefa**: Unidade de trabalho com título (obrigatório), descrição (opcional), status
  (pendente/concluída), data de criação, data de atualização e referência ao usuário dono.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Um usuário consegue criar, listar, concluir e deletar uma tarefa em menos
  de 2 minutos no total, do início ao fim do fluxo.
- **SC-002**: 100% das operações sobre tarefas rejeitam tentativas de acesso a registros
  de outros usuários.
- **SC-003**: A lista de tarefas de um usuário com até 100 registros é exibida em menos
  de 2 segundos.
- **SC-004**: Nenhuma tarefa criada por um usuário aparece na lista de outro usuário.
- **SC-005**: Ao menos 95% das tentativas de criação com dados válidos resultam em
  sucesso sem necessidade de repetição.

## Assumptions

- O sistema já possui um mecanismo de autenticação; esta feature assume que o usuário
  está autenticado antes de qualquer operação com tarefas.
- A descrição da tarefa é um campo opcional — ausência de descrição não impede a criação.
- O status inicial de toda tarefa é "pendente" no momento da criação.
- A operação de deleção é permanente (sem lixeira ou soft delete).
- A listagem não exige paginação no escopo desta feature (assumido volume baixo inicial);
  paginação pode ser adicionada como evolução futura.
- Ordenação padrão da lista: tarefas mais recentes primeiro.
