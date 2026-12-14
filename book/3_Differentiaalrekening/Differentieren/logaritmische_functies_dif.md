# 2.7 Logaritmische functies

::::{admonition} Theorie
:class: tip, dropdown open

Bij het differentiëren van logaritmische functies maken we onderscheid tussen de **natuurlijke logaritme** en een **logaritme met grondtal $a$**.

**Natuurlijke logaritme**

De natuurlijke logaritme heeft als grondtal $e$. Als de functie wordt gegeven door:

$$
    f(x) = \ln(x)
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{1}{x}
$$

**Logaritme met grondtal $a$**

Als de functie wordt gegeven door:

$$
    f(x) = {}^{a}\log(x)
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{1}{x\ln(a)}
$$

Hierbij geldt dat $x>0$, $a>0$ en $a\neq 1$.

**Constantefactorregel, somregel en verschilregel**

Als een logaritmische functie wordt vermenigvuldigd met een constante, blijft deze constante bij het differentiëren staan. Bij een som of verschil van functies differentieer je iedere term afzonderlijk. Een constante term heeft als afgeleide nul.

Als de functie wordt gegeven door:

$$
    f(x) = c\ln(x)+d\cdot{}^{a}\log(x)+b
$$

dan volgt met behulp van de constantefactorregel, somregel en verschilregel:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{c}{x}+\dfrac{d}{x\ln(a)}
$$

Hierbij zijn $b$, $c$ en $d$ constanten. Deze afgeleiden gelden op het domein van de oorspronkelijke logaritmische functies, dus voor $x>0$.

::::

```{admonition} Voorbeeld 1: logaritmische functies
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 4\ln(x)
$$

Pas de constantefactorregel toe en gebruik de standaardafgeleide van de natuurlijke logaritme:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 4\cdot\dfrac{1}{x} \\
&= \dfrac{4}{x}
\end{align*}
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3\cdot{}^{2}\log(x)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3\cdot{}^{2}\log(x)
$$

Pas de constantefactorregel toe en gebruik de standaardafgeleide van een logaritme met grondtal $2$:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 3\cdot\dfrac{1}{x\ln(2)} \\
&= \dfrac{3}{x\ln(2)}
\end{align*}
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\ln(x)-5\cdot{}^{3}\log(x)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\ln(x)-5\cdot{}^{3}\log(x)
$$

Differentieer beide termen afzonderlijk met behulp van de verschilregel en de constantefactorregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 2\cdot\dfrac{1}{x}-5\cdot\dfrac{1}{x\ln(3)} \\
&= \dfrac{2}{x}-\dfrac{5}{x\ln(3)}
\end{align*}
$$

```
````
