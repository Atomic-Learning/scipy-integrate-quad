The function [scipy.integrate.quad()](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html){.python} is used to calculate definite integrals of a given function over a specified interval. It returns a tuple containing the computed integral and an estimate of the absolute error.

# Example

The integral:

$$
\int_0^1 3x^{2} + 2x + 1 \text{d}x
$$

can be shown analytically to equal 3. To compute this using `scipy.integrate.quad()`, we can define the integrand as a Python function and pass it along with the integration limits to `quad()`.

```py-cell
from scipy.integrate import quad

def func(x):
    return 3*x**2 + 2*x + 1

result = quad(func, 0, 1)
print(result)
```

Note that returned value is a tuple containing the computed integral as the first element and an estimate of the absolute error as the second element.

An error exists because numerical integration is an approximation. In many cases, this error is very small and can be safely ignored.