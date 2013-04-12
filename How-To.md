# How To

## Evaluate a function at a point 

```
 auto Xh = Pch<1>( unitSquare() );
 auto u = Xh->element();
 auto n = Xh->node(); // only in develop branch
 n << 0,0; // point coordinates (0.,0.)
 std::cout << "value of u at point " << n << " : " << u(n)(0,0,0) << "\n";
```
​u can be a scalar, vector or matrix​ field (in the example above it is a scalar field). Then the `operator()` is overloaded to support argument such as node coordinates in order to evaluate the function at a point.
The data structure returned by `operator()` holds the evaluation of u at a set of points
in (0,0,0):
* The first two arguments are  the  indices of the components of the function u being evaluated at the index of the point which is given by the third argument.
* if u is a scalar  field then there is only one component and hence the first two argument are 0, 0. moreover you evaluate at only one point then the third argument is also 0 (the index of the point).