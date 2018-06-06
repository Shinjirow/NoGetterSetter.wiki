とりあえず今回の例題でgetter setterを使わないならこんな感じになるんじゃないかという実装  
ifという制御構文はいまだに残ってはいるけどどういう意図で何をするものなのかはわかりやすくなるよね

```Java
package example2;

public class Position extends Object {
    private Integer x;

    public Position(Integer x) {
        this.x = x;

        return;
    }

    public Boolean isNegativeValue() {
        return this.x < 0;
    }

    public void flip() {
        this.x *= -1;

        return;
    }

    @Override
    public String toString() {
        StringBuilder aBuffer = new StringBuilder();
        aBuffer.append("x = ");
        aBuffer.append(this.x);
        return aBuffer.toString();
    }
}
```

```Java
package example2;

public class Main extends Object {

    public void run() {
        Position aPosition = new Position(100);

        System.out.println(aPosition);

        Position anotherPosition = new Position(-300);

        if (anotherPosition.isNegativeValue()) {
            anotherPosition.flip();
        }
        System.out.println(anotherPosition);
    }

    public static void main(String[] args) {
        new Main().run();
    }
}
```