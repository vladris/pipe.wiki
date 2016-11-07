Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename Predicate>
auto drop_until(Predicate pred);
```

`drop_until` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it skips elements yielded by the input generator until the given `Predicate` returns `true` for an element, then yields the remaining elements.

**Example:**

```c++
std::vector<int> out { };
count<int>() | take_n(6) | drop_until([](auto& item) { return item > 2; }) | collect(std::back_inserter(out));
// out contains { 3, 4, 5 }
```