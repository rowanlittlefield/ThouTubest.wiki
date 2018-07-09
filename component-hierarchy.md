# **Component Hierarchy with Wireframes**
## Functional Component Hierarchy
* `Root` 
  * `App`
    * `NavBar`
    * `Main Page` 
## NavBar
* `NavBar`
  * Components
    * `SessionButtonsContainer` & `SessionButtons`
      * State: `session`
    * `SearchBarContainer` and `SearchBar`
      * State: `input`
    * `HamburgerButtonMenuContainer` and `HamburgerButton`
      * State: `isHidden`

## Session 
* `SessionFormContainer` & `SessionForm`
  * State: `errors.login`

![SessionDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/SessionDiagram.png)

## Videos
* `VideosIndexContainer` & `VideosIndex`
  * State: `videos`, `users`
  * Components:
    * `VideoIndexItem`
      * State: `videos[:id]`, `users[:id]`

![VideosIndexDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/VideosIndexDiagram.png)

* `VideoShowContainer` & `VideoShow`
  * State: `videos[:id]`, `users[:id]`
  * Components: 
    * `VideoList`
      * State: `videos`, `users`
    * `VideoListItem`
      * State: `videos[:id]`, `users[:id]`
    * `CommentsList`:
      * State: `comments`, `users`
    * `CommentListItem`:
      * State: `comments[:id]`, `users[:id]`

![VideoShowDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/VideoShowDiagram.png)

* `VideoFormContainer` & `VideoForm`
   * State: `errors.videoForm`

![VideoFormContainer](https://github.com/rowanlittlefield/aA_class_work/blob/master/VideoFormContainer.png)

## Search
* `SearchIndexContainer` & `SearchIndex`
  * State: `ui`
  * components
    * `SearchIndexItem`
    * State: none (will be made with separate ajax)
(located in navbar)

* SearchResults
  * State: `videos`, `users`
  * components
    * `VideoList`
      * `videos`, `users`
    * `VideoListItem`
      * `videos[:id]`, `users[:id]`

![SearchResultsDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/SearchQueryResultsDiagram.png)

## Users
* UsersShow
  * State: `videos`, `user`
  * components:
    * `VideosList`
       * State: `videos`, `users`
    * `VideoListItem`
      * State: `videos[:id]`, `users[:id]`
    
![UsersShow](https://github.com/rowanlittlefield/aA_class_work/blob/master/UsersShowDiagram.png)
