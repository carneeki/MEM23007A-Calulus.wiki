# Calculus Assignment 1

Author: Adam Carmichael

## Question 1

Differentiate:

- $(2x^4-x)(3x^2+1)$. Can be solved by product rule or expansion and power rule.
I choose expansion+power rule:
  $$
  \begin{align}
  \frac{d}{dx}(2x^4-x)(3x^2+1) &= \frac{d}{dx}\bigl(6x^6+2x^4-3x^3-x\bigr) \\
    &= \boxed{36x^5 +8x^3 -9x^2 -1}
  \end{align}
  $$
- $(6x^5-2x^2+2)^{15}$
  $$
  \begin{align}
  \text{Apply chain rule, let: } y &= u^{15} \\
  \text{and } u = 6x^5-2x^2+2 & \quad \text{s.t. :} \frac{du}{dx} = 30x^4 -4x \\
  \text{and } \frac{dy}{du} & = 15u^{14} \\
  \text{s.t. : } \frac{dy}{dx} &= \frac{dy}{du} \times \frac{du}{dx} \\
  &= \boxed{15(6x^5-2x^2+2)^{14}(30x^4 -4x)}
  \end{align}
  $$
- $\frac{\ln{x}}{x^2}$
  $$
  \begin{align}
  \text{Apply quotient rule, let: } y &= \frac{u}{v} \\
  \text{and } u = \ln{x} & \quad \text{s.t. : } u' = \frac{1}{x} = x^{-1} \\
  \text{and } v = x^2 & \quad \text{s.t. : }  v' = 2x \\
  \text{s.t. : } \frac{dy}{dx} &= \frac{vu' - v'u}{v^2} \\
  &= \frac{(x^2 \cdot x^{-1}) - (2x \cdot \ln{x})}{{x^2}^2} \\
  &= \frac{x - (2x \cdot \ln{x})}{x^4} \\
  &= \frac{x(1- 2\cdot\ln{x})}{x^4} \\
  &= \boxed{\frac{1 - 2\ln{x}}{x^3}}
  \end{align}
  $$
- $e^x\cdot\sin{x}$
  $$
  \begin{align}
  \text{Apply product rule, let: } y &= u \cdot v \\
  \text{and } u = e^x & \quad \text{s.t. : } u' = e^x \\
  \text{and } v = \sin{x} & \quad \text{s.t. : } v' = \cos{x} \\
  \text{s.t. : } \frac{dy}{dx} &= vu' + v'u \\
  &= \sin{x}\cdot e^x + \cos{x}\cdot e^x \\
  &= \boxed{e^x(\sin{x} + \cos{x})}
  \end{align}
  $$

## Question 2

Find $\frac{dy}{dx}$ in the ODE $3x^3 -2y^2 = 15$
$$
\begin{align}
\frac{d}{dx}\Bigl(3x^3\Bigr) - \frac{d}{dx}\Bigl(2y^2\Bigr) &= \frac{d}{dx}(15) \\
9x^2 - 4y\Bigl(\frac{dy}{dx}\Bigr) &= 0 \\
- 4y\Bigl(\frac{dy}{dx}\Bigr) &= -9x^2 \\
\div -4y & \quad \div -4y \\
\frac{dy}{dx} &= \frac{9x^2}{4y} \\
& \boxed{ \frac{dy}{dx} = \frac{9x^2}{4y} }
\end{align}
$$

## Question 3

For a certain mass of particular gas, the relationship between its volume
$V$ and its pressure $P$ is given by $P\cdot V^{1.4} = 50$

Find:

- Pressure when volume is $0.18m^3$.
$$
  \begin{align}
  P\cdot V^{1.4} &= 50 \\
  P &= \frac{50}{V^{1.4}} \\
  \text{Let } V &= 0.18 \\
  P &= \frac{50}{0.18^{1.4}} \\
    &= 551.555 \\
    & \boxed{P = 551.555 Pa}
  \end{align}
$$
- The rate at which the pressure increases with repesct to the volume
when the volume is $0.18m^3$.
$$
  \begin{align}
  \text{Given } P &= \frac{50}{V^{1.4}} \\
  \text{Find } \frac{dP}{dV} & \quad \text{Apply quotient rule, let: } \\
  u = 50 & \quad \text{s.t. :} u' = 0 \\
  \text{and } \\
  v = V^{1.4} & \quad \text{s.t. } v' = 1.4V^{0.4} \\
  \text{s.t. : } \frac{dP}{dV} &= \frac{vu' - v'u}{v^2} \\
  &= \frac{0 - 1.4V^{0.4}*50 }{ {V^{1.4}}^2 } \\
  &= \frac{- 70V^{0.4} }{ V^{2.8} } \\
  \text{Let: } & V = 0.18m^3 \\
  & \boxed{V = -4289.87 Pa\cdot m^{-3}}
  \end{align}
$$
$\therefore$ Pressure is increasing at a negative rate, which makes sense
as volume is increasing.

<div style="page-break-after: always;"></div>

## Question 4

$x^2 +y^2 = 25$, find the tangent and the normal at $(-4,-3)$.

$$
\begin{align}
  \text{Differentiate each part} \\
  \frac{d}{dx} x^2 + \frac{d}{dx} y^2 = \frac{d}{dx} 25 \\
  2x + \frac{dy^2}{dy} \cdot {dy}{dx} = 0 \\
  2x + 2y \cdot {dy}{dx} = 0 \\
  2y \cdot \frac{dy}{dx} &= -2x \\
  \frac{dy}{dx} &= -\frac{\bcancel{2}x}{\bcancel{2}y} \\
  \frac{dy}{dx} &= -\frac{x}{y} \\
  \text{Find the tangent, } m = \frac{dy}{dx} &= -\frac{\bcancel{-}4}{\bcancel{-}3} \\
  &= -\frac{4}{3} \\
  \text{Eq of tangent:} \\
  y - y_1 &= m(x - x_1) \\
  y - (-3) &= -\frac{4}{3}(x - -4) \\
  \text{$\times -3$} & \quad \text{$\times -3$}  \\
  -3(y+3) &= 4(x+4) \\
  -3y -9 &= 4x +16 \\
  & \boxed{0 = 4x +3y +25} \\
  \text{Eq of normal:} \\
  m_1 &= -\frac{1}{m} = \frac{3}{4} \\
  y - y_1 &= m(x - x_1) \\
  y - (-4) &= \frac{3}{4}(x - -3) \\
  \text{$\times 4$} & \quad \text{$\times 4$}  \\
  4(y+4) &= 3(x+3) \\
  4y +16 &= 3x+9 \\
  & \boxed{0 = 3x -4y -7}
\end{align}
$$

<div style="page-break-after: always;"></div>

## Question 5

For the polynomial $f(x) = x^3 -8x^2 +x +20$ show that $f(7)$ and $f(8)$
have different signs.

$$
\begin{align}
  f(7) &= 7^3 -8*7^2 +7 +20 = \boxed{-22} \\
  f(8) &= 8^3 -8*8^2 +8 +20 = \boxed{28}
\end{align}
$$

Use Newton's method to find a root of the equation correct to 6 decimal places:

$$
\begin{align}
   f(x) &= x^3 -8x^2 +x +20 \\
  f'(x) &= 3x^2 -16x +1 \\
\end{align}
$$

| $n$ | $x_{n}$       | $f(x_n)$       | $f'(x_n)$      |
|:---:| -------------:|---------------:|---------------:|
| $0$ | $8$           | $28.000 000 0$ | $65.000 000 0$ |
| $1$ | $7.569 230 8$ |  $2.889 059 6$ | $51.772 071 0$ |
| $2$ | $7.513 427 3$ |  $0.045 626 3$ | $50.139 933 4$ |
| $3$ | $7.569 230 8$ |  $0.000 012 0$ | $50.113 473 2$ |
| $4$ | $7.513 427 3$ |  $0.000 000 0$ | $50.113 466 2$ |
| $5$ | $7.512 517 3$ |  $0.000 000 0$ | $50.113 466 2$ |
| $6$ | $7.512 517 1$ |  $0.000 000 0$ | $50.113 466 2$ |
| $7$ | $7.512 517 1$ |  $0.000 000 0$ | $50.113 466 2$ |

Root converges to $\boxed{7.512 517}$ after $7$ iterations ($n=6$) with an initial guess of $x_0 = 8$.

<div style="page-break-after: always;"></div>

## Question 6

If $x = r^4 -3r^3 +2r$ and $r = 3t^2 -4t -13$ evaluate $\frac{dx}{dt} \quad | \quad t =3$.

$$
\begin{align}
  \text{Apply chain rule. Let } \frac{dx}{dt} &= \frac{dx}{dr} \cdot \frac{dr}{dt} \\
  \text{and } x = r^4 -3r^3 +2r & \quad \text{s.t. : } \frac{dx}{dr} = 4r^3 -9r^2 +2 \\
  \text{and } r = 3t^2 -4t -13 & \quad \text{s.t. : } \frac{dr}{dt} = 6t -4 \\
  \frac{dx}{dt} &= (4r^3 -9r^2 +2) \cdot (6t -4) \\
  \text{Let } t &= 3 \text{s.t. :} & \\
  r &= 3(3)^2 -4(3) -13 \\
    &= 27 -12 -13 \\
    &= 2 \\
  \text{sub } r &= 2 \quad \text{into } \frac{dx}{dt} \\
  \frac{dx}{dt} &= (4(2)^3 -9(2)^2 +2) \cdot (6(3) -4) \\
  &= (4(8) -9(4) +2) \cdot (18-4) \\
  &= -28 \\
  &\boxed{\frac{dx}{dt} = -28}
\end{align}
$$

## Question 7

A farmer wishes to erect a fence to enclose a rectangular area using an
existing wall as one side of the area. He wishes to use $200m$ of fencing
and maximise the area he can enclose. Find the dimensions of the paddock.

$$
\begin{align}
  a &= l \times w \\
  200m &= l + 2w
\end{align}
$$

Arranging area in terms of width:
$$
\begin{align}
  a &= (200 - 2w) * w \\
    &= 200w -2w^2 \\
  \text{need to find } \frac{da}{dw} &= 200 -4w \\
  \text{when } \frac{da}{dw} &= 0 = 200-4w \\
  4w &= 200 \\
  w &= 50 \\
  & \boxed{ w = 50m} \\
  \text{sub } w &= 50 \\
  200m &= l + 2(50) \\
  200-100 &= l \\
  &\boxed{l = 100m}
\end{align}
$$
