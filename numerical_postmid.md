
# Numerical Analysis - Post Mid Stuff


# Chapter 3 – Iterative Methods

1. Gauss-Jacobi Method
2. Gauss-Seidel Method

**Chapter 4 – Polynomial Interpolation**\
3\. Interpolation and Extrapolation\
4\. Finite Difference Operators\
5\. Shift Operator\
6\. Relations between Difference Operators\
7\. Newton Forward Interpolation Formula\
8\. Newton Backward Interpolation Formula\
9\. Central Difference Interpolation Formula\
10\. Gauss Forward Interpolation Formula


# **Topic 1: Gauss-Jacobi Method**



## **1. What is the Gauss-Jacobi Method?**

The Gauss-Jacobi method is a numerical method used to find approximate solutions of simultaneous linear equations.

For example, we have three unknowns:

$$
x,\quad y,\quad z
$$

And three equations:

$$
a_1x+b_1y+c_1z=d_1
$$

$$
a_2x+b_2y+c_2z=d_2
$$

$$
a_3x+b_3y+c_3z=d_3
$$

Our purpose is to find the values of x, y and z.

## **2. Steps of Gauss-Jacobi Method**

There are four important steps.

**Step 1: Check diagonal dominance**

A system should be diagonally dominant.

The conditions are:

$$
|a_1|>|b_1|+|c_1|
$$

$$
|b_2|>|a_2|+|c_2|
$$

$$
|c_3|>|a_3|+|b_3|
$$

If the equations are not diagonally dominant, rearrange them if possible.

**Step 2: Rearrange the equations**

Make x, y and z the subjects separately.

$$
x=\frac{d_1-b_1y-c_1z}{a_1}
$$

$$
y=\frac{d_2-a_2x-c_2z}{b_2}
$$

$$
z=\frac{d_3-a_3x-b_3y}{c_3}
$$

**Step 3: Choose initial guesses**

Usually, we take:

$$
x^{(0)}=0,\quad y^{(0)}=0,\quad z^{(0)}=0
$$

**Step 4: Calculate iterations**

Put the initial values into the equations and calculate new values.

Repeat until the answers become approximately constant.

## **3. Important rule to remember**

**Gauss-Jacobi rule**

In every iteration, use only the values from the previous iteration.

For example, when calculating iteration 2, use all values from iteration 1, not the newly calculated values of iteration 2.

## **4. Solved example from your notes**

According to page 2, solve:

$$
x+17y-2z=48
$$

$$
30x-2y+3z=75
$$

$$
2x+2y+18z=30
$$

**Step 1: Rearrange the equations**

Arrange them in this order:

$$
30x-2y+3z=75
$$

$$
x+17y-2z=48
$$

$$
2x+2y+18z=30
$$

Check diagonal dominance:

- $30>2+3$ ✓
- $17>1+2$ ✓
- $18>2+2$ ✓

Therefore, the system is diagonally dominant.

**Step 2: Make x, y and z the subjects**

$$
x=\frac{75+2y-3z}{30}
$$

$$
y=\frac{48-x+2z}{17}
$$

$$
z=\frac{30-2x-2y}{18}
$$

**Step 3: Initial guess**

$$
x^{(0)}=y^{(0)}=z^{(0)}=0
$$

**Step 4: First iteration**

$$
x^{(1)}=\frac{75+2(0)-3(0)}{30} =2.5
$$

$$
y^{(1)}=\frac{48-0+2(0)}{17} =2.8235
$$

$$
z^{(1)}=\frac{30-2(0)-2(0)}{18} =1.6667
$$

First iteration completed

Our first answer is:

$$
(x^{(1)},y^{(1)},z^{(1)})
$$

$$
=(2.5,\ 2.8235,\ 1.6667)
$$

We repeat this process for the next iterations.

According to your notes, the final approximate answer is:

$$
\boxed{x=2.580,\quad y=2.798,\quad z=1.069}
$$




# **Topic 2: Gauss-Seidel Method**

## **1. What is the Gauss-Seidel Method?**

The Gauss-Seidel method is an iterative numerical method used to find approximate solutions of simultaneous linear equations.

We calculate the values of $x,y,z$ repeatedly until they become approximately constant.

## **2. Steps of Gauss-Seidel Method**

**Step 1: Check diagonal dominance**

For three equations, check:

$$
|a_1|>|b_1|+|c_1|
$$

$$
|b_2|>|a_2|+|c_2|
$$

$$
|c_3|>|a_3|+|b_3|
$$

If necessary, rearrange the equations to achieve diagonal dominance.

**Step 2: Make x, y and z the subjects**

Write the equations in this form:

$$
x=\frac{d_1-b_1y-c_1z}{a_1}
$$

$$
y=\frac{d_2-a_2x-c_2z}{b_2}
$$

$$
z=\frac{d_3-a_3x-b_3y}{c_3}
$$

**Step 3: Choose initial guesses**

Usually:

$$
x^{(0)}=y^{(0)}=z^{(0)}=0
$$

**Step 4: Calculate iterations**

Calculate new values one by one, immediately using each updated value in the next equation.

## **3. Most important difference: Jacobi vs Seidel**

Remember this table for exams:

| Gauss-Jacobi                       | Gauss-Seidel                    |
| ---------------------------------- | ------------------------------- |
| Uses previous values               | Uses updated values immediately |
| Does not update values immediately | Updates values at each step     |
| Usually slower                     | Often faster                    |

**Easy example to understand:**

Suppose:

$$
x=2.5,\quad y=2.7,\quad z=1.1
$$

When calculating the new value of y:

- Jacobi uses the old value of x.
- Seidel uses the new value of x.

This is the main difference!

## **4. Example using the same equations**

We'll use the example from pages 2–4 of your notes.

$$
30x-2y+3z=75
$$

$$
x+17y-2z=48
$$

$$
2x+2y+18z=30
$$

Rearrange:

$$
x=\frac{75+2y-3z}{30}
$$

$$
y=\frac{48-x+2z}{17}
$$

$$
z=\frac{30-2x-2y}{18}
$$

Initial guess:

$$
x^{(0)}=y^{(0)}=z^{(0)}=0
$$

**Iteration 1**

First calculate x:

$$
x^{(1)}=\frac{75+2(0)-3(0)}{30}
$$

$$
\boxed{x^{(1)}=2.5}
$$

Now calculate y using the NEW x:

$$
y^{(1)}=\frac{48-2.5+2(0)}{17}
$$

$$
\boxed{y^{(1)}=2.6765}
$$

Now calculate z using NEW x and NEW y:

$$
z^{(1)}=\frac{30-2(2.5)-2(2.6765)}{18}
$$

$$
\boxed{z^{(1)}=1.0915}
$$

Iteration 1 completed

Notice how we used updated values immediately. That's Gauss-Seidel!



 # Chapter 4 – Polynomial Interpolation


# **Topic 3: Polynomial Interpolation**

## **1. What is Polynomial Interpolation?**

According to your notes:

Let

$$
y=f(x)
$$

be a function of $x$.

Suppose we are given some values of $y$, corresponding to given values of $x$.

- Values of $x$ are called **Arguments**.
- Values of $y$ are called **Entries**.

**Definition:**

Interpolation is the process of finding the value of a function $f(x)$ for any intermediate value of the argument $x$, between the given values.

### **Example**

Suppose we have this table:

| x | y  |
| - | -- |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 40 |

Question: Find the value of y when x = 2.5.

We know that 2.5 lies between 2 and 3.

Using the pattern in the table:

$$
\boxed{y=25}
$$

This is called **Interpolation** because we found a value between the given values.

## **2. What is Extrapolation?**

According to your notes:

Extrapolation is the process of finding the value of $f(x)$ outside the given values of the argument.

### **Example**

Using the same table:

| x | y  |
| - | -- |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 40 |

Question: Find y when x = 5.

Here, x = 5 is outside the given range.

Using the pattern:

$$
\boxed{y=50}
$$

This is called **Extrapolation**.

## **3. Difference between Interpolation and Extrapolation**

Interpolation

**Finding a value between the given data points.**


Example: Given x = 1, 2, 3, 4; find y at x = 2.5.

Extrapolation

**Finding a value outside the given data points.**


Example: Given x = 1, 2, 3, 4; find y at x = 5.


# **Topic 4: Finite Difference Operators**

Chapter 4 · Pages 6–8 of your handwritten notes

Finite Difference Operators are used in Numerical Analysis to calculate differences between the values of a function.

Your notes introduce these operators:

1. Forward Difference Operator $\Delta$
2. Backward Difference Operator $\nabla$
3. Shift Operator $E$

Today we'll focus on the **Forward Difference Operator** only.

## **1. Forward Difference Operator (Δ)**

The symbol used for Forward Difference Operator is:

$$
\boxed{\Delta}
$$

It is used to find the difference between two consecutive values of $y$.

**Definition:**

Let

$$
y_0,y_1,y_2,\ldots,y_n
$$

be the values of $y=f(x)$ at equally spaced arguments.

Equal spacing means:

$$
x_1-x_0=x_2-x_1=h
$$

Here, $h$ represents the equal interval or spacing.

## **2. First Forward Difference**

The formula is:

$$
\boxed{\Delta y_0=y_1-y_0}
$$

Similarly:

$$
\Delta y_1=y_2-y_1
$$

$$
\Delta y_2=y_3-y_2
$$

**Remember:** Subtract the previous y value from the next y value.

## **3. Second Forward Difference**

To calculate the second difference, take the difference of the first differences.

Formula:

$$
\Delta^2y_0=\Delta(\Delta y_0)
$$

$$
=\Delta y_1-\Delta y_0
$$

Therefore:

$$
\boxed{\Delta^2y_0=y_2-2y_1+y_0}
$$

## **4. Third Forward Difference**

Similarly, the third difference is:

$$
\Delta^3y_0=\Delta(\Delta^2y_0)
$$

In general:

$$
\boxed{\Delta^n y_0=\Delta(\Delta^{n-1}y_0)}
$$

Don't worry if this looks difficult. Let's solve an example.

## **5. Solved Example**

Suppose we are given:

| x | y  |
| - | -- |
| 1 | 1  |
| 2 | 4  |
| 3 | 9  |
| 4 | 16 |

Find the first and second forward differences.

**Step 1: Calculate first differences**

$$
\Delta y_0=y_1-y_0
$$

$$
=4-1=3
$$

Next:

$$
\Delta y_1=9-4=5
$$

Next:

$$
\Delta y_2=16-9=7
$$

**Step 2: Calculate second differences**

$$
\Delta^2y_0=5-3=2
$$

$$
\Delta^2y_1=7-5=2
$$

Final difference table

| x | y  | Δy | Δ²y |
| - | -- | -- | --- |
| 1 | 1  | 3  | 2   |
| 2 | 4  | 5  |     |
| 3 | 9  | 7  |     |
| 4 | 16 |    |     |

So our answers are:

$$
\boxed{\Delta y=3,5,7}
$$

$$
\boxed{\Delta^2y=2,2}
$$

## **6. Important formulas for exams**

Learn these three formulas:

| Difference | Formula                             |
| ---------- | ----------------------------------- |
| First      | $\Delta y_0=y_1-y_0$            |
| Second     | $\Delta^2y_0=y_2-2y_1+y_0$      |
| Third      | $\Delta^3y_0=y_3-3y_2+3y_1-y_0$ |




# **Topic 5: Backward Difference Operator (∇)**


This topic is very similar to the Forward Difference Operator, but the direction of subtraction is different.

## **1. What is Backward Difference Operator?**

The symbol used for Backward Difference Operator is:

$$
\boxed{\nabla}
$$

It is used to calculate the difference between consecutive values of $y$, moving from the current value towards the previous value.

**Definition:**

Let

$$
y_0,y_1,y_2,\ldots,y_n
$$

be the values of $y=f(x)$ at equally spaced arguments.

The backward difference is defined as:

$$
\boxed{\nabla y_n=y_n-y\_{n-1}}
$$

## **2. First Backward Difference**

The formulas are:

$$
\nabla y_1=y_1-y_0
$$

$$
\nabla y_2=y_2-y_1
$$

$$
\nabla y_3=y_3-y_2
$$

**Remember:** Current value minus previous value.

## **3. Second Backward Difference**

The second difference is calculated by taking the difference of the first backward differences.

$$
\nabla^2y_2=\nabla(\nabla y_2)
$$

$$
=\nabla y_2-\nabla y_1
$$

Therefore:

$$
=(y_2-y_1)-(y_1-y_0)
$$

Our final formula is:

$$
\boxed{\nabla^2y_2=y_2-2y_1+y_0}
$$

## **4. Third Backward Difference**

Similarly:

$$
\boxed{\nabla^3y_3=y_3-3y_2+3y_1-y_0}
$$

## **5. Solved Example**

Suppose we are given this table:

| x | y  |
| - | -- |
| 1 | 2  |
| 2 | 5  |
| 3 | 10 |
| 4 | 17 |

Find the first and second backward differences.

**Step 1: Calculate first backward differences**

$$
\nabla y_1=5-2=3
$$

$$
\nabla y_2=10-5=5
$$

$$
\nabla y_3=17-10=7
$$

**Step 2: Calculate second backward differences**

$$
\nabla^2y_2=5-3=2
$$

$$
\nabla^2y_3=7-5=2
$$

Final difference table

| x | y  | ∇y | ∇²y |
| - | -- | -- | --- |
| 1 | 2  | —  | —   |
| 2 | 5  | 3  | —   |
| 3 | 10 | 5  | 2   |
| 4 | 17 | 7  | 2   |

Therefore:

$$
\boxed{\nabla y=3,5,7}
$$

$$
\boxed{\nabla^2y=2,2}
$$

## **6. Difference between Forward and Backward Operators**

This is important for exams.

| Forward (Δ)              | Backward (∇)             |
| ------------------------ | ------------------------ |
| Uses next value          | Uses previous value      |
| $\Delta y_0=y_1-y_0$ | $\nabla y_1=y_1-y_0$ |
| Moves forward            | Moves backward           |

**Easy trick to remember:**

- Forward = Next − Current.
- Backward = Current − Previous.

## **7. Important formulas for exams**

| Operator | First difference         | Second difference              |
| -------- | ------------------------ | ------------------------------ |
| Forward  | $\Delta y_0=y_1-y_0$ | $\Delta^2y_0=y_2-2y_1+y_0$ |
| Backward | $\nabla y_1=y_1-y_0$ | $\nabla^2y_2=y_2-2y_1+y_0$ |

---


# **Topic 6: Shift Operator (E)**

Chapter 4 

This topic is very important because it introduces a new operator called the **Shift Operator**.

## **1. What is a Shift Operator?**

The symbol used for Shift Operator is:

$$
\boxed{E}
$$

**Definition:**

The Shift Operator is an operator that shifts the function forward by one step.

If the interval is $h$, then:

$$
\boxed{Ef(x)=f(x+h)}
$$

This means that we replace $x$ with $x+h$.

### **Example**

Suppose:

$$
f(x)=x^2
$$

Find $Ef(x)$.

Using the formula:

$$
Ef(x)=f(x+h)
$$

Put $x+h$ in place of x:

$$
=(x+h)^2
$$

Therefore:

$$
\boxed{Ef(x)=(x+h)^2}
$$

## **2. Shift Operator on y values**

According to your notes:

$$
\boxed{Ey_r=y\_{r+1}}
$$

This means:

- $Ey_0=y_1$
- $Ey_1=y_2$
- $Ey_2=y_3$
- $Ey_3=y_4$

The operator shifts the value forward by one position.

## **3. Higher Powers of Shift Operator**

Your notes give these important formulas:

**First power:**

$$
Ef(x)=f(x+h)
$$

**Second power:**

$$
E^2f(x)=f(x+2h)
$$

**Third power:**

$$
E^3f(x)=f(x+3h)
$$

**General formula:**

$$
\boxed{E^nf(x)=f(x+nh)}
$$

Remember this formula for exams!

## **4. Negative Powers of Shift Operator**

Negative powers shift the function backward.

$$
\boxed{E^{-1}f(x)=f(x-h)}
$$

Similarly:

$$
E^{-2}f(x)=f(x-2h)
$$

General formula:

$$
\boxed{E^{-n}f(x)=f(x-nh)}
$$

**Easy trick:**

- Positive power = Forward shifting.
- Negative power = Backward shifting.

## **5. Important identity:&#x20;**$E=1+\Delta$

Important exam question

Your notes include the proof of this identity.

**We have to prove:**

$$
\boxed{E=1+\Delta}
$$

**Proof:**

Taking Left Hand Side:

$$
L.H.S=E
$$

Applying it to $f(x)$:

$$
Ef(x)=f(x+h)
$$

Now Right Hand Side:

$$
R.H.S=(1+\Delta)f(x)
$$

$$
=f(x)+\Delta f(x)
$$

We know:

$$
\Delta f(x)=f(x+h)-f(x)
$$

Putting this value:

$$
=f(x)+f(x+h)-f(x)
$$

Cancel $f(x)$:

$$
=f(x+h)
$$

Therefore:

$$
R.H.S=f(x+h)
$$

And:

$$
L.H.S=R.H.S
$$

Hence proved:

$$
\boxed{E=1+\Delta}
$$

**Note:** Here, $1$ represents the identity operator.

## **6. Important formulas to memorize**

| Formula                  | Meaning                 |
| ------------------------ | ----------------------- |
| $Ef(x)=f(x+h)$       | Forward shift           |
| $E^2f(x)=f(x+2h)$    | Two-step forward shift  |
| $E^nf(x)=f(x+nh)$    | n-step forward shift    |
| $E^{-1}f(x)=f(x-h)$  | One-step backward shift |
| $E^{-n}f(x)=f(x-nh)$ | n-step backward shift   |
| $E=1+\Delta$         | Important identity      |





# **Topic 7: Relations Between Difference Operators**

Chapter 4

There are several identities, and **their proofs are important for exams**.

## **1. Important identities**

First, memorize these formulas:

# **Four important identities**

$$
\boxed{E=1+\Delta}
$$

$$
\boxed{E^{-1}=1-\nabla}
$$

$$
\boxed{\Delta\nabla=\nabla\Delta}
$$

$$
\boxed{E^{-1}\Delta=\Delta E^{-1}}
$$

Two more useful relations can be obtained from the first two:

$$
\boxed{\Delta=E\nabla}
$$

$$
\boxed{\nabla=E^{-1}\Delta}
$$

Let's understand their proofs one by one.

## **2. First identity: Prove&#x20;**$E^{-1}=1-\nabla$

**Proof:**

Taking Left Hand Side:

$$
L.H.S=E^{-1}
$$

Applying it to $f(x)$:

$$
E^{-1}f(x)=f(x-h)
$$

Taking Right Hand Side:

$$
R.H.S=(1-\nabla)f(x)
$$

$$
=f(x)-\nabla f(x)
$$

We know:

$$
\nabla f(x)=f(x)-f(x-h)
$$

Putting this value:

$$
=f(x)-[f(x)-f(x-h)]
$$

Opening brackets:

$$
=f(x)-f(x)+f(x-h)
$$

Therefore:

$$
R.H.S=f(x-h)
$$

We get:

$$
L.H.S=R.H.S
$$

Hence proved:

$$
\boxed{E^{-1}=1-\nabla}
$$

## **3. Second identity: Prove&#x20;**$\Delta\nabla=\nabla\Delta$

Important proof for exams

We have to prove:

$$
L.H.S=\Delta\nabla f(x)
$$

First, apply the backward difference:

$$
\nabla f(x)=f(x)-f(x-h)
$$

Now apply forward difference:

$$
\Delta[\nabla f(x)]
$$

$$
=\nabla f(x+h)-\nabla f(x)
$$

Substitute:

$$
=[f(x+h)-f(x)]-[f(x)-f(x-h)]
$$

Simplify:

$$
=f(x+h)-2f(x)+f(x-h)
$$

Therefore:

$$
L.H.S=f(x+h)-2f(x)+f(x-h)
$$

Now take Right Hand Side:

$$
R.H.S=\nabla\Delta f(x)
$$

First:

$$
\Delta f(x)=f(x+h)-f(x)
$$

Apply backward difference:

$$
=\Delta f(x)-\Delta f(x-h)
$$

Substitute:

$$
=[f(x+h)-f(x)]-[f(x)-f(x-h)]
$$

Simplify:

$$
=f(x+h)-2f(x)+f(x-h)
$$

Therefore:

$$
L.H.S=R.H.S
$$

Hence proved:

$$
\boxed{\Delta\nabla=\nabla\Delta}
$$

**Easy point:** Both sides give the same result.

## **4. Third identity: Prove&#x20;**$E^{-1}\Delta=\Delta E^{-1}$

Taking Left Hand Side:

$$
L.H.S=E^{-1}\Delta f(x)
$$

We know:

$$
\Delta f(x)=f(x+h)-f(x)
$$

Therefore:

$$
=E^{-1}[f(x+h)-f(x)]
$$

Apply backward shift:

$$
=f(x+h-h)-f(x-h)
$$

$$
=f(x)-f(x-h)\tag{1}
$$

Now Right Hand Side:

$$
R.H.S=\Delta E^{-1}f(x)
$$

$$
=\Delta[f(x-h)]
$$

Apply forward difference:

$$
=f(x-h+h)-f(x-h)
$$

$$
=f(x)-f(x-h)\tag{2}
$$

From equations (1) and (2):

$$
L.H.S=R.H.S
$$

Hence proved:

$$
\boxed{E^{-1}\Delta=\Delta E^{-1}}
$$

## **5. Other useful relations**

Using our first two identities:

$$
E=1+\Delta
$$

And:

$$
E^{-1}=1-\nabla
$$

We can obtain:

**Relation 1:**

$$
\Delta=E-1
$$

**Relation 2:**

$$
\nabla=1-E^{-1}
$$

**Relation 3:**

$$
\Delta=E\nabla
$$

Because:

$$
E\nabla=E(1-E^{-1})
$$

$$
=E-1=\Delta
$$

**Relation 4:**

$$
\nabla=E^{-1}\Delta
$$

Because:

$$
E^{-1}\Delta=E^{-1}(E-1)
$$

$$
=1-E^{-1}=\nabla
$$

These are useful identities to remember when solving numerical analysis questions.

## **6. Quick revision table**

| Operator relation    | Formula                          |
| -------------------- | -------------------------------- |
| Shift and Forward    | $E=1+\Delta$                 |
| Backward and Shift   | $E^{-1}=1-\nabla$            |
| Forward and Backward | $\Delta\nabla=\nabla\Delta$  |
| Shift and Forward    | $E^{-1}\Delta=\Delta E^{-1}$ |
| Forward relation     | $\Delta=E\nabla$             |
| Backward relation    | $\nabla=E^{-1}\Delta$        |



# **Topic 8: Central Difference Operator (δ)**

Chapter 4 

This topic introduces another important difference operator called the **Central Difference Operator**.

## **1. What is Central Difference Operator?**

The symbol used for Central Difference Operator is:

$$
\boxed{\delta}
$$

It calculates the difference between two function values equally spaced on either side of the central point.

**Definition:**

According to your notes:

$$
\boxed{\delta f(x)=f(x+\frac h2)-f(x-\frac h2)}
$$

Here:

- $h$ = equal interval.
- $x+\frac h2$ = forward half-step.
- $x-\frac h2$ = backward half-step.

## **2. Formula using Shift Operator**

We know:

$$
E^{1/2}f(x)=f(x+\frac h2)
$$

And:

$$
E^{-1/2}f(x)=f(x-\frac h2)
$$

Putting these into the central difference formula:

$$
\delta f(x)=E^{1/2}f(x)-E^{-1/2}f(x)
$$

Therefore:

$$
\boxed{\delta=E^{1/2}-E^{-1/2}}
$$

**Remember this formula for exams!**

## **3. Average Operator (μ)**

Your notes also introduce another operator called the Average Operator.

Its symbol is:

$$
\boxed{\mu}
$$

The formula is:

$$
\mu f(x)=\frac{f(x+\frac h2)+f(x-\frac h2)}{2}
$$

Using the shift operator:

$$
\mu f(x)=\frac12[E^{1/2}f(x)+E^{-1/2}f(x)]
$$

Therefore:

$$
\boxed{\mu=\frac12(E^{1/2}+E^{-1/2})}
$$

Easy trick:

- Central difference $\delta$ uses subtraction.
- Average operator $\mu$ uses addition and division by 2.

## **4. Important proof: Prove&#x20;**$\Delta=\nabla E=\delta E^{1/2}$

Important exam question

We have to prove:

$$
\boxed{\Delta=\nabla E=\delta E^{1/2}}
$$

**Proof:**

First, take:

$$
L.H.S=\Delta f(x)
$$

We know:

$$
\Delta f(x)=f(x+h)-f(x)
$$

Now take:

$$
\nabla E f(x)
$$

$$
=\nabla[f(x+h)]
$$

$$
=f(x+h)-f(x)
$$

Therefore:

$$
\boxed{\nabla E=\Delta}
$$

Now take:

$$
\delta E^{1/2}f(x)
$$

$$
=\delta[f(x+\frac h2)]
$$

Using the central difference formula:

$$
=f(x+h)-f(x)
$$

Therefore:

$$
\boxed{\delta E^{1/2}=\Delta}
$$

Hence proved:

$$
\boxed{\Delta=\nabla E=\delta E^{1/2}}
$$

## **5. Another important proof: Prove&#x20;**$\mu=\sqrt{1+\frac14\delta^2}$

This proof is also given on page 11 of your notes.

We have to prove:

$$
\boxed{\mu=\sqrt{1+\frac14\delta^2}}
$$

**Proof:**

Taking Right Hand Side:

$$
R.H.S=\sqrt{1+\frac14\delta^2}
$$

We know:

$$
\delta=E^{1/2}-E^{-1/2}
$$

Substitute:

$$
=\sqrt{1+\frac14(E^{1/2}-E^{-1/2})^2}
$$

Multiply inside:

$$
=\sqrt{1+\frac14(E+E^{-1}-2)}
$$

Taking common denominator:

$$
=\sqrt{\frac{4+E+E^{-1}-2}{4}}
$$

$$
=\frac12\sqrt{2+E+E^{-1}}
$$

We can write:

$$
=\frac12\sqrt{(E^{1/2}+E^{-1/2})^2}
$$

Therefore:

$$
=\frac12(E^{1/2}+E^{-1/2})
$$

We know:

$$
\mu=\frac12(E^{1/2}+E^{-1/2})
$$

Hence proved:

$$
\boxed{\mu=\sqrt{1+\frac14\delta^2}}
$$

## **6. Important formulas for exams**

Learn this table:

| Operator           | Formula                             |
| ------------------ | ----------------------------------- |
| Central Difference | $\delta=E^{1/2}-E^{-1/2}$       |
| Average Operator   | $\mu=\frac12(E^{1/2}+E^{-1/2})$ |
| Relation 1         | $\Delta=\nabla E$               |
| Relation 2         | $\Delta=\delta E^{1/2}$         |
| Relation 3         | $\mu=\sqrt{1+\frac14\delta^2}$  |



# **Topic 9: Newton Forward Interpolation Formula**

Chapter 4 

Important numerical question

## **1. What is Newton Forward Interpolation?**

Newton Forward Interpolation is a numerical method used to find an unknown value of $y$ when the given values of $x$ are equally spaced.

It is also known as the **Newton-Gregory Forward Formula**.

**When do we use it?**

We use this formula when the required value of $x$ is near the beginning of the given data table.

For example, if the given x values are:

$$
0,\ 1,\ 2,\ 3,\ 4
$$

And we need to find the value near $x=0$, we use Newton Forward Interpolation.

## **2. Newton Forward Interpolation Formula**

## **Main formula**

$$
\begin{aligned} y={}&y_0+u\Delta y_0\\ &+\frac{u(u-1)}{2!}\Delta^2y_0\\ &+\frac{u(u-1)(u-2)}{3!}\Delta^3y_0\\ &+\cdots \end{aligned}
$$

This is the formula you should memorize for exams.

## **3. Meaning of symbols**

Don't worry about the formula. Let's understand each symbol.

| Symbol            | Meaning                   |
| ----------------- | ------------------------- |
| $y$           | Required value            |
| $y_0$         | First value of y          |
| $u$           | Relative position         |
| $h$           | Equal interval            |
| $\Delta y_0$  | First forward difference  |
| $\Delta^2y_0$ | Second forward difference |
| $\Delta^3y_0$ | Third forward difference  |

The most important formula for calculating $u$ is:

$$
\boxed{u=\frac{x-x_0}{h}}
$$

Where:

- $x$ = required value.
- $x_0$ = first value of x.
- $h$ = common difference between x values.

## **4. Solved numerical example from your notes**

**Question:** Use Newton Forward Interpolation to find the cubic polynomial in $x$, given:

| x | 0 | 1 | 2 | 3  |
| - | - | - | - | -- |
| y | 1 | 2 | 1 | 10 |

We will solve it step by step.

**Step 1: Find the value of h**

$$
h=1-0=1
$$

Also:

$$
x_0=0
$$

**Step 2: Calculate u**

$$
u=\frac{x-x_0}{h}
$$

$$
u=\frac{x-0}{1}
$$

Therefore:

$$
\boxed{u=x}
$$

**Step 3: Make the forward difference table**

First difference:

$$
\Delta y_0=2-1=1
$$

$$
\Delta y_1=1-2=-1
$$

$$
\Delta y_2=10-1=9
$$

Second difference:

$$
\Delta^2y_0=-1-1=-2
$$

$$
\Delta^2y_1=9-(-1)=10
$$

Third difference:

$$
\Delta^3y_0=10-(-2)=12
$$

Our completed table:

| x | y  | Δy | Δ²y | Δ³y |
| - | -- | -- | --- | --- |
| 0 | 1  | 1  | -2  | 12  |
| 1 | 2  | -1 | 10  |     |
| 2 | 1  | 9  |     |     |
| 3 | 10 |    |     |     |

**Step 4: Put values into Newton Forward Formula**

We know:

$$
\begin{aligned} y={}&y_0+u\Delta y_0\\ &+\frac{u(u-1)}{2!}\Delta^2y_0\\ &+\frac{u(u-1)(u-2)}{3!}\Delta^3y_0 \end{aligned}
$$

Put the values:

$$
\begin{aligned} y={}&1+u(1)\\ &+\frac{u(u-1)}{2}(-2)\\ &+\frac{u(u-1)(u-2)}{6}(12) \end{aligned}
$$

Simplify:

$$
y=1+u-u(u-1)+2u(u-1)(u-2)
$$

Since $u=x$:

$$
y=1+x-x(x-1)+2x(x-1)(x-2)
$$

Expand:

$$
y=1+x-x^2+x+2(x^3-3x^2+2x)
$$

Finally:

$$
\boxed{y=2x^3-7x^2+6x+1}
$$

Final answer

This is the required cubic polynomial.

**Step 5: Find&#x20;**$f(4)$

Your notes also calculate the value at $x=4$.

$$
f(4)=2(4)^3-7(4)^2+6(4)+1
$$

$$
=128-112+24+1
$$

$$
\boxed{f(4)=41}
$$

Excellent! We've completed the numerical example from your notes.&#x20;

Numerical analysis after mid.pdf



## **5. Important exam points**

Remember these four things:

1. Newton Forward is used near the beginning of the table.
2. The x values must be equally spaced.
3. Calculate the forward difference table first.
4. Calculate $u=(x-x_0)/h$ before substituting into the formula.



# **Topic 10: Newton Backward Interpolation Formula**

Chapter 4 ·

Important numerical question

## **1. What is Newton Backward Interpolation?**

Newton Backward Interpolation is a numerical method used to find an unknown value of $y$ when the given values of $x$ are equally spaced.

It is also known as the **Newton-Gregory Backward Formula**.

**When do we use it?**

We use this formula when the required value of $x$ is near the end of the given data table.

For example, if the given x values are:

$$
0,\ 1,\ 2,\ 3,\ 4
$$

And we need to find the value near $x=4$, we use Newton Backward Interpolation.

## **2. Newton Backward Interpolation Formula**

## **Main formula**

$$
\begin{aligned} y={}&y_n+v\nabla y_n\\ &+\frac{v(v+1)}{2!}\nabla^2y_n\\ &+\frac{v(v+1)(v+2)}{3!}\nabla^3y_n\\ &+\cdots \end{aligned}
$$

Memorize this formula for your exams.

## **3. Meaning of symbols**

| Symbol            | Meaning                    |
| ----------------- | -------------------------- |
| $y$           | Required value             |
| $y_n$         | Last value of y            |
| $v$           | Relative position          |
| $h$           | Equal interval             |
| $\nabla y_n$  | First backward difference  |
| $\nabla^2y_n$ | Second backward difference |
| $\nabla^3y_n$ | Third backward difference  |

The formula for calculating $v$ is:

$$
\boxed{v=\frac{x-x_n}{h}}
$$

Where:

- $x$ = required value.
- $x_n$ = last value of x.
- $h$ = common interval between x values.

## **4. Difference between Newton Forward and Backward**

| Newton Forward          | Newton Backward        |
| ----------------------- | ---------------------- |
| Uses $\Delta$       | Uses $\nabla$      |
| Starts from first value | Starts from last value |
| Uses $y_0$          | Uses $y_n$         |
| Uses $u$            | Uses $v$           |
| Near beginning          | Near end               |

**Easy trick:**

- Beginning = Forward.
- Ending = Backward.

## **5. Solved numerical example from your notes**

**Question:** A function $y$ is given by the following table. Estimate the value of $y$ at $x=5$.

| x | 0  | 1  | 2   | 3   | 4   | 5 |
| - | -- | -- | --- | --- | --- | - |
| y | 79 | 91 | 105 | 116 | 127 | ? |

Let's solve it step by step.

**Step 1: Find h and v**

Given:

$$
x_n=4,\quad x=5
$$

$$
h=1
$$

Formula:

$$
v=\frac{x-x_n}{h}
$$

Putting values:

$$
v=\frac{5-4}{1}
$$

$$
\boxed{v=1}
$$

**Step 2: Make the backward difference table**

First backward differences:

$$
91-79=12
$$

$$
105-91=14
$$

$$
116-105=11
$$

$$
127-116=11
$$

Second differences:

$$
14-12=2
$$

$$
11-14=-3
$$

$$
11-11=0
$$

Third differences:

$$
-3-2=-5
$$

$$
0-(-3)=3
$$

Fourth difference:

$$
3-(-5)=8
$$

Completed table:

| x | y   | ∇y | ∇²y | ∇³y | ∇⁴y |
| - | --- | -- | --- | --- | --- |
| 0 | 79  |    |     |     |     |
| 1 | 91  | 12 |     |     |     |
| 2 | 105 | 14 | 2   |     |     |
| 3 | 116 | 11 | -3  | -5  |     |
| 4 | 127 | 11 | 0   | 3   | 8   |

For backward interpolation, we use the last entries:

$$
\begin{aligned} y_n&=127\\ \nabla y_n&=11\\ \nabla^2y_n&=0\\ \nabla^3y_n&=3\\ \nabla^4y_n&=8 \end{aligned}
$$

**Step 3: Put values into the formula**

$$
\begin{aligned} y={}&y_n+v\nabla y_n\\ &+\frac{v(v+1)}{2!}\nabla^2y_n\\ &+\frac{v(v+1)(v+2)}{3!}\nabla^3y_n\\ &+\frac{v(v+1)(v+2)(v+3)}{4!}\nabla^4y_n \end{aligned}
$$

Put the values:

$$
\begin{aligned} y={}&127+(1)(11)\\ &+\frac{1(2)}{2}(0)\\ &+\frac{1(2)(3)}{6}(3)\\ &+\frac{1(2)(3)(4)}{24}(8) \end{aligned}
$$

Simplify:

$$
y=127+11+0+3+8
$$

Final answer

$$
\boxed{f(5)=149}
$$

So the estimated value of y at $x=5$ is **149**.

## **6. Important exam points**

1. Make sure the x values are equally spaced.
2. Use the backward difference table.
3. Take the last values of each difference column.
4. Calculate $v=(x-x_n)/h$.
5. Substitute carefully into the Newton Backward Formula.
