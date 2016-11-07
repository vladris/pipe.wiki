Header `pipe/functional.h`, in `namespace pipe::functional`.


```c++
template <typename Predicate>
auto negate(Predicate pred);
```

Returns a functor wrapping the given predicate. Invokes the wrapped predicate when called and negates its return value.

**Example:**

```c++
bool out = negate(constant(true))(); 
// out is false
```