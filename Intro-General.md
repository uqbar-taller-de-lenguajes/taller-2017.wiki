## Aclaraciones antes de empezar

**Objetivos a los que apuntamos**:
- Aprender a construir las herramientas que definen un lenguaje, desde un enfoque práctico, aprendiendo sobre la marcha la teoría que sea necesaria.
- Direccionar el contenido del Taller de acuerdo al interés de los participantes.

**¿Por qué JS?**
- Desde hace un tiempo que JS está incorporando conceptos funcionales, y el enfoque funcional es muy útil para trabajar el pipeline de transformaciones de un compilador.
- Corre en todos lados, cada vez hay más lenguajes que se compilan a JS.
- Es un lenguaje con poco background teórico y una metáfora fácil, lo que nos permite empezar a trabajar sin demorarnos.

## Conceptos básicos como para empezar a hablar...

**Sintaxis**: El la forma cómo el lenguaje se escribe. Describe los términos válidos en el lenguaje y cómo se combinan.

**Semántica**: Es el significado asociado a los términos del lenguaje y la forma en que se interpretan.

Un lenguaje no se construye: no es un programa, sino una idea. Puede formalizarse una *sintaxis* y una *semántica* pero cuando uno habla de *implementar* un lenguaje se refiere generalmente a implementar las herramientas que permiten definir programas en él (compiladores, chequeadores de tipos, IDEs, etc.).

Por ahora vamos a centrarnos en construir un **compilador**: un programa que toma como input el código fuente y lo traduce a código máquina para que pueda ser ejecutado.

El proceso de compilación implica, en general, seguir una serie de pasos comunes:
- Partir el input en porciones manejables.
- Transformar esas porciones de texto a estructuras de datos sobre las que sea más fácil trabajar, por ejemplo un Abstract Syntax Tree (o AST).
- Validar que el programa leído tenga sentido y analizar el scope de sus definiciones.
- Combinar ese programa con sus dependencias y relacionar sus partes.
- Llevar esa representación intermedia a algo que pueda ser ejecutado.

La combinación de esos dos primeros bullets suele abstraerse en un programa independiente denominado **Parser**.

### Parsers

Hablando mal y pronto, un parser es un programa que toma código fuente y genera una representación intermedia (normalmente un AST).

Una expresión como la siguiente:

```
(2 + 3) * 5
```

Podría fácilmente interpretarse como un árbol donde la operación principal (`*`) tiene cómo hijos los árboles formados por las expresiones que conforman sus dos argumentos (`2+3` y `5`). Dicho árbol puede representarse cómodamente representando sus nodos como estructuras:

```
{
  tipo: 'multiplicación',
  argIzq: {
    tipo: 'suma',
    argIzq: { tipo: 'literal', valor: 2 },
    argDer: { tipo: 'literal', valor: 3 }
  },
  argDer: { tipo: 'literal', valor: 5 }
}
```

Esta forma de representación es fácil de recorrer y analizar y transformar, con lo cual resulta una entrada muy conveniente para los siguientes pasos de compilación, o cualquier otro programa que necesite pensar sobre el código. Algunos ejemplos de esto son: 
- Un IDE que analiza el código y ofrece refactors y navegabilidad.
- Coloreo de sintaxis.
- Herramientas de debug.
- Linters y herramientas de calidad del código.

Es muy común dividir el trabajo del parser en dos etapas, o programas:
- Un **Lexer** (o **Tokenizer**), que se encarga de dividir el input textual en una secuencia de *tokens*, procesando elementos triviales como los espacios y los comentarios.
- El **Parser** propiamente dicho, que recibe esta secuencia de tokens y produce un AST.

El código del parser también puede incluir optimizaciones y chequeos.

A la hora de programar existen varios enfoques conocidos sobre cómo encarar el desarrollo de un parser:
- Herramientas (cómo [pegjs](https://pegjs.org/)), que analizan alguna representación gramatical del lenguaje y auto-generan el parser.
- [Parser Combinators](https://en.wikipedia.org/wiki/Parser_combinator)
- Iterar sobre el texto (Existiendo otras opciones mejores hoy en día, esto no es muy aconsejable...) 


### Linkers

Parte del proceso de compilación es transformar el AST en algo que esté bien cableado, teniendo en cuenta scopes de definiciones, imports y relaciones cíclicas.

Si bien las fuentes académicas discrepan sobre si el término **Linker** aplica exclusivamente a la interconexión de librerías y fuentes o incluye también otro tipo de transformaciones/controles, por simplicidad, nosotros vamos a llamarle **Linker** a un programa que recibe uno o más ASTs y materializa y controla las relaciones entre ellos.


### Validador

Ciertos aspectos de las reglas que conforman la sintáxis de un lenguaje no pueden ser validados solamente con su gramática. Es posible también hacer a veces ciertas concesiones en la definición gramatical, siendo más abarcativa de lo que realmente queremos admitir como válida, en pos de mantener definiciones más simples.

Estos controles sobre la validez del programa escrito pueden realizarse directamente sobre la estructura intermedia.


### Compilador

La última etapa del proceso de compilación (a la cual muchas veces se le asigna el nombre mismo del proceso) es bajar la información representada en el AST linkeado y validado a código máquina u otra representación ejecutable. Es este último programa el que carga con modelar la mayor parte de la semántica, ya que es el qué determina qué hay que hacer cuando se ejecuta.


## Definiciones de Lenguajes

Acá tenemos un par de definiciones de lenguajes, por comprensión:

```
L1 = {aᴺ / donde n pertenece a los naturales positivos sin el 0}  // lenguaje regular

L2 = {aᴺbᴺ / donde n pertenece a los naturales positivos}         // lenguaje independiente del contexto

L3 = {aᴺbᴺcᴺ / donde n pertenece a los naturales positivos}       // lenguaje dependiente del contexto
```

Con L1 podemos decir que aaa es una palabra válida, con L2 podemos decir que aabb es una palabra válida pero abb no lo es.

### Lenguaje regular
Es un lenguaje formal que puede ser definido por una gramática regular. Esto significa que cada término puede definirse usando:
- terminales `a`
- unión de términos `a|b`
- secuenciamiento de términos `ab`
- la repetición de un término un número finito de veces (o clausura de Kleene) `a*`

L1 puede escribirse con la expresión regular: aa* que también se puede escribir como a+

L2 no es regular, no hay forma de escribir una expresión regular que pueda validar que la secuencia de a y la secuencia de b son de la misma longitud. Es independiente del contexto porque puede definirse con una gramática independiente del contexto.

### Gramática

Vamos a tomar una definición laxa y decir que una gramática es un conjunto de reglas sobre cómo se conforma una sintáxis.

- No terminales: con mayúscula
- Terminales: con minúscula

Basándose en reemplazos con reglas de gramática, luego de una cantidad finita de aplicaciones, si se llega sólo a terminales se llega a la gramática.

Si L nos representa nuestro L2, podemos definir:
`L -> aLb | ε` (ε=vacío)

Los lenguajes regulares también pueden definirse con una gramática independiente del contexto. Por ejemplo para L1:
```
L -> aL
L -> a
```

Hay que tener cuidado con las recursiones a izquierda, o sea: `L -> La` tendría problemas porque genera un loop infinito al procesarla.

En un lenguaje dependiente del contexto vale poner un terminal a la izquierda de la -> en la gramática, por ejemplo `bL -> a`. Esto nos lleva a cosas muy complejas en las que **no queremos caer**. Para L3 tendríamos que llegar a algo como esto:
```
S -> aSBC | ε
aB -> ab
bB -> bb
bC -> bc
cC -> cc
CB -> HB
HB -> HC
HC -> BC
```

Lo importante es que manejemos expresiones regulares (para cosas típicas como por ejemplo identificadores y para porciones de nuestros problemas) por una cuestión de simplicidad, y gramáticas independientes del contexto (porque por ejemplo si querés tener paréntesis que abren y cierran la expresión regular no sirve).

## Para el próximo encuentro

### Armado de ambiente

La próxima empezaríamos a **hacer** cosas, así que hay que traer las notebooks con las siguientes herramientas ya preparadas:
- node, para poder correr javascript en el escritorio
- npm o yarn, para manejar dependencias
- vscode (IDE recomendado, no editor de texto)
- babel, para poder transpilar a versiones más viejas de javascript y poder usar todos los chiches copados de las nuevas versiones de ECMAscript, por ejemplo para construcción y deconstrucción de arrays y objetos
- mocha (runner de tests) y chai (dice cómo escribirlos)
- peg.js, que convierte un archivo con definición de gramática a un parser (ver ejemplo de Wollok)

Los últimos 3 ítems de la lista son dependencias que se incorporan en cada proyecto. Para simplificar, armamos un [repositorio con un proyecto stub](https://github.com/uqbar-taller-de-lenguajes/stub-js-project), que ya incluye todas las dependencias que hacen falta. El readme tiene una mini guía sobre cómo instalar las dependencias y correr los tests (ya sea con npm o yarn).

## Material de referencia

### Links útiles:
- [Babylon](https://github.com/babel/babylon) y [Babel](https://github.com/babel/babel)
- [Ejemplo de combinación de gramáticas y regex que se usaron para definir Wollok](https://github.com/uqbar-project/wollok-js/blob/master/src/grammar.pegjs#L45)
- [Playground para regex](https://regex101.com/)

### Referencias teóricas:
- Primeros 3 capítulos de "Type and programming languages" de Pierce
- Algo más práctico: Cómo está definido Estree de babel, librería que define de forma genérica el AST de ECMAScript