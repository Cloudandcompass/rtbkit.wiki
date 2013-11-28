# Formating 

## General rules
* No tabs;
* cols <= 79;
* private member ends with an underscore;
* formatting should always be consistent with existing code;
* …

## Filenames

File names must be meaning full and written in [snake case](http://en.wikipedia.org/wiki/Snake_case).

## File header

Here is an example:
```c++
/* creative_configuration.h                           -*- C++ -*-
   Thomas Sanchez, 18 October 2013
   Copyright (c) 2013 mbr targeting GmbH.  All rights reserved.
   One little description here.
*/
```

The header must be present in the header and source files.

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