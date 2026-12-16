# 2.1 Riemannsommen

::::{admonition} Theorie
:class: tip, dropdown open

De oppervlakte van een gebied dat wordt begrensd door een grafiek, de x-as en de verticale lijnen $x=a$ en $x=b$, kan worden benaderd met behulp van rechthoeken. We gaan uit van een continue functie die op het interval $[a,b]$ boven of op de x-as ligt, waarbij $a<b$.

Door het interval $[a,b]$ te verdelen in $n$ even brede deelintervallen ontstaan rechthoeken met een breedte van:

$$
\boxed{\Delta x=\frac{b-a}{n}}
$$

De hoogte van iedere rechthoek wordt bepaald door een functiewaarde binnen het bijbehorende deelinterval.

![Benadering met vier rechthoeken.](afbeeldingen/riemann_theorie_rechthoeken.png)

De oppervlakte van een afzonderlijke rechthoek is gelijk aan de breedte vermenigvuldigd met de hoogte:

$$
\mathrm{Opp}_i=f(x_i^*)\cdot\Delta x
$$

Hierbij is $x_i^*$ een gekozen punt binnen het $i$-de deelinterval. De totale oppervlakte kan worden benaderd door de oppervlakten van alle rechthoeken bij elkaar op te tellen:

$$
\mathrm{Opp.}\approx f(x_1^*)\cdot\Delta x+f(x_2^*)\cdot\Delta x+\ldots+f(x_n^*)\cdot\Delta x
$$

Met behulp van het somteken kunnen we dit korter schrijven:

$$
\boxed{\mathrm{Opp.}\approx\sum_{i=1}^{n}f(x_i^*)\cdot\Delta x}
$$

Een dergelijke som noemen we een **Riemannsom**.

<hr style="border:1px solid #9EA700">

**Linkersom en rechtersom**

Bij een linkersom wordt de hoogte van iedere rechthoek bepaald door de functiewaarde aan de linkerkant van het deelinterval.

![Linkersom.](afbeeldingen/riemann_theorie_linkersom.png)

Bij een rechtersom wordt de hoogte bepaald door de functiewaarde aan de rechterkant van het deelinterval.

![Rechtersom.](afbeeldingen/riemann_theorie_rechtersom.png)

We noteren de grenzen van de deelintervallen als $x_0, x_1, x_2, \ldots, x_n$. Hierbij geldt:

$$
x_i=a+i\cdot\Delta x
$$

Voor de linkersom geldt:

$$
\boxed{S_L=\sum_{i=0}^{n-1}f(x_i)\cdot\Delta x}
$$

Voor de rechtersom geldt:

$$
\boxed{S_R=\sum_{i=1}^{n}f(x_i)\cdot\Delta x}
$$

<hr style="border:1px solid #9EA700">

**Ondersom en bovensom**

Bij een ondersom wordt voor ieder deelinterval de kleinste functiewaarde gebruikt als hoogte van de rechthoek. Bij een bovensom wordt de grootste functiewaarde gebruikt.

De werkelijke oppervlakte ligt tussen de ondersom en bovensom:

$$
\boxed{S_{\mathrm{onder}}\leq\mathrm{Opp.}\leq S_{\mathrm{boven}}}
$$

Bij stijgende en dalende functies bestaat het volgende verband tussen de linkersom, rechtersom, ondersom en bovensom.

**Stijgende functie**

![Bij een stijgende functie is de linkersom de ondersom en de rechtersom de bovensom.](afbeeldingen/riemann_theorie_stijgend.png)

Linkersom = ondersom; rechtersom = bovensom.

**Dalende functie**

![Bij een dalende functie is de linkersom de bovensom en de rechtersom de ondersom.](afbeeldingen/riemann_theorie_dalend.png)

Linkersom = bovensom; rechtersom = ondersom.

De groen ingekleurde rechthoeken vormen de ondersom. De volledige blauw gestippelde rechthoeken vormen de bovensom.

**Let op:** een linkersom is dus niet altijd een ondersom en een rechtersom is niet altijd een bovensom. Bij een functie die binnen een deelinterval zowel stijgt als daalt, kan de kleinste of grootste functiewaarde ook tussen de eindpunten liggen.

<hr style="border:1px solid #9EA700">

**Het aantal rechthoeken vergroten**

Door het aantal deelintervallen te vergroten, wordt de breedte van iedere rechthoek kleiner. Hierdoor volgen de rechthoeken de grafiek steeds nauwkeuriger.

Verander in de interactieve grafiek het aantal rechthoeken en bekijk hoe de ondersom en bovensom veranderen.

```{raw} html
<iframe title="Interactieve Riemannsommen" sandbox="allow-scripts" style="width:100%;height:620px;border:0;display:block;" loading="lazy" srcdoc="&lt;!doctype html&gt;&lt;html lang=&quot;nl&quot;&gt;&lt;head&gt;&lt;meta charset=&quot;utf-8&quot;&gt;&lt;meta name=&quot;viewport&quot; content=&quot;width=device-width,initial-scale=1&quot;&gt;&lt;title&gt;Riemannsommen&lt;/title&gt;&lt;style&gt;&#10;*{box-sizing:border-box}body{margin:0;padding:12px;font:15px system-ui,sans-serif;color:#20242a;background:#fff}.wrap{max-width:760px;margin:auto}h2{font-size:18px;margin:0 0 5px}p{margin:5px 0 10px}svg{display:block;width:100%;height:auto;max-height:300px}label{font-weight:600}input[type=range]{width:100%;accent-color:#7f8900}select{font:inherit;padding:5px;border:1px solid #aaa;border-radius:4px} .control{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}.stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:7px;margin-top:8px}.stat{border:1px solid #ddd;padding:7px 10px;border-radius:5px}.stat span{display:block;font-size:12px;color:#565656}.stat strong{font-size:19px;font-weight:600}.legend{display:flex;gap:16px;flex-wrap:wrap;font-size:12px;margin:4px 0}.swatch{display:inline-block;width:15px;height:12px;vertical-align:middle;margin-right:5px}.low{background:#e2e5b7;border:1px solid #9ea700}.high{background:#e9f2fb;border:1px dashed #2474b8}@media(max-width:350px){body{padding:7px}.stats{gap:4px}.stat{padding:5px}.stat strong{font-size:16px}}&lt;/style&gt;&lt;/head&gt;&lt;body&gt;&lt;main class=&quot;wrap&quot;&gt;&lt;h2&gt;Benadering met rechthoeken&lt;/h2&gt;&lt;p&gt;f(x) = x² + 1 op het interval [0, 4]&lt;/p&gt;&lt;svg id=&quot;plot&quot; viewBox=&quot;0 0 470 265&quot; role=&quot;img&quot; aria-label=&quot;Grafiek van f met Riemannrechthoeken&quot;&gt;&lt;/svg&gt;&lt;div class=&quot;legend&quot;&gt;&lt;span&gt;&lt;i class=&quot;swatch low&quot;&gt;&lt;/i&gt;Ondersom (linkersom)&lt;/span&gt;&lt;span&gt;&lt;i class=&quot;swatch high&quot;&gt;&lt;/i&gt;Bovensom (rechtersom)&lt;/span&gt;&lt;/div&gt;&lt;div class=&quot;control&quot;&gt;&lt;label for=&quot;n&quot;&gt;Aantal rechthoeken: &lt;output id=&quot;count&quot;&gt;4&lt;/output&gt;&lt;/label&gt;&lt;select id=&quot;mode&quot; aria-label=&quot;Weergave&quot;&gt;&lt;option value=&quot;both&quot;&gt;Beide sommen&lt;/option&gt;&lt;option value=&quot;lower&quot;&gt;Ondersom&lt;/option&gt;&lt;option value=&quot;upper&quot;&gt;Bovensom&lt;/option&gt;&lt;/select&gt;&lt;/div&gt;&lt;input id=&quot;n&quot; aria-label=&quot;Aantal rechthoeken&quot; type=&quot;range&quot; min=&quot;2&quot; max=&quot;40&quot; value=&quot;4&quot; step=&quot;1&quot;&gt;&lt;div class=&quot;stats&quot; aria-live=&quot;polite&quot;&gt;&lt;div class=&quot;stat&quot;&gt;&lt;span&gt;Breedte Δx&lt;/span&gt;&lt;strong id=&quot;dx&quot;&gt;&lt;/strong&gt;&lt;/div&gt;&lt;div class=&quot;stat&quot;&gt;&lt;span&gt;Verschil boven- en ondersom&lt;/span&gt;&lt;strong id=&quot;diff&quot;&gt;&lt;/strong&gt;&lt;/div&gt;&lt;div class=&quot;stat&quot;&gt;&lt;span&gt;Ondersom&lt;/span&gt;&lt;strong id=&quot;lower&quot;&gt;&lt;/strong&gt;&lt;/div&gt;&lt;div class=&quot;stat&quot;&gt;&lt;span&gt;Bovensom&lt;/span&gt;&lt;strong id=&quot;upper&quot;&gt;&lt;/strong&gt;&lt;/div&gt;&lt;/div&gt;&lt;/main&gt;&lt;script&gt;&#10;const $=id=&gt;document.getElementById(id), f=x=&gt;x*x+1, X=x=&gt;50+91*x,Y=y=&gt;225-11*y, fmt=v=&gt;v.toLocaleString(&#x27;nl-NL&#x27;,{maximumFractionDigits:3});&#10;function draw(){const n=Number($(&#x27;n&#x27;).value),dx=4/n,mode=$(&#x27;mode&#x27;).value;let low=0,high=0,parts=[];for(let i=0;i&lt;n;i++){let a=i*dx,b=(i+1)*dx,l=f(a),u=f(b);low+=l*dx;high+=u*dx;let rect=(h,fill,stroke,dash)=&gt;`&lt;rect x=&quot;${X(a)}&quot; y=&quot;${Y(h)}&quot; width=&quot;${91*dx}&quot; height=&quot;${11*h}&quot; fill=&quot;${fill}&quot; stroke=&quot;${stroke}&quot; stroke-width=&quot;0.85&quot; ${dash?&#x27;stroke-dasharray=&quot;3 3&quot;&#x27;:&#x27;&#x27;}/&gt;`;if(mode!==&#x27;lower&#x27;)parts.push(rect(u,&#x27;#e9f2fb&#x27;,&#x27;#2474b8&#x27;,true));if(mode!==&#x27;upper&#x27;)parts.push(rect(l,&#x27;#e2e5b7&#x27;,&#x27;#9ea700&#x27;,false));}let path=Array.from({length:151},(_,i)=&gt;{let x=4.12*i/150;return `${i?&#x27;L&#x27;:&#x27;M&#x27;}${X(x)},${Y(f(x))}`}).join(&#x27; &#x27;);parts.push(`&lt;path d=&quot;${path}&quot; fill=&quot;none&quot; stroke=&quot;#2474b8&quot; stroke-width=&quot;2.5&quot;/&gt;&lt;path d=&quot;M16 225 H446 M50 246 V13 M440 220 L446 225 L440 230 M45 20 L50 13 L55 20&quot; fill=&quot;none&quot; stroke=&quot;#222&quot; stroke-width=&quot;1.3&quot;/&gt;`);for(let i=0;i&lt;=4;i++)parts.push(`&lt;text x=&quot;${X(i)}&quot; y=&quot;243&quot; text-anchor=&quot;middle&quot; font-size=&quot;12&quot;&gt;${i}&lt;/text&gt;`);parts.push(&#x27;&lt;text x=&quot;452&quot; y=&quot;229&quot; font-size=&quot;13&quot;&gt;x&lt;/text&gt;&lt;text x=&quot;36&quot; y=&quot;14&quot; font-size=&quot;13&quot;&gt;y&lt;/text&gt;&lt;text x=&quot;420&quot; y=&quot;23&quot; fill=&quot;#2474b8&quot; font-size=&quot;13&quot;&gt;f(x)&lt;/text&gt;&#x27;);$(&#x27;plot&#x27;).innerHTML=parts.join(&#x27;&#x27;);$(&#x27;count&#x27;).textContent=n;for(const [id,v] of Object.entries({dx,diff:high-low,lower:low,upper:high}))$(id).textContent=fmt(v);}&#10;$(&#x27;n&#x27;).addEventListener(&#x27;input&#x27;,draw);$(&#x27;mode&#x27;).addEventListener(&#x27;change&#x27;,draw);draw();&lt;/script&gt;&lt;/body&gt;&lt;/html&gt;"></iframe>
```

{download}`Open de interactieve grafiek als afzonderlijk HTML-bestand <riemannsommen_interactief.html>`

Wanneer het aantal deelintervallen steeds groter wordt, nadert de breedte van de rechthoeken naar nul:

$$
n\rightarrow\infty\qquad\Rightarrow\qquad\Delta x\rightarrow 0
$$

De ondersom en bovensom naderen hierdoor dezelfde waarde: de exacte oppervlakte van het gebied. In de volgende paragraaf maken we vanuit dit principe de overgang naar de bepaalde integraal.

::::

## 2.1.1 Benaderen met rechthoeken

::::{admonition} Voorbeeld 1
:class: dropdown

Gegeven is de functie:

$$
f(x)=x^{2} + 1
$$

Benader de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$ met een linkersom van 3 rechthoeken.

![Grafiek bij voorbeeld 1.](afbeeldingen/riemann_voorbeeld_1.png)

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{3-0}{3} \\
&=1
\end{aligned}
$$

Bepaal de linkergrenzen van de deelintervallen:

$$
\begin{aligned}
x_0&=0 \\
x_1&=1 \\
x_2&=2
\end{aligned}
$$

Bereken de bijbehorende functiewaarden:

$$
\begin{aligned}
f(0)&=0^2+1=1 \\
f(1)&=1^2+1=2 \\
f(2)&=2^2+1=5
\end{aligned}
$$

Stel de Riemannsom op:

$$
S_L=\sum_{i=0}^{2}f(x_i)\cdot\Delta x
$$

Vul de functiewaarden in en vereenvoudig:

$$
\begin{aligned}
S_L&=\left(1 + 2 + 5\right)\cdot 1 \\
&=8\cdot 1 \\
&=8
\end{aligned}
$$

De oppervlakte bedraagt bij benadering:

$$
\mathrm{Opp.}\approx 8
$$

::::

::::{admonition} Oefening 1
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=10 - x^{2}
$$

Benader de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=1$ en $x=3$ met een rechtersom van 4 rechthoeken.

![Grafiek bij oefening 1.](afbeeldingen/riemann_oefening_1.png)

:::{dropdown} Uitwerking

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{3-1}{4} \\
&=\frac{1}{2}
\end{aligned}
$$

Bepaal de rechtergrenzen van de deelintervallen:

$$
\begin{aligned}
x_1&=\frac{3}{2} \\
x_2&=2 \\
x_3&=\frac{5}{2} \\
x_4&=3
\end{aligned}
$$

Bereken de bijbehorende functiewaarden:

$$
\begin{aligned}
f(\frac{3}{2})&=10-\left(\frac{3}{2}\right)^2=\frac{31}{4} \\
f(2)&=10-2^2=6 \\
f(\frac{5}{2})&=10-\left(\frac{5}{2}\right)^2=\frac{15}{4} \\
f(3)&=10-3^2=1
\end{aligned}
$$

Stel de Riemannsom op:

$$
S_R=\sum_{i=1}^{4}f(x_i)\cdot\Delta x
$$

Vul de functiewaarden in en vereenvoudig:

$$
\begin{aligned}
S_R&=\left(\frac{31}{4} + 6 + \frac{15}{4} + 1\right)\cdot \frac{1}{2} \\
&=\frac{37}{2}\cdot \frac{1}{2} \\
&=\frac{37}{4}
\end{aligned}
$$

De oppervlakte bedraagt bij benadering:

$$
\mathrm{Opp.}\approx \frac{37}{4}
$$

:::

::::

::::{admonition} Oefening 2
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=\left(x - 1\right)^{2} + 1
$$

Benader de oppervlakte van het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=-1$ en $x=2$ met een linkersom van 4 rechthoeken.

![Grafiek bij oefening 2.](afbeeldingen/riemann_oefening_2.png)

:::{dropdown} Uitwerking

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{2-(-1)}{4} \\
&=\frac{3}{4}
\end{aligned}
$$

Bepaal de linkergrenzen van de deelintervallen:

$$
\begin{aligned}
x_0&=-1 \\
x_1&=- \frac{1}{4} \\
x_2&=\frac{1}{2} \\
x_3&=\frac{5}{4}
\end{aligned}
$$

Bereken de bijbehorende functiewaarden:

$$
\begin{aligned}
f(-1)&=\left(-1-1\right)^2+1=5 \\
f(- \frac{1}{4})&=\left(- \frac{1}{4}-1\right)^2+1=\frac{41}{16} \\
f(\frac{1}{2})&=\left(\frac{1}{2}-1\right)^2+1=\frac{5}{4} \\
f(\frac{5}{4})&=\left(\frac{5}{4}-1\right)^2+1=\frac{17}{16}
\end{aligned}
$$

Stel de Riemannsom op:

$$
S_L=\sum_{i=0}^{3}f(x_i)\cdot\Delta x
$$

Vul de functiewaarden in en vereenvoudig:

$$
\begin{aligned}
S_L&=\left(5 + \frac{41}{16} + \frac{5}{4} + \frac{17}{16}\right)\cdot \frac{3}{4} \\
&=\frac{79}{8}\cdot \frac{3}{4} \\
&=\frac{237}{32}
\end{aligned}
$$

De oppervlakte bedraagt bij benadering:

$$
\mathrm{Opp.}\approx \frac{237}{32}
$$

:::

::::


<hr style="border:1px solid #9EA700">

## 2.1.2 Ondersom en bovensom

::::{admonition} Voorbeeld 2
:class: dropdown

Gegeven is de functie:

$$
f(x)=2 x + 1
$$

Bepaal de ondersom en bovensom met 3 even brede rechthoeken voor het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$. Geef aan tussen welke waarden de oppervlakte ligt.

![Grafiek bij voorbeeld 2.](afbeeldingen/riemann_voorbeeld_2.png)

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{3-0}{3} \\
&=1
\end{aligned}
$$

Bepaal de grenzen van de deelintervallen:

$$
\begin{aligned}
x_0&=0 \\
x_1&=1 \\
x_2&=2 \\
x_3&=3
\end{aligned}
$$

De functie is stijgend op het gehele interval.

Bepaal voor ieder deelinterval de kleinste en grootste functiewaarde.

| Deelinterval | Kleinste functiewaarde | Grootste functiewaarde |
| --- | --- | --- |
| $[0,1]$ | $f(0)=1$ | $f(1)=3$ |
| $[1,2]$ | $f(1)=3$ | $f(2)=5$ |
| $[2,3]$ | $f(2)=5$ | $f(3)=7$ |

Stel de ondersom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{onder}}&=\left(1 + 3 + 5\right)\cdot 1 \\
&=9\cdot 1 \\
&=9
\end{aligned}
$$

Stel de bovensom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{boven}}&=\left(3 + 5 + 7\right)\cdot 1 \\
&=15\cdot 1 \\
&=15
\end{aligned}
$$

De oppervlakte ligt tussen de ondersom en bovensom:

$$
9\leq \mathrm{Opp.}\leq 15
$$

::::

::::{admonition} Oefening 3
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=8 - x^{2}
$$

Bepaal de ondersom en bovensom met 4 even brede rechthoeken voor het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=2$. Geef aan tussen welke waarden de oppervlakte ligt.

![Grafiek bij oefening 3.](afbeeldingen/riemann_oefening_3.png)

:::{dropdown} Uitwerking

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{2-0}{4} \\
&=\frac{1}{2}
\end{aligned}
$$

Bepaal de grenzen van de deelintervallen:

$$
\begin{aligned}
x_0&=0 \\
x_1&=\frac{1}{2} \\
x_2&=1 \\
x_3&=\frac{3}{2} \\
x_4&=2
\end{aligned}
$$

De functie is dalend op het gehele interval.

Bepaal voor ieder deelinterval de kleinste en grootste functiewaarde.

| Deelinterval | Kleinste functiewaarde | Grootste functiewaarde |
| --- | --- | --- |
| $[0,\frac{1}{2}]$ | $f(\frac{1}{2})=\frac{31}{4}$ | $f(0)=8$ |
| $[\frac{1}{2},1]$ | $f(1)=7$ | $f(\frac{1}{2})=\frac{31}{4}$ |
| $[1,\frac{3}{2}]$ | $f(\frac{3}{2})=\frac{23}{4}$ | $f(1)=7$ |
| $[\frac{3}{2},2]$ | $f(2)=4$ | $f(\frac{3}{2})=\frac{23}{4}$ |

Stel de ondersom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{onder}}&=\left(\frac{31}{4} + 7 + \frac{23}{4} + 4\right)\cdot \frac{1}{2} \\
&=\frac{49}{2}\cdot \frac{1}{2} \\
&=\frac{49}{4}
\end{aligned}
$$

Stel de bovensom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{boven}}&=\left(8 + \frac{31}{4} + 7 + \frac{23}{4}\right)\cdot \frac{1}{2} \\
&=\frac{57}{2}\cdot \frac{1}{2} \\
&=\frac{57}{4}
\end{aligned}
$$

De oppervlakte ligt tussen de ondersom en bovensom:

$$
\frac{49}{4}\leq \mathrm{Opp.}\leq \frac{57}{4}
$$

:::

::::

::::{admonition} Oefening 4
:class: important, dropdown

Gegeven is de functie:

$$
f(x)=\left(x - 1\right)^{2} + 1
$$

Bepaal de ondersom en bovensom met 2 even brede rechthoeken voor het gebied dat wordt begrensd door de grafiek van $f$, de x-as en de lijnen $x=0$ en $x=3$. Geef aan tussen welke waarden de oppervlakte ligt.

![Grafiek bij oefening 4.](afbeeldingen/riemann_oefening_4.png)

:::{dropdown} Uitwerking

Bereken de breedte van de rechthoeken:

$$
\begin{aligned}
\Delta x&=\frac{b-a}{n} \\
&=\frac{3-0}{2} \\
&=\frac{3}{2}
\end{aligned}
$$

Bepaal de grenzen van de deelintervallen:

$$
\begin{aligned}
x_0&=0 \\
x_1&=\frac{3}{2} \\
x_2&=3
\end{aligned}
$$

Bepaal de top van de grafiek:

$$
\begin{aligned}
\frac{\dd f}{\dd x}&=2 x - 2 \\
2 x - 2&=0 \\
x&=1
\end{aligned}
$$

De functie daalt tot de top en stijgt daarna. De top ligt binnen het eerste deelinterval.

Bepaal voor ieder deelinterval de kleinste en grootste functiewaarde.

| Deelinterval | Kleinste functiewaarde | Grootste functiewaarde |
| --- | --- | --- |
| $[0,\frac{3}{2}]$ | $f(1)=1$ | $f(0)=2$ |
| $[\frac{3}{2},3]$ | $f(\frac{3}{2})=\frac{5}{4}$ | $f(3)=5$ |

Stel de ondersom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{onder}}&=\left(1 + \frac{5}{4}\right)\cdot \frac{3}{2} \\
&=\frac{9}{4}\cdot \frac{3}{2} \\
&=\frac{27}{8}
\end{aligned}
$$

Stel de bovensom op en vereenvoudig:

$$
\begin{aligned}
S_{\mathrm{boven}}&=\left(2 + 5\right)\cdot \frac{3}{2} \\
&=7\cdot \frac{3}{2} \\
&=\frac{21}{2}
\end{aligned}
$$

De oppervlakte ligt tussen de ondersom en bovensom:

$$
\frac{27}{8}\leq \mathrm{Opp.}\leq \frac{21}{2}
$$

:::

::::

