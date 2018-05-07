## **Functional Component Hierarchy:**
* Root
* App
   * NavBar
      * SearchContainer
         * LocationSearchIndex
         * LocationItemIndex
      * AtlasDropdownContainer
         * AtlasDropdownItem
   * Mainpage
   * Footer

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

