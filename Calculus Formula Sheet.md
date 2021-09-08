# Calculus Formula Sheet

Last updated: 2021-08-02 09:50:00. Please contact
Adam Carmichael <[carneeki@carneeki.net](mailto:carneeki@carneeki.net)>
for updates / changes.

- [Calculus Formula Sheet](#calculus-formula-sheet)
  - [Fundamental Theorem of Calculus (FTC)](#fundamental-theorem-of-calculus-ftc)
  - [Differentiation](#differentiation)
    - [Differentiation :: Power Rule](#differentiation--power-rule)
    - [Differentiation :: Sum Rule](#differentiation--sum-rule)
    - [Differentiation :: Constant Rule](#differentiation--constant-rule)
    - [Differentiation :: Product rule](#differentiation--product-rule)
    - [Differentiation :: Quotient rule](#differentiation--quotient-rule)
    - [Differentiation :: Chain rule](#differentiation--chain-rule)
    - [Differentiation :: Trig functions](#differentiation--trig-functions)
    - [Differentiation :: Log Natural & Euler's Number](#differentiation--log-natural--eulers-number)
  - [Integration](#integration)
    - [Integration :: Constants](#integration--constants)
    - [Integration :: Anti-Power rule](#integration--anti-power-rule)
    - [Integration :: Integration by Parts (Anti-Product & Anti-Quotient)](#integration--integration-by-parts-anti-product--anti-quotient)
    - [Integration :: Anti-Chain Rule (U-substitution)](#integration--anti-chain-rule-u-substitution)
    - [Integration :: Trig Functions](#integration--trig-functions)
    - [Integration :: Log Natural & Euler's Number](#integration--log-natural--eulers-number)

<div style="page-break-after: always;"></div>

## Fundamental Theorem of Calculus (FTC)

This rule underpins all the differentiation and integration rules and can be used
to derive them. If you can only remember one rule, this is it.

$$
\begin{align}
f'(x) &= \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}
\end{align}
$$

## Differentiation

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
\frac{d}{dx} \Bigl[ f(x) + g(x)\Bigr] &= \frac{d}{dx} f(x) + \frac{d}{dx} g(x) \\
\frac{d}{dx} \Bigl[ f(x) - g(x)\Bigr] &= \frac{d}{dx} f(x) - \frac{d}{dx} g(x)
\end{align}
$$

### Differentiation :: Constant Rule

When a function is multiplied by a constant, it can be pulled out the front.

$$
\begin{align}
\frac{d}{dx} \Bigl[ C \times f(x)  \Bigr] &= C \times \frac{d}{dx} f(x) \\
\end{align}
$$

### Differentiation :: Product rule

$$
\begin{align}
f(x) &= u \times v \\
f'(x) &= vu' + uv' \\
\frac{d}{dx} \Bigl(u \times v \Bigr) &= v \frac{du}{dx} + u \frac{dv}{dx}
\end{align}
$$

<div style="page-break-after: always;"></div>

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
\frac{d}{dx} \sin(x) &= \cos(x) \\
\frac{d}{dx} \cos(x) &= -\sin(x) \\
\frac{d}{dx} \tan(x) &= \sec^2(x) \\
\frac{d}{dx} \csc(x) &= -\csc(x)\cot(x) \\
\frac{d}{dx} \sec(x) &= \sec(x)\tan(x) \\
\frac{d}{dx} \cot(x) &= -\csc^2(x)
\end{align}
$$

### Differentiation :: Log Natural & Euler's Number

$$
\begin{align}
\frac{d}{dx} \ln(x^n) &= \frac{n}{x} \\
\frac{d}{dx} \log_a(x) &= \frac{1}{x\ln(a)} \\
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

<div style="page-break-after: always;"></div>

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
