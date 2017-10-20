# [[<<En Construcción>>]]

## Formalizando el Tipado

Vamos a llamar "**Error de Tipo**" a la situación en la cual no se puede aplicar ninguna regla de evaluación sobre un término válido del lenguaje que no es un valor (Es decir, una forma normal que no es un valor == atasco == error de tipos). El corolario de esto es que, si un término válido no tiene errores de tipo no debería atascarse. 

La idea es desarrollar un mecanismo que nos permita detectar esta situación sin tener que evaluar la expresión en cuestión.

Las herramientas que vamos a usar para esto son similares a las que usamos para evaluar: Vamos a pensar un conjunto de reglas que al aplicarse determinan el tipo de un término.

Este análisis puede ser bastante complejo, de hecho en general se divide en dos chequeos diferentes: **Tipado** y **Subtipado**.
 - La relación de **Tipado** se da entre una expresión y un tipo.
 - El **Subtipado** relaciona exclusivamente tipos, no expresiones. Este analisis puede ser más complejo y vamos a dejarlo para más adelante.

## Tipando las Expresiones Aritméticas

Recordamos las reglas iniciales con las que modelamos nuestro lenguaje simple con booleanos y números.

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

Vamos a complementar estas definiciones con una definición de tipos para los términos:

**Tipado**
```
T ::=
      Bool
      Nat

true: Bool                                               [T-TRUE]

false: Bool                                              [T-FALSE]

t₁: Bool   t₂: T   t₃: T                                 [T-IF]
―――――――――――――――――――――――――
if t₁ then t₂ else t₃ : T

0: Nat                                                   [T-ZERO]

   t: Nat                                                [T-SUCC]
――――――――――――
succ t : Nat

   t: Nat                                                [T-PRED]
――――――――――――
pred t : Nat

    t: Nat                                               [T-ISZERO]
―――――――――――――――
iszero t : Bool
```

Como podemos ver, modelar estas reglas no es muy distinto a lo que venimos haciendo hasta ahora: Simplemente describimos, para cada término, la asociación al tipo al que pertenece. El proceso de realizar un chequeo de tipos no es distinto al de evaluación: Simplemente aplicamos las reglas sobre la expresión deseada hasta que, o bien llegamos a un tipo definido, o bien nos atascamos (en cuyo caso decimos que la expresión "no tipa"). De esto se desprende que consideramos que un término `t` es *Tipable* o *Tipa Bien* si existe algún `T` tal que `t:T`.

**Ejercicio:** Derivar el tipo de la expresión `if iszero 0 then 0 else pred 0`

```
    ―――――――[T-ZERO]                               ―――――――[T-ZERO]
    0 : Nat                                       0 : Nat
―――――――――――――――[T-ISZERO]    ―――――――[T-ZERO]    ―――――――――――[T-PRED]
iszero 0 : Bool              0 : Nat            pred 0: Nat
―――――――――――――――――――――――――――――――――――――――――――――――――――――――――――[T-IF]
            if iszero 0 then 0 else pred 0 : Nat
```

## Propiedades Importantes
  - **Unicidad**: Cada término tiene, como máximo, un único tipo.
  - **Progreso**: Un término bien tipado no es un atasco (o es un valor o se puede aplicar un paso de evaluación).
  - **Preservación**: Si se aplica un paso de evaluación a un término bien tipado, el término resultante también es bien tipado.
  Se desprende que un término bien tipado no se atasca.
  Esto quiere decir que si se demuestra Progreso y Preservación el sistema de tipos es **Seguro**.

## Cálculo Lambda Simplemente-Tipado

- Tenemos que poder tipar una abstracción cómo `λx.t`.
  - Introducimos la notación T→T
  - Surge la pregunta de cómo saber el tipo del parámetro?
     - Implícito: Podríamos tratar de deducirlo en base a su uso en el término t. Pero, y si no se usa? Es complejo...
     - Explicito: Podemos cambiar nuestra sintaxis para que el tipo forme parte de la sintáxis: `λx:T.t`
  - Una vez que sabemos el tipo del parámetro, está claro que el tipo de retorno de la función va a ser el tipo del cuerpo, donde las ocurrencias del parámetro se asumen del tipo que fue anotado. En principio esto parece sencillo pero, dado que podrían haber abstracciones anidadas, algunas expresiones podrían requerir información de su contexto. Ej: Para poder tipar la expresión *abierta* `λx:Nat.y` necesito saber cómo fue declarado `y`en el contexto padre (por ejemplo, `λy:Bool.λx:Nat.y`). Vamos a representar esta noción transformando nuestra relación de tipado de la binaria `t : T` a la ternaria `Γ ⊢ t : T` que puede leerse *"El término `t` tiene tipo `T` en el contexto de tipado (también llamando ambiente de tipado) `Γ`"*. Podemos pensar en `Γ` cómo un conjunto de asunciones de la forma `x:T`.

Teniendo esto, podemos extender nuestra definición original de Cálculo Lambda para incluir reglas de tipado:

**Sintaxis**
```
t ::=
      x
      λx:T.t
      t t

v ::=
      λx:T.t

T ::=
      T→T

Γ ::=
      Ø
      Γ,x:T
```

**Evaluación**
```
   t₁ → t₁'                                              [E-APP1]
――――――――――――――
t₁ t₂ → t₁' t₂

  t₂ → t₂'                                               [E-APP2]
――――――――――――
v t₂ → v t₂'

(λx:T.t) v → [x ↦ v]t                                    [E-APPABS]
```

**Tipado**
```
x:T ∊ Γ                                                  [T-VAR]
――――――――――
Γ ⊢ x : T

 Γ, x:T₁ ⊢ t : T₂                                        [T-ABS]
―――――――――――――――――――
Γ ⊢ λx:T₁.t : T₁→T₂

Γ ⊢ t₁:T₂→T    Γ ⊢ t₂→T₂                                 [T-APP]
――――――――――――――――――――――――
     Γ ⊢ t₁ t₂ : T
```

## Extensiones Simples

### Unit

Unit es un tipo al cual pertenece un único valor y suele utilizarse como tipo de retorno para operaciones cuyo resultado no importa.


**Sintaxis**
```
t ::= ...
      unit

v ::= ...
      unit

T ::= ...
      Unit
```

**Tipado**
```
Γ ⊢ unit : Unit                                          [T-UNIT]
```

### Secuenciamiento

Teniendo `Unit` como tipo podemos modelar expresiones cuyo resultado no importa y sólo se evalúan por los efectos que producen. Podemos pensar al **Secuenciamiento* como un operador sintáctico (';') que combina dos expresiones y retorna otra expresión que al ser evaluada evalúa las dos expresiones originales en orden, descartando el resultado de la primera y retornando el de la segunda.

Para esto no es necesario introducir nuevos tipos ni reglas de evaluación, simplemente alcanza con plantear la siguiente invariante (o regla de re-escritura):

```
t₁;t₂ ≝ (λ_:Unit.t₂) t₁
```

Noten que, por las reglas de tipado de las Abstracciones, sólo puedo ignorar el resultado de términos de tipo `Unit` (es decir, a la izquierda de un `;`, sólo puedo tener una expresión de tipo `Unit`). Esto refuerza la separación entre operaciones con efecto y consultas.

### Adscripción

La **Adscripción** introduce en el lenguaje la capacidad de explicitar en el código el tipo de un término cualquiera.

**Sintaxis**
```
t ::= ...
      t as T
```

**Evaluación**
```
v₁ as T → v₁                                             [E-ASCRIBE]

     t₁ → t₁'                                            [E-ASCRIBE1]
――――――――――――――――――
t₁ as T → t₁' as T
```

**Tipado**
```
  Γ ⊢ t : T                                              [T-ASCRIBE]
――――――――――――――
Γ ⊢ t as T : T
```

Ojo! No hay que confundir esto con un **casteo**. Si prestan atención a la regla de tipado `[T-ASCRIBE]` pueden ver que un tipo `T` sólo puede ser asociado a un término de tipo `T`.

Ahora mismo no parece una herramienta especialmente útil, pero vamos a sacarle jugo más adelante...

### Definiciones Locales

A veces puede ser útil darle un nombre a un término en cierto contexto, especialmente trabajando con funciones anónimas. Las definiciones locales permiten acotar el scope de los nombres en el programa y evaluar una única vez un término que se usa en varios lugares.

**Sintaxis**
```
t ::= ...
      let x = t in t
```

**Evaluación**
```
let x=v in t → [x↦v]t                                    [E-LETV]

            t₁ → t₁'                                     [E-LET]
――――――――――――――――――――――――――――――――
let x=t₁ in t₂ → let x=t₁' in t₂
```

**Tipado**
```
Γ ⊢ t₁:T₁    Γ,x:T₁ ⊢ t₂:T₂                              [T-APP]
―――――――――――――――――――――――――――
  Γ ⊢ let x=t₁ in t₂ : T₂
```

### Pares

Recordando lo que hicimos en encuentros anteriores podemos introducir (y ahora, tipar) algunas estructuras más complejas. Empecemos por los Pares (o Tupla de aridad 2).

**Sintaxis**
```
t ::= ...
      {t,t}
      t.1
      t.2

v ::= ...
      {v,v}

T ::= ...
      TxT
```

**Evaluación**
```
{v₁,v₂}.1 → v₁                                           [E-PAIRBETA1]

{v₁,v₂}.2 → v₂                                           [E-PAIRBETA2]

  t → t'                                                 [E-PROJ1]
――――――――――
t.1 → t'.1

  t → t'                                                 [E-PROJ2]
――――――――――
t.2 → t'.2

     t₁ → t₁'                                            [E-PAIR1]
――――――――――――――――――
{t₁,t₂} → {t₁',t₂}

     t₂ → t₂'                                            [E-PAIR2]
――――――――――――――――――
{v₁,t₂} → {v₁,t₂'}
```

**Tipado**
```
 Γ ⊢ t₁:T₁    Γ ⊢ t₂:T₂                                  [T-PAIR]
―――――――――――――――――――――――
  Γ ⊢ {t₁,t₂} : T₁xT₂

Γ ⊢ t: T₁xT₂                                             [T-PROJ1]
――――――――――――
Γ ⊢ t.1 : T₁

Γ ⊢ t: T₁xT₂                                             [T-PROJ2]
――――――――――――
Γ ⊢ t.2 : T₂
```

Probablemente no sea necesario explicar cómo funciona una Dupla pero cabe resaltar un par de detalles:
 - Los elementos de una Dupla están "ordenados". No es lo mismo una tupla de tipo `IntxString` que una de tipo `StringxInt`.
 - Una Dupla se compone de *Valores* y, antes de poder proyectar cualquiera de ellos se debe evaluar todo su contenido lo cual ocurre en orden de izquierda a derecha, es decir, no puedo acceder a la posición 1 de una Dupla si el contenido de la posición 2 se atasca.

### Tuplas

No es difícil imaginarse que nuestra definición para tuplas de aridad 2 puede generalizarse para cualquier aridad N. La parte más incomoda es establecer una forma de escritura para la formalización:

**Sintaxis**
```
t ::= ...
      {tᵢ}    // Para todo i ∈ 1..N
      t.i

v ::= ...
      {vᵢ}

T ::= ...
      {Tᵢ}
```

**Evaluación**
```
{vᵢ}.j → vⱼ   // Para j ∈ 1..i                           [E-PROJTUPLE]

  t → t'                                                 [E-PROJ]
――――――――――
t.j → t'.j

        tⱼ → tⱼ'          // Para i ∈ 1..j, k ∈ j..N     [E-TUPLE]
――――――――――――――――――――――――
{vᵢ,tⱼ,tₖ} → {vᵢ,tⱼ',tₖ}
```

**Tipado**
```
for each i Γ ⊢ tᵢ:Tᵢ                                     [T-TUPLE]
――――――――――――――――――――
  Γ ⊢ {tᵢ} : {Tᵢ}

Γ ⊢ t: {Tᵢ}     // Para j ∈ 1..i                         [T-PROJ]
――――――――――――
Γ ⊢ t.j : Tⱼ
```

### Registros

Por último, podemos pensar en los **Registros** como tuplas donde cada aridad tiene asociada una *etiqueta* `l` en lugar de un número entero.

**Sintaxis**
```
t ::= ...
      {lᵢ=tᵢ}    // Para todo i ∈ 1..N
      t.l

v ::= ...
      {lᵢ=vᵢ}

T ::= ...
      {lᵢ:Tᵢ}
```

**Evaluación**
```
{lᵢ=vᵢ}.lⱼ → vⱼ                                          [E-PROJRCD]

  t → t'                                                 [E-PROJ]
――――――――――
t.l → t'.l

                 tⱼ → tⱼ'                                [E-RCD]
――――――――――――――――――――――――――――――――――――――――――
{lᵢ=vᵢ,lⱼ=tⱼ,lₖ=tₖ} → {lᵢ=vᵢ,lⱼ=tⱼ',lₖ=tₖ}
```

**Tipado**
```
for each i Γ ⊢ tᵢ:Tᵢ                                     [T-RCD]
―――――――――――――――――――――
Γ ⊢ {lᵢ=tᵢ} : {lᵢ:Tᵢ}

Γ ⊢ t: {lᵢ:Tᵢ}                                           [T-PROJ]
――――――――――――――
Γ ⊢ t.lⱼ : Tⱼ
```

### Variantes

Las **Variantes** (o *Uniones Disjuntas de Tipos*) permiten definir valores que pueden tomar diferentes formas. Esto permite trabajar con datos heterogéneos y es especialmente útil en contextos donde no hay herencia de tipos.

**Sintaxis**
```
t ::= ...
      <l=t> as T
      case t of <lᵢ=xᵢ> ⇒ tᵢ

T ::= ...
      <lᵢ:Tᵢ>
```

**Evaluación**
```
case (<lⱼ=vⱼ> as T) of <lᵢ=xᵢ>⇒tᵢ  →  [xⱼ↦vⱼ]tⱼ          [E-CASEVARIANT]
 
                   t → t'                                [E-CASE]
――――――――――――――――――――――――――――――――――――――――――――
case t of <lᵢ=xᵢ>⇒tᵢ → case t' of <lᵢ=xᵢ>⇒tᵢ

          tᵢ → tᵢ'                                       [E-VARIANT]
――――――――――――――――――――――――――――
<lᵢ=tᵢ> as T → <lᵢ=tᵢ'> as T
```

**Tipado**
```
           Γ ⊢ tⱼ:Tⱼ                                     [T-VARIANT]
――――――――――――――――――――――――――――――――
Γ ⊢ <lⱼ=tⱼ> as <lᵢ:Tᵢ> : <lᵢ:Tᵢ>

Γ ⊢ t: <lᵢ:Tᵢ>     for each i Γ,xᵢ:Tᵢ ⊢ tᵢ: T            [T-PROJ]
―――――――――――――――――――――――――――――――――――――――――――――
      Γ ⊢ case t of <lᵢ=xᵢ>⇒tᵢ : T
```

Si uno no está habituado a esta abstracción puede parecer medio compleja, pero en realidad es bastante simple: Se define un tipo compuesto a partir de un conjunto de posibles "etiquetas" (una para cada forma). Luego, a la hora de usar un elemento, tenemos que especificar que hacer en caso de que dicho valor tenga cada una de las posibles formas.

Por ejemplo, el siguiente código definiría el tipo Maybe[Int]:
```
  // Esto quiere decir que un término de tipo MaybeNat puede tomar una de dos formas:
  // O bien es un <none=x>, donde x es de tipo Unit o bien es un <some=x> donde x es de tipo Nat
  MaybeNat = <none:Unit, some:Nat>

  // Dado un MaybeNat podemos usar la expresión case para trabajar con cada una de sus posibles formas.
  isEmpty = λx:MaybeNat.case x of
    <none=u> ⇒ true
  | <some=v> ⇒ false

  // También podemos construir un término de tipo MaybeNat asociando una etiqueta a su valor y adscribiéndolo.
  map = λf:Nat→Nat.λx:MaybeNat.case x of
    <none=u> ⇒ <none=unit> as MaybeNat
  | <some=v> ⇒ <some=f v> as MaybeNat

  filter = λf:Nat→Bool.λx:MaybeNat.case x of
    <none=u> ⇒ <none=unit> as MaybeNat
  | <some=v> ⇒ if f v then <some=v> as MaybeNat else <none=unit> as MaybeNat
``` 

### Referencias

Las herramientas que venimos aplicando pueden utilizarse para modelar la *alocación*, *reasignación* y *dereferencia* de referencias (o *punteros*) que normalmente se utilizan para modificar un estado global.

Para eso, necesitamos agregar alguna representación para el storage. Una forma simple es pensar en un "mapa" `µ` que asocie etiquetas `l` a valores `v`. También tenemos que pensar en los tipos de las cosas que almacenamos. Entonces, vamos a complementar nuestro dominio de tipos `Γ` con un nuevo conjunto `Σ` que representa el tipo de los valores asociados a cada etiqueta almacenada en el storage.

El problema es que, dado que cualquier función podría potencialmente cambiar el estado global, tenemos que modificar las reglas que planteamos hasta ahora para reflejar esto:

```
     t₁|µ → t₁'|µ'                                       [E-APP1]
―――――――――――――――――――――――
t₁ t₂ | µ → t₁' t₂ | µ'

     t₂|µ → t₂'|µ'                                       [E-APP2]
―――――――――――――――――――――――
v₁ t₂ | µ → v₁ t₂' | µ'

(λx:T.t) v | µ → [x ↦ v]t | µ                            [E-APPABS]
```

El cambio es simple, pero no menor: En cada aplicación tomamos, no solamente el resultado, sino el nuevo estado de `µ` como dominio para el siguiente paso.


**Sintaxis**
```
t ::= ...
      ref t      // Creación de Referencia (alocación)
      !t         // Dereferencia (acceso al contenido)
      t:=t       // Asignación
      l          // Ubicación en Storage

v ::= ...
      l

T ::= ...
      Ref T

µ ::=
      ø
      µ,l=v

Σ ::=
      ø
      Σ,l:T
```

**Evaluación**
1```
          l ∉ µ                                           [E-REFV]
―――――――――――――――――――――――――――――
ref v | µ   →   l | (µ,l ↦ v)

        t|µ → t'|µ'                                       [E-REF]
――――――――――――――――――――――――――
ref t | µ   →   ref t' | µ

 µ(l) = v                                                 [E-DEREFLOC]
――――――――――
!l|µ → v|µ

 t|µ → t'|µ'                                              [E-DEREF]
――――――――――――
!t|µ → !t'|µ

l:=v | µ  →  unit | [l↦v]µ                                [E-ASSIGN]

       t₁|µ → t₁'|µ'                                      [E-ASSIGN1]
――――――――――――――――――――――――――
t₁:=t₂| µ   →   t₁':=t₂| µ'

       t2|µ → t2'|µ'                                      [E-ASSIGN2]
――――――――――――――――――――――――――
v₁:=t₂| µ   →   v₁:=t₂'| µ'
```

**Tipado**
```
  Σ(l) = T                                               [T-LOC]
―――――――――――――
Γ|Σ ⊢ l:Ref T

     Γ|Σ ⊢ t:T                                           [T-REF]
―――――――――――――――――――
Γ|Σ ⊢ ref t : Ref T

Γ|Σ ⊢ t:Ref T                                            [T-DEREF]
―――――――――――――
Γ|Σ ⊢ !t : T

Γ|Σ ⊢ t₁:Ref T   Γ|Σ ⊢ t₂:T                              [T-ASSIGN]
―――――――――――――――――――――――――――
    Γ|Σ ⊢ t₁:=t₂ : Unit
```

### Excepciones

En otros encuentros vimos cómo se puede incorporar el manejo de errores al mecanismo de evaluación. Sin embargo, solamente planteamos una forma de continuar los casos de atasco, agregando reglas de evaluación que retornen un valor `error`. Dicho enfoque, si bien interesante, no es especialmente útil para el programador porque no ofrece una forma de manejar el error, generarlo a voluntad o agregar información que permita entenderlo mejor.

Un manejo más avanzado permite "lanzar" cualquier valor de tipo `E` y manejarlo similar a cómo se hace en varios lenguajes orientados a objetos sin dejar de chequear los tipos.

**Sintaxis**
```
t ::= ...
      raise t
      try t with t
```

**Evaluación**
```
(raise v) t → raise v                                    [E-APPRAISE1]

v₁ (raise v₂) → raise v₂                                 [E-APPRAISE2]

      t → t'                                             [E-RAISE]
――――――――――――――――――
raise t → raise t'

raise (raise v) → raise v                                [E-RAISERAISE]

try v with t → v                                         [E-TRYV]

try raise v with t → t v                                 [E-TRYRAISE]

            t₁ → t₁'                                     [E-RAISE]
――――――――――――――――――――――――――――――――
try t₁ with t₂ → try t₁' with t₂
```

**Tipado**
```
  Γ ⊢ t:E                                                [T-EXN]
―――――――――――――
Γ ⊢ raise t:T

Γ ⊢ t₁:T  Γ ⊢ t₂ : E→T                                   [T-TRY]
――――――――――――――――――――――
Γ ⊢ try t₁ with t₂ : T
```

El tipo `E` puede ser cualquier tipo que elijamos para representar los errores, incluyendo Nat (códigos de error), String (descripciones textuales del problema) o incluso un tipo variante:

```
E = <divideByZero: Unit, overflow: Unit, fileNotFound: String, ...>
```

### Recursión General

Como mencionamos el encuentro anterior, la expresión `fix`, usada para crear abstracciones recursivas, no puede ser tipada en el Cálculo Lambda Simplemente Tipado. Eso quiere decir que no podemos tener recursividad? No! Lo que podemos hacer es la trampa que hacemos siempre: Si no podemos definir algo en termino de las herramientas que tenemos podemos extender el lenguaje con una abstracción primitiva:

**Sintaxis**
```
t ::= ...
      fix t
```

**Evaluación**
```
fix (λx:T.t) → [x ↦ (fix (λx:T.t))]t                     [E-FIXBETA]

    t → t'                                               [E-FIX]
――――――――――――――
fix t → fix t'
```

**Tipado**
```
  Γ ⊢ t:T→T                                              [T-FIX]
――――――――――――
Γ ⊢ fix t :T
```

Esta definición puede usarse igual que la expresión `fix` presentada anteriormente. Incluso podemos crear una variante de la expresión `let-in` para expresiones recursivas que la aplique sin que el programador lo vea: 

```
letrec x:T = t₁ in t₂ ≝ let x = fix (λx:T.t₁) in t₂
```

Un ejemplo de uso sería así:

```
letrec factorial : Nat→Nat =
  λn:Nat.if m == 0 then 1 else m * (factorial (m - 1))
in factorial 5
```

Noten que la variable `factorial` puede utilizarse **en la definición** de `factorial`! Esto se debe a que el código anterior se reescribe a:

```
let factorial = fix (
  λfactorial:Nat→Nat.
    λn:Nat.if m == 0 then 1 else m * (factorial (m - 1))
) in factorial 5
```

Si prestan atención, van a notar que todas las apariciones de `factorial` antes del `in` se refieren al parámetro de la lambda que el fix va a proveer y no a la variable definida por el let.
El precio de poder definir esta re-escritura es que la expresión `letrec-in`, a diferencia del `let-in` debe incluir el tipo en su sintaxis.

## Tarea
 - Intentar definir las listas de naturales como una Variante de tipo.
 - Aplicar las ideas que vimos hoy para definir las listas de tipo variable (es decir Lista[T]) extendiendo la sintaxis, evaluación y tipado del lenguaje. Implementar ambos constructores (Cons y Nil) y las operaciones isnil, head y tail.