## OceanBase coding style
The coding style of OceanBase can refer to the [.clang-format](https://github.com/oceanbase/oceanbase/blob/master/.clang-format) file in the project root directory.

`---
Language: Cpp
# BasedOnStyle:	LLVM
SortIncludes: false
AccessModifierOffset: -2
AlignAfterOpenBracket: DontAlign
AlignConsecutiveAssignments: false
AlignConsecutiveDeclarations: false
......`

## format the code using script
Get into the root directory, and run the initialization command (it's not needed if already initialized):
`sh build.sh init`
Then run the formatting script:
`sh tools/scripts/format.sh <file/dir>`
example：
