Este diagrama representa a estrutura de dados para o cenário do Sistema de Lista de Tarefas, incluindo Histórico de Tarefas, categorias e subcategorias.

## Entidades:
### Usuário:
  * Atributos: ID, Nome de Usuário, E-mail, Senha.
  * Relacionamentos: Um usuário pode possuir várias tarefas.
  * Chave Estrangeira: ID do Usuário na entidade Tarefa.
### Tarefa:
  * Atributos: ID, Título, Descrição, Data de Vencimento, Status, ID da Categoria.
  * Relacionamentos: Uma tarefa pertence a uma categoria.
  * Chave Estrangeira: ID da Categoria na entidade Tarefa.
### Categoria:
  * Atributos: ID, Nome.
  * Relacionamentos: Uma categoria pode conter várias subcategorias.
  * Chave Estrangeira: ID da Categoria Pai na entidade Subcategoria.
### Subcategoria:
  * Atributos: ID, Nome, ID da Categoria Pai.
  * Relacionamentos: Uma subcategoria pertence a uma categoria.
### Histórico de Tarefas:
  * Atributos: ID, ID da Tarefa, Data e Hora da Ação, Ação (por exemplo, criação, edição, exclusão).
  * Relacionamentos: Uma tarefa possuí vários históricos.
  * Chave Estrangeira: ID da Tarefa na entidade Histórico de Tarefas.