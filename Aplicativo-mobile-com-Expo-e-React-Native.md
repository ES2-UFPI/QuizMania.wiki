# Introdução
Expo é uma framework e uma plataforma para aplicações React Native. É um conjunto de ferramentas e serviços criados em torno de plataformas React Native e nativas que ajudam você a desenvolver, construir, implantar e iterar rapidamente em aplicativos iOS, Android e web a partir da mesma base de código JavaScript / TypeScript.

Os tutoriais deste módulo estão divididos em 3 partes: 
1) **Setup**: instalação do framework e ferramentas adicionais; 
2) **Criando um app**: como partir de um template criar um app;
3) **Iniciando o servidor Expo e teste no dispositivo móvel**: como ver em tempo real o código que está sendo desenvolvido na plataforma mobile
4) **Realizando requisições para uma API Rest**: como realizar acessos a endpoint de uma API Rest através do aplicativo;

# Setup
Para iniciar a configuração, devemos instalar a versão mais atual do NodeJS na nossa máquina. Abaixo temos os passos para realizar essa instalação de acordo com seu sistema operacional.

## Windows
1) Acesse o site do [NodeJS](https://nodejs.org/)
2) Faça o download da versão LTS(mais estável)
3) Instale na sua máquina
4) Pronto. Node e NPM estão instalados na sua máquina
## Linux
1) Execute os seguintes comandos:

`sudo apt-get update`

`sudo apt-get install nodejs`

2) Aguarde a instalação
3) Pronto. Node e NPM estão instalados na sua máquina

## Verificando a instalação do Node
Para sabermos se a instalação foi feita com sucesso, digite o seguinte comando no seu terminal e veja se o retorno é a versão do node que você instalou

`node -v`


## Instalando o Expo
1) Para realizar a instalação é bem simples: Basta abrir seu terminal e digitar o seguinte comando:

`npm install -g expo-cli`

2) Aguarde o download e a instalação do Expo.
3) Após concluída a instalação, digite o seguinte comando para verificar se a instalação do Expo foi feita com sucesso:

`expo whoami`

O resultado esperado é que apareça uma mensagem dizendo que você não está logado com sua conta do Expo.



# Criando um app e persistindo dados localmente
## Criando nosso primeiro projeto
1) Para criar um novo projeto, digite o seguinte comando no seu terminal:

`expo init 'nome_do_projeto'`

2) Selecione o template que você irá utilizar (Recomendamos o blank)
3) Aguarde o download e a instalação das dependências do projeto
4) Concluída a etapa 3, se tudo ocorrer bem, digite o seguinte comando:

`cd nome_do_projeto`

5) Pronto. Você já está na pasta raiz do seu projeto.
 
# Iniciando o servidor Expo e teste no dispositivo móvel
1) Dentro da pasta do seu projeto, digite o seguinte comando:

`expo start`

2) Feito isso, na página que será aberta no navegador, selecione uma das 3 opções de conexão:
* Tunnel: Faz uma conexão entre o servidor Expo e o dispositivo móvel através da internet
* Lan: Faz uma conexão entre o servidor Expo e o dispositivo móvel através de uma rede local
* Local: Faz uma conexão entre o servidor Expo e o dispositivo móvel através de uma conexão USB