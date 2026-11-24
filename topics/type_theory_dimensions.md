---
title: dimensional analysis
area: logic
rigor: village
---

The village of dimensional analysis is one of those places people often pass through, but rarely stay. They've got a town square with a great restaurant and an inn, and that's all most people see of it before they're on their way. But the people who live here know where to find beauty despite the seemed simplicity. Take a minute while you're here to slow down, and enjoy beautiful coastline and cities of type theory off in the distance.

The people here do math with units that represent types such as "inches" or "bananas". Doing math on the types themselves results in equations that can be used to solve a specific problem. For example, if you're packing for a 3-day camping trip, and want to figure out how many smores to pack, you have

$$
\begin{gather}
\frac{day}{1} \times ??? = \frac{smores}{1} \\
\end{gather}
$$

In this case, you need a unit of $\frac{smores}{day}$. A reasonable $^1$ way to find that could be $\frac{kcal}{day} \times \frac{smores}{kcal}$, though that last unit is more often inverted, giving us $\frac{kcal}{day} \div \frac{kcal}{smores}$, which gives us a final form of

$$
\begin{gather}
\frac{day}{1} \times \frac{kcal}{day} \div \frac{kcal}{smore} = \frac{smore}{1}
\end{gather}
$$

Once you have such an equation, using the units as type constructors and annotations becomes a way to ensure that you don't accidentally [turn a passenger jet into a passenger glider](2) :

$$
\begin{gather}

\frac{day(3)}{1} \times \frac{kcal(2000)}{day(1)} \div \frac{kcal(200)}{smore(1)} = \frac{smore(30)}{1}

\end{gather}
$$

The local economy is primarily based on international tourism as people come to witness dimensional analysis just enough to gain basic fluency and integrate the basics of the culture. However, the few that linger here for an extended period of time can tell you that like any culture, the field is siginifcantly more complex than the average tourist will lead you to believe.

[2]: https://en.wikipedia.org/wiki/Gimli_Glider

## Units as Types

Initially, dimensional analysis is often tought as fractions, where multiplication "combines" units on the same side of a fraction and "cancells" units on opposite sides. Division is inverse multiplication, so the opposite applies:

$$
\frac{A}{B} \times \frac{B}{1} = \frac{A}{1}\\
\ \\
\frac{A}{B} \div   \frac{1}{B} = \frac{A}{1}
$$

This also explains where $1$ comes from (multiplying and dividing by $1$ preserves identities).

However, viewing units as type annotations or additional constraints on an underlying type is often practically necessary when the underlying type is less complete than division (eg: if you have half of an inch, can you construct that quantity? What about with a phone?) or when more complicated units such as $\sqrt{in}$ come into play.

---

<details markdown="1">
<summary><em>In <a href="/mapth/appendix/mathlib.html">Mathblib</a>...</em></summary>

Mathlib doesn't have a formal definition of dimensional analysis, however it is an [active area of research](https://arxiv.org/html/2509.13142v1).

</details>