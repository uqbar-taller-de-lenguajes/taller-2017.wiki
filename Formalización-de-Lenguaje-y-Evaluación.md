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
t ::= true
    | false
    | if t then t else t
```

En este ejemplo, la **meta-variable** `t` describe todas las posibles formas puede tomar un término. Por supuesto, cómo toda representación, viene de la mano de ciertas premisas que tenemos que aceptar de antemano (por ejemplo, que todas las apariciones de meta-variables tienen que sustituirse por términos validos para conformar un término válido). Esto no está escrito en ningún lado y la gramática en si no provee un mecanismo de cómo hacerlo, y está bien: ese no es su objetivo, sino que simplemente apunta a explicarle de la forma más clara y concisa cómo está constituida la estructura sintáctica del lenguaje a un lector que conoce las reglas.

Si leemos un poco más, podemos aprender que hay muchas formas equivalentes de describir los términos de un lenguaje. De hecho, todas las siguientes son definiciones equivalentes del mismo lenguaje:

**Definición Inductiva**
```
{ true, false } ⊆ T;
t₁ ∈ T, t₂ ∈ T, t₃ ∈ T ⇒ { if t₁ then t₂ else t₃ } ⊆ T;
```

**Definición por Reglas de Inferencia**
```
                                 t₁ ∈ T    t₂ ∈ T    t₃ ∈ T
                                 ――――――――――――――――――――――――――
true ∈ T        false ∈ T        if t₁ then t₂ else t₃ ∈ T
```

**Definición Concreta**
```
S₀   = Ø
Sₙ₊₁ = { true, false } ∪ { if t₁ then t₂ else t₃ | t₁, t₂, t₃ ∈ Sₙ }

donde T es la unión de Sₙ ∀ n ∈ ℕ
```

La gramática que vimos al principio es simplemente una notación compacta de la definición *inductiva*. Ok, pero cuál representación es mejor? Bueno... Depende qué queramos hacer. Algunas definiciones responden preguntas que otras, para preservar una lectura más clara, dan por sentado (por ejemplo, en las tres variantes que presentamos se hace diferencia entre los sub-términos de `if-then-else`, llamándolos `t₁`, `t₂` y `t₃`, mientras que en la gramática se refiere a los tres simplemente como `t` y asume que el lector entiende que pueden ser términos distintos).

Las *reglas de inferencia* son una forma genérica y bien conocida para hablar de "cosas que ocurren si ocurren otras cosas" y vienen muy bien para construir un "árbol" que acompañe los pasos de un razonamiento (vamos a hacer eso más adelante).

Por otro lado las definiciones basadas más directamente en abstracciones propias del trabajo con conjuntos (cómo la *definición concreta*) son especialmente buenas cuando quiero pensar en el lenguaje como un conjunto y aprovechar los teoremas y propiedades de los mismos para demostrar algo.

Por lo pronto, vamos a quedarnos con la representación de gramáticas que vimos al principio para los términos del lenguaje (porque es en muchos sentidos la más clara, la menos paspada y la más fácil de llevar a código), pero vamos a volver a usar las *reglas de inferencia* pronto.

### Semántica





lenguaje básico: booleanos
 - terminos y evaluación

definiciones básicas:
 - termino
 - valor
 - forma normal




orden de evaluación, asociatividad y precedencia

propiedades importantes:
 - convergencia
 - ???

cómo se prueba?
  prueba por inducción
  definición de orden

agregamos numeros: terminos y sintaxis

calculo lambda?

tarea