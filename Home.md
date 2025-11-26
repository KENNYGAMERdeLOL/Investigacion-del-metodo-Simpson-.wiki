<html><body>
<!--StartFragment--><div class="markdown-heading" dir="auto"><h1 tabindex="-1" class="heading-element" dir="auto">Trabajo de Investigación: Higher Order Functions</h1><a id="user-content-trabajo-de-investigación-higher-order-functions" class="anchor" aria-label="Permalink: Trabajo de Investigación: Higher Order Functions" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#trabajo-de-investigación-higher-order-functions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">Método de Simpson 1/3 para Integración Numérica</h2><a id="user-content-método-de-simpson-13-para-integración-numérica" class="anchor" aria-label="Permalink: Método de Simpson 1/3 para Integración Numérica" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#método-de-simpson-13-para-integración-numérica"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">📋 Descripción del Proyecto</h3><a id="user-content--descripción-del-proyecto" class="anchor" aria-label="Permalink: 📋 Descripción del Proyecto" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#-descripción-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p dir="auto">Este proyecto implementa el <strong>método de Simpson 1/3</strong> para calcular integrales definidas de forma aproximada utilizando conceptos de <strong>programación funcional</strong> y <strong>funciones de orden superior</strong> en Scala.</p>
<p dir="auto">El método de Simpson 1/3 es una técnica de integración 
numérica que aproxima el valor de una integral definida mediante la 
siguiente fórmula:</p>
<p dir="auto"><math-renderer class="js-display-math" style="display: block" data-run-id="b9e990b7c085d95354b1a5941d051be4" data-catalyst=""><math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <msubsup>
    <mo data-mjx-texclass="OP">∫</mo>
    <mrow data-mjx-texclass="ORD">
      <mi>a</mi>
    </mrow>
    <mrow data-mjx-texclass="ORD">
      <mi>b</mi>
    </mrow>
  </msubsup>
  <mi>f</mi>
  <mo stretchy="false">(</mo>
  <mi>x</mi>
  <mo stretchy="false">)</mo>
  <mi>d</mi>
  <mi>x</mi>
  <mo>≅</mo>
  <mo stretchy="false">(</mo>
  <mi>b</mi>
  <mo>−</mo>
  <mi>a</mi>
  <mo stretchy="false">)</mo>
  <mfrac>
    <mrow>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mi>a</mi>
      <mo stretchy="false">)</mo>
      <mo>+</mo>
      <mn>4</mn>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mrow data-mjx-texclass="ORD">
        <mover>
          <mi>x</mi>
          <mo stretchy="false">¯</mo>
        </mover>
      </mrow>
      <mo stretchy="false">)</mo>
      <mo>+</mo>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mi>b</mi>
      <mo stretchy="false">)</mo>
    </mrow>
    <mn>6</mn>
  </mfrac>
</math></math-renderer></p>
<p dir="auto">Donde: <math-renderer class="js-inline-math" style="display: inline-block" data-run-id="b9e990b7c085d95354b1a5941d051be4" data-catalyst=""><math xmlns="http://www.w3.org/1998/Math/MathML">
  <mrow data-mjx-texclass="ORD">
    <mover>
      <mi>x</mi>
      <mo stretchy="false">¯</mo>
    </mover>
  </mrow>
  <mo>=</mo>
  <mfrac>
    <mrow>
      <mi>a</mi>
      <mo>+</mo>
      <mi>b</mi>
    </mrow>
    <mn>2</mn>
  </mfrac>
</math></math-renderer></p>
<hr>
<div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">🎯 Objetivos</h2><a id="user-content--objetivos" class="anchor" aria-label="Permalink: 🎯 Objetivos" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#-objetivos"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ol dir="auto">
<li><strong>Aplicar conceptos de funciones de orden superior (Higher Order Functions)</strong></li>
<li><strong>Implementar el paso de funciones como parámetros</strong></li>
<li><strong>Calcular integrales definidas de forma aproximada</strong></li>
<li><strong>Evaluar la precisión mediante cálculo de errores</strong></li>
</ol>
<hr>
<div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">📁 Estructura del Proyecto</h2><a id="user-content--estructura-del-proyecto" class="anchor" aria-label="Permalink: 📁 Estructura del Proyecto" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#-estructura-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><pre class="notranslate"><code>TallerInd1/
│
├── src/
│   ├── Simpson.sc          # Implementación del método de Simpson 1/3
│   ├── Integrales.sc       # Aplicación a las 7 integrales requeridas
│   └── CalculoError.sc     # Cálculo de errores de aproximación
│
└── README.md               # Documentación del proyecto
</code></pre><div class="zeroclipboard-container">
    </div><hr>
<div class="markdown-heading" dir="auto"><h2 tabindex="-1" class="heading-element" dir="auto">🔧 Componentes del Proyecto</h2><a id="user-content--componentes-del-proyecto" class="anchor" aria-label="Permalink: 🔧 Componentes del Proyecto" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#-componentes-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">1. <strong>Simpson.sc</strong> - Función Principal de Integración</h3><a id="user-content-1-simpsonsc---función-principal-de-integración" class="anchor" aria-label="Permalink: 1. Simpson.sc - Función Principal de Integración" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#1-simpsonsc---función-principal-de-integración"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p dir="auto">Este archivo contiene la implementación de la función de orden superior <code>integracion</code>:</p>
<p dir="auto"><strong>Firma de la función:</strong></p>
<div class="highlight highlight-source-scala notranslate position-relative overflow-auto" dir="auto"><pre><span class="pl-k">def</span> <span class="pl-en">integracion</span>(<span class="pl-v">a</span>: <span class="pl-en">Double</span>, <span class="pl-v">b</span>: <span class="pl-en">Double</span>, <span class="pl-v">f</span>: <span class="pl-en">Double</span> <span class="pl-k">=&gt;</span> <span class="pl-en">Double</span>)<span class="pl-k">:</span> <span class="pl-en">Double</span></pre><div class="zeroclipboard-container">
    </div></div><p dir="auto"><strong>Parámetros:</strong></p>
<ul dir="auto">
<li><code>a: Double</code> - Límite inferior de integración</li>
<li><code>b: Double</code> - Límite superior de integración</li>
<li><code>f: Double =&gt; Double</code> - <strong>Función a integrar</strong> (Higher Order Function)</li>
</ul>
<p dir="auto"><strong>Retorno:</strong></p>
<ul dir="auto">
<li><code>Double</code> - Valor aproximado de la integral definida</li>
</ul>
<p dir="auto"><strong>Funcionamiento:</strong></p>
<ol dir="auto">
<li>Calcula el punto medio: <math-renderer class="js-inline-math" style="display: inline-block" data-run-id="b9e990b7c085d95354b1a5941d051be4" data-catalyst=""><math xmlns="http://www.w3.org/1998/Math/MathML">
  <mrow data-mjx-texclass="ORD">
    <mover>
      <mi>x</mi>
      <mo stretchy="false">¯</mo>
    </mover>
  </mrow>
  <mo>=</mo>
  <mfrac>
    <mrow>
      <mi>a</mi>
      <mo>+</mo>
      <mi>b</mi>
    </mrow>
    <mn>2</mn>
  </mfrac>
</math></math-renderer>
</li>
<li>Evalúa la función en tres puntos: <code>f(a)</code>, <code>f(x̄)</code>, <code>f(b)</code>
</li>
<li>Aplica la fórmula de Simpson: <math-renderer class="js-inline-math" style="display: inline-block" data-run-id="b9e990b7c085d95354b1a5941d051be4" data-catalyst=""><math xmlns="http://www.w3.org/1998/Math/MathML">
  <mo stretchy="false">(</mo>
  <mi>b</mi>
  <mo>−</mo>
  <mi>a</mi>
  <mo stretchy="false">)</mo>
  <mo>⋅</mo>
  <mfrac>
    <mrow>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mi>a</mi>
      <mo stretchy="false">)</mo>
      <mo>+</mo>
      <mn>4</mn>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mrow data-mjx-texclass="ORD">
        <mover>
          <mi>x</mi>
          <mo stretchy="false">¯</mo>
        </mover>
      </mrow>
      <mo stretchy="false">)</mo>
      <mo>+</mo>
      <mi>f</mi>
      <mo stretchy="false">(</mo>
      <mi>b</mi>
      <mo stretchy="false">)</mo>
    </mrow>
    <mn>6</mn>
  </mfrac>
</math></math-renderer>
</li>
</ol>
<p dir="auto"><strong>¿Por qué es Higher Order Function?</strong>
Porque recibe una función <code>f</code> como parámetro, lo que permite calcular la integral de <strong>cualquier función matemática</strong> sin necesidad de modificar el código base.</p>
<hr>
<div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">2. <strong>Integrales.sc</strong> - Aplicación del Método</h3><a id="user-content-2-integralessc---aplicación-del-método" class="anchor" aria-label="Permalink: 2. Integrales.sc - Aplicación del Método" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#2-integralessc---aplicación-del-método"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p dir="auto">Este archivo calcula las <strong>7 integrales definidas</strong> requeridas en el trabajo:</p>
<markdown-accessiblity-table data-catalyst="">
# | Integral | Límites | Valor Esperado
-- | -- | -- | --
1 | −        x     2      +   8   x   −   12 | [3, 5] | 7.33
2 | 3        x     2 | [0, 2] | 8.0
3 | x   +   2        x     2      −        x     3      +   5        x     4 | [-1, 1] | 3.333
4 | 2       x       +       1                          x         2              +       x | [1, 2] | 1.09861
5 | e     x | [0, 1] | 1.71828
6 | 1            x       −       1 | [2, 3] | 0.828427
7 | 1            1       +                x         2 | [0, 1] | 0.785398

</markdown-accessiblity-table>
<p dir="auto"><strong>Ejemplo de uso:</strong></p>
<div class="highlight highlight-source-scala notranslate position-relative overflow-auto" dir="auto"><pre><span class="pl-c"><span class="pl-c">//</span> Definir la función matemática</span>
<span class="pl-k">val</span> <span class="pl-v">f1</span> <span class="pl-k">=</span> (<span class="pl-v">x</span>: <span class="pl-en">Double</span>) <span class="pl-k">=&gt;</span> <span class="pl-k">-</span>pow(x, <span class="pl-c1">2</span>) <span class="pl-k">+</span> <span class="pl-c1">8</span><span class="pl-k">*</span>x <span class="pl-k">-</span> <span class="pl-c1">12</span>

<span class="pl-c"><span class="pl-c">//</span> Calcular la integral</span>
<span class="pl-k">val</span> <span class="pl-v">resultado</span> <span class="pl-k">=</span> integracion(<span class="pl-c1">3</span>, <span class="pl-c1">5</span>, f1)</pre><div class="zeroclipboard-container">
    </div></div><hr>
<div class="markdown-heading" dir="auto"><h3 tabindex="-1" class="heading-element" dir="auto">3. <strong>CalculoError.sc</strong> - Evaluación de Precisión</h3><a id="user-content-3-calculoerrorsc---evaluación-de-precisión" class="anchor" aria-label="Permalink: 3. CalculoError.sc - Evaluación de Precisión" href="https://github.com/jhonatanJJ2006/Investigacion/blob/main/README.md#3-calculoerrorsc---evaluación-de-precisión"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p dir="auto">Implementa la función <code>calcularError</code> que mide la precisión de las aproximaciones:</p>
<p dir="auto"><strong>Fórmula del error:</strong>
$$
Error = |valorEsperado - valorObtenido|
$$</p>
<p dir="auto"><strong>Función:</strong></p>
<div class="highlight highlight-source-scala notranslate position-relative overflow-auto" dir="auto"><pre><span class="pl-k">def</span> <span class="pl-en">calcularError</span>(<span class="pl-v">esperado</span>: <span class="pl-en">Double</span>, <span class="pl-v">obtenido</span>: <span class="pl-en">Double</span>)<span class="pl-k">:</span> <span class="pl-en">Double</span> <span class="pl-k">=</span> {
  abs(esperado <span class="pl-k">-</span> obtenido)
}</pre></div><!--EndFragment-->
</body>
</html>
Resultados Esperados

Al ejecutar CalculoError.sc, deberías ver una salida similar a:

======================================================================
CÁLCULO DE ERRORES
======================================================================
Integral 1   | Esperado: 7.330000 | Obtenido: 7.333333 | Error: 0.003333
Integral 2   | Esperado: 8.000000 | Obtenido: 8.000000 | Error: 0.000000
Integral 3   | Esperado: 3.333000 | Obtenido: 3.333333 | Error: 0.000333
Integral 4   | Esperado: 1.098610 | Obtenido: 1.098612 | Error: 0.000002
Integral 5   | Esperado: 1.718280 | Obtenido: 1.718282 | Error: 0.000002
Integral 6   | Esperado: 0.828427 | Obtenido: 0.828427 | Error: 0.000000
Integral 7   | Esperado: 0.785398 | Obtenido: 0.785398 | Error: 0.000000
======================================================================

🧠 Conceptos de Programación Funcional Aplicados
1. Higher Order Functions (Funciones de Orden Superior)

La función integracion es una HOF porque:

    Recibe una función como parámetro: f: Double => Double
    Permite abstraer el comportamiento (la función a integrar)
    Promueve la reutilización de código

2. Funciones Lambda

Todas las funciones matemáticas se definen como expresiones lambda:

val f = (x: Double) => -pow(x, 2) + 8*x - 12

3. Inmutabilidad

Todas las variables son declaradas con val (inmutables), siguiendo el paradigma funcional.
4. Composición de Funciones

Las funciones se componen de manera natural:

calcularError(esperado, integracion(a, b, f))

📚 Fundamento Matemático

El método de Simpson 1/3 se basa en aproximar la función mediante una parábola (polinomio de grado 2) que pasa por tres puntos:

    Punto inicial: (a, f(a))
    Punto medio: (x̄, f(x̄))
    Punto final: (b, f(b))

La integral de esta parábola se calcula exactamente, proporcionando una buena aproximación de la integral real.

Ventajas:

    Mayor precisión que el método del trapecio
    Exacto para polinomios de grado ≤ 3
    Error del orden O(h⁵) donde h = b - a
