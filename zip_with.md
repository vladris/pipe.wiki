Header `pipe/algorithm.h`, in `namespace pipe::algorithm`.

```c++
template <template <typename, typename> typename Generator, typename T, typename Allocator>
auto zip_with(Generator<T, Allocator> gen);
```

`zip_with` returns an object which can act as a rhs when applying `operator|` to a lhs generator. When applied, it zips each element from the input generator with elements from the generator provided as an argument yielding `std::pair` of elements.

**Example:**

```c++
std::vector<std::pair<int, int>> out { };
repeat(constant(42)) | take_n(3) | zip_with(count()) | collect(std::back_inserter(out));
// out contains { { 42, 0 }, { 42, 1 }, { 42, 2 } }
```