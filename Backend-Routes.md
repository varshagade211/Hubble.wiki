
> Posts
> > * GET ALL POSTS: GET  /api/posts
> > * GET ALL POSTS OF CURRENT USER: GET  /api/posts/user/posts
> > * GET ALL POSTS BY USER ID: GET /api/posts/:userId/posts
> > * CREATE A POST: POST /api/posts/user/post
> > * EDIT A POST: PUT    /api/posts/user/post/:post_id
> > * DELETE A POST: DELETE /api/posts/user/post/:post_id

> Notes
> > * GET ALL NOTES: GET   /api/note/all
> > * GET ALL NOTES BY POST ID: GET    /api/posts/:post_id/notes
> > * CREATE A NOTE BY POST ID: POST   /api/post/:post_id1/notes
> > * UPDATE A NOTE: PUT    /api/note/:id
> > * DELETE A NOTE: DELETE /api/notes/:id

> Follows
> > * GET ALL FOLLOWING USERS: GET    /api/users/:id/followings
> > * GET ALL FOLLOWER USERS: GET    /api/users/:id/followers
> > * GET ALL USERS NOT BEING FOLLOWED: GET /api/users/:id/unfollowed
> > * CREATE A NEW FOLLOWING: PUT   /api/users/:id/followings/:newUserId
> > * DELETE A FOLLOWING: DELETE    /api/users/:id/followings/:removeUserId

> Likes
> > * GET ALL LIKED POSTS BY USER ID: GET    /api/users/:id/likes
> > * CREATE A NEW LIKE BY POST ID: PUT   /api/posts/:postId/like
> > * DELETE A LIKE BY POST ID: DELETE  /api/posts/:postId/like
