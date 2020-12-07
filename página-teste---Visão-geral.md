## Aplicação Mobile

### Visão Geral

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/visao_geral.png)

Será utilizada uma arquitetura em camadas, sendo elas:
#### Camada do Cliente
Responsável pela interação do cliente com o sistema. Ela possui um módulo principal que é aplicação mobile, desenvolvida com React Native e Expo. Além disso, esse módulo possui dois submódulos: Interação e Conexão com a API Rest.
#### Camada Lógica
Essa camada é responsável pela implementação das regras de negócio do sistema. Ela é composta por um módulo principal: A API Rest. Esse módulo é composto por três submódulos: Controlador, Modelo e Acesso de Dados.
#### Camada de Dados
É a camada responsável por realizar a persistência de dados do sistema. Ela é composta por um módulo: O Banco de Dados SQL.