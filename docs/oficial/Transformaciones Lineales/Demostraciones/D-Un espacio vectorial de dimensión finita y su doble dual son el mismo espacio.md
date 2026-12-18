**Demostración.** Hemos mostrado que para todo \($\alpha$\) la función \($L_\alpha$\) es lineal. Supóngase que \($\alpha$\) y \($\beta$\) pertenezcan a \($V$\) y \($c$\) a \($F$\), y sea \($\gamma = c\alpha + \beta$\). Entonces para cada \($f$\) en \($V^*$\)

$$
L_\gamma(f) = f(\gamma) \\
= f(c\alpha + \beta) \\
= cf(\alpha) + f(\beta) \\
= cL_\alpha(f) + L_\beta(f)
$$

y así

$$ L_\gamma = cL_\alpha + L_\beta. $$

Esto muestra que la aplicación \($\alpha \rightarrow L_\alpha$\) es una transformación lineal de \($V$\) en \($V^{**}$\). Esta transformación es **inyectiva**; en efecto, de acuerdo con las observaciones anteriores \($L_\alpha = 0$\) si, y solo si, \($\alpha = 0$\). 

Entonces \($\alpha \rightarrow L_\alpha$\) es una transformación lineal inyectiva de \($V$\) en \($V^{**}$\), y como

$$ \dim V^{**} = \dim V^* = \dim V $$

Sabiendo que [[D-Si las dimensiones coinciden, ser monomorfismo, epimorfismo o isomorfismo es equivalente, y garantiza la transformación de bases en bases]], esto afirma que esta transformación es **inversible** y es, por tanto, un isomorfismo de \($V$\) sobre \($V^{**}$\). \($\blacksquare$\)