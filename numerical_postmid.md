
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
\boxed{\nabla y_n=y_n-y_{n-1}}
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
\boxed{Ey_r=y_{r+1}}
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



# **Topic 11: Gauss Forward Interpolation Formula**

## **1. Introduction**

Gauss Forward Interpolation is a numerical method used to find an unknown value of $y$ for a given value of $x$, when the values in the data table are equally spaced.

It is a **central difference interpolation formula**.

**When do we use it?**

- When the values of $x$ are equally spaced.
- When the required value of $x$ is near the middle of the given data.
- According to your notes, it is generally used when:

$$ 0<u<\frac12 $$

where

$$ u=\frac{x-x_0}{h} $$

Here:

- $x$ = required value.
- $x_0$ = selected central value (origin).
- $h$ = common difference between consecutive $x$-values.

## **2. Gauss Forward Interpolation Formula**

The formula is:

$$ \begin{aligned} y={}&y_0+u\Delta y_0\\ &+\frac{u(u-1)}{2!}\Delta^2y_{-1}\\ &+\frac{(u+1)u(u-1)}{3!}\Delta^3y_{-1}\\ &+\frac{(u+1)u(u-1)(u-2)}{4!} \Delta^4y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)(u-2)}{5!} \Delta^5y_{-2}+\cdots \end{aligned} $$

**Remember:** The differences are selected around the central value $y_0$, starting with $\Delta y_0$, then $\Delta^2y_{-1}$, and so on.

## **3. Solved Example**

Using the following data, find the value of $y$ when $x=2.7$.

| $x$ | $y$ |
| ------- | ------- |
| 1.5     | 37.9    |
| 2.0     | 246.2   |
| 2.5     | 409.3   |
| 3.0     | 537.2   |
| 3.5     | 636.3   |
| 4.0     | 715.9   |

### **Step 1: Find the common difference&#x20;**$h$

$$ h=2.0-1.5=0.5 $$

### **Step 2: Select the origin&#x20;**$x_0$

We select the central value:

$$ x_0=2.5 $$

Therefore,

$$ y_0=409.3 $$

### **Step 3: Calculate&#x20;**$u$

We know:

$$ u=\frac{x-x_0}{h} $$

Put the values:

$$ u=\frac{2.7-2.5}{0.5} $$

$$ \boxed{u=0.4} $$

Since $0<u<0.5$, we can use Gauss Forward Interpolation.

## **4. Complete Finite Difference Table**

Now we calculate all the differences.

**First difference (**$\Delta y$**):**

Subtract consecutive $y$-values:

$$ 246.2-37.9=208.3 $$

$$ 409.3-246.2=163.1 $$

**Second difference (**$\Delta^2y$**):**

Subtract consecutive first differences:

$$ 163.1-208.3=-45.2 $$

Continue in the same way for the remaining columns.

COMPLETE DIFFERENCE TABLE

| Index | $x$ | $y$   | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ | $\Delta^5y$ |
| ----- | ------- | --------- | -------------- | --------------- | --------------- | --------------- | --------------- |
| -2    | 1.5     | 37.9      | 208.3          | -45.2           | 10.0            | -3.6            | 6.5             |
| -1    | 2.0     | 246.2     | 163.1          | -35.2           | 6.4             | 2.9             |                 |
| **0** | **2.5** | **409.3** | **127.9**      | **-28.8**       | **9.3**         |                 |                 |
| 1     | 3.0     | 537.2     | 99.1           | -19.5           |                 |                 |                 |
| 2     | 3.5     | 636.3     | 79.6           |                 |                 |                 |                 |
| 3     | 4.0     | 715.9     |                |                 |                 |                 |                 |



Important

&#x20;The bold row is our selected origin, $x_0=2.5$.



## **5. Select the Required Differences**

According to Gauss Forward formula, we need these values:

| Formula term          | Selected value |
| --------------------- | -------------- |
| $y_0$             | 409.3          |
| $\Delta y_0$      | 127.9          |
| $\Delta^2y_{-1}$ | -35.2          |
| $\Delta^3y_{-1}$ | 6.4            |
| $\Delta^4y_{-2}$ | -3.6           |
| $\Delta^5y_{-2}$ | 6.5            |

## **6. Put Values in the Formula**

Our formula is:

$$ \begin{aligned} y={}&y_0+u\Delta y_0\\ &+\frac{u(u-1)}{2!}\Delta^2y_{-1}\\ &+\frac{(u+1)u(u-1)}{3!}\Delta^3y_{-1}\\ &+\frac{(u+1)u(u-1)(u-2)}{4!} \Delta^4y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)(u-2)}{5!} \Delta^5y_{-2} \end{aligned} $$

Putting $u=0.4$ and our selected differences:

$$ \begin{aligned} y={}&409.3+(0.4)(127.9)\\ &+\frac{(0.4)(-0.6)}{2}(-35.2)\\ &+\frac{(1.4)(0.4)(-0.6)}{6}(6.4)\\ &+\frac{(1.4)(0.4)(-0.6)(-1.6)}{24}(-3.6)\\ &+\frac{(2.4)(1.4)(0.4)(-0.6)(-1.6)}{120}(6.5) \end{aligned} $$

Now calculate each term:

$$ \begin{aligned} y={}&409.3+51.16\\ &+4.224-0.3584\\ &-0.08064+0.069888 \end{aligned} $$

$$ \boxed{y=464.314848} $$

Final Answer

$$ \boxed{y\approx464.315} $$

## **7. Quick Revision: What to Remember in the Exam**

1. Find $h$.
2. Select the central origin $x_0$.
3. Calculate $u=(x-x_0)/h$.
4. Make the complete difference table.
5. Select differences according to Gauss Forward formula.
6. Substitute values and calculate the answer.



# **Topic 12: Gauss Backward Interpolation Formula**

## **1. Introduction**

Gauss Backward Interpolation is a central difference interpolation method used to find an unknown value of $y$ when the given $x$-values are equally spaced.

It is particularly useful when the required value of $x$ is slightly **less than the selected central value**.

The usual condition is:

$$ -\frac12<u<0 $$

where

$$ u=\frac{x-x_0}{h} $$

- $x$ = required value.
- $x_0$ = selected central value (origin).
- $h$ = common difference.

## **2. Gauss Backward Interpolation Formula**

$$ \begin{aligned} y={}&y_0+u\Delta y_{-1}\\ &+\frac{u(u+1)}{2!}\Delta^2y_{-1}\\ &+\frac{(u+1)u(u-1)}{3!}\Delta^3y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)}{4!} \Delta^4y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)(u-2)}{5!} \Delta^5y_{-2}+\cdots \end{aligned} $$

**Important difference from Gauss Forward:**

- Gauss Forward starts with $\Delta y_0$.
- Gauss Backward starts with $\Delta y_{-1}$.

## **3. Solved Example**

Using the following data, find $y$ when $x=2.3$.

| $x$ | $y$ |
| ------- | ------- |
| 1.5     | 37.9    |
| 2.0     | 246.2   |
| 2.5     | 409.3   |
| 3.0     | 537.2   |
| 3.5     | 636.3   |
| 4.0     | 715.9   |

### **Step 1: Find common difference**

$$ h=2.0-1.5=0.5 $$

### **Step 2: Select origin**

Choose the central value:

$$ x_0=2.5 $$

Therefore,

$$ y_0=409.3 $$

### **Step 3: Calculate&#x20;**$u$

$$ u=\frac{x-x_0}{h} $$

$$ u=\frac{2.3-2.5}{0.5} $$

$$ \boxed{u=-0.4} $$

Since $-0.5<u<0$, Gauss Backward is suitable.

## **4. Complete Finite Difference Table**

Let's calculate the differences.

**First difference:**

$$ \Delta y= y_{\text{next}}-y_{\text{previous}} $$

For example:

$$ 246.2-37.9=208.3 $$

**Second difference:**

$$ 163.1-208.3=-45.2 $$

Continue the same process for the remaining columns.

COMPLETE DIFFERENCE TABLE

| Index | $x$ | $y$   | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ | $\Delta^5y$ |
| ----- | ------- | --------- | -------------- | --------------- | --------------- | --------------- | --------------- |
| -2    | 1.5     | 37.9      | 208.3          | -45.2           | 10.0            | -3.6            | 6.5             |
| -1    | 2.0     | 246.2     | 163.1          | -35.2           | 6.4             | 2.9             |                 |
| **0** | **2.5** | **409.3** | **127.9**      | **-28.8**       | **9.3**         |                 |                 |
| 1     | 3.0     | 537.2     | 99.1           | -19.5           |                 |                 |                 |
| 2     | 3.5     | 636.3     | 79.6           |                 |                 |                 |                 |
| 3     | 4.0     | 715.9     |                |                 |                 |                 |                 |

The bold row is our origin $x_0=2.5$.

## **5. Select the Required Differences**

According to Gauss Backward formula:

| Formula term          | Value |
| --------------------- | ----- |
| $y_0$             | 409.3 |
| $\Delta y_{-1}$  | 163.1 |
| $\Delta^2y_{-1}$ | -35.2 |
| $\Delta^3y_{-2}$ | 10.0  |
| $\Delta^4y_{-2}$ | -3.6  |
| $\Delta^5y_{-2}$ | 6.5   |

## **6. Put Values in the Formula**

Our formula:

$$ \begin{aligned} y={}&y_0+u\Delta y_{-1}\\ &+\frac{u(u+1)}{2!}\Delta^2y_{-1}\\ &+\frac{(u+1)u(u-1)}{3!}\Delta^3y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)}{4!} \Delta^4y_{-2}\\ &+\frac{(u+2)(u+1)u(u-1)(u-2)}{5!} \Delta^5y_{-2} \end{aligned} $$

Substitute $u=-0.4$:

$$ \begin{aligned} y={}&409.3+(-0.4)(163.1)\\ &+\frac{(-0.4)(0.6)}{2}(-35.2)\\ &+\frac{(0.6)(-0.4)(-1.4)}{6}(10)\\ &+\frac{(1.6)(0.6)(-0.4)(-1.4)}{24}(-3.6)\\ &+\frac{(1.6)(0.6)(-0.4)(-1.4)(-2.4)}{120}(6.5) \end{aligned} $$

Now simplify:

$$ \begin{aligned} y={}&409.3-65.24\\ &+4.224+0.56\\ &-0.08064-0.069888 \end{aligned} $$

$$ \boxed{y=348.693472} $$

Final Answer

$$ \boxed{y\approx348.6935} $$

## **7. Difference Between Gauss Forward and Backward**

| Gauss Forward                | Gauss Backward                   |
| ---------------------------- | -------------------------------- |
| $0<u<0.5$               | $-0.5<u<0$                  |
| Uses value after origin      | Uses value before origin         |
| Starts with $\Delta y_0$ | Starts with $\Delta y_{-1}$ |
| Uses $\Delta^2y_{-1}$   | Uses $\Delta^2y_{-1}$       |




# **Topic 13: Stirling's Interpolation Formula**

## **1. Introduction**

Stirling's Interpolation Formula is a **central difference interpolation formula** used to find an unknown value of $y$ when the given $x$-values are equally spaced.

It is especially useful when the required value of $x$ is very close to the central value $x_0$.

The condition is:

$$ u=\frac{x-x_0}{h} $$

where $u$ should be close to zero.

## **2. Stirling's Interpolation Formula**

$$ \begin{aligned} y={}&y_0+ \frac{u}{2}(\Delta y_0+\Delta y_{-1})\\ &+\frac{u^2}{2!}\Delta^2y_{-1}\\ &+\frac{u(u^2-1)}{3!} \frac{\Delta^3y_{-1}+\Delta^3y_{-2}}{2}\\ &+\frac{u^2(u^2-1)}{4!}\Delta^4y_{-2}\\ &+\frac{u(u^2-1)(u^2-4)}{5!} \frac{\Delta^5y_{-2}+\Delta^5y_{-3}}{2} +\cdots \end{aligned} $$

**Important:** Stirling's formula takes the average of pairs of odd-order differences, such as first and third differences.

## **3. Solved Example**

Using the following data, find $y$ when $x=2.7$.

| $x$ | $y$ |
| ------- | ------- |
| 1.5     | 37.9    |
| 2.0     | 246.2   |
| 2.5     | 409.3   |
| 3.0     | 537.2   |
| 3.5     | 636.3   |
| 4.0     | 715.9   |

### **Step 1: Find common difference**

$$ h=2.0-1.5=0.5 $$

### **Step 2: Select the central origin**

$$ x_0=2.5 $$

$$ y_0=409.3 $$

### **Step 3: Calculate&#x20;**$u$

$$ u=\frac{x-x_0}{h} $$

$$ u=\frac{2.7-2.5}{0.5} $$

$$ \boxed{u=0.4} $$

## **4. Complete Finite Difference Table**

We'll use the same data to make the complete table.

| Index | $x$ | $y$   | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ | $\Delta^5y$ |
| ----- | ------- | --------- | -------------- | --------------- | --------------- | --------------- | --------------- |
| -2    | 1.5     | 37.9      | 208.3          | -45.2           | 10.0            | -3.6            | 6.5             |
| -1    | 2.0     | 246.2     | 163.1          | -35.2           | 6.4             | 2.9             |                 |
| **0** | **2.5** | **409.3** | **127.9**      | **-28.8**       | **9.3**         |                 |                 |
| 1     | 3.0     | 537.2     | 99.1           | -19.5           |                 |                 |                 |
| 2     | 3.5     | 636.3     | 79.6           |                 |                 |                 |                 |
| 3     | 4.0     | 715.9     |                |                 |                 |                 |                 |



Origin

&#x20;The central row is $x_0=2.5$.



## **5. Select the Required Differences**

For Stirling's formula, we select:

| Difference            | Value |
| --------------------- | ----- |
| $y_0$             | 409.3 |
| $\Delta y_0$      | 127.9 |
| $\Delta y_{-1}$  | 163.1 |
| $\Delta^2y_{-1}$ | -35.2 |
| $\Delta^3y_{-1}$ | 6.4   |
| $\Delta^3y_{-2}$ | 10.0  |
| $\Delta^4y_{-2}$ | -3.6  |

## **6. Put Values in the Formula**

Using Stirling's formula up to the fourth difference:

$$ \begin{aligned} y={}&409.3+ \frac{0.4}{2}(127.9+163.1)\\ &+\frac{(0.4)^2}{2}(-35.2)\\ &+\frac{0.4((0.4)^2-1)}{6} \left(\frac{6.4+10.0}{2}\right)\\ &+\frac{(0.4)^2((0.4)^2-1)}{24}(-3.6) \end{aligned} $$

Now simplify:

$$ =409.3+58.2-2.816-0.4592+0.02016 $$

$$ \boxed{y\approx464.245} $$

Note: This example is evaluated up to the fourth difference because the available six-point table does not provide both fifth differences required for the fifth-order Stirling term.

## **7. Difference Between Gauss and Stirling**

| Gauss Forward                | Gauss Backward                   | Stirling          |
| ---------------------------- | -------------------------------- | ----------------- |
| $u$ positive             | $u$ negative                 | $u$ near zero |
| Starts with $\Delta y_0$ | Starts with $\Delta y_{-1}$ | Average of both   |
| Central formula              | Central formula                  | Central formula   |





# **Topic 14: Interpolation with Unequal Intervals — Lagrange Formula**

Your notes: pages 42–50

## **1. What are unequal intervals?**

In our earlier interpolation methods, we usually had equally spaced $x$-values.

For example:

| x | 1 | 2 | 3  | 4  |
| - | - | - | -- | -- |
| y | 2 | 5 | 10 | 17 |

The interval is always 1.

But sometimes the given values are not equally spaced:

| x | 3   | 7   | 9   | 10  |
| - | --- | --- | --- | --- |
| y | 168 | 120 | 172 | 163 |

Here, the intervals are 4, 2, and 1.

**That is why we need interpolation with unequal intervals.**

## **2. Lagrange Interpolation Formula**

Suppose we have four data points:

$$ (x_0,y_0), (x_1,y_1), (x_2,y_2), (x_3,y_3) $$

The Lagrange formula is:

$$ \begin{aligned} f(x)={}& \frac{(x-x_1)(x-x_2)(x-x_3)} {(x_0-x_1)(x_0-x_2)(x_0-x_3)}y_0\\ &+\frac{(x-x_0)(x-x_2)(x-x_3)} {(x_1-x_0)(x_1-x_2)(x_1-x_3)}y_1\\ &+\frac{(x-x_0)(x-x_1)(x-x_3)} {(x_2-x_0)(x_2-x_1)(x_2-x_3)}y_2\\ &+\frac{(x-x_0)(x-x_1)(x-x_2)} {(x_3-x_0)(x_3-x_1)(x_3-x_2)}y_3 \end{aligned} $$

**Don't worry about memorising it immediately.** The important idea is that each term uses one known $y$-value, multiplied by a fraction made from the $x$-values.

## **3. Worked example from your notes**

Your notes give this exact question on page 42:

**Find&#x20;**$f(x)$**&#x20;as a polynomial in&#x20;**$x$**&#x20;for the given data, and find&#x20;**$f(8)$**.**

| $x$    | 3   | 7   | 9   | 10  |
| ---------- | --- | --- | --- | --- |
| $f(x)$ | 168 | 120 | 172 | 163 |

We identify:

$$ x_0=3,\quad x_1=7,\quad x_2=9,\quad x_3=10 $$

$$ y_0=168,\quad y_1=120,\quad y_2=172,\quad y_3=163 $$

We need to find $f(8)$.

### **Step 1: Put the values into Lagrange's formula**

$$ \begin{aligned} f(x)={}& \frac{(x-7)(x-9)(x-10)} {(3-7)(3-9)(3-10)}(168)\\ &+\frac{(x-3)(x-9)(x-10)} {(7-3)(7-9)(7-10)}(120)\\ &+\frac{(x-3)(x-7)(x-10)} {(9-3)(9-7)(9-10)}(172)\\ &+\frac{(x-3)(x-7)(x-9)} {(10-3)(10-7)(10-9)}(163) \end{aligned} $$

### **Step 2: Calculate each term at&#x20;**$x=8$

**Term 1:**

$$ \frac{(8-7)(8-9)(8-10)} {(3-7)(3-9)(3-10)}(168) $$

$$ =\frac{(1)(-1)(-2)}{(-4)(-6)(-7)}(168) $$

$$ =\frac{2}{-168}(168)= -2 $$

**Term 2:**

$$ \frac{(8-3)(8-9)(8-10)} {(7-3)(7-9)(7-10)}(120) $$

$$ =\frac{(5)(-1)(-2)}{(4)(-2)(-3)}(120) $$

$$ =\frac{10}{24}(120)=50 $$

**Term 3:**

$$ \frac{(8-3)(8-7)(8-10)} {(9-3)(9-7)(9-10)}(172) $$

$$ =\frac{(5)(1)(-2)}{(6)(2)(-1)}(172) $$

$$ =\frac{-10}{-12}(172)=143.3333 $$

**Term 4:**

$$ \frac{(8-3)(8-7)(8-9)} {(10-3)(10-7)(10-9)}(163) $$

$$ =\frac{(5)(1)(-1)}{(7)(3)(1)}(163) $$

$$ =-38.80952 $$

### **Step 3: Add all four terms**

$$ f(8)=-2+50+143.3333-38.80952 $$

Final answer

$$ \boxed{f(8)=152.52381} $$

**A small note about your handwritten solution:** the final arithmetic on page 43 appears inconsistent with the four Lagrange terms. Recalculating those terms gives $152.52381$, which is the value we should use.&#x20;

Numerical Analysis after mids.pdf



## **4. What should you remember?**

- Lagrange interpolation is used when the $x$-values are unequally spaced.
- You do not need to calculate a forward or backward difference table.
- Each data point contributes one term to the formula.
- For four data points, the interpolating polynomial is at most cubic.



# **Topic 15: Divided Differences**



This topic is important because it prepares us for the next topic: **Newton's Divided Difference Interpolation Formula**.

## **1. What are divided differences?**

In our previous topic, Lagrange interpolation worked with unequal intervals.

Divided differences are another way to work with unequally spaced data. They help us calculate the interpolation polynomial step by step.

The main idea is simple: we calculate differences between function values and divide them by the differences between their corresponding $x$-values.

## **2. First divided difference**

Suppose we have two points:

$$ (x_0,y_0),\quad (x_1,y_1) $$

The first divided difference is:

$$ \boxed{[x_0,x_1]= \frac{f(x_1)-f(x_0)}{x_1-x_0}} $$

In simple words:

$$ \text{First DD}= \frac{\text{Difference in }y}{\text{Difference in }x} $$

For three points, we calculate two first divided differences:

$$ [x_0,x_1]=\frac{f(x_1)-f(x_0)}{x_1-x_0} $$

$$ [x_1,x_2]=\frac{f(x_2)-f(x_1)}{x_2-x_1} $$

## **3. Second divided difference**

Once we have the first divided differences, we can calculate the second divided difference:

$$ \boxed{ [x_0,x_1,x_2] = \frac{[x_1,x_2]-[x_0,x_1]} {x_2-x_0} } $$

Notice something important: we divide by the difference between the **last and first&#x20;**$x$**-values**, not the adjacent values.

## **4. Third divided difference**

Similarly:

$$ \boxed{ [x_0,x_1,x_2,x_3] = \frac{[x_1,x_2,x_3]-[x_0,x_1,x_2]} {x_3-x_0} } $$

We continue this process for higher divided differences.

## **5. Worked example from your notes**

Your notes give this example on page 53:

**Prove that the second divided difference of**

$$ f(x)=x^3 $$

**with arguments&#x20;**$x,y,z$**&#x20;is equal to**

$$ \boxed{x+y+z} $$

Let's solve it step by step.

### **Step 1: Calculate the function values**

Since:

$$ f(x)=x^3 $$

We have:

$$ f(x)=x^3,\quad f(y)=y^3,\quad f(z)=z^3 $$

### **Step 2: Calculate the first divided differences**

Between $x$ and $y$:

$$ [x,y]=\frac{y^3-x^3}{y-x} $$

Using the identity:

$$ a^3-b^3=(a-b)(a^2+ab+b^2) $$

We get:

$$ \boxed{[x,y]=x^2+xy+y^2} $$

Similarly, between $y$ and $z$:

$$ [z,y]=[y,z]=y^2+yz+z^2 $$

### **Step 3: Calculate the second divided difference**

Using the formula:

$$ [x,y,z]=\frac{[y,z]-[x,y]}{z-x} $$

Substitute the values:

$$ =\frac{y^2+yz+z^2-(x^2+xy+y^2)}{z-x} $$

Cancel $y^2$:

$$ =\frac{yz+z^2-x^2-xy}{z-x} $$

Rearrange:

$$ =\frac{z(y+z)-x(x+y)}{z-x} $$

Factor:

$$ =\frac{(z-x)(x+y+z)}{z-x} $$

Cancel $z-x$:

$$ \boxed{[x,y,z]=x+y+z} $$

Hence proved!

That's exactly the result your notes want us to prove.

## **6. Important properties to remember**

**Property 1: Symmetry**

Divided differences are symmetric in their arguments.

For example:

$$ [x,y]=[y,x] $$

**Property 2: Order**

- First divided difference uses 2 arguments.
- Second divided difference uses 3 arguments.
- Third divided difference uses 4 arguments.

**Property 3: Higher differences**

Each new order is calculated using the previous order.




# **Topic 16: Newton’s Divided Difference Interpolation Formula**

This formula combines the divided differences we just learned to construct an interpolation polynomial.

**When do we use it?**

When the given $x$-values are unequally spaced and we want to estimate a missing function value.

## **1. The formula**

For data points $x_0,x_1,x_2,\ldots,x_n$, Newton's divided difference formula is:

$$ \begin{aligned} f(x)={}&f(x_0)\\ &+(x-x_0)[x_0,x_1]\\ &+(x-x_0)(x-x_1)[x_0,x_1,x_2]\\ &+(x-x_0)(x-x_1)(x-x_2) [x_0,x_1,x_2,x_3]\\ &+\cdots \end{aligned} $$

The important pattern is:

- First term: no $(x-x_i)$ factors.
- Second term: one factor.
- Third term: two factors.
- Fourth term: three factors.

Each new term uses the next order of divided difference.

## **2. Worked example from your PDF**

Your notes give this exact question:

**Construct the divided difference table for the following data and find&#x20;**$f(2)$**.**

| $x$ | $f(x)$ |
| ------- | ---------- |
| 4       | 50         |
| 5       | 102        |
| 7       | 296        |
| 10      | 800        |
| 11      | 1010       |
| 12      | 1224       |

We need to find $f(2)$.

Notice that the intervals are unequal:

$$ 5-4=1,\quad 7-5=2,\quad 10-7=3,\quad 11-10=1,\quad 12-11=1 $$

So Newton's divided difference formula is suitable.

## **3. Construct the complete divided difference table**

### **Step 1: First divided differences**

Formula:

$$ [x_i,x_{i+1}] =\frac{f(x_{i+1})-f(x_i)} {x_{i+1}-x_i} $$

First calculation:

$$ [4,5]=\frac{102-50}{5-4}=52 $$

Second:

$$ [5,7]=\frac{296-102}{7-5}=97 $$

Continue in the same way.

### **Step 2: Second divided differences**

Formula:

$$ [x_i,x_{i+1},x_{i+2}] = \frac{[x_{i+1},x_{i+2}]-[x_i,x_{i+1}]} {x_{i+2}-x_i} $$

For example:

$$ [4,5,7]=\frac{97-52}{7-4}=15 $$

### **Complete table**

| $x$ | $f(x)$ | 1st DD | 2nd DD | 3rd DD   | 4th DD   | 5th DD    |
| ------- | ---------- | ------ | ------ | -------- | -------- | --------- |
| 4       | 50         | 52     | 15     | -0.13333 | -0.06905 | -0.010714 |
| 5       | 102        | 97     | 14.2   | -0.61667 | -0.15476 |           |
| 7       | 296        | 168    | 10.5   | -1.7     |          |           |
| 10      | 800        | 210    | 2      |          |          |           |
| 11      | 1010       | 214    |        |          |          |           |
| 12      | 1224       |        |        |          |          |           |

DD means divided difference. Values are rounded for display; calculations below use the corresponding exact fractions.

## **4. Put the values into Newton's formula**

We take the first value from each divided difference column:

$$ \begin{aligned} f(x_0)&=50\\ [x_0,x_1]&=52\\ [x_0,x_1,x_2]&=15\\ [x_0,x_1,x_2,x_3]&=-0.133333\\ [x_0,x_1,x_2,x_3,x_4]&=-0.069048\\ [x_0,x_1,x_2,x_3,x_4,x_5]&=-0.010714 \end{aligned} $$

Our Newton formula becomes:

$$ \begin{aligned} f(x)={}&50+(x-4)(52)\\ &+(x-4)(x-5)(15)\\ &+(x-4)(x-5)(x-7)(-0.133333)\\ &+(x-4)(x-5)(x-7)(x-10)(-0.069048)\\ &+(x-4)(x-5)(x-7)(x-10)(x-11)(-0.010714) \end{aligned} $$

## **5. Find&#x20;**$f(2)$

Substitute $x=2$:

$$ \begin{aligned} f(2)={}&50+(2-4)(52)\\ &+(2-4)(2-5)(15)\\ &+(2-4)(2-5)(2-7)(-0.133333)\\ &+(2-4)(2-5)(2-7)(2-10)(-0.069048)\\ &+(2-4)(2-5)(2-7)(2-10)(2-11)(-0.010714) \end{aligned} $$

Calculate each term:

| Term   | Value     |
| ------ | --------- |
| First  | 50        |
| Second | -104      |
| Third  | +90       |
| Fourth | +4        |
| Fifth  | -16.57143 |
| Sixth  | +23.14286 |

Add them:

$$ f(2)=50-104+90+4-16.57143+23.14286 $$

Corrected result

$$ \boxed{f(2)=46.57143} $$

**Important correction:** The handwritten final answer on page 54 appears to say approximately 47.199. Recalculating the divided differences and substitution gives 46.57143, so there seems to be an arithmetic error in the notes.&#x20;

Numerical Analysis after mids.pdf



## **6. What is the difference between the three methods?**

| Method                            | Main use                                                         |
| --------------------------------- | ---------------------------------------------------------------- |
| Lagrange formula                  | Unequal intervals                                                |
| Divided differences               | Calculates successive divided differences                        |
| Newton divided difference formula | Uses those differences to construct the interpolation polynomial |

Remember: **Divided differences are the calculations; Newton's formula uses those calculations to estimate the missing value.**



Let's move to the next topic! 😊

# **Topic 17: Numerical Differentiation using Newton Forward Interpolation**

Your notes: Chapter 6, pages 59–60

So far, we've used interpolation to estimate missing values such as $f(2)$ or $f(8)$.

Now we'll use interpolation to estimate **derivatives** from a table of values.

For example:

- First derivative: $\frac{dy}{dx}$, which represents the rate of change or slope.
- Second derivative: $\frac{d^2y}{dx^2}$, which represents how the rate of change itself changes.

## **1. When do we use Newton Forward Differentiation?**

We use it when:

- The $x$-values are equally spaced.
- We want to calculate a derivative from tabulated values.
- The point of differentiation is near the beginning of the table.

The Newton Forward interpolation formula is:

$$ \begin{aligned} y={}&y_0+u\Delta y_0\\ &+\frac{u(u-1)}{2!}\Delta^2y_0\\ &+\frac{u(u-1)(u-2)}{3!}\Delta^3y_0\\ &+\frac{u(u-1)(u-2)(u-3)}{4!}\Delta^4y_0+\cdots \end{aligned} $$

Where:

$$ u=\frac{x-x_0}{h} $$

Here:

- $x_0$ = first $x$-value chosen as the origin.
- $h$ = equal interval between successive $x$-values.
- $\Delta y_0,\Delta^2y_0,\ldots$ = forward differences.

## **2. First derivative formula**

Differentiate the Newton Forward formula with respect to $u$, then use the chain rule:

$$ \frac{dy}{dx}=\frac{1}{h}\frac{dy}{du} $$

This gives:

$$ \boxed{ \begin{aligned} \frac{dy}{dx}=\frac{1}{h}\bigg[ &\Delta y_0 +\frac{2u-1}{2}\Delta^2y_0\\ &+\frac{3u^2-6u+2}{6}\Delta^3y_0\\ &+\frac{4u^3-18u^2+22u-6}{24}\Delta^4y_0 +\cdots \bigg] \end{aligned} } $$

**Special case: At&#x20;**$x=x_0$

Since $u=0$, the formula becomes:

$$ \boxed{ \left.\frac{dy}{dx}\right|_{x=x_0} =\frac{1}{h}\left[ \Delta y_0-\frac12\Delta^2y_0 +\frac13\Delta^3y_0 -\frac14\Delta^4y_0+\cdots \right] } $$

This special formula is useful when we need the derivative at the first point of the table.

## **3. Worked example from your notes**

Your notes give this exact question on page 60:

**Find&#x20;**$y'(x)$**&#x20;at&#x20;**$x=0.5$**, given:**

| $x$ | 0 | 1 | 2  | 3  | 4  |
| ------- | - | - | -- | -- | -- |
| $y$ | 1 | 1 | 15 | 40 | 85 |

We need to find:

$$ y'(0.5)=? $$

### **Step 1: Identify&#x20;**$h$**,&#x20;**$x_0$**, and&#x20;**$u$

The intervals are equal:

$$ h=1 $$

Take the first value as our origin:

$$ x_0=0 $$

Given $x=0.5$:

$$ u=\frac{x-x_0}{h} =\frac{0.5-0}{1} $$

$$ \boxed{u=0.5} $$

### **Step 2: Construct the forward difference table**

Remember:

$$ \Delta y=y_{\text{next}}-y_{\text{previous}} $$

First differences:

$$ \begin{aligned} \Delta y_0&=1-1=0\\ \Delta y_1&=15-1=14\\ \Delta y_2&=40-15=25\\ \Delta y_3&=85-40=45 \end{aligned} $$

Second differences:

$$ 14-0=14,\quad 25-14=11,\quad45-25=20 $$

Third differences:

$$ 11-14=-3,\quad20-11=9 $$

Fourth difference:

$$ 9-(-3)=12 $$

**Complete forward difference table**

| $x$ | $y$ | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ |
| ------- | ------- | -------------- | --------------- | --------------- | --------------- |
| 0       | 1       | 0              | 14              | -3              | 12              |
| 1       | 1       | 14             | 11              | 9               |                 |
| 2       | 15      | 25             | 20              |                 |                 |
| 3       | 40      | 45             |                 |                 |                 |
| 4       | 85      |                |                 |                 |                 |

Therefore, we have:

$$ \begin{aligned} \Delta y_0&=0\\ \Delta^2y_0&=14\\ \Delta^3y_0&=-3\\ \Delta^4y_0&=12 \end{aligned} $$

### **Step 3: Apply the first derivative formula**

Recall:

$$ \begin{aligned} y'(x)=\frac1h\bigg[ &\Delta y_0+\frac{2u-1}{2}\Delta^2y_0\\ &+\frac{3u^2-6u+2}{6}\Delta^3y_0\\ &+\frac{4u^3-18u^2+22u-6}{24}\Delta^4y_0 \bigg] \end{aligned} $$

Substitute:

$$ h=1,\quad u=0.5 $$

$$ \begin{aligned} y'(0.5)=\frac11\bigg[ &0+\frac{2(0.5)-1}{2}(14)\\ &+\frac{3(0.5)^2-6(0.5)+2}{6}(-3)\\ &+\frac{4(0.5)^3-18(0.5)^2+22(0.5)-6}{24}(12) \bigg] \end{aligned} $$

### **Step 4: Calculate each term**

**First term:**

$$ 0 $$

**Second term:**

$$ \frac{1-1}{2}(14)=0 $$

**Third term:**

$$ \frac{0.75-3+2}{6}(-3) $$

$$ =\frac{-0.25}{6}(-3)=0.125 $$

**Fourth term:**

$$ \frac{0.5-4.5+11-6}{24}(12) $$

$$ =\frac{1}{24}(12)=0.5 $$

### **Step 5: Add all terms**

$$ y'(0.5)=0+0+0.125+0.5 $$

Final answer

$$ \boxed{y'(0.5)=0.625} $$

This matches the answer in your notes!&#x20;

Numerical Analysis after mids.pdf



## **4. Second derivative formula**

Your notes also derive the second derivative by differentiating again:

$$ \boxed{ \frac{d^2y}{dx^2} = \frac{1}{h^2}\left[ \Delta^2y_0 +(u-1)\Delta^3y_0 +\frac{6u^2-18u+11}{12}\Delta^4y_0 +\cdots \right] } $$

At $x=x_0$, we have $u=0$:

$$ \boxed{ \left.\frac{d^2y}{dx^2}\right|_{x=x_0} = \frac{1}{h^2}\left[ \Delta^2y_0-\Delta^3y_0 +\frac{11}{12}\Delta^4y_0+\cdots \right] } $$

So remember:

- First derivative: differentiate the interpolation formula once.
- Second derivative: differentiate it twice.
- The factor $1/h$ or $1/h^2$ comes from the chain rule.

## **5. Quick revision**

| What you need     | Formula or value                       |
| ----------------- | -------------------------------------- |
| Interval          | $h=x_1-x_0$                        |
| Parameter         | $u=(x-x_0)/h$                      |
| First derivative  | $\frac{1}{h}\frac{dy}{du}$         |
| Second derivative | $\frac{1}{h^2}\frac{d^2y}{du^2}$   |
| Best suited for   | Points near the beginning of the table |




# **Topic 5: Numerical Differentiation using Newton Backward Interpolation**


## **1. When do we use Newton Backward Differentiation?**

We use it when:

- The $x$-values are equally spaced.
- We need to calculate a derivative from tabulated data.
- The point where we need the derivative is near the **end of the table**.

Remember:

| Newton Forward                        | Newton Backward                        |
| ------------------------------------- | -------------------------------------- |
| Uses forward differences $\Delta$ | Uses backward differences $\nabla$ |
| Best near beginning                   | Best near end                          |
| Origin $x_0$                      | Origin $x_n$                       |

## **2. Newton Backward interpolation formula**

The formula is:

$$ \begin{aligned} y={}&y_n+v\nabla y_n\\ &+\frac{v(v+1)}{2!}\nabla^2y_n\\ &+\frac{v(v+1)(v+2)}{3!}\nabla^3y_n\\ &+\frac{v(v+1)(v+2)(v+3)}{4!}\nabla^4y_n+\cdots \end{aligned} $$

Where:

$$ \boxed{v=\frac{x-x_n}{h}} $$

Here:

- $x_n$ = last $x$-value.
- $h$ = equal interval.
- $\nabla y_n$ = last backward difference.
- $\nabla^2 y_n$ = last second backward difference, and so on.

## **3. First derivative formula**

Differentiate the interpolation formula and apply the chain rule:

$$ \frac{dy}{dx}=\frac1h\frac{dy}{dv} $$

We get:

$$ \boxed{ \begin{aligned} \frac{dy}{dx}=\frac1h\bigg[ &\nabla y_n+\frac{2v+1}{2}\nabla^2y_n\\ &+\frac{3v^2+6v+2}{6}\nabla^3y_n\\ &+\frac{4v^3+18v^2+22v+6}{24}\nabla^4y_n +\cdots \bigg] \end{aligned} } $$

At the last point $x=x_n$, $v=0$, so:

$$ \boxed{ \left.\frac{dy}{dx}\right|_{x=x_n} =\frac1h\left[ \nabla y_n+\frac12\nabla^2y_n +\frac13\nabla^3y_n +\frac14\nabla^4y_n+\cdots \right] } $$

Notice that all these terms have positive signs.

## **4. Second derivative formula**

Differentiate again:

$$ \boxed{ \frac{d^2y}{dx^2} = \frac1{h^2}\left[ \nabla^2y_n+(v+1)\nabla^3y_n +\frac{6v^2+18v+11}{12}\nabla^4y_n+\cdots \right] } $$

At $x=x_n$, we have $v=0$:

$$ \boxed{ \left.\frac{d^2y}{dx^2}\right|_{x=x_n} = \frac1{h^2}\left[ \nabla^2y_n+\nabla^3y_n +\frac{11}{12}\nabla^4y_n+\cdots \right] } $$

This is particularly useful when the question asks for the second derivative at the last tabulated point.

## **5. Worked example from your notes**

Your notes give this example on page 61:

**A jet fighter is positioned on an aircraft carrier runway. Its distance is recorded at different times. Estimate the second derivative at&#x20;**$t=1.6$**.**

The given data:

| Time $t$ (seconds) | Distance $y$ |
| ---------------------- | ---------------- |
| 1.0                    | 7.989            |
| 1.1                    | 8.403            |
| 1.2                    | 8.781            |
| 1.3                    | 9.129            |
| 1.4                    | 9.451            |
| 1.5                    | 9.750            |
| 1.6                    | 10.031           |

We need:

$$ \boxed{\left.\frac{d^2y}{dt^2}\right|_{t=1.6}} $$

### **Step 1: Identify the interval**

The time interval is:

$$ h=1.1-1.0=0.1 $$

The last time value is:

$$ t_n=1.6 $$

Since we need the derivative at the last value, we use Newton Backward.

### **Step 2: Construct the difference table**

First differences:

$$ \begin{aligned} \Delta y_0&=8.403-7.989=0.414\\ \Delta y_1&=8.781-8.403=0.378\\ \Delta y_2&=9.129-8.781=0.348 \end{aligned} $$

Continue the same process for the remaining entries.

Second differences are obtained by subtracting consecutive first differences, and so on.

**Complete difference table**

| $t$ | $y$ | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ | $\Delta^5y$ | $\Delta^6y$ |
| ------- | ------- | -------------- | --------------- | --------------- | --------------- | --------------- | --------------- |
| 1.0     | 7.989   | .414           | -.036           | .006            | -.002           | .001            | .002            |
| 1.1     | 8.403   | .378           | -.030           | .004            | -.001           | .003            |                 |
| 1.2     | 8.781   | .348           | -.026           | .003            | .002            |                 |                 |
| 1.3     | 9.129   | .322           | -.023           | .005            |                 |                 |                 |
| 1.4     | 9.451   | .299           | -.018           |                 |                 |                 |                 |
| 1.5     | 9.750   | .281           |                 |                 |                 |                 |                 |
| 1.6     | 10.031  |                |                 |                 |                 |                 |                 |

The differences shown are calculated from the rounded data in your notes.

### **Step 3: Select the backward differences**

At the last row $t=1.6$, the backward differences are:

$$ \begin{aligned} \nabla y_n&=0.281\\ \nabla^2y_n&=-0.018\\ \nabla^3y_n&=0.005\\ \nabla^4y_n&=0.002 \end{aligned} $$

**Important:** Backward differences are read from the bottom of the table. The last entries in each difference column are the ones we need.

### **Step 4: Apply the second derivative formula**

At the last point $t=1.6$, we have $v=0$.

Therefore:

$$ \frac{d^2y}{dt^2} = \frac1{h^2}\left[ \nabla^2y_n+\nabla^3y_n +\frac{11}{12}\nabla^4y_n \right] $$

Substitute:

$$ h=0.1 $$

$$ \nabla^2y_n=-0.018,\quad \nabla^3y_n=0.005,\quad \nabla^4y_n=0.002 $$

So:

$$ =\frac1{(0.1)^2} \left[-0.018+0.005+\frac{11}{12}(0.002)\right] $$

Calculate:

$$ =100[-0.018+0.005+0.0018333] $$

$$ =100[-0.0111667] $$

Final answer

$$ \boxed{\frac{d^2y}{dt^2}\bigg|_{t=1.6} \approx -1.1167} $$

This is the approximation using differences through the fourth order, as in the derivation in your notes.&#x20;

Numerical Analysis after mids.pdf



## **6. Important points to remember**

| Item              | Remember                                  |
| ----------------- | ----------------------------------------- |
| Interval          | $h=x_n-x_{n-1}$                      |
| Parameter         | $v=(x-x_n)/h$                         |
| First derivative  | Uses $\nabla y_n,\nabla^2y_n,\ldots$  |
| Second derivative | Uses $\nabla^2y_n,\nabla^3y_n,\ldots$ |
| Best suited for   | Points near the end of the table          |

**The biggest difference from Newton Forward:** Forward uses the first entries of the difference columns; backward uses the last entries.


# **Topic 6: Maxima and Minima of Tabulated Functions**

## **1. What are maxima and minima?**

Suppose we have a function $y=f(x)$.

- **Maximum:** The point where the function reaches a highest value.
- **Minimum:** The point where the function reaches a lowest value.


In ordinary differentiation, we know:

$$ \boxed{\frac{dy}{dx}=0} $$

This is the condition for a stationary point.

To identify its type:

| Condition                                        | Result                 |
| ------------------------------------------------ | ---------------------- |
| $\frac{dy}{dx}=0$, $\frac{d^2y}{dx^2}<0$ | Maximum                |
| $\frac{dy}{dx}=0$, $\frac{d^2y}{dx^2}>0$ | Minimum                |
| $\frac{dy}{dx}=0$, $\frac{d^2y}{dx^2}=0$ | Further testing needed |

## **2. How do we find maxima and minima from tabulated data?**

We follow these steps:

1. Construct a forward or backward difference table.
2. Use an appropriate interpolation formula to obtain a polynomial.
3. Differentiate the polynomial to find $dy/dx$.
4. Set $dy/dx=0$ and solve for $x$.
5. Use the second derivative to determine whether the point is a maximum or minimum.
6. Substitute the value of $x$ into the polynomial to find the corresponding maximum or minimum value of $y$.

## **3. A worked example**

The last page of the uploaded notes ends with the Newton backward differentiation example; it does not contain a separate worked example for maxima and minima. So let's use a simple tabulated example to understand the method.

**Question:** Find the maximum value of the following function using tabulated data.

| $x$ | 0 | 1 | 2 | 3  | 4  |
| ------- | - | - | - | -- | -- |
| $y$ | 1 | 4 | 7 | 10 | 13 |

### **Step 1: Construct the difference table**

First differences:

$$ \Delta y=3,3,3,3 $$

Higher differences are zero.

| $x$ | $y$ | $\Delta y$ | $\Delta^2y$ |
| ------- | ------- | -------------- | --------------- |
| 0       | 1       | 3              | 0               |
| 1       | 4       | 3              | 0               |
| 2       | 7       | 3              | 0               |
| 3       | 10      | 3              |                 |
| 4       | 13      |                |                 |

### **Step 2: Construct the interpolation polynomial**

Using Newton forward interpolation:

$$ y=y_0+u\Delta y_0 $$

Here:

$$ y_0=1,\quad \Delta y_0=3,\quad h=1 $$

$$ u=\frac{x-0}{1}=x $$

Therefore:

$$ \boxed{y=1+3x} $$

### **Step 3: Differentiate**

$$ \frac{dy}{dx}=3 $$

For a stationary point:

$$ 3=0 $$

This has no solution.

**Conclusion:** This particular function has neither an interior maximum nor an interior minimum. It is continuously increasing.

This example shows why we must actually check the derivative rather than assume every table has a maximum or minimum.

## **4. A proper example with a maximum**

Consider this table:

| $x$ | 0 | 1 | 2 | 3 | 4 |
| ------- | - | - | - | - | - |
| $y$ | 1 | 4 | 5 | 4 | 1 |

### **Step 1: Difference table**

| $x$ | $y$ | $\Delta y$ | $\Delta^2y$ | $\Delta^3y$ | $\Delta^4y$ |
| ------- | ------- | -------------- | --------------- | --------------- | --------------- |
| 0       | 1       | 3              | -2              | 0               | 0               |
| 1       | 4       | 1              | -2              | 0               |                 |
| 2       | 5       | -1             | -2              |                 |                 |
| 3       | 4       | -3             |                 |                 |                 |
| 4       | 1       |                |                 |                 |                 |

### **Step 2: Newton forward polynomial**

$$ y=y_0+u\Delta y_0+ \frac{u(u-1)}{2}\Delta^2y_0 $$

Here $h=1$, $x_0=0$, and $u=x$.

Substitute:

$$ y=1+3x+\frac{x(x-1)}{2}(-2) $$

Simplify:

$$ y=1+3x-x(x-1) $$

$$ \boxed{y=1+4x-x^2} $$

### **Step 3: Differentiate**

$$ \frac{dy}{dx}=4-2x $$

For the stationary point:

$$ 4-2x=0 $$

$$ 2x=4 $$

$$ \boxed{x=2} $$

### **Step 4: Find the second derivative**

$$ \frac{d^2y}{dx^2}=-2 $$

Since:

$$ -2<0 $$

The stationary point is a **maximum**.

### **Step 5: Find the maximum value**

Substitute $x=2$:

$$ y=1+4(2)-(2)^2 $$

$$ =1+8-4 $$

Final answer

$$ \boxed{x=2,\qquad y_{\max}=5} $$

So the maximum value is 5, occurring at $x=2$.

## **5. Important formulas to remember**

| Purpose               | Formula                                         |
| --------------------- | ----------------------------------------------- |
| Stationary point      | $\frac{dy}{dx}=0$                           |
| Maximum test          | $\frac{d^2y}{dx^2}<0$                       |
| Minimum test          | $\frac{d^2y}{dx^2}>0$                       |
| Maximum/minimum value | Substitute stationary $x$ into $y=f(x)$ |
