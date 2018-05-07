# **Functional Component Hierarchy**
* Root
   * App
      * NavBar
      * MainPage 
      * Footer

**Note:** NavBar and Footer appear on every page, while all routed components render in MainPage area

# Wireframe Views
**Note:** General notes are in blue text and React components are in purple

## Home
* Frontend route: `/#/`
![Homepage](https://github.com/AliciaUnderhill/TreasureMap/blob/master/docs/images/homepage.png)

## NavBar: The Map
* 

## NavBar: Session Info

## NavBar: Search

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

