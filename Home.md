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

* Interface methods can only be and are by default abstract and public. They don't have method bodies, only the method signature. 
* Interface attributes can only be and are by default public, static and final.
* They can't have constructors or create objects.
* A class must implement all methods of an interface, unless the class is declared as abstract.
* On implementation of an interface, you must override all of its methods (@Override annotation).

Interfaces are commonly likened to "contracts" that the developer "signs". Because whenever a class implements an interface it is obligated to include every method outlined in the interface. If it does not, the class won't even compile. Therefore, implementing an interface is like signing a contract saying you promise this class will contain every method listed in the interface.

(https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)