# 2.º Parcial (17/11/2026) — Curso Z2004, temas 1 y 2

Análisis Matemático II — UTN-FRBA.

Enunciados (fotos): [Tema 1](../aula-virtual/Parciales/Segundo-Parcial/fotos/Parcial2-2026-11-17-Z2004-Tema1.jpeg) y [Tema 2](../aula-virtual/Parciales/Segundo-Parcial/fotos/Parcial2-2026-11-17-Z2004-Tema2.jpeg). Resolución manuscrita: [Tema 1, hoja 1](../aula-virtual/Parciales/Segundo-Parcial/fotos/Parcial2-2026-11-17-Z2004-Tema1-Resolucion-1.jpeg), [Tema 1, hoja 2](../aula-virtual/Parciales/Segundo-Parcial/fotos/Parcial2-2026-11-17-Z2004-Tema1-Resolucion-2.jpeg) y [Tema 2](../aula-virtual/Parciales/Segundo-Parcial/fotos/Parcial2-2026-11-17-Z2004-Tema2-Resolucion.jpeg).

- [Tema 1](#tema-1)
- [Tema 2](#tema-2)

> **Criterio de aprobación.** 6: 2 prácticos correctamente resueltos. 6D: 2 prácticos y 1 teórico correctamente resueltos. 8D: 2 prácticos y 1 teórico correctamente resueltos y 1 ítem más correctamente resuelto.

Las soluciones siguen la resolución manuscrita de las fotos, completada y desarrollada paso a paso; donde la hoja tiene algún error de escritura, se aclara. El T1 del Tema 1 (verdadero o falso) no está resuelto en las hojas: la resolución es propia. La foto del Tema 2 no muestra el encabezado; se asume la misma fecha y el mismo curso que el Tema 1.

Cada ejercicio tiene un botón **Solución**. Al abrirlo aparece la respuesta y, arriba de ella, un segundo botón **Solución paso a paso** con el desarrollo completo.

---

## Tema 1

### Parte teórica

#### T1) Verdadero o falso: trabajo alrededor de una singularidad

Indicar verdadero o falso y justificar. El trabajo que realiza el campo $\vec f: D \subseteq \mathbb{R}^2 \to \mathbb{R}^2$ tal que $\vec f(x,y) = \left(\dfrac{8x}{(y-1)^2 + 4x^2},\ \dfrac{2y - 2}{(y-1)^2 + 4x^2}\right)$ a lo largo de la curva parametrizada por $\vec g(t) = (\cos t,\ \mathop{\mathrm{sen}}t + 1)$ con $t$ entre 0 y $2\pi$, es igual a 0.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Dominio y curva.** El denominador $(y-1)^2 + 4x^2$ sólo se anula en $(0,1)$, así que $D = \mathbb{R}^2 - \lbrace(0,1)\rbrace$. La curva es la circunferencia de centro $(0,1)$ y radio 1, recorrida una vez: es cerrada y **rodea a la singularidad**. Por eso no se puede aplicar Green en el disco que encierra.

**Paso 2 — Buscar un potencial.** Los numeradores son las derivadas parciales del denominador:

$$\frac{\partial}{\partial x}\left[(y-1)^2 + 4x^2\right] = 8x, \qquad \frac{\partial}{\partial y}\left[(y-1)^2 + 4x^2\right] = 2y - 2$$

Entonces, con $\varphi(x,y) = \ln\left((y-1)^2 + 4x^2\right)$:

$$\varphi'_ x = \frac{8x}{(y-1)^2 + 4x^2}, \qquad \varphi'_ y = \frac{2y - 2}{(y-1)^2 + 4x^2}$$

**Paso 3 — El potencial vale en todo el dominio.** El argumento del logaritmo es positivo en todo punto distinto de $(0,1)$, así que $\varphi$ es $C^1$ en **todo** $D$ y $\vec f = \nabla\varphi$ en $D$. El campo es conservativo en su dominio, aunque el dominio tenga un agujero (ver el [Tipo 26](teoria.md#tipo-26-campo-singular-que-sí-es-conservativo)).

**Paso 4 — Trabajo sobre la curva cerrada.** La curva no pasa por $(0,1)$, porque está a distancia 1 de ese punto. Como empieza y termina en el mismo punto:

$$\oint_ C\vec f\cdot d\vec s = \varphi\big(\vec g(2\pi)\big) - \varphi\big(\vec g(0)\big) = 0$$

**Comparación.** Si el campo fuera del tipo $\dfrac{(-(y-1),\ x)}{(y-1)^2 + 4x^2}$, la jacobiana también sería simétrica, pero no habría potencial en todo $D$ y el trabajo alrededor de $(0,1)$ no sería 0 (ver el [Tipo 24](teoria.md#tipo-24-campo-con-una-singularidad)).

</details>

**Respuesta:** **Verdadero.** $\vec f = \nabla\ln\left((y-1)^2 + 4x^2\right)$ en todo su dominio, y la curva es cerrada, así que el trabajo vale 0.

</details>

---

#### T2) Coordenadas cilíndricas

- a) Definir coordenadas cilíndricas, indicar una expresión para $\displaystyle\iiint_ H f(x,y,z)\thinspace dV$, al aplicarle dicho cambio de coordenadas.
- b) Dada la integral $\displaystyle\int_ 0^{\pi}\int_ 0^{2\mathop{\mathrm{sen}}\varphi}\int_ 0^{r\mathop{\mathrm{sen}}\varphi}r^2\thinspace dz\thinspace dr\thinspace d\varphi$, grafique la región y plantee la integral en coordenadas cartesianas.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**a)** Las coordenadas cilíndricas de un punto son $(r, \varphi, z)$, con

$$x = r\cos\varphi, \qquad y = r\mathop{\mathrm{sen}}\varphi, \qquad z = z, \qquad r \ge 0,\ \ 0 \le \varphi < 2\pi,\ \ z\in\mathbb{R}$$

$r$ es la distancia del punto al eje $z$ y $\varphi$ es el ángulo de su proyección sobre el plano $xy$, medido desde el semieje $x$ positivo.

*Jacobiano.* Desarrollando el determinante de la matriz jacobiana por la columna de $z$ queda el determinante de las polares:

$$\frac{\partial(x,y,z)}{\partial(r,\varphi,z)} = \cos\varphi\cdot r\cos\varphi - (-r\mathop{\mathrm{sen}}\varphi)\mathop{\mathrm{sen}}\varphi = r$$

*Fórmula de cambio de variables.* Si $H^\ast$ es la región $H$ descrita en $(r,\varphi,z)$:

$$\iiint_ H f(x,y,z)\thinspace dV = \iiint_ {H^\ast} f(r\cos\varphi,\ r\mathop{\mathrm{sen}}\varphi,\ z)\thinspace r\thinspace dr\thinspace d\varphi\thinspace dz$$

**b)**

*Paso 1 — Integrando.* $r^2 = r\cdot r$, y uno de los factores $r$ es el jacobiano. La función que se integra es $f = r = \sqrt{x^2 + y^2}$.

*Paso 2 — Proyección sobre* $xy$. Multiplicando $r \le 2\mathop{\mathrm{sen}}\varphi$ por $r$:

$$r^2 \le 2r\mathop{\mathrm{sen}}\varphi \iff x^2 + y^2 \le 2y \iff x^2 + (y - 1)^2 \le 1$$

Es el disco de centro $(0,1)$ y radio 1. Ese disco está en $y \ge 0$ y toca el origen, así que $\varphi\in[0,\pi]$ lo recorre entero.

*Paso 3 — Piso y techo.* $0 \le z \le r\mathop{\mathrm{sen}}\varphi = y$: el sólido está entre el plano $z = 0$ y el plano $z = y$.

*Gráfico.* Es el cilindro vertical $x^2 + (y-1)^2 \le 1$ cortado abajo por el plano $xy$ y arriba por el plano inclinado $z = y$: una cuña que tiene altura 0 en el origen y altura 2 en el punto $(0,2)$.

*Paso 4 — Cartesianas.* Integrando primero en $z$, después en $y$ y por último en $x$, para cada $x\in[-1,1]$ el disco va de $y = 1 - \sqrt{1 - x^2}$ a $y = 1 + \sqrt{1 - x^2}$:

$$\int_ {-1}^{1}dx\int_ {1-\sqrt{1-x^2}}^{1+\sqrt{1-x^2}}dy\int_ 0^{y}\sqrt{x^2 + y^2}\thinspace dz$$

En el otro orden, para cada $y\in[0,2]$, $x$ va de $-\sqrt{1 - (y-1)^2}$ a $\sqrt{1 - (y-1)^2}$:

$$\int_ 0^{2}dy\int_ {-\sqrt{1-(y-1)^2}}^{\sqrt{1-(y-1)^2}}dx\int_ 0^{y}\sqrt{x^2 + y^2}\thinspace dz$$

En la hoja, el límite superior del primer planteo aparece escrito $1 + \sqrt{1 + x^2}$: es $1 + \sqrt{1 - x^2}$. El segundo planteo está rotulado $dz\thinspace dy\thinspace dx$, pero sus límites corresponden al orden $dz\thinspace dx\thinspace dy$.

*Valor (no se pide).* En cilíndricas:

$$\int_ 0^{\pi}\mathop{\mathrm{sen}}\varphi\int_ 0^{2\mathop{\mathrm{sen}}\varphi}r^3\thinspace dr\thinspace d\varphi = 4\int_ 0^{\pi}\mathop{\mathrm{sen}}^5\varphi\thinspace d\varphi = 4\cdot\frac{16}{15} = \frac{64}{15}$$

</details>

**Respuesta:**

**a)** $x = r\cos\varphi$, $y = r\mathop{\mathrm{sen}}\varphi$, $z = z$, con jacobiano $r$:

$$\iiint_ H f\thinspace dV = \iiint_ {H^\ast} f(r\cos\varphi,\ r\mathop{\mathrm{sen}}\varphi,\ z)\thinspace r\thinspace dr\thinspace d\varphi\thinspace dz$$

**b)** La región es el cilindro $x^2 + (y-1)^2 \le 1$ entre los planos $z = 0$ y $z = y$:

$$\int_ {-1}^{1}dx\int_ {1-\sqrt{1-x^2}}^{1+\sqrt{1-x^2}}dy\int_ 0^{y}\sqrt{x^2 + y^2}\thinspace dz$$

</details>

---

### Parte práctica

#### P1) Masa de un sólido entre una esfera y un paraboloide

Plantear las integrales que permiten calcular la masa del sólido de $\mathbb{R}^3$ definido por $x^2 + y^2 + z^2 \le 2z$; $z \ge x^2 + y^2$, si la densidad en cada punto es proporcional a la distancia del punto al eje $z$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Superficies.** Completando cuadrados, $x^2 + y^2 + z^2 \le 2z \iff x^2 + y^2 + (z - 1)^2 \le 1$: la bola de centro $(0,0,1)$ y radio 1. La otra condición pide estar por encima del paraboloide $z = x^2 + y^2$.

**Paso 2 — Intersección.** Reemplazando $x^2 + y^2 = z$ en la esfera:

$$z + z^2 = 2z \iff z^2 - z = 0 \iff z = 0 \ \text{ o }\ z = 1$$

En $z = 1$ se cortan sobre la circunferencia $x^2 + y^2 = 1$. La proyección del sólido sobre el plano $xy$ es el disco $r \le 1$.

**Paso 3 — Piso y techo en cilíndricas.** Para cada $r\in[0,1]$:

- el techo es la semiesfera superior, $z = 1 + \sqrt{1 - r^2}$;
- el piso es el paraboloide, $z = r^2$, que queda por encima de la semiesfera inferior: con $s = \sqrt{1 - r^2}\in[0,1]$, es $r^2 = 1 - s^2 \ge 1 - s$.

El sólido tiene forma de copa: el paraboloide abajo y el casquete de la esfera arriba.

**Paso 4 — Densidad.** La distancia al eje $z$ es $r$, así que $\delta = kr$. Con el jacobiano, el integrando es $kr\cdot r = kr^2$:

$$M = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{1}\negthinspace\negthinspace\int_ {r^2}^{1+\sqrt{1-r^2}}kr^2\thinspace dz\thinspace dr\thinspace d\varphi$$

**Valor (no se pide).** Integrando en $z$:

$$M = 2\pi k\int_ 0^1 r^2\left(1 - r^2 + \sqrt{1 - r^2}\right)dr = 2\pi k\left(\frac13 - \frac15 + \frac{\pi}{16}\right) = \frac{4\pi k}{15} + \frac{\pi^2k}{8}$$

donde $\int_ 0^1 r^2\sqrt{1 - r^2}\thinspace dr = \frac{\pi}{16}$ sale con $r = \mathop{\mathrm{sen}}t$.

</details>

**Respuesta:**

$$M = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{1}\negthinspace\negthinspace\int_ {r^2}^{1+\sqrt{1-r^2}}kr^2\thinspace dz\thinspace dr\thinspace d\varphi = \frac{4\pi k}{15} + \frac{\pi^2k}{8}$$

</details>

---

#### P2) Área de un paraboloide de eje x

Dada la superficie $S: x = y^2 + z^2$ con $z \ge 0$; $x \le 4$, calcular el área de $S$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Superficie.** Es un paraboloide de eje $x$, abierto hacia $x > 0$, cortado por el plano $x = 4$ y reducido a la mitad $z \ge 0$. Su proyección sobre el plano $yz$ es el semidisco $y^2 + z^2 \le 4$, $z \ge 0$.

**Paso 2 — Parametrización.** Con $y = u$, $z = v$:

$$\vec T(u,v) = (u^2 + v^2,\ u,\ v), \qquad u^2 + v^2 \le 4,\ \ v \ge 0$$

**Paso 3 — Normal.** $\vec T'_ u = (2u,\ 1,\ 0)$ y $\vec T'_ v = (2v,\ 0,\ 1)$:

$$\vec T'_ u\times\vec T'_ v = (1\cdot1 - 0\cdot0,\ \ 0\cdot2v - 2u\cdot1,\ \ 2u\cdot0 - 1\cdot2v) = (1,\ -2u,\ -2v)$$

$$\lVert\vec T'_ u\times\vec T'_ v\rVert = \sqrt{1 + 4u^2 + 4v^2}$$

**Paso 4 — Polares en** $(u,v)$. $u = r\cos\varphi$, $v = r\mathop{\mathrm{sen}}\varphi$, con $r\in[0,2]$ y, por $v \ge 0$, $\varphi\in[0,\pi]$:

$$A = \int_ 0^{\pi}\negthinspace\negthinspace\int_ 0^{2}r\sqrt{1 + 4r^2}\thinspace dr\thinspace d\varphi = \pi\left[\frac{(1 + 4r^2)^{3/2}}{12}\right]_ 0^2 = \frac{\pi}{12}\left(17\sqrt{17} - 1\right)$$

</details>

**Respuesta:**

$$A = \int_ 0^{\pi}\negthinspace\negthinspace\int_ 0^{2}r\sqrt{1 + 4r^2}\thinspace dr\thinspace d\varphi = \frac{\pi}{12}\left(17\sqrt{17} - 1\right)$$

</details>

---

#### P3) Circulación sobre la intersección de una esfera y un cono

Calcular la circulación del campo $\vec f: D \subseteq \mathbb{R}^3 \to \mathbb{R}^3$ a lo largo de la curva intersección de las superficies $x^2 + y^2 + z^2 = 8$; $\sqrt{x^2 + y^2} = z$ si $\vec f(x,y,z) = \left(y^2 - x\mathop{\mathrm{sen}}(x^3);\ yx + \ln(y^2 + 1);\ \cos^{10}(z)\right)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Curva.** Reemplazando $x^2 + y^2 = z^2$ en la esfera: $2z^2 = 8$, y como $z = \sqrt{x^2 + y^2} \ge 0$, queda $z = 2$. La curva es la circunferencia $x^2 + y^2 = 4$ en el plano $z = 2$.

**Paso 2 — Rotor.** Los términos $-x\mathop{\mathrm{sen}}(x^3)$, $\ln(y^2 + 1)$ y $\cos^{10}(z)$ dependen sólo de la variable de su propia componente, así que no aportan:

$$\nabla\times\vec f = \big(R'_ y - Q'_ z,\ \ P'_ z - R'_ x,\ \ Q'_ x - P'_ y\big) = (0,\ 0,\ y - 2y) = (0,\ 0,\ -y)$$

**Paso 3 — Stokes.** El campo es $C^1$ en $\mathbb{R}^3$. Se toma como superficie el disco $z = 2$, $x^2 + y^2 \le 4$, parametrizado por $\vec T(u,v) = (u,\ v,\ 2)$, con normal $(0,0,1)$ (curva antihoraria vista desde arriba):

$$\oint_ C\vec f\cdot d\vec s = \iint_ D(-v)\thinspace du\thinspace dv = \int_ 0^{2}\negthinspace\negthinspace\int_ 0^{2\pi}-r\mathop{\mathrm{sen}}\varphi\cdot r\thinspace d\varphi\thinspace dr = \int_ 0^2 r^2\left[\cos\varphi\right]_ 0^{2\pi}dr = 0$$

También se ve por simetría: el disco es simétrico respecto del eje $x$ y $-y$ es impar en $y$. Como da 0, el resultado no depende de la orientación.

</details>

**Respuesta:**

$$\oint_ C\vec f\cdot d\vec s = \iint_ {x^2+y^2\le4}(-y)\thinspace dA = \int_ 0^{2}\negthinspace\negthinspace\int_ 0^{2\pi}-r\mathop{\mathrm{sen}}\varphi\cdot r\thinspace d\varphi\thinspace dr = 0$$

en cualquier sentido de recorrido.

</details>

---

#### P4) Función para que el campo sea conservativo

Dados la función $\varphi \in C^2$ y el campo vectorial $\vec f$ tal que $\vec f(0,1,0) = (2,\ 2,\ 0)$ con $\vec f: D \subseteq \mathbb{R}^3 \to \mathbb{R}^3$ tal que $\vec f(x,y,z) = \left(3x^2z + 4\varphi(x)\thinspace y;\ z^3 + 2x - \varphi'(x);\ x^3 + 3z^2y\right)$. Determinar la función $\varphi$ para que el campo resulte conservativo.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Condición.** El dominio es $\mathbb{R}^3$, simplemente conexo, y el campo es $C^1$. Entonces es conservativo si y sólo si la jacobiana es simétrica:

- $P'_ y = 4\varphi(x)$ y $Q'_ x = 2 - \varphi''(x)$: hay que pedir $4\varphi = 2 - \varphi''$.
- $P'_ z = 3x^2 = R'_ x$ ✓.
- $Q'_ z = 3z^2 = R'_ y$ ✓.

**Paso 2 — EDO.**

$$\varphi'' + 4\varphi = 2$$

- *Homogénea:* $r^2 + 4 = 0 \Rightarrow r = \pm2i$, así que $\varphi_ H = k_ 1\cos(2x) + k_ 2\mathop{\mathrm{sen}}(2x)$.
- *Particular:* el segundo miembro es constante y $0$ no es raíz, así que $\varphi_ P = A$, con $4A = 2$: $A = \frac12$.

$$\varphi(x) = k_ 1\cos(2x) + k_ 2\mathop{\mathrm{sen}}(2x) + \frac12$$

**Paso 3 — Condiciones.** Evaluando el campo en $(0,1,0)$:

$$\vec f(0,1,0) = \big(4\varphi(0),\ -\varphi'(0),\ 0\big) = (2,\ 2,\ 0) \ \Rightarrow\ \varphi(0) = \frac12,\quad \varphi'(0) = -2$$

- $\varphi(0) = k_ 1 + \frac12 = \frac12 \Rightarrow k_ 1 = 0$.
- $\varphi'(x) = 2k_ 2\cos(2x)$, así que $\varphi'(0) = 2k_ 2 = -2 \Rightarrow k_ 2 = -1$.

$$\varphi(x) = -\mathop{\mathrm{sen}}(2x) + \frac12$$

**Verificación con el potencial.** Con esta $\varphi$, el campo es $\left(3x^2z + 2y - 4y\mathop{\mathrm{sen}}(2x),\ z^3 + 2x + 2\cos(2x),\ x^3 + 3z^2y\right)$, que es el gradiente de

$$U(x,y,z) = x^3z + yz^3 + 2xy + 2y\cos(2x)$$

</details>

**Respuesta:** $\varphi(x) = -\mathop{\mathrm{sen}}(2x) + \dfrac12$.

</details>

---

## Tema 2

### Parte teórica

#### T1) Coordenadas cilíndricas

- a) Definir coordenadas cilíndricas, indicar una expresión para $\displaystyle\iiint_ H f(x,y,z)\thinspace dV$, al aplicarle dicho cambio de coordenadas.
- b) Dada la integral $\displaystyle\int_ 0^{\pi}\int_ 0^{2\mathop{\mathrm{sen}}\varphi}\int_ 0^{r\mathop{\mathrm{sen}}\varphi}r^2\thinspace dz\thinspace dr\thinspace d\varphi$, grafique la región y plantee la integral en coordenadas cartesianas.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

Es el mismo ejercicio que el [T2 del Tema 1](#t2-coordenadas-cilíndricas); el desarrollo completo está ahí. En resumen:

**a)** $x = r\cos\varphi$, $y = r\mathop{\mathrm{sen}}\varphi$, $z = z$, con $r \ge 0$, $0 \le \varphi < 2\pi$, y jacobiano $r$.

**b)** El integrando $r^2$ es $f\cdot r$ con $f = \sqrt{x^2 + y^2}$. La condición $r \le 2\mathop{\mathrm{sen}}\varphi$ es el disco $x^2 + (y-1)^2 \le 1$, y $0 \le z \le r\mathop{\mathrm{sen}}\varphi$ es $0 \le z \le y$.

</details>

**Respuesta:**

**a)** Con jacobiano $r$:

$$\iiint_ H f\thinspace dV = \iiint_ {H^\ast} f(r\cos\varphi,\ r\mathop{\mathrm{sen}}\varphi,\ z)\thinspace r\thinspace dr\thinspace d\varphi\thinspace dz$$

**b)** La región es el cilindro $x^2 + (y-1)^2 \le 1$ entre los planos $z = 0$ y $z = y$:

$$\int_ {-1}^{1}dx\int_ {1-\sqrt{1-x^2}}^{1+\sqrt{1-x^2}}dy\int_ 0^{y}\sqrt{x^2 + y^2}\thinspace dz$$

</details>

---

#### T2) Verdadero o falso: trabajo alrededor de una singularidad

Indicar verdadero o falso y justificar. El trabajo que realiza el campo $\vec f: D \subseteq \mathbb{R}^2 \to \mathbb{R}^2$ tal que $\vec f(x,y) = \left(\dfrac{8x}{(y-1)^2 + 4x^2},\ \dfrac{2y - 2}{(y-1)^2 + 4x^2}\right)$ a lo largo de la curva parametrizada por $\vec g(t) = (\cos t,\ \mathop{\mathrm{sen}}t + 1)$ con $t$ entre 0 y $2\pi$, es igual a 0.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

Es el mismo ejercicio que el [T1 del Tema 1](#t1-verdadero-o-falso-trabajo-alrededor-de-una-singularidad); el desarrollo completo está ahí. En resumen: los numeradores son las derivadas del denominador, así que $\vec f = \nabla\varphi$ con $\varphi = \ln\left((y-1)^2 + 4x^2\right)$, que es $C^1$ en todo el dominio $\mathbb{R}^2 - \lbrace(0,1)\rbrace$. La curva es la circunferencia cerrada de centro $(0,1)$ y radio 1, que no pasa por la singularidad, así que el trabajo es $\varphi(\text{fin}) - \varphi(\text{inicio}) = 0$.

</details>

**Respuesta:** **Verdadero.** $\vec f$ es un gradiente en todo su dominio y la curva es cerrada.

</details>

---

### Parte práctica

#### P1) Masa de un sólido entre una esfera y un paraboloide

Plantear las integrales que permiten calcular la masa del sólido de $\mathbb{R}^3$ definido por $x^2 + y^2 + z^2 \le 4z$; $z \ge x^2 + y^2$, si la densidad en cada punto es proporcional a la distancia del punto al eje $z$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Superficies.** $x^2 + y^2 + z^2 \le 4z \iff x^2 + y^2 + (z - 2)^2 \le 4$: la bola de centro $(0,0,2)$ y radio 2. El sólido está, además, por encima del paraboloide $z = x^2 + y^2$.

**Paso 2 — Intersección.** Reemplazando $x^2 + y^2 = z$ en la esfera:

$$z + z^2 = 4z \iff z^2 - 3z = 0 \iff z = 0 \ \text{ o }\ z = 3$$

En $z = 3$ se cortan sobre la circunferencia $x^2 + y^2 = 3$. La proyección sobre el plano $xy$ es el disco $r \le \sqrt3$.

**Paso 3 — Piso y techo en cilíndricas.** Para cada $r\in[0,\sqrt3]$:

- el techo es la semiesfera superior, $z = 2 + \sqrt{4 - r^2}$;
- el piso es el paraboloide, $z = r^2$, que queda por encima de la semiesfera inferior: con $s = \sqrt{4 - r^2}\in[1,2]$, es $r^2 = 4 - s^2 \ge 2 - s$, porque $s^2 - s - 2 = (s - 2)(s + 1) \le 0$.

**Paso 4 — Densidad.** $\delta = kr$; con el jacobiano, el integrando es $kr^2$:

$$M = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{\sqrt3}\negthinspace\negthinspace\int_ {r^2}^{2+\sqrt{4-r^2}}kr^2\thinspace dz\thinspace dr\thinspace d\varphi$$

**Valor (no se pide).** Integrando en $z$:

$$M = 2\pi k\int_ 0^{\sqrt3}r^2\left(2 - r^2 + \sqrt{4 - r^2}\right)dr = 2\pi k\left(\frac{\sqrt3}{5} + \frac{2\pi}{3} + \frac{\sqrt3}{4}\right) = \frac{9\sqrt3\thinspace\pi k}{10} + \frac{4\pi^2k}{3}$$

donde $\int_ 0^{\sqrt3}r^2\sqrt{4 - r^2}\thinspace dr = \frac{2\pi}{3} + \frac{\sqrt3}{4}$ sale con $r = 2\mathop{\mathrm{sen}}t$, $t\in[0,\pi/3]$.

</details>

**Respuesta:**

$$M = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{\sqrt3}\negthinspace\negthinspace\int_ {r^2}^{2+\sqrt{4-r^2}}kr^2\thinspace dz\thinspace dr\thinspace d\varphi = \frac{9\sqrt3\thinspace\pi k}{10} + \frac{4\pi^2k}{3}$$

</details>

---

#### P2) Área de un paraboloide de eje y

Dada la superficie $S: y = x^2 + z^2$ con $z \ge 0$; $y \le 9$, calcular el área de $S$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Superficie.** Es un paraboloide de eje $y$, abierto hacia $y > 0$, cortado por el plano $y = 9$ y reducido a la mitad $z \ge 0$. Su proyección sobre el plano $xz$ es el semidisco $x^2 + z^2 \le 9$, $z \ge 0$.

**Paso 2 — Parametrización.** Con $x = u$, $z = v$:

$$\vec T(u,v) = (u,\ u^2 + v^2,\ v), \qquad u^2 + v^2 \le 9,\ \ v \ge 0$$

**Paso 3 — Normal.** $\vec T'_ u = (1,\ 2u,\ 0)$ y $\vec T'_ v = (0,\ 2v,\ 1)$:

$$\vec T'_ u\times\vec T'_ v = (2u\cdot1 - 0\cdot2v,\ \ 0\cdot0 - 1\cdot1,\ \ 1\cdot2v - 2u\cdot0) = (2u,\ -1,\ 2v)$$

$$\lVert\vec T'_ u\times\vec T'_ v\rVert = \sqrt{4u^2 + 1 + 4v^2}$$

**Paso 4 — Polares en** $(u,v)$. $r\in[0,3]$ y $\varphi\in[0,\pi]$:

$$A = \int_ 0^{\pi}\negthinspace\negthinspace\int_ 0^{3}r\sqrt{4r^2 + 1}\thinspace dr\thinspace d\varphi = \pi\left[\frac{(4r^2 + 1)^{3/2}}{12}\right]_ 0^3 = \frac{\pi}{12}\left(37\sqrt{37} - 1\right)$$

</details>

**Respuesta:**

$$A = \int_ 0^{\pi}\negthinspace\negthinspace\int_ 0^{3}r\sqrt{4r^2 + 1}\thinspace dr\thinspace d\varphi = \frac{\pi}{12}\left(37\sqrt{37} - 1\right)$$

</details>

---

#### P3) Circulación sobre la intersección de una esfera y un cono

Calcular la circulación del campo $\vec f: D \subseteq \mathbb{R}^3 \to \mathbb{R}^3$ a lo largo de la curva intersección de las superficies $x^2 + y^2 + z^2 = 2$; $\sqrt{x^2 + y^2} = z$ si $\vec f(x,y,z) = \left(y^2 - \ln(x^2 + 1);\ yx + y\mathop{\mathrm{sen}}(y^3);\ \cos^{30}(2z)\right)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Curva.** Reemplazando $x^2 + y^2 = z^2$ en la esfera: $2z^2 = 2$, y como $z \ge 0$, $z = 1$. La curva es la circunferencia $x^2 + y^2 = 1$ en el plano $z = 1$.

**Paso 2 — Rotor.** Los términos $-\ln(x^2 + 1)$, $y\mathop{\mathrm{sen}}(y^3)$ y $\cos^{30}(2z)$ dependen sólo de la variable de su propia componente y no aportan. Queda el rotor de $(y^2,\ xy,\ 0)$:

$$\nabla\times\vec f = (0,\ 0,\ y - 2y) = (0,\ 0,\ -y)$$

**Paso 3 — Stokes.** Con el disco $z = 1$, $x^2 + y^2 \le 1$, y normal $(0,0,1)$:

$$\oint_ C\vec f\cdot d\vec s = \iint_ D(-y)\thinspace dA = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{1}-r\mathop{\mathrm{sen}}\varphi\cdot r\thinspace dr\thinspace d\varphi = -\frac13\int_ 0^{2\pi}\mathop{\mathrm{sen}}\varphi\thinspace d\varphi = 0$$

Como da 0, no depende de la orientación.

</details>

**Respuesta:**

$$\oint_ C\vec f\cdot d\vec s = \iint_ {x^2+y^2\le1}(-y)\thinspace dA = \int_ 0^{2\pi}\negthinspace\negthinspace\int_ 0^{1}-r\mathop{\mathrm{sen}}\varphi\cdot r\thinspace dr\thinspace d\varphi = 0$$

en cualquier sentido de recorrido.

</details>

---

#### P4) Función para que el campo sea conservativo

Dados la función $\varphi \in C^2$ y el campo vectorial $\vec f$ tal que $\vec f(0,1,0) = (2,\ 2,\ 1)$ con $\vec f: D \subseteq \mathbb{R}^3 \to \mathbb{R}^3$ tal que $\vec f(x,y,z) = \left(z^3 + 4\varphi(x)\thinspace y;\ 3zy^2 + 2x - \varphi'(x);\ y^3 + 3z^2x\right)$. Determinar la función $\varphi$ para que el campo resulte conservativo.

> En la foto, el dato impreso $\vec f(0,1,0) = (2, 2, 0)$ está tachado y corregido a mano por $(2, 2, 1)$. La corrección es necesaria: la tercera componente vale $R(0,1,0) = 1^3 + 0 = 1$, cualquiera sea $\varphi$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1 — Condición.** Dominio $\mathbb{R}^3$, simplemente conexo, y campo $C^1$: es conservativo si y sólo si la jacobiana es simétrica.

- $P'_ y = 4\varphi(x)$ y $Q'_ x = 2 - \varphi''(x)$: hay que pedir $4\varphi = 2 - \varphi''$.
- $P'_ z = 3z^2 = R'_ x$ ✓.
- $Q'_ z = 3y^2 = R'_ y$ ✓.

**Paso 2 — EDO.** Es la misma que en el Tema 1:

$$\varphi'' + 4\varphi = 2 \ \Rightarrow\ \varphi(x) = k_ 1\cos(2x) + k_ 2\mathop{\mathrm{sen}}(2x) + \frac12$$

**Paso 3 — Condiciones.**

$$\vec f(0,1,0) = \big(4\varphi(0),\ -\varphi'(0),\ 1\big) = (2,\ 2,\ 1) \ \Rightarrow\ \varphi(0) = \frac12,\quad \varphi'(0) = -2$$

- $\varphi(0) = k_ 1 + \frac12 = \frac12 \Rightarrow k_ 1 = 0$.
- $\varphi'(0) = 2k_ 2 = -2 \Rightarrow k_ 2 = -1$.

$$\varphi(x) = -\mathop{\mathrm{sen}}(2x) + \frac12$$

**Verificación con el potencial.** Con esta $\varphi$, el campo es $\left(z^3 + 2y - 4y\mathop{\mathrm{sen}}(2x),\ 3zy^2 + 2x + 2\cos(2x),\ y^3 + 3z^2x\right)$, que es el gradiente de

$$U(x,y,z) = xz^3 + y^3z + 2xy + 2y\cos(2x)$$

</details>

**Respuesta:** $\varphi(x) = -\mathop{\mathrm{sen}}(2x) + \dfrac12$.

</details>

---

[← Volver al menú del 2.º parcial](README.md)
