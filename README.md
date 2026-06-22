# Boolean Algebra Activity

## Flowchart

Start
↓
Read the Boolean expression
↓
Group similar terms
↓
Apply Boolean algebra laws
↓
Simplify the expression
↓
Check the final answer
↓
End

## Challenges

One challenge I had was knowing which Boolean algebra rule to use at each step. I also had to be careful with complements such as C and C' because one small mistake could change the final answer.

---

# Question 1

Given:

F = A'B'C' + A'B'C + A'BC + AB'C + ABC'

First, group the first two terms:

F = A'B'(C' + C) + A'BC + AB'C + ABC'

Since:

C' + C = 1

Then:

F = A'B' + A'BC + AB'C + ABC'

Now simplify:

A'B' + A'BC
= A'(B' + BC)

Using the Boolean rule:

B' + BC = B' + C

So:

F = A'(B' + C) + AB'C + ABC'

Distribute:

F = A'B' + A'C + AB'C + ABC'

Now simplify A'C + AB'C:

A'C + AB'C
= C(A' + AB')

Using:

A' + AB' = A' + B'

So:

F = A'B' + A'C + B'C + ABC'

Final Answer:

F = A'B' + A'C + B'C + ABC'

---

# Question 2: Motion-Sensing Light System

Inputs:

m = motion sensed
t = test mode

Output:

i = illuminate lamp

The lamp turns on if:

Motion is sensed and test mode is off: mt'
Test mode is on and no motion is sensed: m't
Test mode is on and motion is sensed: mt

Original expression:

i = mt' + m't + mt

Group the motion terms:

i = mt' + mt + m't

Factor out m:

i = m(t' + t) + m't

Since:

t' + t = 1

Then:

i = m(1) + m't

i = m + m't

Using the rule:

x + x'y = x + y

So:

i = m + t

Final Answer:

i = m + t

This means the lamp turns on if motion is sensed or if test mode is on.
