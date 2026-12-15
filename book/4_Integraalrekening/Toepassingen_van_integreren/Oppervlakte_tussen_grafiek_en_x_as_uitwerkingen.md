# 3.1 Uitwerkingen


<hr style="border:2px solid #9EA700">

## Opgave 3.1.1a

::::{admonition} Antwoord
:class: important, dropdown

$$
A=16
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=3x+2
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=3$.

Op $[1,3]$ geldt $3x+2>0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{3}\left(3x+2\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{3x^2}{2}+2x\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3\cdot 3^2}{2}+2\cdot 3\right)-\left(\frac{3\cdot 1^2}{2}+2\cdot 1\right) \\
&=\frac{39}{2}-\frac{7}{2}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=16
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1b

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{14}{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=x^2+1
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$.

Omdat $x^2\geq0$, geldt $f(x)>0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{2}\left(x^2+1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}+x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{2^3}{3}+2\right)-\left(\frac{0^3}{3}+0\right) \\
&=\frac{14}{3}-0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{14}{3}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1c

::::{admonition} Antwoord
:class: important, dropdown

$$
A=8
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=4-x
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=4$.

Voor $0\leq x\leq4$ geldt $4-x\geq0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{4}\left(4-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-\frac{x^2}{2}+4x\right]_{0}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{4^2}{2}+4\cdot 4\right)-\left(-\frac{0^2}{2}+4\cdot 0\right) \\
&=8-0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=8
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1d

::::{admonition} Antwoord
:class: important, dropdown

$$
A=36
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=(x+1)(5-x)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
(x+1)(5-x)&=0 \\
x+1=0&\vee 5-x=0 \\
x=-1&\vee x=5
\end{align*}
$$

Op het interval $[-1,5]$ ligt de grafiek boven de x-as (of op de x-as).

Herleid de functie:

$$
f(x)=(x+1)(5-x)=-x^2+4x+5
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{-1}^{5}\left((x+1)(5-x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-\frac{x^3}{3}+2x^2+5x\right]_{-1}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{5^3}{3}+2\cdot 5^2+5\cdot 5\right)-\left(-\frac{(-1)^3}{3}+2\cdot (-1)^2+5\cdot (-1)\right) \\
&=\frac{100}{3}+\frac{8}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=36
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1e

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{26}{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\sqrt{2x+1}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=4$.

De wortel is positief op $[0,4]$. Schrijf $f(x)=(2x+1)^{1/2}$ en gebruik de omgekeerde kettingregel.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{4}\left(\sqrt{2x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{(2x+1)^{\frac{3}{2}}}{3}\right]_{0}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\frac{(2\cdot 4+1)^{\frac{3}{2}}}{3}-\frac{(2\cdot 0+1)^{\frac{3}{2}}}{3} \\
&=9-\frac{1}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{26}{3}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1f

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{3}{2}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=3\cos(2x)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\dfrac{\pi}{4}$.

Voor $0\leq 2x\leq\frac{\pi}{2}$ is de cosinus niet-negatief. Gebruik de omgekeerde kettingregel.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{\frac{\pi}{4}}\left(3\cos(2x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{3\sin(2x)}{2}\right]_{0}^{\frac{\pi}{4}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\frac{3\sin(2\cdot \frac{\pi}{4})}{2}-\frac{3\sin(2\cdot 0)}{2} \\
&=\frac{3}{2}-0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{3}{2}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1g

::::{admonition} Antwoord
:class: important, dropdown

$$
A=4 \ln(2) + 3
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=1+\dfrac{2}{x}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=4$.

Voor $x\in[1,4]$ zijn beide termen positief. Gebruik voor $1/x$ de primitieve $\ln|x|$; op dit interval is $x>0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{4}\left(1+\dfrac{2}{x}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[x+2\ln(x)\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(4+2\ln(4)\right)-\left(1+2\ln(1)\right) \\
&=4+4 \ln(2)-1
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=4 \ln(2) + 3
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1h

::::{admonition} Antwoord
:class: important, dropdown

$$
A=4 + 4 \ln(3)
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\dfrac{x^2+4x+3}{x^2}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=3$.

Herleid de functie:

$$
f(x)=\frac{x^2+4x+3}{x^2}=1+\frac{4}{x}+\frac{3}{x^2}
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{3}\left(\dfrac{x^2+4x+3}{x^2}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[x+4\ln(x)-\frac{3}{x}\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(3+4\ln(3)-\frac{3}{3}\right)-\left(1+4\ln(1)-\frac{3}{1}\right) \\
&=2+4 \ln(3)+2
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=4 + 4 \ln(3)
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1i

::::{admonition} Antwoord
:class: important, dropdown

$$
A=- \frac{3}{2} + 4 \ln(2)
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=4-e^{2x}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de y-as, vanaf $x=0$ tot aan het eerste positieve nulpunt van $f$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
4-e^{2x}&=0 \\
e^{2x}&=4 \\
2x&=\ln(4) \\
x&=\frac{1}{2}\ln(4) \\
x&=\ln(2)
\end{align*}
$$

Op het interval $[0,\ln(2)]$ ligt de grafiek boven de x-as (of op de x-as).

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{\ln(2)}\left(4-e^{2x}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[4x-\frac{e^{2x}}{2}\right]_{0}^{\ln(2)}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(4\cdot \ln(2)-\frac{e^{2\cdot \ln(2)}}{2}\right)-\left(4\cdot 0-\frac{e^{2\cdot 0}}{2}\right) \\
&=-2+4 \ln(2)+\frac{1}{2}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- \frac{3}{2} + 4 \ln(2)
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1j

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{27}{4}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=(x-1)^2(4-x)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
(x-1)^2(4-x)&=0 \\
x-1=0&\vee 4-x=0 \\
x=1&\vee x=4
\end{align*}
$$

Op het interval $[1,4]$ ligt de grafiek boven de x-as (of op de x-as).

Herleid de functie:

$$
f(x)=(x-1)^2(4-x)=-x^3+6x^2-9x+4
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{4}\left((x-1)^2(4-x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-\frac{x^4}{4}+2x^3-\frac{9x^2}{2}+4x\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{4^4}{4}+2\cdot 4^3-\frac{9\cdot 4^2}{2}+4\cdot 4\right)-\left(-\frac{1^4}{4}+2\cdot 1^3-\frac{9\cdot 1^2}{2}+4\cdot 1\right) \\
&=8-\frac{5}{4}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{27}{4}
$$

:::

::::

<hr style="border:2px solid #9EA700">

## Opgave 3.1.2a

::::{admonition} Antwoord
:class: important, dropdown

$$
A=12
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-2x-1
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$.

Op $[0,3]$ geldt $-2x-1<0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{3}\left(-2x-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-x^2-x\right]_{0}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-3^2-3\right)+\left(-0^2-0\right) \\
&=12+0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=12
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2b

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{20}{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-x^2-2
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$.

Omdat $x^2\geq0$, is $-x^2-2<0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{2}\left(-x^2-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-\frac{x^3}{3}-2x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{2^3}{3}-2\cdot 2\right)+\left(-\frac{0^3}{3}-2\cdot 0\right) \\
&=\frac{20}{3}+0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{20}{3}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2c

::::{admonition} Antwoord
:class: important, dropdown

$$
A=8
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=x-5
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=5$.

Voor $1\leq x\leq5$ geldt $x-5\leq0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{1}^{5}\left(x-5\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^2}{2}-5x\right]_{1}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{5^2}{2}-5\cdot 5\right)+\left(\frac{1^2}{2}-5\cdot 1\right) \\
&=\frac{25}{2}-\frac{9}{2}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=8
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2d

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{125}{6}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=(x+2)(x-3)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
(x+2)(x-3)&=0 \\
x+2=0&\vee x-3=0 \\
x=-2&\vee x=3
\end{align*}
$$

Op het interval $[-2,3]$ ligt de grafiek onder de x-as (of op de x-as).

Herleid de functie:

$$
f(x)=(x+2)(x-3)=x^2-x-6
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{-2}^{3}\left((x+2)(x-3)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^3}{3}-\frac{x^2}{2}-6x\right]_{-2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{3^3}{3}-\frac{3^2}{2}-6\cdot 3\right)+\left(\frac{(-2)^3}{3}-\frac{(-2)^2}{2}-6\cdot (-2)\right) \\
&=\frac{27}{2}+\frac{22}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{125}{6}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2e

::::{admonition} Antwoord
:class: important, dropdown

$$
A=14
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-\sqrt{3x+1}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=5$.

De wortel is positief op $[0,5]$; door het minteken is $f(x)<0$. Gebruik de omgekeerde kettingregel.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{5}\left(-\sqrt{3x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-\frac{2(3x+1)^{\frac{3}{2}}}{9}\right]_{0}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{2(3\cdot 5+1)^{\frac{3}{2}}}{9}\right)+\left(-\frac{2(3\cdot 0+1)^{\frac{3}{2}}}{9}\right) \\
&=\frac{128}{9}-\frac{2}{9}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=14
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2f

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{4}{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-2\sin(3x)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\dfrac{\pi}{3}$.

Voor $0\leq3x\leq\pi$ geldt $\sin(3x)\geq0$, dus $f(x)\leq0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{\frac{\pi}{3}}\left(-2\sin(3x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{2\cos(3x)}{3}\right]_{0}^{\frac{\pi}{3}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\frac{2\cos(3\cdot \frac{\pi}{3})}{3}+\frac{2\cos(3\cdot 0)}{3} \\
&=\frac{2}{3}+\frac{2}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{4}{3}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2g

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{3 \ln(5)}{2} + 4
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-2-\dfrac{3}{2x+1}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$.

Op $[0,2]$ is $2x+1>0$, dus beide termen zijn negatief. Gebruik de omgekeerde kettingregel voor de logaritmische primitieve.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{2}\left(-2-\dfrac{3}{2x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-2x-\frac{3\ln(2x+1)}{2}\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-2\cdot 2-\frac{3\ln(2\cdot 2+1)}{2}\right)+\left(-2\cdot 0-\frac{3\ln(2\cdot 0+1)}{2}\right) \\
&=4+\frac{3 \ln(5)}{2}+0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{3 \ln(5)}{2} + 4
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2h

::::{admonition} Antwoord
:class: important, dropdown

$$
A=6 \ln(2) + 9
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\dfrac{-2x^2-3x-4}{x^2}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=4$.

Herleid de functie:

$$
f(x)=\frac{-2x^2-3x-4}{x^2}=-2-\frac{3}{x}-\frac{4}{x^2}
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{1}^{4}\left(\dfrac{-2x^2-3x-4}{x^2}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-2x-3\ln(x)+\frac{4}{x}\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-2\cdot 4-3\ln(4)+\frac{4}{4}\right)+\left(-2\cdot 1-3\ln(1)+\frac{4}{1}\right) \\
&=7+6 \ln(2)+2
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=6 \ln(2) + 9
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2i

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{3 \sqrt{3}}{4} + \frac{\pi}{2}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=3\cos(2x)-\dfrac32
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=\dfrac{\pi}{6}$ en $x=\dfrac{\pi}{2}$.

Voor $\frac{\pi}{3}\leq2x\leq\pi$ geldt $\cos(2x)\leq\frac12$, dus $f(x)\leq0$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{\frac{\pi}{6}}^{\frac{\pi}{2}}\left(3\cos(2x)-\dfrac32\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-\frac{3x}{2}+\frac{3\sin(2x)}{2}\right]_{\frac{\pi}{6}}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{3\cdot \frac{\pi}{2}}{2}+\frac{3\sin(2\cdot \frac{\pi}{2})}{2}\right)+\left(-\frac{3\cdot \frac{\pi}{6}}{2}+\frac{3\sin(2\cdot \frac{\pi}{6})}{2}\right) \\
&=\frac{3 \pi}{4}-\frac{\pi}{4}+\frac{3 \sqrt{3}}{4}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{3 \sqrt{3}}{4} + \frac{\pi}{2}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2j

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{64}{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=(x+1)^2(x-3)
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
(x+1)^2(x-3)&=0 \\
x+1=0&\vee x-3=0 \\
x=-1&\vee x=3
\end{align*}
$$

Op het interval $[-1,3]$ ligt de grafiek onder de x-as (of op de x-as).

Herleid de functie:

$$
f(x)=(x+1)^2(x-3)=x^3-x^2-5x-3
$$

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{-1}^{3}\left((x+1)^2(x-3)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^4}{4}-\frac{x^3}{3}-\frac{5x^2}{2}-3x\right]_{-1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{3^4}{4}-\frac{3^3}{3}-\frac{5\cdot 3^2}{2}-3\cdot 3\right)+\left(\frac{(-1)^4}{4}-\frac{(-1)^3}{3}-\frac{5\cdot (-1)^2}{2}-3\cdot (-1)\right) \\
&=\frac{81}{4}+\frac{13}{12}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{64}{3}
$$

:::

::::

<hr style="border:2px solid #9EA700">

## Opgave 3.1.3a

::::{admonition} Antwoord
:class: important, dropdown

$$
A=4
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=x-2
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=4$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
x-2&=0 \\
x&=2
\end{align*}
$$

Splits het interval bij $x=2$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{2}\left(x-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^2}{2}-2x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{2^2}{2}-2\cdot 2\right)+\left(\frac{0^2}{2}-2\cdot 0\right) \\
&=2+0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=2
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{2}^{4}\left(x-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^2}{2}-2x\right]_{2}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{4^2}{2}-2\cdot 4\right)-\left(\frac{2^2}{2}-2\cdot 2\right) \\
&=0+2
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=2
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=2+2=4
$$

Dus de oppervlakte bedraagt:

$$
A=4
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3b

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{13}{2}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=3-x
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=6$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
3-x&=0 \\
x&=3
\end{align*}
$$

Splits het interval bij $x=3$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{1}^{3}\left(3-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-\frac{x^2}{2}+3x\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{3^2}{2}+3\cdot 3\right)-\left(-\frac{1^2}{2}+3\cdot 1\right) \\
&=\frac{9}{2}-\frac{5}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=2
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{3}^{6}\left(3-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-\frac{x^2}{2}+3x\right]_{3}^{6}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{6^2}{2}+3\cdot 6\right)+\left(-\frac{3^2}{2}+3\cdot 3\right) \\
&=-0+\frac{9}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{9}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=2+\frac{9}{2}=\frac{13}{2}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{13}{2}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3c

::::{admonition} Antwoord
:class: important, dropdown

$$
A=2
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=x^2-1
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
x^2-1&=0 \\
x^2&=1 \\
x=-1&\vee x=1
\end{align*}
$$

Alleen $x=1$ ligt binnen het gegeven interval.

Splits het interval bij $x=1$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{1}\left(x^2-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^3}{3}-x\right]_{0}^{1}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{1^3}{3}-1\right)+\left(\frac{0^3}{3}-0\right) \\
&=\frac{2}{3}+0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{2}{3}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{1}^{2}\left(x^2-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-x\right]_{1}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{2^3}{3}-2\right)-\left(\frac{1^3}{3}-1\right) \\
&=\frac{2}{3}+\frac{2}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{4}{3}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\frac{2}{3}+\frac{4}{3}=2
$$

Dus de oppervlakte bedraagt:

$$
A=2
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3d

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{49}{6}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=(x+1)(x-2)
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=-2$ en $x=3$.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
(x+1)(x-2)&=0 \\
x+1=0&\vee x-2=0 \\
x=-1&\vee x=2
\end{align*}
$$

Splits het interval bij $x=-1$ en $x=2$.

Herleid de functie:

$$
f(x)=(x+1)(x-2)=x^2-x-2
$$

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{-2}^{-1}\left((x+1)(x-2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-\frac{x^2}{2}-2x\right]_{-2}^{-1}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{(-1)^3}{3}-\frac{(-1)^2}{2}-2\cdot (-1)\right)-\left(\frac{(-2)^3}{3}-\frac{(-2)^2}{2}-2\cdot (-2)\right) \\
&=\frac{7}{6}+\frac{2}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{11}{6}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{-1}^{2}\left((x+1)(x-2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^3}{3}-\frac{x^2}{2}-2x\right]_{-1}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{2^3}{3}-\frac{2^2}{2}-2\cdot 2\right)+\left(\frac{(-1)^3}{3}-\frac{(-1)^2}{2}-2\cdot (-1)\right) \\
&=\frac{10}{3}+\frac{7}{6}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{9}{2}
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_3=\int_{2}^{3}\left((x+1)(x-2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-\frac{x^2}{2}-2x\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3^3}{3}-\frac{3^2}{2}-2\cdot 3\right)-\left(\frac{2^3}{3}-\frac{2^2}{2}-2\cdot 2\right) \\
&=-\frac{3}{2}+\frac{10}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=\frac{11}{6}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2+A_3=\frac{11}{6}+\frac{9}{2}+\frac{11}{6}=\frac{49}{6}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{49}{6}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3e

::::{admonition} Antwoord
:class: important, dropdown

$$
A=2
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\sqrt{2x+1}-2
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=4$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
\sqrt{2x+1}-2&=0 \\
\sqrt{2x+1}&=2 \\
2x+1&=4 \\
2x&=3 \\
x&=\frac{3}{2}
\end{align*}
$$

Splits het interval bij $x=\frac{3}{2}$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{\frac{3}{2}}\left(\sqrt{2x+1}-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-2x+\frac{(2x+1)^{\frac{3}{2}}}{3}\right]_{0}^{\frac{3}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-2\cdot \frac{3}{2}+\frac{(2\cdot \frac{3}{2}+1)^{\frac{3}{2}}}{3}\right)+\left(-2\cdot 0+\frac{(2\cdot 0+1)^{\frac{3}{2}}}{3}\right) \\
&=\frac{1}{3}+\frac{1}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{2}{3}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{\frac{3}{2}}^{4}\left(\sqrt{2x+1}-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-2x+\frac{(2x+1)^{\frac{3}{2}}}{3}\right]_{\frac{3}{2}}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-2\cdot 4+\frac{(2\cdot 4+1)^{\frac{3}{2}}}{3}\right)-\left(-2\cdot \frac{3}{2}+\frac{(2\cdot \frac{3}{2}+1)^{\frac{3}{2}}}{3}\right) \\
&=1+\frac{1}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{4}{3}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\frac{2}{3}+\frac{4}{3}=2
$$

Dus de oppervlakte bedraagt:

$$
A=2
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3f

::::{admonition} Antwoord
:class: important, dropdown

$$
A=1
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\cos(2x)
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\dfrac{\pi}{2}$.

Bepaal het snijpunt met de x-as binnen het gegeven interval:

$$
\begin{align*}
f(x)&=0 \\
\cos(2x)&=0 \\
2x&=\frac{\pi}{2} \\
x&=\frac{\pi}{4}
\end{align*}
$$

Splits het interval bij $x=\frac{\pi}{4}$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{0}^{\frac{\pi}{4}}\left(\cos(2x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{\sin(2x)}{2}\right]_{0}^{\frac{\pi}{4}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\frac{\sin(2\cdot \frac{\pi}{4})}{2}-\frac{\sin(2\cdot 0)}{2} \\
&=\frac{1}{2}-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{1}{2}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{\frac{\pi}{4}}^{\frac{\pi}{2}}\left(\cos(2x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{\sin(2x)}{2}\right]_{\frac{\pi}{4}}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\frac{\sin(2\cdot \frac{\pi}{2})}{2}+\frac{\sin(2\cdot \frac{\pi}{4})}{2} \\
&=-0+\frac{1}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{1}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\frac{1}{2}+\frac{1}{2}=1
$$

Dus de oppervlakte bedraagt:

$$
A=1
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3g

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{41}{2}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=x(x-2)(x+2)
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=-3$ en $x=3$.

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x)&=0 \\
x(x-2)(x+2)&=0 \\
x=0\ \vee\ x-2=0&\vee x+2=0 \\
x=-2\ \vee\ x=0&\vee x=2
\end{align*}
$$

Splits het interval bij $x=-2$, $x=0$ en $x=2$.

Herleid de functie:

$$
f(x)=x(x-2)(x+2)=x^3-4x
$$

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{-3}^{-2}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^4}{4}-2x^2\right]_{-3}^{-2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{(-2)^4}{4}-2\cdot (-2)^2\right)+\left(\frac{(-3)^4}{4}-2\cdot (-3)^2\right) \\
&=4+\frac{9}{4}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{25}{4}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{-2}^{0}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^4}{4}-2x^2\right]_{-2}^{0}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{0^4}{4}-2\cdot 0^2\right)-\left(\frac{(-2)^4}{4}-2\cdot (-2)^2\right) \\
&=0+4
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=4
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_3=-\int_{0}^{2}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^4}{4}-2x^2\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{2^4}{4}-2\cdot 2^2\right)+\left(\frac{0^4}{4}-2\cdot 0^2\right) \\
&=4+0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=4
$$

Stel de integraal op voor deeloppervlakte $A_4$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_4=\int_{2}^{3}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^4}{4}-2x^2\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3^4}{4}-2\cdot 3^2\right)-\left(\frac{2^4}{4}-2\cdot 2^2\right) \\
&=\frac{9}{4}+4
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_4=\frac{25}{4}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2+A_3+A_4=\frac{25}{4}+4+4+\frac{25}{4}=\frac{41}{2}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{41}{2}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3h

::::{admonition} Antwoord
:class: important, dropdown

$$
A=- 6 \ln(2) + 2 + 6 \ln(3)
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=2-\dfrac{6}{x+1}
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=5$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
2-\frac{6}{x+1}&=0 \\
2&=\frac{6}{x+1} \\
2(x+1)&=6 \\
x+1&=3 \\
x&=2
\end{align*}
$$

Splits het interval bij $x=2$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{2}\left(2-\dfrac{6}{x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[2x-6\ln(x+1)\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(2\cdot 2-6\ln(2+1)\right)+\left(2\cdot 0-6\ln(0+1)\right) \\
&=-4+6 \ln(3)+0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=-4 + 6 \ln(3)
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{2}^{5}\left(2-\dfrac{6}{x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[2x-6\ln(x+1)\right]_{2}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(2\cdot 5-6\ln(5+1)\right)-\left(2\cdot 2-6\ln(2+1)\right) \\
&=10-6 \ln(6)-4+6 \ln(3)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=6 - 6 \ln(2)
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(-4 + 6 \ln(3)\right)+\left(6 - 6 \ln(2)\right)=- 6 \ln(2) + 2 + 6 \ln(3)
$$

Dus de oppervlakte bedraagt:

$$
A=- 6 \ln(2) + 2 + 6 \ln(3)
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3i

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{9}{2}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=e^{2x}-4
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\ln(4)$.

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x)&=0 \\
e^{2x}-4&=0 \\
e^{2x}&=4 \\
2x&=\ln(4) \\
x&=\frac{1}{2}\ln(4) \\
x&=\ln(2)
\end{align*}
$$

Splits het interval bij $x=\ln(2)$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{\ln(2)}\left(e^{2x}-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-4x+\frac{e^{2x}}{2}\right]_{0}^{\ln(2)}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-4\cdot \ln(2)+\frac{e^{2\cdot \ln(2)}}{2}\right)+\left(-4\cdot 0+\frac{e^{2\cdot 0}}{2}\right) \\
&=-2+4 \ln(2)+\frac{1}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=- \frac{3}{2} + 4 \ln(2)
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{\ln(2)}^{\ln(4)}\left(e^{2x}-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-4x+\frac{e^{2x}}{2}\right]_{\ln(2)}^{\ln(4)}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-4\cdot \ln(4)+\frac{e^{2\cdot \ln(4)}}{2}\right)-\left(-4\cdot \ln(2)+\frac{e^{2\cdot \ln(2)}}{2}\right) \\
&=8-8 \ln(2)-2+4 \ln(2)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=6 - 4 \ln(2)
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(- \frac{3}{2} + 4 \ln(2)\right)+\left(6 - 4 \ln(2)\right)=\frac{9}{2}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{9}{2}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.3j

::::{admonition} Antwoord
:class: important, dropdown

$$
A=\frac{\pi}{3} + 2 \sqrt{3}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=2\cos(2x)-1
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\pi$.

Bepaal de snijpunten met de x-as binnen het gegeven interval:

$$
\begin{align*}
f(x)&=0 \\
2\cos(2x)-1&=0 \\
2\cos(2x)&=1 \\
\cos(2x)&=\frac{1}{2} \\
2x=\frac{\pi}{3}&\vee 2x=\frac{5\pi}{3} \\
x=\frac{\pi}{6}&\vee x=\frac{5\pi}{6}
\end{align*}
$$

Splits het interval bij $x=\frac{\pi}{6}$ en $x=\frac{5 \pi}{6}$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{0}^{\frac{\pi}{6}}\left(2\cos(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-x+\sin(2x)\right]_{0}^{\frac{\pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{\pi}{6}+\sin(2\cdot \frac{\pi}{6})\right)-\left(-0+\sin(2\cdot 0)\right) \\
&=\frac{\sqrt{3}}{2}-\frac{\pi}{6}-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}\left(2\cos(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-x+\sin(2x)\right]_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{5 \pi}{6}+\sin(2\cdot \frac{5 \pi}{6})\right)+\left(-\frac{\pi}{6}+\sin(2\cdot \frac{\pi}{6})\right) \\
&=\frac{5 \pi}{6}+\frac{\sqrt{3}}{2}+\frac{\sqrt{3}}{2}-\frac{\pi}{6}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\sqrt{3} + \frac{2 \pi}{3}
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_3=\int_{\frac{5 \pi}{6}}^{\pi}\left(2\cos(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-x+\sin(2x)\right]_{\frac{5 \pi}{6}}^{\pi}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\pi+\sin(2\cdot \pi)\right)-\left(-\frac{5 \pi}{6}+\sin(2\cdot \frac{5 \pi}{6})\right) \\
&=-\pi+\frac{5 \pi}{6}+\frac{\sqrt{3}}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2+A_3=\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right)+\left(\sqrt{3} + \frac{2 \pi}{3}\right)+\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right)=\frac{\pi}{3} + 2 \sqrt{3}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{\pi}{3} + 2 \sqrt{3}
$$

:::

::::
