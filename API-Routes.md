## Homepage
- GET `/api/home`

## My Kitchen
- GET `/api/mykitchen/<int:userId>`

## Recipes
- GET `/api/recipes`

## Individual Recipes
- GET `/api/recipes/<name>`

## Blog
- GET `/api/blog/<name>`

## Individual Blog Posts
- GET `/api/blog/<name>`

## Meal Pans
- GET `/api/plans/<name>`

## Individual Meal Plans
- GET `/api/plans/<name>`

## Comments
- GET `/api/recipes/<name>`
- POST `/api/recipes/<name>`
- PUT `/api/recipes/<name>`
- DELETE `/api/recipes/<name>`

## Search
- GET `/api/search`

## Settings
- GET `/api/settings/<int:userId>`
- PUT `/api/settings/<int:userId>/edit`