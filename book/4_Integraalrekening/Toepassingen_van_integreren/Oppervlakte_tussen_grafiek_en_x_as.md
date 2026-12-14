# 3.1 Oppervlakte tussen een grafiek en de x-as

::::{admonition} Theorie
:class: tip, dropdown open

Met behulp van een bepaalde integraal kunnen we de oppervlakte berekenen van een gebied dat wordt begrensd door de grafiek van een functie $f(x)$, de x-as en de verticale lijnen $x=a$ en $x=b$, waarbij $a<b$. We gaan uit van functies die continu zijn op het interval $[a,b]$.

Een bepaalde integraal kan positief, negatief of nul zijn. Een oppervlakte is daarentegen altijd groter dan of gelijk aan nul. Bij het berekenen van een oppervlakte moeten we daarom rekening houden met de ligging van de grafiek ten opzichte van de x-as.

**Het berekenen van een bepaalde integraal**

Om een bepaalde integraal exact te berekenen, bepalen we eerst een primitieve functie $F(x)$ van de functie $f(x)$.

Voor de primitieve functie geldt:

$$
\dfrac{\dd F}{\dd x}=f(x)
$$

Met behulp van de hoofdstelling van de integraalrekening kunnen we de bepaalde integraal berekenen:

$$
\boxed{\int_a^b f(x)\,\dd x=\left[F(x)\right]_a^b=F(b)-F(a)}
$$

We plaatsen de primitieve functie tussen rechte haken (blokhaken), met rechtsonder de ondergrens $a$ en rechtsboven de bovengrens $b$. We vullen eerst de bovengrens in en trekken daarvan de functiewaarde bij de ondergrens af.

De integratieconstante $C$ hoeven we niet mee te nemen, omdat deze bij het aftrekken wegvalt:

$$
\begin{align*}
\left[F(x)+C\right]_a^b&=(F(b)+C)-(F(a)+C)\\
&=F(b)-F(a)
\end{align*}
$$

**Let op:** plaats bij het invullen van de grenzen de volledige functiewaarden tussen ronde haakjes, zodat bij het aftrekken alle termen worden meegenomen.

<hr style="border:1px solid #9EA700">

**Oppervlakte boven de x-as**

Wanneer de grafiek op het interval $[a,b]$ volledig boven of op de x-as ligt, geldt $f(x)\geq0$.

![Grafiek boven de x-as met ingekleurde oppervlakte tussen a en b.](afbeeldingen/oppervlakte_boven_x_as.png)


De bepaalde integraal is in dit geval gelijk aan de oppervlakte van het gebied:

$$
\boxed{A=\int_a^b f(x)\,\dd x}
$$

Met behulp van de primitieve functie berekenen we de oppervlakte:

$$
\begin{align*}
A&=\int_a^b f(x)\,\dd x\\
&=\left[F(x)\right]_a^b\\
&=F(b)-F(a)
\end{align*}
$$

<hr style="border:1px solid #9EA700">

**Oppervlakte onder de x-as**

Wanneer de grafiek op het interval $[a,b]$ volledig onder of op de x-as ligt, geldt $f(x)\leq0$.

![Grafiek onder de x-as met ingekleurde oppervlakte tussen a en b.](afbeeldingen/oppervlakte_onder_x_as.png)


De bepaalde integraal is in dit geval kleiner dan of gelijk aan nul. Omdat een oppervlakte niet negatief kan zijn, plaatsen we een minteken voor de integraal:

$$
\boxed{A=-\int_a^b f(x)\,\dd x}
$$

Met behulp van de primitieve functie berekenen we de oppervlakte:

$$
\begin{align*}
A&=-\int_a^b f(x)\,\dd x\\
&=-\left[F(x)\right]_a^b\\
&=-\left(F(b)-F(a)\right)\\
&=F(a)-F(b)
\end{align*}
$$

<hr style="border:1px solid #9EA700">

**Oppervlakte boven en onder de x-as**

Wanneer de grafiek op het interval $[a,b]$ zowel boven als onder de x-as ligt, is de bepaalde integraal van $f$ over het volledige interval niet gelijk aan de totale oppervlakte. Positieve en negatieve bijdragen kunnen elkaar namelijk geheel of gedeeltelijk opheffen.

![Grafiek snijdt de x-as bij c. Twee ingekleurde deelgebieden.](afbeeldingen/oppervlakte_boven_en_onder_x_as.png)


We bepalen de nulpunten door de vergelijking $f(x)=0$ op te lossen. Vervolgens splitsen we het interval op bij de nulpunten waar de functie van teken verandert.

In de figuur snijdt de grafiek de x-as bij $x=c$. Er ontstaan twee deelgebieden met oppervlakten $A_1$ en $A_2$.

Voor de oppervlakte boven de x-as geldt:

$$
A_1=\int_a^c f(x)\,\dd x
$$

Voor de oppervlakte onder de x-as geldt:

$$
A_2=-\int_c^b f(x)\,\dd x
$$

De totale oppervlakte is de som van beide oppervlakten:

$$
\boxed{A=A_1+A_2=\int_a^c f(x)\,\dd x-\int_c^b f(x)\,\dd x}
$$

Met behulp van de primitieve functie berekenen we de totale oppervlakte:

$$
\begin{align*}
A&=\int_a^c f(x)\,\dd x-\int_c^b f(x)\,\dd x\\
&=\left[F(x)\right]_a^c-\left[F(x)\right]_c^b\\
&=\left(F(c)-F(a)\right)-\left(F(b)-F(c)\right)
\end{align*}
$$

Wanneer de grafiek de x-as meerdere keren snijdt, passen we dezelfde werkwijze toe op meerdere deelintervallen. Ligt de grafiek eerst onder en daarna boven de x-as, dan komt het minteken bij de eerste integraal.

**Overzicht oppervlakteberekeningen**

| Ligging van de grafiek | Oppervlakte |
| --- | --- |
| Boven de x-as | $A=\displaystyle\int_a^b f(x)\,\dd x$ |
| Onder de x-as | $A=-\displaystyle\int_a^b f(x)\,\dd x$ |
| Eerst boven en daarna onder de x-as (zoals in de figuur) | $A=\displaystyle\int_a^c f(x)\,\dd x-\int_c^b f(x)\,\dd x$ |

**Stappenplan voor het berekenen van een oppervlakte**

1. Bepaal de integratiegrenzen als deze niet gegeven zijn.
2. Bepaal de ligging van de grafiek ten opzichte van de x-as.
3. Bepaal indien nodig de nulpunten en splits het interval op in deelintervallen.
4. Stel de integraal of integralen op.
5. Bepaal de primitieve functie.
6. Vul de integratiegrenzen in en bereken de afzonderlijke oppervlakten.
7. Bereken de totale oppervlakte.

**Let op:** de oppervlakte is altijd groter dan of gelijk aan nul, ongeacht de ligging van de grafiek ten opzichte van de x-as.

::::

## 3.1.1 Oppervlakte boven de x-as

::::{admonition} Voorbeeld 1
:class: dropdown

Gegeven is de functie:

$$
f(x)=2x+1
$$

Bereken exact de oppervlakte, $A$ van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$.

![Grafiek bij voorbeeld 1 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_voorbeeld_1.png)

<!-- Voor $0\leq x\leq 3$ geldt $2x+1\geq 0$. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{3}\left(2x+1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[x^{2} + x\right]_{0}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left( 3^2 + 3 \right)- \left( 0^2 + 0 \right) \\
&=12 - 0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=12
$$

::::

::::{admonition} Oefening 1
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=5x-x^2
$$

Bereken exact de oppervlakte, $A$ van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

![Grafiek bij oefening 1 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_1.png)


:::{dropdown} Uitwerking

<!-- Los $5x-x^2=x(5-x)=0$ op. De nulpunten zijn $x=0$ en $x=5$. Tussen deze nulpunten zijn beide factoren niet-negatief, dus $f(x)\geq 0$. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{5}\left(5x-x^2\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} + \frac{5 x^{2}}{2}\right]_{0}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{5^3}{3} + \frac{5 \cdot 5^2 }{2}\right)-\left(- \frac{ 0^3}{3} + \frac{5 \cdot 0^2 }{2}\right) \\
&= \frac{125}{6} - 0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{125}{6}
$$

:::

::::

::::{admonition} Oefening 2
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=2\cos(x)-1
$$

Bereken exact de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de y-as. 

<!-- vanaf $x=0$ tot aan het eerste positieve nulpunt van $f$. -->

![Grafiek bij oefening 2 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_2.png)


:::{dropdown} Uitwerking

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x) &= 0 \\
2\cos(x)-1 &= 0 \\
2\cos(x) &= 1 \\
\cos(x) &= \frac{1}{2}\\
x&= \frac{1}{3}\pi
\end{align*}
$$

<!-- Uit $2\cos(x)-1=0$ volgt $\cos(x)=\frac12$. Het eerste positieve nulpunt is $x=\frac{\pi}{3}$. Op $[0,\frac{\pi}{3}]$ geldt $\cos(x)\geq\frac12$. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A=\int_{0}^{\frac{\pi}{3}}\left(2\cos(x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[- x + 2 \sin{\left(x \right)}\right]_{0}^{\frac{\pi}{3}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\pi}{3} + 2 \sin{\left( \frac{\pi}{3} \right)}\right)- \left(- 0 + 2 \sin(0) \right) \\
&=\left(- \frac{\pi}{3} + \sqrt{3}\right) - 0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- \frac{\pi}{3} + \sqrt{3}
$$

:::
::::

<hr style="border:1px solid #9EA700">

## 3.1.2 Oppervlakte onder de x-as

::::{admonition} Voorbeeld 2
:class: dropdown

Gegeven is de functie:

$$
f(x)=x-4
$$

Bereken exact de oppervlakte, $A$ van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$.

![Grafiek bij voorbeeld 2 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_voorbeeld_2.png)

<!-- Op $[0,3]$ geldt $x-4<0$. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{3}\left(x-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^2}{2}-4x\right]_{0}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{3^2}{2}-4\cdot3\right)+\left(\frac{0^2}{2}-4\cdot0\right) \\
&=\frac{15}{2}+0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{15}{2}
$$

::::

::::{admonition} Oefening 3
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=x^2-6x
$$

Bereken exact de oppervlakte, $A$ van het gebied dat wordt begrensd door de grafiek van $f$ en de x-as.

![Grafiek bij oefening 3 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_3.png)


:::{dropdown} Uitwerking

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x) &= 0 \\
x^2-6x &= 0 \\
x(x-6) &= 0 \\
x=0 &\vee x-6 = 0 \\
x=0 &\vee x = 6 
\end{align*}
$$

<!-- Uit $x(x-6)=0$ volgen $x=0$ en $x=6$. Voor $0<x<6$ is $x>0$ en $x-6<0$, dus $f(x)<0$. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{6}\left(x^2-6x\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^3}{3}-3x^2\right]_{0}^{6}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{6^3}{3}-3\cdot6^2\right)+\left(\frac{0^3}{3}-3\cdot0^2\right) \\
&=36+0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=36
$$

:::

::::

::::{admonition} Oefening 4
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=e^{3x}-8
$$

Bereken exact de oppervlakte, $A$ van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de y-as.

<!-- vanaf $x=0$ tot aan het eerste positieve nulpunt van $f$. -->

![Grafiek bij oefening 4 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_4.png)

:::{dropdown} Uitwerking

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x) &= 0 \\
e^{3x} - 8 &= 0 \\
e^{3x} &= 8 \\
3x &= \ln(8) \\
x &= \frac{1}{3}\ln(8) \\
x &= \frac{1}{3}\ln(2^3) \\
x &= \frac{1}{3} \cdot 3\ln(2) \\
x &= \ln(2)
\end{align*}
$$

<!-- Uit $e^{3x}=8$ volgt $3x=\ln(8)$, dus $x=\ln(2)$. De exponentiële functie stijgt, zodat $f(x)\leq0$ op dit interval. -->

Stel de integraal op inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A=-\int_{0}^{\ln(2)}\left(e^{3x}-8\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-8x+\frac{e^{3x}}{3}\right]_{0}^{\ln(2)}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-8\cdot\ln(2)+\frac{e^{3\ln(2)}}{3}\right)+\left(-8\cdot0+\frac{e^{3\cdot0}}{3}\right) \\
&=8\ln(2)-\frac{8}{3}+\frac{1}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- \frac{7}{3} + 8 \ln(2)
$$

:::

::::

<hr style="border:1px solid #9EA700">

## 3.1.3 Oppervlakte boven en onder de x-as

::::{admonition} Voorbeeld 3
:class: dropdown

Gegeven is de functie:

$$
f(x)=2-x
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=5$.

![Grafiek bij voorbeeld 3 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_voorbeeld_3.png)

Bepaal het snijpunt met de x-as:

$$
\begin{align*}
f(x) &= 0 \\
2-x &= 0 \\
x &= 2
\end{align*}
$$

Splits het interval bij $x=2$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{0}^{2}\left(2-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-\frac{x^2}{2}+2x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{2^2}{2}+2\cdot2\right)-\left(-\frac{0^2}{2}+2\cdot0\right) \\
&=2-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=2
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{2}^{5}\left(2-x\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-\frac{x^2}{2}+2x\right]_{2}^{5}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{5^2}{2}+2\cdot5\right)+\left(-\frac{2^2}{2}+2\cdot2\right) \\
&=\frac{5}{2}+2
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{9}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A&=A_1+A_2 \\
&=2+\frac{9}{2}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{13}{2}
$$

::::

::::{admonition} Oefening 5
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=x^2-4
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=-3$ en $x=3$.

![Grafiek bij oefening 5 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_5.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten met de x-as:

$$
\begin{align*}
f(x) &= 0 \\
x^2-4 &= 0 \\
x^2 &= 4 \\
x=-2 &\vee x=2
\end{align*}
$$

Splits het interval bij $x=-2$ en $x=2$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_1=\int_{-3}^{-2}\left(x^2-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-4x\right]_{-3}^{-2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{(-2)^3}{3}-4\cdot(-2)\right)-\left(\frac{(-3)^3}{3}-4\cdot(-3)\right) \\
&=\frac{16}{3}-3
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{7}{3}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_2=-\int_{-2}^{2}\left(x^2-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[\frac{x^3}{3}-4x\right]_{-2}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(\frac{2^3}{3}-4\cdot2\right)+\left(\frac{(-2)^3}{3}-4\cdot(-2)\right) \\
&=\frac{16}{3}+\frac{16}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{32}{3}
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_3=\int_{2}^{3}\left(x^2-4\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-4x\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3^3}{3}-4\cdot3\right)-\left(\frac{2^3}{3}-4\cdot2\right) \\
&=-3-\left(-\frac{16}{3}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=\frac{7}{3}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
A&=A_1+A_2+A_3 \\
&=\frac{7}{3}+\frac{32}{3}+\frac{7}{3}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{46}{3}
$$

:::

::::

::::{admonition} Oefening 6
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=2\sin(2x)-1
$$

Bereken exact de totale oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=\dfrac{\pi}{2}$.

![Grafiek bij oefening 6 met het gevraagde gebied ingekleurd.](afbeeldingen/oppervlakte_oefening_6.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten met de x-as op het interval $[0,\frac{\pi}{2}]$:

$$
\begin{align*}
f(x) &= 0 \\
2\sin(2x)-1 &= 0 \\
2\sin(2x) &= 1 \\
\sin(2x) &= \frac{1}{2} \\
2x=\frac{\pi}{6} &\vee 2x=\frac{5\pi}{6} \\
x=\frac{\pi}{12} &\vee x=\frac{5\pi}{12}
\end{align*}
$$

Splits het interval bij $x=\frac{\pi}{12}$ en $x=\frac{5\pi}{12}$.

Stel de integraal op voor deeloppervlakte $A_1$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_1=-\int_{0}^{\frac{\pi}{12}}\left(2\sin(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-x-\cos(2x)\right]_{0}^{\frac{\pi}{12}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{\pi}{12}-\cos\left(2\cdot\frac{\pi}{12}\right)\right)+\left(-0-\cos(2\cdot0)\right) \\
&=\frac{\pi}{12}+\frac{\sqrt{3}}{2}-1
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=-1 + \frac{\pi}{12} + \frac{\sqrt{3}}{2}
$$

Stel de integraal op voor deeloppervlakte $A_2$ inclusief de grenzen, de grafiek ligt boven de x-as:

$$
A_2=\int_{\frac{\pi}{12}}^{\frac{5 \pi}{12}}\left(2\sin(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=\left[-x-\cos(2x)\right]_{\frac{\pi}{12}}^{\frac{5 \pi}{12}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{5\pi}{12}-\cos\left(2\cdot\frac{5\pi}{12}\right)\right)-\left(-\frac{\pi}{12}-\cos\left(2\cdot\frac{\pi}{12}\right)\right) \\
&=\left(-\frac{5\pi}{12}+\frac{\sqrt{3}}{2}\right)-\left(-\frac{\pi}{12}-\frac{\sqrt{3}}{2}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=- \frac{\pi}{3} + \sqrt{3}
$$

Stel de integraal op voor deeloppervlakte $A_3$ inclusief de grenzen, de grafiek ligt onder de x-as:

$$
A_3=-\int_{\frac{5 \pi}{12}}^{\frac{\pi}{2}}\left(2\sin(2x)-1\right)\,\dd x
$$

Primitiveren geeft:

$$
=-\left[-x-\cos(2x)\right]_{\frac{5 \pi}{12}}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=-\left(-\frac{\pi}{2}-\cos\left(2\cdot\frac{\pi}{2}\right)\right)+\left(-\frac{5\pi}{12}-\cos\left(2\cdot\frac{5\pi}{12}\right)\right) \\
&=-1+\frac{\pi}{2}-\frac{5\pi}{12}+\frac{\sqrt{3}}{2}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=-1 + \frac{\pi}{12} + \frac{\sqrt{3}}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
\begin{aligned}
A&=A_1+A_2+A_3 \\
&=\left(-1+\frac{\pi}{12}+\frac{\sqrt{3}}{2}\right)+\left(-\frac{\pi}{3}+\sqrt{3}\right)+\left(-1+\frac{\pi}{12}+\frac{\sqrt{3}}{2}\right) \\
&=-2-\frac{\pi}{6}+2\sqrt{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=-2 - \frac{\pi}{6} + 2 \sqrt{3}
$$

:::

::::
