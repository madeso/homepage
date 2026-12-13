+++
date = '2026-12-09T21:05:25+01:00'
title = 'MSVC Wild goose chase'
+++

Today I wrote something similar to the following piece of code:

```cpp
#include <unordered_map>

struct Key { int key; };

struct Test
{
    std::unordered_map<Key, int> data;
};

template<> struct std::hash<Key>
{
    std::size_t operator()(const Key& x) const noexcept;
};
```

In retrospect it's obvious this won't compile because it is missing both an `operator==` and the `std::hash` specification is written after the `Test` usage but the error I got from visual studio (msvc 19.51 in this case) was:

```
<source>(14): error C2908: explicit specialization; 'std::hash<Key>' has already been instantiated
<source>(14): error C2766: explicit specialization; 'std::hash<Key>' has already been defined
<source>(14): note: see previous definition of 'std::hash<Key>'
```

After fixing the error I checked with gcc (15.2) and it said:
```
<source>:14:24: error: specialization of 'std::hash<Key>' after instantiation
```

and that wouldn't have sent me on a willd goose chase
