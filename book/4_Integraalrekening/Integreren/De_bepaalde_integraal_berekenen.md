# 2.3 De bepaalde integraal berekenen

::::{admonition} Theorie
:class: tip, dropdown open

In de voorgaande paragrafen hebben we gezien hoe we met behulp van Riemannsommen een oppervlakte kunnen benaderen. Door het aantal rechthoeken onbeperkt te laten toenemen, ontstaat de bepaalde integraal.

Om de waarde van een bepaalde integraal exact te berekenen, hoeven we de limiet van de Riemannsom niet rechtstreeks te bepalen. Hiervoor kunnen we gebruikmaken van de primitieve functies die we in hoofdstuk 1 hebben behandeld.

**De hoofdstelling van de integraalrekening**

Gegeven is een continue functie $f(x)$ op het interval $[a,b]$, met $a<b$, en een primitieve functie $F(x)$.

Voor de primitieve functie geldt:

$$
\dfrac{\dd F}{\dd x}=f(x)
$$

Met behulp van de hoofdstelling van de integraalrekening geldt:

$$
\boxed{\int_a^b f(x)\,\dd x=\left[F(x)\right]_a^b=F(b)-F(a)}
$$

![De primitieve tussen rechte haken met onder- en bovengrens.](afbeeldingen/bepaalde_integraal_blokhaken.png)

De primitieve functie wordt tussen rechte haken (blokhaken) geplaatst, met rechtsonder de ondergrens en rechtsboven de bovengrens.

Vervolgens vullen we de bovengrens en de ondergrens in de primitieve functie in. De functiewaarde bij de ondergrens wordt afgetrokken van de functiewaarde bij de bovengrens. Bij het invullen van de grenzen moeten alle termen van de primitieve functie worden meegenomen.

<hr style="border:1px solid #9EA700">

**De integratieconstante**

Bij het primitiveren voegen we de integratieconstante $C$ toe. Bij het berekenen van een bepaalde integraal valt deze constante weg:

$$
\begin{aligned}
\int_a^b f(x)\,\dd x&=\left[F(x)+C\right]_a^b\\
&=(F(b)+C)-(F(a)+C)\\
&=F(b)-F(a)
\end{aligned}
$$

We hoeven daarom bij het berekenen van een bepaalde integraal de integratieconstante niet mee te nemen.

<hr style="border:1px solid #9EA700">

**De meetkundige betekenis van de bepaalde integraal**

In de voorgaande paragraaf hebben we gezien dat een bepaalde integraal gelijk is aan de oppervlakte wanneer de grafiek volledig boven of op de x-as ligt.

Een bepaalde integraal kan echter ook negatief of nul zijn. Dit is afhankelijk van de ligging van de grafiek ten opzichte van de x-as en de grootte van de positieve en negatieve bijdragen.

![Een positieve integraal, een negatieve integraal en een integraal met gelijke positieve en negatieve bijdragen.](afbeeldingen/bepaalde_integraal_teken.png)

Bij het berekenen van een bepaalde integraal worden de bijdragen boven de x-as positief meegenomen en de bijdragen onder de x-as negatief meegenomen.

Een bepaalde integraal geeft daarmee de netto-oppervlakte (oppervlakte met teken) weer. Positieve en negatieve bijdragen kunnen elkaar geheel of gedeeltelijk opheffen. De waarde van een bepaalde integraal is daarom niet altijd gelijk aan de totale meetkundige oppervlakte.

In hoofdstuk 3 behandelen we hoe we vanuit bepaalde integralen de werkelijke oppervlakte van verschillende gebieden kunnen berekenen.

<hr style="border:1px solid #9EA700">

**Stappenplan voor het berekenen van een bepaalde integraal**

1. Herleid indien nodig de integrand.
2. Bepaal de primitieve functie.
3. Plaats de primitieve functie tussen rechte haken inclusief de grenzen.
4. Vul de grenzen in en trek de functiewaarde bij de ondergrens af van de functiewaarde bij de bovengrens.
5. Vereenvoudig het eindantwoord.

::::

::::{admonition} Voorbeeld 1
:class: dropdown

In paragraaf 2.2 hebben we vanuit een Riemannsom de volgende bepaalde integraal opgesteld:

$$
\int_{1}^{4}(2x^2+3)\,\dd x
$$

Bereken exact de waarde van deze bepaalde integraal en geef aan wat deze waarde meetkundig betekent.

![Grafiek bij voorbeeld 1 met het gebied ingekleurd.](afbeeldingen/bepaalde_integraal_voorbeeld_1.png)

Primitiveren geeft:

$$
=\left[\frac{2}{3}x^3+3x\right]_{1}^{4}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{2}{3}\cdot4^3+3\cdot4\right)-\left(\frac{2}{3}\cdot1^3+3\cdot1\right) \\
&=\frac{164}{3}-\frac{11}{3} \\
&=51
\end{aligned}
$$

De bepaalde integraal bedraagt:

$$
\int_{1}^{4}(2x^2+3)\,\dd x=51
$$

Omdat de grafiek volledig boven de x-as ligt, is de waarde van de bepaalde integraal gelijk aan de oppervlakte van het gebied.

Dus de oppervlakte bedraagt:

$$
\mathrm{Opp.}=51
$$


::::

::::{admonition} Oefening 1
:class: important, dropdown

Gegeven is de volgende bepaalde integraal:

$$
\int_{-1}^{2}(x^2-4)\,\dd x
$$

Bereken exact de waarde van de bepaalde integraal en verklaar het teken van de uitkomst aan de hand van de grafiek.

![Grafiek bij oefening 1 met het gebied ingekleurd.](afbeeldingen/bepaalde_integraal_oefening_1.png)

:::{dropdown} Uitwerking

Primitiveren geeft:

$$
=\left[\frac{x^3}{3}-4x\right]_{-1}^{2}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(\frac{2^3}{3}-4\cdot2\right)-\left(\frac{(-1)^3}{3}-4\cdot(-1)\right) \\
&=-\frac{16}{3}-\frac{11}{3} \\
&=-9
\end{aligned}
$$

De bepaalde integraal bedraagt:

$$
\int_{-1}^{2}(x^2-4)\,\dd x=-9
$$

De grafiek ligt op het gegeven interval onder of op de x-as. De bijdragen aan de bepaalde integraal zijn daarom niet-positief, waardoor de uitkomst negatief is.

:::

::::

::::{admonition} Oefening 2
:class: important, dropdown

Gegeven is de volgende bepaalde integraal:

$$
\int_{0}^{\frac{\pi}{2}}(3\sin(2x)-2\cos(x))\,\dd x
$$

Bereken exact de waarde van de bepaalde integraal en verklaar aan de hand van de grafiek waarom deze waarde niet gelijk is aan de totale oppervlakte.

![Grafiek bij oefening 2 met het gebied ingekleurd.](afbeeldingen/bepaalde_integraal_oefening_2.png)

:::{dropdown} Uitwerking

Primitiveren geeft:

$$
=\left[-\frac{3}{2}\cos(2x)-2\sin(x)\right]_{0}^{\frac{\pi}{2}}
$$

Grenzen invullen en vereenvoudigen geeft:

$$
\begin{aligned}
&=\left(-\frac{3}{2}\cos(\pi)-2\sin\left(\frac{\pi}{2}\right)\right) \\
&\quad-\left(-\frac{3}{2}\cos(0)-2\sin(0)\right) \\
&=-\frac{1}{2}+\frac{3}{2} \\
&=1
\end{aligned}
$$

De bepaalde integraal bedraagt:

$$
\int_{0}^{\frac{\pi}{2}}(3\sin(2x)-2\cos(x))\,\dd x=1
$$

De grafiek ligt gedeeltelijk boven en gedeeltelijk onder de x-as. De oppervlakte onder de x-as wordt afgetrokken van de oppervlakte boven de x-as.

De waarde van de bepaalde integraal is daarom niet gelijk aan de totale oppervlakte.

:::

::::
