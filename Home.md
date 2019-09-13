Welcome to the toDoAppJava wiki!

I'll use this to document my learning on Java/Spark/Database interaction.

### Type casting

Whenever our applications save objects to databases, we'll need to override the equals() method, and cast its general Object argument into a more-specific type for comparison.
```
public class ToDo {

    private int id;
    private String content;
    private int labelId;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        ToDo toDo = (ToDo) o;
        return id == toDo.id &&
                labelId == toDo.labelId &&
                Objects.equals(content, toDo.content);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, content, labelId);
    }
```

That's a lot of code to have to remember each time - fortunately Injellij has a way of doing this for you:

![overrideEquals1](./images/overrideEquals1.png)
![overrideEquals2](./images/overrideEquals2.png)
![overrideEquals3](./images/overrideEquals3.png)
![overrideEquals4](./images/overrideEquals4_1.png)
![overrideEquals5](./images/overrideEquals5.png)
![overrideEquals6](./images/overrideEquals6.png)

### Interfaces

An interface is a group of methods multiple different classes may inherit. A class "implements an interface"; that is, the class needs to provide the methods of the interface that it implements. Interfaces allow us to separate what a class should be able to do in terms of functionality.
```
public interface Animal {

  void speak();

  void run();
}
```
```
// implements Animal
public class Dog {

  public void speak() {
    System.out.println("Woof!");
  }

  public void run(String name) {
    System.out.println(name + " is bounding!");
  }
```
```
// implements Animal
public class Horse {

  public void speak() {
    System.out.println("Neigh!");
  }

  public void run(String name) {
    System.out.println(name + " is galloping!");
  }
```

Notice that the interface itself does not contain any logic in any of the methods it outlines. It only lists the method signature (what was that again? Look it up!) of each, which means that it declares how many arguments the method should take and of which type they should be.

Interfaces are commonly likened to "contracts" that the developer "signs". Because whenever a class implements an interface it is obligated to include every method outlined in the interface. If it does not, the class won't even compile. Therefore, implementing an interface is like signing a contract saying you promise this class will contain every method listed in the interface.

This helps us keep our code organized, by introducing a check-and-balance system. If I know I am writing a class that should be able to a.) make an angry noise and b.) make a happy noise, I can tell my class that I am implementing the Noisy interface. If I later forget to write those methods, or write them with a different number of type of arguments, I will receive a compiler error.

Rules for Interfaces
Beyond the requirement to include every method, there are several other rules to consider when creating and using interfaces:

Interface methods can only be public (and are by default).
Member variables in the interface can only be public, static, and final (and are by default).
A class must implement all methods of an interface, unless the class is declared as abstract (we won't get into abstract classes at this point. Just remember that there is one exception to this rule.). That means, using the example above, any other People or Animal classes that implement the interface Noisy must have methods for both happyNoise() and angryNoise() defined in their class.
When defining the methods implemented by the interface into a class, you should use the @Override annotation.
Note: Often, code is able to compile without this annotation. However, it's considered best practice to include it so other developers can easily see which methods are inherited and which are unique to the class. Additionally, telling the compiler this method is overridden from another source will prompt it to alert you if it doesn't actually see a method of that same signature. This provides yet another layer of error-catching and bug-prevention that makes Java so notoriously stable.
Interfaces are fixed. When you change an interface, you have to change every class implementing that interface.
Interfaces cannot be instantiated; that is, they cannot create objects. Therefore, they do not contain constructors either.
An interface can extend multiple other interfaces.
For more information, read the [Oracle documentation on Creating Interfaces.](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)