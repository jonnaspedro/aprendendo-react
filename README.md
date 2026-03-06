```markdown
# Guia de React Native para Projetos Mobile

Este repositório reúne explicações, anotações e exemplos sobre **React Native**, com foco no desenvolvimento de **projetos mobile** utilizando **JavaScript**.

O objetivo é servir como um **guia de estudo** para entender como criar aplicativos móveis, instalar ferramentas, utilizar componentes, organizar layouts e aplicar conceitos importantes do React Native.

---

## Índice

- [O que é React Native](#o-que-é-react-native)
- [Instalação do Ambiente](#instalação-do-ambiente)
- [Criando um Projeto](#criando-um-projeto)
- [Bibliotecas Importantes](#bibliotecas-importantes)
- [Componentes Básicos](#componentes-básicos)
- [Navegação entre Telas](#navegação-entre-telas)
- [Layouts e Estilos](#layouts-e-estilos)
- [Guia de Flexbox](#guia-de-flexbox)
- [JavaScript no React Native](#javascript-no-react-native)
- [Principais Hooks](#principais-hooks)
- [Comandos do Expo](#comandos-do-expo)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Autor](#autor)
- [Licença](#licença)

---

## O que é React Native

React Native é uma biblioteca criada pelo **Facebook** para desenvolvimento de **aplicativos móveis** utilizando **JavaScript**.

Com ela é possível desenvolver aplicativos para:

- Android
- iOS

utilizando **um único código**.

Diferente de soluções híbridas tradicionais, o React Native utiliza **componentes nativos**, garantindo melhor desempenho.

---

## Instalação do Ambiente

Para desenvolver aplicações mobile com React Native utilizaremos **Expo**, que facilita a criação e execução de projetos.

### Instalar Expo CLI

```bash
npm install -g expo-cli
```

ou

```bash
yarn global add expo-cli
```

---

## Criando um Projeto

Criar um novo projeto:

```bash
npx create-expo-app meuProjeto
```

Entrar na pasta do projeto:

```bash
cd meuProjeto
```

Executar o projeto:

```bash
npx expo start
```

Executar no navegador:

```bash
npx expo start --web
```

Também é possível abrir o aplicativo no celular utilizando o **Expo Go** e escaneando o QR Code.

---

## Bibliotecas Importantes

### React Navigation

Responsável pela navegação entre telas.

```bash
npm install @react-navigation/native
```

Dependências necessárias:

```bash
expo install react-native-screens react-native-safe-area-context
```

Stack Navigator:

```bash
npm install @react-navigation/native-stack
```

### React Native Elements

Biblioteca utilizada para criar interfaces e componentes visuais.

```bash
npm install react-native-elements
```

### Ícones

```bash
expo install @expo/vector-icons
```

---

## Componentes Básicos

### View

Container principal utilizado para organizar elementos na tela.

```javascript
import { View, Text } from 'react-native';

<View>
  <Text>Olá Mundo</Text>
</View>
```

### ScrollView

Permite criar telas com rolagem.

```javascript
import { ScrollView } from 'react-native';
```

### SafeAreaView

Garante que o conteúdo fique dentro da área segura da tela do dispositivo.

```javascript
import { SafeAreaView } from 'react-native';
```

---

## Navegação entre Telas

Utilizamos React Navigation para navegar entre telas.

Exemplo básico:

```javascript
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

const Stack = createNativeStackNavigator();
```

Navegar para outra tela:

```javascript
navigation.navigate('Home')
```

Enviar parâmetros:

```javascript
navigation.navigate('Home', { nome: 'João' })
```

Receber parâmetros:

```javascript
const { nome } = route.params;
```

---

## Layouts e Estilos

No React Native os estilos são criados utilizando StyleSheet.

Exemplo:

```javascript
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff'
  }
});
```

---

## Guia de Flexbox

Flexbox é utilizado para organizar elementos na tela.

### Column (padrão)

```
[Item]
[Item]
[Item]
```

```javascript
flexDirection: 'column'
```

### Row

```
[Item] [Item] [Item]
```

```javascript
flexDirection: 'row'
```

### Alinhamento Horizontal

```javascript
justifyContent: 'center'
```

### Alinhamento Vertical

```javascript
alignItems: 'center'
```

### Propriedades de Layout Mais Usadas

| Propriedade | Função |
|-------------|--------|
| flex | ocupa espaço disponível |
| flexDirection | direção dos elementos |
| justifyContent | alinhamento horizontal |
| alignItems | alinhamento vertical |
| margin | espaço externo |
| padding | espaço interno |
| width | largura |
| height | altura |
| backgroundColor | cor de fundo |

---

## JavaScript no React Native

### Arrays

```javascript
const nomes = ['João', 'Maria', 'Pedro'];
```

### Funções

```javascript
function saudacao(nome) {
  return "Olá " + nome;
}
```

### map()

Utilizado para gerar listas de elementos.

```javascript
nomes.map((nome, index) => (
  <Text key={index}>{nome}</Text>
));
```

---

## Principais Hooks

| Hook | Função |
|------|--------|
| useState | criar estados |
| useEffect | executar efeitos |
| useContext | compartilhar dados |
| useRef | acessar elementos |

### Exemplo useState

```javascript
import { useState } from 'react';

const [nome, setNome] = useState('');
```

Atualizando o valor:

```javascript
setNome('João');
```

---

## Comandos do Expo

| Comando | Função |
|---------|--------|
| npx create-expo-app | criar projeto |
| npx expo start | iniciar projeto |
| npx expo start --web | rodar no navegador |
| npm install | instalar dependências |

---

## Estrutura do Repositório

```
react-native-guia
│
├── README.md
│
├── docs
│   ├── introducao.md
│   ├── instalacao.md
│   ├── componentes.md
│   ├── navegacao.md
│   ├── layouts.md
│   └── javascript.md
│
└── exemplos
    ├── componentes
    ├── navegacao
    └── layouts
```

---

## Autor

**Jonnas Pedro**

Estudante e desenvolvedor focado em desenvolvimento web e mobile, explorando tecnologias como React, React Native e JavaScript.

---

## Licença

Este projeto está sob a licença MIT.

Você pode utilizar, modificar e distribuir este conteúdo para fins educacionais.
```

Agora o formato está correto com:
- Títulos usando `##` em vez de `#` para os títulos principais
- Estrutura hierárquica adequada
- Formatação consistente
- Pronto para copiar e colar diretamente no GitHub
