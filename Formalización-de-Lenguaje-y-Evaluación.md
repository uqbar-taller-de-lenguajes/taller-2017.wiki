# [[EN CONSTRUCCIÓN]]

## Porqué esto es importante?

Como constructores de lenguajes vamos a estar interesados en probar abstracciones nuevas, combinar features y pensar alternativas para las tecnologías actuales. Pero, cómo sabemos si las ideas que tenemos van a funcionar? Cómo hacemos para ponerlas a prueba? Y cómo lo hacen los científicos?

Como ingenieros podemos estar tentados a probar un concepto construyendo un prototipo funcional y desarrollando tests automáticos que verifiquen su integridad. Sin embargo, como ya vimos, los programas necesarios para llevar un lenguaje a la vida (compiladores, evaluadores, IDEs, etc.) son en general construcciones complejas y extensas y no siempre es trivial modificarlos para probar un concepto. Suele ser difícil abstraerse de los detalles de implementación y concentrarse en cómo trabajan las ideas detrás y muchas veces resulta imposible testear adecuadamente sin conocer la teoría correcta y los problemas habituales.

Entonces, nuestros objetivos para esta unidad son:
 * Aprender las herramientas y los enfoques que se usan para pensar los features de un lenguaje y demostrar sus propiedades.
 * Aprender un poco el "idioma" en el que está escrita la teoría a la que luego podemos recurrir para profundizar temas más complejos.
 * Aprender a aislar una porción de un lenguaje, reducirla a su mínima expresión y entender qué implica utilizarla en un contexto y qué requerimientos le impone.

## Lenguajes: Sintaxis y Semántica

Arranquemos bien de abajo: **Sintaxis** y **Semantica**. Si bien ya discutimos que significan estas ideas, es importante que entendamos cómo pueden ser bajadas a tierra, cómo son descritas en la bibliografía y qué representaciones son convenientes para qué fines.

### Sintaxis

En encuentros previos discutimos cómo representar la *sintaxis* de un lenguaje (es decir, el conjunto de términos que lo conforman) utilizando **gramáticas**. Por ejemplo, uno de los primeros lenguajes que presentamos puede describirse de la siguiente manera:

```
t ::=
      true
      false
      if t then t else t
```

En este ejemplo, la **meta-variable** `t` describe todas las posibles formas puede tomar un término. Por supuesto, cómo toda representación, viene de la mano de ciertas premisas que tenemos que aceptar de antemano (por ejemplo, que todas las apariciones de meta-variables tienen que sustituirse por términos validos para conformar un término válido). Esto no está escrito en ningún lado y la gramática en si no provee un mecanismo de cómo hacerlo, y está bien: ese no es su objetivo, sino que simplemente apunta a explicarle de la forma más clara y concisa cómo está constituida la estructura sintáctica del lenguaje a un lector que conoce las reglas.

Si leemos un poco más, podemos aprender que hay muchas formas equivalentes de describir los términos de un lenguaje. De hecho, todas las siguientes son definiciones equivalentes del mismo lenguaje:

---

**Definición Inductiva**
```
{ true, false } ⊆ T;
t₁ ∈ T, t₂ ∈ T, t₃ ∈ T ⇒ { if t₁ then t₂ else t₃ } ⊆ T;
```

---


**Definición por Reglas de Inferencia**
```
                                 t₁ ∈ T    t₂ ∈ T    t₃ ∈ T
                                 ――――――――――――――――――――――――――
true ∈ T        false ∈ T        if t₁ then t₂ else t₃ ∈ T
```

---

**Definición Concreta**
```
S₀   = Ø
Sₙ₊₁ = { true, false } ∪ { if t₁ then t₂ else t₃ | t₁, t₂, t₃ ∈ Sₙ }

donde T es la unión de Sₙ ∀ n ∈ ℕ
```

---

La gramática que vimos al principio es simplemente una notación compacta de la definición *inductiva*. Ok, pero cuál representación es mejor? Bueno... Depende qué queramos hacer. Algunas definiciones responden preguntas que otras, para preservar una lectura más clara, dan por sentado (por ejemplo, en las tres variantes que presentamos se hace diferencia entre los sub-términos de `if-then-else`, llamándolos `t₁`, `t₂` y `t₃`, mientras que en la gramática se refiere a los tres simplemente como `t` y asume que el lector entiende que pueden ser términos distintos).

Las *reglas de inferencia* son una forma genérica y bien conocida para hablar de "cosas que ocurren si ocurren otras cosas" y vienen muy bien para construir un "árbol" que acompañe los pasos de un razonamiento (vamos a hacer eso más adelante).

Por otro lado las definiciones basadas más directamente en abstracciones propias del trabajo con conjuntos (cómo la *definición concreta*) son especialmente buenas cuando quiero pensar en el lenguaje como un conjunto y aprovechar los teoremas y propiedades de los mismos para demostrar algo.

Por lo pronto, vamos a quedarnos con la representación de gramáticas que vimos al principio para los términos del lenguaje (porque es en muchos sentidos la más clara, la menos paspada y la más fácil de llevar a código), pero vamos a volver a usar las *reglas de inferencia* pronto.

### Semántica

Teniendo bien formalizada la sintaxis del lenguaje, es importante ahora encontrar una manera de asociar un significado a ella y describir cómo los términos son evaluados.

Existen 3 enfoques básicos para esto:

#### Semántica Operacional
Este enfoque especifica el comportamiento de un lenguaje definiendo una **máquina abstracta** para él. Esta máquina parte de un estado inicial (que para muchos lenguajes simples puede ser simplemente un término) y, en base a un conjunto de reglas que describen cómo se transiciona de un estado a otro, realiza una serie finita de pasos.

El significado de un término puede ser tomado cómo el estado final al que se llega aplicando la máquina a dicho término.


#### Semántica Denotacional
Este enfoque es más abstracto y consiste, básicamente, en definir un conjunto de funciones que mapeen cada término del lenguaje a un objeto matemático (como un número, función o conjunto) que modele su significado. Una ventaja de esta aproximación, es que, habiendo establecido estas relaciones, se pueden derivar propiedades para el lenguaje a partir de las propiedades del dominio semántico (es decir, si establezco que ciertos términos del lenguaje pueden ser modelados por una funciones, las reglas que rigen para las funciones también aplican a dichos términos).

#### Semántica Axiomática
Este es un enfoque más directo. En lugar de definir primero el comportamiento del lenguaje (proveyendo una semántica operacional o denotacional) y luego derivar leyes a partir de estas definiciones el método axiomático toma a las leyes mismas cómo la definición del lenguaje.

El significado de un término es lo que puede probarse sobre él.

Si bien el enfoque **Operacional** fue considerado inferior a los otros dos durante mucho tiempo por ser menos elegante y matemáticamente más débil, gradualmente se fue convirtiendo en el método preferido para definir lenguajes de programación por su simpleza y flexibilidad y la capacidad de lidiar mejor con problemas técnicos especialmente complejos (como concurrencia y no-determinismo).

## Un Primer Lenguaje

Transformemos la gramática que vimos en un lenguaje completo agregando una definición semántica sobre cómo evaluarlo:

**Sintaxis**
```
t ::=
      true
      false
      if t then t else t

v ::=
      true
      false
```

**Evaluación**
```
if true then t₂ else t₃ → t₂                             [E-IFTRUE]


if false then t₂ else t₃ → t₃                            [E-IFFALSE]


                   t₁ → t₁'                              [E-IF]
――――――――――――――――――――――――――――――――――――――――――――――
if t₁ then t₂ else t₃ → if t₁' then t₂ else t₃
```

Las definición del lenguaje se presenta dividida en dos secciones: la *sintaxis* y las *reglas de evaluación*.

En la sintaxis, las sustituciones asociadas a la meta-variable `t` (que define todos los términos del lenguaje), están complementadas por una nueva meta-variable `v` que define los **valores** (un subconjunto especial de los términos).

Las reglas de evaluación introducen el meta-operador `→`, que puede leerse cómo *"...reduce en un paso a..."*, e indica que el término a la izquierda puede sustituirse por el término a la derecha.

A su vez, estás reglas se presentan en 2 formas:
- **Axiomas**: Aserciones sin condición que se dan siempre por ciertas (como *[E-IFTRUE]* e *[E-IFFALSE]*).
- **Conclusiones** dependientes de **Premisas**: Similar a la notación que vimos antes, una linea horizontal separa un conjunto de condiciones que deben cumplirse para que una sustitución pueda tener lugar (en este caso, la regla *[E-IF]* puede leerse *"El término `if t₁ then t₂ else t₃` reduce a `if t₁' then t₂ else t₃` sii el término `t₁` reduce a `t₁'`"*).

**Nota:** Si les parece interesante cómo esto se asemeja a lo que se ve en Paradigmas en *Prolog*, googleen sobre la [Correspondencia Curry-Howard](https://en.wikibooks.org/wiki/Haskell/The_Curry%E2%80%93Howard_isomorphism) y se les va a volar la peluca.

Básicamente, estas reglas describen que transiciones son válidas durante la evaluación para convertir un término a otro. Cuando un término no pueden ser evaluado con ninguna regla se dice que es una **Forma Normal** y denota el fin de la ejecución.

En un lenguaje bien definido, los **Valores** deben ser **Formas Normales** (noten que no hay ninguna regla para reducir `true` o `false`) y sólo los valores se consideran "resultados exitosos" de una ejecución; es decir, en un programa bien construido, sólo los **valores** pueden ser **Formas Normales**. Cualquier Forma Normal que no sea un Valor se considera un error del programa, al cual nos referimos coloquialmente diciendo que la máquina de ejecución "se atascó".

### Orden de Evaluación, Asociatividad y Precedencia

Miremos detenidamente las reglas de evaluación, teniendo en cuenta que lo que NO dicen es tan importante como lo que dicen.
Podemos notar que *[E-IF]* es la única regla que puede aplicarse a un `if-then-else` cuya condición NO es un valor (`t` no puede ser un valor porque requiere que pueda sustituirse por otra cosa y los Valores son Formas Normales) y la sustitución que realiza consiste en hacer "avanzar" ese término. Eventualmente, dicho término va a convertirse en un valor y sólo entonces podrán aplicarse las reglas *[E-IFTRUE]* o *[E-IFFALSE]*. Hasta entonces los cuerpos del `if-then-else` no se transforma en absoluto; esto garantiza que la condición se evalúa antes que cualquiera de sus ramas.

Un manejo cuidadoso de las sustituciones permite controlar la estrategia de evaluación junto con cualquier aspecto de la asociatividad o la precedencia que no haya quedado determinado por la sintaxis.

**Ejercicio 2:** Desarrollar la evaluación del término `if if true then false else true then false else if true then true then false`.

```
if if true then false else true then false else if true then true then false

――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― [E-IF]

if false then false else if true then true then false

――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― [E-IFFALSE]

if true then true then false

――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― [E-IFTRUE]

true
```

**Ejercicio 2:** Cambiar las reglas de evaluación para que el if evalúe sus cuerpos antes que su condición y evaluar el mismo término que el ejercicio anterior.
```
                   t₂ → t₂'                              [E-IFTHEN]
――――――――――――――――――――――――――――――――――――――――――――――
if t₁ then t₂ else t₃ → if t₁ then t₂' else t₃


                   t₃ → t₃'                              [E-IFELSE]
――――――――――――――――――――――――――――――――――――――――――――――
if t₁ then t₂ else t₃ → if t₁ then t₂ else t₃'


                   t₁ → t₁'                              [E-IF]
――――――――――――――――――――――――――――――――――――――――――――――
if t₁ then v₂ else v₃ → if t₁' then v₂ else v₃
```

## Propiedades y Demostraciones

Hay muchas propiedades que podría interesarnos verificar que un lenguaje cumple. Algunas de las más importantes son:
* **Determinancia**:
```
Si t → t₁ y t → t₂ ⇒ t₁ = t₂
```
Esta regla puede leerse *"Para todo termino `t` si `t` puede reducirse utilizando dos pasos diferentes el término producido es el mismo"*. El corolario de esto es que, cuando esta propiedad se cumple, si existe más de una regla que pueda aplicarse a un término, no importa con cuál se reduzca, dado que el resultado será el mismo.

* **Unicidad de Forma Normal**:
```
Si t →* v₁ y t →* v₂ ⇒ v₁ = v₂
```
El símbolo `→*` en esta regla puede leerse cómo *"reduce en multiples pasos a"*. Cumplir con esta propiedad implica que toda secuencia de pasos con la que se deriva un término termina llegando a la misma Forma Normal. Si esto no se cumple, quiere decir que algunos términos podrían, a veces, evaluarse a un resultado y a veces a otro.

* **Confluencia**:
```
Si t →* t₁ y t →* t₂ ⇒ t₁ →* t₃ y t₂ →* t₃
```
Esta propiedad, también conocida como *Propiedad del Rombo*, plantea que si tengo un término que reduce a dos términos diferentes, entonces se espera que estos puedan volver a reducirse a un mismo término.

* **Terminación**:
Básicamente, un programa que "termina" es aquel para el cual existe un conjunto finito de pasos que llevan sus términos a una Forma Normal.


No es difícil imaginarse como entender y poder verificar estas propiedades impacta en la implementación de un interprete. Pero, fuera de los casos obvios, cómo puedo estar seguro de que se cumplen? En una palabra: **[Inducción](https://es.wikipedia.org/wiki/Inducci%C3%B3n_matem%C3%A1tica#Demostraciones_por_inducci.C3.B3n)**.

Es posible que estemos acostumbrados a pensar en la inducción como una herramienta para demostrar propiedades sobre conjuntos numéricos, pero lo cierto es que puede aplicarse sobre cualquier conjunto sobre el que se defina una relación de orden bien fundado. Y que era orden? Simplemente una relación `<` cualquiera que cumpla con ser:
* **Reflexiva**: `a < a`
* **Antisimetrica**: `Si b < a y a < b ⇒ a = b`
* **Transitiva**: `Si a < b y b < c ⇒ a < c`

Resulta que el conjunto de los términos de nuestro lenguaje cumplen con esto si decimos que **"t₁ precede a t₂ si t₁ es subtérmino de t₂"**. Entonces, por ejemplo, podemos decir que `true` **<** `if true else true else false` **<** `if true then false else if true then true then false`.

No vamos a ponernos a demostrar propiedades, pero la bibliografía está llena de ejemplos y demostraciones sobre muchisimas implementaciones distintas.

**Ejercicio**: De forma intuitiva, cuáles de estas propiedades se cumplen para nuestro lenguaje? Y con el `if` que evalúa lazy?

## Extendiendo el lenguaje: Números

Ampliemos ahora la definición del lenguaje para incluir expresiones numéricas:

**Sintaxis**
```
t ::= ...
      0
      succ t
      pred t
      iszero t

v ::= ...
      nv

nv ::=
       0
       succ nv
```

**Evaluación**
```
     t₁ → t₁'                                            [E-SUCC]
――――――――――――――――――
succ t₁ → succ t₁'


pred 0 → 0                                               [E-PREDZERO]


pred succ( nv) → nv                                      [E-PREDSUCC]


     t₁ → t₁'                                            [E-PRED]
――――――――――――――――――
pred t₁ → pred t₁'


iszero 0 → true                                          [E-ISZEROZERO]


iszero (succ nv) → false                                 [E-ISZEROSUCC]


       t₁ → t₁'                                          [E-IFTHEN]
――――――――――――――――――――――
iszero t₁ → iszero t₁'
```


**Ejercicio 1**: Usar las nuevas reglas para evaluar el programa: `if iszero pred succ 0 then succ succ 0 else pred false`.

**Ejercicio 2**: Se siguen cumpliendo las propiedades que discutimos sobre el lenguaje?


## Errores

Si prestamos atención a las nuevas reglas, es posible ahora construir términos que no son valores pero tampoco pueden ser reducidos (Ej: `succ true`). Estos son los estados "erróneos" o "de atasco" en los que puede terminar la evaluación. Esto es lo que vuelve importante la definición de valores, permite distinguir entre una Forma Normal acceptable y una errónea.

Alternativamente, es posible agregar un nuevo término que represente un "Estado Erróneo":

**Sintaxis**
```
badnat ::=
           wrong
           true
           false

badbool ::=
            wrong
            nv
```

**Evaluación**
```
if badbool then t₁ else t₂ → wrong                       [E-IFWRONG]

succ badnat → wrong                                      [E-SUCCWRONG]

pred badnat → wrong                                      [E-PREDWRONG]

iszero badnat → wrong                                    [E-ISZEROWRONG]
```

La mayoría de estos estados pueden prevenirse antes de evaluar. Más adelante vamos a aprender a hacer esto analizando los tipos de los términos.


## Cálculo Lambda (No-Tipado)

El Cálculo Lambda (o, mejor dicho, LOS Cálculos Lambda) son una herramienta interesante porque modelan una de las piezas centrales (y más flexibles) de la computación: La **Abstracción**. Variantes de estos cálculos se utilizan muchísimo para probar conceptos u analizar propiedades y son una de las construcciones más estudiadas en la bibliografía.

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

[[TODO]]

`x` es cualquier identificador

`[x ↦ v]` significa

se asume que cada nivel de  lambda tiene una variable con nombre distinto. Renombre beta

el único valor es la lambda


podemos extender el cálculo agregando abstracciones o representándolas con las ya existentes.