Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename UnaryOperation>
auto map(UnaryOperation op);
```

`map` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it applies the given `UnaryOperation` to each element yielded by the input generator and yields the results.

**Example:**

```c++
std::vector<int> out { };
count<int>() | take_n(3) | map([](auto& item) { return item * 2; }) | collect(std::back_inserter(out));
// out contains { 0, 2, 4 }
```