[[EN CONSTRUCCIÓN]]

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