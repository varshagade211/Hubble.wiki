
> Posts
> > * GET all posts----------------------/api/posts
> > * GET all posts of current user------/api/posts/user/posts
> > * GET all posts by user id-----------/api/posts/:userId/posts
> > * POST, create a post--------------/api/posts/user/post
> > * PUT edit a post------------------/api/posts/user/post/:post_id
> > * DELETE a post------------------/api/posts/user/post/:post_id

> Notes
> > * GET all notes--------------------/api/note/all
> > * GET all notes by post id----------/api/posts/:post_id/notes
> > * POST, create a note by post id---/api/post/:post_id1/notes
> > * PUT, update a note--------------/api/note/:id
> > * DELETE a note-------------------/api/notes/:id

> Follows
> > * GET all following users------------/api/users/:id/followings
> > * GET all follower users-------------/api/users/:id/followers
> > * GET all users not being followed--/api/users/:id/unfollowed
> > * PUT, create a new following------/api/users/:id/followings/:newUserId
> > * DELETE a following--------------/api/users/:id/followings/:removeUserId

> Likes
> > * GET ALL LIKED POSTS BY USER ID: GET    /api/users/:id/likes
> > * CREATE A NEW LIKE BY POST ID: PUT   /api/posts/:postId/like
> > * DELETE A LIKE BY POST ID: DELETE  /api/posts/:postId/like
