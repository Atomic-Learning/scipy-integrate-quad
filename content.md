The function [scipy.integrate.quad()](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html){.python} is used to calculate definite integrals of a given function over a specified interval.

By default, the function you pass to `scipy.integrate.quad()` should take a single argument, which represents the variable of integration.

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

## Under the Hood

`scipy.integrate.quad()` will use an algorithm to decide which values of the variable that is being integrated over (the first argument of the function passed to `quad()`) should be sampled in order to approximate the integral accurately. This means it will call your function a potentially large number of times until it is confident that the integral has been estimated to within the desired accuracy.