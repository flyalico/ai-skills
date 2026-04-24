---
name: quarkus-rest-crud
description: Generate complete Quarkus REST CRUD boilerplate for a given entity. Use this skill whenever the user asks to create a CRUD, REST API, resource class, or endpoints in Quarkus — even if they don't say "CRUD" explicitly. Triggers on: "create a CRUD for X", "I need a REST for X", "generate endpoints for X", "create a Quarkus resource for X", "implement CRUD operations in Quarkus", "make a REST API for entity X". Produces: Panache entity, JAX-RS resource with all 5 endpoints, application.properties snippet, and Maven dependencies. Always use this skill when the user mentions Quarkus + entity + any CRUD/REST/endpoint intent.
---

# Quarkus REST CRUD Generator

This skill generates production-ready Quarkus REST CRUD code for a given entity, following
Panache Active Record pattern and JAX-RS best practices.

## Language

Detect the language of the user's request and respond entirely in that language (including
explanations, warnings, and notes). The generated code and comments remain in English.

## Gathering Requirements

Before generating code, verify you have:

| Requirement | If missing |
|---|---|
| Entity name | Ask the user |
| Entity fields | Use `id` (auto), `name`, `description` — tell the user you did so |
| Database | Default to PostgreSQL — mention it |

Do not ask multiple questions at once. If only the entity name is missing, ask only for that.
Once you have a name, proceed — do not wait for fields confirmation if the user seems in a hurry.

## Output Structure

Always produce all four sections in this order:

1. Entity class
2. Resource class
3. `application.properties` snippet
4. Maven dependencies

---

## 1. Entity Class

Use the **Panache Active Record** pattern (`extends PanacheEntity`). The `id` field is inherited —
never redeclare it. All other fields are public (Panache handles accessors at bytecode level).

```java
package com.example;

import io.quarkus.hibernate.orm.panache.PanacheEntity;
import jakarta.persistence.Entity;
// Add @Column, @NotBlank, etc. only if the user requested validation

@Entity
public class {EntityName} extends PanacheEntity {

    public String name;
    public String description;
    // Add user-requested fields here
}
```

**Field mapping rules:**
- `String` for text; `LocalDate`/`LocalDateTime` for dates; `BigDecimal` for money
- Add `@Column(nullable = false)` only when the user explicitly marks a field as required
- Do not add Lombok — Quarkus Panache doesn't need it

---

## 2. Resource Class

Five endpoints are mandatory. Never omit any of them.

```java
package com.example;

import jakarta.transaction.Transactional;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import java.util.List;

@Path("/{entity-path}")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class {EntityName}Resource {

    // GET all
    @GET
    public List<{EntityName}> getAll() {
        return {EntityName}.listAll();
    }

    // GET by id — 404 if not found
    @GET
    @Path("/{id}")
    public Response getById(@PathParam("id") Long id) {
        {EntityName} entity = {EntityName}.findById(id);
        if (entity == null) {
            return Response.status(Response.Status.NOT_FOUND).build();
        }
        return Response.ok(entity).build();
    }

    // POST — returns 201 Created with the persisted entity
    @POST
    @Transactional
    public Response create({EntityName} entity) {
        entity.persist();
        return Response.status(Response.Status.CREATED).entity(entity).build();
    }

    // PUT — @Transactional required; 404 if not found
    @PUT
    @Path("/{id}")
    @Transactional
    public Response update(@PathParam("id") Long id, {EntityName} updated) {
        {EntityName} entity = {EntityName}.findById(id);
        if (entity == null) {
            return Response.status(Response.Status.NOT_FOUND).build();
        }
        entity.name = updated.name;
        entity.description = updated.description;
        // copy other fields here
        return Response.ok(entity).build();
    }

    // DELETE — @Transactional required; 404 if not found; 204 on success
    @DELETE
    @Path("/{id}")
    @Transactional
    public Response delete(@PathParam("id") Long id) {
        boolean deleted = {EntityName}.deleteById(id);
        if (!deleted) {
            return Response.status(Response.Status.NOT_FOUND).build();
        }
        return Response.noContent().build();
    }
}
```

**Critical rules — never violate:**
- `@Transactional` on **PUT** and **DELETE** (missing it causes `TransactionRequiredException` at runtime)
- **POST** must return `201 Created`, not `200 OK`
- **GET by id** must return `404` when not found, not `null` or `200` with empty body
- **DELETE** returns `204 No Content` on success, `404` when not found

---

## 3. application.properties

```properties
# --- DataSource ---
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=postgres
quarkus.datasource.password=postgres
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/{db_name}

# --- Hibernate ---
# Use 'drop-and-create' only in development; switch to 'update' or 'none' in production
quarkus.hibernate-orm.database.generation=update
quarkus.hibernate-orm.log.sql=false
```

Replace `{db_name}` with the actual database name. Remind the user to change credentials and
generation strategy before going to production.

---

## 4. Maven Dependencies

```xml
<!-- REST (reactive) + JSON serialization -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-reactive-jackson</artifactId>
</dependency>

<!-- Panache ORM -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm-panache</artifactId>
</dependency>

<!-- PostgreSQL JDBC driver -->
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

If the user mentions a different database, swap `quarkus-jdbc-postgresql` for the matching
`quarkus-jdbc-{db}` artifact and update `quarkus.datasource.db-kind` accordingly.

---

## Checklist (verify before presenting output)

- [ ] All 5 endpoints present
- [ ] POST returns 201
- [ ] GET by id returns 404 when not found
- [ ] DELETE returns 404 when not found, 204 on success
- [ ] PUT has `@Transactional`
- [ ] DELETE has `@Transactional`
- [ ] `application.properties` db-kind matches the JDBC dependency
- [ ] Entity does not redeclare `id`
- [ ] Default fields explained to user if none were specified

---

## After Generating

Always close with a brief note (in the user's language) covering:

1. How to run: `./mvnw quarkus:dev`
2. Which property to change before production (`database.generation`)
3. An invitation to add validation (`@NotBlank`, Hibernate Validator) or pagination (`Page`) if needed

---

## Advanced Patterns

For pagination, filtering, and entity relationships, see
[references/panache-patterns.md](references/panache-patterns.md).
