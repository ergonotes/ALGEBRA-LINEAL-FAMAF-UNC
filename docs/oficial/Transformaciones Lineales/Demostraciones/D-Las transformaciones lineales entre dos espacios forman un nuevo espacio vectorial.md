**Teorema.** Sean \($V$\) y \($W$\) espacios vectoriales sobre el cuerpo $F$. Sean \($T$\) y \($U$\) transformaciones lineales de \($V$\) en \($W$\). La función \($(T + U)$\) definida por

$$ (T + U)(\alpha) = T\alpha + U\alpha $$

es una transformación lineal de \($V$\) en \($W$\). Si \($c$\) es cualquier elemento de \($F$\), la función $(cT)$ definida por

$$ (cT)(\alpha) = c(T\alpha) $$

es una transformación lineal de \($V$\) en \($W$\). 

El conjunto de todas las transformaciones lineales de \($V$\) en \($W$\), junto con la adición y la multiplicación escalar aquí definidas, es un espacio vectorial sobre el cuerpo $F$.
****
***Demostración**.* Supóngase que \($T$\) y \($U$\) son transformaciones lineales de \($V$\) en \($W$\), que se define \($(T + U)$\) como se indicó. Entonces

$$
(T + U)(c\alpha + \beta) = T(c\alpha + \beta) + U(c\alpha + \beta) \\
= c(T\alpha) + T\beta + c(U\alpha) + U\beta \\
= c(T\alpha + U\alpha) + (T\beta + U\beta) \\
= c(T + U)(\alpha) + (T + U)(\beta)
$$

que dice que \($(T + U)$\) es una transformación lineal. En forma análoga,

$$
(cT)(d\alpha + \beta) = c[T(d\alpha + \beta)] \\
= c[d(T\alpha) + T\beta] \\
= cd(T\alpha) + c(T\beta) \\
= d[c(T\alpha)] + c(T\beta) \\
= d[(cT)\alpha] + (cT)\beta
$$

que dice que \($(cT)$\) es una transformación lineal.

Luego, para ver que el conjunto de [[1.Transformaciones Lineales]] de $V$ en $W$ (junto con estas operaciones) es **espacio vectorial**, se debe verificar cada una de las condiciones para la adición vectorial y la multiplicación escalar. 

El vector cero en este espacio será la transformación nula, que transforma cada vector de \($V$\) en el vector cero de \($W$\); cada una de las propiedades de las dos operaciones es consecuencia de la correspondiente propiedad de las operaciones en el espacio \($W$\). El conjunto entonces:

**Es no vacío:** La transformación nula $0: V \to W$, definida por $0(\alpha) = 0$ para todo $\alpha \in V$, es lineal, por lo que $0 \in L(V, W)$.

**Es cerrado bajo suma y producto por escalares:** Es lo que ya probamos en los dos cálculos anteriores ($T + U \in L(V, W)$ y $cT \in L(V, W)$).

Por lo tanto, $L(V, W)$ es un subespacio vectorial de $W^V$ (conjunto de todas las funciones de $V$ en $W$) y, en consecuencia, es un espacio vectorial sobre $F$.
