# chibicc: A Small C Compiler

chibicc is yet another small C compiler that implements most C11
features. Even though it still probably falls into the "toy compilers"
category just like other small compilers do, chibicc can compile
several real-world programs, including [Git](https://git-scm.com/),
[SQLite](https://sqlite.org), [libpng](http://www.libpng.org/pub/png/libpng.html) and chibicc
itself, without making modifications to the compiled programs.
Generated executables of these programs pass their corresponding test
suites. So, chibicc actually supports a wide variety of C11 features
and is able to compile hundreds of thousands of lines of real-world C
code correctly.

```c
/*

Just making `C` I.Pad.Kiddy friendly.

*/
#include<stdio.h>

typedef struct {
  int age;
} hello;

int main() {
  int x = 1 + 2;
  hello greet = {0};

  {
    /*
    removing () from c, idk why, but peopel find it horrifying.
    */
    if x != 2 {
      printf("x (is not) 2\n")
    }

    switch x {
      case 1:
        printf("x is 1.\n")
      case 2:
        printf("x is 2.\n")
      default:
        printf("i dont care what x is.\n")
    }

    for size_t i = 0; i < 2; ++i {
      printf("i => %d\n",i)
    }

    while x > 0 && 1 < x {
      --x
      printf("dec x, x = %d\n",x)
    }
  }

  printf("Hello, Sailor 1\n")
  printf("Hello, Sailor 2\n")
  printf("Hello, Sailor 3\n")
  printf("Hello, Sailor 4\n")
  return 0
}
```
```c
#include <stdio.h>
#include <string.h>

/*
  fn thing is new, idk why i added it.
*/
fn greet(char* user) -> uint32_t {
  printf("Hello, %s!\n", user)
  return strlen(user)
}

fn main() -> int {
  double x = 22.0 / 7.0;

  printf("%.*f\n", 5, x);
  printf("%d\n", greet("Jungle Man"))
  printf("Hello, Sailor!\n");
  return 0;
}
```
## References

- [chibicc](https://github.com/rui314/chibicc)