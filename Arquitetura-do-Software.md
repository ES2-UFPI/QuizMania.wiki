# Visão Geral
![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/visao_geral.png)

Será utilizada uma arquitetura em camadas, sendo elas:
#### Camada do Cliente
Responsável pela interação do cliente com o sistema. Ela possui um módulo principal que é aplicação mobile, desenvolvida com React Native e Expo. Além disso, esse módulo possui dois submódulos: Interação e Conexão com a API Rest.
#### Camada Lógica
Essa camada é responsável pela implementação das regras de negócio do sistema. Ela é composta por um módulo principal: A API Rest. Esse módulo é composto por três submódulos: Controlador, Modelo e Acesso de Dados.
#### Camada de Dados
É a camada responsável por realizar a persistência de dados do sistema. Ela é composta por um módulo: O Banco de Dados SQL.

***


# Detalhamento dos Módulos
![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/modulos-detalhamento.png)

## Aplicação Mobile
[INSERIR DETALHAMENTO AQUI]

## API Rest
Este é um módulo da camada lógica responsável por receber requisições HTTP da aplicação cliente, analisá-las e coordenar requisições e alterações à camada de dados persistida em um banco de dados SQL. O módulo será executado em uma aplicação em nuvem, como mostra em o Diagrama de Implantação (próximo tópico). Os principais sub-módulos incluem:

### Modelo
Determina quais dados definem um determinado objeto (por exemplo, o Personagem do Usuário) a ser persistido no banco de dados. Utiliza-se de um subconjunto de dados, chamado _Data Transfer Object_ (DTO), o qual contém as informações expostas para a aplicação cliente.

Ainda, o Modelo também guia o DB Context (mais detalhes no [tutorial](https://github.com/ES2-UFPI/QuizMania/wiki/Web-API-com-ASP.NET-Core)) sobre quais os tipos de dados persistidos no banco de dados, além de serializar as informações a serem devolvidas na resposta HTTP.

### Controle
O sub-módulo de controle é reponsável por disponibilizar uma API Rest na Web com métodos de consulta, criação, alteração e remoção de objetos camada de dados. É o sub-módulo de controle que aciona o DB Context para enviar e receber _queries_ ao banco de dados.

### DB Context
Este sub-módulo detém a conexão para com camada de persistência de dados. Através do seu conhecimento sobre o modelo de dados ao qual provê suas funcionalidades, é capaz de ler e escrever em entradas do banco de dados.

## Banco de Dados
A aplicação utilizará um banco de dados SQL hospedado na nuvem (Microsoft Azure), como mostra o Diagrama de Implantação.
Este módulo possui baixa complexidade, apenas forneçando um serviço de persistência de dados a serem utilizados (lidos e escritos) pela camada lógica rodando da API Rest.


***

# Diagrama de Implantação

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/diagrama-implantacao.png)