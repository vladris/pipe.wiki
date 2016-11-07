Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename T, typename BinaryOperation>
auto accumulate(T initial_value, BinaryOperation op);
```

`accumulate` returns an object which can act as a right-hand-side when applying `operator|` to a generator. When applied, it combines all elements yielded by the input generator using the given `BinaryOperation` starting from the given `initial_value`.

**Example:**

```c++
auto out = count<int>(1) | take_n(5) | accumulate(0, std::plus<> {});
// out is 15 (1 + 2 + 3 + 4 + 5)
```