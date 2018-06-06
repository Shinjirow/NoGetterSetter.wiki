いたって初学なCプログラマが書きそうなコード

in C

```C
/* position.h */
#include <stdio.h>
#include <stdlib.h>

typedef struct{
    int x;
}position;
```

```C
/* main.c */
#include "position.h"

int main(void){
    
    position p;
    p.x = 100;

    printf("x = %d\n", p.x);
    
    position p2;
    p2.x = -300;
    if(p2.x < 0){
        p2.x *= -1;
    }
    printf("x = %d\n", p2.x);
    return EXIT_SUCCESS;
}
```

in Java

```Java
package example0;

public class Position extends Object {
    Integer x;
}
```

```Java
package example0;

public class Main extends Object {

    public void run() {
        Position aPosition = new Position();
        aPosition.x = 100;

        System.out.printf("x = %d%n", aPosition.x);

        Position anotherPosition = new Position();
        anotherPosition.x = -300;

        if (anotherPosition.x < 0) {
            anotherPosition.x *= -1;
        }
        System.out.printf("x = %d%n", anotherPosition.x);
    }

    public static void main(String[] args) {
        new Main().run();
    }
}
```