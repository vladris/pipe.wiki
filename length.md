Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
inline auto length();
```

`length` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it returns the number of elements yielded by the input generator.

**Example:**

```c++
auto out = count() | take_n(6) | length();
// out is 6
```