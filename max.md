Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
inline auto max();
```

`max` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it returns the maximum element yielded by the input generator or the generator's value type default value if no elements are generated.

**Example:**

```c++
auto out = count() | take_n(6) | max();
// out is 5
```