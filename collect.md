Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <typename OutputIterator>
auto collect(OutputIterator it);
```

`collect` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it inserts all elements yielded by the input generator into the given `OutputIterator`.

**Example:**

```c++
std::vector<int> out { };
count<int>() | take_n(5) | collect(std::back_inserter(out));
// out contains { 0, 1, 2, 3, 4 }
```