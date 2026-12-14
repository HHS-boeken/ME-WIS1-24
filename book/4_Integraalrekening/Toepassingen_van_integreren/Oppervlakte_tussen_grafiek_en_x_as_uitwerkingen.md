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
=\left[\frac{3 x^{2}}{2} + 2 x\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3 \left(3\right)^{2}}{2} + 2 \left(3\right)\right)-\left(\frac{3 \left(1\right)^{2}}{2} + 2 \left(1\right)\right) \\
&=\left(\frac{39}{2}\right)-\left(\frac{7}{2}\right)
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
=\left[\frac{x^{3}}{3} + x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(2\right)^{3}}{3} + \left(2\right)\right)-\left(\frac{\left(0\right)^{3}}{3} + \left(0\right)\right) \\
&=\left(\frac{14}{3}\right)-\left(0\right)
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
=\left[- \frac{x^{2}}{2} + 4 x\right]_{0}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\left(4\right)^{2}}{2} + 4 \left(4\right)\right)-\left(- \frac{\left(0\right)^{2}}{2} + 4 \left(0\right)\right) \\
&=\left(8\right)-\left(0\right)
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

Uit $(x+1)(5-x)=0$ volgen $x=-1$ en $x=5$. Beide factoren zijn niet-negatief op $[-1,5]$. Werk de haakjes weg: $f(x)=-x^2+4x+5$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{-1}^{5}\left((x+1)(5-x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} + 2 x^{2} + 5 x\right]_{-1}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\left(5\right)^{3}}{3} + 2 \left(5\right)^{2} + 5 \left(5\right)\right)-\left(- \frac{\left(-1\right)^{3}}{3} + 2 \left(-1\right)^{2} + 5 \left(-1\right)\right) \\
&=\left(\frac{100}{3}\right)-\left(- \frac{8}{3}\right)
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
=\left[\frac{\left(2 x + 1\right)^{\frac{3}{2}}}{3}\right]_{0}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(2 \left(4\right) + 1\right)^{\frac{3}{2}}}{3}\right)-\left(\frac{\left(2 \left(0\right) + 1\right)^{\frac{3}{2}}}{3}\right) \\
&=\left(9\right)-\left(\frac{1}{3}\right)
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
=\left[\frac{3 \sin{\left(2 x \right)}}{2}\right]_{0}^{\frac{\pi}{4}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3 \sin{\left(2 \left(\frac{\pi}{4}\right) \right)}}{2}\right)-\left(\frac{3 \sin{\left(2 \left(0\right) \right)}}{2}\right) \\
&=\left(\frac{3}{2}\right)-\left(0\right)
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
A=4 \ln{\left(2 \right)} + 3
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
=\left[x + 2 \ln{\left(x \right)}\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\left(4\right) + 2 \ln{\left(\left(4\right) \right)}\right)-\left(\left(1\right) + 2 \ln{\left(\left(1\right) \right)}\right) \\
&=\left(4 \ln{\left(2 \right)} + 4\right)-\left(1\right)
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=4 \ln{\left(2 \right)} + 3
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1h

::::{admonition} Antwoord
:class: important, dropdown

$$
A=4 + 4 \ln{\left(3 \right)}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\dfrac{x^2+4x+3}{x^2}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=3$.

Op $[1,3]$ zijn teller en noemer positief. Herleid de functie tot $f(x)=1+\frac4x+3x^{-2}$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{3}\left(\dfrac{x^2+4x+3}{x^2}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[x + 4 \ln{\left(x \right)} - \frac{3}{x}\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\left(3\right) + 4 \ln{\left(\left(3\right) \right)} - \frac{3}{\left(3\right)}\right)-\left(\left(1\right) + 4 \ln{\left(\left(1\right) \right)} - \frac{3}{\left(1\right)}\right) \\
&=\left(2 + 4 \ln{\left(3 \right)}\right)-\left(-2\right)
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=4 + 4 \ln{\left(3 \right)}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.1i

::::{admonition} Antwoord
:class: important, dropdown

$$
A=- \frac{3}{2} + 4 \ln{\left(2 \right)}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=4-e^{2x}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de y-as, vanaf $x=0$ tot aan het eerste positieve nulpunt van $f$.

Los $4-e^{2x}=0$ op: $e^{2x}=4$, dus $2x=\ln(4)$ en $x=\ln(2)$. De exponentiële functie stijgt, zodat $f(x)\geq0$ tussen $0$ en $\ln(2)$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{\ln{\left(2 \right)}}\left(4-e^{2x}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[4 x - \frac{e^{2 x}}{2}\right]_{0}^{\ln{\left(2 \right)}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(4 \left(\ln{\left(2 \right)}\right) - \frac{e^{2 \left(\ln{\left(2 \right)}\right)}}{2}\right)-\left(4 \left(0\right) - \frac{e^{2 \left(0\right)}}{2}\right) \\
&=\left(-2 + 4 \ln{\left(2 \right)}\right)-\left(- \frac{1}{2}\right)
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- \frac{3}{2} + 4 \ln{\left(2 \right)}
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

De nulpunten zijn $x=1$ en $x=4$. Op $[1,4]$ zijn beide factoren niet-negatief. Herleid tot $f(x)=-x^3+6x^2-9x+4$.

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{1}^{4}\left((x-1)^2(4-x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{4}}{4} + 2 x^{3} - \frac{9 x^{2}}{2} + 4 x\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\left(4\right)^{4}}{4} + 2 \left(4\right)^{3} - \frac{9 \left(4\right)^{2}}{2} + 4 \left(4\right)\right)-\left(- \frac{\left(1\right)^{4}}{4} + 2 \left(1\right)^{3} - \frac{9 \left(1\right)^{2}}{2} + 4 \left(1\right)\right) \\
&=\left(8\right)-\left(\frac{5}{4}\right)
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{0}^{3}\left(-2x-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- x^{2} - x\right]_{0}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \left(3\right)^{2} - \left(3\right)\right)-\left(- \left(0\right)^{2} - \left(0\right)\right)\Big] \\
&=-\Big[\left(-12\right)-\left(0\right)\Big]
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{0}^{2}\left(-x^2-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- \frac{x^{3}}{3} - 2 x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \frac{\left(2\right)^{3}}{3} - 2 \left(2\right)\right)-\left(- \frac{\left(0\right)^{3}}{3} - 2 \left(0\right)\right)\Big] \\
&=-\Big[\left(- \frac{20}{3}\right)-\left(0\right)\Big]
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{1}^{5}\left(x-5\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{2}}{2} - 5 x\right]_{1}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(5\right)^{2}}{2} - 5 \left(5\right)\right)-\left(\frac{\left(1\right)^{2}}{2} - 5 \left(1\right)\right)\Big] \\
&=-\Big[\left(- \frac{25}{2}\right)-\left(- \frac{9}{2}\right)\Big]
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

De nulpunten zijn $x=-2$ en $x=3$. Tussen deze nulpunten is $x+2\geq0$ en $x-3\leq0$. Herleid tot $f(x)=x^2-x-6$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{-2}^{3}\left((x+2)(x-3)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{3}}{3} - \frac{x^{2}}{2} - 6 x\right]_{-2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(3\right)^{3}}{3} - \frac{\left(3\right)^{2}}{2} - 6 \left(3\right)\right)-\left(\frac{\left(-2\right)^{3}}{3} - \frac{\left(-2\right)^{2}}{2} - 6 \left(-2\right)\right)\Big] \\
&=-\Big[\left(- \frac{27}{2}\right)-\left(\frac{22}{3}\right)\Big]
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{0}^{5}\left(-\sqrt{3x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- \frac{2 \left(3 x + 1\right)^{\frac{3}{2}}}{9}\right]_{0}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \frac{2 \left(3 \left(5\right) + 1\right)^{\frac{3}{2}}}{9}\right)-\left(- \frac{2 \left(3 \left(0\right) + 1\right)^{\frac{3}{2}}}{9}\right)\Big] \\
&=-\Big[\left(- \frac{128}{9}\right)-\left(- \frac{2}{9}\right)\Big]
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{0}^{\frac{\pi}{3}}\left(-2\sin(3x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{2 \cos{\left(3 x \right)}}{3}\right]_{0}^{\frac{\pi}{3}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{2 \cos{\left(3 \left(\frac{\pi}{3}\right) \right)}}{3}\right)-\left(\frac{2 \cos{\left(3 \left(0\right) \right)}}{3}\right)\Big] \\
&=-\Big[\left(- \frac{2}{3}\right)-\left(\frac{2}{3}\right)\Big]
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
A=\frac{3 \ln{\left(5 \right)}}{2} + 4
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=-2-\dfrac{3}{2x+1}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$.

Op $[0,2]$ is $2x+1>0$, dus beide termen zijn negatief. Gebruik de omgekeerde kettingregel voor de logaritmische primitieve.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{0}^{2}\left(-2-\dfrac{3}{2x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- 2 x - \frac{3 \ln{\left(2 x + 1 \right)}}{2}\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- 2 \left(2\right) - \frac{3 \ln{\left(2 \left(2\right) + 1 \right)}}{2}\right)-\left(- 2 \left(0\right) - \frac{3 \ln{\left(2 \left(0\right) + 1 \right)}}{2}\right)\Big] \\
&=-\Big[\left(-4 - \frac{3 \ln{\left(5 \right)}}{2}\right)-\left(0\right)\Big]
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{3 \ln{\left(5 \right)}}{2} + 4
$$

:::

::::

<hr style="border:1px solid #9EA700">

## Opgave 3.1.2h

::::{admonition} Antwoord
:class: important, dropdown

$$
A=6 \ln{\left(2 \right)} + 9
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=\dfrac{-2x^2-3x-4}{x^2}
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=4$.

Voor $x\in[1,4]$ is de teller negatief en de noemer positief. Herleid tot $f(x)=-2-3x^{-1}-4x^{-2}$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{1}^{4}\left(\dfrac{-2x^2-3x-4}{x^2}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- 2 x - 3 \ln{\left(x \right)} + \frac{4}{x}\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- 2 \left(4\right) - 3 \ln{\left(\left(4\right) \right)} + \frac{4}{\left(4\right)}\right)-\left(- 2 \left(1\right) - 3 \ln{\left(\left(1\right) \right)} + \frac{4}{\left(1\right)}\right)\Big] \\
&=-\Big[\left(-7 - 6 \ln{\left(2 \right)}\right)-\left(2\right)\Big]
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=6 \ln{\left(2 \right)} + 9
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

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{\frac{\pi}{6}}^{\frac{\pi}{2}}\left(3\cos(2x)-\dfrac32\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- \frac{3 x}{2} + \frac{3 \sin{\left(2 x \right)}}{2}\right]_{\frac{\pi}{6}}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \frac{3 \left(\frac{\pi}{2}\right)}{2} + \frac{3 \sin{\left(2 \left(\frac{\pi}{2}\right) \right)}}{2}\right)-\left(- \frac{3 \left(\frac{\pi}{6}\right)}{2} + \frac{3 \sin{\left(2 \left(\frac{\pi}{6}\right) \right)}}{2}\right)\Big] \\
&=-\Big[\left(- \frac{3 \pi}{4}\right)-\left(- \frac{\pi}{4} + \frac{3 \sqrt{3}}{4}\right)\Big]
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

De nulpunten zijn $x=-1$ en $x=3$. Op $[-1,3]$ geldt $(x+1)^2\geq0$ en $x-3\leq0$. Herleid tot $f(x)=x^3-x^2-5x-3$.

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A=-\int_{-1}^{3}\left((x+1)^2(x-3)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{4}}{4} - \frac{x^{3}}{3} - \frac{5 x^{2}}{2} - 3 x\right]_{-1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(3\right)^{4}}{4} - \frac{\left(3\right)^{3}}{3} - \frac{5 \left(3\right)^{2}}{2} - 3 \left(3\right)\right)-\left(\frac{\left(-1\right)^{4}}{4} - \frac{\left(-1\right)^{3}}{3} - \frac{5 \left(-1\right)^{2}}{2} - 3 \left(-1\right)\right)\Big] \\
&=-\Big[\left(- \frac{81}{4}\right)-\left(\frac{13}{12}\right)\Big]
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

Het nulpunt is $x=2$. Links daarvan is de functie negatief, rechts positief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{0}^{2}\left(x-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{2}}{2} - 2 x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(2\right)^{2}}{2} - 2 \left(2\right)\right)-\left(\frac{\left(0\right)^{2}}{2} - 2 \left(0\right)\right)\Big] \\
&=-\Big[\left(-2\right)-\left(0\right)\Big]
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
=\left[\frac{x^{2}}{2} - 2 x\right]_{2}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(4\right)^{2}}{2} - 2 \left(4\right)\right)-\left(\frac{\left(2\right)^{2}}{2} - 2 \left(2\right)\right) \\
&=\left(0\right)-\left(-2\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=2
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(2\right)+\left(2\right)=4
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

Het nulpunt is $x=3$. Links is de functie positief, rechts negatief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{1}^{3}\left(3-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{2}}{2} + 3 x\right]_{1}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\left(3\right)^{2}}{2} + 3 \left(3\right)\right)-\left(- \frac{\left(1\right)^{2}}{2} + 3 \left(1\right)\right) \\
&=\left(\frac{9}{2}\right)-\left(\frac{5}{2}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=2
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_2=-\int_{3}^{6}\left(3-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- \frac{x^{2}}{2} + 3 x\right]_{3}^{6}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \frac{\left(6\right)^{2}}{2} + 3 \left(6\right)\right)-\left(- \frac{\left(3\right)^{2}}{2} + 3 \left(3\right)\right)\Big] \\
&=-\Big[\left(0\right)-\left(\frac{9}{2}\right)\Big]
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{9}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(2\right)+\left(\frac{9}{2}\right)=\frac{13}{2}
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

Uit $x^2=1$ volgt $x=\pm1$; alleen $x=1$ ligt in $[0,2]$. De functie is eerst negatief en daarna positief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{0}^{1}\left(x^2-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{3}}{3} - x\right]_{0}^{1}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(1\right)^{3}}{3} - \left(1\right)\right)-\left(\frac{\left(0\right)^{3}}{3} - \left(0\right)\right)\Big] \\
&=-\Big[\left(- \frac{2}{3}\right)-\left(0\right)\Big]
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
=\left[\frac{x^{3}}{3} - x\right]_{1}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(2\right)^{3}}{3} - \left(2\right)\right)-\left(\frac{\left(1\right)^{3}}{3} - \left(1\right)\right) \\
&=\left(\frac{2}{3}\right)-\left(- \frac{2}{3}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{4}{3}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(\frac{2}{3}\right)+\left(\frac{4}{3}\right)=2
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

Nulpunten: $x=-1$ en $x=2$. De functie is positief buiten de nulpunten en negatief ertussen. Herleid tot $x^2-x-2$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{-2}^{-1}\left((x+1)(x-2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^{3}}{3} - \frac{x^{2}}{2} - 2 x\right]_{-2}^{-1}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(-1\right)^{3}}{3} - \frac{\left(-1\right)^{2}}{2} - 2 \left(-1\right)\right)-\left(\frac{\left(-2\right)^{3}}{3} - \frac{\left(-2\right)^{2}}{2} - 2 \left(-2\right)\right) \\
&=\left(\frac{7}{6}\right)-\left(- \frac{2}{3}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{11}{6}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_2=-\int_{-1}^{2}\left((x+1)(x-2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{3}}{3} - \frac{x^{2}}{2} - 2 x\right]_{-1}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(2\right)^{3}}{3} - \frac{\left(2\right)^{2}}{2} - 2 \left(2\right)\right)-\left(\frac{\left(-1\right)^{3}}{3} - \frac{\left(-1\right)^{2}}{2} - 2 \left(-1\right)\right)\Big] \\
&=-\Big[\left(- \frac{10}{3}\right)-\left(\frac{7}{6}\right)\Big]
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
=\left[\frac{x^{3}}{3} - \frac{x^{2}}{2} - 2 x\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(3\right)^{3}}{3} - \frac{\left(3\right)^{2}}{2} - 2 \left(3\right)\right)-\left(\frac{\left(2\right)^{3}}{3} - \frac{\left(2\right)^{2}}{2} - 2 \left(2\right)\right) \\
&=\left(- \frac{3}{2}\right)-\left(- \frac{10}{3}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=\frac{11}{6}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2+A_3=\left(\frac{11}{6}\right)+\left(\frac{9}{2}\right)+\left(\frac{11}{6}\right)=\frac{49}{6}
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

Uit $\sqrt{2x+1}=2$ volgt $2x+1=4$, dus $x=\frac32$. De wortelfunctie stijgt, zodat $f$ eerst negatief en vervolgens positief is.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{0}^{\frac{3}{2}}\left(\sqrt{2x+1}-2\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- 2 x + \frac{\left(2 x + 1\right)^{\frac{3}{2}}}{3}\right]_{0}^{\frac{3}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- 2 \left(\frac{3}{2}\right) + \frac{\left(2 \left(\frac{3}{2}\right) + 1\right)^{\frac{3}{2}}}{3}\right)-\left(- 2 \left(0\right) + \frac{\left(2 \left(0\right) + 1\right)^{\frac{3}{2}}}{3}\right)\Big] \\
&=-\Big[\left(- \frac{1}{3}\right)-\left(\frac{1}{3}\right)\Big]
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
=\left[- 2 x + \frac{\left(2 x + 1\right)^{\frac{3}{2}}}{3}\right]_{\frac{3}{2}}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- 2 \left(4\right) + \frac{\left(2 \left(4\right) + 1\right)^{\frac{3}{2}}}{3}\right)-\left(- 2 \left(\frac{3}{2}\right) + \frac{\left(2 \left(\frac{3}{2}\right) + 1\right)^{\frac{3}{2}}}{3}\right) \\
&=\left(1\right)-\left(- \frac{1}{3}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{4}{3}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(\frac{2}{3}\right)+\left(\frac{4}{3}\right)=2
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

Uit $\cos(2x)=0$ volgt binnen het interval $2x=\frac\pi2$, dus $x=\frac\pi4$. De cosinus is eerst positief en daarna negatief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{0}^{\frac{\pi}{4}}\left(\cos(2x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{\sin{\left(2 x \right)}}{2}\right]_{0}^{\frac{\pi}{4}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\sin{\left(2 \left(\frac{\pi}{4}\right) \right)}}{2}\right)-\left(\frac{\sin{\left(2 \left(0\right) \right)}}{2}\right) \\
&=\left(\frac{1}{2}\right)-\left(0\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{1}{2}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_2=-\int_{\frac{\pi}{4}}^{\frac{\pi}{2}}\left(\cos(2x)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{\sin{\left(2 x \right)}}{2}\right]_{\frac{\pi}{4}}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\sin{\left(2 \left(\frac{\pi}{2}\right) \right)}}{2}\right)-\left(\frac{\sin{\left(2 \left(\frac{\pi}{4}\right) \right)}}{2}\right)\Big] \\
&=-\Big[\left(0\right)-\left(\frac{1}{2}\right)\Big]
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{1}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(\frac{1}{2}\right)+\left(\frac{1}{2}\right)=1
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

De nulpunten zijn $-2$, $0$ en $2$. De tekens op de vier deelintervallen zijn achtereenvolgens negatief, positief, negatief en positief. Herleid tot $x^3-4x$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{-3}^{-2}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{4}}{4} - 2 x^{2}\right]_{-3}^{-2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(-2\right)^{4}}{4} - 2 \left(-2\right)^{2}\right)-\left(\frac{\left(-3\right)^{4}}{4} - 2 \left(-3\right)^{2}\right)\Big] \\
&=-\Big[\left(-4\right)-\left(\frac{9}{4}\right)\Big]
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
=\left[\frac{x^{4}}{4} - 2 x^{2}\right]_{-2}^{0}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(0\right)^{4}}{4} - 2 \left(0\right)^{2}\right)-\left(\frac{\left(-2\right)^{4}}{4} - 2 \left(-2\right)^{2}\right) \\
&=\left(0\right)-\left(-4\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=4
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_3=-\int_{0}^{2}\left(x(x-2)(x+2)\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^{4}}{4} - 2 x^{2}\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(\frac{\left(2\right)^{4}}{4} - 2 \left(2\right)^{2}\right)-\left(\frac{\left(0\right)^{4}}{4} - 2 \left(0\right)^{2}\right)\Big] \\
&=-\Big[\left(-4\right)-\left(0\right)\Big]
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
=\left[\frac{x^{4}}{4} - 2 x^{2}\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{\left(3\right)^{4}}{4} - 2 \left(3\right)^{2}\right)-\left(\frac{\left(2\right)^{4}}{4} - 2 \left(2\right)^{2}\right) \\
&=\left(\frac{9}{4}\right)-\left(-4\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_4=\frac{25}{4}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2+A_3+A_4=\left(\frac{25}{4}\right)+\left(4\right)+\left(4\right)+\left(\frac{25}{4}\right)=\frac{41}{2}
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
A=- 6 \ln{\left(2 \right)} + 2 + 6 \ln{\left(3 \right)}
$$

:::{dropdown} Uitwerking

Gegeven is de functie:

$$
f(x)=2-\dfrac{6}{x+1}
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=5$.

Los $2=\frac6{x+1}$ op: $2(x+1)=6$, dus $x=2$. Omdat de noemer positief is en $f$ stijgt op $[0,5]$, is $f$ eerst negatief en daarna positief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{0}^{2}\left(2-\dfrac{6}{x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[2 x - 6 \ln{\left(x + 1 \right)}\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(2 \left(2\right) - 6 \ln{\left(\left(2\right) + 1 \right)}\right)-\left(2 \left(0\right) - 6 \ln{\left(\left(0\right) + 1 \right)}\right)\Big] \\
&=-\Big[\left(4 - 6 \ln{\left(3 \right)}\right)-\left(0\right)\Big]
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=-4 + 6 \ln{\left(3 \right)}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{2}^{5}\left(2-\dfrac{6}{x+1}\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[2 x - 6 \ln{\left(x + 1 \right)}\right]_{2}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(2 \left(5\right) - 6 \ln{\left(\left(5\right) + 1 \right)}\right)-\left(2 \left(2\right) - 6 \ln{\left(\left(2\right) + 1 \right)}\right) \\
&=\left(10 - 6 \ln{\left(6 \right)}\right)-\left(4 - 6 \ln{\left(3 \right)}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=6 - 6 \ln{\left(2 \right)}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(-4 + 6 \ln{\left(3 \right)}\right)+\left(6 - 6 \ln{\left(2 \right)}\right)=- 6 \ln{\left(2 \right)} + 2 + 6 \ln{\left(3 \right)}
$$

Dus de oppervlakte bedraagt:

$$
A=- 6 \ln{\left(2 \right)} + 2 + 6 \ln{\left(3 \right)}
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

Uit $e^{2x}=4$ volgt $x=\ln(2)$. De functie stijgt en wisselt daar van negatief naar positief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_1=-\int_{0}^{\ln{\left(2 \right)}}\left(e^{2x}-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- 4 x + \frac{e^{2 x}}{2}\right]_{0}^{\ln{\left(2 \right)}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- 4 \left(\ln{\left(2 \right)}\right) + \frac{e^{2 \left(\ln{\left(2 \right)}\right)}}{2}\right)-\left(- 4 \left(0\right) + \frac{e^{2 \left(0\right)}}{2}\right)\Big] \\
&=-\Big[\left(2 - 4 \ln{\left(2 \right)}\right)-\left(\frac{1}{2}\right)\Big]
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=- \frac{3}{2} + 4 \ln{\left(2 \right)}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{\ln{\left(2 \right)}}^{\ln{\left(4 \right)}}\left(e^{2x}-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- 4 x + \frac{e^{2 x}}{2}\right]_{\ln{\left(2 \right)}}^{\ln{\left(4 \right)}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- 4 \left(\ln{\left(4 \right)}\right) + \frac{e^{2 \left(\ln{\left(4 \right)}\right)}}{2}\right)-\left(- 4 \left(\ln{\left(2 \right)}\right) + \frac{e^{2 \left(\ln{\left(2 \right)}\right)}}{2}\right) \\
&=\left(8 - 8 \ln{\left(2 \right)}\right)-\left(2 - 4 \ln{\left(2 \right)}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=6 - 4 \ln{\left(2 \right)}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A=A_1+A_2=\left(- \frac{3}{2} + 4 \ln{\left(2 \right)}\right)+\left(6 - 4 \ln{\left(2 \right)}\right)=\frac{9}{2}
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

Uit $\cos(2x)=\frac12$ volgt voor $0\leq2x\leq2\pi$: $2x=\frac\pi3$ of $2x=\frac{5\pi}3$. Dus $x=\frac\pi6$ of $x=\frac{5\pi}6$. De functie is positief, negatief en vervolgens positief.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{0}^{\frac{\pi}{6}}\left(2\cos(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- x + \sin{\left(2 x \right)}\right]_{0}^{\frac{\pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \left(\frac{\pi}{6}\right) + \sin{\left(2 \left(\frac{\pi}{6}\right) \right)}\right)-\left(- \left(0\right) + \sin{\left(2 \left(0\right) \right)}\right) \\
&=\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right)-\left(0\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as (plaats een minteken voor de integraal):

$$
A_2=-\int_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}\left(2\cos(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[- x + \sin{\left(2 x \right)}\right]_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\Big[\left(- \left(\frac{5 \pi}{6}\right) + \sin{\left(2 \left(\frac{5 \pi}{6}\right) \right)}\right)-\left(- \left(\frac{\pi}{6}\right) + \sin{\left(2 \left(\frac{\pi}{6}\right) \right)}\right)\Big] \\
&=-\Big[\left(- \frac{5 \pi}{6} - \frac{\sqrt{3}}{2}\right)-\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right)\Big]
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
=\left[- x + \sin{\left(2 x \right)}\right]_{\frac{5 \pi}{6}}^{\pi}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \left(\pi\right) + \sin{\left(2 \left(\pi\right) \right)}\right)-\left(- \left(\frac{5 \pi}{6}\right) + \sin{\left(2 \left(\frac{5 \pi}{6}\right) \right)}\right) \\
&=\left(- \pi\right)-\left(- \frac{5 \pi}{6} - \frac{\sqrt{3}}{2}\right)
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
