

### [[EN CONSTRUCCION]]

## Recapitulación rápida

En el último encuentro habíamos empezado a usar `pegjs` para generar los parsers de algunas sintaxis sencillitas. En particular nos interesa la última que propusimos de tarea, que define un lenguaje muy sencillo que trabaja con booleanos (y posteriormente se extiende para incluir naturales):

```javascript
expression = 'if' expression 'then' expression 'else' expression
           / 'isZero' expression
           / value

value = booleanValue
      / numericValue

booleanValue = 'true'
             / 'false'

numericValue = '0'
             / 'succ' expression
             / 'prev' expression
```

**Nota:** Durante lo que queda de estos apuntes, para mantener la claridad, vamos a omitir la parte de *transformaciones* de las reglas al modelo y vamos a concentrarnos solamente en la estructura sintáctica. También vamos a omitir las reglas referentes a espacios y tabulado, en favor de presentar gramáticas más "puras", y evitar distracciones.

Esta gramática, si bien sencilla, es fácilmente escalable y muestra cómo un lenguaje complejo podría ser generado agregando nuevas reglas. En gran medida, las herramientas vistas hasta ahora van a ser suficientes para definir cualquier abstracción que queramos; sin embargo, existen algunas situaciones complicadas que merecen una atención especial.

## Gramáticas Recursivas

Las gramáticas recursivas son mucho más comunes de lo que uno podría pensar en un principio y es importante entender cuando pueden presentar dificultades y cómo manejarlas. Recordemos que una gramática recursiva es aquella donde un no-terminal se expande, eventualmente, a algo que contiene a ese mismo no-terminal. Esto puede tomar dos formas interesantes:

### Recursividad a Derecha (RD)

En estas situaciones, el no-terminal recursivo aparece a la derecha de la sustitución. Por ejemplo, el lenguaje `L = { xᴺ / N ∈ ℕ }` puede definirse con la siguiente *GRD*:

```javascript
L → x L | ε
```

Muchos parsers (incluyendo aquellos generados por pegjs) "recorren" las gramáticas de izquierda a derecha. Esto hace que las GRD sean procesadas con facilidad: En la gramática L se buscará encontrar un terminal `x` y, sólo en caso de hallarlo, se continuará al paso recursivo. Esto evita que se produzca un loop infinito dado que, antes de cada paso recursivo, es necesario consumir parte del input finito del parser.

Ciertas construcciones con recursividad a derecha son tan comunes que algunas herramientas les dan una sintaxis propia. Por ejemplo, pegjs permite definir la gramática L así:

```javascript
L = x*
```

### Recursividad a Izquierda (RI)

En estas situaciones, el no-terminal recursivo aparece a la izquierda de la sustitución. El lenguaje L podría también definirse con la siguiente *GRI*:

```javascript
L → L x | ε
```

Si bien esta gramática puede parecer muy similar a la anterior, existe una diferencia importante: Si tratamos de aplicar las sustituciones de izquierda a derecha no es posible avanzar en absoluto sobre el input antes de llegar al paso recursivo, lo cual conduce indefectiblemente a un loop infinito.

Cabe considerar que la presencia de una RI no siempre es inmediatamente obvia. El lenguaje L también podría ser descrito con las siguientes RI indirectas:

```javascript
L → B | ε
B → L x      // L se reemplaza por B, B por L y el ciclo continua.
```


```javascript
L → B L x
B → x | ε   // Como B puede ser vacío, si B no encuentra una x que consumir L va a repetirse sin avanzar.
```

Evidentemente las RI van a ser un problema. Por suerte, es posible convertir las RI en RD aplicando algunos algoritmos sencillos. El más común de ellos (que funciona para la gran mayoría de los casos) es el siguiente:

> Una *GRI* que pueda ser llevada a la siguiente forma:
> 
> ```javascript
> A → A B | C      // Donde B no puede ser ε
> ```
> 
> Puede reescribirse como la siguiente *GRD*:
> 
> ```javascript
> A → C X
> X → B X | ε
> ```

También cabe mencionar que, si bien es bueno saber que esta clase de reglas generales existen, con un poco de práctica (y conociendo las situaciones más comunes) se hace más o menos sencillo plantear las gramáticas evitando las RI y utilizando RD directamente.

Vamos a ver a continuación algunos ejemplos de cómo la recursividad impacta en ciertas construcciones bien conocidas.

## Registros

Vamos a extender el lenguaje que creamos previamente para que nos permita definir y utilizar registros: Valores que agrupan datos de distinto tipo, accesibles a través de un identificador. Para eso primero vamos a agregar una regla `id` que defina los identificadores válidos en el lenguaje (es decir los nombres válidos para los campos del registro.

```javascript
id = [a-zA-Z_]+
```

Teniendo eso, es fácil agregar a la sintaxis previa un nuevo literal para los registros (similar a como lo hicimos en el parser de JSON).

```javascript
value = ...
      / registry

registry = '{' (id ':' expression ';')* '}'
```

Esto nos permite crear registros donde cada entrada está asociada al resultado de una expresión:

```javascript
{ x: true; y: if true then 0 else succ 0; z: {}; }
```

Lo último que necesitamos hacer es extender las expresiones con alguna manera de acceder al contenido de los registros. Una aproximación naive podría ser la siguiente:

```javascript
expression = ...
           / registryAccess

registryAccess = registry '.' id
```

A primera vista esta implementación parecería funcionar, pero tiene varios problemas:

* Solamente permite acceder a los campos de los registros literales, pero potencialmente cualquier expression podría retornar un registro. Por ejemplo, dada la expresión `if true then {x: true;} else {x: false;}` nunca podría acceder al contenido de los registros que retorna.

* De lo anterior se desprende que sólo se puede acceder a un "nivel" de registros. El registro definido por una expresión con registros anidados como `{x: {y: 0;};}` podría ser accedido, pero no así su contenido.

Esto nos lleva a pensar que utilizar `registry` para definir el lado izquierdo del punto queda chico. Podríamos pensar en reescribir la gramática cómo:

```javascript
expression = registryAccess
           / ...               // Las otras definiciones de expression

registryAccess = expression '.' id
```

Pero, opa! Nos encontramos con un típico caso de RI! Entonces qué se hace? Bueno... Si no nos sale plantear esto de otra forma, siempre podemos intentar aplicar la sustitución que aprendimos para convertir una *GRI* en una *GRD*:

Primero llevamos la gramática a una forma más parecida a `A → AB | C`

```javascript
// Partimos de esto:

expression = registryAccess
           / ...

registryAccess = expression '.' id

// Copiando y pegando la definición de expression, se reescribe registryAccess a:

registryAccess = (registryAccess / ...) '.' id

// Que es equivalente a escribir:

registryAccess = registryAccess '.' id / (...) '.' id

// Donde:
// A = registryAccess
// B = '.' id
// C = (...) '.' id
```
Ahora sólo es cuestión de aplicar la sustitución:

```javascript

// A → C X
// X → B X | ε

registryAccess = (...) '.' id X
X = '.' id X | ε

// Que, cómo vimos antes, puede reescribirse como:

registryAccess = (...) '.' id X
X = ('.' id)*

// Que puede reescribirse a:

registryAccess = (...) '.' id ('.' id)*

// Que puede reescribirse a:

registryAccess = (...) ('.' id)+
```
Esta regla ya no tiene RI :)

Emprolijando un poco más la sintaxis para evitar duplicaciones con las expresiones:

```javascript
expression = registryAccess
           / ...
registryAccess = (...) ('.' id)+

// Puede reescribirse a:

expression = registryAccess
registryAccess = (...) ('.' id)*

// Extrayendo todas las otras definiciones de expression a una regla aparte queda:

expression = registryAccess
registryAccess = primaryExpression ('.' id)*
primaryExpression = ...
```

Noten que ahora `expression` y `registryAccess` son sinónimos. El acceso a un registro se convirtió en la expresión raíz, absorbiendo todos los otros casos. Podemos entender esto cómo que cualquier expresión es en realidad el caso base de una cadena de accesos a un registro, donde la longitud de la cadena es 0. Este patrón donde una regla "incluye" otra con algunos agregados opcionales es bastante recurrente.

La gramática completa para este caso quedaría así:

```javascript
expression = registryAccess

registryAccess = primaryExpression ('.' id)*

primaryExpression = 'if' expression 'then' expression 'else' expression
                  / 'isZero' expression
                  / value

value = booleanValue
      / numericValue
      / registry

booleanValue = 'true'
             / 'false'

numericValue = '0'
             / 'succ' expression
             / 'prev' expression

registry = '{' (id ':' expression ';')* '}'

id = [a-zA-Z_]+
```

## Operadores, Asociatividad y Precedencia

Otro ejemplo recurrente de gramáticas recursivas son los *operadores*.

Como caso de estudio, podemos plantearnos cómo podemos extender el soporte básico para números provisto por nuestro código anterior para soportar la suma de números, de forma tal de que la siguiente sea una expresión válida:

```javascript
0 + succ succ 0 + prev succ 0   // Esto es equivalente a escribir 0 + 2 + 0
```

A diferencia del caso anterior, la suma tendría una recursividad tanto a izquierda como a derecha, ya que cada valor a operar podría a su vez ser una suma. Como ya sabemos, la recursividad a derecha no es un problema, pero debemos evitar la recursividad a izquierda. Aplicando la regla de sustitución que ya vimos podemos llegar a una propuesta similar a la siguiente:

```javascript
expression = operation
operation = primaryExpression ('+' operation)?
primaryExpression = 'if' expression 'then' expression 'else' expression
                  / 'isZero' expression
                  / value
```

En este modelo, planteamos que toda expresión es una adición, siendo esta todas las expresiones que no son la adición seguida, tal vez, por el operador para la suma y otra adición (es decir, cualquier expresión). Si omitimos el hecho de que esta implementación conflictuaría con la que hicimos para el acceso a registros (problema que vamos a resolver más adelante) todo parece estar en orden: La suma puede tanto operar el resultado de expresiones cómo encadenarse a otras sumas; sin embargo existen otros problemas que deberíamos tener en cuenta.


### Asociatividad

Dada una secuencia de operadores con la misma precedencia (ver más adelante) existen varias formas de interpretar cómo se combinan:

* Si `a ~ b ~ c ~ d` es equivalente a `((a ~ b) ~ c) ~ d` decimos que el operador `~` **asocia a izquierda**.
Ej: el operador de división '/' en matemática: `30 / 10 / 3 === (30 / 10) / 3  === 1 =!= 30 / (10 / 3)`
* Si `a ~ b ~ c ~ d` es equivalente a `a ~ (b ~ (c ~ d))` decimos que el operador `~` **asocia a derecha**.
Ej: el combinador de tipo de función en Haskell: `a -> b -> c  === a -> (b -> c)`
* Si `~` es asociativo a izquierda **y** a derecha simplemente decimos que es **asociativo** y si no es ninguno de los dos (es decir, no puede secuenciarse) decimos que es **no-asociativo** (ej: el `<`).

Es importante notar que la asociatividad no habla del *orden* en que los términos van a evaluarse, sino cómo se agrupan. Nuestro lenguaje puede trabajar con evaluación diferida o ansiosa sin que esto cambie la asociatividad de los operadores.

Volviendo a nuestro ejemplo, y a pesar de que la suma es asociativa, estamos acostumbrados a que el operador `+` asocie a izquierda. Esto simplifica la lectura de los programas y facilita sobrecargar el operador para operaciones no necesariamente asociativas.

Nuestro problema ahora es que la gramática `operation = primaryExpression ('+' operation)?` está asociando *a derecha*. Cómo sabemos? Bueno, si tratamos de aplicar esa regla a la expresión `0 + 0 + 0`, `primaryExpression` va a consumir el primer `0` (nuestro parámetro a izquierda), luego un operador `+` y luego **todo lo demás** cómo el parámetro de la derecha. Es decir: `0 + (0 + 0)`.

Por suerte es fácil solucionar esto, haciendo una modificación sutil, aunque importante a la gramática:

```javascript
operation = primaryExpression ('+' primaryExpression)*
```

La diferencia clave ahora es que `operation` representa a toda una cadena de adiciones, en contraposición a una sola adición con el lado derecho ya asociado, y se puede seguir trabajando con todas las porciones al mismo tiempo sin impactar en la asociación de los parámetros. Luego, a la hora de procesar el modelo podemos generar el árbol correcto (sea asociando a izquierda o a derecha) haciendo un fold sobre el conjunto de términos.

### Precedencia

Pensemos ahora cómo agregar la resta y la multiplicación a nuestro lenguaje. Una forma inmediata de hacerlo sería extender la regla que acabamos de crear para poder usar otros operadores además del '+':

```javascript
operation = primaryExpression (('+'|'-'|'*') primaryExpression)*
```
Esto, en principio, funciona. Expresiones como `0 + 0 * 0 - 0` son procesadas con facilidad salvo por una particularidad: Todos nuestros operadores tienen la misma **precedencia**. Esto quiere decir que, similar a lo que ocurre en lenguajes cómo Smalltalk, la única regla que rige sobre cómo se agrupan nuestros operadores es que todo operador trabaja sobre el resultado del operador que está a su izquierda. Hay quien argumenta que esto es algo positivo que contribuye a una sintaxis simple donde el programador no tiene que diferenciar el comportamiento de los operadores; sin embargo, puede resultar especialmente confuso que expresiones como `3 + 5 * 2` de como resultado `16` en lugar de `13`...

La precedencia entre operadores puede parecer en primera instancia una de las partes más confusas de la gramática de un lenguaje complejo; sin embargo vamos a ver que podemos describirlos con gramáticas que responden a un patrón bastante sencillo:

```javascript
expresionesDePrecedenciaN =
expresionesDePrecedenciaN-1 (operadoresDePrecedenciaN expresionesDePrecedenciaN-1)*
```

Podemos ver que, ahora mismo, nuestra gramática ya responde a este patrón definiendo dos niveles de precedencia: las expresiones "primarias" que definimos en un principio tienen una menor precedencia que la suma la resta y la multiplicación, lo cual quiere decir que las primeras van a agruparse "antes" que las últimas.

Si queremos separar la multiplicación a un nivel aparte sólo tenemos que replicar el patrón:

```javascript
expression = addition
addition = production (('+'|'-') production)*
production = primaryExpression ('*' primaryExpression)*
```

Esto incluso nos sirve de guía para integrar los operadores con el acceso a registros: Simplemente tenemos que establecer una precedencia:

```javascript
expression = addition
addition = production (('+'|'-') production)*
production = registryAccess ('*' registryAccess)*
registryAccess = primaryExpression ('.' id)*
```

Es importante notar que, para que este patrón funcione, cada nivel de precedencia debe ser capaz de matchear también un elemento perteneciente al nivel de abajo: (por ejemplo, `0` es reconocido por las reglas `expression`, `addition`, `production` y `registryAccess`; podemos considerarlo un caso base de todas ellas).

### Forzando la Precedencia

Nuestra gramática tiene ahora un único problema: No es posible con las reglas actuales reconocer expresiones que sigan el flujo de precedencia del lenguaje; es decir no es posible, por ejemplo, multiplicar el resultado de una suma: tanto `0 + 0 * 0` como `0 * 0 + 0` van a interpretarse como sumar el resultado de la multiplicación. Entonces qué hacemos? Lo mismo que hacíamos en matemática! Los viejos y queridos *paréntesis* sirven justamente para forzar el agrupamiento de términos que de otra forma no se habrían agrupado.

Puede pensarse en los paréntesis como el menor nivel de precedencia de una expresión, anteponiéndose a todo lo demás. Siguiendo esta idea, es cuestión de agregarlos a nuestra gramática en el menor nivel posible:

```javascript
expression = addition
addition = production (('+'|'-') production)*
production = registryAccess ('*' registryAccess)*
registryAccess = primaryExpression ('.' id)*
primaryExpression = 'if' expression 'then' expression 'else' expression
                  / 'isZero' expression
                  / value
                  / '(' expression ')'
```

Noten que entre los paréntesis aceptamos cualquier expresión, eso nos permite analizar el contenido desde arriba de la jerarquía de precedencia. Ah, pero esto no causa un loop infinito? No! Porque antes de volver a subir el parser busca encontrar el caracter `(`, que no depende de ningún no-terminal.

La definición completa de la gramática de nuestro lenguaje quedaría así:

```javascript
expression = addition
addition = production (('+'|'-') production)*
production = registryAccess ('*' registryAccess)*
registryAccess = primaryExpression ('.' id)*
primaryExpression = 'if' expression 'then' expression 'else' expression
                  / 'isZero' expression
                  / value
                  / '(' expression ')'

value = booleanValue
      / numericValue
      / registry

booleanValue = 'true'
             / 'false'

numericValue = '0'
             / 'succ' expression
             / 'prev' expression

registry = '{' (id ':' expression ';')* '}'

id = [a-zA-Z_]+
```

## Detalles de implementación

Queda pendiente analizar qué debería producir cada una de estas gramáticas.

Es importante notar que no es necesario crear un tipo de nodo diferente en el AST para cada regla de la gramática: Todos los operadores binarios podrían estar representados con un único tipo de nodo o, en un lenguaje con objetos, podría generarse el nodo correspondiente para el envío de un mensaje.

También cabe mencionar que los paréntesis y cualquier pieza sintáctica que determine una precedencia puede ser descartada al pasar al AST, dado que la estructura del árbol ya refleja el agrupamiento de las operaciones.

Pueden encontrar un ejemplo completo de este código en [el repositorio del grupo](https://github.com/uqbar-taller-de-lenguajes/tdl-advanced-parser).

### Tarea

* Extender la tarea del encuentro anterior para soportar *registros* y los operadores para la *suma* y *multiplicación* como vimos recién (Si necesitan un punto de donde empezar, pueden encontrar una implementación completa de la última tarea [acá](https://github.com/uqbar-taller-de-lenguajes/tdl-simple-parser).
* Agregar también el operador `/`, asociandole la misma precedencia que el `*`.
* Agregar después los operadores `&&` (AND), `||` (OR) para trabajar con booleanos, que deben tener mayor precedencia que los anteriores.
* *Para pensar I*: Si quisiéramos agregar el operador prefijo `!` (NOT), cambia mucho la cosa? Que precedencia habría que darle? Hacia donde agrupa?
* *Para pensar II*: Habiendo visto el acceso a registros, qué haría falta cambiar para tener envío de mensajes?