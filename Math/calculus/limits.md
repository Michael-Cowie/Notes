<div align='center'>
    <h1> Limits </h1>
</div>

Limits are not primarily concerned with equality at a point. Instead, **they describe how quantities behave as they move arbitrarily close to a point**. A limit is not the process of approaching (the verb), it is the result of that approach (the noun). Limits introduce a distinction between exact function values and nearby convergence behaviour. One of the most common conceptual difficulties is the interpretation of the notation.

```math
\lim_{x \rightarrow a } f(x) = L
```

as though it automatically means

```math
f(a) = L
```

These are fundamentally different statements. A limit describes the behaviour of function values near a point, while $f(a)$ describes the actual value of the function at the point itself. These statements are equal when the function is continuous at $a$. Therefore, **if the limit exists and the function is continuous at $a$**, then

```math
\lim_{x \to a} f(x) = f(a)
```

even though these are fundamentally different statements. The limit describes **convergence behaviour near a point, while the function describes the actual value at the point itself**. The entire conceptual structure of limits depends on separating these ideas clearly. Importantly, a limit does not mean "the value is never reached", rather it means **the definition of the limit does not require the value to be reached**.

A limit **is** an exact number. When,

```math
\lim_{h \rightarrow 0} g(h) = L
```

**exists**. $L$ is a specific **exact real number**. It is not approaching anything, convergence is the process used to define or compute the value, but the value itself is a number. The expression

```math
\lim_{x \rightarrow a} f(x) = L
```

should therefore be interpreted not as a statement of direct equality at a point, but a precise statement **about convergence**. Calculus is therefore not built on approximation alone, but on the rigorous study of behaviour under approach. This should be interpreted as "As $x$ gets arbitrarily close to $a$, $f(x)$ gets arbitrarily close to $L$". Note that nothing we're saying here within this definition involves the actual value of the function $f(x)$ at point $a$. **We do not care what $f(a)$ is**, it might not even exist. Here, we're trying to define what $f(x)$ means to approach something as $x$ approaches $a$.



<div align='center'>
    <h1> Convergence </h1>
</div>

A limit describes the value that a function's outputs converge toward as the inputs converge toward a particular point. **The limit is the thing being approached, not the thing doing the approaching**. This means that the focus is not on what occurs exactly at the point of interest, but rather on the behaviour surrounding it. To understand this distinction, consider the sequence

```math
0.9, 0.99, 0.999, 0.9999, ...
```

None of these numbers are equal to $1$. Every finite term remains strictly less than $1$. Nevertheless, the sequence clearly trends toward a single value. Mathematics expresses this by writing,

```math
\lim_{n \to \infty} 0.\underbrace{9\dots9}_{n \text{ digits }} = 1
```

alternatively,

```math
\lim_{n \to \infty} \left(1 - 10^{-n}\right) = 1
```

This statement does not claim that one of the finite terms eventually becomes equal to $1$. Rather, it states that the sequence becomes arbitrarily close to $1$ by continuing the process indefinitely. The important insight here is that limits are determined by nearby behaviour, not by whether the value is eventually attained. They're concerned with the existence of a unique target value toward which behaviour converges. This idea initially appears strange because ordinary intuition often associates mathematical exactness with direct equality at a point. However, limits define exact mathematical objects through convergence itself.

A similar idea appears in the expression

```math
\lim_{x \rightarrow \infty} \frac{1}{x} = 0
```

For every finite value of $x$,

```math
\frac{1}{x} > 0
```

The expression never becomes exactly equal to zero. Yet its values become arbitrarily small as $x$ grows larger. **The limit therefore states that the outputs converge toward zero, not that the expression literally becomes zero during the process**. This distinction between "becoming equal" and "converging toward" is one of the most important conceptual transitions in calculus.

<div align='center'>
    <h1> Function Values Versus Limit Values </h1>
</div>

One of the clearest demonstrations that limits are distinct from ordinary evaluation comes from functions that possess limits at points where the functions themselves are undefined.

Consider the function

```math
f(x) = \frac{x^2 - 1}{x - 1}
```

Factoring the numerator yields,

```math
f(x) = \frac{(x - 1)(x + 1)}{x - 1}
```

For every value $x \neq 1$, this simplifies to,

```math
f(x) = x + 1
```

Examining values near $x = 1$ shows the behaviour and convergence pattern clearly.

<div align='center'>
    <img src='./images/1.png'>
</div>

The outputs approach $2$ from both sides. Consequently,

```math
\lim_{x \rightarrow 1} \frac{x^2 - 1}{x - 1} = 2
```

However, substituting $x = 1$ directly into the original function produces

```math
f(x) = \frac{0}{0}
```

which is undefined. The limit exists even though the function value itself does not. This demonstrates that limits depend on nearby behaviour rather than the value at the point itself. **A limit is therefore a statement about convergence, not direct substitution**.

<div align='center'>
    <h1> Derivative as a Limiting Process </h1>
</div>

The derivative is one of the most important applications of limits. Conceptually, the derivative is intended to measure instantaneous rate of change. At first this idea appears contradictory because an ordinary slope requires two distinct points. A single point alone cannot produce rise over run because there is no interval over which to measure change. Calculus resolves this difficulty by examining the slopes between nearby points and then studying the limiting behaviour of those slopes as the interval between the points shrink indefinitely.

**The key idea is that the existence of a limit depends on nearby convergence behaviour, not on whether the limiting value is directly attained**. It only needs to describe a unique value all sufficiently close inputs force the expression toward. That number is then taken as the derivative because it is fully determined by the local behaviour of the function, even though the defining expression itself never needs to be evaluated at the limiting case.

Because the limit is not meant to describe a value the expression eventually attains, it is meant to describe the value the expression is forced toward by its surrounding behaviour. If every sufficiently close evaluation produces values arbitrarily close to one unique number, then mathematically there is no ambiguity left about what the expression is approaching, even if the expression is undefined at the limiting point itself.

Calculus treats the derivative as exact because the convergence of nearby secant slopes uniquely determines one value from the local behaviour of the function. The derivative is therefore not an approximation to a slope. The derivative is the exact number uniquely determined by the limiting behaviour of nearby secant slopes. It is the exact number forced by the limiting behaviour.

Calculus defines the derivative as the limit because the nearby secant slopes can converge toward one unique value as the interval width approaches zero. The derivative is therefore defined by,

```math
f'(x) = \lim_{h \rightarrow 0} \frac{f(x + h) - f(x)}{h}
```

The expression

```math
\frac{f(x + h) - f(x)}{h}
```

is called the difference quotient. It represents the slope of a secant line between two nearby points on the curve.

1. One point at $x$
2. Another point at $x + h$

For every finite nonzero value of $h$, this quantity is an ordinary average slope over a finite interval. **It is not yet the derivative**. To illustrate this, consider the function

```math
f(x) = x^3
```

Substituting into the difference quotient gives

```math
\frac{(x + h)^3 - x^3}{h}
```

Expanding the numerator produces

```math
\frac{x^3 + 3x^2h + 3xh^2 + h^3 -x^3}{h}
```

which simplifies to

```math
3x^2 + 3xh + h^2
```

This expression is exact for every nonzero value of $h$. Nothing has been discarded or approximated. Now consider the specific point at $x = 2$. The nearby secant slopes become,

```math
12 + 6h + h^2
```

Evaluating this expression for progressively smaller values of $h$ gives

<div align='center'>
    <img src='./images/2.png'>
</div>

Several important observations emerge,

1. No finite interval slope equals exactly $12$
2. Every finite secant slope differs slightly from $12$
3. As the interval width shrinks, the slopes converge toward one unique value

This limiting behaviour is expressed by

```math
\lim_{h \rightarrow 0} 12 + 6h + h^2 = 12
```

The derivative is therefore not merely a statement that the nearby slopes "become close" to $12$. Rather, calculus defines the derivative itself to be **this exact limiting value**.

Thus,

```math
f'(2) = 12
```

means that the **nearby secant slopes converge uniquely toward $12$ as the interval width approaches $0$**. This is an extremely important conceptual distinction. A derivative is not defined by a single finite interval, nor is it obtained from a literal secant slope. Instead, it is defined through a limit relationship involving infinitely shrinking nearby intervals. Consequently, the derivative may be described precisely as "A derivative at a point is the exact limiting value of nearby secant slopes as the interval width approaches $0$".

The derivative therefore originates from convergence behaviour. It is not itself a secant slope over a finite interval. **It is the unique value that nearby secant slopes converge toward as the interval width approaches zero**. Understanding why the derivative removes certain terms becomes clearer when considering different limits. Suppose the expression

```math
12 + 6h + h^2
```

is examined under two separate limiting processes. When

```math
h \rightarrow 0
```

the terms involving $h$ converge toward $0$, producing $12$. However, when

```math
h \rightarrow 2
```

the same terms converge toward

```math
6(2) + (2)^2 = 16
```

giving the limit $28 \ (12 + 16)$. Calculus asks "As $h$ gets arbitrarily close to 0, do these values settle toward one number?" This is the derivative and also the limit. This demonstrates that terms do not vanish inherently. Their behaviour depends entirely on the value toward which the variable is approaching. The derivative specifically studies behaviour as intervals collapse toward $0$, which is why the additional terms disappear in the limiting result.

Not every function possesses a derivative everywhere. Consider

```math
f(x) = \frac{1}{x - 10}
```

At $x = 10$, the function is undefined because division by $0$ occurs. Since the function itself fails to exist there, a derivative cannot exist there either. Its derivative is

```math
f'(x) = -\frac{1}{(x - 10)^2}
```

Substituting $x = 10$ again produces division by $0$. The derivative therefore also fails to exist at that point. A derivative exists only when nearby slopes converge toward a stable value.

<div align='center'>
    <h1> Limit Behaviour by Observation </h1>
</div>

This process involves,

1. What happens to the base.
2. What happens to the exponent.
3. Which parts of the expression dominate the long-term behaviour.

Understanding these patterns develops intuition for limits and convergence.

#### Expressions That Shrink Toward Zero

Consider,

```math
\left(\frac{1}{n}\right)^5
```

As $n \to \infty$ the quantity $\frac{1}{n}$ becomes smaller and smaller. Consequently,

```math
\left( \frac{1}{n} \right)^5 \to 0
```

This leads to an important general pattern.

```math
\begin{aligned}
\frac{1}{n^k} &\to 0 \\
\frac{1}{n} &\to 0 \\
\frac{1}{n^{100}} &\to 0
\end{aligned}
```

The larger the power in the denominator, the faster the expression shrinks.

#### Expressions That Grow Without Bound

Now consider

```math
n^5
```

As $n \to \infty$, the expression grows larger without bound. Therefore $n^5 \to \infty$. Likewise, $2^n$ also grows rapidly toward infinity because repeated multiplication by a number greater than $1$ causes exponential growth.

This leads to an important general pattern.

```math
\begin{aligned}
n^k &\to \infty \\
2^n &\to \infty \\
10^n &\to \infty
\end{aligned}
```

Exponential growth generally dominates polynomial growth for very large $n$.

#### Expressions of the Form $(1 + small)^{large}$

The most subtle and important limits often involve expressions where the base approaches $1$, while the exponent becomes very large.

Consider,

```math
\left( 1 + \frac{1}{n} \right)^n
```

The base,

```math
1 + \frac{1}{n} \to 1
```

The exponent,

```math
n \to \infty
```

At first glance, this appears to become $1^\infty$. However, this is called an indeterminate form. Indeterminate does not mean undefined. Instead it means that the limit cannot be determined simply by observing the separate pieces individually. In this case the balance between the base approaching $1$ and the exponent growing infinitely large creates the famous constant $e \approx 2.71828$.

Thus,

```math
\lim_{n \to \infty} \left( 1 + \frac{1}{n} \right)^n = e
```

#### When the Exponent Grows Faster

Examining,

```math
\left(1 + \frac{1}{n} \right)^{n^3}
```

Again,

- The base approaches $1$
- But now the exponent grows faster.

We can rewrite this as,

```math
\left( 1 + \frac{1}{n} \right)^{n^3} = \left( \left(1 + \frac{1}{n} \right)^n \right)^{n^{2}}
```

Because,

```math
\left(1 + \frac{1}{n} \right)^n \to e
```

the expression behaves approximately as

```math
e^{n^2}
```

which grows rapidly to $\infty$. Therefore,

```math
\left( 1 + \frac{1}{n} \right)^{n^3} \to \infty
```

This illustrates a crucial principle in limit analysis. **The long-term behaviour depends on which competing effect dominates the expression**.

#### Converging to a Finite Number

Not all limits approach $0$ or $\infty$. Many limits stabilize toward a finite number.

For example,

```math
\lim_{n \to \infty} \frac{2n + 1}{n}
```

Both numerator and denominator grow infinitely large. However, their growth rates are very similar.

Rewrite the expression as,

```math
\frac{2n + 1}{n} = \frac{2n}{n} + \frac{1}{n} = 2 + \frac{1}{n} 
```

Now we can observe that we have a constant $2$, while $\frac{1}{n} \to 0$. Therefore,

```math
\lim_{n \to \infty} = \frac{2n + 1}{n} = 2
```

#### Convergence at a Specific Point

```math
\lim_{x \to 2} x^2 + 1
```

As $x \to 2$ the function becomes closer and closer to $2^2 + 1 = 5$. Therefore,

```math
\lim_{x \to 2} x^2 + 1 = 5
```

In this example, the function itself is continuous, so the limit equals the actual function value. **Plugging in the value is not the definition of a limit, it is only a shortcut that works in certain cases**.

<div align='center'>
    <img src='./images/7.png'>
</div>

The outputs stabilized toward $5$ from both sides. This is what the limit describes.

A limit can exist even if the function is undefined at that point. Consider,

```math
\lim_{x \to 1} \frac{x^2 - 1}{x - 1}
```

By factoring it,

```math
\frac{(x - 1)(x + 1)}{x - 1}
```

For $x \neq 1$, this simplifies to $x + 1$. So near $x = 1$ the expression behaves like $x + 1$. Therefore,

```math
\lim_{x \to 1} \frac{x^2 - 1}{x - 1} = 2
```

A limit depends on nearby behaviour, not necessarily the value at the point itself.

<div align='center'>
    <h1> Limit Laws </h1>
</div>

Once the limit of simpler expressions is known, more complicated limits can often be evaluated using algebraic rules called limit laws. These laws allow limits to be broken into smaller parts that are easier to compute.

Assume

```math
\lim_{x \to a} f(x) = L
```

and

```math
\lim_{x \to a} g(x) = M
```

where both limits exist.

#### Constant Law

The limit of a constant is the constant itself.

```math
\lim_{x \to a}c = c
```

e.g.

```math
\lim_{x \to 5} 7 = 7
```

#### Constant Multiple Law

A constant can be factored out of a limit.

```math
\lim_{x \to a} cf(x) = c \cdot \lim_{x \to a} f(x)
```

e.g.

```math
\lim_{x \to 2} 3x = 3 \cdot \lim_{x \to 2} x
```

#### Sum Law

The limit of a sum is the sum of the individual limits.

```math
\lim_{x \to a} [f(x) + g(x)]
=
\lim_{x \to a} f(x) + \lim_{x \to a} g(x)
```

Where the individual limits exist, let them equal $L$ and $M$, respectively,

```math
= L + M
```

Example,

```math
\begin{aligned}
\lim_{x \to 3} (x^2 + x)
&= \lim_{x \to 3} x^2 + \lim_{x \to 3} x \\
&= 3^2 + 3 \\
&= 9 + 3 \\
&= 12
\end{aligned}
```

#### Difference Law

The limit of a difference is the difference of the individual limits.

```math
\lim_{x \to a} [f(x) - g(x)]
=
\lim_{x \to a} f(x) - \lim_{x \to a} g(x)
```

Where the individual limits exist, let them equal $L$ and $M$, respectively,

```math
= L - M
```

Example,

```math
\begin{aligned}
\lim_{x \to 4} (x^2 - x)
&= \lim_{x \to 4} x^2 - \lim_{x \to 4} x \\
&= 4^2 - 4 \\
&= 16 - 4 \\
&= 12
\end{aligned}
```

#### Product Law

The limit of a product is the product of the individual limits.

```math
\lim_{x \to a} [f(x)g(x)]
=
\left(\lim_{x \to a} f(x)\right)
\left(\lim_{x \to a} g(x)\right)
```

Where the individual limits exist, let them equal $L$ and $M$, respectively,

```math
= L \cdot M
```

Example,

```math
\begin{aligned}
\lim_{x \to 2} x(x + 1)
&= \left(\lim_{x \to 2} x\right)
\left(\lim_{x \to 2} (x + 1)\right) \\
&= 2 \cdot (2 + 1) \\
&= 2 \cdot 3 \\
&= 6
\end{aligned}
```

#### Quotient Law

The limit of a quotient is the quotient of the individual limits, provided the limit of the denominator is not zero.

```math
\lim_{x \to a} \frac{f(x)}{g(x)}
=
\frac{\displaystyle\lim_{x \to a} f(x)}
{\displaystyle\lim_{x \to a} g(x)}
=
\frac{L}{M}, \qquad M \neq 0
```

Where the individual limits exist, let them equal $L$ and $M$, respectively.

Example,

```math
\begin{aligned}
\lim_{x \to 2} \frac{x^2 + 1}{x + 3}
&=
\frac{\displaystyle\lim_{x \to 2} (x^2 + 1)}
{\displaystyle\lim_{x \to 2} (x + 3)} \\
&= \frac{2^2 + 1}{2 + 3} \\
&= \frac{5}{5} \\
&= 1
\end{aligned}
```

#### Power Law

The limit of a function raised to a constant power is equal to the limit of the function raised to that same power, provided the limit exists.

```math
\lim_{x \to a} [f(x)]^n
=
\left(\lim_{x \to a} f(x)\right)^n
=
L^n
```

Where $L$ represents the limit of $f(x)$.

Example,

```math
\begin{aligned}
\lim_{x \to 2} (x + 1)^3
&= (2 + 1)^3 \\
&= 3^3 \\
&= 27
\end{aligned}
```

#### Taking Out Components

Suppose we have,

```math
\lim_{h \to 0} f(x + h) \cdot g(x)
```

Notice that the limit is taken as $h \to 0$.

- $f(x + h)$ depends on $h$.
- $g(x)$ does not depend on $h$, because $x$ is being treated as fixed.

Therefore,

```math
\lim_{h \to 0} g(x) = g(x)
```

Applying the product law gives,

```math
\lim_{h \to 0} f(x + h) \cdot g(x) = \lim_{h \to 0} f(x+ h) \cdot \lim_{h \to 0} g(x)
```

Since $g(x)$ is constant with respect to $h$,

```math
= \lim_{h \to 0} f(x + h) \cdot g(x)
```

If $f$ is continuous at $x$, then

```math
\lim_{h \to 0} f(x + h) = f(x)
```

So,

```math
\lim_{h \to 0} f(x + h) \cdot g(x) = f(x) \cdot g(x)
```

# One-Sided Limits

So far, we have considered limits where a variable approaches a particular value without specifying the direction of approach. These are called two-sided limits, as they consider the behaviour of a function as the variable approaches a point from both directions.

For example,

```math
\lim_{x \to a} f(x) = L
```

For this limit to exist, the function must approach the same value, $L$, from both the left and right sides of $a$.

However, we can also examine the behaviour of a function as the variable approaches a particular value from just one direction. These are called one-sided limits.

There are two types,

**1. Left-Hand Limit**

The variable approaches $a$ using values smaller than $a$,

```math
\lim_{x \to a^-} f(x) = L
```

**2. Right-Hand Limit**

The variable approaches $a$ using values greater than $a$,

```math
\lim_{x \to a^+} f(x) = L
```

A two-sided limit exists only when both one-sided limits exist and are equal,

```math
\boxed{
\lim_{x \to a^-} f(x)
=
\lim_{x \to a^+} f(x)
=
L
}
```

## Left-Hand Limit

A left-hand limit describes the behaviour of a function as $x$ approaches a particular value from smaller values. We denote this using a minus sign,

```math
\lim_{x \to a^-} f(x) = L
```

The notation $a^-$ indicates that $x$ approaches $a$ from the left. In other words, $x<a$.

For example,

```math
\lim_{x \to 2^-} x^2
```

We examine values progressively closer to $2$, while remaining smaller than $2$.

```math
\begin{aligned}
f(1.9) &= 3.61 \\
f(1.99) &= 3.9601 \\
f(1.999) &= 3.996001
\end{aligned}
```

The outputs approach $4$. Therefore,

```math
\boxed{\lim_{x \to 2^-}x^2=4}
```

## Right-Hand Limit

A right-hand limit describes the behaviour of a function as $x$ approaches a particular value from greater values. We denote this using a plus sign,

```math
\lim_{x \to a^+} f(x) = L
```

The notation $a^+$ indicates that $x$ approaches $a$ from the right. In other words, $x>a$.

Consider the same example,

```math
\lim_{x \to 2^+}x^2
```

We now examine values progressively closer to $2$, while remaining greater than $2$.

```math
\begin{aligned}
f(2.1) &= 4.41 \\
f(2.01) &= 4.0401 \\
f(2.001) &= 4.004001
\end{aligned}
```

The outputs again approach $4$. Therefore,

```math
\boxed{\lim_{x \to 2^+}x^2=4}
```

## Relationship Between One-Sided and Two-Sided Limits

A two-sided limit exists if and only if both one-sided limits exist and approach the same finite value.

Mathematically,

```math
\lim_{x \to a} f(x) = L
```

if **and** only if,

```math
\begin{aligned}
\lim_{x \to a^-} f(x) &= L \\
\lim_{x \to a^+} f(x) &= L
\end{aligned}
```

This means that as the variable approaches $a$, the function must approach the same value regardless of whether we approach from the left or the right.

To understand why this distinction is important, consider the following function,

```math
f(x)=
\begin{cases}
-1 & x<0 \\
1 & x>0
\end{cases}
```

Remember that limits describing converging behaviour and we never evaluate the function at $x=0$.

**Left-Hand Limit**

As $x$ approaches zero from the left, we use increasingly small negative values of $x$. For example, $x=-1,-0.1,-0.01$, and so on. Regardless of how close $x$ gets to zero, the function remains equal to $-1$ because we never actually evaluate it as $x=0$. Therefore,

```math
\lim_{x \to 0^-} f(x) = -1
```


<div align='center'>
    <img src='./images/42.png'>
</div>

**Right-Hand Limit**

As $x$ approaches zero from the right, we use increasingly small positive values of $x$. For example, $x=1,0.1,0.01$, and so on. Regardless of how close $x$ gets to zero, the function remains equal to $1$. Therefore,

```math
\lim_{x \to 0^+} f(x) = 1
```

<div align='center'>
    <img src='./images/43.png'>
</div>

**Comparing the One-Sided Limits**

The two one-sided limits approach different values,

```math
\begin{aligned}
\lim_{x \to 0^-} f(x) &= -1 \\
\lim_{x \to 0^+} f(x) &= 1
\end{aligned}
```

Since the two limits disagree, there is no single value that the function approaches from both directions. Consequently,

```math
\boxed{\lim_{x \to 0} f(x) \text{ does not exist}}
```

Importantly, the function's actual value at zero is irrelevant to this conclusion. Even if we define $f(0)$ to be any real number, the two-sided limit still does not exist because the left-hand and right-hand limits remain different.

**Possible Outcomes of One-Sided Limits**

When evaluating a two-sided limit, there are several possible outcomes,

1. Both one-sided limits exist and approach the same finite value. The two-sided **limit exists**.
2. Both one-sided limits exist but approach different values. The two-sided limit **does not exist**.
3. One or both one-sided limits fail to approach a finite value. The two-sided finite limit **does not exist**.

One-sided limits therefore provide a more complete understanding of how functions behave around a particular point. They allow us to examine the behaviour from each direction independently before determining whether a two-sided limit exists.

**Connection to Differentiation**

This distinction is particularly important when studying derivatives. A derivative is defined through a limiting process involving a difference quotient, where the interval between two points approaches zero.

The interval can approach zero from either the positive or negative direction. For a derivative to exist, both one-sided limits of the difference quotient must approach the same finite value.

If they approach different values, the derivative does not exist, even if the function itself is continuous at that point.

# One-Sided Derivatives

In the derivative definition,

```math
f'(x)=\lim_{h \to 0}\frac{f(x+h)-f(x)}{h}
```

we have not specified which direction $h$ approaches zero from. This is intentional because the derivative requires us to examine both positive and negative values of $h$.

## Approaching Zero From the Positive Direction

When

```math
h \to 0^+
```

$h$ is positive. Consequently, $x+h$ represents a point to the right of $x$.

The difference quotient measures the slope of a secant line using a point to the right of the point of interest. We define this as the right-hand derivative,

```math
f'_+(x)=\lim_{h \to 0^+}\frac{f(x+h)-f(x)}{h}
```

## Approaching Zero From the Negative Direction

When

```math
h \to 0^-
```

$h$ is negative. Consequently, $x+h$ represents a point to the left of $x$.

The difference quotient measures the slope of a secant line using a point to the left of the point of interest. We define this as the left-hand derivative,

```math
f'_-(x)=\lim_{h \to 0^-}\frac{f(x+h)-f(x)}{h}
```

Both processes examine the behaviour of nearby secant slopes, but they approach the point from opposite directions.

## When Does a Derivative Exist?

For an ordinary two-sided derivative to exist, both one-sided derivatives must exist and converge to the same finite value. That is,

```math
f'_-(x)=f'_+(x)
```

When this condition is satisfied, the derivative is defined as their common value,

```math
f'(x)=f'_-(x)=f'_+(x)
```

**If the two values disagree, the derivative does not exist**. This is important because a function can approach a point continuously while still failing to possess a derivative there. Consider the function

```math
f(x)=|x|
```

At $x=0$, the function forms a sharp corner. We can express the absolute value function as

```math
f(x)=
\begin{cases}
-x & x<0 \\
x & x\geq 0
\end{cases}
```

To understand whether a derivative exists at zero, we must examine both directions.

**Left-hand derivative**

When $h<0$, we know that the absolute value of a negative number is its opposite. Therefore,

```math
|h|=-h
```

Starting with the derivative definition,

```math
\begin{aligned}
f'_-(0)
&=\lim_{h \to 0^-}\frac{f(0+h)-f(0)}{h} \\[6pt]
&=\lim_{h \to 0^-}\frac{|0+h|-|0|}{h} \\[6pt]
&=\lim_{h \to 0^-}\frac{|h|-0}{h} \\[6pt]
&=\lim_{h \to 0^-}\frac{-h}{h} = \frac{+}{-} \\[6pt]
&=\lim_{h \to 0^-}(-1) \\[6pt]
&=-1
\end{aligned}
```

Therefore, the left-hand derivative is,

```math
\boxed{f'_-(0)=-1}
```

**Right-hand derivative**

When $h>0$, we know that the absolute value of a positive number is the number itself. Therefore,

```math
|h|=h
```

Starting with the derivative definition,

```math
\begin{aligned}
f'_+(0)
&=\lim_{h \to 0^+}\frac{f(0+h)-f(0)}{h} \\[6pt]
&=\lim_{h \to 0^+}\frac{|0+h|-|0|}{h} \\[6pt]
&=\lim_{h \to 0^+}\frac{|h|-0}{h} \\[6pt]
&=\lim_{h \to 0^+}\frac{h}{h} = \frac{+}{+} \\[6pt]
&=\lim_{h \to 0^+}1 \\[6pt]
&=1
\end{aligned}
```

Therefore, the right-hand derivative is,

```math
\boxed{f'_+(0)=1}
```

**Comparing the One-Sided Derivatives**

We have obtained two different values,

```math
\begin{aligned}
f'_-(0)&=-1 \\
f'_+(0)&=1
\end{aligned}
```

Consequently,

```math
\boxed{f'(0)\text{ does not exist}}
```

The function itself is continuous at zero. In fact,

```math
\begin{aligned}
\lim_{x \to 0}|x|
&=|0| \\
&=0
\end{aligned}
```

However, its **derivative does not exist because the slopes approaching zero from either direction do not converge toward the same value**. This demonstrates an important distinction, 

- Continuity requires the function values to converge toward the same value from both directions. 
- Differentiability requires the nearby secant slopes to converge toward the same value from both directions.

A function must be continuous at a point to be differentiable there, but continuity alone does not guarantee differentiability.

<div align='center'>
    <h1> Formal Definition </h1>
</div>

Here we will construct a formal definition to prove,

```math
\lim_{x \rightarrow c} f(x) = L
```

Let $f: A \to \mathbb{R}$ and let $c$ be a limit point of $A$. This means,

- $f$ is a function
- Its inputs come from a set $A$
- Its outputs are real numbers $\mathbb{R}$

Then we say

```math
\lim_{x \to c} f(x) = L
```

If for all $\varepsilon > 0$, there exists some $\delta > 0$ such that for every $x \in A$ for which

```math
0 < |x - c| < \delta
```

we have

```math
|f(x) - L| < \varepsilon
```

In this case, we also say,

```math
\lim_{x \rightarrow c} f(x)
```

**converges** to $L$.

Equivalently,

```math
\forall \varepsilon > 0,\ 
\exists \delta > 0
\ \text{such that}\
0 < |x-c| < \delta
\Rightarrow
|f(x)-L| < \varepsilon
```

Where,

- $\forall$ means "For all"
- $\exists$ means "Exists"
- $\epsilon$ is the distance away in the $y$ axis from the limit $L$.
- $c$ is the value being approached
- $x$ is a value on the $x$ axis, but $|x - c|$ is the distance from $c$.
- $\delta$ is the distance away from $c$

This means, for every tolerance $\epsilon$, I can find some neighbourhood around $c$ where the function properly behaves. The keyword here "exists", implies only requiring one $\delta$ to satisfy the definition. It does not mean every possible $\delta$ works, not that larger $\delta$s must work.

It's similar to saying "There exists a shoe that fits you". You cannot refute that by bringing me a shoe that does not fit, the statement was never "every shoe fits". Similarly, you cannot choose a large $\delta$ that makes the definition untrue.

**This formalizes the idea that $x$ gets arbitrarily close to $c$, the function values are forced arbitrarily close to $L$**. The entire intuitive meaning is that when $x$ is sufficiently close to $c$, $f(x)$ is forced to be close to $L$. A limit is not about reaching $c$ or evaluating $f(c)$, it is about controlling nearby behaviour.

1. We think of $\varepsilon$ as a sort of tolerance. An allowed distance from the limit.
2. We think of $\delta$ as a closeness to the limit point $c$.

<div align='center'>
    <img src='./images/3.png' width='400'>
</div>

In the following example, we can choose a value $x$ that satisfies $0 < |x - c| < \delta$. This will result in $f(x)$ being within the range $L - \varepsilon < f(x) < L + \varepsilon$ and therefore $| f(x) - L| < \varepsilon$

<div align='center'>
    <img src='./images/4.png' width='400'>
</div>

Keep in mind $\varepsilon$ is configurable and therefore can be made larger or smaller in order to satisfy the criteria. Here, we're trying to make $\varepsilon$ smaller and smaller to show the converging behaviour, this will result in a smaller $x$ value and therefore a reduced $\delta$ value.

Keep in mind, there does not have to be a single $\delta$, but rather, a $\delta$ for each $\varepsilon > 0$.

To show the limit of a function does **not** equal $L$, we must prove the negation of the definition. That is,

There exists $\varepsilon > 0$, such that for every $\delta > 0$ there exists some $x \in A$ with $0 < |x - c| < \delta$, such that $|f(x) - L| \geq \varepsilon.$

This has some slight modifications from the original definition,

1. **For all** $\varepsilon > 0$ has changed into **there exists** $\varepsilon > 0$.
2. **There exists** $\delta$ becomes **for every** $\delta$.
3. **For every** $x$ becomes **there exists** $x$.
4. $|f(x) - L| < \varepsilon$ becomes $|f(x) - L| \geq \varepsilon$

This is interpreted as choosing an $x$-value which satisfies $|f(x) - L| \geq \varepsilon$.

In the following example, $\varepsilon$ satisfies these criteria.

<div align='center'>
    <img src='./images/5.png' width='400'>
</div>

However, if we widen $\varepsilon$, we can now choose an $x$ value where $|f(x) - L| \geq \varepsilon$. As we only need to choose some $\varepsilon$ where the definition fails for it to completely fail.

<div align='center'>
    <img src='./images/6.png' width='400'>
</div>

#### Proof Example

Let $f(x) = 4x + 1$. Prove

```math
\lim_{x \rightarrow 3} f(x) = 13
```

In the actual limit definition, **we get to choose** $\delta$ after $\varepsilon$ is given. We control $|c - x|$ by picking a sufficiently small $\delta$ to guarantee that every $x$ in that punctured interval satisfies $|f(x) -L| < \varepsilon$.

Essentially, in the $\epsilon \ \delta$ definition, the challenger gives you any $\varepsilon > 0$ such that,

- If $x$ is within $\delta$ of $c$, which is to say $|x - c| < \delta$
- Then $f(x)$ is within $\varepsilon$ of $L$, which is to say $|f(x) - L| < \varepsilon$

Since you get to pick $\delta$, you're in control of how close $x$ must be to $c$. By choosing a small enough $\delta$, you can force $x$ to be very close to $c$, which in turn forces $f(x)$ to be close to $L$.

To help find a $\delta$, it can be helpful to assume $|f(x) - L| < \varepsilon$ is already true and unwind this to find a suitable $\delta$ by solving for $|x - c|$.

We have

```math
\begin{aligned}
|f(x)-L| &< \varepsilon \\
|4x+1-13| &< \varepsilon \\
|4x-12| &< \varepsilon \\
4|x-3| &< \varepsilon \\
|x-3| &< \frac{\varepsilon}{4}
\end{aligned}
```

So let $\delta = \frac{\varepsilon}{4}$. Keep in mind here our limit is $3$ and therefore we intentionally structured this to become $|x - 3|$ to fulfill $|x - c|$, where $c$ is the value being approached. This is interpreted as only considering $x$ values that are within $\frac{\varepsilon}{4}$ distance from $3$.

That is to say,

```math
0 < |x - c| < \delta \\
0 < |x - 3| < \frac{\varepsilon}{4}
```

Now we can continue the proof.

Proof that

```math
\lim_{x \rightarrow 3} 4x + 1 = 13
```

Let $\varepsilon > 0$. Set $\delta = \frac{\varepsilon}{4}$

Then for all $x$ satisfying $0 < |x - 3| < \delta$, we have

```math
\begin{align*}
|f(x) - L| &= |4x + 1 - 13| \\
&= |4x - 12| \\
&= 4|x - 3| \\
&< 4\delta && \text{(since } |x-3| < \delta\text{)} \\
&= 4 \cdot \frac{\varepsilon}{4} \\
&= \varepsilon
\end{align*}
```

Also read as,

```math
|f(x) - L| = 4|x - 3| < 4\delta = 4 \cdot \frac{\varepsilon}{4} = \varepsilon
```

Therefore, $|f(x) - L| < \varepsilon$ and so

```math
\lim_{x \rightarrow 3} 4x + 1 = 13
```

This means the following,

For any given $\epsilon > 0$, we have successfully found a $\delta$ with the property that as long as $x$ is within $\delta$ of $3$, the function value $f(x)$ is guaranteed to be within $\varepsilon$ of $13$.

In other words, we can make $f(x)$ as close to $13$ as we want (Within any $\varepsilon$) by restricting $x$ to be sufficiently close to $3$. This is exactly what the $\epsilon \ \delta$ definition of limit requires. Therefore, the limit is proven.

## Direct Substitution

Direct substitution is often the simplest method for evaluating limits. It involves replacing the variable with the value it approaches and evaluating the resulting expression. **When a function is continuous** at the point being approached, direct substitution can be used to determine its limit.

For example,

```math
\begin{aligned}
\lim_{x \to 2}(x^2+3x)
&=2^2+3(2)\\
&=4+6\\
&=10
\end{aligned}
```

However, **direct substitution does not always produce a meaningful result**. In particular, substituting a value may produce an indeterminate form, such as $0/0$. This does not necessarily mean the limit does not exist, rather, further algebraic manipulation or investigation may be required to determine its value.

For example,

```math
\lim_{x \to 0}\frac{x^2-4x}{x}
```

Direct substitution produces $\frac{0}{0}$, so we must first simplify the expression before evaluating the limit. **It is important to distinguish between a function being undefined at a particular point and its limit not existing at that point**. A limit can exist even when the original function is undefined at the value being approached. Therefore, direct substitution is a useful starting point when evaluating limits, but it is not universally applicable. When substitution produces an indeterminate form or the function behaves differently from either direction, further investigation is necessary.

<div align='center'>
    <h1> Examples </h1>
</div>

## Example 1: Evaluating a Two-Sided Limit

Evaluate,

```math
\lim_{x \to 3}(2x^2+4x-1)
```

Since this is a polynomial, it is continuous everywhere. We can therefore substitute the approaching value directly.

```math
\begin{aligned}
\lim_{x \to 3}(2x^2+4x-1)
&=2(3)^2+4(3)-1 \\
&=18+12-1 \\
&=29
\end{aligned}
```

Therefore,

```math
\boxed{\lim_{x \to 3}(2x^2+4x-1)=29}
```

The function approaches $29$ from both directions.

## Example 2: Evaluating a Left-Hand Limit

Evaluate,

```math
\lim_{x \to 2^-}(x^2+3x)
```

The negative sign indicates that $x$ approaches $2$ from smaller values. Since the expression is continuous, we can substitute directly.

```math
\begin{aligned}
\lim_{x \to 2^-}(x^2+3x)
&=2^2+3(2) \\
&=4+6 \\
&=10
\end{aligned}
```

Therefore,

```math
\boxed{\lim_{x \to 2^-}(x^2+3x)=10}
```

## Example 3: Evaluating a Right-Hand Limit

Evaluate,

```math
\lim_{x \to 2^+}(x^2+3x)
```

The positive sign indicates that $x$ approaches $2$ from greater values. Again, the function is continuous.

```math
\begin{aligned}
\lim_{x \to 2^+}(x^2+3x)
&=2^2+3(2) \\
&=4+6 \\
&=10
\end{aligned}
```

Therefore,

```math
\boxed{\lim_{x \to 2^+}(x^2+3x)=10}
```

Both directions converge toward the same value. Consequently, the two-sided limit exists.

## Example 4: A Two-Sided Limit That Does Not Exist

Consider the function,

```math
f(x)=
\begin{cases}
2x+1 & x<1 \\
x+4 & x\geq 1
\end{cases}
```

Determine whether the following limit exists,

```math
\lim_{x \to 1}f(x)
```

We must examine both directions independently.

**Left-hand limit**

For $x<1$, we use the expression $2x+1$. Think of inputting the value $0.99999...$ into the function. This will evaluate to the choice of $x < 1$ inside of $f(x)$ when evaluating $x \to 1^-$.

```math
\begin{aligned}
\lim_{x \to 1^-}f(x)
&=2(1)+1 \\
&=3
\end{aligned}
```

**Right-hand limit**

For $x \ge 1$, we use the expression $x+4$. Think of inputting the value $1.000001...$ into the function. This will evaluate to the choice of $x \ge 1$ inside of $f(x)$ when evaluating $x \to 1^+$.

```math
\begin{aligned}
\lim_{x \to 1^+}f(x)
&=1+4 \\
&=5
\end{aligned}
```

The results are different,

```math
\begin{aligned}
\lim_{x \to 1^-}f(x)&=3 \\
\lim_{x \to 1^+}f(x)&=5
\end{aligned}
```

Therefore,

```math
\boxed{\lim_{x \to 1}f(x)\text{ does not exist}}
```

The function approaches different values depending on the direction of approach.

## Example 5: A Limit That Exists Even Though the Function Is Undefined

Evaluate,

```math
\lim_{x \to 4}\frac{x^2-16}{x-4}
```

Direct substitution produces,

```math
\frac{4^2-16}{4-4}=\frac{0}{0}
```

This is an indeterminate form. We can factorise the numerator,

```math
\begin{aligned}
\frac{x^2-16}{x-4}
&=\frac{(x-4)(x+4)}{x-4} \\
&=x+4 \qquad (x\neq 4)
\end{aligned}
```

We can now evaluate the limit,

```math
\begin{aligned}
\lim_{x \to 4}\frac{x^2-16}{x-4}
&=\lim_{x \to 4}(x+4) \\
&=4+4 \\
&=8
\end{aligned}
```

Therefore,

```math
\boxed{\lim_{x \to 4}\frac{x^2-16}{x-4}=8}
```

Although the original function is undefined at $x=4$, its outputs converge toward $8$ from both directions.

## Example 6: Infinite One-Sided Limits

Evaluate,

```math
\lim_{x \to 0^+}\frac{1}{x}
```

As $x$ approaches zero from the positive direction, the denominator becomes increasingly small while remaining positive.

Consider,

```math
\begin{aligned}
f(0.1)&=10 \\
f(0.01)&=100 \\
f(0.001)&=1000
\end{aligned}
```

The outputs increase without bound. Therefore,

```math
\boxed{\lim_{x \to 0^+}\frac{1}{x}=+\infty}
```

However, approaching zero from the negative direction produces,

```math
\boxed{\lim_{x \to 0^-}\frac{1}{x}=-\infty}
```

The two directions behave differently. Consequently, the two-sided limit does not exist as a finite real number.

## Example 7: Differentiation Using First Principles

Use the limit definition of a derivative to differentiate,

```math
f(x)=x^2
```

The derivative definition is,

```math
f'(x)=\lim_{h \to 0}\frac{f(x+h)-f(x)}{h}
```

First, substitute the function,

```math
\begin{aligned}
f'(x)
&=\lim_{h \to 0}\frac{(x+h)^2-x^2}{h}
\end{aligned}
```

Expand the numerator,

```math
\begin{aligned}
&=\lim_{h \to 0}\frac{x^2+2xh+h^2-x^2}{h} \\
&=\lim_{h \to 0}\frac{2xh+h^2}{h}
\end{aligned}
```

Factorise and cancel $h$,

```math
\begin{aligned}
&=\lim_{h \to 0}(2x+h)
\end{aligned}
```

Now evaluate the limit,

```math
\begin{aligned}
f'(x)&=2x+0 \\
&=2x
\end{aligned}
```

Therefore,

```math
\boxed{f'(x)=2x}
```

The cancellation of $h$ is valid because the original difference quotient is considered for $h\neq 0$. We never substitute $h=0$ into the original expression. Instead, we simplify the expression for nonzero $h$, then evaluate its limiting behaviour as $h$ approaches zero.


## Example 8: A Function That Is Continuous and Differentiable at a Point

Consider,

```math
f(x)=3x^2+2x
```

Determine the derivative at $x=2$ using first principles. We begin with,

```math
f'(2)=\lim_{h \to 0}\frac{f(2+h)-f(2)}{h}
```

Calculate each function value,

```math
\begin{aligned}
f(2+h)
&=3(2+h)^2+2(2+h) \\
&=12+12h+3h^2+4+2h \\
&=16+14h+3h^2
\end{aligned}
```

And,

```math
f(2)=3(2)^2+2(2)=16
```

Substitute into the difference quotient,

```math
\begin{aligned}
f'(2)
&=\lim_{h \to 0}\frac{16+14h+3h^2-16}{h} \\
&=\lim_{h \to 0}\frac{14h+3h^2}{h} \\
&=\lim_{h \to 0}(14+3h) \\
&=14
\end{aligned}
```

Therefore,

```math
\boxed{f'(2)=14}
```

Because the simplified difference quotient approaches $14$ from both positive and negative values of $h$, the derivative exists. The instantaneous gradient of the function at $x=2$ is therefore $14$.

## Example 9: A Piecewise Function That Is Continuous and Differentiable

Consider the piecewise function,

```math
f(x)=
\begin{cases}
x^2 & x<1 \\
2x-1 & x\geq 1
\end{cases}
```

Determine whether the function is continuous and differentiable at $x=1$.

**Step 1: Check continuity**

For continuity, we require,

```math
\lim_{x \to 1}f(x)=f(1)
```

First, calculate the left-hand limit,

```math
\lim_{x \to 1^-}x^2=1
```

Now calculate the right-hand limit,

```math
\lim_{x \to 1^+}(2x-1)=1
```

The two-sided limit therefore exists,

```math
\lim_{x \to 1}f(x)=1
```

The actual function value is,

```math
f(1)=2(1)-1=1
```

Therefore,

```math
\lim_{x \to 1}f(x)=f(1)=1
```

The function is continuous at $x=1$.

**Step 2: Check differentiability**

Now we examine the left-hand and right-hand derivatives.

For $x<1$, the function is $x^2$, so,

```math
f'_-(1)=\lim_{h \to 0^-}\frac{(1+h)^2-1}{h}
```

Expanding,

```math
\begin{aligned}
f'_-(1)
&=\lim_{h \to 0^-}\frac{1+2h+h^2-1}{h} \\
&=\lim_{h \to 0^-}(2+h) \\
&=2
\end{aligned}
```

For $x>1$, the function is $2x-1$,

```math
f'_+(1)=\lim_{h \to 0^+}\frac{2(1+h)-1-1}{h}
```

Simplifying,

```math
\begin{aligned}
f'_+(1)
&=\lim_{h \to 0^+}\frac{2h}{h} \\
&=2
\end{aligned}
```

Both one-sided derivatives agree,

```math
\begin{aligned}
f'_-(1)&=2 \\
f'_+(1)&=2
\end{aligned}
```

Therefore,

```math
\boxed{f'(1)=2}
```

The function is both continuous and differentiable at $x=1$. This example demonstrates that even when a function is defined using different expressions on either side of a point, it can still be continuous and differentiable if the function values and the limiting slopes agree.
