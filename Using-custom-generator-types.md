All Pipe algorithms yield generators of the same type as the one the operation is applied to. By default, this is std::experimental::generator, but other generators are supported. In order to enable `operator|` for a different generator type, specialize the [[is_generator]] trait in [[traits.h]].

An example of using a custom generator can be found under [test/custom_generator_test.cpp](https://github.com/vladris/pipe/blob/master/test/custom_generator_test.cpp).

**Example:**

```c++
template <typename T, typename Allocator = std::allocator<char>>
struct custom_generator
{
    // Custom generator implementation ...
};

// Function producing custom generator type
auto custom_count() -> custom_generator<int>
{
    for (int i = 0;; i++)
        co_yield i;
}

// Enabling Pipe for custom_generator
template <typename T>
struct pipe::is_generator<custom_generator<T>>
{
    static const bool value = true;
};

void main()
{
    // | take_n can be applied to custom generator type
    auto numbers = custom_count() | take_n(10);

    // Generator type is preserved
    static_assert(std::is_same<custom_generator<int>, decltype(numbers)>::value, ":(");
}
```