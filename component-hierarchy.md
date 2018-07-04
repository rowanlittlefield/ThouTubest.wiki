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

*VideoShowContainer & VideoShow
  * Route: /#videos/:videoId
  * State: videos[:id], users[:id]
  * Components: 
    * VideoList
      * State: videos, users
    * VideoListItem
      * State: videos[:id], users[:id]
    * CommentsList:
      * State: comments, users
    * CommentListItem:
      * State: comments[:id], users[:id]

![VideoShowDiagram](https://github.com/rowanlittlefield/aA_class_work/blob/master/VideoShowDiagram.png)

