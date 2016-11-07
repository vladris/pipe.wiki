Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename Predicate>
auto none(Predicate pred);
```

`none` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it returns `true` if the given `Predicate` returns `false` for all elements yielded by the input generator.

**Example:**

```c++
bool out = count(1) | take_n(6) | none([](auto& i){ return i > 42; });
// out is true
```