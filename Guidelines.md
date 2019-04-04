# Coding guidelines
## Prefixes
For variables inside a function scope, there are no specific naming conventions. Just do not use single character names unless you are using some known conventions (i,j,k for indexes, x,y,z,w for coordinates etc.).

* m_  - class member
* s_  - static class member
* g_  - global variable
* gs_ - global static variable
* S_  - struct name
* C_  - class name
* I_  - interface name
* T_  - type definitions
* E_  - enums

## Typedefs
Avoid `typedef`'s as much as you can. Prefer `using` convention.

## Enums
Prefer using `enum class` over plain enum. This avoids bleeding of names into encapsulating scope.

## Include guards
Avoid usuall C style include guards and prefare `#pragma once`.

## Include files
Keep includes in header files at the needed minimum. To avoid types of bleeding into other projects.

Usually, you need to include in header only class you want to derive from and types you need as std templates arguments.