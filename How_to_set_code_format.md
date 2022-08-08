# OceanBase coding style
The coding style of OceanBase can refer to the [.clang-format](https://github.com/oceanbase/oceanbase/blob/master/.clang-format) file in the project root directory.

```
---
Language: Cpp
# BasedOnStyle:	LLVM
SortIncludes: false
AccessModifierOffset: -2
AlignAfterOpenBracket: DontAlign
AlignConsecutiveAssignments: false
AlignConsecutiveDeclarations: false
......
```
# Format the code using script
Get into the root directory, and run the initialization command (it's not needed if already initialized):

`sh build.sh init`

Then run the formatting script:

`sh tools/scripts/format.sh <file/dir>`

example:

```
$sh tools/scripts/format.sh src/observer/main.cpp
Formating src/observer/main.cpp
```

# Configure formatting tools in VSCode
1. First make sure that the C/C++ extension is installed in VSCode.

2. Check `Clang_format_style` in `settings`, making sure it is set to `file` (default is file).

3. Make sure the [.clang-format](https://github.com/oceanbase/oceanbase/blob/master/.clang-format) file is under the project root directory. Then VSCode will automatically format the code when saving.