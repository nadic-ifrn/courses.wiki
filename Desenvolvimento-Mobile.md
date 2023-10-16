# 🤔 O que é?

Hoje em dia, é comum para todo mundo ter um *smartphone* na mão, pronto para ser usado em quase todas as situações. À medida que os dias passam, cada vez mais aplicativos estão disponíveis, e, ao mesmo tempo, mais problemas surgem, estimulando a criação de novas soluções. E é nesse momento que entra em cena o desenvolvedor de aplicativos para dispositivos móveis. Eles são os responsáveis por programar soluções para resolver problemas do dia a dia e também desafios maiores.

Mas, ao mergulhar no mundo móvel, nos deparamos com um problema: existem **muitos** tipos de dispositivos e versões de sistemas operacionais diferentes. Como a gente faz pra lidar com isso? Bem, a maior parte deste curso vai focar no desenvolvimento de aplicativos híbridos. Isso quer dizer que iremos desenvolver um único código e ele irá ser utilizado em aplicativos **tanto para iOS quanto para Android.** À medida que você for lendo os próximos conteúdos, vai entender como isso é possível, e ainda vai conhecer o React Native, que é uma ferramenta poderosa pra ajudar a resolver esse desafio.

# ⚛️ React Native e Expo

# 🔨 Preparando o ambiente

O objetivo deste conteúdo é esclarecer como se preparar para desenvolver em React Native, desde a configuração do ambiente até a criação do primeiro diretório.

Vamos abordar a configuração do ambiente nos três principais sistemas operacionais: Linux, Windows e MacOS.

## 🪟 Windows
Para iniciar o desenvolvimento mobile no Windows, é necessário atender a alguns requisitos mínimos. Abaixo, explicaremos como instalar as dependências necessárias para executar o primeiro projeto em React Native usando [Expo](https://docs.expo.dev/).

*Atualmente, recomenda-se executar o Expo usando o comando **`npx expo`**, sem a necessidade de instalar um pacote adicional.*

### Dependências

- Node.js
- Node Package Manager (npm)
- Git

#### Git

Começaremos pela instalação do Git. [Clique aqui](https://git-scm.com/download/win) para ser redirecionado à página de download para Windows. Selecione o instalador de acordo com a arquitetura do seu sistema: 32 ou 64 bits.

- No primeiro passo, serão apresentados os termos de uso da aplicação.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/be1b46e3-b740-4d67-9129-49b9b4b35015)

Captura feita em 04/10/2023

- Em seguida, será solicitado o diretório de instalação. É recomendável que você utilize o padrão para facilitar configurações futuras.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/dbedc8a5-481a-4595-af15-77422660826a)

Captura feita em 04/10/2023

- Aqui pode ser utilizada a configuração padrão. Se desejar, marque a opção "Additional Icons - On the Desktop" para criar um atalho na área de trabalho do sistema.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/0d54423d-241c-4519-ab61-bf29d3255555)

- Você pode optar por não criar um atalho no Menu Iniciar do Windows, marcando "Don't create a Start Menu folder" e também pode escolher o nome do atalho.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/d1e99c71-6682-403c-80a7-4651684c33c2)

Captura feita em 04/10/2023

- Aqui você pode escolher o editor de texto padrão para comandos Git. O Vim é leve, mas não é muito intuitivo. Pode ser interessante utilizar o Notepad ou o VSCode.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/f18f3868-fb23-485c-810d-695a8c158eaa)

Captura feita em 04/10/2023

- Ao iniciar um repositório Git, é criada automaticamente uma branch padrão chamada de "master". É possível alterar esse nome para qualquer outro utilizando a segunda opção, sendo "main" a opção mais comumente utilizada.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/7b3f6555-d001-4307-a5ea-4f697928a5d7)

Captura feita 04/10/2023

- Você pode escolher como o Git será executado. **ATENÇÃO:** A opção padrão irá alterar as variáveis de ambiente do seu sistema, mas é a opção mais recomendada, pois você poderá usar o Git em outros terminais além do *Git Bash*.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/f1721155-ace1-4aa4-8084-6fad0ca5ea98)

Captura feita 04/10/2023

- Você pode escolher entre usar um algoritmo de conexão SSH já embutido no Git ou utilizar um externo. É recomendado que seja utilizado o integrado.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/bff2dba5-8a22-43b9-a2c9-0f903d3f9f05)

Captura feita em 04/10/2023

- Você poderá escolher o tipo de validação de certificados que será utilizado. É recomendado utilizar a opção padrão (OpenSSL).

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/468ef087-aac9-4f15-9b0e-b022e5003979)

Captura feita em 04/10/2023

- Aqui, você pode escolher como o Git irá tratar os fins de linha em arquivos de texto. A primeira opção, que é a padrão, é recomendada para cross-platform.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/9937976c-14f4-4ed1-8645-2c482e8cd96d)

Captura feita em 04/10/2023

- É possível escolher qual emulador de terminal você deseja utilizar com o Git Bash. No entanto, é recomendado que você use o MinTTY devido a limitações com caracteres unicode e execução de scripts do CMD.

![Captura feita em 04/10/20230](https://github.com/nadic-ifrn/courses/assets/95248045/520418f1-fdfa-453e-b59b-2241fb5374b7)

Captura feita em 04/10/2023

- Abaixo, você irá decidir como tratar o comando git pull. É recomendado que utilize a opção padrão.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/b74c1041-cd9e-486b-b62f-6b1be09a5786)

Captura feita em 04/10/202

- Se desejar, você pode utilizar o gerenciador de credenciais do Git.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/3e2fe748-d062-4c55-be73-0e35de07393a)

Captura feita em 04/10/2023

- Aqui, você pode utilizar funcionalidades do Git, como Symbolic Links e Caching. Para este guia, iremos utilizar apenas o caching do sistema.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/ff3cbe29-8a0b-477b-a837-b580b2a108d5)

Captura feita em 04/10/2023

- Essas funcionalidades são experimentais no momento. Utilize por sua conta e risco.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/0bd397c0-530c-4c6c-80d7-223c08fa2dcf)

Captura feita em 04/10/2023

Com isso, o Git já será instalado e estará pronto para uso. Agora iremos partir para o próximo passo.

#### Node.js

Para utilizar JavaScript, é essencial instalar o Node.js. Abaixo, forneceremos um guia sobre como fazer isso. [Clique aqui](https://nodejs.org/pt-br/download) para ser redirecionado para a página de download do Node.js. É recomendado instalar a versão LTS *(Long-Term Support)*.

- Termos de uso

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/9e40f599-b90a-48de-bb7f-bba6b02f5ca8)

Captura feita em 04/10/2023

- Escolha o diretório de instalação. É recomendado deixar o padrão.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/81a274d6-d775-428b-8f17-b2e8fa62e288)

Captura feita 04/10/2023

- Esta é uma parte crucial da instalação e é recomendado utilizar a configuração padrão. O instalador cuidará da configuração do ambiente do Node, incluindo as variáveis de ambiente.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/133877af-f92d-4780-865a-f75abf2d7c56)

Captura feita 04/10/2023

- Se desejar, você pode marcar essa opção para instalar ferramentas adicionais, incluindo o gerenciador de pacotes para Windows, o Chocolatey. No entanto, não é necessário.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/7a193b1e-778a-4677-bf59-83e2de7f6c57)

Captura feita 04/10/2023

- Ao clicar em **Install**, a instalação irá continuar e logo em seguida será finalizada.

![Captura feita em 04/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/f9bef634-438d-45f2-b2e5-d54c1e2499cd)

Captura feita 04/10/2023

Após concluir a instalação, abra um terminal e digite os seguintes comandos:

```bash
node -v
# Deve retornar algo como: v18.18.0

npm -v
# Deve retornar algo como: 9.8.1
```

Pronto, com isso o sistema estará preparado para o desenvolvimento de aplicações móveis. Siga para as próximas páginas para mais algumas dicas, como: IDE e Emulador.

## 🐧 Linux

Para iniciar o desenvolvimento móvel no Linux, é necessário atender a alguns requisitos mínimos. Abaixo, explicaremos como instalar as dependências necessárias para executar o primeiro projeto em React Native usando [[Expo](https://docs.expo.dev/)](https://docs.expo.dev/).

*É importante ressaltar que este guia pode variar de distribuição para distribuição. Aqui, usaremos **Arch Linux e Ubuntu** como exemplos.*

*Atualmente, recomenda-se executar o Expo através do comando **`npx expo`**, sem a necessidade de instalar um pacote adicional.*

### Dependências

- Node.js
- Node Package Manager (npm)
- Git

#### Git

Primeiramente, é essencial ter o Git instalado em sua máquina. Portanto, verifique se já está instalado e, caso contrário, instale-o.

```bash
git --version
```

```bash
# Arch Linux
sudo pacman -S git

# Ubuntu
sudo apt install git

# Após a instalação, verifique-a:
git --version
```

#### Node e npm

Para uma forma mais generalizada e com maior controle, é recomendado instalar o Node através do pacote nvm. É esse método que iremos utilizar.

```bash
#  Para começar, é preciso que tenha o cURL instalado, portanto para Arch Linux:
sudo pacman -S curl

# Ubuntu
sudo apt install curl

# Com o cURL instalado, é hora de baixar o script de instalação do NVM
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash

# Após isso, basta atualizar o ambiente do bash com:
source ~/.bashrc

# Por fim, basta instalar o node na versão desejada, iremos utilizar a LTS (Long-Term Support)
nvm install --lts
```

Pronto! O ambiente está preparado para ser utilizado. Continue para as próximas páginas para obter mais informações sobre como executar o projeto, seja em um emulador ou no seu celular.

## 📲 Emulador