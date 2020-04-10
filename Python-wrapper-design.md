# Basics
One of the core idea of metric-py is to find the balance between performance of C++ and the beauty of Python. By its nature METRIC library heavily relies on compile time generation with multiple level of C++ templates. Even tiny C++ code snippet could generate tens of classes, on the bright side you pay only for what you use. Python in its turns lacks compile time optimization, so to stay on level it needs to have multiple variants of the same code, but generated with different parameters and scenarios of use. In general metric-py uses two approaches to decide which implementation to use:

* class factories
* dynamic routing

## Class Factories

Class factories in general a functions that mimics class constructor. They use C++ function overloading mechanism, the concrete function overload will return only specific implementation. It means that class implementation should be completely described by function arguments. One example of class factories is Entropy factory:
```c++
template <typename Metric = metric::Euclidean<double>()>
metric::Entropy<void, Metric> createEntropy(
    const Metric& metric,
    size_t k = 7,
    size_t p = 70,
    bool exp = false
){
    return metric::Entropy<void, Metric>(metric, k, p, exp);
}
```
## Dynamic routing

This approach construct the name of implementation class/function from arguments of factory: