Return value of the hook method may affect a return from the target method.

`void` meaning no return required.

`ReturnSolve<A>` meaning return from the target method will be if the hook method will return `ReturnSolve.yes(value)`.

Other return type meaning return from the target method will be always.

Example always return:
```java
@Hook
@OnBegin
public static String kek(Bruh self, int arg) {
     return "no lol"+arg;
}
```
```java
public class Bruh {
     public String kek(int arg) {
          return MyHooks.kek(this, arg); //hook-method call inserted
          //return "lol" + arg; //unreached
     }
}
```
Example conditional return:
```java
@Hook
@OnBegin
public static ReturnSolve<String> kek(Bruh self, int arg) {
     if(arg == 0){
          return ReturnSolve.yes("no lol"+arg);
     }
     return ReturnSolve.no();
}
```
```java
public class Bruh {
     public String kek(int arg) {
          //hook-method call inserted
          ReturnSolve<String> maybeReturn = MyHooks.kek(this, arg);
          if(maybeReturn instanceof ReturnSolve.Yes){
               return ((ReturnSolve.Yes<String>)maybeReturn).value;
          }
          return "lol" + arg;
     }
}
```
Example return if the target method return type is void:
```java
@Hook
@OnBegin
public static ReturnSolve<Void> kek(Bruh self, int arg) {
     if(arg == 0){
          return ReturnSolve.yes(null);
     }
     return ReturnSolve.no();
}
```
```java
public class Bruh {
     public void kek(int arg) {
          //hook-method call inserted
          ReturnSolve<Void> maybeReturn = MyHooks.kek(this, arg);
          if(maybeReturn instanceof ReturnSolve.Yes){
               return;
          }
          ...
     }
}
```