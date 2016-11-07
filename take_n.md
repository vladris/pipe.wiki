Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
inline auto take_n(size_t n);
```

`take_n` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it yields the first `n` elements yielded by the input generator and discards the remaining elements.

**Example:**

```c++
std::vector<int> out { };
count<int>() | to_generator() | take_n(3) | collect(std::back_inserter(out));
// out contains { 0, 1, 2 }
```