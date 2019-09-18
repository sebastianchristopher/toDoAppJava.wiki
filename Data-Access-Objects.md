A DAO provides an abstract layer between our application logic and our database.
An object or interface that provides access to data within a database or persistence storage. It simplifies database access operations through method calls.

The participants within the DAO patter are as follows:

* Model Object/Value Object - Simple object/class containing the get/set methods
* DAO interface - Defines the standard operations to be performed on the Model Object
* DAO concrete class - Implements the above interface. This is responsible for getting data from the data source


**Model Object**

```
public class User {
  
  private int id;
  private String name;

  public int getId(){
    return id;
  }
  
  public void setId(int id){
    this.id = id;
  }
  
  public String getName(){
    return name;
  }
  
  public void setName(String name){
    this.name = name;
  }
}
```

**DAO Interface **
```
import java.util.List;

public interface UserDao {
  public List<User> all()
}
```

**DAO Concrete Class**
```
import java.util.List;
import java.util.ArrayList;

public class UserDaoImplementation implements UserDao {
  
  @Overridess
  public List<User> all(){
    // e.g. recordset = conn.Query("SELECT * FROM Users;");
    // return recordset.asList();
    }
  }
}
```

    