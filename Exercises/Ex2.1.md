# Exercise 2.1

1. Differentiate from first principles:
    1. $7x$
        * Let $f(x) = 7x$
        * Recall FTC,
        * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute:
        * $ = \lim_{h \to 0} \frac{7(x+h)-7x}{h}$
        * Expand
        * $ = \lim_{h \to 0} \frac{7x+7h-7x}{h}$
        * Simplify
        * $ = \lim_{h \to 0} \frac{7h}{h}$
        * Divide $h$ and take the limit $h=0$:
        * $7$
    1. $x$
        * Let $f(x) = x$
        * Recall FTC,
        * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute:
        * $ = \lim_{h \to 0} \frac{(x+h)-x}{h}$
        * Simplify
        * $ = \lim_{h \to 0} \frac{h}{h}$
        * Divide $h$ and take the limit $h=0$:
        * $1$
    1. $x^2$
        * Let $f(x) = x^2$
        * Recall FTC,
        * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute:
        * $ = \lim_{h \to 0} \frac{(x+h)^2-x^2}{h}$
        * Expand
        * $ = \lim_{h \to 0} \frac{x^2 +2xh +h^2 -x^2}{h}$
        * Simplify
        * $ = \lim_{h \to 0} \frac{+2xh +h^2}{h}$
        * Divide $h$
        * $ = \lim_{h \to 0} +2x +h$
        * Take the limit $h=0$:
        * $ = 2x$
    1. $\frac{1}{x}$
        * Let $f(x) = \frac{1}{x}$
        * Recall FTC,
            * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute:
            * $ = \lim_{h \to 0} \frac{ \frac{1}{x+h} -\frac{1}{x} }{h}$
        * Simplify numerator:
            * $\frac{1}{x+h} - \frac{1}{x} $
            * $\frac{x}{x(x+h)} - \frac{(x+h)}{x(x+h)}$
            * $\frac{x-(x+h)}{x(x+h)}$
            * $\frac{-h}{x(x+h)}$
        * Substitute simplified numerator back:
            * $ = \lim_{h \to 0} \frac{ \frac{-h}{x(x+h)} }{h}$
        * Simplify:
            * $ = \lim_{h \to 0} -\frac{h}{x(x+h)h}$
        * Divide $h$:
            * $ = \lim_{h \to 0} -\frac{1}{x(x+h)}$
        * Expand denominator:
            * $ = \lim_{h \to 0} -\frac{1}{x^2+h}$
        * Take the limit $h=0$:
            * $= -\frac{1}{x^2}$
    1. $x^2+3$
        * Let $f(x) = x^2 +3$
        * Recall FTC,
            * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute
            * $ = \lim_{h \to 0} \frac{ ((x+h)^2 +3) -(x^2 +3) }{h}$
        * Expand:
            * $ = \lim_{h \to 0} \frac{ x^2+2xh+h^2 +3 -x^2 -3 }{h}$
        * Collect like terms:
            * $ = \lim_{h \to 0} \frac{ +2xh+h^2 }{h}$
        * Divide out $h$
            * $ = \lim_{h \to 0} 2x+h $
        * Take the limit $h=0$:
            * $ = 2x $
    1. $\frac{5}{x^2}$
        * Let $f(x) = \frac{5}{x^2}$
        * Recall FTC,
            * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute
            * $ = \lim_{h \to 0} \frac{ \frac{5}{(x+h)^2} - \frac{5}{x^2}  }{h}$
        * Simplify numerator:
            * $ \frac{5}{(x+h)^2} - \frac{5}{x^2} $
            * $ = \frac{5x^2}{(x^2)(x+h)^2} - \frac{5(x+h)^2}{(x^2)(x+h)^2} $
            * $ = \frac{5x^2 - 5(x+h)^2}{(x^2)(x+h)^2} $
            * $ = \frac{5x^2 - 5x^2 -10xh -h^2}{(x^2)(x+h)^2} $
            * $ = \frac{ -10xh -h^2}{(x^2)(x+h)^2} $
        * Substitute numerator back:
            * $ = \lim_{h \to 0} \frac{\frac{ -10xh -h^2}{(x^2)(x+h)^2}}{h}$
        * Simplify (move $h$ up a denominator):
            * $ = \lim_{h \to 0} \frac{ -10xh -h^2}{(x^2)(x+h)^2h}$
        * Divide $h$ out:
            * $ = \lim_{h \to 0} \frac{ -10x -h}{(x^2)(x+h)^2}$
        * Take the limit $h=0$:
            * $ = \lim_{h \to 0} \frac{ -10x }{(x^2)(x+0)^2}$
            * $ = \lim_{h \to 0} \frac{ -10x }{x^4}$
        * Divide $x$
            * $ = \lim_{h \to 0} \frac{ -10 }{x^3}$
    1. $\frac{x}{x-1}$
        * Let $f(x) = \frac{x}{x-1}$
        * Recall FTC,
            * $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
        * Substitute
            * $ = \lim_{h \to 0} \frac{ \frac{x+h}{x+h-1} - \frac{x}{x-1}  }{h}$
        * Simplify numerator:
            * $\frac{x+h}{x+h-1} - \frac{x}{x-1}$
            * $= \frac{(x+h)(x-1)}{(x+h-1)(x-1)} - \frac{x(x+h-1)}{(x+h-1)(x-1)}$
            * $= \frac{(x+h)(x-1)-x(x+h-1)}{(x+h-1)(x-1)}$
            * $= \frac{x^2-x+hx-h-x^2-xh+x}{(x+h-1)(x-1)}$
            * $= \frac{-h}{(x+h-1)(x-1)}$
        * Substitute numerator back:
            * $ = \lim_{h \to 0} \frac{ \frac{-h}{(x+h-1)(x-1)} }{h}$
        * Simplify (move $h$ up a denominator):
            * $ = \lim_{h \to 0} \frac{-h}{(x+h-1)(x-1)h}$
        * Divide $h$ out:
            * $ = \lim_{h \to 0} \frac{-1}{(x+h-1)(x-1)}$
        * Take the limit $h=0$:
            * $ = \frac{-1}{(x+0-1)(x-1)}$
            * $ = -\frac{1}{(x-1)^2}$
