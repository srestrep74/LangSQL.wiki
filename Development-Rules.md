# Coding Standards

## Frontend: Vue with TypeScript

### 1. **File and Folder Structure**
- Organize components into:
  - `components/` for reusable UI components.
  - `views/` for page-level components.
  - `services/` for API and business logic.
  - `utils/` for utility functions.

### 2. **Component Naming**
- Use **PascalCase** for Vue component names (e.g., `UserProfile.vue`).
- Prefix reusable components with `Base` or `App` (e.g., `BaseButton.vue`, `AppHeader.vue`).

### 3. **TypeScript Best Practices**
- Always define types for props, state, and function arguments.
- Use **interfaces** or **types** for complex data structures.
- Avoid `any`; use explicit types or `unknown` if the type is uncertain.
- Use **enums** for fixed sets of values (e.g., status codes, roles).

### 4. **Vue Component Structure**
- Use `<script setup>` for Composition API.
- Define props with `defineProps` and TypeScript types.
- Use `ref` or `reactive` for state management.
- Avoid mutating props directly; use `emit` to notify parent components.

### 5. **Styling**
- Use **scoped styles** (`<style scoped>`) to avoid global CSS conflicts.
- Prefer **CSS classes** over inline styles.
- Use **Bootstrap** for consistent styling.

### 6. **API Communication**
- Use **axios** or `fetch` for API calls, wrapped in a service layer.
- Handle errors gracefully and provide user feedback.
- Use **async/await** for asynchronous operations.

### 7. **Testing**
- Use **Cypress** for end-to-end (E2E) testing.
- Mock API responses in tests using `cy.intercept()`.

### 8. **Linting and Formatting**
- Use **ESLint** with the **Airbnb JavaScript/TypeScript Style Guide**.
- Use **Prettier** for consistent code formatting.
- Run `eslint --fix` and `prettier --write` before committing.

---

## Backend: FastAPI

### 1. **File and Folder Structure**
- Use **snake_case** for naming files and folders (e.g., `user_router.py`, `database_utils.py`).
- Organize code into:
  - `routers/` for API endpoints.
  - `models/` for database models.
  - `services/` for business logic.
  - `schemas/` for Pydantic models.

### 2. **API Design**
- Follow RESTful conventions for endpoint naming (e.g., `/users`, `/users/{id}`).
- Group related endpoints under a single router (e.g., `user_router.py`).
- Use HTTP methods appropriately:
  - `GET` for retrieving data.
  - `POST` for creating resources.
  - `PUT`/`PATCH` for updating resources.
  - `DELETE` for deleting resources.

### 3. **Type Annotations**
- Use **Pydantic models** for request and response schemas.
- Annotate function arguments and return types.
- Avoid `Any`; prefer explicit types.

### 4. **Error Handling**
- Use FastAPI's `HTTPException` for error responses.
- Include error details in the response body (e.g., `{"detail": "User not found"}`).
- Log errors for debugging purposes.

### 5. **Database Interaction**
- Use **SQLAlchemy** for database operations.
- Keep database models separate from business logic.
- Use environment variables for sensitive data (e.g., database credentials).

### 6. **Dependency Injection**
- Use FastAPI's dependency injection system for shared resources (e.g., database sessions).
- Avoid hardcoding dependencies; inject them into routers or services.

### 7. **Testing**
- Write unit tests with **pytest**.
- Use **pytest-asyncio** for testing asynchronous code.
- Mock external dependencies (e.g., databases, APIs) in tests.

### 8. **Linting and Formatting**
- Use **autopep8** for code formatting.
- Use **flake8** for linting.
- Follow **PEP 8** guidelines for Python code.