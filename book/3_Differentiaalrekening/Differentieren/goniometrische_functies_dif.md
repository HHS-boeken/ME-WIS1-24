# 2.5 Goniometrische functies

::::{admonition} Theorie
:class: tip, dropdown open

Bij het differentiëren van goniometrische functies gebruiken we de standaardafgeleiden van deze functies. Hierbij wordt $x$ uitgedrukt in **radialen**.

**Sinusfunctie**

Als de functie wordt gegeven door:

$$
    f(x) = \sin(x)
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = \cos(x)
$$

**Cosinusfunctie**

Als de functie wordt gegeven door:

$$
    f(x) = \cos(x)
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = -\sin(x)
$$

Let bij het differentiëren van de cosinusfunctie op het minteken.

<!-- Tangens - verborgen theorie. Verwijder de commentaarmarkeringen om dit onderdeel zichtbaar te maken. -->

<!--
**Tangensfunctie**

Als de functie wordt gegeven door:

$$
    f(x) = \tan(x)
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{1}{\cos^2(x)}
$$

Dit geldt voor alle $x$ waarvoor $\cos(x)\neq 0$.

-->

**Constantefactorregel, somregel en verschilregel**

Als een goniometrische functie wordt vermenigvuldigd met een constante, blijft deze constante bij het differentiëren staan. Bij een som of verschil van functies differentieer je iedere term afzonderlijk. Een constante term heeft als afgeleide nul.

Als de functie wordt gegeven door:

$$
    f(x) = a\sin(x)+b\cos(x)+c
$$

dan volgt met behulp van de constantefactorregel, somregel en verschilregel:

$$
    \dfrac{\dd f}{\dd x} = a\cos(x)-b\sin(x)
$$

Hierbij zijn $a$, $b$ en $c$ constanten.

::::

```{admonition} Voorbeeld 1: goniometrische functies
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 4\cos(x)
$$

Pas de constantefactorregel toe en gebruik de standaardafgeleide van de cosinusfunctie:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 4\cdot\dfrac{\dd (\cos(x))}{\dd x} \\
&= 4\cdot(-\sin(x)) \\
&= -4\sin(x)
\end{align*}
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3\sin(x)-2\cos(x)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3\sin(x)-2\cos(x)
$$

Differentieer de termen afzonderlijk met behulp van de somregel, verschilregel en constantefactorregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 3\cdot\cos(x)-2\cdot(-\sin(x)) \\
&= 3\cos(x)+2\sin(x)
\end{align*}
$$

```
````

<!-- Oefening 2 - zichtbare variant zonder tangens. Verberg dit volledige blok bij het activeren van de tangensvariant. -->

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\sin(x)-5\cos(x)+3
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\sin(x)-5\cos(x)+3
$$

Differentieer de termen afzonderlijk met behulp van de somregel, verschilregel en constantefactorregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 2\cdot\cos(x)-5\cdot(-\sin(x))+0 \\
&= 2\cos(x)+5\sin(x)
\end{align*}
$$

```
````

<!-- Oefening 2 - alternatieve variant met tangens. Verwijder de commentaarmarkeringen om deze te activeren. -->

<!--
````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\tan(x)-5\cos(x)+3
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\tan(x)-5\cos(x)+3
$$

Differentieer de termen afzonderlijk met behulp van de somregel, verschilregel en constantefactorregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 2\cdot\dfrac{1}{\cos^2(x)}-5\cdot(-\sin(x))+0 \\
&= \dfrac{2}{\cos^2(x)}+5\sin(x)
\end{align*}
$$

```
````

-->
