<div align='center'>
    <h1> Manipulating Equations and Inequalities </h1>
</div>

Mathematics frequently involves describing relationships between quantities. We might know that two quantities are equal, that one is greater than another, or that a quantity is restricted to being within a particular range. To express these relationships, we use mathematical symbols such as 
- $=$ Equality
- $<$ Less than
- $>$ Greater than
- $\leq$ Less than or equal to
- $\geq$ Greater than or equal to

Although these symbols are often used alongside one another, they represent different relationships and must be manipulated accordingly. Understanding how to combine these relationships, substitute known values, and construct new statements from existing information is an important part of algebra.


An equality states that two quantities have exactly the same value. For example,

```math
x = 5
```

This tells us that the value of $x$ is exactly $5$.

An inequality describes a restriction on the possible values of a quantity. For example,

```math
x < 5
```

This tells us that $x$ is strictly less than $5$. It could be $4$, $3$, $-2$, or any other number smaller than $5$.

Similarly,

```math
x \leq 5
```

means that $x$ can be equal to $5$ or any value smaller than $5$.

It is important to recognise that an equality gives us an exact relationship, whereas an inequality gives us a restriction on the possible values of a quantity. This distinction becomes particularly important when we begin combining and manipulating them.

## Combining Mathematical Relationships

We can combine different mathematical relationships to express more information about the same quantities. One particularly useful property is that relationships can sometimes be chained together, allowing us to establish a new relationship by removing an intermediate quantity. Suppose we are given,

```math
a < b
```

and,

```math
b < c
```

Since $a$ is smaller than $b$, and $b$ is smaller than $c$, we can combine these statements into,

```math
a < b < c
```

We can then remove the intermediate quantity, $b$, to establish,

```math
a < c
```

This is known as the transitive property of inequalities. It allows us to establish a relationship between two quantities even when our original information describes their relationships with a third quantity. The same principle applies to greater-than relationships and inequalities involving equality.

```math
\begin{aligned}
a &\leq b \\
b &\leq c
\end{aligned}
\qquad\Longrightarrow\qquad
a \leq b \leq c
\qquad\Longrightarrow\qquad
a \leq c
```

We can also apply this principle to equalities. Suppose we know that,

```math
a = b
```

and,

```math
b = c
```

We can combine these statements into,

```math
a = b = c
```

Removing the intermediate quantity, $b$, gives us,

```math
a = c
```

This works because all three quantities have exactly the same value. An important distinction arises when combining equalities and inequalities. Consider the following example:

```math
x < y
```

and,

```math
y = 5
```

We know that $x$ is smaller than $y$, and that $y$ is equal to $5$. Therefore, we can substitute $5$ for $y$ in the original inequality:

```math
x < 5
```

Although we might be tempted to write,

```math
x < y = 5
```

it is better to avoid this notation when constructing mathematical statements. Instead, keep the relationships separate and substitute the known equality directly into the inequality.

```math
\begin{aligned}
x &< y \\
y &= 5 \\
\therefore x &< 5
\end{aligned}
```

The important principle is that **if two quantities are equal, we can substitute one for the other without changing the meaning of the mathematical statement.**

## Manipulating Inequalities

When solving equations, we frequently perform operations on both sides to isolate a particular variable. For example, if we have,

```math
x + 3 = 8
```

we can subtract $3$ from both sides,

```math
\begin{aligned}
x + 3 &= 8 \\
x &= 8 - 3 \\
x &= 5
\end{aligned}
```

The equality remains valid because we have performed the same operation on both sides. The same principle applies to inequalities. We can add, subtract, multiply, or divide both sides, provided that we follow the appropriate rules.

**Adding or subtracting the same quantity**

Suppose we know that,

```math
x < 5
```

If we add $3$ to both sides, we obtain,

```math
\begin{aligned}
x &< 5 \\
x + 3 &< 5 + 3 \\
x + 3 &< 8
\end{aligned}
```

The inequality symbol remains unchanged. Similarly, if we subtract $2$ from both sides,

```math
\begin{aligned}
x &< 5 \\
x - 2 &< 5 - 2 \\
x - 2 &< 3
\end{aligned}
```

The relationship is preserved because adding or subtracting the same quantity does not change the relative order of two numbers.

**Multiplying or dividing by a positive quantity**

Suppose we have,

```math
x < 5
```

If we multiply both sides by $2$, we obtain,

```math
\begin{aligned}
x &< 5 \\
2x &< 10
\end{aligned}
```

The inequality symbol remains unchanged. The same applies when dividing by a positive number. For example,

```math
\begin{aligned}
2x &< 10 \\
x &< 5
\end{aligned}
```

Multiplying or dividing both sides by a positive quantity preserves the direction of the inequality.

**Multiplying or dividing by a negative quantity**

There is one particularly important difference between manipulating equalities and inequalities. When multiplying or dividing an inequality by a negative quantity, we must reverse the direction of the inequality symbol. For example, suppose we have,

```math
x < 5
```

Multiplying both sides by $-1$ gives,

```math
-x > -5
```

Notice that the inequality symbol has changed from less than to greater than.

<div align='center'>
Why does this happen?
<br> </br>
</div>

Consider an example using actual numbers. We know that,

```math
2 < 5
```

If we multiply both sides by $-1$, we obtain,

```math
-2 > -5
```

The reason for this reversal can be understood using a number line. Multiplying a number by $-1$ reflects its position across zero. Therefore, positive numbers become negative, and negative numbers become positive.

<div align='center'>
    <img src='./images/27.png' width=600>
</div>

Consider the two transformations,

- $5 \times (-1) = -5$
- $2 \times (-1) = -2$

Originally, $2$ is smaller than $5$. However, after multiplying both numbers by $-1$, $-2$ is greater than $-5$. The order of the two numbers has reversed, which is why the inequality symbol must also reverse. Therefore, we can summarise the rules for manipulating inequalities,

- Adding or subtracting the same quantity preserves the inequality direction.
- Multiplying or dividing by a positive quantity preserves the inequality direction.
- Multiplying or dividing by a negative quantity reverses the inequality direction.

These rules are essential when rearranging inequalities to isolate variables or establish relationships between quantities.

## Constructing Equations from Given Information

Understanding how to manipulate mathematical statements is only part of algebra. We must also learn how to construct new equations and inequalities from information provided in a question.

<div align='center'>
Consider the following example
<br> </br>
</div>

A triangle has three interior angles, $a$, $b$, and $c$. We know that the sum of its interior angles is $180^\circ$. We can express this information mathematically as,

```math
a + b + c = 180^\circ
```

Suppose we are also told that angle $c$ is greater than $90^\circ$. We can express this as,

```math
c > 90^\circ
```

We now have two mathematical statements describing the same triangle,

```math
\begin{aligned}
a + b + c &= 180^\circ \\
c &> 90^\circ
\end{aligned}
```

We are asked to prove that,

```math
a + b < 90^\circ
```

To construct this proof, we must identify how the information we have been given relates to the statement we want to establish. A useful approach is to begin with the inequality because it tells us something about the possible value of $c$. We can then use the equality to substitute an equivalent expression while preserving the meaning of the inequality. First, we know that,

```math
c > 90^\circ
```

However, our desired conclusion involves $a+b$, rather than $c$. We therefore need to use the angle sum equality to express $a+b$ in terms of $c$. Rearranging the equality,

```math
\begin{aligned}
a+b+c &= 180^\circ \\
a+b &= 180^\circ-c
\end{aligned}
```

Now, return to the original inequality:

```math
c > 90^\circ
```

Multiplying by $-1$ reverses the inequality direction:

```math
-c < -90^\circ
```

Adding $180^\circ$ to both sides gives,

```math
180^\circ-c < 90^\circ
```

We have now established an inequality involving the same expression as our rearranged equality.

Since,

```math
\begin{aligned}
180^\circ-c &< 90^\circ \\
a+b &= 180^\circ-c \\
\end{aligned}
```

we can substitute $a+b$ into our inequality:

```math
a+b < 90^\circ
```

Therefore, we have proved the required statement.

Notice the approach we used. We did not directly combine the equality and inequality into a single expression. Instead, **we used the equality to rewrite the quantity appearing in the inequality**. This allowed us to preserve the original relationship while introducing an equivalent expression.

When constructing proofs involving equalities and inequalities,

1. Identify the inequality that provides the restriction on a quantity.
2.  Use any given equalities to rewrite that quantity in terms of the expression we want to establish.
3.  Substitute the equivalent expression into the inequality.
4. Manipulate the inequality, if necessary, while preserving its direction.

This gives us a systematic way of connecting the information provided in a question to the conclusion we want to prove.

## Constructing a Proof Using Inequalities

Suppose we are given that two quantities, $x$ and $y$, have a sum of $120$. We also know that $y$ is greater than $45$. We can express this information mathematically as,

```math
\begin{aligned}
x+y &= 120 \\
y &> 45
\end{aligned}
```

We want to prove that,

```math
x < 75
```

We begin by identifying the relationship we have been given about $y$,

```math
y > 45
```

We want to establish a relationship involving $x$, so we rearrange the equality to express $x$ in terms of $y$,

```math
\begin{aligned}
x+y &= 120 \\
x &= 120-y
\end{aligned}
```

We can now manipulate the original inequality to obtain an upper bound for $120-y$. Multiplying both sides by $-1$ reverses the inequality direction,

```math
-y < -45
```

Adding $120$ to both sides gives,

```math
120-y < 75
```

Since we know that $x=120-y$, we can substitute this equivalent expression into our inequality,

```math
x < 75
```

Therefore, we have proved the required statement.

Notice that we followed the same approach as our previous example. We began with the inequality to identify the restriction on $y$, then used the equality to rewrite $x$ in terms of $y$. This allowed us to substitute an equivalent expression into the inequality without changing its meaning.

<div align='center'>
    <h1> Further Examples </h1>
</div>

The following examples provide further practice constructing proofs using equalities and inequalities. Although the mathematical expressions may differ, the underlying approach remains the same,

1. Identify the relationship we want to establish
2. Use the equality to express the relevant quantity
3. Manipulate the inequality to reach our conclusion.

### Example 1

Suppose we are given that two quantities, $a$ and $b$, have a sum of $90$. We also know that $b$ is greater than $35$.

We can express this information mathematically as,

```math
\begin{aligned}
a+b &= 90 \\
b &> 35
\end{aligned}
```

We want to prove that,

```math
a < 55
```

We begin by rearranging the equality to express $a$ in terms of $b$,

```math
\begin{aligned}
a+b &= 90 \\
a &= 90-b
\end{aligned}
```

Next, we manipulate the inequality. Multiplying both sides by $-1$ reverses its direction,

```math
-b < -35
```

Adding $90$ to both sides gives,

```math
90-b < 55
```

Since $a=90-b$, we can substitute this equivalent expression into our inequality,

```math
a < 55
```

Therefore, we have proved the required statement.

### Example 2

Suppose we are given that the difference between two quantities, $p$ and $q$, is $14$. We also know that $q$ is less than or equal to $6$.

We can express this information mathematically as,

```math
\begin{aligned}
p-q &= 14 \\
q &\leq 6
\end{aligned}
```

We want to prove that,

```math
p \leq 20
```

We begin by rearranging the equality to isolate $p$,

```math
\begin{aligned}
p-q &= 14 \\
p &= 14+q
\end{aligned}
```

We already know that,

```math
q \leq 6
```

Adding $14$ to both sides preserves the inequality direction,

```math
14+q \leq 20
```

Since $p=14+q$, we can substitute,

```math
p \leq 20
```

Therefore, we have proved the required statement.

Notice that this example introduces an inequality involving equality. Because $q$ is allowed to equal $6$, our final inequality must also allow equality. This is why we use $\leq$ rather than $<$.

### Example 3

Suppose we are given the following relationships,

```math
\begin{aligned}
4m+n &= 32 \\
n &\geq 8
\end{aligned}
```

We want to prove that,

```math
m \leq 6
```

We begin by rearranging the equality to make $n$ the subject,

```math
\begin{aligned}
4m+n &= 32 \\
n &= 32-4m
\end{aligned}
```

We can now substitute this equivalent expression for $n$ into our original inequality,

```math
32-4m \geq 8
```

Subtracting $32$ from both sides gives,

```math
-4m \geq -24
```

We now divide both sides by $-4$. Since we are dividing by a negative quantity, we must reverse the inequality direction,

```math
\boxed{m \leq 6}
```

Therefore, we have proved the required statement.

This example demonstrates how we can rearrange an equality to express one variable in terms of another, then substitute that expression directly into an inequality. It also reinforces the importance of reversing the inequality direction when dividing by a negative quantity.

### Example 4

Suppose we are given the following relationships,

```math
\begin{aligned}
5r-s &= 20 \\
s &< 10
\end{aligned}
```

We want to prove that,

```math
r < 6
```

We begin by rearranging the equality to make $s$ the subject,

```math
\begin{aligned}
5r-s &= 20 \\
-s &= 20-5r \\
s &= 5r-20
\end{aligned}
```

We can now substitute this equivalent expression for $s$ into our original inequality,

```math
5r-20 < 10
```

Adding $20$ to both sides gives,

```math
5r < 30
```

Finally, divide both sides by $5$. Since $5$ is positive, the inequality direction remains unchanged,

```math
\boxed{r < 6}
```

Therefore, we have proved the required statement.

This example demonstrates how we can rearrange an equality to make a different variable the subject, then substitute that expression directly into an inequality. Unlike the previous example, we do not need to multiply or divide by a negative quantity when manipulating the resulting inequality.