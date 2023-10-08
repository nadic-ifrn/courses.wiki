Com o ambiente configurado, agora podemos executar nossa primeira aplicação em React Native com TypeScript e ambiente Expo. Abra um terminal **(se estiver no Windows, abra em modo Administrador)** e siga as instruções abaixo.

## Rodando nossa primeira aplicação

1. Abra um diretório de sua preferência e prepare os seguintes comandos:

```bash
npx create-expo-app -t expo-template-blank-typescript
```

Você será perguntado se deseja instalar o script `create-expo-app`. Basta digitar **y** e pressionar **Enter**. Em seguida, dê um nome à aplicação e pressione **Enter**. O script irá finalizar a criação do projeto.

![Untitled](https://github.com/nadic-ifrn/courses/assets/95248045/0a583167-348d-4439-91a1-590e0342f77f)

1. Abra o diretório em uma IDE de sua preferência (irei utilizar o Visual Studio Code) e você verá a estrutura de projeto padrão do Expo com TypeScript.

![Untitled](Untitled%201.png)

1. Agora, podemos executar nossa aplicação base para testar o emulador. **Abra o emulador ou o Expo Go** e, em um terminal, execute:

```bash
npm run start

# Após isso, o Expo irá disponibilizar um menu de opções no terminal, você pode pressionar a letra A para abrir o emulador
# A primeira execução pode demorar um pouco, a depender da sua máquina
# Nesse mesmo terminal, será disponibilizado um QRCode, que pode ser lido dentro do Expo Go para abrir a aplicação diretamente no seu celular
```

1. Vamos começar a personalizar um pouco o projeto, criando inicialmente uma pasta `src/` na pasta raiz da aplicação.

```bash
# diretório: /hello-world
mkdir src
```

Dentro desta pasta é onde iremos guardar todos os objetos do nosso aplicativo, como telas, componentes e outros.

1. Depois de criar a pasta src, acesse-a e crie uma pasta chamada components:

```bash
cd src
mkdir components
```

1. Vamos criar um componente básico. Acesse a pasta "components" e crie um arquivo chamado "MyText.tsx".

```bash
cd components
touch MyText.tsx
```

1. Dentro de MyText.tsx:
    1. Vamos declarar uma função de exportação nomeada `MyText`
        1. A exportação nomeada consiste em exportar uma função sem a palavra-chave "default", permitindo que outras variáveis, funções e similares do mesmo arquivo sejam exportadas. Consulte este [artigo](https://medium.com/@etherealm/named-export-vs-default-export-in-es6-affb483a0910) para obter mais informações.
    2. No ecossistema React, podemos passar propriedades para um componente, para que possamos usá-las no corpo da função. No nosso caso, essas propriedades são chamadas de `props`. Esse componente irá receber uma propriedade `message` do tipo `string`.
    3. Em seguida, importaremos o componente de Texto padrão do React Native, o `Text`, e passaremos nossa mensagem como conteúdo da tag.
        1. Para inserir código JavaScript, como funções, atributos e/ou propriedades, dentro do corpo de uma tag em React, devemos envolvê-lo com um par de chaves.

```tsx
// src/components/MyText.tsx

import { Text } from "react-native"

export function MyText({message}: {message: string}) {
    return (
        <Text>{message}</Text>
    )
}
```

1. Vamos estilizar um pouco esse texto. Para isso, como estamos utilizando a estilização padrão do React Native, vamos importar o objeto `StyleSheet` do React Native e criar uma constante `styles` fora da função.
    1. Como pode ver, em React Native, utilizamos estilos com propriedades JavaScript. Criamos um objeto `myText` e adicionamos as propriedades nele.
    2. É válido ressaltar que no React Native, não se utiliza a unidade `px` para dimensionar os textos. A unidade de medida é o `dp` (density-independent pixels). Isso significa que o próprio framework lida com a responsividade do texto, considerando a variedade de dispositivos com diferentes resoluções e densidades de pixel.
        1. Quando utilizamos fontSize: 48, significa que o texto ocupará 48dp, o que implica que em telas maiores e com maior densidade de pixels, o tamanho físico do texto será relativamente menor do que em uma tela com menor resolução e menor densidade de pixels.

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

1. Após criar a estilização, devemos informar que o nosso `Text` deve utilizar o objeto `myText` como estilo.

```tsx
export function MyText({message}: {message: string}) {
    return (
        <Text style={styles.myText}>{message}</Text>
    )
}
```

1. Com isso, já podemos utilizar nosso componente dentro do App.tsx
    1. Só precisamos importá-lo, adicioná-lo no corpo da função e passar uma string como parâmetro para nossa propriedade `message`.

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

1. Uma vez que o aplicativo esteja em execução, as alterações devem ser refletidas automaticamente. Portanto, ao visualizá-lo, você deve ver algo como:

![Untitled](Untitled%202.png)

Finalizado! Essa foi a nossa primeira aplicação, um simples "Olá, mundo", para que possamos ter o nosso primeiro contato com o framework e a execução do ambiente. Em seguida, vamos construir aplicações mais complexas para praticar mais conceitos.

## Dica extra

Em caso de travamento do emulador, falha na inicialização da aplicação, ou situações similares, você pode realizar um ***Cold Boot***, que irá resetar todo o cache e reverter possíveis erros de build. Para realizar essa ação, na tela de listagem dos dispositivos, clique no botão de três pontos e selecione a opção "Cold Boot Now".

![Captura feita em 07/10/2023](Untitled%203.png)

Captura feita em 07/10/2023

## Links úteis

[Preparando o ambiente](Preparando%20o%20ambiente%201b1865515a4a44ef86b715b0728e68ab.md)

[https://docs.expo.dev/guides/typescript/](https://docs.expo.dev/guides/typescript/)

[https://reactnative.dev/docs/style](https://reactnative.dev/docs/style)

[https://reactnative.dev/docs/height-and-width](https://reactnative.dev/docs/height-and-width)

[https://reactnative.dev/docs/getting-started](https://reactnative.dev/docs/getting-started)