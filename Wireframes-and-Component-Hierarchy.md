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
![Homepage](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/homepage.png)

## NavBar: The Map
* Associated Redux State: `countries`, `cities`
* Components: 
   * `MapContainer` & `Map`
      * `MapIndex` (`props`: `countries`, `cities`)
         * `CountriesIndex` (`props`: `countries`, limit of 8 passed to `CountriesIndexItem`)
            * `CountriesIndexItem` (`props`: `countries[:id]`)
         * `CitiesIndex` (`props`: `cities`, limit of 24 passed to `CitiesIndexItem`)
            * `CitiesIndexItem` (`props`: `cities[:id]`)

![the_treasure_map](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/the_map.png)

## NavBar: User Dropdown
* Associated Redux State: `session`, `users`
* Components: 
   * `SessionDropdownContainer` & `SessionDropdown`
      * `SessionDropdownItem` (`props`: `session[:id]`, `users[:id]`)

![session_dropdown](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/session_dropdown.png)

## NavBar: Search Dropdown
* Associated Redux State: `countries`, `cities`, & `articles`
* Components:
   * `SearchContainer` & `Search`
      * `SearchIndex` (`props`: `countries`, `cities`, & `articles`)
         * `SearchIndexItem` (`props`: either `countries[:id]`, `cities[:id]`, or `articles[:id]`)

![search_dropdown](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/search_dropdown.png)

## Login/Signup

## Add/Edit Article

## Destinations Show Page

## Article Show Page

## City Show Page

## Country Show Page






## **Homepage:**
* ArticleContainer

## **City Page:**
* CityContainer
* ArticleIndexContainer
   * Thumbnail (passed props by ArticleIndex)

## **Country Page:**
* CountryContainer
* ArticleIndexContainer (reuse from City!)
   * Thumbnail (passed props by ArticleIndex)

## **Article Page:**
* ArticleContainer
   * Photo
   * Title
   * Body
   * (Bonus) Buttons
      * (Bonus) ButtonItem
   * (Bonus) Tags
      * (Bonus) TagItem
* MapContainer

## **New Article:**
* ArticleFormContainer

## **New User**
* NewUserFormContainer

## **Session Page:**
* SessionFormContainer

