# Formating 

## General rules

#### Formatting should always be consistent with existing code.

* No tabs;
* cols <= 79;
* private member ends with an underscore;
* file extension: use the one in the current project: `cc` and `h` for rtbkit;
* …

## Includes

* Include what you use;
* Forward declare what you can;
```cpp
#include "current_header_for_implementation"

#include <system>
#include <iostream>

#include <third-part-library>
#include <boost/whatever.hpp>

#include "project/specific/header"
#include "rtbkit/core/router.hh"

```

## Namespaces

Always UPPERCASE and as short as possible.

## Braces

```cpp
namespace TEST {
struct T
{
    int test() const
    {
        if () {
        } else if () {
        } else {
        }
    }
};

} // namespace TEST
```

Braces must always be present.
When defining a type or a member function/method/function, the brace can be on the same line.

## New Lines

* 1 empty line at most;
* use line to separate logical blocks;

## Filenames

* File names must be meaningful and written in [snake case](http://en.wikipedia.org/wiki/Snake_case);
* Usually 1 file by class. The file name should be the class in it as possible;
* Only one public class must be defined by header/source file pair.

## File header

Here is an example:
```cpp
/* creative_configuration.h                           -*- C++ -*-
   Thomas Sanchez, 18 October 2013
   Copyright (c) 2013 mbr targeting GmbH.  All rights reserved.
   One little description here.
*/
```

The header must be present in the header and source files.

## About using

* `using namespace XXX;` MUST NEVER occur in any header. It should be avoided as possible in implementation file.
* Prefer `using namespace::class;`
* The rule of thumb is still to avoid it.

## C++ Standard

The C++11 standard is used and then should be used as often as possible.

## External libraries

Boost is widely used in RTBKIT and can be used. If something exist in Boost and the STL, the STL implementation should be preferred.

## Clang format
Here is an example of clang-format configuration file.

```yaml
---
AccessModifierOffset: -4
ConstructorInitializerIndentWidth: 0
AlignEscapedNewlinesLeft: true
AlignTrailingComments: true
AllowAllParametersOfDeclarationOnNextLine: true
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
AlwaysBreakBeforeMultilineStrings: false
AlwaysBreakTemplateDeclarations: true
BreakBeforeBinaryOperators: false
BreakConstructorInitializersBeforeComma: true
BinPackParameters: false
ColumnLimit:     79
ConstructorInitializerAllOnOneLineOrOnePerLine: true
DerivePointerBinding: true
ExperimentalAutoDetectBinPacking: false
IndentCaseLabels: false
MaxEmptyLinesToKeep: 2
NamespaceIndentation: None
ObjCSpaceBeforeProtocolList: true
PenaltyBreakComment: 60
PenaltyBreakString: 1000
PenaltyBreakFirstLessLess: 100
PenaltyExcessCharacter: 1000000
PenaltyReturnTypeOnItsOwnLine: 10
PointerBindsToType: true
SpacesBeforeTrailingComments: 1
Cpp11BracedListStyle: true
Standard:        Cpp11
IndentWidth:     4
TabWidth:        4
UseTab:          Never
BreakBeforeBraces: Linux
IndentFunctionDeclarationAfterType: false
SpacesInParentheses: false
SpaceInEmptyParentheses: false
SpacesInCStyleCastParentheses: false
SpaceAfterControlStatementKeyword: true
SpaceBeforeAssignmentOperators: true
...
```

# References

* http://www.parashift.com/c++-faq/
* http://www.cplusplus.com/reference/
* http://isocpp.org/
* And of course the standard, http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3485.pdf
This is not the current C++11 standard but since it is not free, you must find it on your own quite easily.