[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|GettingStarted]] > [[Build Instructions|BuildInstructions]]


## MinGW String Conversion Issue

MinGW has an error on string conversions that is currently not fixed. For details [stackoverflow](http://stackoverflow.com/questions/8542221/stdstoi-doesnt-exist-in-g-4-6-1-on-mingw#) and [GCC Bugzilla](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=37522).


### Handle the issue

The definition of the `_GLIBCXX_HAVE_BROKEN_VSWPRINTF` flag hides the string conversion function in the file `MinGW\lib\gcc\mingw32\$VERSION$\include\c++\bits\basic_string.h`. Remove the flag from the occurence in the if macro and move it right in front of the function with the first usage of `std::vswprintf`.

For example (for MinGW using GCC 4.8.1):
`
#if (((__cplusplus >= 201103L) && defined(_GLIBCXX_USE_C99)) \
                 && !defined(_GLIBCXX_HAVE_BROKEN_VSWPRINTF))
`

to 

`
#if ((__cplusplus >= 201103L) && defined(_GLIBCXX_USE_C99))
`

and additional 
`
#if  !defined(_GLIBCXX_HAVE_BROKEN_VSWPRINTF)
`
in front of 
`
  inline wstring
  to_wstring(int __val)
  { return __gnu_cxx::__to_xstring<wstring>(&std::vswprintf, 4 * sizeof(int),
					    L"%d", __val); }
`

and an 
`
#endif
`
after
`
  inline wstring
  to_wstring(long double __val)
  {
    const int __n =
      __gnu_cxx::__numeric_traits<long double>::__max_exponent10 + 20;
    return __gnu_cxx::__to_xstring<wstring>(&std::vswprintf, __n,
					    L"%Lf", __val);
  }
`