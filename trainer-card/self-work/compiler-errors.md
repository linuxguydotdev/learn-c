1. A semicolon is missing after the printf expression. A carat is pointing to the expected location of the semicolon.
```
broken.c:22:66: error: expected ';' after expression
   22 |     printf(MAGENTA BOLD "+----------------------------+\n" RESET)
      |                                                                  ^
      |                                                                  ;
1 error generated.
```

2. We called a function that is not defined. We misspelled `printf` and the misspelled function name does not exist. The compiler (clang) was nice enough to suggest the correct function name to us.
```
broken.c:22:5: error: call to undeclared function 'printft'; ISO C99 and later do not support
      implicit function declarations [-Wimplicit-function-declaration]
   22 |     printft(MAGENTA BOLD "+----------------------------+\n" RESET);
      |     ^
broken.c:22:5: note: did you mean 'printf'?
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/_printf.h:34:6: note:
      'printf' declared here
   34 | int      printf(const char * __restrict, ...) __printflike(1, 2);
      |          ^
1 error generated.
```

3. We called a function that is not defined. `printf` is undefined because we omitted the line `#include <stdio.h>`. Once again, the compiler was kind enough to catch what we meant and suggest the fix.
```
broken.c:22:5: error: call to undeclared library function 'printf' with type
      'int (const char *, ...)'; ISO C99 and later do not support implicit function declarations
      [-Wimplicit-function-declaration]
   22 |     printf(MAGENTA BOLD "+----------------------------+\n" RESET);
      |     ^
broken.c:22:5: note: include the header <stdio.h> or explicitly provide a declaration for 'printf'
1 error generated.
```

4. Our function block isn't properly closed. The compiler suggests where to put a `}` to properly close it.
```
broken.c:26:14: error: expected '}'
   26 |     return 0;
      |              ^
broken.c:21:16: note: to match this '{'
   21 | int main(void) {
      |                ^
1 error generated.
```

5. We are missing a closing paren. Again, the compiler notices and offers where to place the character to resolve the error.
```
broken.c:21:15: error: expected ')'
   21 | int main(void {
      |               ^
broken.c:21:9: note: to match this '('
   21 | int main(void {
      |         ^
broken.c:27:2: error: expected function body after function declarator
   27 | }
      |  ^
2 errors generated.
```

6. This is a warning, not an error. It did not prevent compilation with our current compiler flags, but we were still alerted. We created an integer that went unused.
```
broken.c:22:9: warning: unused variable 'unused' [-Wunused-variable]
   22 |     int unused = 5;
      |         ^~~~~~
1 warning generated.
```