# strict mode

Foi introduzido no ES5 como uma forma de manter a compatibilidade entre funcionalidades novas e antigas do JS. Quando strict mode é ativado, as novas funcionalidades sobrescrevem as antigas e o funcionamento do JS é modificado, por exemplo:

- Ao usar variáveis sem declarar, é retornado um erro;
- Proibição do uso de palavras reservadas como interface, let, etc;
- O uso de parametros duplicados em funções causa um erro;

O ES6 já utiliza o strict mode por padrão, mas em versões anteriores é necessário explicitamente adiciona-lo no código:

```
"use strict"
```

Se o strict mode for adicionado no começo de um script ele valerá globalmente naquele script, mas também pode-se adiciona-lo em um escopo limitado, como dentro de uma função.

Exemplo de utilização do strict mode:

```
function somar(a, b) {
    "use strict";
    resultado = a + b; // A utilização dessa forma causa um erro
    return resultado;
}
```

Mesma função sem o strict mode:

```
function somar(a, b) {
    resultado = a + b; // resultado é criado como uma variavel global
    return resultado;
}
```

Assim, o strict mode é uma forma de aplicar boas práticas, melhorar a segurança e utilizar de padrões mais modernos (vistos no ES6) ainda utilizando o ES5.

# event loop

De forma geral, o event loop lida com execuções assincronas no JS, mas para entender melhor o seu funcionamento primeiro vamos falar sobre como as tarefas são executadas no JS.

O JS é single-threaded, ou seja, ele funciona executando uma coisa de cada vez no que é chamado **call stack**. Cada função é adicionada no call stack de cima pra baixo na execução do código e após executada é retirada do call stack, ou seja, enquanto uma função está sendo executada as outras da pilha estão apenas esperando e longos processos podem travar a aplicação.

Apesar de não ser parte do JS nativamente, para auxiliar com essa questão existem as **web APIs** como fetch, setTimeout, DOM, console e muitas outras que são providas pelo navegador (ou pelo ambiente, como no caso do Node.js) que permitem que o JS faça coisas assincronas transferindo tarefas mais demoradas para o navegador.

A web API funciona com o conceito de **callback** e **promises**. No caso do callback, a tarefa entra na call stack apenas para registrar que o retorno dela virá, mas logo fica a cargo da web API executar ela e enquanto isso o call stack continua disponivel para executar outras tarefas.

Como o callback pode ser acionado a qualquer momento e impedir a executação de alguma tarefa em andamento na call stack, é ai que entra em cena o **task queue**. Ao invés da tarefa ser imediatamente adicionada no call stack, ela primeiro é adicionada no task queue (ou callback queue) onde fica aguardando ser executada.

E o **event loop** é o responsável por ficar olhando se o call stack está vazio e, quando estiver, enviar a primeira tarefa no task queue para o call stack executar o callback.

No exemplo de um setTimeout, a tarefa fica aguardando o tempo definido na web API e após acabar é enviado para a task queue em que fica aguardando a call stack ficar vazia para ser executado, pode acontecer de, no fim, esse setTimeout levar mais tempo para ser executado do que o tempo especificado, pois a call stack pode estar muito ocupada e demorar para esvaziar.

No caso de uma web API que retorna uma promise (por exemplo: o fetch, que irá retornar dados) é utilizado o **microtask queue** ao invés do task queue. Esse queue é dedicado para promises callbacks (then, catch, finally), a execução de async e awaits, mutationObserver callbacks e queueMicrotasks callbacks.

Quando o call stack fica vazio, o event loop primeiro processa todas as microtasks e depois as tasks e depois de completar uma unica task, o event loop volta a processar microtasks, ou seja, elas sempre tem prioridade diante das tasks.

Melhor referencia do mundo com exemplos ilustrados: https://www.lydiahallie.com/blog/event-loop

# callback e promises

## TODO !!!! ainda em construção

Callback: É uma função que é passada como argumento e executada depois de algo (quando o tempo terminar, alguma requisição voltar, etc).

Exemplos:

```
console.log("Log antes do timeout");

setTimeout(() => {
    console.log("Executado depois de 1 segundo");
}, 1000);

console.log("Log depois do timeout");
```

Nesse exemplo acima o console.log("Log antes do timeout") vai para a call stack, é executado e sai; o setTimeout vai para a web api, marca o tempo e sai da pilha;

# callback hell - pyramid of doom

É o que ocorre quando muitos callbacks são encadeados uns dentro dos outros, sendo que cada função depende do resultado da anterior e assim fica muito identado, a legibilidade mais complicada, dificil de tratar erros e quase impossível de reaproveitar.

A solução para o callback hell pode ser uma simples separação por funções isoladas ou uma refatoração para promises/async await.

# function borrowing

De forma simples quer dizer que, por exemplo, um objeto, pode "pegar emprestado" uma função pertencente a outro objeto. Métodos de borrowing que podem ser usados:

## call

Executa a função imediatamente e os argumentos são passados um a um.

```
function sayHello(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person = { name: "Alice" };

sayHello.call(person, "Hello", "!");
// Hello, I'm Alice!
```

## apply

Executa a função imediatamente e os argumentos são passados em forma de array

```
function sayHello(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person = { name: "Alice" };

sayHello.call(person, ["Hello", "..."]);
// Hello, I'm Alice...
```

## bind

Não executa a função imediatamente, apenas returna uma nova função com um `this` e os argumetnos podem ser passados no momento do bind ou depois ao ser executado

```
function sayHello(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person = { name: "Alice" };

const greeAlice = sayHello.call(person, "Hey");
greetAlice("?");
// Hey, I'm Alice?
```

## outro exemplo

Um exemplo real de utilização do function borrowing é usar métodos especificos de array em um objeto que não é um array (mas se parece como um e tem as mesmas propriedades de um):

```
function getObjAsArray() {
  var obj = { "0": "a", "1": "b", "2": "c", length: 3 };

  const transformedObjToArray = Array.prototype.slice.call(obj);

  console.log(transformedObjToArray); // ["a", "b", "c"]
}

getObjAsArray();
```

## explicit binding

O que as funções call e apply fazem é o chamado explicit binding, eles ligam o `this` de uma função a um outro objeto especifico de forma explicita, por exemplo:

```
function sayHello() {
  console.log(`Hello, my name is ${this.name}`);
}

const person = { name: 'Alice' };

sayHello.call(person);  // Hello, my name is Alice
```

Nesse caso o `call()` é usado para **ligar** o `this`da função sayHello ao objeto person, dizendo exatamente que o this que existe dentro da função sayHello referencia o objeto person. Se o sayHello apenas fosse executado sem o call, o this seria `undefined` (no strict mode retornaria um erro).

O método `bind()` funciona um pouco diferente, ele não executa imediatamente a função, mas cria uma nova função passando um this fixo, por exemplo:

```
const bob = { name: "Bob" };
const sayHelloBob = sayHello.bind(bob);

sayHelloBob();
```

# iterators and generators

// TODO REVISAR: https://www.codeguage.com/v1/courses/advanced-js/iteration-introduction

## iterators

Dados que podem ser iterados pelo for...of (arrays, strings, sets, maps, etc) são considerados iteraveis, mas existe uma forma de iterar dados que não são considerados iteraveis por padrão implementando o chamado **iterable protocol** nesse dado, utilizando o método **Symbol.iterator** (chamado de @@iterator nas especificações do ES6) e a partir disso pode-se utilizar o método `next()` para retornar um valor por vez em sequencia e `done()` que é um boleano que retorna true quando acabaram os valores e false quando ainda tem. Vamos aos exemplos pra ficar mais claro:

```
const dog = {
  name: 'Bolt',
  breed: 'Husky',
  age: 3,

  [Symbol.iterator]() {
    const entries = Object.entries(this);
    let i = 0;

    return {
      next() {
        if (i < entries.length) {
          const value = entries[i];
          i++;
          return { value, done: false };
        }
        return { done: true };
      }
    };
  }
};

for (const [key, value] of dog) {
  console.log(`${key}: ${value}`);
}

// Return:
// name: Bolt
// breed: Husky
// age: 3
```

Nesse exemplo, o iterador foi implementado de forma personalizada para esse objeto `dog` garantindo que ele pudesse ser iterado por um for...of.

## generators

São funções que podem ser iteradas, elas são definidas pela assinatura `function*`. Elas são criadas de forma que são retornadas valor a valor a partir da utilização do comando `yield` e podem ser pausadas durante a executação e depois retomadas. Exemplo:

```
function* myGenerator() {
  yield 'First';
  yield 'Second';
  yield 'Third';
}

const gen = myGenerator();

console.log(gen.next()); // { value: 'First', done: false }
console.log(gen.next()); // { value: 'Second', done: false }
console.log(gen.next()); // { value: 'Third', done: false }
console.log(gen.next()); // { value: undefined, done: true }
```

Nesse exemplo, myGenerator retorna um **iterator** (todo generator é um iterator), por isso cada chamada utiliza `next()` para executar uma iteração e passar para a próxima (próximo `yield` da função) e quando é finalizado o `done()` aparece como true.

// TODO: generators e promises

# modules in JS

Modulos são formas de dividir o código em arquivos separados, cada um com seu próprio escopo de variaveis de funções e, assim, facilitando a manutenção. A partir do ES6 o JS possui modulos nativos com **import** e **export** que permitem que os modulos possam interagir entre si e serem chamados em outros escopos. Exemplo:

```
// arquivo sayHi.js
export function sayHi(user) {
  alert(`Hello, ${user}!`);
}
```

```
// arquivo main.js
import {sayHi} from './sayHi.js';

sayHi('Bob'); // Hello, Bob!
```

É possivel adicionar export em varios elementos do código, mas existe o export default que pode ser adicionado apenas uma vez no arquivo todo.
O import também pode ser pelo nome espeicifico, pelo default, com um alias (usando `as`) ou um import de tudo (utilizando o asterisco: `* as name`), e também é possível fazer uma importação dinamica (utilizado em lazy loading) de forma que só se faz o import quando a demanda é requisitada (por exemplo, em um clique de botão ou ao navegar para alguma rota).

Para definir um modulo no navegador é importante adicionar `type=module` na tag script:

```
<script type="module" src="main.js"></script>
```

Referencias completas em: https://javascript.info/modules-intro

# memory management

O JS é uma linguagem de alto nivel e possui gerenciamento de memória automatico, mas isso não deixa uma aplicação livre de problemas de memória, apenas quer dizer que o JS tenta cuidar disso de forma automatica.

## memory lifecycle

O ciclo de vida da memória é definida em 3 etapas principais:

- Alocação: Quando uma variável é declarada por exemplo;
- Uso: Quando o valor é lido ou modificado;
- Liberação: Quando a variável não é mais usada o JS libera a memória ocupada automaticamente com auxilio do processo chamado **garbage collection**.

Referencia avançada sobre o assunto: https://medium.com/swlh/the-lifecycle-of-memory-in-javascript-5b5bffc5ff4c

## garbage collection

Processo que atua na liberação de memória ocupada quando não é mais utilizada de forma automatica. Ele segue algumas regras baseadas no modelo de acessibilidade (reachability): Se um valor **ainda pode ser acessado**, ele é considerado **vivo**. Se não, ele é marcado como inacessivel e pode ser removido da memória.

Para rastrear o reachability do dado é utilizado um conceito chamado de **tree of reachbility**, em que a raiz de tudo é chamado de **root** (global this (ou window), variaveis globais, variaveis em escopo ativo, argumentos e variáveis locais de funções em executação) e se uma variável pode ser alcançada diretamente ou indiretamente a partir da root ela não é coletada para ser removida.

Exemplo com código:

```
function createUser() {
  let user = {
    name: 'Bob',
  };

  return user;
}

let person = createUser(); // user está acessível via 'person' -> não será coletado
```

```
// Assim que a referencia sumir
person = null; // o objeto "user" está inacessível -> GC pode remover
```

### algoritmo mark-and-sweep

Um dos algoritmos modernos mais usados para GC, primeiro ele marca todos os valores acessiveis a partir da root e depois ele percorre tudo descartando os não marcados. Esse processo é executado de tempos em tempos de forma invisível.

Referencia mais detalhada sobre o algoritmo e garbage collection: https://javascript.info/garbage-collection
