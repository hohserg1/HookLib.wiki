MinecraftForge have feature which allow modders to modify existing code in the game without directly changing source code.
Its a coremods.
But base coremodding is hard and required jvm bytecode knowledge.
HookLib makes coremodding extreamly easy by high level api.
Basic structural element is a "hook". 
Hook is a declaration which meaning how some target class will be changed.

Lets check example.
If some target class which we want to change:
```java
public class Bruh {
     public String kek(int arg) {
          //wanna add new logic here
          return "lol" + arg;
     }
}
```
Then we need to write hook:
```java
@HookContainer
public class MyHooks {
     @Hook
     @OnBegin
     public static kek(Bruh self, int arg) {
          System.out.println("here!");
     }
}
```
Result code of target class in runtime will be:
```java
public class Bruh {
     public String kek(int arg) {
          MyHooks.kek(this, arg); //hook-method call inserted
          return "lol" + arg;
     }
}
```
HookContainer annotation signals that class contains "hooks". 
Hook annotation signals that method is hook.
OnBegin annotation signals HookLib will insert call of hook-method at start of target method.
First argument of hook-method is a target class. Value of first argument will be `this` of target class, or `null` if target method is static.
Name of hook-method should be same as a name of target method.
Other arguments of hook-method should be same as a arguments of target method.

Return value of hook method may affect return from target method.
`void` meaning no return required.
`ReturnSolve<A>` meaning return from target method will be if hook method will return `ReturnSolve.yes(value)`.
Other return type meaning return from target method will be always.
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
