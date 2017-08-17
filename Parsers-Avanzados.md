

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

## Operadores y Precedencia

// Agregamos la suma y la resta
// Charlamos de cómo se implementa. Tal vez son mensajes a los números, tal vez primitivas. A la gramática no le importa, esas son transformaciones.
// Agregamos parentesis para agrupar terminos
// Agregamos la multiplicación y división
// Pensamos ahora en la precedencia
// Ampliamos a más operadores
// Generalizamos

// Porqué add = l:mul r:(_ '+' _ add)? {return l + (r?r[3]:0)} no sirve?

// exp = precedence[Max] | ...
// precedence[N] = precedence[N-1] ( operator[N] precedence[N] )*
// precedence[0] = '('exp')' ( operator[0] precedence[0] )*