# C++ Coding Standards

See also:
* [[Getting Started]]
* [[Pull Request Guidelines]]
* [[Technical Debt]]

External References:
* [ISO C++ FAQ](https://isocpp.org/faq)

## Informal Guidelines

* Follow local conventions
* Prefer developer productivity over rigorous formal standards within the constrained supported development & runtime environment - Ubuntu 12.04 LTS, GCC 4.6.3
* Performance and scalability enhancements should be backed by empirical evidence of their benefit based on profiling
* Automated unit tests are good, especially if they are discrete, robust and non-brittle.

## Formal Rules

* Macros are acceptable.  Multi-statement macros should be wrapped with `do { ... } while(false)`.
  * [GCC - Swallowing the Semicolon](https://gcc.gnu.org/onlinedocs/gcc-4.6.3/cpp/Swallowing-the-Semicolon.html#Swallowing-the-Semicolon)
  * [ISO C++ FAQ - What should be done with macros that have multiple lines?](https://isocpp.org/wiki/faq/misc-technical-issues#macros-with-multi-stmts)