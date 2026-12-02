# Data model and contracts

## Entity-relationship diagram
Mermaid ER diagram or image link showing tables/collections, relationships, and cardinalities.

## Entities and constraints
Document key fields, data types, primary/foreign keys, unique constraints, and indexes that protect data integrity.

### Entity name
- **Key attributes:** Core columns and their types.
- **Constraints:** Required fields, unique values, cascade rules, or check constraints.

## API or route contracts
Every endpoint or server route before implementation.

### [HTTP method] /resource-path
- **Purpose:** What the operation does.
- **Access:** Public or required user role.
- **Request:** Path params, query params, and expected body fields.
- **Response (success):** HTTP status code and payload structure.

## Validation and error standards
Standard error response format and list the HTTP status codes used across the application (400, 401, 403, 404, 409, 422, 500).
