<div align='center'>
    <h1> Integration by Parts </h1>
</div>

Integration by parts is a method of integration used to evaluate integrals involving the product of two functions. It is particularly useful when differentiating one part of the expression makes it simpler, while the other part can be integrated relatively easily. For example, consider integrals such as,

```math
\int xe^x\,dx
```

```math
\int x\cos x\,dx
```

```math
\int x\ln x\,dx
```

These integrals involve products of functions that cannot be integrated directly using the basic integration rules. Integration by parts provides a way to transform these expressions into simpler integrals. The method is derived from the **product rule of differentiation**. By rearranging the product rule and integrating both sides, we obtain a formula that allows us to transfer differentiation from one function to another.


To understand integration by parts, we first need to revisit the product rule. When differentiating the product of two functions,

- $u(x)$
- $v(x)$
  
The product rule states,

```math
\frac{d}{dx}(uv)
=
u\frac{dv}{dx}
+
v\frac{du}{dx}
```

This tells us that the derivative of a product is the first function multiplied by the derivative of the second, plus the second function multiplied by the derivative of the first.

<div align='center'>
    <img src='./images/29.png' width=400>
</div>

### Deriving the Integration by Parts Formula

We can rearrange the product rule to isolate the term containing the derivative of $v$,

```math
u\frac{dv}{dx}
=
\frac{d}{dx}(uv)
-
v\frac{du}{dx}
```

Now integrate both sides with respect to $x$,

```math
\int u\frac{dv}{dx}\,dx
=
\int\frac{d}{dx}(uv)\,dx
-
\int v\frac{du}{dx}\,dx
```

Consider the middle integral,

```math
\int\frac{d}{dx}(uv)\,dx
```

Integration is the inverse operation of differentiation. We are looking for a function whose derivative is the expression being integrated. In this case, the function $uv$ already satisfies this condition because its derivative is precisely the expression inside the integral. Therefore, by the Fundamental Theorem of Calculus,

```math
\int\frac{d}{dx}(uv)\,dx=uv+C
```

Substituting this into our equation gives,

```math
\int u\frac{dv}{dx}\,dx
=
uv-\int v\frac{du}{dx}\,dx+C
```

This is the integration by parts relationship expressed entirely using explicit derivative notation.

### Introducing Differential Notation

The integration by parts formula is conventionally written using differential notation,

```math
\boxed{
\int u\,dv=uv-\int v\,du
}
```

Here, $du$ and $dv$ are conventional shorthand for the corresponding derivatives with respect to $x$, together with the differential of the independent variable,

```math
dv=\frac{dv}{dx}\,dx
```

```math
du=\frac{du}{dx}\,dx
```

Consequently, the conventional formula is equivalent to the explicit derivative form,

```math
\boxed{
\int u\frac{dv}{dx}\,dx
=
uv-\int v\frac{du}{dx}\,dx+C
}
```

The differential notation makes the formula more compact, but the underlying relationship comes from the product rule and the Fundamental Theorem of Calculus. Importantly, this derivation does not require treating a derivative as an ordinary fraction or cancelling $dx$. We can establish the formula entirely through differentiation and integration before introducing the shorthand.


The integration by parts formula is,

```math
\int u\,dv=uv-\int v\,du
```

Each component has a specific meaning,

- $u$ is the part of the integrand that we choose to differentiate.
- $du$ is obtained by differentiating $u$.
- $v$ is obtained by integrating $dv$.
- $dv$ is the remaining part of the integrand, including $dx$, that we choose to integrate.

The process can be summarised in four steps,

1. **Identify $u$ and $dv$** — split the integrand into two parts.
2. **Differentiate $u$** — calculate $du$.
3. **Integrate $dv$** — calculate $v$.
4. **Apply the formula** — substitute the values into $\int u\,dv=uv-\int v\,du$ and evaluate the remaining integral.

### Choosing $u$ and $dv$

The functions $u$ and $v$ in the generalised formula represent arbitrary suitable differentiable functions. When applying the formula to a particular integral, we must choose functions whose product with the appropriate derivative recreates the original integrand. In other words, we are looking for a decomposition satisfying,

```math
f(x)=u(x)\frac{dv}{dx}
```

There may be multiple valid ways to split an integrand into these components. However, some choices make the resulting integral considerably easier to evaluate than others. A useful guideline is the **LIATE rule**, which gives a general preference for **selecting $u$**,

<div align='center'>
    <img src='./images/30.png' width=600>
</div>

When an integrand contains multiple types of functions, we generally choose $u$ from the category appearing earlier in this list. LIATE is a guideline rather than an absolute rule. The best choice ultimately depends on which selection produces the simplest remaining integral.

### Definite Integration by Parts — Understanding the Limits

When using integration by parts with a definite integral, we evaluate the resulting expression using the original integration limits.

Unlike $u$-substitution, integration by parts does not introduce a new independent variable. We continue integrating with respect to $x$, and both $u$ and $v$ remain functions of $x$,

```math
u=u(x)
\qquad
v=v(x)
```

Therefore, the integration limits do not need to be transformed.

For a definite integral with lower limit $a$ and upper limit $b$, the integration by parts formula becomes,

```math
\boxed{
\int_a^b u\frac{dv}{dx}\,dx
=
\left[uv\right]_a^b
-
\int_a^b v\frac{du}{dx}\,dx
}
```

The notation $\left[uv\right]_a^b$ means evaluating the product at the upper limit and subtracting its value at the lower limit,

```math
\left[uv\right]_a^b
=
u(b)v(b)-u(a)v(a)
```

#### Example — Definite Integration by Parts

Evaluate,

```math
\int_1^2 x\ln(x)\,dx
```

**Step 1 — Choose $u$ and $dv/dx$**

We want their product to recreate the original integrand,

```math
u\frac{dv}{dx}=x\ln(x)
```

Choose,

```math
u(x)=\ln(x)
\qquad
\frac{dv}{dx}=x
```

**Step 2 — Differentiate $u$ and integrate $dv/dx$**

```math
\frac{du}{dx}=\frac{1}{x}
\qquad
v=\int x\,dx=\frac{x^2}{2}
```

**Step 3 — Apply integration by parts**

```math
\begin{aligned}
\int_1^2 x\ln(x)\,dx
&=\left[\frac{x^2}{2}\ln(x)\right]_1^2
-\int_1^2\frac{x^2}{2}\cdot\frac{1}{x}\,dx\\
&=\left[\frac{x^2}{2}\ln(x)\right]_1^2
-\frac12\int_1^2x\,dx
\end{aligned}
```

Evaluate both terms,

```math
\begin{aligned}
&=\left[\frac{x^2}{2}\ln(x)-\frac{x^2}{4}\right]_1^2\\
&=\left(2\ln(2)-1\right)
-\left(-\frac14\right)\\
&=2\ln(2)-\frac34
\end{aligned}
```

Therefore,

```math
\boxed{
\int_1^2 x\ln(x)\,dx
=
2\ln(2)-\frac34
}
```

Notice that we retained the original integration limits, $1$ and $2$, throughout the calculation. We do not transform the limits because integration by parts does not change the integration variable. The key distinction is that integration by parts changes the form of the integrand, whereas $u$-substitution changes the integration variable.

<div align='center'>
    <h1> Examples </h1>
</div>

### Example 1 — Basic Integration by Parts

Evaluate,

```math
\int xe^x\,dx
```

**Step 1 — Identify $u$ and $dv$**

We first recognise that the integrand is the product of two functions,

```math
xe^x=x\cdot e^x
```

We want to choose $u$ and $dv/dx$ such that their product recreates our original integrand,

```math
u\frac{dv}{dx}=xe^x
```

We choose,

```math
u(x)=x
```

```math
\frac{dv}{dx}=e^x
```

This is a suitable choice because differentiating $x$ simplifies it to $1$, while integrating $e^x$ leaves it unchanged. We can now express the derivative of $v$ using differential shorthand,

```math
dv=e^x\,dx
```

**Step 2 — Differentiate $u$**

Differentiate our chosen function $u(x)=x$,

```math
\frac{du}{dx}=1
```

Using differential shorthand,

```math
du=dx
```

**Step 3 — Integrate $dv$**

We have,

```math
dv=e^x\,dx
```

To obtain $v$, integrate both sides,

```math
v=\int e^x\,dx
```

Therefore,

```math
v=e^x
```

We have now established all four components,

```math
\begin{aligned}
u&=x\\
\frac{du}{dx}&=1\\
\frac{dv}{dx}&=e^x\\
v&=e^x
\end{aligned}
```

**Step 4 — Apply the integration by parts formula**

Recall the generalised formula,

```math
\int u\frac{dv}{dx}\,dx
=
uv-\int v\frac{du}{dx}\,dx+C
```

Substitute our chosen functions and derivatives,

```math
\int xe^x\,dx
=
xe^x-\int e^x(1)\,dx
```

Simplify,

```math
\begin{aligned}
\int xe^x\,dx
&=xe^x-\int e^x\,dx\\
&=xe^x-e^x+C\\
&=e^x(x-1)+C
\end{aligned}
```

Therefore,

```math
\boxed{
\int xe^x\,dx=e^x(x-1)+C
}
```

### Example 2 — Trigonometric Integration

Evaluate,

```math
\int x\cos x\,dx
```

**Step 1 — Identify $u$ and $dv$**

We recognise that the integrand is the product of an algebraic function and a trigonometric function,

```math
x\cos x=x\cdot\cos x
```

We want to choose $u$ and $dv/dx$ such that,

```math
u\frac{dv}{dx}=x\cos x
```

Using LIATE, we choose the algebraic function as $u$,

```math
u(x)=x
```

The remaining function becomes,

```math
\frac{dv}{dx}=\cos x
```

Expressing this using differential shorthand,

```math
dv=\cos x\,dx
```

**Step 2 — Differentiate $u$**

```math
\frac{du}{dx}=1
```

Therefore,

```math
du=dx
```

**Step 3 — Integrate $dv$**

```math
v=\int\cos x\,dx
```

Therefore,

```math
v=\sin x
```

We now have,

```math
\begin{aligned}
u&=x\\
\frac{du}{dx}&=1\\
\frac{dv}{dx}&=\cos x\\
v&=\sin x
\end{aligned}
```

**Step 4 — Apply the integration by parts formula**

```math
\int x\cos x\,dx
=
x\sin x-\int\sin x(1)\,dx
```

Simplify,

```math
\begin{aligned}
\int x\cos x\,dx
&=x\sin x-\int\sin x\,dx\\
&=x\sin x+\cos x+C
\end{aligned}
```

Therefore,

```math
\boxed{
\int x\cos x\,dx=x\sin x+\cos x+C
}
```

### Example 3 — Integrating a Logarithmic Function

Evaluate,

```math
\int\ln x\,dx
```

**Step 1 — Identify $u$ and $dv$**

Although this integral does not initially appear to contain a product, we can rewrite it by multiplying by $1$,

```math
\int\ln x\cdot1\,dx
```

We want to choose $u$ and $dv/dx$ such that,

```math
u\frac{dv}{dx}=\ln x
```

Using LIATE, we choose the logarithmic function as $u$,

```math
u(x)=\ln x
```

The remaining factor is $1$,

```math
\frac{dv}{dx}=1
```

Expressing this using differential shorthand,

```math
dv=1\,dx=dx
```

**Step 2 — Differentiate $u$**

```math
\frac{du}{dx}=\frac{1}{x}
```

Therefore,

```math
du=\frac{1}{x}\,dx
```

**Step 3 — Integrate $dv$**

```math
v=\int 1\,dx
```

Therefore,

```math
v=x
```

We now have,

```math
\begin{aligned}
u&=\ln x\\
\frac{du}{dx}&=\frac{1}{x}\\
\frac{dv}{dx}&=1\\
v&=x
\end{aligned}
```

**Step 4 — Apply the integration by parts formula**

```math
\int\ln x\,dx
=
x\ln x-\int x\left(\frac{1}{x}\right)\,dx
```

Simplify,

```math
\begin{aligned}
\int\ln x\,dx
&=x\ln x-\int 1\,dx\\
&=x\ln x-x+C
\end{aligned}
```

Therefore,

```math
\boxed{
\int\ln x\,dx=x\ln x-x+C
}
```

This result is valid for $x>0$, where the natural logarithm is defined.

### Example 4 — Applying Integration by Parts Repeatedly

Evaluate,

```math
\int x^2e^x\,dx
```

**First application**

We recognise the integrand as the product of an algebraic function and an exponential function,

```math
x^2e^x=x^2\cdot e^x
```

We want to choose $u$ and $dv/dx$ such that,

```math
u\frac{dv}{dx}=x^2e^x
```

Using LIATE, we choose,

```math
u(x)=x^2
```

And,

```math
\frac{dv}{dx}=e^x
```

Therefore,

```math
dv=e^x\,dx
```

Differentiate $u$,

```math
\frac{du}{dx}=2x
```

Therefore,

```math
du=2x\,dx
```

Integrate $dv$,

```math
v=\int e^x\,dx=e^x
```

We now have,

```math
\begin{aligned}
u&=x^2\\
\frac{du}{dx}&=2x\\
\frac{dv}{dx}&=e^x\\
v&=e^x
\end{aligned}
```

Apply integration by parts,

```math
\begin{aligned}
\int x^2e^x\,dx
&=x^2e^x-\int e^x(2x)\,dx\\
&=x^2e^x-2\int xe^x\,dx
\end{aligned}
```

The remaining integral still contains a product, so we apply integration by parts again.

**Second application**

Consider the remaining integral,

```math
\int xe^x\,dx
```

We want to choose $u$ and $dv/dx$ such that,

```math
u\frac{dv}{dx}=xe^x
```

Choose,

```math
u(x)=x
```

And,

```math
\frac{dv}{dx}=e^x
```

Therefore,

```math
dv=e^x\,dx
```

Differentiate $u$,

```math
\frac{du}{dx}=1
\qquad
du=dx
```

Integrate $dv$,

```math
v=e^x
```

Apply integration by parts,

```math
\begin{aligned}
\int xe^x\,dx
&=xe^x-\int e^x(1)\,dx\\
&=xe^x-e^x+C
\end{aligned}
```

**Substitute the result into the original integral**

Recall,

```math
\int x^2e^x\,dx
=
x^2e^x-2\int xe^x\,dx
```

Substitute our second result,

```math
\begin{aligned}
\int x^2e^x\,dx
&=x^2e^x-2(xe^x-e^x)+C\\
&=x^2e^x-2xe^x+2e^x+C\\
&=e^x(x^2-2x+2)+C
\end{aligned}
```

Therefore,

```math
\boxed{
\int x^2e^x\,dx=e^x(x^2-2x+2)+C
}
```

This example demonstrates how integration by parts can be applied repeatedly until the remaining integral becomes straightforward.

### Example 5 — Definite Integration by Parts

Evaluate,

```math
\int_0^1 xe^x\,dx
```

**Step 1 — Identify $u$ and $dv$**

We recognise the integrand as,

```math
xe^x=x\cdot e^x
```

We want to choose $u$ and $dv/dx$ such that,

```math
u\frac{dv}{dx}=xe^x
```

Choose,

```math
u(x)=x
```

And,

```math
\frac{dv}{dx}=e^x
```

Therefore,

```math
dv=e^x\,dx
```

**Step 2 — Differentiate $u$**

```math
\frac{du}{dx}=1
\qquad
du=dx
```

**Step 3 — Integrate $dv$**

```math
v=\int e^x\,dx=e^x
```

We now have,

```math
\begin{aligned}
u&=x\\
\frac{du}{dx}&=1\\
\frac{dv}{dx}&=e^x\\
v&=e^x
\end{aligned}
```

**Step 4 — Apply the integration by parts formula**

For a definite integral, we evaluate the resulting expression at the original upper and lower limits,

```math
\begin{aligned}
\int_0^1 xe^x\,dx
&=\left[xe^x\right]_0^1-\int_0^1 e^x\,dx\\
&=\left[xe^x-e^x\right]_0^1\\
&=\left[e^x(x-1)\right]_0^1
\end{aligned}
```

Evaluate at the upper and lower limits,

```math
\begin{aligned}
&=e^1(1-1)-e^0(0-1)\\
&=0-(-1)\\
&=1
\end{aligned}
```

Therefore,

```math
\boxed{
\int_0^1 xe^x\,dx=1
}
```

Unlike substitution, integration by parts does not require us to transform the limits. We continue using the original variable and its original limits throughout.