# Calculus Formula Sheet

Last updated: 2021-07-26 09:29:00. Please contact
Adam Carmichael <[carneeki@carneeki.net](mailto:carneeki@carneeki.net)>
for updates / changes.

## Differentiation

### Fundamental Theorem of Calculus (FTC)

This rule underpins all the differentiation rules and can be used to derive
them. If you can only remember one rule, this is it.

$$
\begin{align}
f'(x) &= \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}
\end{align}
$$

### Differentiation :: Power Rule

$$
\begin{align}
y = f(x) &= x^{n} \\
\frac{dy}{dx} = f'(x) &= nx^{n-1}
\end{align}
$$

### Differentiation :: Sum Rule

$$
\begin{align}
\frac{d}{dx} \Bigl[ f(x) + g(x)\Bigr] &= \frac{d}{dx} f(x) + \frac{d}{dx} g(x)
\end{align}
$$

### Differentiation :: Product rule

$$
\begin{align}
f(x) &= u \times v \\
f'(x) &= vu' + uv' \\
\frac{d}{dx} \left(u \times v \right) &= v \frac{du}{dx} + u \frac{dv}{dx}
\end{align}
$$

### Differentiation :: Quotient rule

$$
\begin{align}
f(x) &= \frac{u}{v} \\
f'(x) &= \frac{vu' - uv'}{v^2} \\
\frac{d}{dx} \left( \frac{u}{v} \right) &= \frac{v \frac{du}{dx} - u \frac{dv}{dx}}{v^2} \\
\end{align}
$$

### Differentiation :: Chain rule

$$
\begin{align}
f(x) &= u(v(x)) \\
f'(x) &= u'(v(x)) \times v'(x) \\
\frac{dy}{dx} &= \frac{dy}{du} \times \frac{du}{dx}
\end{align}
$$

### Differentiation :: Trig functions

$$
\begin{align}
\frac{d}{dx} \sin x &= \cos x \\
\frac{d}{dx} \cos x &= -\sin x \\
\frac{d}{dx} \tan x &= \sec^2 x
\end{align}
$$

### Differentiation :: Log Natural & Euler's Number

$$
\begin{align}
\frac{d}{dx} \log_e(x) &= \frac{1}{x} \\
\frac{d}{dx} e^x &= e^x
\end{align}
$$

## Integration

### Integration :: Constants

$$
\begin{align}
\int C dx &= Cx + k \\
\int \left[ C \times f(x) \right] dx &= C \times \int f(x) dx \\
\end{align}
$$

### Integration :: Anti-Power rule

$$
\begin{align}
\int x^n dx &= \frac{x^{n+1}}{n+1} +C
\end{align}
$$

### Integration :: Integration by Parts (Anti-Product & Anti-Quotient)

$$
\begin{align}
\int u dv &= uv -\int v du
\end{align}
$$

Use `LIATE` to choose best preference for $u$:

1. Logarthms
1. Inverse Trigs
1. Algebra (polynomials)
1. Trigonometric functions
1. Exponentials

### Integration :: Anti-Chain Rule (U-substitution)

$$
\begin{align}
\int f(x) dx &= \int \left[ f(x) \cdot \frac{dx}{du} \right]du \\
\int f(x) dx &= \int \frac{f(x)}{du/dx} du
\end{align}
$$

### Integration :: Trig Functions

$$
\begin{align}
\int \sin(x) dx &= -\cos(x) +C \\
\int \cos(x) dx &= \sin(x) +C \\
\int \tan(x) dx &= -\log(\cos(x)) +C \\
\int \sec^2(x) dx &= \tan(x) +C \\
\int \sec(x)\tan(x) &= \sec(x) +C \\
\int \csc^2(x) dx &= \cot(x) +C \\
\int \csc(x)\cot(x) dx &= -\csc(x) +C
\end{align}
$$

### Integration :: Log Natural & Euler's Number

$$
\begin{align}
\int \log(x) dx &= x(\log(x)-1) +C \\
\int \log_a(x) dx &= \frac{x(\log(x)-1)}{\log(a)} +C \\
\int e^x dx &= e^x +C
\end{align}
$$
