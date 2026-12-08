Block A
---

Make a C++ `struct` called `Interval` that stores a lower bound `low` and an upper bound `high` as doubles, with a constructor taking both. Add a method `contains(double x)` that returns whether x lies inside the closed interval. Then add another method `contains(const Interval& other)` that returns whether the whole other interval lies inside this one. Also add a function that returns the width of the interval. In `main`, build an interval `[0, 10]`, test a point inside, a point outside, and a smaller interval inside.

Add an overload `int contains(double x)` that returns `+1` if the value is above the interval, `-1` if the value is below the interval, and `0` if it is inside the interval.

Add an overload of `contains` that is the same as the `double` version, but with `x` replaced with `y`.

Add an overload of `contains` that is the same as the `double` version, but with another argument `tol` specifying tolerance, with default value `0.0`.

Block B
---

Create a new child class of `Interval` called `OpenInterval`. For now, simply add a constructor delegating to `Interval`’s constructor. Create a new `OpenInterval` and try a few relevant values on it

Add a method to `OpenInterval` called `print`, printing out the `low` and `high` values like `"(5, 7)"`. add an example of the method to main

Add a function to `OpenInterval` called `contains`, this one using strict inequalities

In `main`, create an `Interval(0,4)` and an `OpenInterval(0,4)`. Create an `Interval*` pointer. point it to the `Interval` and check if `4` is contained in it, then change it to point at the `OpenInterval` and do the same thing

Add the `virtual` keyword to the `contains` method in `Interval`

Rename `OpenInterval::contains` to `contans` and add the `override` keyword.

Create an abstract class called `Container`, which has a single pure virtual function `contains(double x)`, change `Interval` to a child class of `Container`.

Block C
---

Add a `clamp(double)` method that takes in a value, and restricts it to be within the interval. If it’s already inside, don’t change it. Else, make it the value of the boundary it’s closest to. test some values in `main`

Turn `clamp` into a template function for a generic type, ensure the return type matches the input type, try it in `main` with some values

Modify the `Interval` class to be a template, replacing all `double` with the template type `T`. for now, do not change any other code

Add a method to `Interval` that returns the midpoint as `(high + low)/2.0;`. Let the return type be `auto`

Import `<complex>` and add some examples of using complex numbers with the generic `Interval` class

Add a specialization for the method `Interval<std::complex<double>>::contains` where it compares the absolute values of the complex numbers, also add a specialization to `width` to do the same

Move the specialized methods in to a partially specialized class `Interval<std::complex<T>>`, so that the specialization works for all complex types
