# CAMAAR - Principais Features

## Introdução
O sistema CAMAAR (Sistema para Avaliação de Atividades Acadêmicas Remotas do CIC - Ciência da Computação) foi desenvolvido com o objetivo de facilitar a avaliação de atividades acadêmicas realizadas remotamente, proporcionando uma plataforma eficiente e intuitiva para alunos e professores.

## Features

### 1. Cadastro de Usuários
#### Cadastro de Alunos
**Descrição**: Permite que alunos se cadastrem no sistema para acessar as avaliações de suas turmas.
- **Campos**: Nome, email, matrícula, senha.
- **Validações**: Unicidade do email e da matrícula.
- **Notificações**: Envio de email de confirmação após o cadastro.

#### Cadastro de Professores
**Descrição**: Permite que professores se cadastrem no sistema para criar e gerenciar avaliações.
- **Campos**: Nome, email, senha.
- **Validações**: Unicidade do email.
- **Notificações**: Envio de email de confirmação após o cadastro.

### 2. Autenticação e Autorização
#### Login de Usuários
**Descrição**: Permite que alunos e professores façam login no sistema.
- **Campos**: Matricula, senha.
- **Redirecionamento**: Página inicial correspondente ao papel do usuário (aluno ou professor).

#### Logout de Usuários
**Descrição**: Permite que alunos e professores façam logout do sistema de forma segura.
- **Funcionalidade**: Encerramento da sessão do usuário e redirecionamento para a página de login.

### 3. Gerenciamento de Disciplinas e Turmas
#### Cadastro de Disciplinas
**Descrição**: Permite que administradores cadastrem disciplinas no sistema.
- **Campos**: Nome, código da disciplina.
- **Validações**: Unicidade do código da disciplina.

#### Cadastro de Turmas
**Descrição**: Permite que administradores cadastrem turmas no sistema.
- **Campos**: Nome, ano, semestre, disciplina associada à turma.
- **Validações**: Combinação única de nome, ano e semestre para cada turma.

### 4. Gerenciamento de Avaliações
#### Criação de Avaliações
**Descrição**: Permite que professores criem avaliações para suas turmas.
- **Campos**: Título, descrição, data de criação, data de entrega, turma associada.

#### Responder Avaliações
**Descrição**: Permite que alunos respondam às avaliações de suas turmas.
- **Funcionalidades**: Visualização de avaliações pendentes, submissão de respostas com data e hora registradas.

### 5. Relatórios e Feedback
#### Visualização de Resultados
**Descrição**: Permite que alunos visualizem os resultados de suas avaliações.
- **Funcionalidades**: Acesso a uma página de resultados com notas e feedback do professor.

#### Geração de Relatórios
**Descrição**: Permite que professores gerem relatórios de desempenho dos alunos.
- **Funcionalidades**: Seleção de turma e período para geração de relatórios com notas e desempenho dos alunos.

### 6. Notificações
#### Notificações de Novas Avaliações
**Descrição**: Envia notificações por email para alunos quando uma nova avaliação é criada.
- **Funcionalidades**: Envio automático de email para alunos da turma.

#### Notificações de Resultados de Avaliações
**Descrição**: Envia notificações por email para alunos quando os resultados de suas avaliações são publicados.
- **Funcionalidades**: Envio automático de email após publicação dos resultados pelo professor.

### 7. Templates de Avaliações
#### Criação de Templates
**Descrição**: Permite que professores criem templates de avaliações reutilizáveis.
- **Campos**: Título, descrição, perguntas do template.
- **Funcionalidades**: Disponibilidade para uso em futuras avaliações.

#### Utilização de Templates
**Descrição**: Permite que professores utilizem templates para criar novas avaliações.
- **Funcionalidades**: Seleção de template existente, preenchimento automático das perguntas da avaliação.

## Tecnologias Utilizadas
- **Linguagem de programação**: Ruby on Rails
- **Banco de dados**: PostgreSQL
- **Servidor de aplicação**: Heroku, AWS, etc.
- **Sistema de controle de versão**: GitHub
- **Ferramentas de CI/CD**: GitHub Actions
- **Frameworks de front-end**: HTML, CSS, JavaScript

## Requisitos de Qualidade
- **Responsividade**: O sistema deve ser acessível em diferentes dispositivos (desktop, tablet, smartphone).
- **Segurança**: Garantia da segurança dos dados dos usuários através de criptografia e controle de acesso.
- **Disponibilidade e Escalabilidade**: Suporte a um grande número de usuários simultâneos.
- **Tempo de Resposta**: Menos de 2 segundos para operações comuns.
- **Manutenibilidade e Extensibilidade**: Suporte a futuras melhorias e adições de funcionalidades.