Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename Predicate>
auto take_while(Predicate pred);
```

`take_while` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it yields elements yielded by the input generator while the given `Predicate` returns `true` for an element and discards the remaining elements.

**Example:**

```c++
std::vector<int> out { };
count<int>() | take_while([](auto& item) { return item < 3; }) | collect(std::back_inserter(out));
// out contains { 0, 1, 2 }
```