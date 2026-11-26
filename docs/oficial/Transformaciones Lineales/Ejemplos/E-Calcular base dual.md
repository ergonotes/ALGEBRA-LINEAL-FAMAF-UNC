Buscamos tres funcionales lineales $f_1, f_2, f_3 : \mathbb{R}^3 \to \mathbb{R}$ que formen la base dual $\mathcal{B}^* = \{f_1, f_2, f_3\}$ de $\mathcal{B} = \bigl\{v_1 = (1, 0, -1),\; v_2 = (1, 1, 1),\; v_3 = (2, 2, 0)\bigr\}$ en $\mathbb{R}^3$.

Por definición (y conveniencia), al evaluarlos en los vectores de $\mathcal{B}$ deben cumplir con la propiedad de la delta de Kronecker, $f_i(v_j) = \delta_{ij}$ ($1$ si los índices coinciden y $0$ si son distintos):

- **Para $f_1$:** $f_1(v_1) = 1$, $\;f_1(v_2) = 0$, $\;f_1(v_3) = 0$
    
- **Para $f_2$:** $f_2(v_1) = 0$, $\;f_2(v_2) = 1$, $\;f_2(v_3) = 0$
    
- **Para $f_3$:** $f_3(v_1) = 0$, $\;f_3(v_2) = 0$, $\;f_3(v_3) = 1$

Igualamos componente a componente para plantear el sistema lineal y despejar $\alpha$, $\beta$ y $\gamma$ en función de $x, y, z$:

$$\begin{cases} \alpha + \beta + 2\gamma = x & \text{(1)} \\ \beta + 2\gamma = y & \text{(2)} \\ -\alpha + \beta = z & \text{(3)} \end{cases}$$

Despejando y reemplazando, llegamos a la forma:
$$(x, y, z) = (x - y)\,v_1 + (x - y + z)\,v_2 + \left(-\frac{1}{2}x + y - \frac{1}{2}z\right)v_3$$
que es la descomposición de un vector genérico en la base $\mathcal{B}$ .

Como cada $f_i$ es un funcional lineal, preserva las combinaciones lineales, luego aplicamos cada funcional sobre esta última expresión:

- **Aplicando $f_1$:**
    $$f_1(x, y, z) = \alpha \underbrace{f_1(v_1)}_{1} + \beta \underbrace{f_1(v_2)}_{0} + \gamma \underbrace{f_1(v_3)}_{0} = \alpha = x - y$$
    
- **Aplicando $f_2$:**
    
    $$f_2(x, y, z) = \alpha \underbrace{f_2(v_1)}_{0} + \beta \underbrace{f_2(v_2)}_{1} + \gamma \underbrace{f_2(v_3)}_{0} = \beta = x - y + z$$
    
- **Aplicando $f_3$:**
    
    $$f_3(x, y, z) = \alpha \underbrace{f_3(v_1)}_{0} + \beta \underbrace{f_3(v_2)}_{0} + \gamma \underbrace{f_3(v_3)}_{1} = \gamma = -\frac{1}{2}x + y - \frac{1}{2}z$$

Entonces la base dual de $\mathcal{B}$ es $\mathcal{B}^* = \{f_1, f_2, f_3\}$, dada por las siguientes expresiones algebraicas:

$$\begin{aligned} f_1(x, y, z) &= x - y \\ f_2(x, y, z) &= x - y + z \\ f_3(x, y, z) &= -\frac{1}{2}x + y - \frac{1}{2}z \end{aligned}$$
