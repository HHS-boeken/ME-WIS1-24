# 3.2 Oppervlakte tussen twee grafieken

::::{admonition} Theorie
:class: tip, dropdown open

Met behulp van een bepaalde integraal kunnen we de oppervlakte berekenen van een gebied dat wordt begrensd door de grafieken van twee functies $f(x)$ en $g(x)$ en de verticale lijnen $x=a$ en $x=b$, waarbij $a<b$. We gaan uit van functies die continu zijn op het interval $[a,b]$.

Bij het berekenen van de oppervlakte tussen twee grafieken bepalen we het verschil tussen de bovenste en de onderste functie.

**Oppervlakte tussen twee grafieken**

Wanneer de grafiek van $f(x)$ op het interval $[a,b]$ boven of op de grafiek van $g(x)$ ligt, geldt $f(x)\geq g(x)$.

![Oppervlakte tussen twee grafieken met gegeven grenzen.](afbeeldingen/twee_grafieken_theorie_gegeven.png)

De oppervlakte tussen beide grafieken is gelijk aan:

$$
A=\int_a^b f(x)\,\dd x-\int_a^b g(x)\,\dd x
$$

Met behulp van de verschilregel voor integralen kunnen we dit schrijven als:

$$
\boxed{A=\int_a^b(f(x)-g(x))\,\dd x}
$$

Met behulp van de primitieve functies $F(x)$ en $G(x)$ berekenen we de oppervlakte:

$$
\begin{aligned}
A&=\int_a^b(f(x)-g(x))\,\dd x\\
&=\left[F(x)-G(x)\right]_a^b\\
&=(F(b)-G(b))-(F(a)-G(a))
\end{aligned}
$$

**Let op:** bij het opstellen van de integraal trekken we altijd de onderste functie af van de bovenste functie. De ligging van beide grafieken ten opzichte van de x-as is hierbij niet van belang.

![Oppervlakte tussen grafieken aan weerszijden van de x-as.](afbeeldingen/twee_grafieken_theorie_weerszijden.png)

![Oppervlakte tussen twee grafieken onder de x-as.](afbeeldingen/twee_grafieken_theorie_onder.png)

In beide situaties geldt dezelfde formule voor het berekenen van de oppervlakte.

<hr style="border:1px solid #9EA700">

**Integratiegrenzen bepalen**

Wanneer de integratiegrenzen niet gegeven zijn, kunnen deze worden bepaald door de snijpunten van beide grafieken te berekenen.

In een snijpunt hebben beide functies dezelfde functiewaarde. We bepalen de x-coördinaten van de snijpunten door de vergelijking

$$
f(x)=g(x)
$$

op te lossen.

![Oppervlakte tussen twee grafieken met snijpunten bij a en b.](afbeeldingen/twee_grafieken_theorie_snijpunten.png)

De gevonden x-coördinaten $a$ en $b$ vormen in deze situatie de integratiegrenzen.

Wanneer $f(x)\geq g(x)$ op het interval $[a,b]$, geldt:

$$
A=\int_a^b(f(x)-g(x))\,\dd x
$$

<hr style="border:1px solid #9EA700">

**Oppervlakte tussen twee grafieken met meerdere deelgebieden**

Wanneer de grafieken elkaar binnen het gegeven interval snijden, kan de bovenste functie veranderen. In dat geval splitsen we het interval op bij de snijpunten waar de bovenste en onderste functie wisselen.

![Twee deelgebieden tussen twee grafieken.](afbeeldingen/twee_grafieken_theorie_deelgebieden.png)

In de figuur ontstaan twee deelgebieden met oppervlakten $A_1$ en $A_2$.

Op het interval $[a,c]$ ligt de grafiek van $f(x)$ boven de grafiek van $g(x)$.

Voor de eerste deeloppervlakte geldt:

$$
A_1=\int_a^c(f(x)-g(x))\,\dd x
$$

Op het interval $[c,b]$ ligt de grafiek van $g(x)$ boven de grafiek van $f(x)$.

Voor de tweede deeloppervlakte geldt:

$$
A_2=\int_c^b(g(x)-f(x))\,\dd x
$$

De totale oppervlakte is de som van beide deeloppervlakten:

$$
A=A_1+A_2
$$

Dus:

$$
\boxed{A=\int_a^c(f(x)-g(x))\,\dd x+\int_c^b(g(x)-f(x))\,\dd x}
$$

Wanneer er meerdere deelgebieden ontstaan, passen we dezelfde werkwijze toe op meerdere deelintervallen.

**Stappenplan voor het berekenen van een oppervlakte tussen twee grafieken**

1. Bepaal de integratiegrenzen als deze niet gegeven zijn.
2. Bepaal indien nodig de snijpunten van beide grafieken.
3. Bepaal op ieder deelinterval welke functie boven en welke functie onder ligt.
4. Stel de integraal of integralen op.
5. Bepaal de primitieve functie van het verschil.
6. Vul de integratiegrenzen in en bereken de afzonderlijke oppervlakten.
7. Bereken de totale oppervlakte.

**Let op:** de oppervlakte wordt altijd berekend door de bovenste functie min de onderste functie te integreren.

::::

## 3.2.1 Oppervlakte tussen twee grafieken met gegeven grenzen

::::{admonition} Voorbeeld 1
:class: dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=2x+3 \\
g(x)&=x+1
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt begrensd door de grafieken van $f$ en $g$ en de lijnen $x=0$ en $x=3$.

![Grafiek bij voorbeeld 1 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_voorbeeld_1.png)

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A=\int_{0}^{3}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{3}\left(2x+3-(x+1)\right)\,\dd x \\
&=\int_{0}^{3}\left(x + 2\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[\frac{x^{2}}{2} + 2 x\right]_{0}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3^{2}}{2} + 2\cdot 3\right)-\left(\frac{0^{2}}{2} + 2\cdot 0\right) \\
&=\frac{21}{2}-0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{21}{2}
$$

::::

::::{admonition} Oefening 1
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=x^2-6 \\
g(x)&=-2
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt begrensd door de grafieken van $f$ en $g$ en de lijnen $x=0$ en $x=2$.

![Grafiek bij oefening 1 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_1.png)

:::{dropdown} Uitwerking

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A=\int_{0}^{2}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{2}\left(-2-(x^2-6)\right)\,\dd x \\
&=\int_{0}^{2}\left(4 - x^{2}\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} + 4 x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{2^{3}}{3} + 4\cdot 2\right)-\left(- \frac{0^{3}}{3} + 4\cdot 0\right) \\
&=\frac{16}{3}-0
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{16}{3}
$$

:::

::::

::::{admonition} Oefening 2
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=2\sin(2x)-2 \\
g(x)&=\cos(2x)+1
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt begrensd door de grafieken van $f$ en $g$ en de lijnen $x=0$ en $x=\frac{\pi}{4}$.

![Grafiek bij oefening 2 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_2.png)

:::{dropdown} Uitwerking

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A=\int_{0}^{\frac{\pi}{4}}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{\frac{\pi}{4}}\left(\cos(2x)+1-(2\sin(2x)-2)\right)\,\dd x \\
&=\int_{0}^{\frac{\pi}{4}}\left(- 2 \sin(2 x) + \cos(2 x) + 3\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[3 x + \frac{\sin(2 x)}{2} + \cos(2 x)\right]_{0}^{\frac{\pi}{4}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(3\cdot \frac{\pi}{4} + \frac{\sin(2\cdot \frac{\pi}{4})}{2} + \cos(2\cdot \frac{\pi}{4})\right)-\left(3\cdot 0 + \frac{\sin(2\cdot 0)}{2} + \cos(2\cdot 0)\right) \\
&=\frac{1}{2} + \frac{3 \pi}{4}-1
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- \frac{1}{2} + \frac{3 \pi}{4}
$$

:::

::::

<hr style="border:1px solid #9EA700">

## 3.2.2 Oppervlakte tussen twee grafieken met te bepalen snijpunten

::::{admonition} Voorbeeld 2
:class: dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=4-x^2 \\
g(x)&=x+2
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt ingesloten door de grafieken van $f$ en $g$.

![Grafiek bij voorbeeld 2 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_voorbeeld_2.png)

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
4-x^2&=x+2 \\
x^2+x-2&=0 \\
(x+2)(x-1)&=0 \\
x=-2&\vee x=1
\end{aligned}
$$

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A=\int_{-2}^{1}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{-2}^{1}\left(4-x^2-(x+2)\right)\,\dd x \\
&=\int_{-2}^{1}\left(- x^{2} - x + 2\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} - \frac{x^{2}}{2} + 2 x\right]_{-2}^{1}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{1^{3}}{3} - \frac{1^{2}}{2} + 2\cdot 1\right)-\left(- \frac{(-2)^{3}}{3} - \frac{(-2)^{2}}{2} + 2\cdot (-2)\right) \\
&=\frac{7}{6}+\frac{10}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{9}{2}
$$

::::

::::{admonition} Oefening 3
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=x^2-5 \\
g(x)&=-1
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt ingesloten door de grafieken van $f$ en $g$.

![Grafiek bij oefening 3 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_3.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
x^2-5&=-1 \\
x^2&=4 \\
x=-2&\vee x=2
\end{aligned}
$$

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A=\int_{-2}^{2}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{-2}^{2}\left(-1-(x^2-5)\right)\,\dd x \\
&=\int_{-2}^{2}\left(4 - x^{2}\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} + 4 x\right]_{-2}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{2^{3}}{3} + 4\cdot 2\right)-\left(- \frac{(-2)^{3}}{3} + 4\cdot (-2)\right) \\
&=\frac{16}{3}+\frac{16}{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{32}{3}
$$

:::

::::

::::{admonition} Oefening 4
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=e^{2x} \\
g(x)&=5e^x-6
\end{aligned}
$$

Bereken exact de oppervlakte, $A$, van het gebied dat wordt ingesloten door de grafieken van $f$ en $g$.

![Grafiek bij oefening 4 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_4.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
e^{2x}&=5e^x-6 \\
(e^x)^2-5e^x+6&=0 \\
(e^x-2)(e^x-3)&=0 \\
e^x=2&\vee e^x=3 \\
x=\ln(2)&\vee x=\ln(3)
\end{aligned}
$$

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A=\int_{\ln(2)}^{\ln(3)}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{\ln(2)}^{\ln(3)}\left(5e^x-6-e^{2x}\right)\,\dd x \\
&=\int_{\ln(2)}^{\ln(3)}\left(- e^{2 x} + 5 e^{x} - 6\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- 6 x - \frac{e^{2 x}}{2} + 5 e^{x}\right]_{\ln(2)}^{\ln(3)}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- 6\cdot \ln(3) - \frac{e^{2\cdot \ln(3)}}{2} + 5 e^{\ln(3)}\right)-\left(- 6\cdot \ln(2) - \frac{e^{2\cdot \ln(2)}}{2} + 5 e^{\ln(2)}\right) \\
&=\frac{21}{2} - 6 \ln(3)-\left(8 - 6 \ln(2)\right)
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=- 6 \ln(3) + \frac{5}{2} + 6 \ln(2)
$$

:::

::::

<hr style="border:1px solid #9EA700">

## 3.2.3 Oppervlakte tussen twee grafieken met meerdere deelgebieden

::::{admonition} Voorbeeld 3
:class: dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=x^2 \\
g(x)&=x+2
\end{aligned}
$$

Bereken exact de totale oppervlakte, $A$, van het gebied dat wordt begrensd door de grafieken van $f$ en $g$ en de lijnen $x=0$ en $x=3$.

![Grafiek bij voorbeeld 3 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_voorbeeld_3.png)

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
x^2&=x+2 \\
x^2-x-2&=0 \\
(x-2)(x+1)&=0 \\
x=-1&\vee x=2
\end{aligned}
$$

Binnen het gegeven interval ligt alleen het snijpunt bij $x=2$.

**Deeloppervlakte $A_1$**

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A_1=\int_{0}^{2}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{2}\left(x+2-x^2\right)\,\dd x \\
&=\int_{0}^{2}\left(- x^{2} + x + 2\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{3}}{3} + \frac{x^{2}}{2} + 2 x\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{2^{3}}{3} + \frac{2^{2}}{2} + 2\cdot 2\right)-\left(- \frac{0^{3}}{3} + \frac{0^{2}}{2} + 2\cdot 0\right) \\
&=\frac{10}{3}-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=\frac{10}{3}
$$

**Deeloppervlakte $A_2$**

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A_2=\int_{2}^{3}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{2}^{3}\left(x^2-(x+2)\right)\,\dd x \\
&=\int_{2}^{3}\left(x^{2} - x - 2\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[\frac{x^{3}}{3} - \frac{x^{2}}{2} - 2 x\right]_{2}^{3}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{3^{3}}{3} - \frac{3^{2}}{2} - 2\cdot 3\right)-\left(\frac{2^{3}}{3} - \frac{2^{2}}{2} - 2\cdot 2\right) \\
&=- \frac{3}{2}+\frac{10}{3}
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\frac{11}{6}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
\begin{aligned}
A&=A_1+A_2 \\
&=\frac{10}{3}+\frac{11}{6} \\
&=\frac{31}{6}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{31}{6}
$$

::::

::::{admonition} Oefening 5
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=x^3-3x+1 \\
g(x)&=x+1
\end{aligned}
$$

Bereken exact de totale oppervlakte, $A$, van de gebieden die worden ingesloten door de grafieken van $f$ en $g$.

![Grafiek bij oefening 5 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_5.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
x^3-3x+1&=x+1 \\
x^3-4x&=0 \\
x(x^2-4)&=0 \\
x(x-2)(x+2)&=0 \\
x=-2&\vee x=0\vee x=2
\end{aligned}
$$

**Deeloppervlakte $A_1$**

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A_1=\int_{-2}^{0}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{-2}^{0}\left(x^3-3x+1-(x+1)\right)\,\dd x \\
&=\int_{-2}^{0}\left(x^{3} - 4 x\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[\frac{x^{4}}{4} - 2 x^{2}\right]_{-2}^{0}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{0^{4}}{4} - 2\cdot 0^{2}\right)-\left(\frac{(-2)^{4}}{4} - 2\cdot (-2)^{2}\right) \\
&=0+4
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=4
$$

**Deeloppervlakte $A_2$**

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A_2=\int_{0}^{2}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{2}\left(x+1-(x^3-3x+1)\right)\,\dd x \\
&=\int_{0}^{2}\left(- x^{3} + 4 x\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- \frac{x^{4}}{4} + 2 x^{2}\right]_{0}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{2^{4}}{4} + 2\cdot 2^{2}\right)-\left(- \frac{0^{4}}{4} + 2\cdot 0^{2}\right) \\
&=4-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=4
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
\begin{aligned}
A&=A_1+A_2 \\
&=4+4 \\
&=8
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=8
$$

:::

::::

::::{admonition} Oefening 6
:class: important, dropdown

Gegeven zijn de functies:

$$
\begin{aligned}
f(x)&=2\cos(2x)+1 \\
g(x)&=2
\end{aligned}
$$

Bereken exact de totale oppervlakte, $A$, van het gebied dat wordt begrensd door de grafieken van $f$ en $g$ en de lijnen $x=0$ en $x=\pi$.

![Grafiek bij oefening 6 met het gevraagde gebied ingekleurd.](afbeeldingen/twee_grafieken_oefening_6.png)

:::{dropdown} Uitwerking

Bepaal de snijpunten van beide grafieken:

$$
\begin{aligned}
f(x)&=g(x) \\
2\cos(2x)+1&=2 \\
\cos(2x)&=\frac12 \\
2x=\frac{\pi}{3}&\vee 2x=\frac{5\pi}{3} \\
x=\frac{\pi}{6}&\vee x=\frac{5\pi}{6}
\end{aligned}
$$

**Deeloppervlakte $A_1$**

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A_1=\int_{0}^{\frac{\pi}{6}}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{0}^{\frac{\pi}{6}}\left(2\cos(2x)+1-2\right)\,\dd x \\
&=\int_{0}^{\frac{\pi}{6}}\left(2 \cos(2 x) - 1\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- x + \sin(2 x)\right]_{0}^{\frac{\pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \frac{\pi}{6} + \sin(2\cdot \frac{\pi}{6})\right)-\left(- 0 + \sin(2\cdot 0)\right) \\
&=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}-0
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_1=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}
$$

**Deeloppervlakte $A_2$**

Stel de integraal op inclusief de grenzen, de grafiek van $g$ ligt boven de grafiek van $f$:

$$
A_2=\int_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}\left(g(x)-f(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}\left(2-(2\cos(2x)+1)\right)\,\dd x \\
&=\int_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}\left(1 - 2 \cos(2 x)\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[x - \sin(2 x)\right]_{\frac{\pi}{6}}^{\frac{5 \pi}{6}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{5 \pi}{6} - \sin(2\cdot \frac{5 \pi}{6})\right)-\left(\frac{\pi}{6} - \sin(2\cdot \frac{\pi}{6})\right) \\
&=\frac{\sqrt{3}}{2} + \frac{5 \pi}{6}-\left(- \frac{\sqrt{3}}{2} + \frac{\pi}{6}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_2=\sqrt{3} + \frac{2 \pi}{3}
$$

**Deeloppervlakte $A_3$**

Stel de integraal op inclusief de grenzen, de grafiek van $f$ ligt boven de grafiek van $g$:

$$
A_3=\int_{\frac{5 \pi}{6}}^{\pi}\left(f(x)-g(x)\right)\,\dd x
$$

Vul de functies in en vereenvoudig:

$$
\begin{aligned}
&=\int_{\frac{5 \pi}{6}}^{\pi}\left(2\cos(2x)+1-2\right)\,\dd x \\
&=\int_{\frac{5 \pi}{6}}^{\pi}\left(2 \cos(2 x) - 1\right)\,\dd x
\end{aligned}
$$

Primitiveren geeft:

$$
=\left[- x + \sin(2 x)\right]_{\frac{5 \pi}{6}}^{\pi}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(- \pi + \sin(2\cdot \pi)\right)-\left(- \frac{5 \pi}{6} + \sin(2\cdot \frac{5 \pi}{6})\right) \\
&=- \pi-\left(- \frac{5 \pi}{6} - \frac{\sqrt{3}}{2}\right)
\end{aligned}
$$

Dus de deeloppervlakte bedraagt:

$$
A_3=- \frac{\pi}{6} + \frac{\sqrt{3}}{2}
$$

De totale oppervlakte is de som van de deeloppervlakten:

$$
\begin{aligned}
A&=A_1+A_2+A_3 \\
&=\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right)+\left(\sqrt{3} + \frac{2 \pi}{3}\right)+\left(- \frac{\pi}{6} + \frac{\sqrt{3}}{2}\right) \\
&=\frac{\pi}{3} + 2 \sqrt{3}
\end{aligned}
$$

Dus de oppervlakte bedraagt:

$$
A=\frac{\pi}{3} + 2 \sqrt{3}
$$

:::

::::

