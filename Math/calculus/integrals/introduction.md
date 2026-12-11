<div align='center'>
    <h1> Integrals </h1>
</div>

Outside of calculus, the word **integration** refers broadly to the process of combining parts into a whole. In simple terms, it describes the act of assembling many small contributions into a single unified quantity. You could integrate information, integrate systems or integrate components in engineering. In each case, the meaning is conceptually the same, **a collection of small parts is combined to produce a single overall object**.

- **Integral** - The **result** of accumulation. For a definite integral, it is the numerical value, e.g. the accumulated area.

- **Integration** - The **process** of finding an integral, either by evaluating a definite integral or by finding an antiderivative.

This interpretation carries directly into mathematics when the goal is to measure quantities that emerge from continuous variation. In particular, the problem of **area under a curve** can be understood as a form of integration in this general sense, the **total area is constructured from infinitely many infinitesimal contributions**.

To formalise this idea, consider a function $f(x)$ defined on an interval $[a, b]$. The quantity we wish to define is the area under the curve $y = f(x)$. Since this region is not composed of simple geometric shapes, it is approximated using shapes whose areas are known exactly, rectangles. The interval is divided into subintervals of equal width

```math
\Delta x = \frac{b - a}{n}
```

<div align='center'>
    <img src='./images/36.png' width=500>
</div>

On each subinterval, a sample point $x^\ast_i$ is chosen, producing a rectangle of height $f(x^\ast_i)$ and width $\Delta x$. The area of this rectangle is $f(x^\ast_i) \Delta x$, where $x_i^\ast$ is a sample point in the $i$-th subinterval, it's the $x$-coordinate associated with the $i$-th interval. The asterisk means that the same point on each subinterval is the same because you could choose,

1. The left endpoint, which underestimates the area.
2. The right endpoint, which overestimates the area.
3. A midpoint, which is generally a closer approximation.

The important distinction is that the midpoint determines the height of the rectangle, not its width or horizontal position. So if the midpoint is chosen, each width will be $\frac{\Delta x}{2}$ on each side of the midpoint.

<div align='center'>
    <img src='./images/37.png' width=800>
</div>

However, the remarkable fact is that although these choices give different finite sums, **they all converge to the same limit for continuous functions**. Summing over all subintervals produces a finite approximation.

```math
S_n = \sum_{i=1}^n f(x_i^\ast) \Delta x
```

This process does not yet define the integral, it defines a sequence of approximations.

```math
S_1, S_2, S_3, ... 
```

<div align='center'>
    <img src='./images/integration_sum.gif' width='400'>
</div>

Each term refines the previous one by using more, thinner rectangles. The idea of integration is then expressed through a limiting process. If these approximations approach a stable value as $n$ increases without bound, **that value is defined to be the integral**. Thus, integration means **take increasingly finer finite approximations to the area, and define the integral to be the number those approximations approach.**

```math
\int_a^b f(x) \ dx = \lim_{n \to \infty} S_n
```

In this sense, integration is the process of replacing a complicated geometric quantity with a limit of increasingly refined finite sums. The integral is not one infinite sum, but rather the limiting value of an infinite sequence of finite approximations, much in the same way that constants such as $e$ are defined through limitlike,

```math
e = \lim_{n \to \infty} \left( 1 + \frac{1}{n} \right)^n
```

<div align='center'>
    <h1> Differentiation and Integration Are Different Constructions </h1>
</div>

A common source of confusion when learning integration is to approach it as though it were simply the difference quotient performed backwards. This is understandable because differentiation and integration are closely connected, and both involve limits. However, they begin with different mathematical questions and are defined through different limiting processes.

- Differentiation asks how quickly a function changes at a particular point. 
- Integration asks how much a quantity accumulates over an interval. 

These are not the same question, and neither definition is obtained by reversing the other.

### Differentiation - A Local Rate of Change

Consider a function,

```math
y=x^2
```

To determine how quickly $y$ changes relative to $x$, we compare the function's values at two nearby inputs. We introduce a small change $h$ in the input and calculate the corresponding change in the output,

```math
\frac{f(x+h)-f(x)}{h}
```

The derivative is defined by taking the limit as the input separation approaches zero,

```math
\begin{aligned}
f'(x)
&=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}\\
&=\lim_{h\to0}\frac{(x+h)^2-x^2}{h}\\
&=\lim_{h\to0}(2x+h)\\
&=2x
\end{aligned}
```

The difference quotient compares nearby function values and divides their difference by the corresponding change in the input. Its limit gives the instantaneous rate of change at a point. The important point is that the derivative is local, it describes the behaviour of the function at a particular input.

### Integration - Accumulation Over an Interval

Integration begins with a different construction. Instead of comparing two nearby function values, we divide an interval into many small pieces and add the contribution from each piece. For a function $f(x)$, a typical contribution has the form,

```math
f(x_i^*)\Delta x
```

Here, $f(x_i^*)$ is the height of a rectangle and $\Delta x$ is its width. Adding the contributions gives a Riemann sum,

```math
S_n=\sum_{i=1}^{n}f(x_i^*)\Delta x
```

The definite integral is the limit of these sums as the partition becomes increasingly fine,

```math
\int_a^b f(x)\,dx
=
\lim_{n\to\infty}
\sum_{i=1}^{n}f(x_i^*)\Delta x
```

The integral is therefore global over the interval, it combines contributions from across the interval into one accumulated quantity. It is important not to confuse the fact that both definitions involve limits with the idea that they are the same process.

| Differentiation | Integration |
|---|---|
| Compares nearby function values | Adds contributions across an interval |
| Uses a difference quotient | Uses a sum of function values multiplied by widths |
| Takes the distance $h$ towards zero | Takes the partition widths towards zero |
| Finds an instantaneous rate of change | Finds an accumulated quantity |

The difference quotient,

```math
\lim_{h\to0}\frac{f(x+h)-f(x)}{h}
```

**does not become an integral by simply reversing its steps**. Integration has its own definition through Riemann sums. The connection between the two is established by the Fundamental Theorem of Calculus, after both constructions have been defined. This is why it is useful to learn accumulation independently of the difference quotient before studying how the two operations are connected.

Notice what happened. **We did not define integration by reversing the difference quotient**. We first defined accumulation using Riemann sums. We then used the difference quotient to investigate how the accumulated quantity changes when its endpoint moves. The result is that the derivative of the accumulation function recovers the original integrand. This is the first part of the Fundamental Theorem of Calculus.

The other part tells us that if $F'(x)=f(x)$, then the accumulated quantity between two endpoints can be calculated from the difference in the antiderivative,

```math
\boxed{\int_a^b f(x)\,dx=F(b)-F(a)}
```

The theorem connects two independently defined ideas. 

- Accumulation through integration
- Instantaneous change through differentiation. 
  
It does not make their definitions identical!

<div align='center'>
    <h1> Connecting Accumulation and Differentiation  </h1>
</div>

Suppose we have a particle that is travelling at a constant velocity of $2\,\frac{m}{s}$ for $8$ seconds.

<div align='center'>
    <img src='./images/12.png' width=600>
</div>

<div align='center'>
What is the displacement after $8$ seconds?
<br><br>
</div>

We can solve this problem simply by considering the units. Displacement is calculated by multiplying velocity by time,

```math
2\,\frac{m}{s}\times 8\,s
=2\,\frac{m}{\cancel{s}}\times 8\,\cancel{s}
=16\,m
```

As it turns out, **the signed area beneath a velocity-time graph represents displacement**. This relationship also appears in many other areas of mathematics and science, such as 

- Electrical charge accumulated from current
- Population growth accumulated from a growth rate
- Energy transferred through power over time.

The key is to understand the units. Multiplying the units on the vertical axis by the units on the horizontal axis gives us the resulting unit.

<div align='center'>
    <img src='./images/13.png' width=600>
</div>

We can consider more complex examples, such as the following,

<div align='center'>
    <img src='./images/14.png' width=600>
</div>

Since the area beneath the velocity-time graph represents displacement, we can use simple geometry to calculate the total displacement. In this example, the graph is made up of a rectangle and a triangle, so we can calculate their combined area,

```math
\begin{aligned}
\text{Displacement}
&=16\,m+\frac{1}{2}\times 8\,s\times 2\,\frac{m}{s}\\
&=16\,m+8\,m\\
&=24\,m
\end{aligned}
```

The real complexity arises when we encounter a curved line.

<div align='center'>
    <img src='./images/15.png' width=600>
</div>

Suppose we want to calculate the area beneath this curve. One approach is to divide the region into eight smaller sections and estimate the total area by adding together the areas of individual rectangles.

<div align='center'>
    <img src='./images/16.png' width=600>
</div>

```math
\text{Estimated area}=\sum_{t=0}^{7}f(t)\Delta t
```

Although this provides a reasonable estimate, each rectangle fits the curve imperfectly, leaving a small margin of error. The narrower we make the rectangles, the more accurately their combined area approximates the area beneath the curve.

<div align='center'>
    <img src='./images/17.png' width=600>
</div>

The key idea is to make the width of each rectangle, $\Delta t$, progressively smaller, much like the process used when defining a derivative. As we increase the number of rectangles, each rectangle becomes narrower, allowing our approximation to follow the curve more closely. In the limit, as $\Delta t$ approaches zero, the sum of these rectangles approaches the exact area beneath the curve. This limiting process introduces the idea of a differential. Rather than using a finite interval $\Delta t$, we use the differential $dt$ to represent an infinitesimally small change in our independent variable. In this example, our independent variable is $t$, rather than $x$, so we use $dt$ instead of $dx$.

Adding together an increasingly large number of rectangles would be impractical. Fortunately, calculus introduces a new symbol, resembling an elongated $S$, to represent continuous summation,

```math
\int
```

Similar to the summation symbol $\sum$, the integral symbol can have a specified starting and ending point. In our example, we want to calculate the area between $t=0$ and $t=8$, which is written as,

```math
\int_0^8
```

This represents the continuous accumulation of area across the interval from $0$ to $8$. Recall that our previous estimate used the expression,

```math
\text{Estimated area}=\sum_{t=0}^{7}f(t)\Delta t
```

Here, we are adding together rectangular areas, each calculated by multiplying its height by its width. The integral follows the same underlying idea, except that we consider the limiting process as the widths of the rectangles approach zero. We therefore write,

```math
\int_0^8 f(t)\,dt
```

### Connecting Accumulation and Differentiation

We are now going to introduce a function $A(t)$, which represents the area accumulated beneath our curve from the starting point $t=0$ up to any given time $t$. We do not yet know the exact expression for $A(t)$. However, we can consider how much the accumulated area changes over a small time interval $\Delta t$. This change can be approximated by the area of a rectangle,

```math
\Delta A\approx f(t)\cdot\Delta t
```

<div align='center'>
    <img src='./images/38.png' width=600>
</div>

We use the approximation symbol because the rectangular area does not perfectly match the area beneath the curve between $x=t$ and $x=t+\Delta t$ However, this approximation becomes increasingly accurate as $\Delta t$ becomes smaller.

We can divide both sides by $\Delta t$ to obtain,

```math
\frac{\Delta A}{\Delta t}\approx f(t)
```

More precisely, the change in accumulated area is,

```math
\Delta A=A(t+\Delta t)-A(t)
```

Taking the limit as $\Delta t$ approaches zero means that our approximation becomes exact. The left-hand side approaches the derivative of our accumulated area function $A(t)$ with respect to $t$. We therefore obtain,

```math
\begin{aligned}
\lim_{\Delta t\to 0}
\frac{A(t+\Delta t)-A(t)}{\Delta t}
&=\lim_{\Delta t\to 0}f(t)\\
\frac{dA}{dt}&=f(t)
\end{aligned}
```

This is a crucial result because it establishes that **the derivative of our accumulated area function is the original function $f(t)$**. In other words, differentiation tells us the rate at which our accumulated area is changing, while integration allows us to recover the accumulated quantity. Here, $f(t) = t^2 + 1$. 

<div align='center'>
    <img src='./images/39.png' width=600>
</div>

We can express this relationship as,

```math
\begin{aligned}
A'(t)&=f(t)\\
A(t)&=F(t)+C
\end{aligned}
```

We have therefore established that $A(t)$ is an antiderivative of $f(t)$. However, knowing its derivative does not automatically tell us where our accumulation begins. To establish this, we need to consider our chosen starting point. For our particle example, we have chosen to measure displacement from $t=0$. To calculate the area accumulated between $t=0$ and the current time $t$, we take the accumulated value at $t$ and subtract the accumulated value at our starting point, $t=0$. This gives us,

```math
A(t)-A(0)
```

Since no area has accumulated within our chosen interval when $t=0$, we know that $A(0)=0$. Therefore,

```math
\begin{aligned}
A(t)-A(0)&=A(t)-0\\
&=A(t)
\end{aligned}
```

Consequently, $A(t)$ represents the area accumulated between $t=0$ and the current time $t$. We can now use this initial condition to determine the unknown constant $C$. Since $A(t)$ is an antiderivative of $f(t)$, we can write,

```math
\begin{aligned}
A(t)&=F(t)+C\\
A(0)&=F(0)+C\\
0&=F(0)+C\\
C&=-F(0)
\end{aligned}
```

Substituting this value of $C$ back into our accumulation function gives,

```math
\boxed{A(t)=F(t)-F(0)}
```

We can therefore express our accumulation function using a definite integral,

```math
\boxed{A(t)=F(t)-F(0)=\int_0^t f(u)\,du}
```

Here, $u$ is simply a dummy variable of integration. We use it instead of $t$ to distinguish the variable being integrated from the upper limit of the integral.

### Generalising To Any Two Points

We now have an expression for the accumulated area between our starting point $t=0$ and any later point $t$. However, what if we are interested in the area between two arbitrary points, $t=a$ and $t=b$? This is represented by the following definite integral,

```math
\int_a^b f(t)\,dt
```

<div align='center'>
    <img src='./images/23.png' width=600>
</div>

We can understand this as the total area accumulated from $t=0$ to $t=b$, minus the area accumulated from $t=0$ to $t=a$. Since both accumulated areas share the same starting point, subtracting them leaves only the area between $a$ and $b$.

<div align='center'>
    <img src='./images/24.png' width=800>
</div>

We can express this relationship mathematically as,

```math
\begin{aligned}
\int_a^b f(t)\,dt
&=\int_0^b f(t)\,dt-\int_0^a f(t)\,dt\\
&=A(b)-A(a)\\
&=[F(b)-F(0)]-[F(a)-F(0)]\\
&=F(b)-F(a)
\end{aligned}
```

We have therefore established the relationship between definite integration and antiderivatives, known as the **Fundamental Theorem of Calculus**,

```math
\boxed{\int_a^b f(t)\,dt=F(b)-F(a)}
```

where $F(t)$ is any antiderivative of $f(t)$.

With this relationship established, we can return to our previous examples and calculate the areas using antiderivatives and definite integrals, rather than relying on geometric area formulas.

#### Particle Example 1

Consider a particle travelling at a constant velocity of $2\,\frac{m}{s}$. As time progresses, its displacement increases, which we can represent using the displacement-time function $s(t)$. We can also calculate this displacement by integrating the velocity function to find the accumulated area beneath the velocity-time graph.

```math
\begin{aligned}
\frac{dA}{dt}&=2\\
\int \frac{dA}{dt}\,dt&=\int 2\,dt\\
\int dA&=\int 2\,dt\\
A(t)&=2t+C
\end{aligned}
```

<div align='center'>
    <img src='./images/40.png' width=600>
</div>

We want to calculate the displacement between $t=0$ and $t=8$. We therefore set $t=0$ as the lower bound and $t=8$ as the upper bound, and write the antiderivative using bracket notation,

```math
A=\int_0^8 2\,dt=\left[2t\right]_0^8
```

We now substitute the upper bound, then subtract the lower bound,

```math
\begin{aligned}
A&=2(8)-2(0)\\
&=16-0\\
&=16\,\text{m}
\end{aligned}
```

Therefore, after $8$ seconds, the particle has travelled $16$ metres.

<div align='center'> <img src='./images/distance_accumulation.gif' width=600> </div>

This value is also the area of the rectangle beneath the velocity-time graph. Geometrically, the rectangle has a width of $8$ and a height of $2$, giving an area of $16$ square units on the graph. However, the axes are measured in $\text{m/s}$ and $\text{s}$, so each unit of area represents,

```math
(\text{m/s})\times\text{s}=\text{m}
```


#### Particle Example 2

Consider a second example in which the particle travels with a linearly increasing velocity, described by the following function,

```math
\begin{aligned}
\frac{dA}{dt}&=f(t)=\frac{1}{4}t+2\\
\int\frac{dA}{dt}\,dt&=\int\left(\frac{1}{4}t+2\right)\,dt\\
\int dA&=\int\left(\frac{1}{4}t+2\right)\,dt\\
A(t)&=\frac{1}{8}t^2+2t+C
\end{aligned}
```

We want to calculate the displacement between $t=0$ and $t=8$. We therefore set $t=0$ as the lower bound and $t=8$ as the upper bound, and write the antiderivative using bracket notation,

```math
A=\int_0^8\left(\frac{1}{4}t+2\right)\,dt
=\left[\frac{1}{8}t^2+2t\right]_0^8
```

We now substitute the upper bound, then subtract the lower bound,

```math
\begin{aligned}
A&=\left(\frac{1}{8}(8)^2+2(8)\right)
-\left(\frac{1}{8}(0)^2+2(0)\right)\\
&=8+16-0\\
&=24\,\text{m}
\end{aligned}
```

Therefore, after $8$ seconds, the particle has travelled a total distance of $24\,\text{m}$.

<div align='center'> <img src='./images/distance_accumulation_linear_velocity.gif' width=600> </div>

#### Particle Example 3

Finally, we can observe the importance of integration when calculating the area beneath curves with more complicated shapes, such as,

```math
y=x^2
```

<div align='center'> <img src='./images/position_velocity_accumulation_x_squared_2_to_8.gif' width=600> </div>

Returning to our particle example, let its velocity be described by the function,

```math
\begin{aligned}
v(t)&=t^2\\
A'(t)&=v(t)=t^2
\end{aligned}
```

To find our accumulation function, we integrate the velocity function with respect to time,

```math
\begin{aligned}
\frac{dA}{dt}&=t^2\\
\int\frac{dA}{dt}\,dt&=\int t^2\,dt\\
\int dA&=\int t^2\,dt\\
A(t)&=\frac{1}{3}t^3+C
\end{aligned}
```

This time, we want to find the area accumulated between \(t=2\) and \(t=8\). Rather than considering the total accumulated area from the starting point, we calculate the difference between the accumulated area at these two times. We can express this using a definite integral,

```math
\begin{aligned}
A(8)-A(2)&=\int_2^8 t^2\,dt\\
&=\left[\frac{1}{3}t^3\right]_2^8
\end{aligned}
```

Evaluating the upper and lower limits gives us the accumulated area over this interval. We now substitute the upper bound, then subtract the lower bound,

```math
\begin{aligned}
A&=\frac{1}{3}(8)^3-\frac{1}{3}(2)^3\\
&=\frac{512}{3}-\frac{8}{3}\\
&=\frac{504}{3}\\
&=168
\end{aligned}
```

Therefore, between $2$ and $8$ seconds, the particle travels a total distance of $168\,\text{m}$. This example demonstrates how integration allows us to calculate the exact accumulated area beneath a curve, even when its shape makes ordinary geometric area formulas impractical.

<div align='center'>
    <h1> Geometric Construction to Analytical Structure </h1>
</div>

Once the integral is defined in terms of Riemann sums, it becomes a precise mathematical object independent of any computational technique. At this stage, the integral is fundamentally geometric, it represents accumulated area constructured from arbitrarily fine partitions of an interval. No reference has yet been made to derivatives.

Separately, differentiation is introduced as a measure of instantaneous change. The derivative is defined through the limit of a difference quotient,

```math
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}
```

which captures the behaviour of a function at a point rather than the accumulation of values across an interval. These two processes

1. Accumulation 
2. Rate of change 

emerge from entirely different constructions and therefore have no immediate reason to expect any relationship between them. The connection between these ideas is established only after both have been defined independently. **The Fundamental Theorem of Calculus** states that if a function $f$ is continuous on $[a, b]$ and $F$ is any function satisfying $F'(x) = f(x)$, then

```math
\int^b_a f(x) \ dx = F(b) - F(a)
```

**This result is not a definition, it is a theorem linking two independently constructued objects**. The limit of Riemann sums on one side and the evaluation of antiderivatives on the other side. Its significance lies in the fact that it translates a limiting process involving many geometric pieces into a boundary evaluation of a derivative-based object.

The presence of Riemann sums in the definition is often contrasted with their absence in routine computation. This contrast is resolved by distinguishing between what is an integral *is* and how it is *computed*. The Riemann sum defines the integral by specifying it as a limiting accumulation of finite contributions. However evaluating this limit directly is rarely practical because it requires an explicit manipulation of sequences such as,

```math
S_n = \sum_{i=1}^n f(x_i^\ast) \Delta x
```

followed by algebraic simplification and passage to the limit $n \to \infty$. Even for simple functions, this process can involve substantial computation. **There are the definitions (limit of difference quotient, limit of Riemann sum) and then there are practical methods that are much faster**. Not every continuous function has an antiderivative that can be expressed in terms of elementary functions. This does not change the definition of the definite integral, when the Riemann integral exists, it is still defined through the limit of Riemann sums. An antiderivative is a separate object, it is a function whose derivative equals the integrand. The Fundamental Theorem of Calculus connects these two objects when its hypotheses are satisfied.

The Fundamental Theorem of Calculus replaces this limiting procedure with a structurally simpler operation, if an antiderivative $F$ of $f$ is known, the value of the integral is determined entirely by evaluating $F$ at the upper and lower bounds. In this way, the Fundamental Theorem of Calculus **does not redefine the integral, but provides a method of computation that avoids direct engagement with the limiting construction that defines it**.

This separation explains why Riemann sums appear frequently in definitions and theoretical discussions, **while antiderivatives dominate practical evaluation**. The Riemann sum establishes the meaning of integration as accumulation, while the Fundamental Theorem reveals that, under appropriate conditions, this accumulation can be expressed in terms of boundary values of a derivative-related function.

<div align='center'>
    <h1> Area Representation  </h1>
</div>

The concept of integration is not fundamentally about computing areas. Area is simply the first geometric application through which the subject is introduced. More generally, integration describes the accumulation of many infinitesimal contributions into a single total quantity. The quantity being accumulated depends entirely on the meaning of the function being integrated. This interpretation becomes particularly clear when considering physical units.

Suppose a graph represents velocity as a function of time. The vertical axis has units of $\frac{m}{s}$, while the horizontal axis has units of $s$. Each rectangle in a Riemann sum has area,

```math
(\text{height})(\text{width}) = \frac{m}{s}s = m
```

The numerical value of a rectangle approximates how far an object travels during that short interval of time. Summing the areas of all rectangles therefore approximates total distance travelled over the interval. As the rectangle becomes thinner, this approximation converges to the exact accumulated distance. Thus, integration naturally combines countless infinitesimal changes in position into a single total displacement.

Suppose the velocity of an object is

```math
v(x) = 2x
```

Each infinitesimal contribution to displacement is

```math
v(x) dx
```

Accumulating these contributions from $a$ to $b$ gives

```math
\int^b_a 2x dx
```

According to the Fundamental Theorem of Calculus

```math
\int^b_a 2x \ dx = F(b) - F(a) = [x^2]^b_a = b^2 - a^2
```

Notice what has happened. The left-hand side expresses displacement as the accumulation of infinitely many infinitesimal pieces of distance. The right-hand side computes precisely the same quantity without ever constructing those pieces explicitly. The theorem therefore does not redefine the integral, it reveals that the accumulated quantity defined through Riemann sums is exactly equal to the change in an antiderivative evaluated at the endpoints.

The same principle applies regardless of the physical quantity involved. Integrating,

- Acceleration $\left( \frac{m}{s^2} \right)$ with respect to time $s$ produces velocity $\left( \frac{m}{s} \right)$

- Power $\left( \frac{J}{s} \right)$ with respect to time produces energy ($J$)

- Density $\left( \frac{kg}{m^3} \right)$ with respect to volume $\left( m^3 \right)$ produces mass $(kg)$.

In every case, integration accumulates a quantity measured "per unit" of the independent variable into the corresponding total quantity. Area under a curve is therefore not the defining intuition behind integration, but rather one particular instance of a much broader principle of accumulation.

<div align='center'>
<h1>Integration Determines Change, Not Absolute Position</h1>
</div>

An important distinction when interpreting definite integrals is that they determine the **net change** in a function over an interval, rather than necessarily revealing its actual starting and ending values. Consider a particle travelling with a constant velocity of $1\,\text{m/s}$. Its velocity function is,

```math
v(t)=1
```

Since velocity is the derivative of position, we can integrate to find the position function,

```math
\begin{aligned}
s'(t)&=v(t)=1\\
s(t)&=\int 1\,dt\\
&=t+C
\end{aligned}
```

The constant of integration represents an unknown starting position. Without knowing its value, we cannot determine the particle's absolute position.

For example, consider two possible position functions,

```math
\begin{aligned}
s_1(t)&=t+2\\
s_2(t)&=t+10
\end{aligned}
```

Both functions describe a particle travelling at the same constant velocity of $1\,\text{m/s}$, since differentiating either function gives $v(t)=1$. However, their initial positions are different. For the first function, the particle starts at position 2 metres and reaches position 5 metres after 3 seconds. For the second function, it starts at position 10 metres and reaches position 13 metres after the same duration.

<div align='center'>
    <img src='./images/27.png' width=600>
</div>

Despite their different starting and ending positions, both particles experience exactly the same displacement of 3 metres. We can calculate this displacement by integrating their common velocity function,

```math
\begin{aligned}
\Delta s&=\int_0^3 v(t)\,dt\\
&=\int_0^3 1\,dt\\
&=[t]_0^3\\
&=3-0\\
&=3\,\text{m}
\end{aligned}
```

This demonstrates that the definite integral determines the difference between the endpoint positions, but does not independently determine what those positions are. The reason becomes clear when we consider the arbitrary constant,

```math
\begin{aligned}
\Delta s&=s(3)-s(0)\\
&=(3+C)-(0+C)\\
&=3
\end{aligned}
```

Regardless of the value of $C$, the displacement remains 3 metres because the constant cancels when we subtract the initial position from the final position. Therefore, integration allows us to determine how much a particle has displaced over an interval, even when its absolute starting position is unknown. To determine its actual position, we need additional information, such as its initial position at a known time.

<div align='center'>
<h1>Including Negative Area in Integration</h1>
</div>

So far, our examples have involved functions that remain positive throughout the interval of integration. This means that the entire area beneath the curve lies above the horizontal axis, and our definite integrals have produced positive results. However, functions can also take negative values, meaning that portions of the graph can fall below the horizontal axis. What happens when we include these regions in our integration?

An important property of definite integration is that **areas above the horizontal axis contribute positively, while areas below the horizontal axis contribute negatively**. This means that integration does not simply add together the geometric areas of each region. Instead, it calculates what we call the *signed area*. To understand why this happens and what it means, let's return to our particle example.

### Understanding Negative Area Through Velocity

Previously, we considered particles travelling with positive velocities. This meant that the particles were always moving in the positive direction, and their displacement continually increased. However, particles can also change direction. For example, a particle travelling forwards can eventually reverse direction and begin travelling backwards.

We can represent this using a velocity-time graph. When velocity is positive, the particle travels in the positive direction. When velocity is negative, the particle travels in the opposite direction. Consider a particle travelling forwards at a constant velocity of $2\,\text{m/s}$ for $5$ seconds, before reversing direction and travelling backwards at $2\,\text{m/s}$ for another $3$ seconds.

<div align='center'>
    <img src='./images/particle_forward_backward_centered.gif' width=800>
</div>

We can describe its velocity using the following piecewise function,

```math
v(t)=
\begin{cases}
2 & 0\leq t\leq5\\
-2 & 5<t\leq8
\end{cases}
```

<div align='center'>
    <img src='./images/26.png' width=600>
</div>


The displacement during the first $5$ seconds is positive,

```math
\begin{aligned}
\Delta s_1
&=\int_0^5 2\,dt\\
&=[2t]_0^5\\
&=2(5)-2(0)\\
&=10\,\text{m}
\end{aligned}
```

During the following $3$ seconds, the particle travels in the opposite direction. Its velocity is now negative, meaning that the area beneath the velocity-time graph contributes negatively to its displacement,

```math
\begin{aligned}
\Delta s_2
&=\int_5^8 -2\,dt\\
&=[-2t]_5^8\\
&=-2(8)-(-2(5))\\
&=-16+10\\
&=-6\,\text{m}
\end{aligned}
```

Notice that the negative result does not mean the particle travelled a negative distance. It means that the particle displaced itself $6$ metres in the negative **direction**. We can combine both intervals to calculate the particle's total displacement,

```math
\begin{aligned}
\Delta s
&=\int_0^8 v(t)\,dt\\
&=10+(-6)\\
&=4\,\text{m}
\end{aligned}
```

Therefore, the particle finishes $4$ metres ahead of its **original starting position**.

<div align='center'>
    <img src='./images/signed_area_position_velocity_animation_final_layout.gif' width=600>
</div>


### Displacement Versus Total Distance

This example introduces an important distinction between displacement and distance. Although the particle has a net displacement of only $4$ metres, it has actually travelled a total distance of $16$ metres. We can see the difference by comparing the two calculations,

| Measurement | Calculation | Result |
|---|---|---:|
| Forward displacement | $5\times2$ | $+10\,\text{m}$ |
| Backward displacement | $3\times-2$ | $-6\,\text{m}$ |
| Net displacement | $10-6$ | $4\,\text{m}$ |
| Total distance | $10+6$ | $16\,\text{m}$ |

The distinction is that 

- **Displacement** considers both the magnitude and direction of movement
- **Distance** measures the total length travelled, regardless of direction. 

This is why we distinguish between the signed area beneath a velocity-time graph and the total geometric area.

**Net displacement** is calculated by integrating velocity,

```math
\boxed{\Delta s=\int_a^b v(t)\,dt}
```

**Total distance travelled** is calculated by integrating the absolute value of velocity, also known as speed,

```math
\boxed{D=\int_a^b |v(t)|\,dt}
```

The absolute value ensures that negative velocities also contribute positively when calculating total distance. This demonstrates why negative areas are important. They are not simply mathematical inconveniences, they represent quantities accumulating in the opposite direction.

### Negative Area In a General Function

We can now apply this understanding to a more general function,

```math
f(x)=0.1x^2-1.5x+4
```

<div align='center'>
    <img src='./images/25.png' width=600>
</div>

<div align='center'>
We want to calculate the signed area between $x=2$ and $x=9$.
<br> </br>
</div>

The graph crosses the horizontal axis within our interval. This creates two distinct regions,

1. A green region above the horizontal axis, representing positive area.
2. A red region below it, representing negative area.

When calculating the definite integral, these regions offset one another. We can calculate the definite integral using the antiderivative of our function,

```math
\begin{aligned}
\int_2^9 (0.1x^2-1.5x+4)\,dx
&=\left[\frac{1}{30}x^3-\frac{3}{4}x^2+4x\right]_2^9\\
&=\left(\frac{1}{30}(9)^3-\frac{3}{4}(9)^2+4(9)\right)\\
&\quad-\left(\frac{1}{30}(2)^3-\frac{3}{4}(2)^2+4(2)\right)\\
&=-\frac{343}{60}\\
&\approx-5.717
\end{aligned}
```

The result is negative because the red region below the horizontal axis is larger than the green region above it. Consequently, the negative contribution outweighs the positive contribution, producing a negative net area. It is important to understand that this does not mean the geometric area is negative. Geometric area is always non-negative. Instead, the negative result tells us that the accumulated negative contribution exceeds the accumulated positive contribution.

If we interpret this function as a velocity function, the negative result means that the particle's net displacement over the interval is approximately $5.717$ units in the negative direction. In other words, its final position is behind its starting position. Other applications of negative net area represent,

- **Electrical Charge** - If we integrate electrical current over time and obtain a negative result, it means there has been a net flow of electrical charge in the negative direction, relative to the chosen reference direction.

- **Population Growth** - If we integrate a population growth rate over time and obtain a negative result, it means the population has experienced a net decrease over that interval. The population has lost more individuals than it has gained.

- **Energy Transfer** - If we integrate power over time and obtain a negative result, it means there has been a net transfer of energy out of the system, rather than energy being supplied to it. This depends on the chosen sign convention.

### Calculating Total Geometric Area

<div align='center'>
What if we instead wanted to calculate the total geometric area beneath the curve?
<br></br>
</div>

In this case, we would not want the positive and negative regions to cancel one another. Instead, we would add the magnitudes of both regions. To do this, we can split the integral at the point where the function crosses the horizontal axis and take the absolute value of the negative contribution. Mathematically, this is equivalent to integrating the absolute value of the function,

```math
\boxed{\text{Total area}=\int_a^b |f(x)|\,dx}
```

This ensures that every region contributes positively, regardless of whether it lies above or below the horizontal axis. There are two important distinctions to remember,

- **Definite integral** - Calculates the net signed area, allowing positive and negative regions to offset one another.
- **Total geometric area** - Adds the magnitudes of all regions, regardless of whether they lie above or below the horizontal axis.

This distinction is particularly important when working with physical quantities such as velocity. Integrating velocity (Speed and Direction) gives us displacement, which accounts for direction, whereas integrating speed (Directionless) gives us the total distance travelled. **Integration is therefore not simply a method for calculating geometric area. It is a method of measuring accumulated quantities**, where the sign of the function determines the direction in which that quantity changes.

<div align='center'>
    <h1> Differentiation and Integration. The Variables Matter </h1>
</div>

The relationship between differentiation and integration can become confusing when the variable of integration differs from the variable with respect to which the original expression was differentiated. For example, an expression such as $\frac{dy}{dx}$ represents the rate of change of $y$ with respect to $x$, yet we may encounter situations where we integrate with respect to $y$ instead. To understand why this is possible, we need to distinguish between integrating with respect to the original independent variable $x$ and integrating with respect to the dependent variable $y$. Although these operations are closely related, their notation describes different mathematical processes.

Consider the function,

```math
y=x^2
```

Here, $y$ is a function of $x$. We can make this dependence explicit by writing $y=y(x)$. When we differentiate the equation with respect to $x$, we apply the same derivative operator to both sides,

```math
\begin{aligned}
\frac{d}{dx}(y)&=\frac{d}{dx}(x^2) \\
\frac{dy}{dx} &=\lim_{h\to0}\frac{y(x+h)-y(x)}{h}\\
&=\lim_{h\to0}\frac{(x+h)^2-x^2}{h}\\
&=2x
\end{aligned}
```

The expression $\frac{d}{dx}(y)$ means, how does the value of $y$ change as $x$ changes? We are differentiating the dependent variable $y$ with respect to the independent variable $x$. We are not differentiating $y$ with respect to itself. This is different from differentiating the expression $y$ with respect to $y$,

```math
\frac{d}{dy}(y) = y
```

Where $f(y) = y$,

```math
\frac{d}{dy}(y)=\lim_{h\to0}\frac{(y+h)-y}{h}=\lim_{h\to0}\frac{h}{h}=1
```

The distinction is the variable written underneath the derivative. The expression being differentiated may look identical, but the result depends on which variable is changing.

### Integrating the Differential Relationship

We have established that,

```math
\frac{dy}{dx}=2x
```

In differential notation, we can express the corresponding change in $y$ as,

```math
dy=2x\,dx
```

This equation is particularly important because it relates the change in $y$ directly to the change in $x$. It gives us two ways to **describe the same change**,

- Directly as a change in $y$
- As the change produced when $x$ moves and $y$ responds.

To understand why we can integrate with respect to either variable, it helps to consider what integration is actually doing. Integration accumulates many small contributions over an interval. In this case, we can accumulate the changes in $y$ directly, or we can accumulate those same changes by following how $x$ moves. Remember that we started with the relationship,

```math
y=x^2
```

Here, $y$ is not a separate, unrelated variable. Its value is determined by $x$. Whenever $x$ changes, $y$ changes according to the relationship $y=x^2$. For example, when $x$ moves from $0$ to $1$, $y$ also moves from $0$ to $1$. We can describe this total change directly through $y$ by accumulating each small change in $y$,

```math
\int_0^1 1\,dy=1
```

Why is the integrand $1$? Because we are simply adding up the changes in $y$. Each small contribution is $1\cdot dy$. We are not measuring how quickly $y$ changes with respect to $x$, **we are accumulating the changes in $y$ itself**. Alternatively, we can accumulate those same changes by following how $x$ moves. We know that,

```math
dy=2x\,dx
```

Therefore, each small contribution to the change in $y$ can also be expressed as $2x\,dx$. Accumulating these contributions gives,

```math
\int_0^1 2x\,dx=1
```

**Both integrals describe the same total change in $y$**. The difference is how we express that accumulation.

- One accumulates changes directly through $y$
- The other accumulates them through $x$.

This is the reason we can integrate with respect to $y$, even though we originally differentiated with respect to $x$. **The variable of integration does not have to be the independent variable in the original relationship.** Because $y$ changes in response to $x$, we can describe its accumulated change using either variable, provided we use the corresponding differential relationship.

We can now integrate our original differential relationship,

```math
\int dy=\int 2x\,dx
```

The left-hand side can be written more explicitly as,

```math
\int 1\,dy
```

Why is the integrand $1$? Because $dy$ identifies the variable with respect to which we are integrating. The expression $\int dy$ is shorthand for accumulating the constant contribution $1$ as $y$ varies. Its antiderivative is therefore,

```math
\int dy=\int 1\,dy=y+C_1
```

On the right-hand side, we accumulate the expression $2x$ as $x$ varies,

```math
\int 2x\,dx=x^2+C_2
```

Equating the results gives,

```math
\begin{aligned}
y+C_1&=x^2+C_2\\
y&=x^2+C
\end{aligned}
```

We have recovered the original relationship, up to an arbitrary constant. The constants can be combined into one constant because only their difference matters. The important thing to understand is that **integrating with respect to $y$ gives us the variable $y$ back, but it does not remove the relationship between $y$ and $x$.** The $y$ we obtain is still the same dependent variable whose value is determined by $x$.

Notice that the left-hand integral gives us $y$, because we accumulated changes directly in $y$. The right-hand integral gives us $x^2$, because we accumulated those same changes through $x$. **Although we used different variables to express the integration, we have recovered the relationship between the original dependent and independent variables.** We have not created a new, unrelated variable or changed the original relationship.

Consequently, we can differentiate our recovered equation with respect to $x$ and obtain the original rate of change,

```math
\frac{d}{dx}(y)=\frac{d}{dx}(x^2+C)
```

```math
\boxed{\frac{dy}{dx}=2x}
```

This is why there is no contradiction. Integrating $1$ with respect to $y$ gives us $y$, while differentiating that same $y$ with respect to $x$ tells us how it changes as $x$ changes. **The operations use different variables, but the original relationship $y=y(x)$ connects them.**

<div align='center'>
    <img src='./images/35.png' width=800>
</div>

Although these two integrals are equal, it is important to understand that they describe two different ways of accumulating the same quantity. Integration allows us to accumulate small contributions over an interval, and by first finding an indefinite integral, we obtain an antiderivative that can later be used to calculate the accumulated area when limits are applied. In this example, $\int dy$ accumulates the changes in the dependent variable $y$ directly, whereas $\int 2x\,dx$ calculates that same accumulation by following the changes in $x$ and accounting for how they affect $y$. The resulting accumulation is equal because the differential relationship $dy=2x\,dx$ establishes that both expressions represent the same infinitesimal change. We must therefore distinguish between differentiation, which describes a relationship between rates of change, and integration, which accumulates quantities. Recognising this distinction is essential to understanding why integration can be performed with respect to either variable.

### Why These Two Integrals Give the Same Accumulation

The equality,

```math
\int dy=\int 2x\,dx
```

is not a claim that the two integrals have identical integrands or use the same horizontal variable. It follows from the differential relationship $dy=2x\,dx$. Each side describes the same corresponding changes, but measures the accumulation using a different variable. For a definite integral, the relationship is especially clear. Let $y=x^2$ and allow $x$ to move from $0$ to $1$. The corresponding values of $y$ move from $0$ to $1$. Therefore,

```math
\begin{aligned}
\int_{x=0}^{x=1}2x\,dx
&=\int_{y=0}^{y=1}1\,dy\\
&=1
\end{aligned}
```

- On the left, we accumulate the values of $2x$ as $x$ moves from $0$ to $1$. 
- On the right, we accumulate the constant value $1$ as $y$ moves from $0$ to $1$. 
  
The accumulated values are equal because $dy=2x\,dx$ describes the same differential changes. The two integrals can also be understood as areas under two different integrand graphs.

- The left graph is $f(x)=2x$, with $x$ on the horizontal axis.
- The right graph is $g(y)=1$, with $y$ on the horizontal axis. 

The left region is triangular and the right region is rectangular, but both have area $1$. This is the important point, **the integration variable determines how the accumulation is measured, and changing that variable requires the integrand and limits to change consistently.** The accumulated quantity remains the same.

<div align='center'>
    <img src='./images/33.png' width='800'>
</div>

# From Accumulated Change to a General Equation

We have established that,

```math
\frac{dy}{dx}=2x
```

This tells us how quickly the dependent variable $y$ changes as the independent variable $x$ changes. By integrating this relationship, we accumulate those changes in $y$. However, an important question remains, 

<div align='center'>
How does accumulating the changes in $y$ give us an equation that determines the value of $y$ for any given value of $x$?
<br> </br>
</div>

To understand this, rather than considering a single interval with a fixed endpoint, we can consider how much $y$ changes as $x$ moves from $0$ to any arbitrary point $x$. We know that,

```math
dy=2x\,dx
```

Therefore, the total change in $y$ over this interval is,

```math
\Delta y=\int_0^x 2u\,du
```

Here, $u$ is a dummy variable of integration. We use it instead of $x$ because $x$ represents the arbitrary upper endpoint of our interval. Evaluating the integral gives,

```math
\begin{aligned}
\Delta y
&=\left[u^2\right]_0^x\\
&=x^2-0^2\\
&=x^2
\end{aligned}
```

This tells us that the total change in $y$ from $x=0$ to any arbitrary point $x$ is $x^2$. However, we must remember that $x^2$ represents the change in $y$, not necessarily its actual value. To determine the value of $y$ at our endpoint, we must add this accumulated change to its initial value. If we denote the initial value by $y(0)$, then,

```math
\begin{aligned}
\Delta y&=y(x)-y(0)\\
x^2&=y(x)-y(0)\\
y(x)&=y(0)+x^2
\end{aligned}
```

<div align='center'>
    <img src='./images/41.png' width=600>
</div>

This is the important connection. We have turned the accumulated change in $y$ into a general equation for its value at any point $x$. We are no longer calculating the change over just one particular interval. Because the upper endpoint is arbitrary, the equation describes the relationship between $x$ and $y$ across the entire domain.

Since $y(0)$ is a fixed initial value, we can represent it using an arbitrary constant $C$. Our general equation therefore becomes,

```math
\boxed{y=x^2+C}
```

This is precisely the result we obtain by integrating our original differential relationship indefinitely,

```math
\begin{aligned}
\int dy&=\int 2x\,dx\\
y+C_1&=x^2+C_2\\
y&=x^2+C
\end{aligned}
```

Both approaches give us the same family of equations. The indefinite integral gives us the general antiderivative, while the definite integral from $0$ to $x$ explicitly shows how the accumulated change, together with the initial value, determines $y$ at any point.

It is important to distinguish between these two forms of integration. An indefinite integral has no specified bounds and gives us a family of antiderivatives. A definite integral has specified bounds and calculates the accumulated change over that interval. In our example, the upper bound is the arbitrary variable $x$, so the definite integral gives us a general accumulation function rather than just one numerical result. Adding bounds does not make integration possible; instead, the bounds specify which interval we are accumulating over. By allowing one of those bounds to remain variable, we can describe how the accumulated quantity changes as the endpoint moves.

For example, suppose we know that the initial value is $y(0)=3$. Our general equation becomes,

```math
\begin{aligned}
y(x)&=y(0)+x^2\\
&=3+x^2
\end{aligned}
```

Now, if we want to determine the value of $y$ when $x=2$, we simply substitute,

```math
y(2)=3+2^2=7
```

The important thing to understand is that integration first gives us the accumulated change, and the initial value allows us to recover the actual value of the dependent variable. By leaving the endpoint arbitrary, we obtain a general equation that describes the value of $y$ for any given value of $x$. This is how integration allows us to move from knowing a rate of change to recovering the relationship between the original variables.

### Differentiation and Integration Are Inverse Operations — With the Variable Specified

It is common to say that differentiation and integration are inverse operations. This is true, but the statement must be read with the integration variable made explicit. Starting from,

```math
\frac{dy}{dx}=2x
```

integrating with respect to the original independent variable $x$ gives,

```math
\int\frac{dy}{dx}\,dx=y+C
```

This is the direct inverse relationship, we differentiate $y$ with respect to $x$, then integrate that rate of change with respect to $x$ to recover $y$, up to a constant. We can express the same accumulation by changing the variable from $x$ to $y$,

```math
\int\frac{dy}{dx}\,dx
=
\int 1\,dy
=
y+C
```

The second form uses the differential relationship $dy=\frac{dy}{dx}\,dx$. It does not mean that we have arbitrarily replaced $dx$ with $dy$. The change of variable is valid because the derivative tells us how the $y$-interval corresponds to the $x$-interval. For a definite integral, this relationship is written with the limits transformed as well,

```math
\int_{x=a}^{x=b}\frac{dy}{dx}\,dx
=
\int_{y(a)}^{y(b)}1\,dy
=
y(b)-y(a)
```

- The first integral accumulates the rate of change of $y$ with respect to $x$ over the $x$-interval.
- The second accumulates the constant function $1$ over the corresponding $y$-interval. 
  
**Both give the net change in $y$**.

It is worth distinguishing this from the expression $\int 1\,dy$ considered on its own. That integral asks for an antiderivative with respect to $y$, so its answer is $y+C$. When $y$ is itself a function of $x$, the resulting expression can then be viewed as a function of $x$. Differentiating that composed function with respect to $x$ invokes the chain rule.

### A Distinction Worth Remembering

| Differentiation | Integration |
|---|---|
| Apply the same derivative operator to both sides of an equation | Accumulate corresponding differential changes |
| Investigate rates of change relative to a specified variable | Describe accumulation using a specified integration variable |
| Uses the limit of a difference quotient | A definite integral is defined through sums and limits |
| Produces an instantaneous rate of change | Produces an accumulated quantity or, for an indefinite integral, a family of antiderivatives |

Differentiation and integration are connected, but they are not defined by simply reversing one another. Differentiation is defined through the difference quotient, while definite integration is defined through limits of sums. The Fundamental Theorem of Calculus establishes their inverse relationship under its conditions. **When differentiating an equation, we apply the same differentiation operator to both sides to investigate their rates of change relative to a common independent variable. When integrating a differential relationship, we accumulate corresponding changes, and we can describe that accumulation using whichever variable conveniently represents the progression.** This is not a contradiction between differentiation and integration. It is a consequence of the different mathematical questions they answer, and of the relationship between the variables involved.


<div align='center'>
    <h1> What Is Being Accumulated? </h1>
</div>

So far, we have mainly considered integrals such as,

```math
\int_a^b f(x)\,dx
```

It is easy to interpret this as area beneath the graph of $f(x)$. However, the more general interpretation is that **we are accumulating the contributions represented by the integrand over the variable specified by the differential**. The differential at the end of the integral is important. In,

```math
\int f(x)\,dx
```

we accumulate contributions as $x$ varies. In,

```math
\int g(t)\,dt
```

we accumulate contributions as $t$ varies. The letter is not important; what matters is the variable over which the contributions are measured. The integrand does not have to contain only that variable. For example, if $y$ is a function of $x$, then,

```math
\int \frac{1}{y(x)}\frac{dy}{dx}\,dx
```

is still an integral with respect to $x$. The integrand contains $y$, but $y$ depends on $x$. The integral accumulates the values of the entire expression as $x$ changes. This distinction between the integration variable and the variables appearing inside the integrand is essential when working with the chain rule and substitution. Consider the function,

```math
y=x^2+1
```

Its derivative is,

```math
\frac{dy}{dx}=2x
```

The derivative tells us how quickly $y$ changes as $x$ changes. If $x$ moves through a small interval $\Delta x$, the corresponding change in $y$ is approximately,

```math
\Delta y\approx\frac{dy}{dx}\Delta x
```

In differential notation, this relationship is written,

```math
dy=\frac{dy}{dx}\,dx
```

This is useful because it lets us recognise the differential change in $y$ inside an integral originally written with respect to $x$. For example,

```math
\int \frac{dy}{dx}\,dx
```

accumulates the changes in $y$. For a definite integral,

```math
\int_a^b\frac{dy}{dx}\,dx=y(b)-y(a)
```

The accumulated result is the net change in the original function $y(x)$ between the two endpoints. However, consider a slightly different integral,

```math
\int \frac{1}{y}\frac{dy}{dx}\,dx
```

It is important not to discard the factor $1/y$. **The expression is not accumulating just $dy$**. It is accumulating each change in $y$ after weighting it by the reciprocal of the current value of $y$. To see this using the Riemann-sum interpretation, consider one small contribution,

```math
\begin{aligned}
\frac{1}{y}\frac{dy}{dx}\Delta x
&\approx \frac{1}{y}\Delta y\\
&=\frac{\Delta y}{y}
\end{aligned}
```

Thus, each rectangle in the original $x$-integral contributes approximately $\Delta y/y$. The complete integral accumulates all these weighted changes. This is the point at which we can change the variable used to describe the accumulation.

<div align='center'>
    <h1> Changing the Horizontal Variable </h1>
</div>

We have established that,

```math
\int_a^b\frac{1}{y(x)}\frac{dy}{dx}\,dx
```

accumulates weighted changes in $y$ while $x$ moves from $a$ to $b$. Because $y$ is a function of $x$, every value of $x$ corresponds to a value of $y$. If $y(x)$ is differentiable over the interval, we can describe the same progression using $y$ as the horizontal variable instead.

The substitution is,

```math
u=y(x)
```

Differentiating with respect to $x$ gives,

```math
\frac{du}{dx}=\frac{dy}{dx}
```

and therefore, in differential notation,

```math
du=\frac{dy}{dx}\,dx
```

The original integral becomes,

```math
\int_a^b\frac{1}{y(x)}\frac{dy}{dx}\,dx
=
\int_{y(a)}^{y(b)}\frac{1}{u}\,du
```

The bounds must change because the horizontal variable has changed. The original interval runs from $x=a$ to $x=b$. On the new horizontal axis, those same endpoints correspond to $u=y(a)$ and $u=y(b)$. The accumulated quantity has not changed. We have changed the variable used to measure the horizontal movement, and the integrand and bounds have changed accordingly.

Let,

```math
y=x^2+1
```

Then,

```math
\frac{dy}{dx}=2x
```

Consider the definite integral,

```math
\int_0^1\frac{1}{x^2+1}(2x)\,dx
```

The original horizontal variable is $x$. The integrand is,

```math
f(x)=\frac{2x}{x^2+1}
```

Now substitute,

```math
y=x^2+1
```

The corresponding differential is,

```math
dy=2x\,dx
```

We must also transform the limits. When $x=0$, $y=1$. When $x=1$, $y=2$. Therefore,

```math
\int_0^1\frac{2x}{x^2+1}\,dx
=
\int_1^2\frac{1}{y}\,dy
```

Both expressions represent the same accumulated quantity. Evaluating either one gives,

```math
\begin{aligned}
\int_1^2\frac{1}{y}\,dy
&=[\ln|y|]_1^2\\
&=\ln2-\ln1\\
&=\ln2
\end{aligned}
```

<div align='center'>
    <img src='./images/32.png' width='900'>
</div>


The important conceptual point is that the left-hand integral accumulates the expression $\frac{2x}{x^2+1}$ as $x$ moves from $0$ to $1$. The right-hand integral accumulates $\frac{1}{y}$ as $y$ moves from $1$ to $2$. The horizontal variable and the integrand's expression have changed, but the total accumulation is the same. **It is important to distinguish this integral from simply accumulating the change in $y$.** We know that,

```math
dy=\frac{dy}{dx}\,dx
```

This represents the actual differential change in $y$. However, our integral contains an additional factor of $\frac{1}{y}$,

```math
\int\frac{1}{y}\frac{dy}{dx}\,dx
=
\int\frac{1}{y}\,dy
```

This means that we are not simply accumulating the changes in $y$. Instead, we are multiplying each small change by its corresponding factor of $\frac{1}{y}$ before accumulating it. In other words, we are accumulating the **relative change in $y$** rather than its absolute change. This distinction explains why the result is different. Accumulating the original differential change gives us,

```math
\int dy=y+C
```

Whereas accumulating the relative change gives us,

```math
\int\frac{1}{y}\,dy=\ln|y|+C
```

Therefore, the shaded area in the left graph does not represent the accumulated change in $y$ itself. It represents the accumulated relative change in $y$, which gives us the change in $\ln|y|$. **The key distinction is that $dy$ represents the actual change in $y$, whereas $\frac{1}{y}dy$ represents that change relative to the current value of $y$.**

<div align='center'>
    <h1> Indefinite Integrals and Change of Variables </h1>
</div>

So far, we have used definite integrals to compare two descriptions of accumulation. Definite integrals have specified bounds, so when we change the horizontal variable, we must also transform the endpoints to correspond to the new variable. However, most integration exercises also involve indefinite integrals, which have no specified bounds. This raises an important question, **if we change the integration variable from $x$ to $y$, why do we not also need to change the integration limits?**


### Changing the Variable in a Definite Integral

Consider our original relationship,

```math
y=x^2+1
```

Differentiating with respect to $x$,

```math
\frac{dy}{dx}=2x
```

In differential notation,

```math
dy=2x\,dx
```

Suppose we want to accumulate the changes in $y$ as $x$ moves from $0$ to $1$. We can express this accumulation using $x$ as the integration variable,

```math
\int_{x=0}^{x=1}2x\,dx
```

However, we can also describe the same accumulation directly through $y$. To do this, we must convert the integration limits into values of $y$.

When $x=0$,

```math
y=0^2+1=1
```

When $x=1$,

```math
y=1^2+1=2
```

Therefore, the corresponding interval for $y$ is from $1$ to $2$. Using our differential relationship, we can express the same accumulation as,

```math
\begin{aligned}
\int_{x=0}^{x=1}2x\,dx
&=\int_{y=1}^{y=2}1\,dy\\
&=1
\end{aligned}
```

Notice that we have changed both the integration variable and the limits. This is necessary because the limits describe the endpoints along the horizontal axis. When we change that axis from $x$ to $y$, we must express those endpoints using the new variable.

### Changing the Variable in an Indefinite Integral

Now consider the original indefinite integral,

```math
\int\frac{1}{y}\frac{dy}{dx}\,dx
```

We can use the same differential relationship,

```math
dy=\frac{dy}{dx}\,dx
```

Substituting this into our integral gives,

```math
\int\frac{1}{y}\,dy
```

Notice that we have changed the integration variable from $x$ to $y$, just as we did with the definite integral. However, there is an important difference, **an indefinite integral has no specified endpoints.** We are not accumulating over a particular interval, such as $x=0$ to $x=1$. Instead, we are finding an antiderivative, a function whose derivative reproduces the original integrand. Consequently, there are no integration limits to convert. We can simply integrate,

```math
\begin{aligned}
\int\frac{1}{y}\,dy
&=\ln|y|+C
\end{aligned}
```

Because $y$ is still a function of $x$, we express our final result in terms of the original relationship,

```math
\boxed{\ln|y(x)|+C}
```

We have not changed the original independent variable in the final answer. We have simply expressed the integration using $y$, then retained the relationship between $y$ and $x$.

### How Do We Know the Two Forms Are Equivalent?

The most direct way to verify an indefinite integral is to differentiate our proposed answer with respect to the original variable $x$.

Take,

```math
F(x)=\ln|y(x)|
```

Since $y$ is a function of $x$, we must use the chain rule,

```math
\begin{aligned}
F'(x)
&=\frac{1}{y(x)}\frac{dy}{dx}\\
&=\frac{1}{y}\frac{dy}{dx}
\end{aligned}
```

We have recovered the original integrand. Therefore, $\ln|y(x)|$ is an antiderivative of $\frac{1}{y}\frac{dy}{dx}$. This is how we know that changing the integration variable has not changed the result. The differential relationship accounts for the change in variable, and the chain rule confirms that the resulting antiderivative is correct. If we subsequently want to calculate the accumulated value over a particular interval, we can introduce the limits and evaluate the antiderivative at the corresponding endpoints.

For example, between $x=0$ and $x=1$,

```math
\begin{aligned}
\int_0^1\frac{1}{y}\frac{dy}{dx}\,dx
&=[\ln|y(x)|]_0^1\\
&=\ln 2-\ln 1\\
&=\ln 2
\end{aligned}
```

Alternatively, we can change the definite integral to an integral with respect to $y$. Since $y$ changes from $1$ to $2$,

```math
\begin{aligned}
\int_1^2\frac{1}{y}\,dy
&=[\ln|y|]_1^2\\
&=\ln 2-\ln 1\\
&=\ln 2
\end{aligned}
```

Both approaches give exactly the same accumulated value.

### The Difference Between Definite and Indefinite Integration

We can now distinguish between the two situations,

- A **definite integral** calculates the accumulated value between specified endpoints. When we change the integration variable, we must also convert the limits to correspond to the new variable.
- An **indefinite integral** finds a family of antiderivatives. Since there are no specified endpoints, there are no limits to convert. **We integrate using the new variable and express the result in terms of the original relationship**.

It is important to remember that an indefinite integral is not itself a specific accumulated numerical value. It gives us a function that we can later evaluate at two endpoints to calculate the accumulated change over an interval. **The key idea is that changing the integration variable changes how we describe the accumulation, not the underlying relationship between the variables.** For definite integrals, we must transform the endpoints as well. For indefinite integrals, we find an antiderivative and can verify that it is correct by differentiating with respect to the original variable.

<div align='center'>
    <h1> Limits of the Fundamental Theorem of Calculus </h1>
</div>

A distinction must me made between a **definition** and a **theorem**. 

A definition establishes the meaning of a mathematical object. It is not proved, rather, it specifies precisely what is meant by a concept. Essentially, a definition creates a new mathematical entity "out of nothing". The definite integral, is defined as the limit of a sequence of Riemann sums.

A theorem, by contrast, is not a definition but a mathematical statement that has been proved using definitions, axioms and previously established results. A theorem therefore describes a property of an already-defined object rather than giving the object its meaning. Unlike a definition, every theorem is accompained by a collection of hypotheses that specify the circumstances under which theorem is valid. The logic structure of every theorem is therefore, if the hypotheses are satisfied, then the stated conclusion follows. In essence, a theorem states some relation between previously defined mathematical entities.

The Fundamental Theorem of Calculus is precisely such a theorem. It does not define the definite integral, instead, it proves that the definite integral, already defined through the limit of Riemann sums, may be computed by evaluating an antiderivative at the endpoints of the interval, provided its hypotheses are satisfied.

One of the most important hypotheses is that the function being integrated must be continuous on the interval of integration. This requirement is not an arbitrary restriction but one of the assumptions under which theorem has been proved. Consequently, before applying the Fundamental Theorem, it is necessary to verify that its hypotheses hold. The importance of this distinction becomes apparent when considering functions with discontinuities. Consider the function,

```math
f(x) = \frac{1}{x^2}
```

Although an antiderivative exits,

```math
F(x) = - \frac{1}{x}
```

The function itself is undefined at $x = 0$. Therefore, it is not continuous on any interval containing $0$, such as $[-1, 1]$. Since one of the hypotheses of the Fundamental Theorem is violated, theorem cannot be applied to evaluate,

```math
\int^1_{-1} \frac{1}{x^2}dx
```

by computing

```math
\left[ - \frac{1}{x} \right]^1_{-1}
```

The issue is not that theorem produces an incorrect result, rather, theorem makes no claim in this situation because its assumptions have not been satisfied. Instead, the integral must be analysed using the definition appropriate for an improper integral, in which the interval is separated at the point of discontinuity and each portion is evaluated through its own limiting process.

This illustrates why the Riemann definition of the definite integral is logically primary. The integral itself is defined independently of antiderivatives and independently of the Fundamental Theorem of Calculus. **The theorem provides a remarkably efficient method for evaluating the integral when its hypotheses are satisfied, but it does not replace the definition**. Whenever those hypotheses fail, you return not to a different notion of integration, but to the original definition from which theorem was proved.