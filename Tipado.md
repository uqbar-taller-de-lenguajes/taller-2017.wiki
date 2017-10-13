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

- Unit
- Sequence (;)
- Wildcard (_)
- Ascription (as)
- Let
- Pairs => Tuples => Records
- Sums => Variants (ej: Option) => Enums
- Recursión General: fixed no tipa en el calculo simplemente tipado
- Lists
- Referencias (Estado!)
- Excepciones

## Y ahora? (para la próxima): Subtipado