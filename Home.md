# Constainer

Constainer provides a `constexpr`-capable set of container templates with interfaces identical to STL-containers.

	constexpr auto str = ("Hello"_cstr + ' ' + "co").replace(6, 2, "constexpr!").append(2, '!').substr(0, 16);
	static_assert( str == "Hello constexpr!" );

Current features of this library include

 - **`BasicArray`**, an `std::array` clone.
 - **`BasicVector`**, an `std::vector` clone.
 - **`BasicString`**, an `std::basic_string` clone. 
 - Algorithms as known from `<algorithm>` and `<iterator>`, and extensions (e.g. `iota_n`, `find_first_not_of`)
 - Sophisticated parser functions for both floating point and integer types.
 - ADL-supporting range access functions, including `begin`/`end` (with `r`- and `c`- versions), `size` and `decayed_begin`/-`end`
 - Iterator adaptors: Fully implemented `reverse_iterator` and `move_iterator`.
 - A few mathematical functions, including `safeMul` (floating point multiplication avoiding implicit overflows so as to preserve `constexpr`-ness) and `pow(Real, int)`
 - .. and more! Check out the [test file](https://github.com/Arcoth/Constainer/blob/master/Testing.cxx) for  examples.

As there is no (quasi-)dynamic memory allocation possible in constant expressions, all containers hold an underlying buffer that also determines their maximum size. However, the size of this buffer can be specified by a corresponding template parameter.

Excpetion safety is only marginally implemented. The strong guarantee is, in many scenarios, hard to give, as it is entirely impossible to use try-catch blocks in `constexpr` functions. **Avoid the use of any of the entities in this library unless you want `constexpr`-ness**.