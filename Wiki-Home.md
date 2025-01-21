# Sprint 1 - Sistema CAMAAR

## Introdução
Esta wiki documenta o trabalho realizado na Sprint 1 do projeto CAMAAR, que é um sistema para avaliação de atividades acadêmicas remotas do CIC - Ciência da Computação. O sistema foi desenvolvido em Ruby on Rails e utiliza BDD com Cucumber para garantir a qualidade do software.

## Histórias de Usuário
As seguintes histórias de usuário foram levantadas nesta sprint:

1. **Cadastrar usuários do sistema**
2. **Importar dados do SIGAA**
3. **Responder formulário**
4. **Gerar relatório do administrador**
5. **Criar template de formulário**
6. **Criar formulário de avaliação**
7. **Sistema de Login**
8. **Sistema de definição de senha**
9. **Sistema de gerenciamento por departamento**
10. **Redefinição de senha**
11. **Atualizar base de dados com os dados do SIGAA**
12. **Visualização de formulários para responder**
13. **Visualização de resultados dos formulários**
14. **Visualização dos templates criados**
15. **Edição e deleção de templates**
16. **Criação de formulário para docentes ou discentes**

## Cenários BDD com Cucumber
### 1. Sistema de Login

Feature: Sistema de Login
  As um Usuário do sistema
  I want acessar o sistema utilizando um e-mail ou matrícula e uma senha já cadastrada
  In order to responder formulários ou gerenciar o sistema

  Scenario: Login bem-sucedido como administrador
    Given que eu estou na página de login
    When eu preencho o campo "email" com "admin@example.com"
    And eu preencho o campo "senha" com "senha123"
    And eu clico em "Entrar"
    Then eu devo ver o menu lateral com a opção "Gerenciamento"

  Scenario: Login bem-sucedido como aluno
    Given que eu estou na página de login
    When eu preencho o campo "email" com "aluno@example.com"
    And eu preencho o campo "senha" com "senha123"
    And eu clico em "Entrar"
    Then eu devo ver a aba "Avaliações"

### 2.Gerenciamento de Senha
Feature: Gerenciamento de Senha
  As um Usuário
  I want definir ou redefinir minha senha
  In order to acessar o sistema

  Scenario: Definição inicial de senha
    Given que eu recebi um email de cadastro
    When eu clico no link de definição de senha
    And eu preencho o campo "nova_senha" com "senha123"
    And eu preencho o campo "confirmar_senha" com "senha123"
    And eu clico em "Definir Senha"
    Then eu devo ver a mensagem "Senha definida com sucesso"

  Scenario: Redefinição de senha
    Given que eu cliquei em "Esqueci minha senha"
    When eu preencho o campo "email" com "usuario@example.com"
    And eu clico em "Enviar email de recuperação"
    Then eu devo receber um email com instruções para redefinir a senha

### 3. Importação de Dados do SIGAA
Feature: Importação de Dados do SIGAA
  As um Administrador
  I want importar dados de turmas, matérias e participantes do SIGAA
  In order to alimentar a base de dados do sistema

  Scenario: Importação bem-sucedida de dados
    Given que eu estou logado como administrador
    And eu estou na página de "Importação"
    When eu seleciono o arquivo JSON do SIGAA
    And eu clico em "Importar Dados"
    Then eu devo ver a mensagem "Dados importados com sucesso"
    And os novos registros devem aparecer no sistema

### 4.Gerenciamento de Formulários
Feature: Gerenciamento de Formulários
  As um Administrador
  I want criar e gerenciar templates e formulários de avaliação
  In order to avaliar o desempenho das turmas

  Scenario: Criar template de formulário
    Given que eu estou logado como administrador
    And eu estou na página de "Templates"
    When eu clico em "Novo Template"
    And eu preencho o campo "nome" com "Avaliação Semestral"
    And eu adiciono questões ao template
    And eu clico em "Salvar Template"
    Then eu devo ver o novo template na lista de templates

  Scenario: Criar formulário para turma
    Given que eu estou na página de "Formulários"
    When eu clico em "Novo Formulário"
    And eu seleciono o template "Avaliação Semestral"
    And eu seleciono a turma "Programação 1"
    And eu seleciono o tipo "Discente"
    And eu clico em "Criar Formulário"
    Then eu devo ver o novo formulário na lista de formulários

### 5. Responder Formulário
Feature: Responder Formulário
  As um Participante de uma turma
  I want responder o questionário sobre a turma
  In order to submeter minha avaliação

  Scenario: Responder formulário completo
    Given que eu estou logado como aluno
    And eu estou na página de "Avaliações"
    When eu seleciono o formulário pendente
    And eu preencho todas as questões
    And eu clico em "Enviar Avaliação"
    Then eu devo ver a mensagem "Avaliação enviada com sucesso"

### 6. Gerenciamento por Departamento
Feature: Gerenciamento por Departamento
  As um Administrador
  I want gerenciar somente as turmas do meu departamento
  In order to avaliar o desempenho das turmas no semestre atual

  Scenario: Visualizar turmas do departamento
    Given que eu estou logado como administrador do departamento "CIC"
    When eu acesso a página de "Turmas"
    Then eu devo ver apenas as turmas do departamento "CIC"

### 7. Visualização de Resultados
Feature: Visualização de Resultados
  As um Administrador
  I want visualizar e exportar os resultados das avaliações
  In order to analisar o desempenho das turmas

  Scenario: Exportar resultados em CSV
    Given que eu estou na página de "Resultados"
    When eu seleciono um formulário específico
    And eu clico em "Exportar CSV"
    Then eu devo receber um arquivo CSV com os resultados

### 8. Gerenciamento de Templates
Feature: Gerenciamento de Templates
  As um Administrador
  I want editar e deletar templates que eu criei
  In order to manter os templates organizados

  Scenario: Editar template existente
    Given que eu estou na página de "Templates"
    When eu seleciono um template para edição
    And eu modifico as questões do template
    And eu clico em "Salvar Alterações"
    Then eu devo ver as alterações refletidas no template

  Scenario: Deletar template
    Given que eu estou na página de "Templates"
    When eu seleciono um template para deleção
    And eu confirmo a deleção
    Then eu não devo mais ver o template na lista

## Estrutura do Projeto e Configuração
### Estrutura do Diretório
* features/
> step_definitions/
> >  login_steps.rb
> > password_management_steps.rb
> > import_data_steps.rb
> > form_management_steps.rb
> >  answer_form_steps.rb
> >  department_management_steps.rb
> >  results_management_steps.rb
> > template_management_steps.rb

> support/
> > > env.rb
> > > hooks.rb

> scenarios/
> > >  login.feature
> > > password_management.feature
> > > import_data.feature
> > > form_management.feature
> > > answer_form.feature
> > >  department_management.feature
> > > results_management.feature
> > > template_management.feature

### Configuração do Ambiente (env.rb)
require 'cucumber/rails'
require 'capybara/cucumber'

World(FactoryBot::Syntax::Methods) if defined?(FactoryBot)

DatabaseCleaner.strategy = :transaction

Before do
  DatabaseCleaner.start
end

After do |scenario|
  DatabaseCleaner.clean
end

## Passos para Rodar e Testar o Projeto
### Instalar as gems:
bash -
bundle install

### Configurar o Banco de Dados:
rails db:create
rails db:migrate

### Rodar o Servidor Rails:
rails server

## Conclusão
Este documento serve como guia para a Sprint 1 do projeto CAMAAR, detalhando as histórias de usuário, cenários BDD com Cucumber, estrutura do projeto e passos para rodar e testar o sistema. Se houver dúvidas ou necessidade de mais informações, por favor, entre em contato com o time de desenvolvimento.
