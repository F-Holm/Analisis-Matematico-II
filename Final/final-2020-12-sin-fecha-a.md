# Final virtual de diciembre 2020, sin fecha (A)

Análisis Matemático II — UTN-FRBA.

[Enunciado: capturas de la revisión del cuestionario del campus (PDF)](fotos/final-2020-12-sin-fecha-a-enunciado.pdf)

Fue un final virtual de opción múltiple, con 1 punto por pregunta. Las capturas no muestran la fecha exacta: es una de las mesas de diciembre de 2020, distinta de la del [22/12/2020](final-2020-12-22.md). La revisión empieza en la pregunta 3, porque las preguntas 1 y 2 eran legajo y DNI. Las respuestas de abajo coinciden con la clave del campus.

Cada pregunta tiene un botón **Solución**. Al abrirlo aparece la respuesta y, arriba de ella, un segundo botón **Solución paso a paso**, pensado para entenderse sin haber leído la teoría.

---

### Pregunta 3) Circulación independiente del camino

Dado $\vec f(x,y,z) = \left(\frac{z^2}2,\ 2y,\ 2kxz\right)$, el valor de la constante $k$ para el cual la circulación de $\vec f$ desde $\vec A = (0,2,3)$ hasta $\vec B = (1,1,1)$ resulte independiente del camino y, en ese caso, el correspondiente resultado de dicha circulación son:

a) $k = \frac12$ y la circulación vale $-\frac52$.

b) $k = -\frac12$ y la circulación vale $-\frac52$.

c) Ninguna de las otras es correcta.

d) $k = 2$ y la circulación vale $\frac52$.

e) $k = \frac12$ y la circulación vale $\frac52$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: qué significa "independiente del camino".** La circulación de un campo entre dos puntos es la integral de línea $\int \vec f\cdot d\vec s$ a lo largo de una curva que los une. En general depende de la curva elegida. No depende de ella cuando el campo es un gradiente, es decir, cuando existe una función escalar $\phi$ (el potencial) con $\nabla\phi = \vec f$. En ese caso la circulación es simplemente $\phi(\vec B) - \phi(\vec A)$.

**Paso 2: condición para que haya potencial.** Si $\vec f = (P,Q,R)$ es $C^1$ en todo $\mathbb R^3$ (un conjunto sin agujeros), tiene potencial si y solo si las derivadas cruzadas coinciden: $P_ y = Q_ x$, $P_ z = R_ x$, $Q_ z = R_ y$. Esto equivale a que el rotor sea nulo.

- $P_ y = 0$ y $Q_ x = 0$: se cumple.
- $Q_ z = 0$ y $R_ y = 0$: se cumple.
- $P_ z = z$ y $R_ x = 2kz$: hace falta $z = 2kz$ para todo $z$, o sea $k = \frac12$.

**Paso 3: buscar el potencial.** Con $k = \frac12$ el campo es $\left(\frac{z^2}2,\ 2y,\ xz\right)$. Integrando la primera componente respecto de $x$ queda $\phi = \frac{xz^2}2 + h(y,z)$. Derivando respecto de $y$ hay que obtener $2y$, así que $h = y^2 + g(z)$. Derivando respecto de $z$ queda $xz + g'(z)$, que debe ser $xz$, así que $g$ es constante:

$$\phi(x,y,z) = \frac{xz^2}2 + y^2$$

**Paso 4: circulación.**

$$\phi(\vec B) - \phi(\vec A) = \left(\frac12 + 1\right) - (0 + 4) = -\frac52$$

</details>

**Respuesta:** a) $k = \frac12$ y la circulación vale $-\frac52$.

</details>

---

### Pregunta 4) Solución de una ecuación diferencial como curva paramétrica

Dada la ecuación diferencial $9x + 4yy' = 0$, la solución particular que pasa por el punto $(2,0)$ es una curva que admite la siguiente ecuación vectorial:

a) $\vec X = (2\cos t,\ 3\mathop{\mathrm{sen}} t)$ con $0\le t\le 2\pi$.

b) Ninguna de las otras es correcta.

c) $\vec X = \left(\frac13\cos t,\ \frac12\mathop{\mathrm{sen}} t\right)$ con $0\le t\le 2\pi$.

d) $\vec X = (3\cos t,\ 2\mathop{\mathrm{sen}} t)$ con $0\le t\le 2\pi$.

e) $\vec X = \left(\frac12\cos t,\ \frac13\mathop{\mathrm{sen}} t\right)$ con $0\le t\le 2\pi$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: separar variables.** Como $y' = \frac{dy}{dx}$, la ecuación se escribe $4y\thinspace dy = -9x\thinspace dx$. Cada lado depende de una sola variable, así que se integra cada uno por separado:

$$2y^2 = -\frac92x^2 + C\quad\Rightarrow\quad 9x^2 + 4y^2 = C'$$

**Paso 2: imponer el punto.** Con $(2,0)$ queda $36 + 0 = C'$, así que la curva es

$$9x^2 + 4y^2 = 36\quad\Leftrightarrow\quad\frac{x^2}4 + \frac{y^2}9 = 1$$

Es una elipse con semiejes $2$ en $x$ y $3$ en $y$.

**Paso 3: parametrizar.** La elipse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ se recorre con $x = a\cos t$, $y = b\mathop{\mathrm{sen}} t$, porque así $\cos^2 t + \mathop{\mathrm{sen}}^2 t = 1$. Con $a = 2$ y $b = 3$ sale la opción a). Se comprueba que en $t = 0$ pasa por $(2,0)$.

</details>

**Respuesta:** a) $\vec X = (2\cos t,\ 3\mathop{\mathrm{sen}} t)$ con $0\le t\le 2\pi$.

</details>

---

### Pregunta 5) Flujo de un gradiente a través de un plano

Dados $f:\mathbb R^3\to\mathbb R$ tal que $f(x,y,z) = x + y + z\thinspace g(x - y)$ con $g'$ continua, y la superficie $\Sigma$ de ecuación $x + y = 4$ con $x\ge0$, $y\ge0$, $0\le z\le 8$, entonces el flujo de $\nabla f$ a través de $\Sigma$ orientada hacia $x^+$ resulta igual a:

a) Ninguna de las otras es correcta. b) $32$. c) $-64$. d) $64$. e) $-32$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: el gradiente.** Por la regla de la cadena, la derivada de $g(x - y)$ respecto de $x$ es $g'(x - y)$ y respecto de $y$ es $-g'(x - y)$:

$$\nabla f = \Big(1 + z\thinspace g'(x - y),\ \ 1 - z\thinspace g'(x - y),\ \ g(x - y)\Big)$$

**Paso 2: la normal.** $\Sigma$ es un rectángulo dentro del plano $x + y = 4$. La normal de ese plano es $(1,1,0)$, que ya apunta hacia $x^+$ (su primera componente es positiva). La normal unitaria es $\breve n = \frac{(1,1,0)}{\sqrt2}$.

**Paso 3: el producto escalar.** Las partes con $g'$ se cancelan y la tercera componente se multiplica por $0$:

$$\nabla f\cdot\breve n = \frac{(1 + zg') + (1 - zg')}{\sqrt2} = \frac2{\sqrt2} = \sqrt2$$

**Paso 4: el flujo.** El flujo es $\iint_ \Sigma\nabla f\cdot\breve n\thinspace dS$. Como el integrando es constante, es esa constante por el área de $\Sigma$. El rectángulo tiene de base el segmento de $(4,0)$ a $(0,4)$, de largo $4\sqrt2$, y de altura $8$:

$$\text{flujo} = \sqrt2\cdot 4\sqrt2\cdot 8 = 64$$

</details>

**Respuesta:** d) $64$.

</details>

---

### Pregunta 6) Líneas de campo

Dado $\vec f(x,y) = (x,\ 2x^3 + y)$ definido en $\mathbb R^2$, una ecuación cartesiana para su familia de líneas de campo es:

a) $y = Cx^3 + 2x$. b) $y = x^3 + Cx^2$. c) Ninguna de las otras es correcta. d) $y = 2x + Cx^2$. e) $y = x^3 + Cx$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: qué es una línea de campo.** Es una curva que en cada punto es tangente al campo. Si la curva es $y(x)$, su pendiente $y'$ tiene que ser igual a la pendiente del vector $(P,Q) = (x,\ 2x^3 + y)$, que es $\frac QP$:

$$y' = \frac{2x^3 + y}x = 2x^2 + \frac yx$$

**Paso 2: es una ecuación lineal.** Pasando $\frac yx$ a la izquierda queda $y' - \frac yx = 2x^2$. Al dividir por $x$, el lado izquierdo es la derivada de un cociente:

$$\left(\frac yx\right)' = \frac{xy' - y}{x^2} = \frac{y'}x - \frac y{x^2} = 2x$$

**Paso 3: integrar.** $\frac yx = x^2 + C$, o sea $y = x^3 + Cx$.

**Comprobación.** $y' = 3x^2 + C$ y $2x^2 + \frac yx = 2x^2 + x^2 + C = 3x^2 + C$. Coinciden.

</details>

**Respuesta:** e) $y = x^3 + Cx$.

</details>

---

### Pregunta 7) Volumen de una cuña de esfera

Se sabe que el volumen del cuerpo definido por $x^2 + y^2 + z^2\le R^2$, $\frac1{\sqrt3}x\le y\le\sqrt3\thinspace x$, primer octante, $R\gt0$, es igual a $\frac32\pi$. Entonces se puede afirmar que:

a) $R = 27$. b) Ninguna de las otras es correcta. c) $R = 3$. d) $R = \frac1{27}$. e) $R = \frac13$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: entender el cuerpo.** Es la parte de la esfera de radio $R$ con $z\ge0$ que queda entre los semiplanos $y = \frac x{\sqrt3}$ y $y = \sqrt3\thinspace x$. Mirado desde arriba, es el sector circular de la figura:

![Proyección sobre el plano xy: sector del círculo de radio R entre las rectas y = x/√3 e y = √3 x](figuras/final-2020-12-sin-fecha-a-P7-proyeccion.svg)

La recta $y = \frac x{\sqrt3}$ tiene pendiente $\tan\frac\pi6$, y la recta $y = \sqrt3\thinspace x$ tiene pendiente $\tan\frac\pi3$. Entonces el ángulo $\theta$ alrededor del eje $z$ va de $\frac\pi6$ a $\frac\pi3$.

**Paso 2: coordenadas esféricas.** Un punto se describe con su distancia al origen $\rho$, el ángulo $\varphi$ que forma con el eje $z^+$ y el ángulo $\theta$ de su proyección con el eje $x^+$. El elemento de volumen es $\rho^2\mathop{\mathrm{sen}}\varphi\thinspace d\rho\thinspace d\varphi\thinspace d\theta$ (ese factor es el jacobiano del cambio). Los límites son:

- $0\le\rho\le R$, por estar dentro de la esfera;
- $0\le\varphi\le\frac\pi2$, por ser $z\ge0$;
- $\frac\pi6\le\theta\le\frac\pi3$.

**Paso 3: integrar.** Los límites son constantes, así que la integral se separa en un producto:

$$V = \int_ {\pi/6}^{\pi/3}\int_ 0^{\pi/2}\int_ 0^R\rho^2\mathop{\mathrm{sen}}\varphi\thinspace d\rho\thinspace d\varphi\thinspace d\theta = \frac\pi6\cdot 1\cdot\frac{R^3}3 = \frac{\pi R^3}{18}$$

**Paso 4:** despejar $R$. $\frac{\pi R^3}{18} = \frac32\pi$ da $R^3 = 27$, así que $R = 3$.

</details>

**Respuesta:** c) $R = 3$.

</details>

---

### Pregunta 8) Gradiente de una composición

Sean $f(x,y,z) = 3x - 4y + 2z$ y $\vec g:\mathbb R^2\to\mathbb R^3$ diferenciable, del tipo $\vec g = (g_ 1,g_ 2,g_ 3)$. Sabiendo que $\nabla g_ 1(0,0) = (1,2)$, $\nabla g_ 2(0,0) = (0,10)$ y $\nabla g_ 3(0,0) = (3,1)$, entonces $\nabla(f\circ\vec g)(0,0)$ resulta igual a:

a) $(9,-32)$. b) $(-9,32)$. c) $(-9,-32)$. d) Ninguna de las otras es correcta. e) $(9,32)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: la composición.** $f\circ\vec g$ es la función de dos variables que se obtiene reemplazando $x$, $y$, $z$ por $g_ 1$, $g_ 2$, $g_ 3$:

$$(f\circ\vec g)(u,v) = 3g_ 1(u,v) - 4g_ 2(u,v) + 2g_ 3(u,v)$$

**Paso 2: derivar.** El gradiente es lineal: el de una suma es la suma de los gradientes, y las constantes salen afuera. Por eso

$$\nabla(f\circ\vec g)(0,0) = 3(1,2) - 4(0,10) + 2(3,1) = (3 + 0 + 6,\ 6 - 40 + 2) = (9,-32)$$

Es lo mismo que da la regla de la cadena en forma matricial: el gradiente de $f$, que es $(3,-4,2)$, multiplicado por la matriz jacobiana de $\vec g$, cuyas filas son los tres gradientes dados.

</details>

**Respuesta:** a) $(9,-32)$.

</details>

---

### Pregunta 9) Flujo a través de un casquete esférico

Dado $\vec f\in C^1(\mathbb R^3)$ tal que $\vec f(x,y,z) = \left(z^3 + y^5,\ e^{x^2 + z},\ 1\right)$ y la superficie abierta $\Sigma$ de ecuación $x^2 + y^2 + z^2 = 2$ con $z\ge1$, el flujo de $\vec f$ a través de $\Sigma$ orientada hacia $z^+$ resulta igual a:

a) $4\pi$. b) Ninguna de las otras es correcta. c) $\pi$. d) $-\pi$. e) $0$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: por qué no calcularlo directo.** Las componentes $y^5$ y $e^{x^2 + z}$ hacen muy difícil la integral sobre la esfera. En cambio, la divergencia es simple:

$$\mathop{\mathrm{div}}\vec f = \frac{\partial}{\partial x}(z^3 + y^5) + \frac{\partial}{\partial y}e^{x^2 + z} + \frac{\partial}{\partial z}1 = 0 + 0 + 0 = 0$$

**Paso 2: cerrar la superficie.** El teorema de la divergencia (Gauss) dice que el flujo saliente a través de una superficie cerrada es igual a la integral de la divergencia en el sólido que encierra. $\Sigma$ es un casquete abierto: su borde es la circunferencia donde $z = 1$, que da $x^2 + y^2 = 1$. Se lo tapa con el disco $D$: $z = 1$, $x^2 + y^2\le1$. Así se forma una superficie cerrada que encierra un sólido $V$.

**Paso 3: aplicar Gauss.** Con la normal saliente de $V$, el casquete queda orientado hacia arriba (como pide el enunciado) y el disco hacia abajo, con normal $(0,0,-1)$:

$$\iint_ \Sigma\vec f\cdot\breve n\thinspace dS + \iint_ D\vec f\cdot(0,0,-1)\thinspace dS = \iiint_ V 0\thinspace dV = 0$$

**Paso 4: flujo por el disco.** En $D$ la tercera componente del campo es $1$, así que $\vec f\cdot(0,0,-1) = -1$. El flujo es $-1$ por el área del disco, que es $\pi$: vale $-\pi$.

**Paso 5: despejar.** El flujo por $\Sigma$ es $0 - (-\pi) = \pi$.

</details>

**Respuesta:** c) $\pi$.

</details>

---

### Pregunta 10) Derivada direccional máxima

Siendo $f(x,y) = e^{ax + by}\cos(x + y)$ con $a$, $b$ constantes, para que la derivada direccional máxima de $f$ en $(0,0)$ resulte igual a $3\sqrt2$ y se produzca en la dirección del primer cuadrante que forma un ángulo de $\frac\pi4$ con el semieje $x^+$, dichas constantes deben ser:

a) $a = \sqrt2$, $b = 3$. b) $a = \sqrt2$, $b = \sqrt2$. c) Ninguna de las otras es correcta. d) $a = 3$, $b = \sqrt2$. e) $a = 3$, $b = 3$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: dato teórico.** Si $f$ es diferenciable, la derivada direccional en la dirección del versor $\breve v$ es $\nabla f\cdot\breve v$. Ese producto es máximo cuando $\breve v$ apunta igual que el gradiente, y entonces vale $|\nabla f|$. Así que el enunciado dice dos cosas: $\nabla f(0,0)$ apunta en la dirección $\frac{(1,1)}{\sqrt2}$, y $|\nabla f(0,0)| = 3\sqrt2$.

**Paso 2: el gradiente.** Por la regla del producto:

$$f_ x = a\thinspace e^{ax + by}\cos(x + y) - e^{ax + by}\mathop{\mathrm{sen}}(x + y),\qquad f_ y = b\thinspace e^{ax + by}\cos(x + y) - e^{ax + by}\mathop{\mathrm{sen}}(x + y)$$

En $(0,0)$ la exponencial y el coseno valen $1$ y el seno $0$, así que $\nabla f(0,0) = (a,b)$.

**Paso 3: imponer las condiciones.** Para que $(a,b)$ apunte como $(1,1)$ hace falta $a = b\gt0$. Su módulo es $\sqrt{2a^2} = a\sqrt2 = 3\sqrt2$, de donde $a = b = 3$.

</details>

**Respuesta:** e) $a = 3$, $b = 3$.

</details>

---

### Pregunta 11) Polinomio de Taylor en un extremo

Sea el campo escalar $f\in C^2(\mathbb R^2)$. Sabiendo que $f(1,1) = 4$ es extremo local y que la matriz jacobiana de $\nabla f$ en $(1,1)$ es

$$D\nabla f(1,1) = \left(\matrix{5 & 1\cr 1 & 3}\right)$$

la expresión que permite aproximar los valores de $f$ por Taylor de segundo orden en un entorno de $(1,1)$ es:

a) $f(x,y)\cong 4 + (x - 1) + (y - 1) + \frac52(x - 1)^2 + \frac32(y - 1)^2 + (x - 1)(y - 1)$.

b) Ninguna de las otras es correcta.

c) $f(x,y)\cong 4 + 5(x - 1)^2 + 3(y - 1)^2 + 2(x - 1)(y - 1)$.

d) $f(x,y)\cong 4 + \frac52(x - 1)^2 + \frac32(y - 1)^2 + (x - 1)(y - 1)$.

e) $f(x,y)\cong 4 - \frac52(x - 1)^2 - \frac32(y - 1)^2 - (x - 1)(y - 1)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: la fórmula de Taylor de orden 2.** Con $h = x - 1$ y $k = y - 1$:

$$f(x,y)\cong f(1,1) + f_ x\thinspace h + f_ y\thinspace k + \frac12\left(f_ {xx}\thinspace h^2 + 2f_ {xy}\thinspace hk + f_ {yy}\thinspace k^2\right)$$

con todas las derivadas evaluadas en $(1,1)$.

**Paso 2: las derivadas primeras.** $f$ es diferenciable y tiene un extremo local en $(1,1)$, así que ese punto es crítico: $\nabla f(1,1) = (0,0)$. Los términos lineales desaparecen, y eso descarta la opción a).

**Paso 3: las derivadas segundas.** La jacobiana del gradiente es la matriz hessiana: sus filas son las derivadas de $f_ x$ y de $f_ y$. Entonces $f_ {xx} = 5$, $f_ {xy} = 1$, $f_ {yy} = 3$:

$$f(x,y)\cong 4 + \frac12\left(5h^2 + 2hk + 3k^2\right) = 4 + \frac52(x - 1)^2 + \frac32(y - 1)^2 + (x - 1)(y - 1)$$

La opción c) olvida el factor $\frac12$, y la e) tiene el signo cambiado.

</details>

**Respuesta:** d) $f(x,y)\cong 4 + \frac52(x - 1)^2 + \frac32(y - 1)^2 + (x - 1)(y - 1)$.

</details>

---

### Pregunta 12) Recta normal con una función implícita

Sea $g(x,y) = f(x,y) + 2yx^3$ con $z = f(x,y)$ definida implícitamente mediante la ecuación $2xe^z - y^2z + z\ln x - 2 = 0$ en un entorno de $(x_ 0,y_ 0) = (1,2)$. Sabiendo que $f(1,2) = 0$, se puede afirmar que la recta normal en $(1,2,z_ 0)$ a la superficie de ecuación $z = g(x,y)$…

a) …interseca al plano $xy$ en el punto $(53,10,0)$.

b) Ninguna de las otras es correcta.

c) …interseca al plano $xy$ en el punto $(45,10,0)$.

d) …interseca al plano $xy$ en el punto $(1,2,0)$.

e) …interseca al plano $xy$ en el punto $(-51,-6,0)$.

<details>
<summary><b>Solución</b></summary>

<details>
<summary>Solución paso a paso</summary>

**Paso 1: derivadas de la función implícita.** Si $F(x,y,z) = 0$ define $z = f(x,y)$, derivando esa igualdad respecto de $x$ con la regla de la cadena queda $F_ x + F_ z f_ x = 0$. Por eso $f_ x = -\frac{F_ x}{F_ z}$ y $f_ y = -\frac{F_ y}{F_ z}$, siempre que $F_ z\ne0$. Con $F = 2xe^z - y^2z + z\ln x - 2$, en $(1,2,0)$:

$$F_ x = 2e^z + \frac zx = 2,\qquad F_ y = -2yz = 0,\qquad F_ z = 2xe^z - y^2 + \ln x = 2 - 4 + 0 = -2$$

Primero se verifica que el punto cumple la ecuación: $2 - 0 + 0 - 2 = 0$. Entonces $f_ x(1,2) = -\frac2{-2} = 1$ y $f_ y(1,2) = 0$.

**Paso 2:** derivadas de $g$.

$$g_ x = f_ x + 6yx^2 = 1 + 12 = 13,\qquad g_ y = f_ y + 2x^3 = 0 + 2 = 2$$

Además $z_ 0 = g(1,2) = 0 + 4 = 4$.

**Paso 3: la recta normal.** La superficie $z = g(x,y)$ se escribe como $g(x,y) - z = 0$. El gradiente de $g(x,y) - z$ es perpendicular a la superficie, y vale $(g_ x,\ g_ y,\ -1) = (13,\ 2,\ -1)$. La recta normal pasa por $(1,2,4)$ con esa dirección:

$$(x,y,z) = (1,2,4) + t\thinspace(13,2,-1)$$

**Paso 4:** cortar con el plano $xy$. Ese plano es $z = 0$, así que $4 - t = 0$ y $t = 4$. El punto es $(1 + 52,\ 2 + 8,\ 0) = (53,10,0)$.

</details>

**Respuesta:** a) interseca al plano $xy$ en el punto $(53,10,0)$.

</details>
