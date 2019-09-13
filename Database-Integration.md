Dependencies (Gradle):
```
compile group: 'org.postgresql', name: 'postgresql', version: '42.2.1'
compile group: 'org.sql2o', name: 'sql2o', version: '1.6.0'
```
[sql2o](https://www.sql2o.org/) will allow us to write to and query our database.

Rewrite our src/test/java/models/ToDoTest.java:
```
package models;
import dao.Sql2oToDoDao;
import models.ToDo;
import org.sql2o.*;
import org.junit.*;
import static org.junit.Assert.*;

public class Sql2oToDoDaoTest {

    private Sql2oToDoDao todoDao; // not created yet
    private Connection conn; //must be sql2o class conn

    @Before
    public void setUp() throws Exception {
        String connectionString = "jdbc:postgresql://localhost:5432/toDoList"; //connection to local psql db
        Sql2o sql2o = new Sql2o(connectionString, "student", ""); // the sql2o object
        todoDao = new Sql2oToDoDao(sql2o); // we haven't created this class yet,  but it will take the sql2o object as an argument
        conn = sql2o.open(); // opens the sql2o connection object
    }

    @Test
    public void addingAToDoSetsId() throws Exception {
        ToDo todo = new ToDo ("Walk the cat"); // create a new instance
        int originalTaskId = todo.getId(); // the id as set when instantiated (0)
        todoDao.add(todo); // call the add method of the ToDoDao class, which will insert it into the db
        assertNotEquals(originalTaskId, todo.getId()); // checks that the new id is a different object?
    }

    @Test
    public void existingToDosCanBeFoundById() throws Exception {
        ToDo todo = new ToDo ("mow the lawn");
        todoDao.add(todo);
        ToDo foundToDo = todoDao.find(todo.getId()); //retrieve ToDo
        assertEquals(todo, foundToDo); //this is where the override equals comes into play - the object aren't the same, but we have overridden what equals evaluates
    }

    @After
    public void tearDown() throws Exception {
        String sql = "TRUNCATE todo CASCADE;";
        conn.createQuery(sql).executeUpdate(); // delete all data from tables
        sql = "ALTER SEQUENCE todo_id_seq RESTART WITH 1;";
        conn.createQuery(sql).executeUpdate(); // restart our primary key at 1
        conn.close();
    }
}
```



