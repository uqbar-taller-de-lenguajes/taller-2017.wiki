El Cálculo Lambda (o, mejor dicho, LOS Cálculos Lambda) son una herramienta interesante porque modelan una de las piezas centrales (y más flexibles) de la computación: La **Abstracción**. Variantes de estos cálculos se utilizan muchísimo para probar conceptos u analizar propiedades y son una de las construcciones más estudiadas en la bibliografía.

El término "Cálculo lambda" surge por la letra λ que se usa para la definición de una función anónima. Su gracia es que pudiendo definir funciones, se puede modelar cualquier otra abstracción, lo cual nos lleva a la formalización **denotacional** de una semática, en vez de la operacional que ya exploramos.

Demos primero una definición básica para nuestro cálculo:

**Sintaxis**
```
t ::=
      x
      λx.t
      t t

v ::=
      λx.t
```

Aquí x sería un ejemplo de variable (cualquier identificador lo consideramos una variable), λx.t sería una abstracción que se compone por un único parámetro y el término resultante, y t t sería la aplicación de una función. En el cálculo lambda, sólo las lambdas son los valores, y por ende serán las formas normales que se tomarán como construcción final para la computación.

Un ejemplo de término válido en cálculo lambda es `λx.λy.λz.x` que puede interpretarse como una función de 3 parámetros que retorna el primero, con funciones que se encuentran automáticamente currificadas. Algo interesante de la currificación es que sirve como un mecanismo para recordar un estado durante la evaluación.

Para la evaluación vamos a seguir las mismas reglas que usamos en el último encuentro de [Formalización de Lenguaje y Evaluación].

**Evaluación**
```
   t₁ → t₁'                                              [E-APP1]
――――――――――――――
t₁ t₂ → t₁' t₂

  t₂ → t₂'                                               [E-APP2]
――――――――――――
v t₂ → v t₂'


(λx.t) v → [x ↦ v]t                                      [E-APPABS]
```
Para [E-APP1] y [E-APP2] no introdujimos nada nuevo, es la forma en la que tenemos de reducir la aplicación de términos que potencialmente incluyen otras aplicaciones, son pasos transicionales. La regla [E-APPABS] (también conocida como Reducción β) dice que la aplicación de una lambda con un valor se reduce al término que retorna la lambda reemplazando las apariciones de x en t por v.

Por cómo están definidas las reglas, la evaluación va a comportarse como *call-by-value* en vez de *call-by-name* (que es lo que usa Haskell).

**Término cerrado:** todas las variables se encuentran ligadas (bounded) al contexto en el cual se usan
λx.x (sería la función id)

**Término abierto:** existe al menos una variable libre (free), que sería z
λx.λy.y z

El término abierto, si no se pone en un contexto en el cual z tenga sentido, va a llevar a una situación de atasco ya que ninguna regla de evaluación aplicará.

**Scopes:** si bien podríamos idealmente trabajar con nombres de variables únicos en cada lambda, también existen términos como el siguiente: `(λx.x (λx.x)) (y z)`. En ese caso, al realizar el reemplazo con la Reducción β, deberíamos reemplazar `[x ↦ (y z)]`, pero no todas las x, ya que la x de la lambda de adentro se encuentra en otro scope, con lo cual quedaría `(y z) (λx.x)`. En definitiva hubiera sido lo mismo si el parámetro de la lambda de adentro hubiese tenido otro nombre (por ejemplo, `a`). A ese reemplazo de nombre de variable le llamamos Reducción α.

El término `(y z) (λx.x)` no podrá seguir siendo reducido, ya que las variables `y` y `z` están libres, con lo cual llegamos a una forma normal que no es un valor, produciendo un atasco.

En general lo que no hay que perder de vista es que las lambdas son valores y no hay que seguir evaluando una vez que se llega a una lambda no aplicada, independientemente de cuál sea el término que retornaría el cuerpo de esa función. Las variables no son nada, llegar a `x` es inválido, no es una valor.

Las reglas para la evaluación no definen cómo agrupa la aplicación (que naturalmente esperaríamos que agrupe a izquierda), esa desambiguación debe incluirse en la definición de la sintaxis del lenguaje.

**Ejemplo:**
```
(λx.λy.y x) (λz.z) (λa.λb.b) -- por β --> (λy.y (λz.z)) (λa.λb.b)
(λy.y (λz.z)) (λa.λb.b) -- por β --> (λa.λb.b) (λz.z)
(λa.λb.b) (λz.z) -- por β --> (λb.b)
```

# Agregando abstracciones

Podemos extender el cálculo, por ejemplo agregar los booleanos, agregando abstracciones como veníamos haciendo hasta ahora con el enfoque operacional (agregando cuáles son términos, cuáles son valores y qué reglas aplican para esos términos) o representándolas con las ya existentes, que sería enfoque denotacional.

## Booleanos de Church

Vamos a ir por este nuevo enfoque, viendo los Booleanos de Church, representando true y false con lambdas que tengan un comportamiento similar al que hubiéramos hecho:

```
true = λt.λf.t
false = λt.λf.f
```

Si fuéramos a hacer un if para trabajar con los booleanos, la primer idea que surge es: `if = λc.λs.λn.c s n`. Sin embargo, esto mismo podríamos pensarlo en Haskell como: `if c s n = c s n` que sabemos que point-free es lo mismo que `if c = c`, o sea `if = λc.c`... la identidad. O sea, que los booleanos de Church son su propio if. #mindblown

La naturaleza de los booleanos es descartar uno de dos caminos.

Seguimos con el and, sabiendo que:
```
Bool :: a -> a -> a
and :: Bool -> Bool -> Bool
```

Podemos deducir que el tipo de nuestra lambda debería ser:
```
and: (a -> a -> a) -> ((a -> a -> a) -> (a -> a -> a))
```

Pensando en cómo los booleanos descartan uno de los dos caminos, podemos definir el and de la siguiente forma:
```
and = λi.λd.i d i
```

**Ejercicios fáciles para validar que no nos perdimos:**
```
or = λi.λd.???
not = λb.???
```

Los booleanos son un tipo de dato algebráico, y todo tipo de dato algebráico requiere el constructor para cada tipo de valor y un segregador, pero en este caso como saber si algo es true no tiene mucho sentido, los valores son su propio segregador y por ende el true y el false son autocontenidos y no requieren de ninguna otra cosa para poder representar cualquier otra abstracción sobre booleanos.

## Pares de Church

Si queremos modelar un par, por ejemplo: `pair true false` tiene como primer elemento a true y como segundo a false. Podemos modelar al par y a sus accessors como:
```
pair = λf.λs.λb.b f s
fst = λp.p true
snd = λp.p false
```
La gracia de esto es que el par es capaz de almacenar información hasta el momento en el que sea necesario porque se lo aplica al accessor correspondiente.

## Numerales de Church

```
c0 = λs.λz.z
c1 = λs.λz.s z
c2 = λs.λz.s (s z)
c2 = λs.λz.s (s (s z))
```
Obviamente la idea no es definir todas las constantes para los números, dado que son infinitos, la idea es que se entienda el patrón y entendamos el tipo de un número: `(a -> a) -> a -> a`.

Es conveniente pensar a los números como la serie de números que lo incluyen y sus anteriores, de modo que el número es su propia reducción.

En general los números surgen de realizar operaciones con ellos, así que vamos a hacer el succ, que puede hacerse de más de una forma:
```
succ = λn.λs.λz.s (n s z)
succ' = λn.λs.λz.n s (s z)
```

Ejercicios con complejidad creciente:
```
plus = λm.λn.(λs.λz.m s (n s z))
times = λm.λn.m (plus n) c0    --- alternativamente: times = λm.λn.(λs.m (n s))
power = λm.λn.m n
iszero = λn.λs.λz.n (λx.false) true
subs = λm.λn.n pred m  --- asumiendo que pred existe
equal = λm.λn.and (iszero (subs m n)) (iszero (subs n m))
```

Y como para cerrar, la definición del pred sería:
```
pred = λm.fst (m ss zz)
zz = pair c0 c0
ss = λp.pair (snd p) (succ (snd p))
```

Esto hace que m veces, partiendo del cero, se busque el siguiente y se pase al otro elemento de la tupla, para eventualmente quedarnos con el primer elemento de la tupla que tiene las m-1 aplicaciones del número que nos pasaron (???).

# Recursividad

La única forma de representar algo infinito es de forma recursiva, y la complejidad que tiene es que al ser funciones anónimas, no pueden referenciarse a sí mismas. Supongamos que queremos hacer el factorial (y disponemos de todo lo anterior, que lo vamos a escribir bonito para no distraer del paso recursivo):
```
fact = λn.if n == 0 then 1 else n * ???
```
De ahí no podemos salir sin volver a llamar a fact, entonces surge el término omega (ω).
```
ω = (λx.x x) (λx.x x)
```
Que se puede reducir por β a `(λx.x x) (λx.x x)`, y es algo que todavía puede reducirse, por β... y no termina porque se sigue auto propagando. A partir de esto se define:
```
fix = λf.(λx.f (λy.x x y)) (λx.f (λy.x x y))
```
Que reduce a ω, pero cuya gracia es que recibe un `f` que permita que pueda terminar. Luego podemos hacer funciones recursivas de esta forma:
```
g = λf.<contiene un llamado a f>
h = fix g
```
Y por ende el factorial se puede definir como:
```
g = λfact.λn.if n == 0 then 1 else n * fact (n-1)
factorial = fix g
```
Y eso, mágicamente, funciona. Y no sólo es posible definirla y que termine, sino que en el proceso acarrea el resultado que necesitamos.