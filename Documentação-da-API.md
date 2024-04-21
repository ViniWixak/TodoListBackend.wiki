A API do Sistema de Lista de Tarefas fornece endpoints para gerenciamento de tarefas, categorias e usuários. Utiliza autenticação JWT para garantir a segurança dos dados.

## Autenticação
 ### POST /api/auth/login
  * Descrição: Autentica um usuário e retorna um token JWT válido.
  * Body: { "email": "string", "password": "string" }
  * Response: { "token": "string" }

## Tarefas
 ### GET /api/tasks
  * Descrição: Retorna todas as tarefas do usuário autenticado.
  * Authorization: Bearer Token
  * Response: Lista de tarefas

 ### POST /api/tasks
  * Descrição: Adiciona uma nova tarefa.
  * Authorization: Bearer Token
  * Body: { "title": "string", "description": "string", "dueDate": "string", "categoryId": "int" }
  * Response: Tarefa criada

 ### GET /api/tasks/{id}
  * Descrição: Retorna uma tarefa específica pelo ID.
  * Authorization: Bearer Token
  * Response: Tarefa

 ### PUT /api/tasks/{id}
  * Descrição: Atualiza uma tarefa existente.
  * Authorization: Bearer Token
  * Body: { "title": "string", "description": "string", "dueDate": "string", "categoryId": "int" }
  * Response: Tarefa atualizada

### DELETE /api/tasks/{id}
  * Descrição: Exclui uma tarefa.
  * Authorization: Bearer Token
 
## Categorias
 ### GET /api/categories
  * Descrição: Retorna todas as categorias e subcategorias.
  * Authorization: Bearer Token
  * Response: Lista de categorias e subcategorias

 ### POST /api/categories
  * Descrição: Adiciona uma nova categoria.
  * Authorization: Bearer Token
  * Body: { "name": "string" }
  * Response: Categoria criada

 ### GET /api/categories/{id}
  * Descrição: Retorna uma categoria específica pelo ID.
  * Authorization: Bearer Token
  * Response: Categoria

 ### PUT /api/categories/{id}
  * Descrição: Atualiza uma categoria existente.
  * Authorization: Bearer Token
  * Body: { "name": "string" }
  * Response: Categoria atualizada

 ### DELETE /api/categories/{id}
  * Descrição: Exclui uma categoria e suas subcategorias.
  * Authorization: Bearer Token

## Usuários
 ### GET /api/users/{id}
  * Descrição: Retorna informações do usuário pelo ID.
  * Authorization: Bearer Token
  * Response: Usuário

 ### PUT /api/users/{id}
  * Descrição: Atualiza informações do usuário.
  * Authorization: Bearer Token
  * Body: { "username": "string", "email": "string" }
  * Response: Usuário atualizado

 ### DELETE /api/users/{id}
  * Descrição: Exclui o usuário e suas tarefas.
  * Authorization: Bearer Token

## Notas
 * Todos os endpoints que requerem autenticação precisam de um token JWT válido no cabeçalho Authorization no formato Bearer Token.
 * Os campos dueDate devem ser fornecidos no formato "YYYY-MM-DD".
 * Para adicionar uma tarefa, é necessário fornecer o categoryId correspondente à categoria desejada.
 * Para adicionar uma categoria, não é necessário fornecer um parentId.
 * Apenas o usuário autenticado pode acessar, adicionar, atualizar ou excluir suas próprias tarefas e categorias.