# 2.2 Van Riemannsom naar bepaalde integraal

::::{admonition} Theorie
:class: tip, dropdown open

In de voorgaande paragraaf hebben we gezien dat de oppervlakte van een gebied kan worden benaderd met behulp van een Riemannsom.

Door het aantal rechthoeken te vergroten, wordt de breedte van de rechthoeken kleiner en wordt de benadering van de oppervlakte steeds nauwkeuriger.

![Benadering met 4, 8 en 24 rechthoeken bij dezelfde functie.](afbeeldingen/integraal_riemannsommen_limiet.png)

Voor een Riemannsom geldt:

$$
S_n=\sum_{i=1}^{n} f(x_i^*)\cdot\Delta x
$$

waarbij:

$$
\Delta x=\frac{b-a}{n}
$$

Hierbij is $x_i^*$ een gekozen punt binnen het $i$-de deelinterval. Wanneer we het aantal rechthoeken onbeperkt laten toenemen, nadert de breedte van iedere rechthoek naar nul:

$$
n\rightarrow\infty\qquad\Rightarrow\qquad\Delta x\rightarrow 0
$$

Voor een continue functie die op het interval $[a,b]$ boven of op de x-as ligt, nadert de Riemannsom naar de exacte oppervlakte van het gebied:

$$
\mathrm{Opp.}=\lim_{n\rightarrow\infty}\sum_{i=1}^{n} f(x_i^*)\cdot\Delta x
$$

De limiet van de Riemannsommen noemen we de **bepaalde integraal** van de functie $f(x)$ over het interval $[a,b]$. Voor een continue functie op dit interval geldt:

$$
\boxed{\int_a^b f(x)\,\dd x=\lim_{n\rightarrow\infty}\sum_{i=1}^{n} f(x_i^*)\cdot\Delta x}
$$

<hr style="border:1px solid #9EA700">

**Notatie van de bepaalde integraal**

Een bepaalde integraal wordt geschreven als:

![Integraalnotatie met de ondergrens, bovengrens, integrand en differentiaal.](afbeeldingen/integraal_notatie.png)

Hierbij geldt:

| Notatie | Betekenis |
| --- | --- |
| $\displaystyle\int$ | Integraalteken |
| $a$ | Ondergrens |
| $b$ | Bovengrens |
| $f(x)$ | Integrand: de functie die geïntegreerd wordt |
| $\dd x$ | Differentiaal: geeft aan dat we integreren naar $x$ |

Het integraalteken is afgeleid van een langgerekte letter S, die verwijst naar het sommeren van de bijdragen van de afzonderlijke deelintervallen.

<hr style="border:1px solid #9EA700">

**Meetkundige betekenis van de bepaalde integraal**

Wanneer de grafiek van $f(x)$ op het interval $[a,b]$ volledig boven of op de x-as ligt, is de bepaalde integraal gelijk aan de oppervlakte van het gebied.

![Oppervlakte tussen de grafiek van f en de x-as.](afbeeldingen/integraal_meetkundige_betekenis.png)

Voor de oppervlakte geldt in dat geval:

$$
\boxed{\mathrm{Opp.}=\int_a^b f(x)\,\dd x}
$$

Wanneer de grafiek onder de x-as ligt, levert de bepaalde integraal een negatieve bijdrage. Een bepaalde integraal is daarom niet altijd gelijk aan de oppervlakte van een gebied.

Dit onderscheid behandelen we uitgebreid in hoofdstuk 3 – Toepassingen van integreren.

<hr style="border:1px solid #9EA700">

**Van benadering naar exacte waarde**

| Riemannsom | Bepaalde integraal |
| --- | --- |
| Eindig aantal rechthoeken | Limiet van de Riemannsommen |
| Breedte $\Delta x$ | Breedte nadert naar nul |
| Benadering van de oppervlakte | Exacte oppervlakte bij $f(x)\geq 0$ |
| $\displaystyle\sum_{i=1}^{n} f(x_i^*)\cdot\Delta x$ | $\displaystyle\int_a^b f(x)\,\dd x$ |

In de volgende paragraaf behandelen we hoe een bepaalde integraal exact kan worden berekend met behulp van een primitieve functie.

::::

::::{admonition} Voorbeeld 1
:class: dropdown

Gegeven is de volgende limiet van een Riemannsom:

$$
\lim_{n\rightarrow\infty}\sum_{i=1}^{n}(2x_i^2+3)\cdot\Delta x
$$

Hierbij wordt het interval $[1,4]$ verdeeld in $n$ even brede deelintervallen. We kiezen $x_i$ als de rechtergrens van het $i$-de deelinterval.

Schrijf de limiet van de Riemannsom als een bepaalde integraal.

![Grafiek bij voorbeeld 1 met de oppervlakte tussen de grafiek en de x-as.](afbeeldingen/integraal_voorbeeld_1.png)

Bepaal de functie die geïntegreerd wordt:

$$
f(x)=2x^2+3
$$

Bepaal de onder- en bovengrens:

$$
\begin{aligned}
a&=1\\
b&=4
\end{aligned}
$$

Schrijf de limiet van de Riemannsom als een bepaalde integraal:

$$
\lim_{n\rightarrow\infty}\sum_{i=1}^{n}(2x_i^2+3)\cdot\Delta x=\int_1^4(2x^2+3)\,\dd x
$$

Omdat de grafiek op het interval $[1,4]$ boven de x-as ligt, geldt voor de oppervlakte:

$$
\mathrm{Opp.}=\int_1^4(2x^2+3)\,\dd x
$$

::::
