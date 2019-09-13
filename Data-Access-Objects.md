A DAO provides an abstract layer between our application logic and our database.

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
```
import java.util.List;

public interface UserDao {
  public List<User> all()
}
```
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

    