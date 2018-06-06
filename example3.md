if文という制御構文を廃したいので廃してみた  
absolutePosition変数を新たに出したけどanotherPositionという名前では正の値であることを明示していないからなので  
正直あんまし良い実装だと思ってない(そもそもexample2で負だったら反転させるとは言ってるけど絶対値にするとは言ってないし)

```Java
package example3;

public class Position extends Object {
    private Integer x;

    public Position(Integer x) {
        this.x = x;

        return;
    }

    public Position convertToAbsoluteValue() {
        return new Position(this.x < 0 ? -x : x);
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
package example3;

public class Main {
    public void run() {
        Position aPosition = new Position(100);

        System.out.println(aPosition);

        Position anotherPosition = new Position(-300);
        Position absolutePosition = anotherPosition.convertToAbsoluteValue();

        System.out.println(absolutePosition);
    }

    public static void main(String[] args) {
        new Main().run();
    }
}
```