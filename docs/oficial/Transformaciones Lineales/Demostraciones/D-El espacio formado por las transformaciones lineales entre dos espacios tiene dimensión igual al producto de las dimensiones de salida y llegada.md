**Teorema.** Sea \($V$\) un espacio vectorial de dimensión finita \($n$\) sobre el cuerpo \($F$\), y sea \($W$\) un espacio vectorial de dimensión finita \($m$\) sobre \($F$\). 
Entonces el espacio \($L(V, W)$\) es de dimensión finita y tiene dimensión $m \cdot n$.
****
**Demostración**. Sean

$$ \mathcal{B} = \{\alpha_1, \ldots, \alpha_n\} \quad \text{y} \quad \mathcal{B}' = \{\beta_1, \ldots, \beta_m\} $$

bases ordenadas de \($V$\) y \($W$\), respectivamente. Para cada par de enteros \($(p, q)$\) con \($1 \le p \le m$\) y \($1 \le q \le n$\) se define una transformación lineal \($E^{p,q}$\) de \($V$\) en \($W$\) por

$$
E^{p,q}(\alpha_i) = \begin{cases} 0, & \text{si } i \neq q \\ \beta_p, & \text{si } i = q \end{cases} 
$$
$$ = \delta_{iq}\beta_p. $$
(La **delta de Kronecker** $\delta_{iq}$ es simplemente una abreviatura que vale $1$ si los subíndices coinciden ($i = q$) y $0$ si son distintos ($i \neq q$))

De acuerdo a que [[D-Las imágenes de la base definen a toda la transformación]] (una función lineal queda definida de manera **única** en todo el espacio $V$ con solo especificar qué imagen le corresponde a cada vector de una base $\mathcal{B}$),

existe una transformación lineal única de \($V$\) en \($W$\) que satisface estas condiciones. 

Se afirma que las \($mn$\) transformaciones \($E^{p,q}$\) forman una base de \($L(V, W)$\).

Sea \($T$\) una transformación lineal de \($V$\) en \($W$\) arbitraria, $T \in L(V, W)$. 
Para cada \($j$\), \($1 \le j \le n$\), sean \($A_{1j}, \ldots, A_{mj}$\) las coordenadas del vector \($T\alpha_j$\) en la base ordenada \($\mathcal{B}'$\), es decir,

$$ T\alpha_j = \sum_{p=1}^m A_{pj}\beta_p. $$Queremos demostrar que
 $$ T = \sum_{p=1}^m \sum_{q=1}^n A_{pq} E^{p,q} $$

Sea $U = \sum_{p=1}^m \sum_{q=1}^n A_{pq} E^{p,q}$ (que sabemos es lineal, explicado en que [[D-Las transformaciones lineales entre dos espacios forman un nuevo espacio vectorial]]), queremos usar $U$ para construir cualquier $T \in L(V, W)$. 
Entonces para cada \($j$\)

$$
U\alpha_j = \sum_p \sum_q A_{pq} E^{p,q}(\alpha_j) \\
= \sum_p \sum_q A_{pq} \delta_{jq} \beta_p \\
= \sum_{p=1}^m A_{pj} \beta_p \\
= T\alpha_j
$$

y en consecuencia \($U = T$\). 

Viendo que los \($E^{p,q}$\) generan \($L(V, W)$\) debemos demostrar que son independientes, para ser considerados base del conjunto. 
Pero esto queda claro con lo expuesto anteriormente; en efecto, **si** la **transformación**

$$ U = \sum_p \sum_q A_{pq} E^{p,q} $$

es la transformación nula, entonces \($U\alpha_j = 0$\) para cada \($j$\), con lo que

$$ \sum_{p=1}^m A_{pj} \beta_p = 0 $$
y la independencia de los \($\beta_p$\) implica que \($A_{pj} = 0$\) para todo \($p$\) y \($j$\). $\blacksquare$

