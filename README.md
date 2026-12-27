# Learning Flex with small scanners

I started with a rule that recognizes one word. The longer-term goal is a lexical analyzer for C. The [small scanner](s2/) is the easiest place to see how Flex connects a rule to a C program.

## Build the first scanner

Use Flex, a C compiler and the Flex runtime library (`libfl`). Run these commands from the repository root. The new files go into a separate build directory so the saved scanner and generated source stay intact.

```sh
mkdir -p build
flex -o build/lex.yy.c s2/p1.l
cc build/lex.yy.c s2/p.c -lfl -o build/scan
./build/scan < s2/test.c
```

Why does the scanner print `hi` only once?

1. [The driver](s2/p.c) calls `yylex()` once.
2. The first line of [the test input](s2/test.c) contains `username`.
3. [The matching rule](s2/p1.l) prints `hi` and immediately returns from `yylex()`. The rest of the input stays unread.

Try removing the return statement in a copy of the rule file and rebuilding. Which characters appear when no explicit rule matches?

## More rules to explore

- [Token categories](type2/myscanner.lex) sketches patterns for identifiers, numbers, keywords and operators.
- [C scanner rules](practical/lex.l) return token IDs defined in [keywords.h](practical/keywords.h). The [C++ driver](practical/flex_main.cpp) repeatedly calls the scanner and prints token names.

These are experiments at different stages. Build from the rule files and source code for your platform.
