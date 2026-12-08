# 4.1 De kettingregel

````{admonition} Theorie
:class: tip, dropdown open

De **kettingregel** wordt gebruikt bij het differentiëren van een functie die bestaat uit een **functie van een functie**.

Als een functie bestaat uit een buitenste functie $f(u)$ en een binnenste functie $u(x)$, dan schrijven we:

$$
    f(x) = f(u(x))
$$

De afgeleide van $f(x)$ wordt dan gegeven door:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} 
$$

Dit betekent dat je eerst de **buitenste functie differentieert** en daarna vermenigvuldigt met de **afgeleide van de binnenste functie**.

````

## 4.1.1 De kettingregel - Machtsfuncties

```{admonition} Voorbeeld 1: kettingregel
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = (3x+2)^5
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= u^5 \\
u(x) &= 3x+2
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= 5u^4 \\
\dfrac{\dd u}{\dd x} &= 3
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= 5u^4 \cdot 3 \\
&= 15u^4
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = 15(3x+2)^4
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = (2x^2-3x+1)^4
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = (2x^2-3x+1)^4
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= u^4 \\
u(x) &= 2x^2-3x+1
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= 4u^3 \\
\dfrac{\dd u}{\dd x} &= 4x-3
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= 4u^3 \cdot (4x-3)
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = 4(4x-3)(2x^2-3x+1)^3
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \dfrac{1}{\sqrt{3x^2-2x+5}}
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \dfrac{1}{\sqrt{3x^2-2x+5}}
$$

Herschrijf eerst de functie als machtsfunctie:

$$
    f(x) = (3x^2-2x+5)^{-\frac{1}{2}}
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= u^{-\frac{1}{2}} \\
u(x) &= 3x^2-2x+5
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= -\dfrac{1}{2}u^{-\frac{3}{2}} \\
\dfrac{\dd u}{\dd x} &= 6x-2
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= -\dfrac{1}{2}u^{-\frac{3}{2}} \cdot (6x-2) \\
&= (1-3x)u^{-\frac{3}{2}}
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = (1-3x)(3x^2-2x+5)^{-\frac{3}{2}}
$$

Ofwel:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{1-3x}{(3x^2-2x+5)^{\frac{3}{2}}}
$$

```
````

## 4.1.2 De kettingregel - Goniometrische functies

```{admonition} Voorbeeld 1: kettingregel
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \sin(5x)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \sin(u) \\
u(x) &= 5x
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= \cos(u) \\
\dfrac{\dd u}{\dd x} &= 5
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= \cos(u) \cdot 5 \\
&= 5\cos(u)
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = 5\cos(5x)
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \cos(3x^2-2x)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \cos(3x^2-2x)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \cos(u) \\
u(x) &= 3x^2-2x
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= -\sin(u) \\
\dfrac{\dd u}{\dd x} &= 6x-2
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= -\sin(u) \cdot (6x-2)
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = (2-6x)\sin(3x^2-2x)
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \sin\left((2x^2-3)^3\right)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \sin\left((2x^2-3)^3\right)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \sin(u) \\
u(x) &= (2x^2-3)^3
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$. Bij het differentiëren van $u(x)$ moet opnieuw de kettingregel worden toegepast:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= \cos(u) \\
\dfrac{\dd u}{\dd x} &= 3(2x^2-3)^2 \cdot 4x \\
&= 12x(2x^2-3)^2
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= \cos(u) \cdot 12x(2x^2-3)^2
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = 12x(2x^2-3)^2 \cos\left((2x^2-3)^3\right)
$$

```
````

## 4.1.3 De kettingregel - Exponentiële functies

```{admonition} Voorbeeld 1: kettingregel
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = e^{4x}
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= e^u \\
u(x) &= 4x
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= e^u \\
\dfrac{\dd u}{\dd x} &= 4
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= e^u \cdot 4 \\
&= 4e^u
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = 4e^{4x}
$$

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3^{2x^2-5x}
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = 3^{2x^2-5x}
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= 3^u \\
u(x) &= 2x^2-5x
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= 3^u\ln(3) \\
\dfrac{\dd u}{\dd x} &= 4x-5
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= 3^u\ln(3) \cdot (4x-5)
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = (4x-5)\ln(3) \cdot 3^{2x^2-5x}
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = e^{\sqrt{4x^2+1}}
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = e^{\sqrt{4x^2+1}}
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= e^u \\
u(x) &= \sqrt{4x^2+1} \\
&= (4x^2+1)^{\frac{1}{2}}
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$. Bij het differentiëren van $u(x)$ moet opnieuw de kettingregel worden toegepast:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= e^u \\
\dfrac{\dd u}{\dd x} &= \dfrac{1}{2}(4x^2+1)^{-\frac{1}{2}} \cdot 8x \\
&= \dfrac{4x}{\sqrt{4x^2+1}}
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= e^u \cdot \dfrac{4x}{\sqrt{4x^2+1}}
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{4xe^{\sqrt{4x^2+1}}}{\sqrt{4x^2+1}}
$$

```
````

## 4.1.4 De kettingregel - Logaritmische functies

```{admonition} Voorbeeld 1: kettingregel
:class: dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \ln(5x+2)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \ln(u) \\
u(x) &= 5x+2
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= \dfrac{1}{u} \\
\dfrac{\dd u}{\dd x} &= 5
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= \dfrac{1}{u} \cdot 5 \\
&= \dfrac{5}{u}
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{5}{5x+2}
$$

Dit geldt voor het domein van de oorspronkelijke functie, dus $x> -\dfrac{2}{5}$.

```

````{admonition} Oefening 1
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \log_3(2x^2+5)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \log_3(2x^2+5)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \log_3(u) \\
u(x) &= 2x^2+5
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= \dfrac{1}{u\ln(3)} \\
\dfrac{\dd u}{\dd x} &= 4x
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= \dfrac{1}{u\ln(3)} \cdot 4x \\
&= \dfrac{4x}{u\ln(3)}
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{4x}{(2x^2+5)\ln(3)}
$$

```
````

````{admonition} Oefening 2
:class: important, dropdown

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \ln\left(3+\sqrt{2x^2+1}\right)
$$

```{dropdown} Uitwerking

Bereken de afgeleide van de volgende functie:

$$
    f(x) = \ln\left(3+\sqrt{2x^2+1}\right)
$$

Kies de buitenste functie $f(u)$ en de binnenste functie $u(x)$:

$$
\begin{align*}
f(u) &= \ln(u) \\
u(x) &= 3+\sqrt{2x^2+1} \\
&= 3+(2x^2+1)^{\frac{1}{2}}
\end{align*}
$$

Differentieer de functies $f(u)$ en $u(x)$. Bij het differentiëren van $u(x)$ moet opnieuw de kettingregel worden toegepast:

$$
\begin{align*}
\dfrac{\dd f}{\dd u} &= \dfrac{1}{u} \\
\dfrac{\dd u}{\dd x} &= \dfrac{1}{2}(2x^2+1)^{-\frac{1}{2}} \cdot 4x \\
&= \dfrac{2x}{\sqrt{2x^2+1}}
\end{align*}
$$

Toepassen van de kettingregel:

$$
\begin{align*}
\dfrac{\dd f}{\dd x} &= \dfrac{\dd f}{\dd u} \cdot \dfrac{\dd u}{\dd x} \\
&= \dfrac{1}{u} \cdot \dfrac{2x}{\sqrt{2x^2+1}} \\
&= \dfrac{2x}{u\sqrt{2x^2+1}}
\end{align*}
$$

$u$ invullen geeft:

$$
    \dfrac{\dd f}{\dd x} = \dfrac{2x}{(3+\sqrt{2x^2+1})\sqrt{2x^2+1}}
$$

```
````
