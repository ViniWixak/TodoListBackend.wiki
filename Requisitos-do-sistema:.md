## Requisitos Funcionais:

### 1. Cadastro de Usuários:
   * Os usuários podem se cadastrar na plataforma inserindo informações como nome, email e senha.
### 2. Autenticação de Usuários:
   * Os usuários podem fazer login na plataforma utilizando suas credenciais cadastradas.
### 3. Gestão de Tarefas:
   * Os usuários podem adicionar novas tarefas ao sistema, especificando o título, descrição e categoria da tarefa.
   * As tarefas podem ser marcadas como concluídas ou não concluídas.
   * Os usuários podem editar as informações das tarefas, incluindo título, descrição e categoria.
   * As tarefas podem ser excluídas pelo usuário.
### 4. Organização por Categorias e Subcategorias:
   * As tarefas podem ser associadas a categorias e subcategorias predefinidas, como "Algoritmos e técnicas de programação", "Estruturas de dados", "Frontend", "Backend" e "Infraestrutura".
   * Os usuários podem visualizar suas tarefas organizadas por categoria e subcategoria.
### 5. Persistência de Dados:
   * As informações das tarefas, categorias e usuários devem ser armazenadas de forma persistente em um banco de dados.
### 6. Relatórios:
   * Os usuários podem gerar relatórios que mostram o progresso das tarefas concluídas e pendentes por categoria e subcategoria.


## Requisitos Não Funcionais:

### 1. Segurança:
   * As informações dos usuários devem ser protegidas por meio de técnicas de criptografia durante o armazenamento e transmissão.
   * A autenticação deve ser segura para prevenir acessos não autorizados.
### 2. Desempenho:
   * A aplicação deve ser responsiva e garantir um tempo de resposta aceitável para as operações do usuário.
   * O banco de dados deve ser otimizado para garantir uma rápida recuperação e armazenamento de dados.
### 3. Escalabilidade:
   * A aplicação deve ser projetada para escalar horizontalmente, permitindo lidar com um grande número de usuários e tarefas simultaneamente.
### 4. Disponibilidade:
   * A aplicação deve garantir alta disponibilidade, minimizando o tempo de inatividade e interrupções do serviço.
   * O uso do Azure Kubernetes Services pode contribuir para garantir a disponibilidade da aplicação por meio de escalabilidade automática e gerenciamento eficiente de contêineres.
### 5. Usabilidade:
   * A interface do usuário deve ser intuitiva e fácil de usar, permitindo que os usuários naveguem facilmente pelas funcionalidades da aplicação.
   * As operações de adição, edição e exclusão de tarefas devem ser simples e diretas.