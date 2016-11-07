Header `pipe/functional.h`, in `namespace pipe::functional`.

```c++
template <typename T = size_t>
auto counter(T initial_value = T {});
```

Returns a functor which returns and post-increments `initial_value` of type `T` (default `size_t`) on each call.

**Example:**

```c++
std::vector<int> out { };
repeat(counter(1)) | take_n(5) | collect(std::back_inserter(out)); 
// out contains { 1, 2, 3, 4, 5 }
```
