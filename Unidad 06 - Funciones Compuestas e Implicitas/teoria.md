# Unidad 6 — Funciones compuestas e implícitas

Resumen del material teórico de la unidad ([U06-Teoria-Funciones-Implicitas.pdf](../aula-virtual/06-Compuestas-Implicitas/U06-Teoria-Funciones-Implicitas.pdf)) y de la parte de regla de la cadena del [pizarrón de clase de la Unidad 5](../aula-virtual/05-Diferenciabilidad/Pizarron-2025-06-03-Diferencial-Compuestas.pdf), complementado con el [resumen de UTNianos](../UTNianos/apuntes/resumen-am2.pdf).

**Objetivos de la unidad:**

1. Componer funciones de varias variables y derivarlas con la regla de la cadena.
2. Entender cuándo una ecuación $F = 0$ define implícitamente una función (teorema de Cauchy-Dini).
3. Derivar funciones definidas implícitamente sin despejarlas.

---

## 1. Composición de funciones

Dadas $\vec g: D_ g \subseteq \mathbb{R}^n \to \mathbb{R}^m$ y $\vec f: D_ f \subseteq \mathbb{R}^m \to \mathbb{R}^p$, la composición es

$$(\vec f\circ\vec g)(\vec x) = \vec f(\vec g(\vec x))$$

**Condiciones para que quede definida:**

1. **Dimensiones compatibles:** la cantidad de componentes de $\vec g$ ($m$) tiene que ser igual a la cantidad de variables de $\vec f$.
2. **Dominio natural:** $D_ {f\circ g} = \lbrace\vec x \in D_ g : \vec g(\vec x) \in D_ f\rbrace$. Si es vacío, la composición no queda definida.

**Truco para "descomponer" una función** (por ejemplo $h = x\ln(1 - xy){}$): se busca una función "de afuera" simple y se ponen en $\vec g$ las expresiones de adentro: $f(u,v) = u\ln v$ con $\vec g(x,y) = (x,\ 1 - xy)$.

---

## 2. Regla de la cadena

**Teorema:** si $\vec g$ es diferenciable en $\vec A$ y $\vec f$ es diferenciable en $\vec g(\vec A)$, entonces $\vec f\circ\vec g$ es diferenciable en $\vec A$ y

$$\boxed{D(\vec f\circ\vec g)(\vec A) = D\vec f(\vec g(\vec A))\cdot D\vec g(\vec A)}$$

Es un **producto de matrices jacobianas**, y el orden importa: primero la de afuera evaluada en $\vec g(\vec A)$, después la de adentro.

**Caso típico:** $z = f(u, v)$ con $u = u(x,y)$ y $v = v(x,y)$:

$$\frac{\partial z}{\partial x} = \frac{\partial f}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial f}{\partial v}\frac{\partial v}{\partial x}, \qquad \frac{\partial z}{\partial y} = \frac{\partial f}{\partial u}\frac{\partial u}{\partial y} + \frac{\partial f}{\partial v}\frac{\partial v}{\partial y}$$

**Árbol de dependencias:** para cada variable final se suman los productos de derivadas a lo largo de **todos los caminos** que llevan de $z$ a esa variable. Si $z$ depende de $x$ también en forma directa (por ejemplo, $w = u^3 - xv^2$), ese camino directo también suma.

**A lo largo de una curva:** si $\vec X(t)$ es una curva y $T = f(\vec X(t))$:

$$\frac{dT}{dt} = \nabla f(\vec X(t))\cdot\vec X'(t)$$

**Cuidado con las hipótesis:** si $\vec f$ **no** es diferenciable en $\vec g(\vec A)$, la regla de la cadena **no se puede aplicar**, aunque la composición resulte diferenciable. Por ejemplo, $f(u,v) = |u - 1| - v$ con $\vec g = (1 + x^2, 2y - 1)$ da $h = x^2 - 2y + 1$, que es $C^\infty$.

### Funciones homogéneas de grado 0

Si $z = f\negthinspace\left(\dfrac{x^2 - y^2}{x^2 + y^2}\right)$, o en general $z = f(t)$ con $t$ homogénea de grado 0, entonces $x z'_ x + y z'_ y = 0$. Es un caso particular de la **identidad de Euler** ($x f'_ x + y f'_ y = k f$ para homogéneas de grado $k$).

---

## 3. Funciones definidas implícitamente

**Definición:** la ecuación $F(x,y) = 0$ define implícitamente $y = f(x)$ cerca de $(x_ 0,y_ 0)$ si $y_ 0 = f(x_ 0)$ y $F(x, f(x)) = 0$ para todo $x$ en un entorno de $x_ 0$.

No toda ecuación define una función:

- $2x^2 + y^2 + 2 = 0$ no tiene soluciones.
- $2x^2 + y^2 = 0$ sólo tiene el punto $(0,0)$.
- $xy = 0$ son dos rectas que se cruzan: cerca del origen no es el gráfico de una única función.

### Teorema de la función implícita (Cauchy-Dini) — 2 variables

**Hipótesis:**

1. $F \in C^1$ en un entorno de $(x_ 0, y_ 0)$.
2. $F(x_ 0, y_ 0) = 0$.
3. $F'_ y(x_ 0, y_ 0) \ne 0$.

**Tesis:** existe un intervalo $I \ni x_ 0$ y una **única** $f \in C^1(I)$ con $f(x_ 0) = y_ 0$ y $F(x, f(x)) = 0$. Además:

$$\boxed{f'(x) = -\frac{F'_ x(x, f(x))}{F'_ y(x, f(x))}}$$

Si en cambio $F'_ x \ne 0$, se puede despejar $x = \varphi(y)$, con $\varphi' = -F'_ y/F'_ x$.

**De dónde sale la fórmula:** se deriva $F(x, f(x)) = 0$ con la regla de la cadena: $F'_ x + F'_ y\thinspace f'(x) = 0$, y se despeja $f'$.

**Interpretación geométrica:** $\nabla F$ es normal a la curva $F = 0$.

- Si $F'_y = 0$, el gradiente es horizontal y la tangente es vertical (punto $A$ de la figura): ahí no se puede escribir $y = f(x)$.
- Si $F'_x = 0$, la tangente es horizontal (punto $B$): ahí no se puede escribir $x = \varphi(y)$.

![Figura 6.4: en A el gradiente es horizontal (la curva no es gráfico de y = f(x) cerca de A); en B es vertical (no es gráfico de x = φ(y) cerca de B)](img/teoria-fig-6-4-gradiente-y-curva-de-nivel.png)

### Teorema para 3 variables

**Hipótesis:** $F(x,y,z) \in C^1$, $F(\vec A) = 0$, $F'_z(\vec A) \ne 0$.

**Tesis:** $F = 0$ define $z = f(x,y)$ ($C^1$) en un entorno de $(x_ 0,y_ 0)$, con

$$\boxed{f'_ x = -\frac{F'_ x}{F'_ z}, \qquad f'_ y = -\frac{F'_ y}{F'_ z}}$$

**Plano tangente** a la superficie $F = 0$: $\nabla F(\vec A)\cdot(\vec X - \vec A) = 0$. Es equivalente a usar el plano tangente de $z = f(x,y)$ con las derivadas de arriba.

### Curva intersección de dos superficies

Si $F, G \in C^1$, $F(\vec A) = G(\vec A) = 0$ y

$$\vec d = \nabla F(\vec A)\times\nabla G(\vec A) \ne \vec 0$$

entonces $F = 0$, $G = 0$ definen una curva regular cerca de $\vec A$, cuya **recta tangente** tiene dirección $\vec d$. La tangente es perpendicular a las dos normales, por eso se usa el producto vectorial.

### Sistemas de ecuaciones y funciones implícitas compuestas

Cuando una variable intermedia viene definida implícitamente (por ejemplo, $u = f(x,y)$ dada por $2y - ux - \ln u = 0$):

1. Hallar el valor de $u$ en el punto, resolviendo la ecuación (a veces "a ojo").
2. Calcular $u'_ x$ y $u'_ y$ con las fórmulas de Cauchy-Dini.
3. Usarlas dentro de la regla de la cadena.

---

## 4. Complementos: qué composiciones son posibles

No siempre se pueden componer dos funciones: la cantidad de componentes de la de adentro tiene que coincidir con la cantidad de variables de la de afuera.

- Dos funciones escalares ($\mathbb{R}\to\mathbb{R}$): se componen y dan una función escalar.
- Dos campos escalares, o dos funciones vectoriales, **no** se pueden componer.
- Dos campos vectoriales a veces sí: con $\vec F: \mathbb{R}^2 \to \mathbb{R}^3$ y $\vec G: \mathbb{R}^3 \to \mathbb{R}^2$, existen $\vec F\circ\vec G: \mathbb{R}^3\to\mathbb{R}^3$ y $\vec G\circ\vec F: \mathbb{R}^2\to\mathbb{R}^2$.
- $f: \mathbb{R}\to\mathbb{R}$ y $\vec g: \mathbb{R}\to\mathbb{R}^2$: existe $\vec g\circ f$ (función vectorial).
- $\vec F: \mathbb{R}^2\to\mathbb{R}^3$ y $\vec g: \mathbb{R}\to\mathbb{R}^2$: existe $\vec F\circ\vec g: \mathbb{R}\to\mathbb{R}^3$ (función vectorial).

---

## 5. Complementos: regla de la cadena caso por caso

**Campo escalar compuesto con una función vectorial** ($z = F(x,y)$ diferenciable en $(x_ 0,y_ 0)$, $\vec g(t) = (x(t), y(t))$ derivable en $t_ 0$, $\vec g(t_ 0) = (x_ 0,y_ 0){}$):

$$\frac{d(F\circ\vec g)}{dt}(t_ 0) = F'_ x\thinspace x'(t_ 0) + F'_ y\thinspace y'(t_ 0) = \nabla F(x_ 0,y_ 0)\cdot\vec g\thinspace'(t_ 0)$$

*Demostración.* Por ser $F$ diferenciable: $\Delta z = F'_ x\Delta x + F'_ y\Delta y + \varphi\sqrt{\Delta x^2 + \Delta y^2}$, con $\varphi \to 0$. Se divide por $\Delta t$ y se toma límite. $\frac{\Delta x}{\Delta t} \to x'(t_ 0)$ y $\frac{\Delta y}{\Delta t} \to y'(t_ 0)$. Como $x(t)$, $y(t)$ son continuas, $\Delta x, \Delta y \to 0$ y entonces $\varphi \to 0$; el último término tiende a $0\cdot\sqrt{x'^2 + y'^2} = 0$. $\blacksquare$

Con $n$ variables vale igual: $(F\circ\vec g)'(t_ 0) = \nabla F(\vec X_ 0)\cdot\vec g\thinspace'(t_ 0)$.

**Campo escalar compuesto con un campo vectorial** ($F: \mathbb{R}^n\to\mathbb{R}$ diferenciable en $P_ 0 = \vec G(\vec X_ 0)$, $\vec G: \mathbb{R}^m\to\mathbb{R}^n$ diferenciable en $\vec X_ 0$):

$$\frac{\partial(F\circ\vec G)}{\partial x_ k}(\vec X_ 0) = \nabla F(P_ 0)\cdot\frac{\partial\vec G}{\partial x_ k}(\vec X_ 0), \qquad \nabla(F\circ\vec G)(\vec X_ 0) = \nabla F(P_ 0)\cdot D\vec G(\vec X_ 0)$$

**Campo vectorial compuesto con un campo vectorial:** $D(\vec F\circ\vec G)(\vec X_ 0) = D\vec F(\vec G(\vec X_ 0))\cdot D\vec G(\vec X_ 0)$, una matriz de $p\times m$.

### Red (árbol) de variables

La red muestra de qué depende cada variable, y la regla es: **se suman los productos de las derivadas a lo largo de todos los caminos**.

**Ejemplo:** $\vec F(u,v) = (u\mathop{\mathrm{sen}}v,\ u\cos v,\ u)$ y $\vec G(x,y) = (x^2 - y^2,\ y\mathop{\mathrm{sen}}x)$, con $u = x^2 - y^2$, $v = y\mathop{\mathrm{sen}}x$. Para cada componente $H_i$ de $\vec H = \vec F\circ\vec G$:

$$\frac{\partial H_ i}{\partial x} = \frac{\partial F_ i}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial F_ i}{\partial v}\frac{\partial v}{\partial x}, \qquad \frac{\partial H_ i}{\partial y} = \frac{\partial F_ i}{\partial u}\frac{\partial u}{\partial y} + \frac{\partial F_ i}{\partial v}\frac{\partial v}{\partial y}$$

$$D\vec H = \begin{pmatrix} 2x\mathop{\mathrm{sen}}v + u\thinspace y\cos v\cos x & -2y\mathop{\mathrm{sen}}v + u\cos v\mathop{\mathrm{sen}}x \cr 2x\cos v - u\thinspace y\mathop{\mathrm{sen}}v\cos x & -2y\cos v - u\mathop{\mathrm{sen}}v\mathop{\mathrm{sen}}x \cr 2x & -2y \end{pmatrix}$$

---

## 6. Complementos: teorema de Cauchy-Dini general y derivadas segundas

**Repaso (Análisis I):** $F(x,y) = 0$ define $y = f(x)$ en un entorno de $a$ si $F(x, f(x)) = 0$ para todo $x$ de ese entorno. $y'$ se puede obtener con diferenciales o derivando como función compuesta. Ejemplo: $x^2y + y^2x - 2x = 0$ da

$$y' = \frac{2 - 2xy - y^2}{x^2 + 2xy}$$

**Teorema (Cauchy-Dini) para** $n$ **variables.** Sea $F(\vec X) = 0$, $\vec X = (x_ 1, \dots, x_ n)$. Si:

1. existe $\vec X_ 0$ con $F(\vec X_ 0) = 0$;
2. $F$ es continua en un entorno de $\vec X_0$;
3. existen y son continuas en un entorno de $\vec X_ 0$ todas las $\frac{\partial F}{\partial x_ i}$;
4. $\frac{\partial F}{\partial x_ n}(\vec X_ 0) \ne 0$;

entonces existen un entorno $U$ de $\vec X_ 0' = (x_ 1^0, \dots, x_ {n-1}^0)$, un entorno $V$ de $x_ n^0$ y una **única** $\varphi: U \to V$ con $\varphi(\vec X_ 0') = x_ n^0$ y $F(x_ 1, \dots, x_ {n-1}, \varphi(x_ 1, \dots, x_ {n-1})) = 0$. Además $\varphi$ es continua, con

$$\frac{\partial\varphi}{\partial x_ i}(\vec X_ 0') = -\frac{F'_ {x_ i}(\vec X_ 0)}{F'_ {x_ n}(\vec X_ 0)}$$

*Idea de la demostración de la derivada.* $F$ es diferenciable (parciales continuas) y $F(\vec X) - F(\vec X_0) = 0$:

$$F'_ {x_ 1}\Delta x_ 1 + \dots + F'_ {x_ n}\Delta x_ n + \varepsilon\thinspace\lVert\Delta\vec X\rVert = 0$$

Como $F'_ {x_ n} \ne 0$, se despeja $\Delta x_ n$: es una T.L. de $(\Delta x_ 1, \dots, \Delta x_ {n-1})$ más un término que tiende a 0. Entonces $x_ n$ es diferenciable, y sus parciales son los coeficientes $-F'_ {x_ i}/F'_ {x_ n}$. $\blacksquare$

**Plano tangente a una superficie de nivel.** Si $F(x,y,z) = k$ cumple las hipótesis, toda curva $\vec g(t)$ sobre la superficie que pasa por $P_ 0$ cumple $F(\vec g(t)) = k$. Derivando: $\nabla F(P_ 0)\cdot\vec g\thinspace'(t_ 0) = 0$. El gradiente es perpendicular a **todas** las curvas de la superficie por $P_ 0$, así que es normal a la superficie:

$$F'_ x(P_ 0)(x - x_ 0) + F'_ y(P_ 0)(y - y_ 0) + F'_ z(P_ 0)(z - z_ 0) = 0, \qquad \frac{x - x_ 0}{F'_ x} = \frac{y - y_ 0}{F'_ y} = \frac{z - z_ 0}{F'_ z}$$

Se llega a lo mismo reemplazando $z'_ x = -G'_ x/G'_ z$ y $z'_ y = -G'_ y/G'_ z$ en el plano tangente de $z = f(x,y)$.

### Derivadas segundas

> **Importante:** al derivar por segunda vez una función compuesta o implícita, hay que recordar que las variables intermedias (y la variable despejada) **siguen dependiendo** de las independientes.

**Compuesta:** si $z = F(x,y)$ con $x = x(u,v)$, $y = y(u,v)$, entonces $z'_ u = F'_ x\thinspace x'_ u + F'_ y\thinspace y'_ u$ depende de $x, y, u, v$, y

$$z''_ {uv} = \frac{\partial z'_ u}{\partial x}x'_ v + \frac{\partial z'_ u}{\partial y}y'_ v + \frac{\partial z'_ u}{\partial v}$$

**Implícita:** si $z$ está dada por $G(x,y,z) = 0$, $z'_ x = -G'_ x/G'_ z$ depende de $x, y, z$, y

$$z''_ {xy} = \frac{\partial z'_ x}{\partial y} + \frac{\partial z'_ x}{\partial z}\cdot z'_ y, \qquad z''_ {xx} = \frac{\partial z'_ x}{\partial x} + \frac{\partial z'_ x}{\partial z}\cdot z'_ x$$

(en cada derivada parcial de $z'_x$ se dejan fijas las otras dos variables de $G$).

---

## 7. Estrategia para los ejercicios

1. **Composición:** identificar quién es la función "de afuera" y quién la "de adentro", chequear dimensiones y dominios, y multiplicar jacobianas **en el orden correcto** evaluando la de afuera en $\vec g(\vec A)$.
2. **Derivadas en un punto:** conviene calcular primero **todos los valores numéricos** (las variables intermedias en el punto, cada derivada parcial) y recién al final armar la suma de la regla de la cadena.
3. **Implícitas:**
   - encontrar la coordenada faltante del punto;
   - verificar $F'_z \ne 0$ (hipótesis de Cauchy-Dini);
   - usar $f'_ x = -F'_ x/F'_ z$.
4. **Aproximación lineal de una implícita:** $f(x,y) \approx z_ 0 + f'_ x(x - x_ 0) + f'_ y(y - y_ 0)$.
5. **Verificar identidades** (como $x h'_ x + y h'_ y = 0$): derivar en forma genérica con la regla de la cadena y simplificar.

---

## 8. Resumen de fórmulas

| Situación | Fórmula |
|---|---|
| Regla de la cadena (matricial) | $D(\vec f\circ\vec g)(\vec A) = D\vec f(\vec g(\vec A))\thinspace D\vec g(\vec A)$ |
| $z = f(u,v)$, $u,v$ de $(x,y)$ | $z'_ x = f'_ u u'_ x + f'_ v v'_ x$ |
| Sobre una curva | $\frac{d}{dt}f(\vec X(t)) = \nabla f\cdot\vec X'(t)$ |
| Implícita $F(x,y) = 0$ | $y' = -F'_ x/F'_ y$ |
| Implícita $F(x,y,z) = 0$ | $z'_ x = -F'_ x/F'_ z$, $\ z'_ y = -F'_ y/F'_ z$ |
| Plano tangente a $F = 0$ | $\nabla F(\vec A)\cdot(\vec X - \vec A) = 0$ |
| Tangente a $F = 0 \cap G = 0$ | $\vec d = \nabla F\times\nabla G$ |

---

[← Volver al menú principal](../README.md)
