Lenses is a way to access to some private members of target class.

## @FieldLens

This annotation allow to access to some field of target class.

Example:

Target class:
```java
public class Bruh{
     private String kek;
}
```
Hook:
```java
@HookContainer
public class MyHooks {
     @FieldLens
     public static FieldAccessor<Bruh, String> kek;
}
```
Then you can somewhere in your code:
```java
Bruh bruh = ...;
System.out.println(MyHooks.kek.get(bruh));
MyHooks.kek.set(bruh, "my kek");
```

Name of hook-lens field should be same as a target field name. May be overriden by `targetField` parameter.

Type of hook-lens field should be `FieldAccessor<TargetClass, TargetFieldType>`

Parameter `createField` allow to create new field in target class.

## @MethodLens

This annotation allow to call some methods of target class.

Example:

Target class:
```java
public class Bruh{
     private String lol(int foo);
}
```
Hook:
```java
@HookContainer
public class MyHooks {
     @MethodLens
     public static String lol(Bruh self, int foo){
         throw new UnimplementedException("hooklib should replace it");
     }
}
```
Then you can somewhere in your code:
```java
Bruh bruh = ...;
System.out.println(MyHooks.lol(bruh, 123));
```

Name of hook-lens method should be same as a target method name. May be overriden by `targetMethod` parameter.

First argument of hook-lens method should be target class.

Next arguments of hook-lens method should be same as at target method.

Return type of hook-lens method should be same as at target method.