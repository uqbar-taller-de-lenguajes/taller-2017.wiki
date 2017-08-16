## Recapitulación rápida

En el último encuentro habíamos empezado a usar `pegjs` para generar los parsers de algunas sintaxis sencillitas. En particular nos interesa la última que propusimos de tarea, que define un lenguaje muy sencillo que trabaja con booleanos y naturales:

```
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

// Gramaticas con recursividad a derecha (No hay problema)
// A -> xA | ε

// Gramaticas con recursividad a izquierda directa (Woops...)
// A -> Ax | ε

// Gramaticas con recursividad a izquierda indirecta (Más Woops...)
// A -> B
// B -> Ax | ε

// A -> BAx
// B -> ... | ε

// Intuición general de cómo resolver la mayoría de los casos:

// A -> AB | C

// Se reemplaza por:

// A  -> CA'
// A' -> BA' | ε
// Donde B no puede ser vacío

// Ejemplo con cadena de mensajes

// Agregamos la suma y la resta
// Charlamos de cómo se implementa. Tal vez son mensajes a los números, tal vez primitivas. A la gramática no le importa, esas son transformaciones.
// Agregamos parentesis para agrupar terminos
// Agregamos la multiplicación y división
// Pensamos ahora en la precedencia
// Ampliamos a más operadores
// Generalizamos

// exp = precedence[Max] | ...
// precedence[N] = precedence[N-1] ( operator[N] precedence[N] )*
// precedence[0] = '('exp')' ( operator[0] precedence[0] )*

// No consideramos ni transformaciones ni espacios
// msg = id '.' id parameters
// Ok, ahora la pregunta es cómo se conecta eso con las demás reglas:
// Una primera intuición naive podría ser simplemente decir que es una expresión:
// expr = msg / ...
// En principio parecería funcionar bien pero, en un lenguaje basado en objetos, no sería raro que quiera mandarle mensajes a los literales, o al resultado de una expresión:
// 0.even()
// (5 + x).even()
// Eso hace que el receptor como id quede chico. Podríamos pensar en reescribir la gramática cómo:
// msg = exp '.' id parameters
// pero, opa! Eso nos da una recursividad a izquierda!
// expr = msg / ...
// msg = expr '.' id parameters

// Entonces qué se hace? Bueno... Seguimos el patrón o tratar de entender la intuición de qué falla y cómo se puede arreglar:

// INTUICIÓN
// ------------------------------------------------------------------------------------------------------------

// Si el problema está en que hay una recursividad infinita, la solución es agregar un caso de corte que la frene.
// Bajando eso al problema actual, la gramática dice que un mensaje empieza con una expresión, pero una expresión podría ser un mensaje.
// Está claro que, para no estar yendo y viniendo deberíamos permitirle a alguna de las dos definiciones avanzar un poquito, sin depender de la otra.
// Entonces podríamos, por ejemplo, duplicar la idea de expresión: Están las expresiones y las expresiones sin incluir los mensajes (receptores):

// expr = value / id / msg
// receptor = value / id
// msg = receptor '.' id parameters

// Bien, eso detiene la recursividad, básicamente matando la posibilidad de que haya un envio de mensaje a la izquierda de otro.
// Si quisieramos agregar eso, necesitaríamos anteponerle alguna sintaxis que no requiera usar expr, por ejemplo, ponerlo entre parentesis:

// msg = receptor '.' id parameters
// receptor = value / id / '(' expr ')'

// Noten que ahora se espera leer un parentesis antes de leer una expr y hay además dos casos base que no requieren parentesis: valores y referencias
// Joya, entonces ya está! Ah, pero y si quiero mandar 2 mensajes encadenados?
// (obj.m()).n()
// Eso se vuelve bastaaaante incómodo... Un primer impulso podría ser agregar el envio de mensajes a los receptores, fuera del parentesis:
// msg = receptor '.' id parameters
// receptor = value / id / msg / '(' expr ')'
// pero eso nos dejaría con otra recursividad a izquierda!
// la solución es reemplazar eso por una recursividad más cómoda: A derecha

// msg = receptor envio
// envio = ('.' id parameters) envio | ('.' id parameters)
// receptor = value / id / '(' expr ')'

// que en pegjs puede escribirse mucho más cómodo así:

// msg = receptor ('.' id parameters)*
// receptor = value / id / '(' expr ')'

// APLICANDO EL PATRON
// ------------------------------------------------------------------------------------------------------------

// primero se lleva a una forma más parecida a:
// A -> AB | C

// msg = expr '.' id parameters
// expr = msg / ...

// msg = (msg / ...) '.' id parameters

// msg = msg '.' id parameters / (...) '.' id parameters
// Donde:
// A = msg
// B = '.' id parameters
// C = (...) '.' id parameters
// Entonces, aplicando la sustitución que vimos:
// A  -> CA'
// A' -> BA' | ε
// Queda:

// msg = (...) '.' id parameters A'
// A'  = '.' id parameters A' / ε

// Que podemos reescribir más lindo así:

// msg = (...) '.' id parameters A'
// A'  = ('.' id parameters A')?

// msg = (...) '.' id parameters A'
// A'  = ('.' id parameters)*

// msg = (...) '.' id parameters ('.' id parameters)*

// msg = (...) ('.' id parameters)*

// msg = receptor ('.' id parameters)*
// receptor = (...)