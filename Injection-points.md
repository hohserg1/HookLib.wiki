Besides `@OnBegin`, few other annotation may be used to determine point in target method body where hook method call will be inserted.

## @OnReturn

This annotation signals call of hook-method will be inserted at return of target method.

Parameter `ordinal` may be used to select which return will be targeted in order: 
* 0 for first return
* 1 for second
* -1 for all

Example:

Target class:
```java
public class Bruh {
     public String kek(int arg) {
          if (arg == 0) {
               return "lol";
          } else {
               //wanna add new logic here
               return "bruh";
          }
     }
}
```
Hook:
```java
@Hook
@OnReturn(ordinal = 1)
public static void kek(Bruh self, int arg) {
     System.out.println("here!");
}
```
Result:
```java
public class Bruh {
     public String kek(int arg) {
          if (arg == 0) {
               return "lol";
          } else {
               MyHooks.kek(this, arg); //hook-method call inserted
               return "bruh";
          }
     }
}
```

`@ReturnValue` annotation allow to capture return value of target method.

Add additional argument with type of target method return type to hook-method and mark with it annotation:
```java
@Hook
@OnReturn(ordinal = 1)
public static String kek(Bruh self, int arg, @ReturnValue String originalResult) {
     return "bruh" + originalResult;
}
```
Result:
```java
public class Bruh {
     public String kek(int arg) {
          if (arg == 0) {
               return "lol";
          } else {
               return MyHooks.kek(this, arg, "bruh"); //hook-method call inserted
          }
     }
}
```


## @OnMethodCall

This annotation signals call of hook-method will be inserted at call of some method in body of target method.

Example:

Target class:
```java
public class Bruh {
     public String kek(int arg) {
          ...
          System.out.println("kek");
          //wanna add new logic here
          ...
          return "lol"+arg;
     }
}
```
Hook:
```java
@Hook
@OnMethodCall("println")
public static void kek(Bruh self, int arg) {
     System.out.println("here!");
}
```
Result:
```java
public class Bruh {
     public String kek(int arg) {
          ...
          System.out.println("kek");
          MyHooks.kek(this, arg);
          ...
          return "lol"+arg;
     }
}
```

Parameter `shift` allow select point around some method call: before, instead or after.

Example:

Target class:
```java
public class Bruh {
     public String kek(int arg) {
          ...
          System.out.println("kek"); //wanna replace it
          ...
          return "lol"+arg;
     }
}
```
Hook:
```java
@Hook
@OnMethodCall(value="println", shift=INSTEAD)
public static void kek(Bruh self, int arg) {
     System.out.println("here!");
}
```
Result:
```java
public class Bruh {
     public String kek(int arg) {
          ...
          MyHooks.kek(this, arg);
          ...
          return "lol"+arg;
     }
}
```

Parameter `ordinal` work same as at `@OnReturn`.

## @OnExpression

This annotation signals call of hook-method will be inserted at some expression in body of target method.

Parameter `expressionPattern` should be name of some method in same class which hook. Body of this some method will be used as pattern for finding similar code in target method.

Example:

Target class:
```java
public class Bruh {
     public int kek(int arg) {
          ...
          String someVar = "lol" + arg; //wanna inject hook here
          ...
          return someVar.length();
     }
}
```
Hook:
```java
@Hook
@OnExpression(expressionPattern = "someVarCalculation")
public static kek(Bruh self, int arg) {
     System.out.println("here!");
}
public static String someVarCalculation(int arg){
     return "lol" + arg;
}
```
Result:
```java
public class Bruh {
     public int kek(int arg) {
          ...
          String someVar = "lol" + arg;
          MyHooks.kek(this, arg);
          ...
          return someVar.length();
     }
}
```

Parameter `shift` work same as at `@OnMethodCall`.
If used `INSTEAD` and expression have non-void type, hook-method should return same type, returned value will be used instead of original.

Parameter `ordinal` work same as at `@OnMethodCall`.



