+++
title = "A weird formula for solving quadratic equations"
date = "2026-12-25"
author = "Sovenok-Hacker"
+++

I think everyone remembers the good old closed-form expression for the zeros of a quadratic trinomial $ax^2+bx+c$:

$$x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}$$

It is easy to derive by completing the square and taking a square root, everyone learned it in school, and it feels like such a fundamental thing that there couldn't be another way to express these roots - yet almost no one knows that this formula has a "twin":

$$ M = -\frac{b}{2a} $$
$$ E = \sqrt{M^2-\frac{c}{a}} $$
$$ x = M \pm E $$

Unlike the classic formula that has almost no intuition, this can be easily explained informally: $M$ is the $x$-coordinate of the parabola's vertex, and $E$ is the distance from the vertex's projection on the $x$-axis to the roots!

In fact, this formula typically requires operating on smaller numbers than the classic formula, especially when $a \in \mathbb{N}$ shares a factor with both $b$ and $c$, or when $b$ is an even number.

For instance, solving $5x^2 - 30x + 29 = 0$ via $M \pm E$ gives $M = 3$ and $E = \sqrt{9 - \frac{29}{5}} = \frac{4}{\sqrt{5}}$ (never touching anything larger than $45$), whereas the classic discriminant computes $30^2 - 4 \cdot 5 \cdot 29 = 900 - 580 = 320$.

Okay, nice, but intuition $\neq$ correctness, so let me give an absolutely rigorous algebraic derivation.

## Proof
Start with an equation $ax^2+bx+c=0$ ($a \neq 0$, $x \in \mathbb{C}$).

* __Necessity__ \
Assume the existence of roots $x_1,x_2 \in \mathbb{C}$ (possibly equal). \
Define $M$ as the arithmetic mean of the roots, so that:
$$M-x_1=x_2-M$$
Transforming this equality results in:
$$2M=x_1+x_2$$
By Vieta's formulas, $x_1+x_2=-\frac{b}{a}$, so:
$$2M=-\frac{b}{a}$$
Dividing both sides by $2$:
$$\boxed{M=-\frac{b}{2a}}$$
Since these differences are equal, define:
$$E=M-x_1=x_2-M$$
Following from the definition of $E$:
$$x_1=M-E \quad \text{and} \quad x_2=M+E$$
So the product of roots is:
$$x_1 x_2 = (M-E)(M+E) = M^2 - E^2$$
But by Vieta's formulas again:
$$x_1 x_2 = \frac{c}{a}$$
So
$$\frac{c}{a}=M^2-E^2$$
$$E^2 = M^2 - \frac{c}{a}$$
$$\boxed{E=\sqrt{M^2-\frac{c}{a}}}$$
(fixing either branch of the complex square root) \
So, recalling the property of $E$, if the roots exist, then they are exactly:
$$\boxed{x_1=M-E \quad \text{and} \quad x_2=M+E} \quad \square$$

* __Sufficiency__ \
Sufficiency is proved by direct substitution ($x=M \pm E$). \
__For $x = M-E$__:
$$a(M - E)^2 + b(M - E) + c =$$
$$= a(M^2 - 2ME + E^2) + bM - bE + c =$$
$$= a\left(2M^2 - 2ME - \frac{c}{a}\right) - 2aM^2 + 2aME + c = 0 \quad \square$$
__For $x = M+E$__:
$$a(M + E)^2 + b(M + E) + c =$$
$$= a(M^2 + 2ME + E^2) + bM + bE + c =$$
$$= a\left(2M^2 + 2ME - \frac{c}{a}\right) - 2aM^2 - 2aME + c = 0 \quad \square$$

In terms of sets, if $X$ is the set of all roots, the necessity part shows that:
$$X \subseteq \{M-E, M+E\}$$
And the sufficiency part:
$$\{M-E, M+E\} \subseteq X$$

So, $X = \{M-E, M+E\}$ by the *Axiom of Extensionality*. $\blacksquare$
