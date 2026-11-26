**Ejemplo 1.** Sea $n$ un entero positivo y $F$ un cuerpo. Si $A$ es una matriz $n \times n$ con elementos en $F$, la traza de $A$ es el escalar

$$ \operatorname{tr} A = A_{11} + A_{22} + \cdots + A_{nn}. $$

La función traza es un funcional lineal en el espacio de las matrices $F^{n \times n}$, pues

$$
\operatorname{tr} (cA + B) = \sum_{i=1}^n (cA_{ii} + B_{ii}) \\
\qquad\qquad\qquad = c \sum_{i=1}^n A_{ii} + \sum_{i=1}^n B_{ii} \\
\qquad\qquad\qquad = c \operatorname{tr} A + \operatorname{tr} B.
$$****
**Ejemplo 2.** Este puede ser el funcional lineal más importante en matemática. Sea $[a, b]$ un intervalo cerrado del eje real y sea $C([a, b])$ el espacio de las funciones reales continuas sobre $[a, b]$ . Entonces

$$ L(g) = \int_a^b g(t) \, dt $$

define un funcional lineal $L$ en $C([a, b])$.