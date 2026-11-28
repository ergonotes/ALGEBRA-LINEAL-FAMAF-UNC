**Teorema.** Sean \($V$\) y \($W$\) espacios vectoriales de dimensión finita sobre el cuerpo $F$. Sea \($\mathcal{B}$\) una base ordenada de \($V$\) con base dual \($\mathcal{B}^*$\), y sea \($\mathcal{B}'$\) una base ordenada de \($W$\) con base dual \($\mathcal{B}'^*$\). Sea \($T$\) una transformación lineal de \($V$\) en \($W$\); sea \($A$\) la matriz de \($T$\) respecto a \($\mathcal{B}$\), \($\mathcal{B}'$\) y sea \($B$\) la matriz de \($T^t$\) respecto a \($\mathcal{B}'^*$\), \($\mathcal{B}^*$\). Entonces \($B_{ij} = A_{ji}$\).
****
**Demostración.** Sea

$$ \mathcal{B} = \{\alpha_1, \ldots, \alpha_n\}, \qquad \mathcal{B}' = \{\beta_1, \ldots, \beta_m\}, $$
$$ \mathcal{B}^* = \{f_1, \ldots, f_n\}, \qquad \mathcal{B}'^* = \{g_1, \ldots, g_m\}. $$

Por definición,

$$ T\alpha_j = \sum_{i=1}^m A_{ij}\beta_i, \qquad j = 1, \ldots, n $$
$$ T^tg_j = \sum_{i=1}^n B_{ij}f_i, \qquad j = 1, \ldots, m. $$

Por otro lado,

$$
(T^tg_j)(\alpha_i) = g_j(T\alpha_i) \\
= g_j \left( \sum_{k=1}^m A_{ki}\beta_k \right) \\
= \sum_{k=1}^m A_{ki}g_j(\beta_k) \\
= \sum_{k=1}^m A_{ki}\delta_{jk} \\
= A_{ji}.
$$

Para cualquier funcional lineal \($f$\) sobre \($V$\)

$$ f = \sum_{i=1}^n f(\alpha_i)f_i. $$

Si se aplica esta fórmula al funcional \($f = T^tg_j$\) y se considera que \($(T^tg_j)(\alpha_i) = A_{ji}$\), se tiene

$$ T^tg_j = \sum_{i=1}^n A_{ji}f_i $$