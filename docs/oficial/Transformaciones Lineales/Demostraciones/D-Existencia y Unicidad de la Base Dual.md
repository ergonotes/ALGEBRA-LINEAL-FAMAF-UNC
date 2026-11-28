**Teorema.** Sea \($V$\) un espacio vectorial de dimensión finita sobre el cuerpo \($F$\) y sea \($\mathcal{B} = \{\alpha_1, \ldots, \alpha_n\}$\) una base de \($V$\). Entonces existe una única base dual \($\mathcal{B}^* = \{f_1, \ldots, f_n\}$\) de \($V^*$\) tal que \($f_i(\alpha_j) = \delta_{ij}$\). Para cada funcional lineal \($f$\) sobre \($V$\) se tiene

$$ \qquad f = \sum_{i=1}^n f(\alpha_i)f_i $$

y para cada vector \($\alpha$\) de \($V$\) se tiene

$$  \qquad \alpha = \sum_{i=1}^n f_i(\alpha)\alpha_i. $$
****
***Demostración**.* Se ha visto antes ([[6. Espacio Dual]]) que existe una base única que es «**dual**» de $\mathcal{B}$. 
Si \($f$\) es un funcional lineal sobre \($V$\), entonces \($f$\) es una combinación lineal de la forma
$$ f = \sum_{i=1}^n c_i f_i. $$

Entonces

$$
f(\alpha_j) = \sum_{i=1}^n c_i f_i(\alpha_j) \\
= \sum_{i=1}^n c_i \delta_{ij} \\
= c_j.
$$
En forma análoga, si

$$ \alpha = \sum_{i=1}^n x_i \alpha_i $$

es un vector de \($V$\), entonces

$$
f_j(\alpha) = \sum_{i=1}^n x_i f_j(\alpha_i) \\
= \sum_{i=1}^n x_i \delta_{ij} \\
= x_j
$$

de modo que la expresión única para \($\alpha$\), como combinación lineal de los \($\alpha_i$\), es

$$ \alpha = \sum_{i=1}^n f_i(\alpha)\alpha_i. \quad \blacksquare $$