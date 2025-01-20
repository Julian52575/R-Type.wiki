Summary
- [RNG](#rng)
- [Clock](#clock)
- [Resolver](#resolver)


## RNG
``` cpp
bool checkRng(int chance)
{
    return (Rengine::RNG::rngFunction() % chance) == 0;
}
```

## Clock

``` cpp
void sleepFor(float seconds)
{
    Rengine::Clock::restart();
    while (Rengine::Clock::getElapsedTime() < seconds);  // Loop until the clock reached seconds
    return;
}
```

## Resolver


``` cpp
#include <rengine/Rengine.hpp>
#include <string>

class IntStringResolver : public Rengine::Resolver::AResolver<int, std::string> {
    public:
        IntStringResolver(void) = default;
        ~IntStringResolver(void) = default;

    private:
        /**
         * Overload of AResolver.createNewElement specially for int -> string
         * The returned value will be stored in an internal container such that the creating process only happens once per key.
         * Think of a resolver as a memory tradeoff in favor of speed.
         */
        inline std::string createNewElement(const int& key) {
            return std::to_string(key);
        }
};

static IntStringResolver resolver;  // Resolver have more value when globally accessible.


std::string concat2IntAsString(int a, int b)
{
    // We call the get method provided by AResolver directly to retrieve a reference to the std::string stored in the internal container
    std::string& first = resolver.get(a);
    std::string& second = resolver.get(b);

    return first + second;  // a=1, b=2 will return "12"
}

bool compareIntString(int i, const std::string& str)
{
    // If the get method was already call with i in any context, then the createNewElement function will not need to be called.
    std::string& convert = resolver.get(i);

    return (convert == str);
}

```



