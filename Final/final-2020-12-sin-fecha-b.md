# Final virtual de diciembre 2020, sin fecha (B)

Análisis Matemático II — UTN-FRBA.

[Enunciado: fotos de la revisión del cuestionario del campus (PDF)](fotos/final-2020-12-sin-fecha-b-enunciado.pdf)

Fue un final virtual de opción múltiple, con 1 punto por pregunta. Las fotos no muestran la fecha exacta: es una de las mesas de diciembre de 2020, distinta de la del [22/12/2020](final-2020-12-22.md) y de la [A](final-2020-12-sin-fecha-a.md). La revisión empieza en la pregunta 3, porque las preguntas 1 y 2 eran legajo y DNI. Las respuestas de abajo coinciden con la clave del campus.

Cada pregunta tiene un botón **Solución**. Al abrirlo aparece la respuesta y, arriba de ella, un segundo botón **Solución paso a paso**, pensado para entenderse sin haber leído la teoría.

---

### Pregunta 3) Masa de una esfera con densidad variable

Un cuerpo esférico de radio $R = 2$ tiene, en cada punto, una densidad directamente proporcional al doble de la distancia desde el punto al origen de coordenadas. Entonces, siendo $k\gt0$ la constante de proporcionalidad que se utiliza en la expresión de la densidad, la masa del cuerpo resulta igual a:

a) $24k\pi$. b) $32k\pi$. c) $16k\pi$. d) $\frac{64}3k\pi$. e) Ninguna de las otras es correcta.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: la densidad.** Se entiende que la esfera está centrada en el origen. La distancia de $(x,y,z)$ al origen es $\sqrt{x^2 + y^2 + z^2}$, así que la densidad es $\delta = k\cdot 2\sqrt{x^2 + y^2 + z^2}$.

**Paso 2: la masa.** La masa es la integral de la densidad en el volumen: $M = \iiint_ V\delta\thinspace dV$.

**Paso 3: coordenadas esféricas.** Conviene usar la distancia al origen $\rho$ como variable, junto con el ángulo $\varphi$ desde el eje $z^+$ y el ángulo $\theta$ alrededor del eje $z$. El elemento de volumen es $\rho^2\mathop{\mathrm{sen}}\varphi\thinspace d\rho\thinspace d\varphi\thinspace d\theta$, y la esfera completa es $0\le\rho\le2$, $0\le\varphi\le\pi$, $0\le\theta\le2\pi$. La densidad queda $2k\rho$:

$$M = \int_ 0^{2\pi}\int_ 0^\pi\int_ 0^2 2k\rho\cdot\rho^2\mathop{\mathrm{sen}}\varphi\thinspace d\rho\thinspace d\varphi\thinspace d\theta = 2k\cdot 2\pi\cdot 2\cdot\frac{2^4}4 = 32k\pi$$

Las tres integrales se separan porque los límites son constantes: la de $\theta$ da $2\pi$, la de $\mathop{\mathrm{sen}}\varphi$ da $2$, y la de $\rho^3$ da $\frac{2^4}4 = 4$.

</details>

**Respuesta:** b) $32k\pi$.

</details>

---

### Pregunta 4) Flujo saliente por el teorema de la divergencia

Dado $\vec f(x,y,z) = \left(2xz + y^2,\ 2y - \mathop{\mathrm{sen}}(xz),\ xy^2 - z^2\right)$ y el cuerpo $D$ limitado por las superficies de ecuaciones $x^2 + y^2 = 4y$, $z = y + 3$ y $z = 0$, el flujo de $\vec f$ a través de la superficie frontera de $D$, orientada en forma saliente del cuerpo, resulta igual a:

a) $50\pi$. b) $20\pi$. c) $40\pi$. d) Ninguna de las otras es correcta. e) $30\pi$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: elegir el método.** La frontera de $D$ es una superficie cerrada y la orientación es saliente. Eso es justo lo que pide el teorema de la divergencia (Gauss): el flujo saliente es igual a la integral de la divergencia en el sólido. La divergencia de $(P,Q,R)$ es $P_ x + Q_ y + R_ z$:

$$\mathop{\mathrm{div}}\vec f = 2z + 2 + (-2z) = 2$$

Así que el flujo es $2$ por el volumen de $D$.

**Paso 2: entender el cuerpo.** Completando cuadrados, $x^2 + y^2 = 4y$ es $x^2 + (y - 2)^2 = 4$: un cilindro vertical cuya sección es la circunferencia de centro $(0,2)$ y radio $2$. El cuerpo está dentro de ese cilindro, con piso $z = 0$ y techo $z = y + 3$. En el círculo $y$ va de $0$ a $4$, así que el techo siempre está arriba del piso.

![Proyección del cuerpo sobre el plano xy: círculo de centro (0,2) y radio 2](figuras/final-2020-12-sin-fecha-b-P4-proyeccion.svg)

**Paso 3: el volumen.** Es la integral de la altura $y + 3$ sobre el círculo $C$ de la figura:

$$V = \iint_ C(y + 3)\thinspace dx\thinspace dy = \iint_ C y\thinspace dx\thinspace dy + 3\cdot\text{área}(C)$$

La integral de $y$ sobre un círculo es el área por la coordenada $y$ del centro (el círculo es simétrico respecto de su centro), así que vale $4\pi\cdot 2 = 8\pi$. Entonces $V = 8\pi + 12\pi = 20\pi$.

Con polares centradas en $(0,2)$ se llega a lo mismo: $x = r\cos\theta$, $y = 2 + r\mathop{\mathrm{sen}}\theta$, jacobiano $r$:

$$V = \int_ 0^{2\pi}\int_ 0^2(5 + r\mathop{\mathrm{sen}}\theta)\thinspace r\thinspace dr\thinspace d\theta = 20\pi$$

**Paso 4: el flujo.** $2\cdot 20\pi = 40\pi$.

</details>

**Respuesta:** c) $40\pi$.

</details>

---

### Pregunta 5) Circulación sobre una trayectoria ortogonal

Sea la familia de curvas de ecuación $x - 1 = Ky^2$ con $K\in\mathbb R$, y $C$ la curva de la familia ortogonal que pasa por el punto $(1,2)$. Si $\vec f(x,y) = \left(3ye^{xy} + x^2,\ 3xe^{xy} - 5x\right)$, la circulación en sentido positivo de $\vec f$ a lo largo de $C$ resulta igual a:

a) $-10\pi\sqrt2$. b) $5\pi\sqrt2$. c) $-5\pi\sqrt2$. d) Ninguna de las otras es correcta. e) $10\pi\sqrt2$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: ecuación diferencial de la familia.** Para encontrar las curvas que cortan a todas las de la familia en ángulo recto, primero hay que tener la pendiente de la familia en cada punto, sin la constante $K$. Derivando $x - 1 = Ky^2$ respecto de $x$ queda $1 = 2Kyy'$. Reemplazando $K = \frac{x - 1}{y^2}$:

$$1 = \frac{2(x - 1)}y\thinspace y'\quad\Rightarrow\quad y' = \frac y{2(x - 1)}$$

**Paso 2: familia ortogonal.** Dos rectas son perpendiculares cuando el producto de sus pendientes es $-1$. Entonces la familia ortogonal cumple

$$y' = -\frac{2(x - 1)}y\quad\Rightarrow\quad y\thinspace dy = -2(x - 1)\thinspace dx\quad\Rightarrow\quad\frac{y^2}2 = -(x - 1)^2 + c$$

**Paso 3:** la curva que pasa por $(1,2)$. Queda $2 = 0 + c$, así que $C$ es

$$(x - 1)^2 + \frac{y^2}2 = 2\quad\Leftrightarrow\quad\frac{(x - 1)^2}2 + \frac{y^2}4 = 1$$

Es una elipse de centro $(1,0)$, con semiejes $\sqrt2$ en $x$ y $2$ en $y$. Es una curva cerrada, en rojo en la figura (en gris, algunas parábolas de la familia original):

![Elipse C, centrada en (1,0) y que pasa por (1,2), cortando en ángulo recto a las parábolas x − 1 = K y²](figuras/final-2020-12-sin-fecha-b-P5-curvas.svg)

**Paso 4: teorema de Green.** Para una curva cerrada recorrida en sentido positivo (antihorario), la circulación de $(P,Q)$ es igual a la integral doble de $Q_ x - P_ y$ en la región encerrada $D$:

$$Q_ x = 3e^{xy} + 3xye^{xy} - 5,\qquad P_ y = 3e^{xy} + 3xye^{xy},\qquad Q_ x - P_ y = -5$$

**Paso 5: calcular.** El área de una elipse de semiejes $a$ y $b$ es $\pi ab$, que acá da $\pi\cdot\sqrt2\cdot 2 = 2\sqrt2\thinspace\pi$:

$$\oint_ C\vec f\cdot d\vec s = \iint_ D(-5)\thinspace dx\thinspace dy = -5\cdot 2\sqrt2\thinspace\pi = -10\pi\sqrt2$$

</details>

**Respuesta:** a) $-10\pi\sqrt2$.

</details>

---

### Pregunta 6) Circulación de un campo conservativo

Sean $\vec f(x,y) = \left(y^2 - 2x,\ 2xy + e^y\right)$ definida en $\mathbb R^2$ y la curva $C$ de ecuación $\vec X = \left(1 + \cos t,\ t^3\mathop{\mathrm{sen}} t\right)$ con $0\le t\le\pi$. La circulación de $\vec f$ a lo largo de $C$, en el sentido impuesto por la parametrización dada, resulta igual a:

a) $2$. b) $-3$. c) $2\pi$. d) $4$. e) Ninguna de las otras es correcta.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: por qué no parametrizar.** Reemplazar $t^3\mathop{\mathrm{sen}} t$ en $e^y$ da una integral imposible a mano. Conviene ver si el campo tiene potencial: una función $\phi$ con $\nabla\phi = \vec f$. Si lo tiene, la circulación solo depende de los extremos: vale $\phi(\text{final}) - \phi(\text{inicio})$.

**Paso 2: verificar que hay potencial.** En $\mathbb R^2$, que no tiene agujeros, un campo $C^1$ tiene potencial si y solo si $P_ y = Q_ x$. Acá $P_ y = 2y$ y $Q_ x = 2y$. Se cumple.

**Paso 3: el potencial.** Integrando $P$ respecto de $x$: $\phi = xy^2 - x^2 + h(y)$. Derivando respecto de $y$ queda $2xy + h'(y)$, que debe ser $2xy + e^y$, así que $h = e^y$:

$$\phi(x,y) = xy^2 - x^2 + e^y$$

**Paso 4: los extremos de la curva.** En $t = 0$ el punto es $(2,0)$. En $t = \pi$ es $(1 - 1,\ \pi^3\cdot 0) = (0,0)$.

**Paso 5: circulación.**

$$\phi(0,0) - \phi(2,0) = 1 - (0 - 4 + 1) = 1 - (-3) = 4$$

</details>

**Respuesta:** d) $4$.

</details>

---

### Pregunta 7) Continuidad en el origen

Sea $f(x,y) = \dfrac{e^{x^2 + y^2} - x^2 - y^2 - 1}{(x^2 + y^2)^2}$ si $(x,y)\ne(0,0)$. Analizando si se puede definir $f(0,0)$ de manera que la función resulte continua en el origen, se concluye que:

a) No es posible. b) Ninguna de las otras es correcta. c) Se puede, definiendo $f(0,0) = \frac18$. d) Se puede, definiendo $f(0,0) = 0$. e) Se puede, definiendo $f(0,0) = \frac12$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: qué hay que ver.** Se puede definir $f(0,0)$ para que $f$ sea continua si y solo si existe el límite de $f$ en el origen. En ese caso, $f(0,0)$ tiene que ser ese límite.

**Paso 2: reducir a una variable.** La función depende de $x$ e $y$ solo a través de $u = x^2 + y^2$. Cuando $(x,y)\to(0,0)$, $u\to0^+$, por cualquier camino. Entonces el límite es

$$\lim_ {u\to0^+}\frac{e^u - u - 1}{u^2}$$

**Paso 3: calcularlo.** El desarrollo de Taylor de la exponencial es $e^u = 1 + u + \frac{u^2}2 + \frac{u^3}6 + \dots$, así que

$$\frac{e^u - u - 1}{u^2} = \frac12 + \frac u6 + \dots\ \to\ \frac12$$

También sale con L'Hôpital dos veces: $\frac{e^u - 1}{2u}$ y luego $\frac{e^u}2\to\frac12$.

</details>

**Respuesta:** e) Se puede, definiendo $f(0,0) = \frac12$.

</details>

---

### Pregunta 8) Condición para que un campo tenga potencial

Sea $\vec f\in C^1(\mathbb R^2)$ tal que $\vec f(x,y) = \left(3 - y\thinspace g(x),\ g'(x) + 5y\right)$, con $\vec f(0,1) = (1,5)$. Entonces la expresión de $g$ para que $\vec f$ admita función potencial en $\mathbb R^2$ es:

a) $g(x) = 2$. b) $g(x) = 2\cos x$. c) $g(x) = \cos x + \mathop{\mathrm{sen}} x$. d) Ninguna de las otras es correcta. e) $g(x) = 2e^x$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: la condición.** En $\mathbb R^2$ un campo $C^1$ $(P,Q)$ tiene potencial si y solo si $P_ y = Q_ x$:

$$P_ y = -g(x),\qquad Q_ x = g''(x)\quad\Rightarrow\quad g'' + g = 0$$

**Paso 2: resolver la ecuación.** Es lineal de segundo orden con coeficientes constantes. Probando $g = e^{rx}$ queda $r^2 + 1 = 0$, con raíces $r = \pm i$. Las raíces complejas $\pm i$ dan senos y cosenos:

$$g(x) = A\cos x + B\mathop{\mathrm{sen}} x$$

**Paso 3:** usar el dato $\vec f(0,1) = (1,5)$.

- Primera componente: $3 - 1\cdot g(0) = 1$, así que $g(0) = 2$ y $A = 2$.
- Segunda componente: $g'(0) + 5 = 5$, así que $g'(0) = 0$. Como $g' = -A\mathop{\mathrm{sen}} x + B\cos x$, queda $B = 0$.

Entonces $g(x) = 2\cos x$.

</details>

**Respuesta:** b) $g(x) = 2\cos x$.

</details>

---

### Pregunta 9) Flujo del rotor por el teorema de Stokes

Considere la superficie abierta $\Sigma$ de ecuación $z = x^2 + y^2$ con $z\le2$, y el campo vectorial $\vec f = (P,Q,R)\in C^2(\mathbb R^3)$ tal que $Q'_ x(x,y) = 8$ y $P'_ y(x,y) = 5$. Entonces, el flujo de $\mathop{\mathrm{rot}}\vec f$ a través de $\Sigma$ orientada hacia $z^+$ resulta igual a:

a) $-3\pi$. b) $-6\pi$. c) $6\pi$. d) $3\pi$. e) Ninguna de las otras es correcta.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: el teorema de Stokes.** El flujo del rotor a través de una superficie abierta es igual a la circulación del campo por su borde, recorrido en el sentido que corresponde a la normal (regla de la mano derecha). La consecuencia importante es que ese flujo depende solo del borde: dos superficies con el mismo borde y la misma orientación tienen el mismo flujo del rotor.

**Paso 2: cambiar de superficie.** $\Sigma$ es un paraboloide cuyo borde es la circunferencia $x^2 + y^2 = 2$ en $z = 2$. El disco $D$: $z = 2$, $x^2 + y^2\le2$, tiene el mismo borde. Con la normal hacia arriba, $(0,0,1)$, el borde se recorre en el mismo sentido que para $\Sigma$ orientada hacia $z^+$.

**Paso 3: flujo por el disco.** La tercera componente del rotor es $Q_ x - P_ y$, y solo esa importa porque la normal es $(0,0,1)$:

$$\mathop{\mathrm{rot}}\vec f\cdot(0,0,1) = Q'_ x - P'_ y = 8 - 5 = 3$$

El flujo es $3$ por el área del disco, que es $\pi(\sqrt2)^2 = 2\pi$:

$$\iint_ \Sigma\mathop{\mathrm{rot}}\vec f\cdot\breve n\thinspace dS = \iint_ D 3\thinspace dS = 6\pi$$

</details>

**Respuesta:** c) $6\pi$.

</details>

---

### Pregunta 10) Extremos de una función potencial

Sea $\vec f(x,y) = \left(6xy,\ 3x^2 + 3y^2 - 3\right)$, tal que $\vec f = \nabla\Phi$ en $\mathbb R^2$, con $\Phi(0,0) = 4$. Entonces los extremos locales de los valores de $\Phi$ son:

a) Ninguna de las otras es correcta.

b) $\Phi(0,1) = 3$ máximo local, $\Phi$ no produce mínimo local.

c) $\Phi(0,1) = -1$ mínimo local, $\Phi$ no produce máximo local.

d) $\Phi(1,1) = 1$ mínimo y $\Phi(1,-1) = 4$ máximo, locales.

e) $\Phi(0,1) = 2$ mínimo y $\Phi(0,-1) = 6$ máximo, locales.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: el potencial.** $\Phi_ x = 6xy$ da $\Phi = 3x^2y + h(y)$. Derivando respecto de $y$: $3x^2 + h'(y) = 3x^2 + 3y^2 - 3$, así que $h = y^3 - 3y + C$. Con $\Phi(0,0) = 4$ queda $C = 4$:

$$\Phi(x,y) = 3x^2y + y^3 - 3y + 4$$

**Paso 2: puntos críticos.** Son los puntos donde el gradiente, que es $\vec f$, se anula. $6xy = 0$ obliga a $x = 0$ o $y = 0$.

- Si $x = 0$: $3y^2 - 3 = 0$, así que $y = \pm1$. Puntos $(0,1)$ y $(0,-1)$.
- Si $y = 0$: $3x^2 - 3 = 0$, así que $x = \pm1$. Puntos $(1,0)$ y $(-1,0)$.

**Paso 3: clasificarlos con el hessiano.** La matriz de derivadas segundas es

$$H = \left(\matrix{\Phi_ {xx} & \Phi_ {xy}\cr \Phi_ {xy} & \Phi_ {yy}}\right) = \left(\matrix{6y & 6x\cr 6x & 6y}\right)$$

Si $\det H\gt0$ hay extremo: mínimo si $\Phi_ {xx}\gt0$, máximo si $\Phi_ {xx}\lt0$. Si $\det H\lt0$ es punto silla.

- En $(0,1)$: $\det H = 36\gt0$ y $\Phi_ {xx} = 6\gt0$. Mínimo, con $\Phi(0,1) = 1 - 3 + 4 = 2$.
- En $(0,-1)$: $\det H = 36\gt0$ y $\Phi_ {xx} = -6\lt0$. Máximo, con $\Phi(0,-1) = -1 + 3 + 4 = 6$.
- En $(\pm1,0)$: $\det H = 0 - 36\lt0$. Puntos silla.

</details>

**Respuesta:** e) $\Phi(0,1) = 2$ mínimo y $\Phi(0,-1) = 6$ máximo, locales.

</details>

---

### Pregunta 11) Recta tangente a una curva intersección

Sea $r_ 0$ la recta tangente en $(3,9,-8)$ a la curva dada por la intersección de las superficies de ecuaciones $x + y + z = 4$ e $y = x^2$. Entonces, la intersección de $r_ 0$ con el plano $yz$ se produce en el punto:

a) $(0,0,4)$. b) $(0,9,13)$. c) Ninguna de las otras es correcta. d) $(0,0,0)$. e) $(0,-9,13)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: parametrizar la curva.** Tomando $x = t$, la segunda ecuación da $y = t^2$ y la primera $z = 4 - t - t^2$:

$$\vec X(t) = (t,\ t^2,\ 4 - t - t^2)$$

El punto $(3,9,-8)$ corresponde a $t = 3$: $4 - 3 - 9 = -8$.

**Paso 2: vector tangente.** Es la derivada de la parametrización: $\vec X'(t) = (1,\ 2t,\ -1 - 2t)$, que en $t = 3$ vale $(1,\ 6,\ -7)$.

**Paso 3: la recta.** $r_ 0$: $(3,9,-8) + s\thinspace(1,6,-7)$.

**Paso 4:** cortar con el plano $yz$. Ese plano es $x = 0$, así que $3 + s = 0$ y $s = -3$. El punto es $(0,\ 9 - 18,\ -8 + 21) = (0,-9,13)$.

</details>

**Respuesta:** e) $(0,-9,13)$.

</details>

---

### Pregunta 12) Aproximación lineal con composición y función implícita

Sea $h(x,y) = f\left(x^2 + y,\ v(x,y)\right)$ con $v(x,y)$ definida implícitamente por la ecuación $v^2\ln(v - 1) + xy^2 = 1$, sabiendo que $f\in C^1(\mathbb R^2)$, $\nabla f(2,2) = (2,4)$ y $f(2,2) = 5$. La fórmula de aproximación lineal de los valores de $h$ en un entorno de $(1,1)$ es:

a) $h(x,y)\cong 5 + 3(x - 1)$. b) $h(x,y)\cong 5 + 6(x - 1) + 3(y - 1)$. c) Ninguna de las otras es correcta. d) $h(x,y)\cong 5 + (x - 1) + 2(y - 1)$. e) $h(x,y)\cong 2x + 2y + 1$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: la fórmula.** La aproximación lineal (el plano tangente) en $(1,1)$ es

$$h(x,y)\cong h(1,1) + h_ x(1,1)\thinspace(x - 1) + h_ y(1,1)\thinspace(y - 1)$$

**Paso 2:** el valor de $v$ en $(1,1)$. Con $x = y = 1$ la ecuación queda $v^2\ln(v - 1) + 1 = 1$, o sea $v^2\ln(v - 1) = 0$. Como el logaritmo exige $v\gt1$, $v$ no puede ser $0$. Entonces $\ln(v - 1) = 0$, de donde $v - 1 = 1$ y $v(1,1) = 2$.

**Paso 3:** el punto donde se evalúa $f$. La primera variable de $f$ es $u = x^2 + y$, que en $(1,1)$ vale $2$. Así que $f$ se evalúa en $(u,v) = (2,2)$, justo donde están los datos, y $h(1,1) = f(2,2) = 5$.

**Paso 4:** derivadas de $v$. Con $F(x,y,v) = v^2\ln(v - 1) + xy^2 - 1$, la derivada implícita es $v_ x = -\frac{F_ x}{F_ v}$, $v_ y = -\frac{F_ y}{F_ v}$. En $(1,1,2)$:

$$F_ x = y^2 = 1,\qquad F_ y = 2xy = 2,\qquad F_ v = 2v\ln(v - 1) + \frac{v^2}{v - 1} = 0 + 4 = 4$$

Así que $v_ x = -\frac14$ y $v_ y = -\frac12$.

**Paso 5: regla de la cadena.** $h$ depende de $x$ por dos caminos, a través de $u$ y a través de $v$. Con $f_ u = 2$ y $f_ v = 4$, y $u_ x = 2x = 2$, $u_ y = 1$:

$$h_ x = f_ u\thinspace u_ x + f_ v\thinspace v_ x = 2\cdot2 + 4\cdot\left(-\frac14\right) = 3$$

$$h_ y = f_ u\thinspace u_ y + f_ v\thinspace v_ y = 2\cdot1 + 4\cdot\left(-\frac12\right) = 0$$

**Paso 6: armar la aproximación.** $h(x,y)\cong 5 + 3(x - 1) + 0\cdot(y - 1)$.

</details>

**Respuesta:** a) $h(x,y)\cong 5 + 3(x - 1)$.

</details>
