## Backend Routes

> Posts
> > * GET ALL POSTS: GET  /api/posts
> > * GET ALL POSTS BY USER ID: GET  /api/user/:id/posts
> > * CREATE A POST: POST /api/posts
> > * EDIT A POST: PUT    /api/posts/:id
> > * DELETE A POST: DELETE /api/posts/:id

> Notes
> > * GET ALL NOTES BY POST ID: GET    /api/posts/:id/notes
> > * GET ALL NOTES BY USER ID: GET    /api/user/:id/notes
> > * CREATE A NOTE BY POST ID: POST   /api/posts/:id/notes
> > * EDIT A NOTE: PUT    /api/notes/:id
> > * DELETE A NOTE: DELETE /api/notes/:id

> Follows
> > * GET ALL FOLLOWING USER: GET    /api/user/:id/following
> > * GET ALL FOLLOWER USER: GET    /api/user/:id/follower
> > * CREATE A NEW FOLLOWING: POST   /api/user/:id/following
> > * DELETE A FOLLOWING: DELETE    /api/user/:id/following

> Likes
> > * GET ALL LIKED POSTS BY USER ID: GET    /api/like/:userId
> > * CREATE A NEW LIKE BY POST ID: POST   /api/posts/:id/likes
> > * DELETE A LIKE BY POST ID: DELETE.  /api/posts/:id/likes
