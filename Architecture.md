# Architectural Description
## Structure
The application is divided into a frontend and a backend, which are located in the client and server directories. The frontend is implemented in React and the backend in Node.js using Express. Both the frontend and backend are programmed using Typescript. The application follows a modular architecture, where the source code responsible for different tasks is divided into different subdirectories.

### Client directory structure
src/
- app/
  - hooks.ts (contains React hooks)
  - store.ts (Redux-store and middleware)
- components/ (UI components)
  - for example, pages, forms and categories that are visible in the user interface
- features/
  - apiSlise.ts (API calls)
  - createViewSlice.ts (Space management for managing new view)
  - drawerSlice.ts (drawer menu status: whether the menu is open or closed)
  - notificationSlice.ts (notification status and display logic)
- theme/
  - theme.ts (The theme used in the application's UI)
- utils/
  - contains shared utility functions used across the application

### Server directory structure
data/ (contains test data files)

src/
- database/ (database connection, SQL schema, mock data and database functions)
- filters/ (functions for creating and editing filters)
- routers/ (REST API endpoints)
- services/ (service layer for views and item filters)
- utils/ (contains shared utility functions used across the application)
- app.ts (Initializing Express application)
- config.ts (Contains application configuration)
- index.ts (Application entry point)

test-results/ (Playwright test results)

test/




## User Interface
The user interface has the following pages

General pages:
- Home page
- AI Insights

Modules:
- Inventory
- CRM

Pages under each module:
- Overview
- Manage Data
- Manage Views

## Application Logic
## Main functionalities of the application

### Create new category:
```mermaid
sequenceDiagram
  actor User
  participant AddCategoryForm as AddCategoryForm (React component)
  participant RTKQuery as useAddCategoryMutation (RTK Query)
  participant Router as /modules/:id/categories (Express Router)
  participant DatabaseHandler as DatabaseHandler (database_handler)
  participant DB as PostgreSQL (Aiven)

  User->>AddCategoryForm: fill "Category Name" & properties
  User->>AddCategoryForm: click "Create"

  AddCategoryForm->>AddCategoryForm: validateInputs()

  AddCategoryForm->>RTKQuery: addCategoryMutation({ name, module, itemShape })
  RTKQuery->>Router: POST /modules/:id/categories

  Router->>DatabaseHandler: createCategory(data)
  DatabaseHandler->>DB: INSERT INTO categories (name, module, itemShape, items[])
  DB-->>DatabaseHandler: Success (id generated)
  DatabaseHandler-->>Router: Created
  Router-->>RTKQuery: response OK
  RTKQuery-->>AddCategoryForm: unwrap() success

  AddCategoryForm->>AddCategoryForm: reset form + collapse panel

```
If category name is invalid:
```mermaid
sequenceDiagram
  actor User
  participant AddCategoryForm as AddCategoryForm (React component)


  User->>AddCategoryForm: fill "Category Name" & properties
  User->>AddCategoryForm: click "Create"

  AddCategoryForm->>AddCategoryForm: validateInputs()
  AddCategoryForm->>AddCategoryForm: setError("Please enter a valid category name")

```
### Add new item to category

```mermaid
sequenceDiagram
  actor User
  participant AddCategoryItemForm as AddCategoryItemForm (React component)
  participant RTKQuery as useAddItemMutation (RTK Query)
  participant Router as /modules/:id/categories/items (Express Router)
  participant DatabaseHandler as DatabaseHandler (database_handler)
  participant DB as PostgreSQL (Aiven)

  User->>AddCategoryItemForm: fill item data fields based on category itemShape
  User->>AddCategoryItemForm: click 'Add'

  AddCategoryItemForm->>AddCategoryItemForm: validateInputs() (check types based on itemShape)
  AddCategoryItemForm->>RTKQuery: addItemMutation({ item_data: { property1: "value", property2: 123, ... } })
  RTKQuery->>Router: POST /modules/:id/categories/items

  Router->>DatabaseHandler: AddItem(categoryId, item_data)
  DatabaseHandler->>DB: INSERT INTO items (category_id, item_data)
  DB-->>DatabaseHandler: Success
  DatabaseHandler-->>Router: Created
  Router-->>RTKQuery: response OK
  RTKQuery-->>AddCategoryItemForm: unwrap() success
  AddCategoryItemForm->>AddCategoryItemForm: reset form + close modal

```