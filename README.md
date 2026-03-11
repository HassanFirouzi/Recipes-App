# 🍳 Recipes App

## (CRUD + Filtering & Sorting)

A full-stack Recipe Management Application where users can create, read, update, and delete recipes.
The application also provides filtering, searching, and sorting features to easily find recipes.

This project was built to practice REST API design, React state management, and full-stack integration.

## 🚀 Features

- Create new recipes
- View all recipes
- View recipe details
- Update existing recipes
- Delete recipes
- Search recipes
- Sort recipes
- Filter recipes
- API data management with React Query
- Toast notifications for user feedback

## 🛠 Tech Stack

### Backend

- Node.js
- Express
- Cors
- Nodemon

### Frontend

- React
- React Router DOM
- TailwindCSS
- Axios
- @tanstack/react-query
- React Select
- Lucide React
- React Toastify

## Endpoints That Need to Be Defined on the Backend

- GET /api/recipes > Get all recipes

- Filtering and sorting can be done using query parameters sent to this endpoint

- Example: ?search=pasta&order=asc

- GET /api/recipes/:id > Get recipe details

- POST /api/recipes > Create a recipe

- Validate the format of the data received in the request body.

- PATCH /api/recipes/:id > tarifi güncelle

- Validate the format of the data received in the request body.

- DELETE /api/recipes/:id > Update a recipe

# Route Definition Methods

```js
// Objective: To define the API endpoints and the functions that will run when a request arrives.

// ----------------------------- 1. way-----------------------------------
// Defining endpoints individually
router.get("/api/recipes", getAllRecipes);
router.post("/api/recipes", createRecipe);
router.get("/api/recipes/:id", getOneRecipe);
router.patch("/api/recipes/:id", updateRecipe);
router.delete("/api/recipes/:id", deleteRecipe);

// ----------------------------- 2. way -----------------------------------
// Through router.route, we define request types that have the same endpoint in a single point.
router.route("/api/recipes").get(getAllRecipes).post(createRecipe);

router
  .route("/api/recipes/:id")
  .get(getOneRecipe)
  .patch(updateRecipe)
  .delete(deleteRecipe);
```

## 🖼️ Preview

![Screen Gif](Recipes.gif)

![Screen Gif](fs-recipe.gif)
