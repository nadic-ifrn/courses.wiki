# Princípios de design de interface para aplicativos

## 🎨 Design System

### O que é?
Um Design System (Sistema de Design) é uma coleção de diretrizes, componentes, padrões e recursos de design que são consolidados e documentados para garantir a consistência na aparência e no comportamento de produtos ou aplicativos em uma organização. Ele descreve como os elementos de design, como cores, tipografia, ícones, componentes de interface do usuário e princípios de layout, devem ser usados em todo o projeto.

### Por que utilizar?

Esse padrão de desenvolvimento de sistemas permite com que vários pontos do projeto sejam aprimorados, como:

#### Manutenção

Com um design system, se é necessário alterar a cor de um botão, não é preciso mudar de um em um, basta fazer a alteração no componente principal e ela já será refletida em todo o sistema, gerando uma economia de esforço enorme.

#### Escalabilidade

Tendo em mãos componentes previamente feitos e com todas suas variações e estilos bem definidos, é muito mais simples de criar uma nova tela, funcionalidade e afins, já que não será necessário criar novos itens, apenas reutilizar os já existentes.

#### Colaboração

Fornecer um conjunto comum de diretrizes que ajude designers, desenvolvedores e outros membros da equipe a colaborar de maneira mais eficaz.

#### Consistência

Ao utilizar Design System, pode-se dizer que a interface irá seguir diversas diretrizes e organização previamente estipuladas, garantindo que o sistema se mantenha uniforme e coeso.

#### UX (Experiência do Usuário)

Como uma consequência da *Consistência*, um sistema uniforme gera uma experiência agradável, já que ele se tornará previsível e de fácil usabilidade.

### Design Atômico

Uma boa prática da área de design de interfaces, e até mesmo da área de programação, como iremos ver mais a frente, é utilizar o design atômico, nesse modelo os itens do sistema são separados analogicamente à estrutura de um átomo:

#### Átomo

Parte mais básica e primordial do modelo, como exemplo podemos citar um simples Texto.

#### Molécula

São conjuntos de átomos que formam um elemento que possui sentido visual, juntando um Texto, um Botão e um Ícone, iremos formar uma molécula.

#### Organismo

Aqui já se torna uma estrutura mais complexa e preenchida, iremos juntar diversas moléculas para formar um organismo, podemos citar alguns exemplos em um site, como: um cabeçalho, um rodapé, uma lista de imagens, etc.

#### Template

Aqui desvencilhamos da área química e partimos para a área de design, um template consiste em um conjunto de organismos que irão formar a estrutura de toda uma página, porém, com dados "mocados"

- **Mocado**: informações fictícias ou simuladas que são usadas para representar dados reais, gíria que vem da expressão _mock-up_.

#### Pages

Nada mais é do que os próprios templates mas com dados reais, no caso dessa disciplina, iremos utilizar o termo "Telas" para se referir à Páginas.

### Links úteis

É possível encontrar alguns templates de design system para se ter alguma ideia de como funciona o mesmo, [aqui um exemplo](https://www.figma.com/file/vaVcUbiIzWKhC2Gjuc4oE0/Design-System-Template-(Community)?type=design&node-id=32172-636&mode=design&t=dJaFK4d72KVsx3DN-0)

https://www.figma.com/design-systems/

https://www.figma.com/blog/how-to-build-your-design-system-in-figma/

https://medium.com/pretux/atomic-design-o-que-%C3%A9-como-surgiu-e-sua-import%C3%A2ncia-para-a-cria%C3%A7%C3%A3o-do-design-system-e3ac7b5aca2c

[Rocketseat: Aula 01 - Estrutura visual do Design System ](https://www.youtube.com/watch?v=T8jUiXu8ISw&t=1s)

## 🖌️ Figma

O Figma é uma das principais ferramentas de criação de design existentes, principalmente com foco em desenvolvimento de telas de aplicações, já que ele fornece diversas funcionalidades extremamente úteis para o desenvolvimento da mesma e por ser online, permite com que o projeto seja feito de forma colaborativa, com os membros do time criando e interagindo em tempo real. 

Além disso, o Figma é uma ferramenta que pode ser utilizada gratuitamente. Faça a sua conta e/ou baixe a ferramenta para desktop [clicando aqui](https://www.figma.com/design-overview/).

## 📐 Dribbble e Behance

Conforme cria-se novos modelos de interface, a criatividade tende a aumentar, entretanto, é comum que as ideias em algum momento se esgotem, portanto, é essencial que seja consumido conteúdo da área, desta forma, as plataformas [Dribbble](https://dribbble.com/) e [Behance](https://www.behance.net/) são primordiais para ter novas bases e inspirações, procure o conteúdo que deseja e poderá enteder o que outras pessoas estão fazendo para solucionar o mesmo problema.

## 📚 Bibliotecas de componentes

A comunidade de designers do Figma é bastante abrangente e colaborativa, sendo assim, é comum que existam diversas criações comunitárias, como plugins, componentes e interfaces. Nesse caso, existem diversas bibliotecas de ícones e componentes que podem ser muito bem utilizadas em qualquer design system. Por exemplo, a [Free Icon Pack 1600+ icons](https://www.figma.com/file/vbCpX3oySJljHBHUqMOlml/Free-Icon-Pack-1600%2B-icons-(Community)?type=design&node-id=2165-259&mode=design&t=NChqSVPurNoFXTta-0) possui diversos ícones e variantes deles que podem ser usados em vários cenários.

## 💅 Criando componentes e aplicando estilos (styled-component)

Quando se trata de estilização no contexto do React Native, o framework que será utilizado nesta disciplina, existem três principais abordagens amplamente reconhecidas:

- Objetos de StyleSheet: Esses objetos incorporam propriedades CSS in JavaScript, permitindo a definição de estilos de forma programática.

- Styled Components: Esta é uma abordagem de estilização que utiliza propriedades CSS convencionais, tornando possível a inclusão de condições diretamente nos estilos. Isso proporciona uma maior flexibilidade na criação e aplicação de estilos.

- Utilização de Bibliotecas de Componentes, como o Native Base: Essas bibliotecas de componentes oferecem a vantagem de permitir a estilização com base em propriedades passadas diretamente para o componente, simplificando a aplicação de estilos.

Por questões de facilidade de aprendizado e manutenção, optaremos por utilizar Styled Components como nossa principal abordagem de estilização. Eles oferecem uma sintaxe amigável e flexibilidade para criar componentes e estilizá-los de forma eficaz no ambiente React Native.

## 📂 Projeto no Figma

# Introdução ao desenvolvimento de aplicativos móveis

## 🤔 O que é?

Hoje em dia, é comum para todo mundo ter um *smartphone* na mão, pronto para ser usado em quase todas as situações. À medida que os dias passam, cada vez mais aplicativos estão disponíveis, e, ao mesmo tempo, mais problemas surgem, estimulando a criação de novas soluções. E é nesse momento que entra em cena o desenvolvedor de aplicativos para dispositivos móveis. Eles são os responsáveis por programar soluções para resolver problemas do dia a dia e também desafios maiores.

Mas, ao mergulhar no mundo móvel, nos deparamos com um problema: existem **muitos** tipos de dispositivos e versões de sistemas operacionais diferentes. Como a gente faz pra lidar com isso? Bem, a maior parte deste curso vai focar no desenvolvimento de aplicativos híbridos. Isso quer dizer que iremos desenvolver um único código e ele irá ser utilizado em aplicativos **tanto para iOS quanto para Android.** À medida que você for lendo os próximos conteúdos, vai entender como isso é possível, e ainda vai conhecer o React Native, que é uma ferramenta poderosa pra ajudar a resolver esse desafio.

## ⚛️ React Native e Expo

O React Native é uma ferramenta de desenvolvimento de aplicativos para dispositivos móveis que permite aos programadores criar apps para iOS e Android usando JavaScript e componentes reutilizáveis, tornando o processo mais eficiente. Já o Expo é uma biblioteca que simplifica ainda mais o desenvolvimento de apps React Native, fornecendo um conjunto de ferramentas e componentes pré-construídos que aceleram o desenvolvimento e facilitam a criação de aplicativos móveis sem a necessidade de lidar com configurações complexas, tornando a programação de aplicativos mais acessível para desenvolvedores iniciantes e experientes.

## 🔨 Preparando o ambiente

O objetivo deste conteúdo é esclarecer como se preparar para desenvolver em React Native, desde a configuração do ambiente até a criação do primeiro diretório.

Vamos abordar a configuração do ambiente nos três principais sistemas operacionais: Linux, Windows e MacOS.

### 🪟 Windows
Para iniciar o desenvolvimento mobile no Windows, é necessário atender a alguns requisitos mínimos. Abaixo, explicaremos como instalar as dependências necessárias para executar o primeiro projeto em React Native usando [Expo](https://docs.expo.dev/).

*Atualmente, recomenda-se executar o Expo usando o comando **`npx expo`**, sem a necessidade de instalar um pacote adicional.*

#### Dependências

- Node.js
- Node Package Manager (npm)
- Git

##### Git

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

##### Node e npm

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

### 🐧 Linux

Para iniciar o desenvolvimento móvel no Linux, é necessário atender a alguns requisitos mínimos. Abaixo, explicaremos como instalar as dependências necessárias para executar o primeiro projeto em React Native usando [[Expo](https://docs.expo.dev/)](https://docs.expo.dev/).

*É importante ressaltar que este guia pode variar de distribuição para distribuição. Aqui, usaremos **Arch Linux e Ubuntu** como exemplos.*

*Atualmente, recomenda-se executar o Expo através do comando **`npx expo`**, sem a necessidade de instalar um pacote adicional.*

#### Dependências

- Node.js
- Node Package Manager (npm)
- Git

##### Git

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

##### Node e npm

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

### 📲 Emulador

Ao desenvolver qualquer aplicação, é essencial poder visualizá-la durante o processo de desenvolvimento. Existem duas soluções interessantes para isso:

1. Utilizar um emulador em seu computador para visualizar as alterações de código em tempo real. No entanto, em máquinas mais modestas, isso pode ser custoso e resultar em baixo desempenho.
2. Utilizar seu próprio celular com o aplicativo Expo Go. Ele permite iniciar um ambiente de desenvolvimento e refletir as alterações diretamente no aplicativo. Essa é uma ótima solução para quem não consegue realizar a emulação diretamente no computador e também uma forma de visualizar a aplicação em um ambiente real.

A seguir, abordaremos como configurar ambos nos principais sistemas operacionais.


#### 🪟 Emulando no Windows
Para começar, vamos tratar de instalar o Android Studio, o emulador Android, no Windows.

##### Android Studio

###### Instalação do Android Studio

1. O download pode ser feito através do link https://developer.android.com/studio, aceite os termos de uso e baixe o instalador;
2. Após baixar o instalador, o execute para iniciar o procedimento de instalação;
3. Na tela do instalador, a primeira coisa que irá ser questionado, é se desejar instalar o Android Virtual Device, que é propriamente o que estamos em busca, então, sim.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/f033d0ee-a709-462c-b2a0-03170a35046b)

Captura feita em 07/10/2023

- Escolha o local de instalação, é recomendado que utilize o padrão.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/d5bc43ba-bf95-400b-acab-55609c740788)

Captura feita em 07/10/2023

- Se não desejar que seja criado um atalho na área de trabalho, marque a caixa de seleção.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/ddbaf5b8-f06a-4447-93bf-2bd1e0c8dc2f)

Captura feita em 07/10/2023

- Pronto, basta aguardar a instalação finalizar.

###### Executando o primeiro dispositivo virtual

Ao entrar a primeira vez no Android Studio, será perguntando se deseja enviar estatísticas de desenvolvimento para o Google, você pode optar por sim ou não, isso não irá afetar o desenvolvimento.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/08cd1770-ec20-4328-beea-f923ce6bd749)

Captura feita em 07/10/2023

- Com o Android Studio aberto, clique em *More Actions* e depois em *Virtual Device Manager*

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/afe0675b-572e-4656-b4e1-852e5313e32a)

Captura feita em 07/10/2023

- Caso seja sua primeira vez no Android Studio, a tela seguinte terá uma lista vazia. De toda forma, clique em *Create Device*

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/11c6b6ea-dc1d-4c43-bf7b-3d2d6daa3a4c)

Captura feita em 07/10/2023

- Após isso, na janela seguinte, escolha um dispositivo de sua preferência, irei utilizar o *Pixel 7 Pro* e clique em **Next**

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/e38b4535-2dc1-4af9-be2c-e207496d17c4)

Captura feita em 07/10/2023

- Na janela seguinte, serão listados diversos sistemas operacionais recomendados, caso seja seu primeiro dispositivo, nenhuma delas estará baixada, então, uma deve ser escolhida e deve ser clicado no ícone de download. Irei utilizar o **Android 13.0 Tiramisu** para arquiteturas x86 e x64.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/b9e855f1-1d7c-4632-825c-bc3738ee191f)

Captura feita em 07/10/2023

- Ao clicar no ícone de download do sistema desejado, ele já começará a ser baixado no pop-up que abrirá, quando a instalação finalizar, clique em *Finish* o pop-up fechará e então clique em *Next*

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/3051748a-93ad-4df0-ac02-eec162cb184a)

Captura feita em 07/10/2023

- Nessa tela, você consegue realizar mais alguns ajustes no seu dispositivo virtual, como quantidade de RAM que irá alocar, dispositivo de câmera que ele irá utilizar e outros. É recomendado que, inicialmente, utilize as opções padrão.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/842be270-e48f-4d27-bf26-38ee6ce50f86)

Captura feita em 07/10/2023

- Pronto, após isso, o dispositivo está pronto para uso, basta clica no botão de *Play* e ele irá ser iniciado.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/68226fa4-1081-41b9-be1a-960fb8651854)

Captura feita em 07/10/2023

- Por hora, o emulador ainda não possui grande usabilidade, mas será utilizado nos próximos passos para rodar a nossa primeira aplicação

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/18ebc05f-ffd8-46f4-bb1c-ca31ef3648e7)

Captura feita em 07/10/2023

#### 🐧 Emulando no Linux

Para começar, vamos tratar de instalar o Android Studio, o emulador Android, no Windows.

##### Android Studio

###### Instalação do Android Studio

1. Para realizar a instalação do emulador e do Android Studio no linux, iremos usar alguns comandos, eles podem divergir de acordo com sua distribuição, reforço que aqui no material utilizaremos Arch Linux e Ubuntu.
2. Iremos começar instalando os pacotes necessários:

```bash
# Arch Linux, para realizar a instalação no Arch é interessante que você possua algum gerenciador de pacotes AUR (pacotes da comunidade), irei utilizar o YAY.
yay -S android-studio

# Ubuntu
sudo add-apt-repository ppa:maarten-fonville/android-studio
sudo apt-get update
sudo apt-get install android-studio
```

- Ao iniciar o Android Studio pela primeira vez, será perguntado se deseja importar configurações anteriores, não é o nosso caso, portanto, vamos marcar a opção “Do not import settings”.

![Untitled](https://github.com/nadic-ifrn/courses/assets/95248045/1b556dda-94d5-41f6-a9ae-4c32dc4a548b)

- Depois, será perguntado se você deseja enviar dados de análise para o Google, para melhorar que eles possam evoluir o projeto, isso fica a seu critério, não irá afetar o uso geral.

![Untitled 1](https://github.com/nadic-ifrn/courses/assets/95248045/d7736fda-e7a3-423e-8c3b-636c02aabbce)

- Então, irá aparecer a tela de boas-vindas do instalador, basta seguir clicar em “Next”.

![Untitled 2](https://github.com/nadic-ifrn/courses/assets/95248045/8442603b-c69d-44d3-84e7-3d1e2cb352cb)

- O instalador dá a opção de realizar a instalação de forma personalizada, escolhendo o que será baixado e configurações personalizadas, entretanto, iremos utilizar o “Standard”, ou seja, o padrão.

![Untitled 3](https://github.com/nadic-ifrn/courses/assets/95248045/0d2a3880-b39d-47a7-a763-9dd6907ec081)

- Você pode escolher o tema que preferir abaixo.

![Untitled 4](https://github.com/nadic-ifrn/courses/assets/95248045/5da1afd0-af3e-4011-8751-81f12941fd39)

- Nessa tela ele irá mostrar um resumo de tudo que será instalado e configurado

![Untitled 5](https://github.com/nadic-ifrn/courses/assets/95248045/3c056055-a2e4-4af1-a75a-16b36784cc6d)

- Para prosseguir para a próxima tela, é necessário que você aceite os termos e regras de uso do Android SDK. Sendo assim, clique nos dois menus dropdown e depois em “Accept”.
![Untitled 6](https://github.com/nadic-ifrn/courses/assets/95248045/a6e9d9e5-51f4-490c-92ef-48dca136d735)


- Dependendo do seu sistema, essa tela pode aparecer e ela apenas informa que você pode rodar a aplicação no modo perfomance, deixando um link para ajudar a ativá-lo.

![Untitled 7](https://github.com/nadic-ifrn/courses/assets/95248045/5a9481a7-75ba-404d-ba9e-77b2d251681b)

###### Executando o primeiro dispositivo virtual

- Na tela inicial do Android Studio, clica em “More Actions” e selecione “Virtual Device Manager”

![Untitled 8](https://github.com/nadic-ifrn/courses/assets/95248045/216b4171-b234-4191-9ff7-df2132e2f8a4)

- Depois, clique em “Create device” e escolha um dispositivo, irei utilizar o Pixel 7 Pro. Então, clique em “Next”.

![Untitled 9](https://github.com/nadic-ifrn/courses/assets/95248045/e5069bc8-e346-4099-a02a-e60f574aba71)


- Agora vamos escolher o sistema operacional. Aqui iremos utilizar o API 34, basta clica no ícone de download que ele já irá baixar automaticamente.

![Untitled 10](https://github.com/nadic-ifrn/courses/assets/95248045/1b6e61ea-94b1-4b6f-82b1-9833429e518c)


- Aqui você poderá realizar configurações extras do emulador, como quantidade de RAM dedicada, quais dispositivos a câmera irá utilizar e afins. Para o propósito atual, não é necessário realizá-las, basta clicar em “Finish”.

![Untitled 11](https://github.com/nadic-ifrn/courses/assets/95248045/9c4c3030-5440-48b1-97f9-cdb014c84eaa)


- Na lista de dispositivos, clique no botão “Play”. Ao rodar a primeira vez, possa ser que ocorra algum erro como o abaixo

![Untitled 12](https://github.com/nadic-ifrn/courses/assets/95248045/59a37ee5-e4e9-48dd-a167-309518da9855)

- O que podemos fazer, é primeiro rodar a aplicação pelo Terminal para entender melhor o que aconteceu, portanto, abre um Terminal e digite:
    
    ```bash
    android-studio
    ```
    
    - Então, repita o processo de abrir o dispositivo virtual, no terminal irão aparecer os erros. No meu caso, o terminal jogou esses erros:
        
        ![Untitled 13](https://github.com/nadic-ifrn/courses/assets/95248045/c0f38d54-f265-4872-b7da-739415547e68)

        
    - Após diversos testes, identifiquei que o problema está em meu sistema não saber lidar com o Android Studio no Wayland, então, eu rodei o aplicativo pelo terminal com a flag QT_QPA_PLATFORM=xcb, comando completo abaixo.
    
    ```bash
    QT_QPA_PLATFORM=xcb android-studio
    ```
    
- Se tudo correu bem, agora quando executar o emulador, é para que ele apareça parecido com isso:

![Untitled 14](https://github.com/nadic-ifrn/courses/assets/95248045/1a3db2f2-f9ce-4fac-96ed-05a7381140f7)

Feito. Com isso o Android Studio estará instalado e agora basta você o utilizar para rodar suas aplicações mobile. Visite a página [Olá, Mundo!](https://www.notion.so/fa8c1d833a424ec6984bad0577a89b8a?pvs=21) para aprender como criar sua primeira aplicação React Native.

##### Links úteis

[https://developer.android.com/studio](https://developer.android.com/studio)

[https://wiki.archlinux.org/title/android](https://wiki.archlinux.org/title/android)

[https://www.edivaldobrito.com.br/instalar-android-studio-no-ubuntu/](https://www.edivaldobrito.com.br/instalar-android-studio-no-ubuntu/)

[https://www.educative.io/answers/how-to-install-android-studio-in-ubuntu](https://www.educative.io/answers/how-to-install-android-studio-in-ubuntu)

### 👋🏽 Olá, Mundo!

Com o ambiente configurado, agora podemos executar nossa primeira aplicação em React Native com TypeScript e ambiente Expo. Abra um terminal **(se estiver no Windows, abra em modo Administrador)** e siga as instruções abaixo.

#### Rodando nossa primeira aplicação

- Abra um diretório de sua preferência e prepare os seguintes comandos:

```bash
npx create-expo-app -t expo-template-blank-typescript
```

Você será perguntado se deseja instalar o script `create-expo-app`. Basta digitar **y** e pressionar **Enter**. Em seguida, dê um nome à aplicação e pressione **Enter**. O script irá finalizar a criação do projeto.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/d8b6feb9-7782-4de2-a4eb-6a4786791d72)
Captura feita em 07/10/2023

- Abra o diretório em uma IDE de sua preferência (irei utilizar o Visual Studio Code) e você verá a estrutura de projeto padrão do Expo com TypeScript.

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/b8f30e97-3919-4a4e-b34c-98326d516ceb)
Captura feita em 07/10/2023

- Agora, podemos executar nossa aplicação base para testar o emulador. **Abra o emulador ou o Expo Go** e, em um terminal, execute:

```bash
npm run start

# Após isso, o Expo irá disponibilizar um menu de opções no terminal, você pode pressionar a letra A para abrir o emulador
# A primeira execução pode demorar um pouco, a depender da sua máquina
# Nesse mesmo terminal, será disponibilizado um QRCode, que pode ser lido dentro do Expo Go para abrir a aplicação diretamente no seu celular
```

- Vamos começar a personalizar um pouco o projeto, criando inicialmente uma pasta `src/` na pasta raiz da aplicação.

```bash
# diretório: /hello-world
mkdir src
```

Dentro desta pasta é onde iremos guardar todos os objetos do nosso aplicativo, como telas, componentes e outros.

- Depois de criar a pasta src, acesse-a e crie uma pasta chamada components:

```bash
cd src
mkdir components
```

- Vamos criar um componente básico. Acesse a pasta "components" e crie um arquivo chamado "MyText.tsx".

```bash
cd components
touch MyText.tsx
```

- Dentro de MyText.tsx:
    - Vamos declarar uma função de exportação nomeada `MyText`
        - A exportação nomeada consiste em exportar uma função sem a palavra-chave "default", permitindo que outras variáveis, funções e similares do mesmo arquivo sejam exportadas. Consulte este [artigo](https://medium.com/@etherealm/named-export-vs-default-export-in-es6-affb483a0910) para obter mais informações.
    - No ecossistema React, podemos passar propriedades para um componente, para que possamos usá-las no corpo da função. No nosso caso, essas propriedades são chamadas de `props`. Esse componente irá receber uma propriedade `message` do tipo `string`.
    - Em seguida, importaremos o componente de Texto padrão do React Native, o `Text`, e passaremos nossa mensagem como conteúdo da tag.
        - Para inserir código JavaScript, como funções, atributos e/ou propriedades, dentro do corpo de uma tag em React, devemos envolvê-lo com um par de chaves.

```tsx
// src/components/MyText.tsx

import { Text } from "react-native"

export function MyText({message}: {message: string}) {
    return (
        <Text>{message}</Text>
    )
}
```

- Vamos estilizar um pouco esse texto. Para isso, como estamos utilizando a estilização padrão do React Native, vamos importar o objeto `StyleSheet` do React Native e criar uma constante `styles` fora da função.
    - Como pode ver, em React Native, utilizamos estilos com propriedades JavaScript. Criamos um objeto `myText` e adicionamos as propriedades nele.
    - É válido ressaltar que no React Native, não se utiliza a unidade `px` para dimensionar os textos. A unidade de medida é o `dp` (density-independent pixels). Isso significa que o próprio framework lida com a responsividade do texto, considerando a variedade de dispositivos com diferentes resoluções e densidades de pixel.
        - Quando utilizamos fontSize: 48, significa que o texto ocupará 48dp, o que implica que em telas maiores e com maior densidade de pixels, o tamanho físico do texto será relativamente menor do que em uma tela com menor resolução e menor densidade de pixels.

```tsx
// ... restante do código

const styles = StyleSheet.create({
    myText: {
        fontFamily: "sans-serif",
        color: "#f0f",
        fontWeight: "bold",
        fontSize: 48
    }
})
```

- Após criar a estilização, devemos informar que o nosso `Text` deve utilizar o objeto `myText` como estilo.

```tsx
export function MyText({message}: {message: string}) {
    return (
        <Text style={styles.myText}>{message}</Text>
    )
}
```

- Com isso, já podemos utilizar nosso componente dentro do App.tsx
    - Só precisamos importá-lo, adicioná-lo no corpo da função e passar uma string como parâmetro para nossa propriedade `message`.

```tsx
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, View } from 'react-native';
import { MyText } from './src/components/MyText';

export default function App() {
  return (
    <View style={styles.container}>
      <MyText message="Olá, mundo!"/>
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

- Uma vez que o aplicativo esteja em execução, as alterações devem ser refletidas automaticamente. Portanto, ao visualizá-lo, você deve ver algo como:

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/ec5861c4-e197-4505-a242-30419b32baa2)
Captura feita em 07/10/2023

Finalizado! Essa foi a nossa primeira aplicação, um simples "Olá, mundo", para que possamos ter o nosso primeiro contato com o framework e a execução do ambiente. Em seguida, vamos construir aplicações mais complexas para praticar mais conceitos.

#### Dica extra

Em caso de travamento do emulador, falha na inicialização da aplicação, ou situações similares, você pode realizar um *Cold Boot*, que irá resetar todo o cache e reverter possíveis erros de build. Para realizar essa ação, na tela de listagem dos dispositivos, clique no botão de três pontos e selecione a opção "Cold Boot Now".

![Captura feita em 07/10/2023](https://github.com/nadic-ifrn/courses/assets/95248045/1306800b-7169-4889-bc09-824b9937fc41)

Captura feita em 07/10/2023

#### Links úteis

[https://docs.expo.dev/guides/typescript/](https://docs.expo.dev/guides/typescript/)

[https://reactnative.dev/docs/style](https://reactnative.dev/docs/style)

[https://reactnative.dev/docs/height-and-width](https://reactnative.dev/docs/height-and-width)

[https://reactnative.dev/docs/getting-started](https://reactnative.dev/docs/getting-started)