Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename Predicate>
auto take_until(Predicate pred);
```

`take_until` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it yields elements yielded by the input generator until the given `Predicate` returns `true` for an element and discards the remaining elements.


**Example:**

```c++
std::vector<int> out { };
count<int>() | take_until([](auto& item) { return item > 2; }) | collect(std::back_inserter(out));
// out contains { 0, 1, 2 }
```