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