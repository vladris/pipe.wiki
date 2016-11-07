Header `pipe/functional.h`, in `namespace pipe::functional`.

```c++
template <typename T = size_t>
auto countdown(T initial_value);
```

Returns a functor which returns `true` for the first `initial_value` calls, then `false`.

**Example:**

```c++
std::vector<int> out { };
repeat(constant(42)) | take_while(counter(5)) | collect(std::back_inserter(out)); 
// out contains { 42, 42, 42, 42, 42 }
```
