# HTML 

* GET / StaticPagesController#root

# API Endpoints 

## users
> * POST /api/users -sign up 
> * GET /api/users - returns the user information 

## session 
> * POST /api/session -log in 
> * DELETE /api/session -log out

## upvote 
> * POST /api/response/:response_id/upvote -upvote an answer 
> * DELETE /api/response/:response_id/upvote - remove upvote 

## questions
> * GET /api/question - returns questions (filtered by data/params)
> * GET /api/question/:id - returns chirp
> * POST /api/question - creates a question
> * PATCH /api/question/:id - edit a question
> * DELETE /api/question/:id - remove a question