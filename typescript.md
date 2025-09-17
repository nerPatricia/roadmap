# typescript

Typescript vs Javascript
Todo código JS é válido em TS, mas não o contrário (mas se usar o // @ts-check no inicio do arquivo é possivel pegar tipagens mapeadas no JSDocs). TS adiciona static typing, ou seja, deve-se dizer qual o tipo de cada váriavel, parametro etc, assim que esse tipo é definido, ele não é alterado.
O TS adiciona mais segurança pegando erros em tempo de compilação; Como as variaveis são tipadas, o editor pode sugerir métodos e parametros esperados mais corretamente; Código autoexplicativo devido as tipagens;

## types

- Unknown: Mesma coisa que o any, só que se tentar acessar algo que não é permitido (por exemplo, possui um numero, mas tenta usar a variavel com toUpperCase) vai retornar um erro em tempo de compilação. Por isso, é utilizado apenas quando é checado qual o tipo da variavel (faz um typeof === 'string' por exemplo);

- Any: Desliga a validação de tipos, pode rodar qlqr função em qlqr tipo mesmo que resulte em erro em tempo de execução;

- Never: Funções que não retornam nada nunca, tipo um throw new Error ou um loop infinito que a função nunca tem um fim. Quando a função retorna um void (tipo um console.log) é como se ela retornasse undefined, no never ela não retorna nada nunca, nem undefined
  Exemplo never para tratamento de tipos:

```
type Forma = "quadrado" | "circulo" | "triangulo";

function area(f: Forma): number {
  if (f === "quadrado") {
    return 10; // só exemplo
  } else if (f === "circulo") {
    return 20;
  } else if (f === "triangulo") {
    return 30;
  } else {
    // Se algum dia for adicionado outra forma,
    // o compilador vai dar erro pq agora f pode ser de outro tipo
    // portanto não é mais never
    // obrigando a atualização desse código adicionando o novo tipo
    const checagemExaustiva: never = f;
    return checagemExaustiva;
  }
}
```

- Index signatures (objetos dinâmicos): Quando não se sabe nomes das propriedades, mas sabe o tipo dos valores. Nesse exemplo, as chaves são string e os valores são number.

```
let notas: { [materia: string]: number } = {
  matematica: 10,
  historia: 8,
};
```

## type vs interface

- Interface: Descreve a estrutura de objetos ou classes, permite heranças (extends), mais usado no caso de definir contratos;

- Type Alias: Pode ser um tipo existente ou uma combinação de tipos em um novo tipo, pode ser usado para objetos, unions ( | ), tuplas ou até tipos primitivos, é mais flexivel, mas não tão extensivo em alguns casos de herança;

// TODO: melhorar aqui e adicionar comparações e exemplos de uso, fazer uma tabela

## assertions

- as const: torna uma const read only e faz com que ela não possa ser alterada de forma profunda

- non null assertion: quer dizer que o valor nunca será nulo; caso seja, leva a um erro em tempo de execução

```
let name: string | null = null;

// usamos uma asserção non null para dizer ao compilador que nunca será null
let nameLength = name!.length;
```

## combining types

- Union: definido pelo uso da barra vertical | separando os tipos que aquela variavel pode ter (um ou outro);

- Intersection: definido pelo uso do & entre os tipos, o que quer dizer que aquela variavel é dos dois tipos combinados;

- keyof Operator: obtem um union type a partir das chaves de um type ou interface. Exemplo:

```
interface User {
  name: string;
  age: number;
  location: string;
}

type UserKeys = keyof User; // UserKeys pode ser "name" | "age" | "location"
const key: UserKeys = 'name';
```

Exemplo de utilização do keyof combinado com tipos genéricos para atribuição de valores em propriedades de forma dinamica, tendo certeza que apenas chaves validas podem ser acessadas:

```
setPropItem<T extends keyof PropItemType>(key: T, value: any) {
  const previousValue = this.getPropItem();
  previousValue[key] = value;

  this.currentPropItem.next(previousValue);
}
```

## generics

- Generic Types: permite que uma função/objetos/classes/interfaces utilizem qualquer tipo, mas mesmo assim mantendo a tipagem correta; É definido pela utilização de **<T>** que serve como um substituto do tipo especifico e é definido como um parametro na hora do uso. Também é possivel que exista mais de um tipo genérico, por exemplo **<T, U>**.

```
function identity<T>(arg: T): T {
  return arg;
}

let output = identity<string>('Hello');
```

O typescript também pode inferir de forma automatica o tipo de acordo com o que é passado por parametro;

- Generic Constraints (restrições de genéricos): são uma forma de limitar os tipos que um tipo genérico pode aceitar usando **extends**. Para ilustrar, vamos voltar para o exemplo acima de keyof:

```
setPropItem<T extends keyof PropItemType>(key: T, value: any) {
  const previousValue = this.getPropItem();
  previousValue[key] = value;

  this.currentPropItem.next(previousValue);
}
```

Levando em conta que:

```
type PropItemType = {
  name: string;
  age: number;
  phone: string;
};
```

Então, o tipo genérico T está restrito a ser "name", "age" ou "phone", pois a utilização do keyof transforma as chaves do tipo PropItemType em valores de um Union.

## utility types

// TODO
