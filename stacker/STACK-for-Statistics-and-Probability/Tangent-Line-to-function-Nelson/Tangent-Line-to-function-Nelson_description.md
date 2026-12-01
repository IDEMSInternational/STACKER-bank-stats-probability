GOAL: Differentiate a quadratic and write the equation of its tangent line at a given point.
DESCRIPTION: The student sees f(x), a quadratic a*x^2+b*x+c. (a) They type its derivative in an algebraic box labelled "f(x)=". (b) They type the equation of the tangent line at x = p in a box labelled "t(x)=". The question text of part (b) also prints a line "f(x)= ..." showing the tangent line itself.
STRUCTURE: Two parts shown together, each with its own tree (`prt1` for the derivative, `prt2` for the tangent). Part (b) has a second node meant to recognise a tangent built from a wrong derivative, but it never uses the student's part (a) answer.
RANDOMIZATION: `a` from -2..8 (not 0), `b` and `c` from -2..7, `p` from -2..7. A random `expr` is drawn from a quadratic, a*cos(%pi*x), a*sin(%pi*x) or d^x, but `f` is then redefined as the quadratic, so the function is always a*x^2+b*x+c and `d` and `expr` are unused.
ANSWER TESTS: (a) `ta1` = the derivative 2*a*x+b, any equivalent form. (b) `ta2` = f(p)+f'(p)(x-p), any equivalent form.
FEEDBACK: (a) "Good job!" or "Try again!". (b) Node 1 compares the answer with `tangent_line_student`, which is the same expression as the right answer, so its message "You got the answer wrong due to the wrong answer in part (a)" can never show. The worked solution restates the derivative, quotes the formula as t(x)=f(p)+f(p)(x-p) (the prime is missing) and gives the tangent line. Penalty 0.1.
KEYWORDS: derivative of a polynomial; gradient at a point; point-slope form of a tangent line, derivative, tangent line, gradient, slope, quadratic, differentiation, point-slope

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
