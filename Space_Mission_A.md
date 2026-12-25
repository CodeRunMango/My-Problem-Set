# Space Mission - A

### Project: First Launch

The **Astra Space Agency** (ASA) has discovered an unknown planet in the outer Solar System that may have the potential to support life.

ASA has launched a long-term exploration initiative called **Project Horizon**. However, before sending a spacecraft to the planet, the agency must design a rocket capable of achieving a sufficient change in velocity.

The engineering team is currently designing a rocket to launch the first unmanned probe.

At this stage, the rocket can use only one engine and one type of fuel tank. Multiple identical fuel tanks may be attached, and each tank can be filled with any amount of fuel up to its maximum capacity.

Carrying more fuel allows the rocket to achieve a greater change in velocity, but it also increases the launch mass. In addition, each fuel tank has its own empty mass and a limited storage capacity.

Your task is to design a rocket that satisfies all given conditions while minimizing its launch mass.

## Problem

Design a rocket using exactly one engine and identical fuel tanks.

The initial mass of the rocket is the sum of the masses of the engine, fuel tanks, payload, and fuel.

The final mass, after all fuel has been consumed, is the sum of the masses of the engine, fuel tanks, and payload.

Gravity and atmospheric drag are ignored. The engine's thrust and fuel consumption rate are assumed to remain constant.

The rocket follows the ideal rocket equation.

The rocket must carry exactly enough fuel to achieve the required change in velocity.

Find a rocket design that satisfies all of the following conditions:

- It must achieve the target change in velocity.
- The total fuel volume must not exceed the combined capacity of all fuel tanks.
- The initial mass must not exceed the maximum permitted launch mass.
- Among all valid designs, the initial mass must be minimized.
- If multiple designs have the same initial mass, choose the one with fewer fuel tanks.

The number of fuel tanks must be at least one.

## Input

The first line contains three integers $F$, $q$, and $\rho$, representing the engine thrust, fuel consumption rate, and fuel density, respectively.

The second line contains two integers $P$ and $E$, representing the payload mass and engine mass.

The third line contains two integers $T$ and $C$, representing the empty mass and maximum fuel capacity of a single fuel tank.

The fourth line contains two integers $M$ and $\Delta v$, representing the maximum permitted launch mass and target change in velocity.

All input values are positive integers.

## Output

Print three values on the first line, in the following order:

1. The optimal fuel volume (L).
2. The number of fuel tanks.
3. The initial mass of the rocket (kg).

Print the fuel volume and initial mass with exactly 10 digits after the decimal point.

If no valid design exists, print `-1`.

## Constraints

- $1 \leq F \leq 10^7$
- $1 \leq q \leq 10^4$
- $1 \leq \rho \leq 10^3$
- $1 \leq P \leq 10^6$
- $1 \leq E \leq 10^5$
- $1 \leq T \leq 10^5$
- $1 \leq C \leq 10^5$
- $1 \leq M \leq 10^9$
- $1 \leq \Delta v \leq 10^5$
- $0 < \frac{q\Delta v}{F} \leq 20$

The absolute or relative error of the fuel volume and initial mass must be at most $10^{-6}$.

The number of fuel tanks must be exact.

To prevent floating-point errors from affecting feasibility decisions, the input data satisfies the following conditions:

- If the calculated lower bound for the number of tanks is greater than 1, its distance from the nearest integer is at least $10^{-4}$.
- The absolute difference between the initial mass calculated using the minimum number of tanks and the maximum permitted mass $M$ is at least $10^{-4}$.

## Sample

### Example 1

Input
```text
1000 1 1
100 20
2 10
150 100
```

Output
```text
13.0411938414 2 137.0411938414
```

### Example 2

Input
```text
2000 2 2
50 10
5 20
100 100
```

Output
```text
3.4180548375 1 71.8361096749
```

## Hints

### Hint 1. Start with the Final Mass

The rocket's final mass does not include fuel, but it still includes the payload, engine, and every empty fuel tank.

If there are $n$ tanks, express the final mass using $P$, $E$, $T$, and $n$.

### Hint 2. Determine the Required Fuel

Use the ideal rocket equation:

$$
\Delta v = \frac{F}{q}\ln\left(\frac{m_0}{m_f}\right)
$$

Rearrange it to express the required fuel mass in terms of the final mass.

A useful intermediate value is:

$$
a = e^{\frac{q\Delta v}{F}}-1
$$

This allows you to calculate the required fuel mass without repeatedly solving the original equation.

### Hint 3. Convert Fuel Mass into Tank Capacity

Fuel density converts the required fuel mass into fuel volume.

Compare the required fuel volume with the total capacity of all $n$ tanks.

Remember that increasing the number of tanks also increases the final mass, because every additional tank has an empty mass.

### Hint 4. Find the Minimum Number of Tanks

Rearrange the fuel capacity condition so that the number of tanks is isolated.

You should obtain an inequality of the form:

$$
n(\rho C-aT) \geq a(P+E)
$$

Consider the sign of $\rho C-aT$ before calculating the minimum number of tanks.

If the denominator is positive, use the ceiling function to obtain the smallest integer that satisfies the inequality. The number of tanks must also be at least one.

### Hint 5. Check the Launch Mass

After finding the minimum feasible number of tanks, calculate:

- The required fuel volume.
- The initial rocket mass.

The initial mass increases with the number of tanks because each tank adds positive empty mass and requires additional fuel.

Therefore, the smallest feasible number of tanks gives the minimum initial mass.

Finally, compare the calculated initial mass with $M$. If it exceeds the limit, output `-1`.
