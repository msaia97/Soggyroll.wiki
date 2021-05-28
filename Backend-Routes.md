## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
```* GET /api/users - returns the user information and their queued shows or episodes
```* POST /api/users - sign up

### session
```* POST /api/session - log in
```* DELETE /api/session - log out

### shows
```* GET /api/shows - returns relevant shows
```* GET /api/show/:id - returns a show

### episodes
```* GET /api/episodes``` - returns relevant episodes
```* GET /api/episodes/:id``` - returns a episode

### queue
* GET /api/queue - returns relevant episodes or shows in the queue
* POST /api/queue - adds an episode or show to the queue
* DELETE /api/queue/:id - removes an episode from the queue

