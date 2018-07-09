# Sample State
```
{
   entities: {
       videos: {
          1: {
             id: 1, 
             title: "Shoebill documentary",
             description: "A documentary about the shoebill stork.",
             video_url: "http://cool_vids_storage.com/123",
             thumbnail_url: "http:/cool_thumbnail_storage.com/244"
             uploader_id: 23,
             views: 301
             comment_ids: [1, 2]
          },
          2: {
             id: 2,
             title: "Shark Week Highlights",
             thumbnail_url: "http:/cool_thumbnail_storage.com/234",
             uploader_id: 5,
             length: 502
          },
          3: {
             id: 3,
             title: "More Shark Week Highlights",
             thumbnail_url: "http:/cool_thumbnail_storage.com/345",
             uploader_id: 2,
             length: 236
          },
       },
       comments: {
          1: {
             id: 1,
             body: "Cool vid"
             user_id: 2,
             parent_comment_id: nil
          },
          2: {
             id: 2,
             body: "I concur"
             user_id: 5,
             parent_comment_id: 1
          },
       },
       users: {
          23: {
             id: 23,
             username: "CoolAnimalVids"
             image_url: "http://cool_image_storage.com/456",
             videoIds: [1, 4, 96]
          },
          5: {
             id: 5,
             username: "Timothy"
             image_url: "http://cool_image_storage.com/46",
             videoIds: [2]
          },
          2: {
             id: 2,
             username: "Seymour"
             image_url: "http://cool_image_storage.com/45",
             videoIds: [3]
          },
       },
   },
   ui: {
       currentVideoId: 1,
       errors: {
         login: ["Invalid credentials"]
         commentForm: ["Comment cannot be blank"]  
       },
       loading: true/false
   },
   
   session:  {
      currentUserId: 2
   }
}
```