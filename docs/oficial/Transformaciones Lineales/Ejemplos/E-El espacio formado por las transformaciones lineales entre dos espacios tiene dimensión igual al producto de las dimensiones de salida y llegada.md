Consideremos $V = \mathbb{R}^2$ ($n = 2$) y $W = \mathbb{R}^3$ ($m = 3$) con sus bases canónicas:

- $\mathcal{B} = \{\alpha_1, \alpha_2\} = \{(1, 0), (0, 1)\}$
    
- $\mathcal{B}' = \{\beta_1, \beta_2, \beta_3\} = \{(1, 0, 0), (0, 1, 0), (0, 0, 1)\}$
    

Tomemos como ejemplo la transformación lineal $T: \mathbb{R}^2 \to \mathbb{R}^3$ definida por:

$$T(x, y) = (2x - y,\; 3x + 4y,\; -5y)$$

### 1. Obtener los coeficientes $A_{pj}$ evaluando $T$ en la base $\mathcal{B}$

Evaluamos $T$ en cada vector de $\mathcal{B}$ y expresamos el resultado como combinación lineal de $\mathcal{B}'$:

- **Para $\alpha_1 = (1, 0)$:**
    
    $$T(1, 0) = (2, 3, 0) = \mathbf{2}\beta_1 + \mathbf{3}\beta_2 + \mathbf{0}\beta_3 \implies A_{11} = 2,\; A_{21} = 3,\; A_{31} = 0$$
    
- **Para $\alpha_2 = (0, 1)$:**
    
    $$T(0, 1) = (-1, 4, -5) = \mathbf{-1}\beta_1 + \mathbf{4}\beta_2 \mathbf{- 5}\beta_3 \implies A_{12} = -1,\; A_{22} = 4,\; A_{32} = -5$$
    

Estos seis números son exactamente las entradas de la matriz asociada a $T$:

$$A = \begin{pmatrix} 2 & -1 \\ 3 & 4 \\ 0 & -5 \end{pmatrix}$$

### 2. Construir los $m \cdot n = 3 \cdot 2 = 6$ operadores básicos $E^{p,q}$

Siguiendo la definición $E^{p,q}(\alpha_i) = \delta_{iq}\beta_p$, cada operador extrae la coordenada $q$ del vector $(x, y)$ y la coloca únicamente en la posición $p$ de la salida:
- **Bloque $q = 1$ (leen solo la primera coordenada $x$ e ignoran $y$):**
    
    - $E^{1,1}(x, y) = (x, 0, 0) \;\longleftrightarrow\; \begin{pmatrix} 1 & 0 \\ 0 & 0 \\ 0 & 0 \end{pmatrix}$
        
    - $E^{2,1}(x, y) = (0, x, 0) \;\longleftrightarrow\; \begin{pmatrix} 0 & 0 \\ 1 & 0 \\ 0 & 0 \end{pmatrix}$
        
    - $E^{3,1}(x, y) = (0, 0, x) \;\longleftrightarrow\; \begin{pmatrix} 0 & 0 \\ 0 & 0 \\ 1 & 0 \end{pmatrix}$
        
- **Bloque $q = 2$ (leen solo la segunda coordenada $y$ e ignoran $x$):**
    
    - $E^{1,2}(x, y) = (y, 0, 0) \;\longleftrightarrow\; \begin{pmatrix} 0 & 1 \\ 0 & 0 \\ 0 & 0 \end{pmatrix}$
        
    - $E^{2,2}(x, y) = (0, y, 0) \;\longleftrightarrow\; \begin{pmatrix} 0 & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix}$
        
    - $E^{3,2}(x, y) = (0, 0, y) \;\longleftrightarrow\; \begin{pmatrix} 0 & 0 \\ 0 & 0 \\ 0 & 1 \end{pmatrix}$
        

### 3. Reconstruir $T$ como combinación lineal

Sustituimos los escalares $A_{pq}$ del paso 1 en la fórmula $T = \sum_{p=1}^3 \sum_{q=1}^2 A_{pq} E^{p,q}$: