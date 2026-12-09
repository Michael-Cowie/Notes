<div align='center'>
    <h1> Eulers Number </h1>
</div>

Euler's number,

```math
e \approx 2.718281828\ldots
```

is one of the most important constants in mathematics. It appears throughout many different areas of mathematics. Unlike constants such as $\pi$, which emerges naturally from geometry and circles, the constant $e$ emerges from **growth, change and accumulation**. It is the natural base for describing continuous processes because it arises whenever quantities change proportionally to their current value.

The importance of $e$ comes from a remarkable property: the exponential function involving $e$ reproduces itself under differentiation. This single property causes $e$ to appear whenever systems change proportionally to their current state.

The central property of Euler's number is,

```math
\frac{d}{dx}e^x=e^x
```

The exponential function reproduces itself under differentiation. This means that its instantaneous rate of change is always equal to its current value. Euler's number is therefore more than simply a mathematical constant. It is the natural base for describing systems in which the rate of change depends on the quantity currently present.

<div align='center'>
    <img src='./images/e_to_x.gif' width='700'>
</div>

# The Origin of Euler's Number

Euler's number arises naturally from repeated compounding. Suppose \$1 earns 100% annual interest. If interest is compounded once per year, the balance after one year is,

```math
1(1+1)=2
```

After one year, there are \$2. If interest is compounded twice per year, each compounding period earns 50% interest. The resulting balance is,

```math
\left(1+\frac{1}{2}\right)^2=2.25
```

If interest is compounded four times annually, each period earns 25% interest,

```math
\left(1+\frac{1}{4}\right)^4=2.44140625
```

As the frequency of compounding increases, the balance approaches a limiting value. We can represent the balance after $n$ compounding periods as,

```math
\left(1+\frac{1}{n}\right)^n
```

Taking the limit as the number of compounding periods approaches infinity gives,

```math
\boxed{
e=\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n
}
```

This defines the mathematical foundation of continuous compounding. Rather than growth occurring in separate intervals, such as yearly, monthly or daily, interest is compounded continuously. As the frequency of compounding increases indefinitely, the resulting balance approaches $e$. Therefore, an initial investment of \$1, earning 100% annual interest compounded continuously, grows to approximately \$2.71828 after one year.

**Generalising the Compounding Formula**

We can extend this relationship to an arbitrary annual interest rate and period of time. The general formula for compound interest is,

```math
\boxed{
F=O\left(1+\frac{r}{n}\right)^{nt}
}
```

where 
- $O$ is the original investment
- $r$ is the annual interest rate expressed as a decimal 
- $n$ is the number of compounding periods per year
- $t$ is the time in years.
  
The interest rate for each individual compounding period is $r/n$, and the total number of compounding periods is $nt$.

For continuous compounding, the number of compounding periods approaches infinity. Taking the limit gives,

```math
\begin{aligned}
F
&=O\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^{nt}\\[8pt]
&=O\left(
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n
\right)^t
\end{aligned}
```

We now need to establish how the interest rate $r$ relates to the definition of Euler's number. Recall,

```math
\boxed{
e=\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n
}
```

Our current expression contains $r$ inside the fraction. To relate it to the definition of $e$, we can rearrange the exponent by introducing $r$ into it and compensating by raising the expression to the power of $r$,

```math
\begin{aligned}
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n
&=
\lim_{n\to\infty}
\left[
\left(1+\frac{r}{n}\right)^{\frac{n}{r}}
\right]^r
\end{aligned}
```

To simplify the expression inside the brackets, let,

```math
m=\frac{n}{r}
```

Rearranging,

```math
n=mr
```

Substituting this into the expression,

```math
\begin{aligned}
\left(1+\frac{r}{n}\right)^{\frac{n}{r}}
&=\left(1+\frac{r}{mr}\right)^m\\[6pt]
&=\left(1+\frac{1}{m}\right)^m
\end{aligned}
```

Since $r$ is a fixed positive constant, as $n$ approaches infinity, $m=n/r$ also approaches infinity. We can therefore apply the definition of Euler's number,

```math
\begin{aligned}
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n
&=
\left[
\lim_{m\to\infty}
\left(1+\frac{1}{m}\right)^m
\right]^r\\[8pt]
&=e^r
\end{aligned}
```

We have established the more general limit,

```math
\boxed{
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n=e^r
}
```

Returning to the compound interest formula, we can substitute this result,

```math
\begin{aligned}
F
&=O\left(
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n
\right)^t\\[8pt]
&=O(e^r)^t\\[6pt]
&=Oe^{rt}
\end{aligned}
```

This gives the continuous compounding formula,

```math
\boxed{
F=Oe^{rt}
}
```

The result demonstrates that continuous compounding is the limiting case of repeated discrete compounding. Euler's number provides the mathematical foundation for describing this process, while the annual interest rate and time determine the exponent.

**Understanding Continuous Compounding**

Consider an investment of \$250 earning 8% annual interest, **compounded continuously**, over three years. We can calculate the final balance using the formula we have just derived,

```math
\begin{aligned}
F&=250e^{0.08\times3}\\
&=250e^{0.24}\\
&\approx317.81
\end{aligned}
```

The final balance is approximately \$317.81. The interest earned is therefore the difference between the final balance and the original investment,

```math
\begin{aligned}
\text{Increase}
&=\text{Final}-\text{Original}\\
&=317.81-250\\
&\approx67.81
\end{aligned}
```

Expressing both quantities relative to the original investment,

```math
\begin{aligned}
\text{Final percentage}
&=\frac{317.81}{250}\times100\%\\
&\approx127.12\%\\[10pt]
\text{Percentage increase}
&=\frac{67.81}{250}\times100\%\\
&\approx27.12\%
\end{aligned}
```

The investment has increased by approximately 27.12%, but its final balance is approximately 127.12% of the original investment. This is because the growth factor $e^{0.24}\approx1.2712$ represents the final multiplication factor, rather than the percentage increase itself. The additional growth is approximately $0.2712$, or 27.12% of the original investment.

This example demonstrates that the distinction between the increase and the final quantity also applies to continuous exponential growth. The increase is measured relative to the original investment, whereas the final balance includes both the original investment and the accumulated interest.

Thus, $e$ arises naturally from the mathematics of continuous growth.

# Proportional Growth

The phrase *growth becomes proportional to current size* describes systems where the rate of change at any instant is directly proportional to the current value. In other words, the larger the quantity becomes, the faster it grows. This relationship is modelled by the differential equation,

```math
\frac{dy}{dt}=ky
```

At first, this equation might seem unfamiliar because we are differentiating with respect to time $t$, yet the right-hand side does not explicitly contain $t$. To understand why, we need to recognise that $y$ represents a quantity that changes over time. Therefore, $y$ is itself a function of $t$, even though we have not yet established its exact form. The notation $\frac{dy}{dt}$ tells us that we are measuring how quickly $y$ changes with respect to time, while $ky$ describes the resulting rate of change in terms of the current value of $y$. The equation therefore does not need to explicitly contain $t$ because it describes how the quantity changes, rather than specifying the quantity itself.

We can demonstrate this relationship using a function that satisfies the differential equation. Suppose,

```math
y=100e^{0.1t}
```

Differentiating with respect to $t$ gives,

```math
\begin{aligned}
\frac{dy}{dt}
&=100(0.1)e^{0.1t}\\
&=10e^{0.1t}
\end{aligned}
```

Since our original function is $y=100e^{0.1t}$, we can rewrite the derivative in terms of $y$,

```math
\begin{aligned}
\frac{dy}{dt}
&=0.1(100e^{0.1t})\\
&=0.1y
\end{aligned}
```

Notice that $t$ has disappeared from the expression, even though we differentiated with respect to $t$. This is because we have rewritten the derivative using the original quantity $y$. The derivative is still describing the rate of change with respect to time; we are simply expressing that rate in terms of the current value of the quantity.

Returning to the general differential equation,

```math
\frac{dy}{dt}=ky
```

Here,

- $y$ represents the current quantity.
- $t$ represents time.
- $\frac{dy}{dt}$ represents the instantaneous rate of change of the quantity with respect to time.
- $k$ is the proportionality constant, which determines the growth or decay rate.

The equation states that the instantaneous rate of change is proportional to the current quantity. When $k>0$, the quantity increases over time. When $k<0$, the quantity decreases over time. The important distinction is that $ky$ represents the **rate of change**, not the new total quantity.

For example, if,

```math
k=0.1\text{ hour}^{-1}
```

then,

```math
\frac{dy}{dt}=0.1y
```

This means that the quantity is increasing at an instantaneous rate equal to 10% of its current size per hour. The decimal growth rate $0.1$ is equivalent to a percentage growth rate of 10%,

```math
10\%=\frac{10}{100}=0.1
```

A larger quantity therefore produces a larger absolute increase, even though the proportional growth rate remains constant. For example, if a population contains 100 bacteria, its instantaneous growth rate is 10 bacteria per hour. If the population increases to 1,000 bacteria, its instantaneous growth rate becomes 100 bacteria per hour. The population grows increasingly quickly because the rate of growth depends on the current population.

Keep in mind when interpreting these graphs, the equation

```math
\frac{dy}{dt} = 0.1y
```

describes the relationship between the **original population**, y and its instantaneous rate of change, $\frac{dy}{dt}$.

So the two graphs represent,

- **Left Graph** - $y = 1000e^{0.1t}$ represents the population at each time.

- **Right Graph** - $\frac{dy}{dt} = 100e^{0.1t}$ represents how quickly that population is growing each time.

The important distinction is that $y$ on the right-hand side of the differential equation refers to the original function, not the $y$ axis on the derivative function. For example, when the population is $1,000$ bacteria.

```math
\frac{dy}{dt} = 0.1(1000) = 100
```

The population is $1,000$ bacteria and its instantaneous growth rate is $100$ bacteria per hour.

| Terminology | Original graph | Derivative graph |
|---|---|---|
| Horizontal axis (x-axis) | Time, \(t\) | Time, \(t\) |
| Vertical axis (y-axis) | Population, \(y\) | Growth rate, \(\frac{dy}{dt}\) |

<div align='center'>
    <img src='./images/26.png' width=800>
</div>

Many natural and mathematical systems can be modelled using proportional growth or decay.

- **Population growth:** A bacteria colony grows such that the number of new bacteria produced per unit time is proportional to the current population.
- **Radioactive decay:** The rate at which radioactive atoms decay is proportional to the number of radioactive atoms remaining.
- **Compound interest:** Money grows proportionally to the current balance when interest is compounded continuously.
- **Cooling:** Newton's law of cooling states that the rate of temperature change is proportional to the difference between an object's temperature and its surrounding temperature.

These examples demonstrate why exponential functions are so important when modelling continuous processes. In each case, the rate of change depends on the current state of the system, rather than being a fixed amount over time.

# Solving the Differential Equation

We have established that proportional growth can be represented by the differential equation,

```math
\frac{dy}{dt}=ky
```

We can solve this equation to determine the function that describes the quantity over time. First, separate the variables by moving all terms involving $y$ to one side and all terms involving $t$ to the other,

```math
\begin{aligned}
\frac{dy}{dt}&=ky\\[6pt]
\frac{1}{y}\,dy&=k\,dt
\end{aligned}
```

We can now integrate both sides,

```math
\int\frac{1}{y}\,dy
=
\int k\,dt
```

The integral of $1/y$ is the natural logarithm of the absolute value of $y$, while the integral of the constant $k$ is $kt$,

```math
\ln|y|=kt+C
```

Here, $C$ is the constant of integration. To isolate $y$, exponentiate both sides using the exponential function,

```math
\begin{aligned}
e^{\ln|y|}&=e^{kt+C}\\
|y|&=e^{kt}e^C
\end{aligned}
```

Since $e^C$ is itself a positive constant, we can combine the constants, including the possible sign of $y$, into a single arbitrary constant $A$, giving,

```math
\boxed{y=Ae^{kt}}
```


Since the exponential function is always positive, therefore $|y|$ is positive. This is the general solution to the differential equation. The result demonstrates that whenever a quantity changes proportionally to its current value, its behaviour follows an exponential function with base $e$.

**Introducing an Initial Condition**

The constant $A$ determines the initial quantity of the system. Suppose the initial quantity is $y_0$ when $t=0$. Substituting these values into the general solution gives,

```math
\begin{aligned}
y_0&=Ae^{k(0)}\\
y_0&=Ae^0\\
y_0&=A(1)\\
A&=y_0
\end{aligned}
```

Therefore, the solution becomes,

```math
\boxed{y(t)=y_0e^{kt}}
```

This is the general model for continuous exponential growth or decay. The initial quantity is multiplied by an exponential factor that determines how the system changes over time. When $k>0$, the exponential factor increases over time, producing exponential growth. When $k<0$, the exponential factor decreases over time, producing exponential decay.

# Why Euler's Number Is the Natural Exponential Base

We have now derived the exponential function directly from the differential equation describing proportional growth. But why does the solution specifically involve $e$, rather than another base such as $2$, $10$ or $100$? The answer comes from differentiation. Consider the general exponential function,

```math
f(x)=a^x
```

Its derivative is,

```math
\frac{d}{dx}a^x=\ln(a) \cdot a^x
```

Unlike $e^x$, the derivative of a general exponential function introduces an additional factor of $\ln(a)$. For the derivative to equal the original function, this additional factor must equal one,

```math
\ln(a)=1
```

Taking the exponential of both sides gives,

```math
a=e^1=e
```

Therefore, $e$ is the unique positive exponential base whose derivative is equal to the original function,

```math
\boxed{
\frac{d}{dx}e^x=e^x
}
```

This is what makes $e$ the natural exponential base in calculus.

**Expressing Other Exponential Functions Using $e$**

Although $e$ is the natural exponential base, other exponential functions can be rewritten in terms of $e$. For any positive base $a$,

```math
\boxed{
a^x=e^{x\ln(a)}
}
```

To demonstrate this identity, let,

```math
a^x=y
```

Take the natural logarithm of both sides,

```math
\begin{aligned}
\ln(a^x)&=\ln(y)\\
x\ln(a)&=\ln(y)
\end{aligned}
```

Exponentiate both sides,

```math
\begin{aligned}
e^{x\ln(a)}&=e^{\ln(y)}\\
&=y\\
&=a^x
\end{aligned}
```

Therefore,

```math
\boxed{
a^x=e^{x\ln(a)}
}
```

This identity allows any exponential function with a positive base to be expressed using $e$. It also explains why $e$ is so important when differentiating exponential functions. Applying the chain rule gives,

```math
\begin{aligned}
\frac{d}{dx}a^x
&=\frac{d}{dx}e^{x\ln(a)}\\
&=e^{x\ln(a)}\cdot\ln(a)\\
&=a^x\ln(a)
\end{aligned}
```

The natural logarithm of the base determines the additional factor introduced during differentiation. For $a=e$, this factor becomes,

```math
\ln(e)=1
```

Consequently, the derivative simplifies to the original function.

# Applications of Euler's Number

The properties of $e$ make it particularly useful for describing continuous processes. Consider a population that initially contains 1,000 bacteria and grows at a continuous proportional rate of 10% per hour.

We can represent this using,

```math
y(t)=1000e^{0.1t}
```

After five hours, the population becomes,

```math
\begin{aligned}
y(5)&=1000e^{0.1(5)}\\
&=1000e^{0.5}\\
&\approx1648.72
\end{aligned}
```

The population has increased from 1,000 to approximately 1,649 bacteria. Notice that the population does not increase by a fixed number of bacteria each hour. Instead, its growth rate continuously changes according to the current population. This is the defining characteristic of exponential growth.

The same mathematical model can be adapted to describe radioactive decay, continuously compounded interest and many other systems.

# Conclusion

Euler's number is one of the most important constants in mathematics because it provides the natural foundation for describing continuous change. It first emerges from the mathematics of repeated compounding, where increasing the frequency of compounding produces a limiting value of $e$. By generalising the compound interest formula, we can derive the continuous compounding model $F=Oe^{rt}$, showing how the interest rate and time determine the exponential growth factor.

More importantly, $e$ appears naturally when solving differential equations describing proportional growth and decay. These equations produce exponential functions of the form $Ae^{kt}$, demonstrating that $e$ is the natural base for modelling continuous processes.

Its defining property,

```math
\boxed{
\frac{d}{dx}e^x=e^x
}
```

means that the exponential function is its own derivative. Its rate of change is always equal to its current value. This property connects exponential growth, differentiation, integration and differential equations through a single mathematical constant.

Euler's number is therefore not simply a number that happens to appear in exponential functions. It is the natural mathematical language of continuous growth and change.