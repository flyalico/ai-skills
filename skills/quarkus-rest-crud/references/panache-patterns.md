# Panache Advanced Patterns

Reference for pagination, filtering, and entity relationships in Quarkus Panache.

---

## Pagination

Use `PanacheQuery` with `page()` to avoid loading all rows. Expose `page` and `size` as query
parameters with safe defaults.

```java
@GET
public List<{EntityName}> getAll(
        @QueryParam("page") @DefaultValue("0") int page,
        @QueryParam("size") @DefaultValue("20") int size) {
    return {EntityName}.findAll()
            .page(Page.of(page, size))
            .list();
}
```

Return the total count alongside results when the client needs it for UI pagination:

```java
@GET
public Response getAll(
        @QueryParam("page") @DefaultValue("0") int page,
        @QueryParam("size") @DefaultValue("20") int size) {
    PanacheQuery<{EntityName}> query = {EntityName}.findAll();
    query.page(Page.of(page, size));
    return Response.ok(query.list())
            .header("X-Total-Count", query.count())
            .build();
}
```

**Imports:**
```java
import io.quarkus.panache.common.Page;
import io.quarkus.hibernate.orm.panache.PanacheQuery;
import jakarta.ws.rs.DefaultValue;
import jakarta.ws.rs.QueryParam;
```

---

## Filtering

### Simple field match

Add a static finder on the entity — keeps query logic close to the data model.

```java
// On the entity
public static List<{EntityName}> findByName(String name) {
    return find("name", name).list();
}

// In the resource
@GET
@Path("/search")
public List<{EntityName}> search(@QueryParam("name") String name) {
    if (name == null || name.isBlank()) {
        return {EntityName}.listAll();
    }
    return {EntityName}.findByName(name);
}
```

### HQL query with multiple conditions

```java
public static List<{EntityName}> findActive(String name) {
    return find("name LIKE ?1 AND active = true", "%" + name + "%").list();
}
```

### Sorting

```java
import io.quarkus.panache.common.Sort;

{EntityName}.findAll(Sort.by("name").ascending()).list();
{EntityName}.findAll(Sort.by("createdAt").descending()).list();
```

### Combining pagination and filtering

```java
@GET
public List<{EntityName}> search(
        @QueryParam("name") String name,
        @QueryParam("page") @DefaultValue("0") int page,
        @QueryParam("size") @DefaultValue("20") int size) {
    PanacheQuery<{EntityName}> query = (name != null && !name.isBlank())
            ? {EntityName}.find("name LIKE ?1", "%" + name + "%")
            : {EntityName}.findAll();
    return query.page(Page.of(page, size)).list();
}
```

---

## Entity Relationships

### @ManyToOne (many entities → one parent)

```java
@Entity
public class Order extends PanacheEntity {
    public String reference;

    @ManyToOne
    @JoinColumn(name = "customer_id", nullable = false)
    public Customer customer;
}
```

Fetch orders by customer without loading all orders:

```java
public static List<Order> findByCustomer(Long customerId) {
    return find("customer.id", customerId).list();
}
```

### @OneToMany (one parent → many children)

Prefer lazy loading (`FetchType.LAZY`) — eager loading causes N+1 queries.

```java
@Entity
public class Customer extends PanacheEntity {
    public String name;

    @OneToMany(mappedBy = "customer", fetch = FetchType.LAZY,
               cascade = CascadeType.ALL, orphanRemoval = true)
    public List<Order> orders = new ArrayList<>();
}
```

**Important:** when serializing to JSON, annotate the lazy side with `@JsonIgnore` or use a DTO
to avoid infinite recursion and `LazyInitializationException`.

```java
import com.fasterxml.jackson.annotation.JsonIgnore;

@OneToMany(mappedBy = "customer", fetch = FetchType.LAZY)
@JsonIgnore
public List<Order> orders;
```

### @ManyToMany

```java
@Entity
public class Student extends PanacheEntity {
    public String name;

    @ManyToMany
    @JoinTable(name = "student_course",
               joinColumns = @JoinColumn(name = "student_id"),
               inverseJoinColumns = @JoinColumn(name = "course_id"))
    public List<Course> courses = new ArrayList<>();
}

@Entity
public class Course extends PanacheEntity {
    public String title;

    @ManyToMany(mappedBy = "courses")
    @JsonIgnore
    public List<Student> students;
}
```

### Avoiding N+1 with JOIN FETCH

When you must traverse a relationship in a list query, use a JOIN FETCH in HQL:

```java
public static List<Order> findAllWithCustomer() {
    return find("FROM Order o JOIN FETCH o.customer").list();
}
```

---

## Quick-reference: when to use each pattern

| Scenario | Pattern |
|---|---|
| Large tables | Pagination with `Page.of(page, size)` |
| Search by field | Static finder or HQL `find()` |
| Sorted list | `Sort.by("field").ascending()` |
| Many records to one parent | `@ManyToOne` + find by parent id |
| One parent with child list | `@OneToMany(fetch = LAZY)` + `@JsonIgnore` |
| Many-to-many | `@ManyToMany` + join table |
| Avoid N+1 | `JOIN FETCH` in HQL query |
