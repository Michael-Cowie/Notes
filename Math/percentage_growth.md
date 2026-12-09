<div align='center'>
    <h1> Percentage Increases and Growth </h1>
</div>

Percentages are commonly used to describe changes in quantities, but the wording can sometimes be confusing. In particular, there is an important distinction between saying that a quantity has **increased to 400% of its original value** and saying that it has **increased by 400%**.

Although these statements sound similar, they describe different mathematical relationships. The distinction becomes clearer when we separate, 

- The original quantity
- The amount of change
- Final quantity. 
  
Understanding these relationships also makes it easier to interpret ratios, percentage increases and exponential growth, particularly when studying continuous compounding and Euler's number.

```math
3 \xrightarrow{+5} 8
```

Consider a quantity that increases from 3 to 8. We can identify three separate values,

```math
\begin{aligned}
\text{Original}&=3\\
\text{Increase}&=8-3=5\\
\text{Final}&=8
\end{aligned}
```

The increase is the difference between the final and original quantities,

```math
\boxed{\text{Increase}=\text{Final}-\text{Original}}
```

This distinction is important because the percentage increase is calculated using the original quantity as its reference. In our example, the quantity increases by 5, starting from an original value of 3.

A percentage represents a proportion relative to a reference quantity. To calculate the percentage increase, we divide the amount of change by the original amount and multiply by 100,

```math
\begin{aligned}
x : 100 &= \text{Increase} : \text{Original} \\
\frac{x}{100} &= \frac{\text{Increase}}{\text{Original}} \\
x &= \frac{\text{Increase}}{\text{Original}} \cdot 100\%
\end{aligned}
```

Where $x$ represents the percentage increase. For our example, the quantity increases from 3 to 8,

```math
\begin{aligned}
\text{Percentage Increase}
&=\frac{8-3}{3}\times100\%\\
&=\frac{5}{3}\times100\%\\
&\approx166.67\%
\end{aligned}
```

Therefore, increasing a quantity from 3 to 8 represents a **166.67% increase**. This represents,

```math
166.67 : 100 = 5 : 3
```

The increase is approximately 166.67% **of the original quantity**. However, **this does not mean that the final quantity is 166.67% of the original**. The final quantity includes both the original amount and the increase.

## The Difference Between "Increased By" and "Increased To"

This is the most important distinction when interpreting percentage changes.

- **Increased by** describes the additional amount relative to the original quantity.

- **Increased to** describes the final amount relative to the original quantity.

Using our example of increasing from 3 to 8, the quantity increases by approximately 166.67% of its original value,

```math
\begin{aligned}
\text{Original}&=3\\
\text{Increase}&=3\times1.6667\\
&\approx5\\
\text{Final}&=3+5\\
&=8
\end{aligned}
```

The final quantity is approximately 266.67% of its original value,

```math
\begin{aligned}
\text{Final}
&=3\times2.6667\\
&\approx8
\end{aligned}
```

Therefore, both statements describe the same change,

- The quantity increased **by approximately 166.67%**.
- The quantity increased **to approximately 266.67% of its original value**.

The difference is whether the percentage describes the increase itself or the final amount.

Ratios provide another way to understand this distinction. A ratio compares two quantities by expressing their relative sizes. We can use ratios to represent both the amount of increase and the final quantity.

**Final-to-original ratio**

The increase ratio tells us how much has been added relative to the original quantity. However, we can also compare the entire final quantity against the original amount. This gives us the final-to-original ratio.

Using our example, where a quantity increases from 3 to 8,

```math
\begin{aligned}
\text{Final}:\text{Original}
&=8:3\\
&=2.6667:1
\end{aligned}
```

This means the final quantity is approximately 2.6667 times the original amount, equivalent to 266.67% of the original. To understand why this is different from the percentage increase, recall that the final quantity consists of the original amount plus the increase,

```math
\boxed{
\text{Final}=\text{Original}+\text{Increase}
}
```

We can divide both sides of this equation by the original quantity,

```math
\begin{aligned}
\frac{\text{Final}}{\text{Original}}
&=
\frac{\text{Original}+\text{Increase}}{\text{Original}}\\[8pt]
&=
\frac{\text{Original}}{\text{Original}}
+
\frac{\text{Increase}}{\text{Original}}\\[8pt]
&=
1+\frac{\text{Increase}}{\text{Original}}
\end{aligned}
```

This establishes an important relationship, the final-to-original ratio is equal to 1 plus the increase-to-original ratio. In our example, the original quantity is 3 and the increase is 5,

```math
\begin{aligned}
\frac{8}{3}
&=1+\frac{5}{3}\\[6pt]
&=\frac{3}{3}+\frac{5}{3}\\[6pt]
&=\frac{8}{3}\\[6pt]
&=2.6667
\end{aligned}
```

The same relationship applies when expressing these ratios as percentages. The original quantity represents 100%, and the increase represents an additional 166.67%. Together, they make up the final quantity,

```math
\begin{aligned}
\text{Final percentage}
&=\text{Original percentage}+\text{Percentage increase}\\[6pt]
&=100\%+166.67\%\\[6pt]
&=266.67\%
\end{aligned}
```

Therefore, the two ratios describe different relationships,

```math
\boxed{
\begin{aligned}
\text{Increase ratio}
&=\frac{\text{Increase}}{\text{Original}}\\[10pt]
\text{Final ratio}
&=\frac{\text{Final}}{\text{Original}}\\[10pt]
&=1+\text{Increase ratio}
\end{aligned}
}
```

The distinction is that the increase ratio measures only the additional amount, whereas the final ratio measures the original amount and the additional amount combined.

## Relationship Between Percentage Increase and Final Value

We can generalise these relationships using algebra.

Let,

- $O$ represent the original quantity.
- $I$ represent the increase.
- $F$ represent the final quantity.
- $p$ represent the percentage increase.

The final quantity is the original amount plus the increase,

```math
F=O+I
```

The percentage increase is defined as,

```math
\begin{aligned}
p : 100       &= I : O \\
\frac{p}{100} &= \frac{I}{O} \\
p             &=\frac{I}{O}\times100
\end{aligned}
```

Rearranging to make the increase the subject,

```math
I=O\frac{p}{100}
```

Substitute this into the equation for the final quantity,

```math
\begin{aligned}
F&=O+O\frac{p}{100}\\
&=O\left(1+\frac{p}{100}\right)
\end{aligned}
```

Therefore,

```math
\boxed{
F=O\left(1+\frac{p}{100}\right)
}
```

The expression,

```math
\boxed{1+\frac{p}{100}}
```


is called the **multiplication factor** or **growth factor**. It tells us how many times the original quantity must be multiplied to obtain the final quantity.

For example, a 100% increase gives,

```math
1+\frac{100}{100}=2
```

A 2500% increase gives,

```math
1+\frac{2500}{100}=26
```

This means a 2500% increase produces a final quantity that is 26 times the original, **not 25 times**.

## Understanding a 100% Increase

A 100% increase is particularly important when studying compound interest and Euler's number. Suppose an investment starts with \$100 and earns 100% interest. The interest earned is equal to the original investment,

```math
\begin{aligned}
\text{Original}&=100\\
\text{Interest}&=100\times\frac{100}{100}\\
&=100
\end{aligned}
```

The final balance is therefore,

```math
\begin{aligned}
\text{Final}&=\text{Original}+\text{Interest}\\
&=100+100\\
&=200
\end{aligned}
```

The investment has increased **by 100%**, but its final balance is **200% of the original investment**.

Expressed as ratios,

```math
\begin{aligned}
\text{Interest}:\text{Original}&=100:100=1:1\\
\text{Final}:\text{Original}&=200:100=2:1
\end{aligned}
```

This demonstrates why a 100% increase does not mean the final quantity is 100% of its original value. It means that an additional amount equal to 100% of the original has been added, resulting in a final quantity of 200%.

## Connecting Percentage Growth to Euler's Number

This distinction becomes particularly important when studying exponential growth and continuous compounding.

Suppose an investment of \$1 earns 100% annual interest, compounded once per year. The original investment is multiplied by a growth factor of,

```math
1+\frac{100}{100}=2
```

Therefore, after one year,

```math
1(2)=2
```

The investment has doubled. However, if the interest is compounded twice annually, each compounding period earns 50% interest. The growth factor for each period becomes,

```math
1+\frac{50}{100}=1.5
```

Since there are two compounding periods, the final balance is,

```math
\left(1+\frac{1}{2}\right)^2=2.25
```

If interest is compounded four times annually, each period earns 25% interest,

```math
\left(1+\frac{1}{4}\right)^4=2.44140625
```

As the frequency of compounding increases, the growth factor for each individual period becomes smaller, but the number of compounding periods increases. The general formula for continuous compounding at a 100% annual interest rate is,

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

Therefore, an initial investment of \$1 approaches a final balance of approximately \$2.71828.

It is important to interpret this result correctly,

- The final balance is approximately 271.828% of the original investment
- The increase is approximately 171.828% of the original investment
- The final-to-original ratio is approximately 2.71828:1

Euler's number therefore represents the final multiplication factor when an initial quantity experiences continuous proportional growth at a rate of 100% per unit of time over one unit of time. The distinction between the final value and the percentage increase is essential when interpreting this result.

## Summary

The following table compares several percentage increases and their corresponding final multiplication factors.

| Percentage increase | Increase : Original | Final : Original | Final amount |
|---:|---:|---:|---:|
| 10% | 0.1 : 1 | 1.1 : 1 | 110% |
| 50% | 0.5 : 1 | 1.5 : 1 | 150% |
| 100% | 1 : 1 | 2 : 1 | 200% |
| 200% | 2 : 1 | 3 : 1 | 300% |
| 500% | 5 : 1 | 6 : 1 | 600% |
| 1000% | 10 : 1 | 11 : 1 | 1100% |
| 2500% | 25 : 1 | 26 : 1 | 2600% |

These relationships can be summarised using two formulas.

**Percentage increase:**

```math
\boxed{
\frac{\text{Final}-\text{Original}}
{\text{Original}}\times100\%
}
```

**Final amount as a percentage of the original:**

```math
\boxed{
\frac{\text{Final}}{\text{Original}}\times100\%
}
```

The first formula measures how much the quantity has increased relative to its original value. The second measures how large the final quantity is relative to its original value.

<div align='center'>
    <h1> Examples </h1>
</div>

**Example 1: Increasing a quantity from 20 to 35**

A quantity increases from 20 to 35. Determine the percentage increase and express the final quantity as a percentage of the original.

```math
\begin{aligned}
\text{Original}&=20\\
\text{Increase}&=35-20=15\\
\text{Final}&=35
\end{aligned}
```

The percentage increase is calculated by dividing the increase by the original quantity.

```math
\begin{aligned}
\text{Percentage increase}: 100 &= 15 : 20 \\
\text{Percentage increase}
&=\frac{15}{20}\times100\%\\
&=75\%
\end{aligned}
```

The final quantity as a percentage of the original is,

```math
\begin{aligned}
\text{Final percentage}
&=\frac{35}{20}\times100\%\\
&=175\%
\end{aligned}
```

Therefore, the quantity has increased **by 75%**, meaning the increase is 75% of the original quantity. The final quantity is **175% of the original**.

**Example 2: A 50% increase**

Suppose a quantity starts at 80 and increases by 50%. Determine the increase and final quantity.

A 50% increase means the additional amount is half of the original quantity,

```math
\begin{aligned}
\text{Increase}
&=80\times\frac{50}{100}\\
&=40
\end{aligned}
```

The final quantity is therefore,

```math
\begin{aligned}
\text{Final}
&=\text{Original}+\text{Increase}\\
&=80+40\\
&=120
\end{aligned}
```

Expressed as ratios,

```math
\begin{aligned}
\text{Increase}:\text{Original}&=40:80=0.5:1\\
\text{Final}:\text{Original}&=120:80=1.5:1
\end{aligned}
```

The quantity has increased **by 50%**, but the final quantity is **150% of the original**. This demonstrates that a 50% increase does not mean the final quantity is 50% of its original value.

**Example 3: Increased to 250% versus increased by 250%**

Consider a quantity with an original value of 40. There is an important difference between increasing this quantity *to* 250% of its original value and increasing it *by* 250%.

If the quantity increases **to 250% of its original value**, the final quantity is two and a half times the original,

```math
\begin{aligned}
250 : 100 &= \text{Final} : 40 \\
\text{Final} &=40\times\frac{250}{100}\\
             &=100
\end{aligned}
```

The increase is the difference between the final and original quantities,

```math
\begin{aligned}
\text{Increase}&=100-40\\
&=60
\end{aligned}
```

Therefore, the quantity has increased by 150%, since $\frac{60}{40}\times100\%=150\%$.

However, if the quantity increases **by 250%**, the additional amount is two and a half times the original quantity,

```math
\begin{aligned}
\text{Increase}
&=40\times\frac{250}{100}\\
&=100
\end{aligned}
```

The final quantity becomes,

```math
\begin{aligned}
\text{Final}&=40+100\\
&=140
\end{aligned}
```

The distinction can be summarised as,

```math
\begin{aligned}
\text{Increased to 250\%}
&\Rightarrow \text{Final}=100\\
\text{Increased by 250\%}
&\Rightarrow \text{Final}=140
\end{aligned}
```

In the first case, 250% describes the entire final quantity. In the second case, 250% describes only the additional amount, which must be added to the original 100%.

**Example 4: A 900% increase**

Suppose an original quantity of 12 increases by 900%. Determine the final quantity and its relationship to the original.

The increase is,

```math
\begin{aligned}
900 : 100       &= \text{Increase} : 12 \\
\text{Increase} &=12\times\frac{900}{100}\\
                &=108
\end{aligned}
```

The final quantity is,

```math
\begin{aligned}
\text{Final}
&=12+108\\
&=120
\end{aligned}
```

Expressed as ratios,

```math
\begin{aligned}
\text{Increase}:\text{Original}
&=108:12\\
&=9:1\\[8pt]
\text{Final}:\text{Original}
&=120:12\\
&=10:1
\end{aligned}
```

Therefore, a 900% increase produces a final quantity that is **10 times the original**, equivalent to 1000% of the original. It is important not to confuse the 9 times added with the 10 times remaining in the final quantity.

**Example 5: Continuous compounding**

Suppose an investment of \$250 earns 8% annual interest, compounded continuously. Determine the final balance after three years and distinguish the percentage increase from the final balance as a percentage of the original.

We can begin with the general formula for compound interest,

```math
F=O\left(1+\frac{r}{n}\right)^{nt}
```

where $O$ is the original investment, $r$ is the annual interest rate expressed as a decimal, $n$ is the number of compounding periods per year, and $t$ is the time in years.

For continuous compounding, the number of compounding periods approaches infinity. Taking the limit gives,

```math
F=O\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^{nt}
```

We can separate the exponent into two parts,

```math
\begin{aligned}
F
&=O\left(
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n
\right)^t
\end{aligned}
```

To evaluate this limit, we need to relate it to the definition of Euler's number,

```math
\boxed{
e=\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n
}
```

Although our expression contains the interest rate $r$, we can rearrange it to match this definition by introducing $r$ into the exponent and compensating by raising the expression to the power of $r$,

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

Let,

```math
m=\frac{n}{r}
```

Therefore,

```math
n=mr
```

Substituting this into the expression inside the brackets,

```math
\begin{aligned}
\left(1+\frac{r}{n}\right)^{\frac{n}{r}}
&=\left(1+\frac{r}{mr}\right)^m\\[6pt]
&=\left(1+\frac{1}{m}\right)^m
\end{aligned}
```

As $n$ approaches infinity, $m$ also approaches infinity, assuming $r$ is positive. We can therefore apply the definition of Euler's number,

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

This establishes the relationship,

```math
\boxed{
\lim_{n\to\infty}
\left(1+\frac{r}{n}\right)^n=e^r
}
```

Returning to our compound interest formula, we can substitute this result,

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
\boxed{F=Oe^{rt}}
```

Substituting the original investment of \$250, an annual interest rate of 8%, and a period of three years,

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

We can now express both the final balance and the increase relative to the original investment,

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