# [[<<En Construcción>>]]

## Formalizando el Tipado
 - la idea de tipo que aprendimos en Paradigmas => Ahora un error de tipos es una forma normal que no es un valor. 
 - las herramientas son similares
 - tipado vs. subtipado
  - tipado: relación entre expresión entre términos y tipos
  - subtipado: relación entre tipos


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
  - Unicidad: Cada término tiene, como máximo, un único tipo.
  - Progreso: Un término bien tipado no es un atasco (o es un valor o se puede aplicar un paso de evaluación).
  - Preservación: Si se aplica un paso de evaluación a un término bien tipado, el término resultante también es bien tipado.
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

- Referencias (Estado!)
- Excepciones
- Recursión General: fixed no tipa en el calculo simplemente tipado
- Lists

## Y ahora? (para la próxima): Subtipado