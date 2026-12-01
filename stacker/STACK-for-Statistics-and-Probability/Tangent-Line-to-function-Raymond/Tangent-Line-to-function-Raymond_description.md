GOAL: Differentiate a randomly chosen quadratic, trigonometric or exponential function and write its tangent line at a given point.
DESCRIPTION: The student sees f(x), which is one of a*x^2+b*x+c, a*cos(πx), a*sin(πx) or d^x. (a) They type the derivative in an algebraic box labelled "f(x)=". (b) They type the equation of the tangent line at x = p in a box labelled "t(x)=".
STRUCTURE: Two parts shown together, marked by `prt1` (derivative) and `prt2` (tangent line). Part (b)'s second node is meant as a follow-through, but it tests the same expression as the right answer and does not use the part (a) answer.
RANDOMIZATION: `a` from -5..5 (not 0), `b` and `c` from -5..4, `d` from 2..4, the function from the four forms above, and `p` from 2..8.
ANSWER TESTS: (a) `ta1` = the derivative of f, any equivalent form. (b) `ta2` = f(p)+f'(p)(x-p), any equivalent form.
FEEDBACK: No feedback messages in either tree: right or wrong only. The worked solution gives the derivative and the gradient at p, quotes the formula t(x)=f(p)+f'(p)(x-p), and then states the final answer as "t(x)=p", which is wrong. Penalty 0.1.
KEYWORDS: derivatives of polynomials, sine, cosine and exponentials, chain rule with a constant factor, gradient at a point, point-slope equation of a line, derivative, differentiation, tangent line, gradient, slope at a point, point-slope form, calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
