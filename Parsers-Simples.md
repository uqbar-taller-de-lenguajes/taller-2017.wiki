## Código

El código visto durante este encuentro, las tareas y los tests para las mismas pueden encontrarse en [https://github.com/uqbar-taller-de-lenguajes/tdl-simple-parser](https://github.com/uqbar-taller-de-lenguajes/tdl-simple-parser).


## pegjs

- se puede usar código JS entre llaves para usar después en transformaciones
- siempre arrancamos por una regla que es equivalente al lenguaje, lo que simplifica el testeo, y la herramienta lo toma automáticamente como principal (start rule).
- pegjs de la lata te da estructuras de listas de listas... de strings, y las transformaciones agregadas de javascript sirven para que nos de algo más conveniente
- con esto lo que logramos es generar un string que resulte más conveniente para seguir trabajando
- genera automáticamente metadata relativa al contexto de parseo de cada cosa
- se puede representar el mismo lenguaje con más de una gramática
- no trabaja sobre un lexer, por ende si hay que tener en cuenta los espacios/tabs/enters de forma libre... se parsean con una gramática bien conocida que generaliza todo y se cumple si aparecen (ya sea obligatorio u opcional). Luego hay que manualmente determinar en qué lugares deben, no deben o pueden aparecer espacios dentro de la gramática del lenguaje.

### Sobre el parseo de un caracter de código morse
- es importante tener en cuenta el orden en el que se listan los patrones a matchear en el caso de que una de las cosas a parsear pueda calzar con más de un patrón
- alternativamente se puede trabajar con un switch post parseo del caracter delimitado por espacios de forma más genérica, de modo que el orden ya no es importante, peeero podrían haber caracteres inválidos y hay que manejarlo

## Testing
* Los tests tienen que ser abarcativos desde el punto de vista de coverage (dada la complejidad del problema) pero mantenibles, evitando todo lo posible la redundancia entre tests. No hay que perder el foco y no testear las cosas que van más allá de la gramática (ej, si pegjs funciona como esperamos).
* Dado que el parser es autogenerado, es importante que los tests sean bien concretos, de esa forma los errores pueden identificarse más fácil sólo en base a la gramática. Y también es importante testear los casos infelices que no deberían ser parseados.
* Vale mucho la pena invertir tiempo en funciones auxiliares y cosas que simplifiquen la definición de los tests y evitar repetir la información de a qué espero que se parsee.
* El testeo masivo tiene más gracia yendo de punta a punta, con todo el proceso de compilación, más que solamente el parseo.

## Propuesta de trabajo para la semana

1. Hacer un parser de XML que genere un modelo análogo al utilizado por el parser de JSON que vimos:
```
{
  type : '...',
  content: []
}
```


2. Hacer el punto anterior pero sin tirar excepciones en las transformaciones (o sea que la gramática cubra sólo los casos válidos).

3. Hacer un parser para un lenguaje simple, descrito por la siguiente gramática:
  ```
  t :-
    true
    false
    if t then t else t
  ```
  Pensar y elegir el meta-modelo con el cual representarlo.

4. Extender el lenguaje del punto anterior agregando una representación para los números:
```
  t:-
    ...
    0
    succ t
    prev t
    isZero
```
Notar que `succ t` y `prev t` son valores que representan números (por ejemplo, 3 se escribiría `succ succ succ 0`). No hace falta preocuparse porque `succ` y `prev` se usen sólo con números, eso sería un chequeo de tipos y vamos a considerarlo más adelante.