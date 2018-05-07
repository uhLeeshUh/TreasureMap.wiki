## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `users`
* `POST /api/users` - sign up a new user
* `GET /api/users/:id` - return user info to display article author username

### `articles`
* `POST /api/articles` - create a new article
* `GET /api/articles/:id` - show a specific article
* `PATCH /api/articles/:id` - update an article
* `DELETE /api/articles/:id` - destroy an article, available only to original author
* `GET /api/articles/:article_id/images` - get all images associated with the country/city's articles
* `GET /api/articles/:article_id/images/:image_id` - return primary image for article thumbnail (ie. primary_image: true, filtered by `/api/articles/images/show.json.jbuilder` view)

### `cities`
* `GET /api/cities/:id` - return specific city info
* `GET /api/cities/:city_id/articles` - return articles associated with a specific city
* `GET /api/cities` - return all city names to show on homepage in Atlas dropdown, limit 24

### `countries`
* `GET /api/countries/:id` - return specific country info
* `GET /api/countries` - return all country names to show on homepage in Atlas dropdown, limit 8

### `images`
* `POST /api/images/` - create a user uploaded image

## Frontend Routes
* `/` - homepage
* `/login` - sign in form
* `/signup` - sign up form
* `/all_destinations` - country & city index page
* `/cities/:id` - city article index page
* `/countries/:id` - country article index page
* `/articles/:id` - article show page
* `/articles/new` - new article form
* `/articles/:id/edit` - edit article form

