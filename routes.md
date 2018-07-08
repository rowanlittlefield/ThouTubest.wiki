# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints

### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### `users`
* `GET /api/users` -returns the user information of displayed comments, displayed video thumbnails and for the user search feature
* `POST /api/users` -sign up

### `videos`
* `GET /api/videos` -returns collection of videos for search and for thumbnails (filtered by `data`/`params`)
* `GET /api/videos/:id` - returns video with prefetched `comments` (bonus: and `likes`/`dislikes`)
* `POST /api/videos/` -creates a video
* `PATCH /api/videos/` -edits a video
* `DELETE /api/videos/:id` -removes a video

### `comments`
* `GET /api/comments` -returns relevant comments filtered by data and params (for fetching additional comments for a video)
* `POST /api/comments` -creates a comment
* `PATCH /api/comments` -edits a comment
* `DELETE /api/comments/:id` -removes a comment

### Bonus: `likes`
* `POST /api/likes` -like a video or comment (determined by incoming `data`/`params`)
* `DELETE /api/likes` -unlike a video or comment

### Bonus: `dislikes`
* (Same as `likes`) 
---------------------------

## Frontend Routes
* `/#/` -splash/'video index' page
* `/#/login` 
* `/#/signup`
* `/#/watch?v=:videoId` -video show
* `/#/videos/:videoId/edit` -update a video
* `/#/channel/:userId` -View user channel
* `/#/channel/:userId?view_as=subscriber` -user profile as shown to profile creator.  
* `/#/results?search_query={search text}` -video/channel (user) search results page
