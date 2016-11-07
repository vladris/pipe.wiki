Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename UnaryFunction>
auto for_each(UnaryFunction func);
```

`for_each` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it applies the given `UnaryFunction` to each element yielded by the input generator.

**Example:**

```c++
int sum = 0;
count() | take_n(5) | for_each([&sum](auto& i) { sum += i; });
// sum is 10 (0 + 1 + 2 + 3 + 4)
```