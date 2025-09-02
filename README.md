# Linters: Demonstração prática com ESLint

Este repositório é um projeto de exemplo para demonstrar a utilização do ESLint, uma ferramenta linter para JavaScript. O objetivo é mostrar como o linter pode identificar e corrigir automaticamente problemas de estilo e formatação em um código.

O código-fonte do projeto está no arquivo `index.js`, que foi intencionalmente deixado com vários erros de estilo para a nossa demonstração. Siga o passo a passo da demostração.

## 1.  Instalação e Configuração

Para começar, você precisa ter o Node.js e o npm instalados na sua máquina.

Em vez de instalar e configurar separadamente, você pode usar um único comando que faz tudo para você. Abra o terminal na pasta do seu projeto e rode:

```bash
npm init @eslint/config@latest
```

## 2. Configuração do ESLint

Depois de instalar, você precisa configurar o ESLint para que ele saiba quais regras aplicar. Execute o assistente de configuração no terminal:

```bash
npx eslint --init
```

O assistente fará perguntas para gerar um arquivo de configuração `.eslintrc.js`. Para sua demonstração, escolha as seguintes opções:

- **Uso:** "Para verificar sintaxe, encontrar problemas e impor estilo de código."
- **Módulos:** `CommonJS`
  - Opção padrão para projetos Node.js.
- **Framework:** `None of these`
  - O nosso projeto é em JavaScript "puro", sem o uso de um framework.
- **TypeScript:** `No`
  - Nosso projeto é em JavaScript, não TypeScript.
- **Ambiente:** `Node`
  - O código será executado em ambiente Node.js.
- **Formato do arquivo:** `JavaScript`
  - O assistente irá criar um arquivo `.eslintrc.js` que é fácil de editar.

O assistente instalará o guia de estilo escolhido e criará o arquivo de configuração para você.

## 2. Análise do código original

Agora que o ESLint está configurado, você pode rodá-lo para analisar o código "deformado". Execute o comando:

```bash
npx eslint index.js
```

O terminal irá exibir uma lista de todos os problemas de estilo e formatação que o ESLint encontrou no arquivo index.js, como indentação incorreta, falta de ponto e vírgula e uso inconsistente de aspas.

## 3. Correção automática dos erros

O ESLint pode corrigir a maioria desses problemas de forma automática.

Execute o comando com a flag --fix:

```bash
npx eslint index.js --fix
```

O terminal irá mostrar as correções realizadas e o arquivo index.js será automaticamente reformatado.

## 4. Verificação do código corrigido

Para ver o resultado final, abra o arquivo index.js no seu editor de código. Você notará que toda a indentação foi padronizada, os pontos e vírgulas foram adicionados onde necessário e as aspas foram ajustadas, deixando o código limpo e organizado.

## 5. Instalação e Configuração do Prettier

Instale o Prettier como dependência de desenvolvimento executando o comando: 

```bash
npm install --save-dev --save-exact prettier
```





