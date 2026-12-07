
**GitHub Repository:** https://github.com/siamjshoishob1925-cloud/-Software-Engineering-And-Project-Management/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20

&nbsp;

# Spring Boot Cognitive Skills Assessment

Course: ICT-2208

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

---

## Q1. Framework Basics (Main Class)

**Errors**

1. The class has no `@SpringBootApplication` annotation. This annotation turns on component scanning, auto-configuration and bean configuration. Without it Spring does not know this is a Spring Boot app, so nothing is scanned and no embedded Tomcat server is created. The program starts, does nothing, and exits.
2. The import for `SpringApplication` is missing (`org.springframework.boot.SpringApplication`), so the code does not compile. The import for `SpringBootApplication` is also needed once the annotation is added.
3. `args` is not passed to `run()`. It still compiles, but command line arguments (for example `--server.port=9090`) are ignored.

**Fix**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Problems**

1. `OrderService` is marked with `@Repository`, but it is a service class. It should use `@Service`. `@Repository` is meant for the data access layer. It also adds exception translation, which a service does not need.
2. `OrderRepository` has no stereotype annotation at all. Component scanning only registers classes that have `@Component` or one of its specializations (`@Service`, `@Repository`, `@Controller`). So `OrderRepository` is never created as a bean.

Because of the second problem, `@Autowired` cannot find a bean of type `OrderRepository`. The application fails at startup with `UnsatisfiedDependencyException` caused by `NoSuchBeanDefinitionException`.

**Fix**

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

I also changed field injection to constructor injection. This is optional, but it is the recommended style. The imports for `List`, `ArrayList`, `Service` and `Repository` must be added too.

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException`.

**Why:** Spring creates the object first by calling the constructor. Only after that does it inject the `@Autowired` field. When the constructor runs `gateway.init()`, the field `gateway` is still `null`, so the call fails and the bean cannot be created.

**Fix 1: constructor injection**

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

The dependency is passed in as a parameter, so it already exists when the constructor body runs.

**Fix 2: lifecycle callback**

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

`@PostConstruct` runs after injection is finished, so `gateway` is no longer null.

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (it appears inside an `UnsatisfiedDependencyException` when the app starts).

**Cause:** `AlertService` asks for one `Notifier`, but there are two beans of that type, `EmailNotifier` and `SmsNotifier`. Spring cannot decide which one to inject.

**Fix 1: `@Primary`**

```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

`EmailNotifier` becomes the default choice whenever a `Notifier` is needed.

**Fix 2: `@Qualifier`**

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

The bean name is the class name with a lowercase first letter (`smsNotifier`). This fix picks one specific bean at the injection point.

---

## Q5. IoC: Bean Configuration

**What breaks IoC:** `ReportService` creates `AppConfig` with `new` and calls `dataSource()` by hand. In IoC, the container should create objects and give them to the classes that need them. Here the class builds its own dependency.

**Why it is a problem**

- Every call to `run()` creates a new `HikariDataSource` with its own connection pool. This wastes memory and database connections.
- The object is not managed by Spring, so it is not the singleton bean. Spring will not close it on shutdown, and it does not get configuration properties, lifecycle callbacks or proxies.
- The class is hard to test, because the `DataSource` cannot be replaced with a mock.

**Fix:** let Spring inject the bean that it already created from `AppConfig`.

```java
@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors**

1. There is no `@Id` on the `id` field. Every JPA entity needs a primary key. Hibernate fails at startup with "No identifier specified for entity".
2. There is a missing semicolon after `private String email`. This is a syntax error.
3. There is no `@GeneratedValue` on the id, so the database will not generate values automatically. Usually an auto-increment key is wanted.
4. The class has no getters and setters, so the data cannot be read or changed from outside (and Spring or Jackson will have trouble using it).
5. The imports for the JPA annotations are missing (`jakarta.persistence.*`; older versions use `javax.persistence.*`).

**Fix**

```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

(Q7 uses an `age` property, so an `age` field with its getter and setter is added to this entity there.)

---

## Q7. JPA: Repository

**Errors**

1. `StudentRepository` is declared as a class with `extends`. A Spring Data repository must be an **interface**. Spring creates the implementation at runtime, and a class cannot extend an interface this way.
2. `JpaRepository` needs two generic types: the entity and the type of its id. `JpaRepository<Student>` is wrong. It should be `JpaRepository<Student, Long>`.
3. `findByNameAndAge(String name)` has two properties in the method name (`Name` and `Age`) but only one parameter. A derived query needs one parameter for each property, in the same order.
4. The `Student` entity has no `age` property. Spring Data checks property names when it starts, so `findByNameAndAge` would fail with `PropertyReferenceException`. An `age` field has to be added to `Student`.
5. `@Repository` is not required on a Spring Data interface. Spring Boot detects it automatically. It does no harm, but it is not needed.

**Fix**

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

And in the entity:

```java
private int age;

public int getAge() { return age; }
public void setAge(int age) { this.age = age; }
```

---

## Q8. JDBC

**Two major problems**

1. **SQL injection (security).** The city value is added directly into the SQL string. If someone sends `' OR '1'='1`, the query returns every row. A worse input could change or delete data.
2. **Resources are never closed (resource management).** `Connection`, `Statement` and `ResultSet` are not closed. Each call leaks a database connection, and after enough calls the database runs out of connections. They are also not closed if an exception happens.

**Fix 1: PreparedStatement with try-with-resources**

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

The `?` placeholder sends the value as data, not as part of the SQL, so injection is not possible. Try-with-resources closes everything automatically.

**Fix 2: Spring's JdbcTemplate**

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?",
        String.class,
        city);
}
```

`JdbcTemplate` uses prepared statements and handles opening and closing connections by itself.

---

## Q9. REST API: Controller

**Errors**

1. The class uses `@Controller` instead of `@RestController`. With `@Controller`, the returned `User` object is treated as a view name, and Spring tries to find a template. The result is an error (or a 404/500) instead of JSON. `@RestController` is `@Controller` plus `@ResponseBody`, so the object is written as JSON.
2. `getUser(Long id)` has no `@PathVariable`. The `{id}` in the URL is not connected to the parameter. Spring treats `id` as a normal request parameter (`?id=5`), which is missing, so `id` is `null` for `GET /api/users/5`.
3. `create(User user)` has no `@RequestBody`. Spring does not read the JSON body and tries to fill the object from form parameters, so the `User` comes out with empty fields.
4. The POST method returns `200 OK` by default. For a created resource, `201 Created` is the better status.

**Fix**

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**

1. **Optional handling.** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist. The client gets a `500 Internal Server Error`, but the real problem is that the product was not found. It should return `404 Not Found`.
2. **HTTP method and URI convention.** Deleting is done with `POST /delete/{id}`. The action word is inside the URI, and POST is the wrong method. The correct form is `DELETE /api/products/{id}`. In REST, the URI names the resource and the HTTP method states the action.
3. **Response status codes and body.** The delete method returns the plain string `"deleted"` with `200 OK`. A successful delete normally returns `204 No Content` with no body. It should also return `404` when the product does not exist, because `deleteById` may do nothing or fail silently, depending on the version.

**Fix**

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

Another option for the `get` method is `orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND))`, or a global handler written with `@ControllerAdvice`.
