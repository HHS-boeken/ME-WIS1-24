# 2.6 Exponentiële functies

::::{admonition} Theorie
:class: tip, dropdown open

Bij het differentiëren van exponentiële functies maken we onderscheid tussen een **exponentiële functie met grondtal $e$** en een **exponentiële functie met grondtal $a$**.

**Exponentiële functie met grondtal $e$**

Als de functie wordt gegeven door:

$$
    f(x) = e^x
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = e^x
$$

De exponentiële functie met grondtal $e$ is dus gelijk aan haar eigen afgeleide.

**Exponentiële functie met grondtal $a$**

Als de functie wordt gegeven door:

$$
    f(x) = a^x
$$

dan is de afgeleide van deze functie:

$$
    \dfrac{\dd f}{\dd x} = a^x\ln(a)
$$

Hierbij geldt dat $a>0$ en $a\neq 1$. De notatie $\ln(a)$ staat voor de natuurlijke logaritme van het grondtal $a$ en is een constante.

Als $a>1$, dan is de afgeleide positief. Als $0<a<1$, dan is de afgeleide negatief.

**Constantefactorregel, somregel en verschilregel**

Als een exponentiële functie wordt vermenigvuldigd met een constante, blijft deze constante bij het differentiëren staan. Bij een som of verschil van functies differentieer je iedere term afzonderlijk. Een constante term heeft als afgeleide nul.

Als de functie wordt gegeven door:

$$
    f(x) = ce^x+d\cdot a^x+b
$$

dan volgt met behulp van de constantefactorregel, somregel en verschilregel:

$$
    \dfrac{\dd f}{\dd x} = ce^x+d\cdot a^x\ln(a)
$$

Hierbij zijn $b$, $c$ en $d$ constanten.

::::

```{admonition} Voorbeeld 1: exponentiële functies
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 4\cdot 3^x
$$

Pas de constantefactorregel toe en gebruik de standaardafgeleide van een exponentiële functie met grondtal $3$:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 4\cdot\dfrac{\dd (3^x)}{\dd x} \\
&= 4\cdot 3^x\ln(3)
\end{align*}
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = -5e^x
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = -5e^x
$$

Pas de constantefactorregel toe en gebruik de standaardafgeleide van de exponentiële functie met grondtal $e$:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= -5\cdot\dfrac{\dd (e^x)}{\dd x} \\
&= -5e^x
\end{align*}
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\cdot 5^x-3e^x+4
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 2\cdot 5^x-3e^x+4
$$

Differentieer de termen afzonderlijk met behulp van de somregel, verschilregel en constantefactorregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= 2\cdot 5^x\ln(5)-3\cdot e^x+0 \\
&= 2\cdot 5^x\ln(5)-3e^x
\end{align*}
$$

```
````
