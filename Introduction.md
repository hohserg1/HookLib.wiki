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
     public static void kek(Bruh self, int arg) {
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

OnBegin annotation signals call of hook-method will be inserted at start of target method.

First argument of hook-method is a target class. Value of first argument will be `this` of target class, or `null` if target method is static.

Name of hook-method should be same as a name of target method.

Other arguments of hook-method should be same as a arguments of target method.

Next reading:

[Handling return from target method](https://github.com/hohserg1/HookLib/wiki/Handling-return-from-target-method)

[Injection points](https://github.com/hohserg1/HookLib/wiki/Injection-points)
