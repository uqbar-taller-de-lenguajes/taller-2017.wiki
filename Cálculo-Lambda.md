
## Cálculo Lambda (No-Tipado)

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

Por cómo están definidas las reglas, la evaluación va a comportarse como call-by-value en vez de call-by-name (que es lo que usa Haskell).

Término cerrado: todas las variables se encuentran ligadas (bounded) al contexto en el cual se usan
λx.x (sería la función id)

Término abierto: existe al menos una variable libre (free), que sería z
λx.λy.y z

El término abierto, si no se pone en un contexto en el cual z tenga sentido, va a llevar a una situación de atasco ya que ninguna regla de evaluación aplicará.

Scopes: si bien podríamos idealmente trabajar con nombres de variables únicos en cada lambda, también existen términos como el siguiente: `(λx.x (λx.x)) (y z)`. En ese caso, al realizar el reemplazo con la Reducción β, deberíamos reemplazar `[x ↦ (y z)]`, pero no todas las x, ya que la x de la lambda de adentro se encuentra en otro scope, con lo cual quedaría `(y z) (λx.x)`. En definitiva hubiera sido lo mismo si el parámetro de la lambda de adentro hubiese tenido otro nombre (por ejemplo, `a`). A ese reemplazo de nombre de variable le llamamos Reducción α.

El término `(y z) (λx.x)` no podrá seguir siendo reducido, ya que las variables `y` y `z` están libres, con lo cual llegamos a una forma normal que no es un valor, produciendo un atasco.

En general lo que no hay que perder de vista es que las lambdas son valores y no hay que seguir evaluando una vez que se llega a una lambda no aplicada, independientemente de cuál sea el término que retornaría el cuerpo de esa función. Las variables no son nada, llegar a `x` es inválido, no es una valor.

Las reglas para la evaluación no definen cómo agrupa la aplicación (que naturalmente esperaríamos que agrupe a izquierda), esa desambiguación debe incluirse en la definición de la sintaxis del lenguaje.

Ejemplo:

```
(λx.λy.y x) (λz.z) (λa.λb.b) -- por β --> (λy.y (λz.z)) (λa.λb.b)
(λy.y (λz.z)) (λa.λb.b) -- por β --> (λa.λb.b) (λz.z)
(λa.λb.b) (λz.z) -- por β --> (λb.b)
```

Podemos extender el cálculo, por ejemplo agregar los booleanos, agregando abstracciones como veníamos haciendo hasta ahora con el enfoque operacional (agregando cuáles son términos, cuáles son valores y qué reglas aplican para esos términos) o representándolas con las ya existentes, que sería enfoque denotacional.

Vamos a ir por este nuevo enfoque, viendo los Booleanos de Church, representando true y false con lambdas que tengan un comportamiento similar al que hubiéramos hecho:

```
true = λt.λf.t
false = λt.λf.f
```

Si fuéramos a hacer un if para trabajar con los booleanos, la primer idea que surge es: `if = λc.λs.λn.c s n`. Sin embargo, esto mismo podríamos pensarlo en Haskell como: `if c s n = c s n` que sabemos que point-free es lo mismo que `if c = c`, o sea `if = λc.c`... la identidad. O sea, que los booleanos de Church son su propio if. :mindblown:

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

Ejercicios fáciles para validar que no nos perdimos:
```
or = λi.λd.???
not = λb.???
```