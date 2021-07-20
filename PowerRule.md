# Power Rule

Deriving the power rule, recall from Fundamental Theorem of Calculus:

$ f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}\\$

substitute $x^2$ in to $f(x)$:

$ = \lim_{h \to 0} \frac{x^2+2h+h^2-x^2}{h}$

Simplify (collect like terms):

$ = \lim_{h \to 0} \frac{2xh+h^2}{h}$

Remove common factor $h$

$ = \lim_{h \to 0} \frac{h(2x+h)}{h}$

Divide out $h$

$ = 2x$

This forms the basis of power law:

| $f(x)$ | $f'(x)$     |
|--------|-------------|
| $x^2$  | $2x$        |
| $x^3$  | $3x^2$      |
| $x^4$  | $4x^3$      |
| $x^5$  | $5x^4$      |
| $x^n$  | $n x^{n-1}$ |

So for

$f(x) = x^n$

its derivative

$f'(x) = n x^{n-1}$
