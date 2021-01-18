# `illegal-clang` wiki

`illegal-clang` aims to remove some barriers set by the standard to avoid inconsistent behavior at compile-time, such as compile-time allocated memory not being transient, that makes constexpr **variables** unable to store pointers to constexpr data.

This is a big deal, because it means that any structure that holds a pointer to compile-time allocated memory cannot be stored in a constexpr variable nor passed as a non-type template parameter. This can be worked around by reevaluating its value and storing its constexpr-compatible members only, but reevaluating it means you square the complexity of your initial function for nothing. This cannot be worked around since any way to "cache" constexpr values is impossible.

Thankfully, [Louis Dionne's `propconst` proposal](https://wg21.link/p1974) aims to provide a reasonable semantic to keep constexpr-allocated memory non-transient while making it usable in more contexts. However as its adoption isn't certain at all I figured it might be simpler to make a fork of Clang that simply allows transient constexpr memory in order to pursue my research.