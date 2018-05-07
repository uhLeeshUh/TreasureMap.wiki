# **Functional Component Hierarchy**
* Root
   * App
      * NavBar
      * MainPage 
      * Footer

**Note:** NavBar and Footer appear on every page, while all routed components render in MainPage

# Wireframe Views
**Note:** General notes are in blue text and React components are in purple

## Home
* Frontend route: `/#/`
![Homepage](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/homepage_new.png)

## NavBar: Map Dropdown
* Associated Redux State: `countries`, `cities`
* Components: 
   * `MapContainer` & `Map` (mapStateToProps limits mapped results based off of associated article_id counts)
      * `MapIndex` (`props`: `countries`, `cities`)
         * `CountriesIndex` (`props`: `countries`, limit of 8 passed to `CountriesIndexItem`)
            * `CountriesIndexItem` (`props`: `countries[:id]`)
         * `CitiesIndex` (`props`: `cities`, limit of 24 passed to `CitiesIndexItem`)
            * `CitiesIndexItem` (`props`: `cities[:id]`)

![the_treasure_map](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/the_map.png)

## NavBar: Search Dropdown
* Associated Redux State: `countries`, `cities`, & `articles`
* Components:
   * `SearchContainer` & `Search`
      * `SearchIndex` (`props`: `countries`, `cities`, & `articles`)
         * `SearchIndexItem` (`props`: either `countries[:id]`, `cities[:id]`, or `articles[:id]`)

**Note:** changed article "title" to article "name" so that all results can appear under key `name` in `SearchIndexItem`

![search_dropdown](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/search_dropdown.png)

## NavBar: User Dropdown
* Associated Redux State: `session`, `users`
* Components: 
   * `SessionDropdownContainer` & `SessionDropdown`
      * `SessionDropdownItem` (`props`: `session[:id]`, `users[:id]`)

![session_dropdown](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/session_dropdown.png)

## Signup/Login Forms
* Frontend Routes: `/#/signup` or `/#/login`
* Associated Redux State: `errors.login`
* Components:
   * `SignupUserContainer` & `SignupUser` or `LoginUserContainer` & `LoginUser` 
      * `SessionForm`, reused for signup & login
         * `props`: generalized `action` dispatch thunk to either signup or login user
         * Local component `state`: `username`, `password` & `image_url`

### Signup:
![signup](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/signup.png)

### Login:
![signin](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/signin.png)

## Add/Edit Article
* Frontend Routes: `/#/articles/new` or `/articles/:id/edit`
* Associated Redux State: `articles`, `images`, `session`, `users`, `errors.ArticleForm`
* Components:
   * `CreateArticleContainer` & `CreateArticle` or `EditArticleContainer` & `EditArticle`
      * `ArticleForm`, reused for add & edit 
         * `props`: `articles[:id]`, `images` in `article[:id].image_ids`, `users[sessions[:id]]`, generalized `action` dispatch thunk callback to either add or edit article
         * Local component `state`: `{articles: {name, description, location (turned into coordinates), body}, images: {article_id, image_url: [], primary_image: []}}` 
**Note:** an article can have many images when uploaded, so `this.state.images` will push into an array for `image_url` and `primary_image` boolean; submit event handler will iterate through arrays to parse individual image objects before sending as argument to thunk action

### Add Article Form:

![add_article_form](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/add_article_form.png)

### Edit Article Form:

![edit_article_form](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/edit_article_form.png)

## Destinations Show Page
* Frontend Route: `/#/all_destinations`
* Associated Redux State: `countries`, `cities`
* Components:
   * `DestinationsContainer` & `Map` (`Map` reused from Map Dropdown)
      * `CountriesIndex`, reused from Map Dropdown (`props`: `countries`, `cities`)
         * `CountriesIndexItem`, reused from Map Dropdown (`props`: `countries[:id]`)
            * `CitiesIndexItem`, reused from Map Dropdown (`props`: `cities[:id]`, pulled from `countries[:id].city_ids`)

**Note:** only difference between `DestinationsContainer` here and `MapContainer` in Map Dropdown is that `DestinationsContainer` does not limit the number of `countries` and `cities` results passed to `Map` in `mapStateToProps`

![destinations_index](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/destinations_index.png)

## Article Show Page
* Frontend Route: `/#/articles/:id`
* Associated Redux State: `articles`, `images`, `users`
* Components: 
   * `ArticleContainer` & `Article` (`props`: `articles[:id]`, `images` in `article[:id].image_ids`, & `users[articles[:id].author_id]` for author + `users` in `articles[:id].editing_user_ids` for editors)
      * `GoogleMaps` (`props`: `articles[:id].lat`, `articles[:id].lng`)

![article_show_page](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/article_show.png)

## Country Show Page
* Frontend Route: `/#/countries:id`
* Associated Redux State: `countries`, `cities`, `articles`, `images`
* Components:
   * `CountryDetailContainer` & `CountryDetail` (`props`: `countries[:id]` & count of articles in `countries[:id].city_ids` article_ids associations)
      * `ArticleThumbnailItem` (`props`: `articles[:id]` from associated articles in `countries[:id].city_ids`, `images[:id]` of first image in individual `articles[:id].image_ids` array for primary thumb image)
      * `GoogleMaps`, reused from Article Show Page (`props`: `lat` and `lng` keys from all articles in `countries[:id].city_ids` article_ids associations)

![country_show_page](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/country_show.png)

## City Show Page
* Frontend Route: `/#/cities/:id`
* Associated Redux State: `countries`, `cities`, `articles`, `images`
* Components: 
   * `CityDetailContainer` & `CityDetail` (`props`: `cities[:id]` & `countries[cities[:id].country_id]`)
      * `ArticleThumbnailItem`, reused from Country Show Page (`props`: `articles[:id]` from `cities[:id].article_ids`, `images[:id]` of first image in individual `articles[:id].image_ids` array for primary thumb image)
      * `GoogleMaps`, reused from Article Show Page (`props`: `lat` and `lng` keys from all articles in `cities[:id].article_ids`)


![city_show_page](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/city_show.png)


