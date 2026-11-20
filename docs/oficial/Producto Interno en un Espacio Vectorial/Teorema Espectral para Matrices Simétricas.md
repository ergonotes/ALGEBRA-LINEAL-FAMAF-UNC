(falta resumir esto)
### **Corolario: Teorema Espectral para Matrices Simétricas**

**Enunciado.** Sea $A \in \mathbb{R}^{n \times n}$ una matriz cuadrada con coeficientes reales. Si $A$ es una **matriz simétrica** ($A = A^t$), entonces existe una **matriz ortogonal** $P$ (es decir, que cumple $P^{-1} = P^t$) tal que el producto:

$$P^t \cdot A \cdot P$$

da como resultado una **matriz diagonal**.

_(Nota de estudio: A este proceso se lo llama **diagonalización ortogonal**. La matriz $P$ estará formada en sus columnas por los autovectores ortonormales, y la matriz diagonal resultante tendrá en su diagonal principal a los autovalores de $A$)._

### **Demostración**

Este corolario se demuestra simplemente encadenando los tres últimos teoremas que vimos.

**Paso 1: Del mundo de las matrices al mundo de las transformaciones**

Consideremos el espacio vectorial $\mathbb{R}^n$ provisto de su producto interno canónico (el producto escalar de toda la vida).

Definimos la transformación lineal $T: \mathbb{R}^n \to \mathbb{R}^n$ dada por la multiplicación por la matriz $A$, es decir, $T(x) = A \cdot x$.

En la base canónica (que llamaremos $E$), la matriz asociada a esta transformación es exactamente $A$:

$$[T]_E = A$$

**Paso 2: Aplicar la equivalencia de autoadjuntos**

Como la base canónica $E$ es una Base Ortonormal (BON), y por hipótesis nuestra matriz $A$ es simétrica ($A = A^t$), podemos invocar la **Proposición de Equivalencia**. Esta proposición nos asegura que si la matriz en una BON es simétrica, entonces el operador $T$ es **autoadjunto** ($T = T^*$).

**Paso 3: Invocar el Teorema Espectral**

Como acabamos de confirmar que $T$ es autoadjunto, el **Teorema Espectral** entra en acción y nos garantiza que existe una nueva base ortonormal $\beta$ formada íntegramente por autovectores de $T$.

En esta nueva base $\beta$, la matriz asociada al operador será una matriz diagonal $D$:

$$[T]_\beta = D$$

**Paso 4: El Cambio de Base**

Por la teoría básica de cambio de base, sabemos que podemos relacionar la matriz en la base $E$ (nuestra matriz $A$) con la matriz en la base $\beta$ (nuestra matriz diagonal $D$) mediante una matriz de cambio de base $P$, usando la fórmula:

$$D = P^{-1} \cdot A \cdot P$$

_(Donde las columnas de $P$ son exactamente los vectores de la base $\beta$ escritos en coordenadas de la base canónica)._

**Paso 5: La estocada final**

Aquí es donde entra el **Corolario de Matrices de Cambio de Base**.

La matriz $P$ representa el cambio de base entre la base $\beta$ y la base canónica $E$. Como **ambas bases son ortonormales** (la base canónica siempre lo es, y $\beta$ lo es gracias al Teorema Espectral), la matriz $P$ resulta ser una **matriz ortogonal**.

Esto significa que calcular su inversa es tan simple como trasponerla:

$$P^{-1} = P^t$$

Sustituyendo esto en la ecuación de cambio de base del Paso 4, obtenemos el resultado final deseado:

$$D = P^t \cdot A \cdot P$$

Como $D$ es diagonal, hemos demostrado que $P^t \cdot A \cdot P$ es una matriz diagonal. $\blacksquare$

