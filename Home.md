#Constainer

Constainer provides a `constexpr`-capable set of container and algorithm templates with interfaces identical to STL- and Boost-containers.

	constexpr auto str = ("Hello"_cstr + " co").replace(6, 2, "constexpr!")
                                             .append(2, '!').substr(0, 16);
	static_assert( str == "Hello constexpr!" );

### Features

 - [**Array**](https://github.com/Arcoth/Constainer/blob/master/Array.hxx), an `std::array` clone.
 - [**BasicVector**](https://github.com/Arcoth/Constainer/blob/master/Vector.hxx), an `std::vector` clone.
 - [**BasicString**](https://github.com/Arcoth/Constainer/blob/master/String.hxx), an `std::basic_string` clone. 
 - [**StableVector**](https://github.com/Arcoth/Constainer/blob/master/StableVector.hxx), a `boost::container::stable_vector` clone. List-like iterator stability meets random-access.
 - [**FlatSet**, **FlatMultiSet**](https://github.com/Arcoth/Constainer/blob/master/FlatSet.hxx), [**FlatMap**, **FlatMultiMap**](https://github.com/Arcoth/Constainer/blob/master/FlatMap.hxx), which are a mix of `boost::container::flat_*` and the standard associative containers. Also, they have corresponding counterparts `StableFlatSet`, `StableFlatMultiSet`, `StableFlatMap` and `StableFlatMultimap`.
 - [**Algorithms**](https://github.com/Arcoth/Constainer/blob/master/Algorithms.hxx) as known from `<algorithm>` and `<iterator>`, and extensions (e.g. `iota_n`, `find_first_not_of`)
 - [**Sophisticated parsers**](https://github.com/Arcoth/Constainer/blob/master/Parser.hxx) for both floating point and integer types.
 - [ADL-supporting range access](https://github.com/Arcoth/Constainer/blob/master/RangeAccess.hxx) functions, including `begin`/`end` (with `r`- and `c`- versions), `size` and `decayed_begin`/-`end`
 - [Iterator adaptors](https://github.com/Arcoth/Constainer/blob/master/Iterator.hxx): Fully implemented `reverse_iterator` and `move_iterator`.
 - A few mathematical functions, including `safeMul` (floating point multiplication avoiding implicit overflows so as to preserve `constexpr`-ness) and `pow(Real, int)`
 - .. and more! Check out the [test file](https://github.com/Arcoth/Constainer/blob/master/Testing.cxx) for  examples.

### Planned features

As our team consists of one sole person at the moment, there is a considerable limitation in the amount of work that can be put into developing new features. At the moment, these are things that are being worked towards.

 + `printf`. A `constexpr printf` clone. `toString` will be implemented in terms of it.
 + A circular buffer.
 + A Regex to DFA converter. This is a large thing and will probably be happening next year. Planning is underway.

### Compiler support

| Compiler | Support/Version                       | Relevant links                                                                                                    | Notes                                                                                                                            |
|----------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| GCC      | No                                    | Issue [#2](https://github.com/Arcoth/Constainer/issues/2) and [#3](https://github.com/Arcoth/Constainer/issues/3) | Should probably be ready to work once both bugs are fixed.                                                                       |
| Clang    | Yes: trunk 246282 Partially with 3.6. |                                                                                                                   | No issues exist with trunk that I am aware of. Works partially with 3.6, has issues with stable containers though. See issue [#1](https://github.com/Arcoth/Constainer/issues/1). |
| ICC      | No                                    | https://software.intel.com/en-us/articles/c14-features-supported-by-intel-c-compiler                              | ICC doesn't properly support `constexpr` yet. It also ICEs on Constainer/Array.hxx (with 20150407).                              |
| VC++     |                                       |                                                                                                                   | lol                                                                                                                              |

### Notes

As there is no (quasi-)dynamic memory allocation possible in constant expressions, all containers hold an underlying buffer that also determines their maximum size. The size of this buffer can be specified by a corresponding template parameter. **This implies default-constructability for all elements being hold in all containers.** While it is possible to initialize underlying buffers with some given value or even sequence of values, it is far more sensible to wrap the element type accordingly.


**Avoid usage of any of the entities in this library unless you want `constexpr`-ness**. This library is in a pre-alpha state. It is currently bugged and incomplete, and only partly supported by latest compilers.