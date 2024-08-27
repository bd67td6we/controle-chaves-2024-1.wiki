# 1. Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução Projeto Keys.

Ele também possui como objetivo a elucidação das questões relacionadas à implementação arquitetônica do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo do Projeto
Este projeto tem como finalidade suprir a necessidade de  controle e gerenciamento da entrega e posse das chaves em uma 
instituição de ensino

A direção busca uma solução em software para substituir um sistema previamente implementado, sendo que, deve possuir
como característica fundamental a confiabilidade

O software, a ser implementado, deve monitorar a esperança e atividades escolares dos alunos mantendo os responsáveis
informados.

# 2. Posição
## 2.1 Oportunidade de Negócios
Em um ambiente onde a segurança é primordial, cada entrega de chave requer um controle minucioso. Nossa aplicação web
oferece uma plataforma centralizada, onde cada solicitação, entrega a devolução de chaves são registradas de forma
sistemática. Adeus aos registros em papel propensos a erros e á confusão de comunicação. Com a nossa solução, cada passo é
digitalizado, rastreável e facilmente acessível.

## 2.2 Instrução do Problema

|O problema seria| dificuldade de controlar entrega/posse das chaves |
|----------------|----------|
|**que afeta**| servidores e alunos |
|**cujo impacto é**| atrasar aula, não ter limpeza dos ambientes, não saber com quem está a chave e troca de fechadura
|**e uma boa solução seria**| uma aplição web para o cadastro das entregas e posse das chaves|

# 2.3 Instrução de posição do produto
|para|***os servidores e alunos***|
|----|----------------------------|
|Que| Necessita de uma ferramenta para o controle das entregas e posse das chaves|
|O  | Projeto keys é uma aplicação web|
|Que| indentifica o servidor e/ou aluno de posse da chave e o momento(data e hora) de entrega e devolução. |
|Diferente do| método atual e manual |
|Nosso produto| é uma alternativa segura e eficiente para o controle de entrega/posse das chaves. |
  
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![xvideos](https://github.com/bd67td6we/controle-chaves-2024-1/assets/163913417/bf440d4f-ca2c-4537-b476-77f2458e1707)

## 2.1 Atores de casos de Uso

|Ator| Descrição |
|----------------|----------|
|Usuário| É o perfil comum de aceso ao sistema:alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos|
|Vigilante|Perfil responsável por gerenciar posse das chaves|

# 3.1 Classe
# 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaboração entres as classes para executar suas funções dentro do sistema.
# 3.2.1 Cartão CRC

![Captura de tela 2024-08-20 160925](https://github.com/user-attachments/assets/def2f05a-ea7d-452f-b2d8-4ee907ff6c5d)

### 3.2.2 Lógica das responsabilidades
**Classe**: Posse
**Responsabilidades**: cadastrar( ) - Cadastrar a posse de uma Chave
para um usuário
- Verificar se o usuário(matricula) existe.
- Criar objeto usuário com a matricula repassada
- Verificar se o usuário(código) existe.
- Criar objeto chave Verificar se a chave está disponível
- Verificar se o usuário tem autorização.
- Add data de entrega da chave
- Mudar a Chave para indisponível. 

**Responsabilidades**: devolver( ) - retirar a posse da Chave
de um usuário.
- Verificar se a chave existe.
- Cadastrar a data de devolução da chave
- Mudar a chave para disponível

**Responsabilidades**: Transferir( ) - transferir a posse da Chave para um usuário para outro usuário
- Certifica-se de que a chave está sob posse de usuário.
- garantir a transferência posse da chave para o usuário.
- alterar a posse da chave para o novo usuário.
- informar o novo usuário sobre a posse da chave, e informar o usuário anterior sobre a transferência se necessario.*