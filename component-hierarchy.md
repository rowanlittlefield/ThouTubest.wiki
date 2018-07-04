# **Component Hierarchy with Wireframes**
## Functional Component Hierarchy
* Root 
  * App
    * NavBar
    * Main Page 
## NavBar
* NavBar
  * SessionButtonsContainer & SessionButtons
    * State: session
  * SearchBarContainer and SearchBar
    * State: input
  * HamburgerButtonMenuContainer and HamburgerButton
    * State: isHidden

## Session 
* SessionFormContainer & SessionForm
  * Route /#/login and /#/signup
  * State: errors.login

![SessionDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/SessionDiagram.png)

## Videos
* VideosIndexContainer & VideosIndex
  * Route: /#/ (root)
  * State: videos, users
  * Components:
    *VideoIndexItem
      * State: videos[:id], users[:id]

![VideosIndexDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/VideosIndexDiagram.png)

