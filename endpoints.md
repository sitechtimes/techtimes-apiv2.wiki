# articles
## `/articles` [GET]
handles fetching finished articles from the news site
### query parameters
- `category` [optional] **string** used to filter query to a specific category. if blank, get from all categories
- `limit` [optional] **number** of articles to fetch. if blank, try for 20 articles
- `sort` [optional] **string**, if it's `dateDes` then sort from old to new. any other value will sort from new to old
- `skip` [optional] **number** of articles to skip. this was supposed to be for pagination, but there is no pagination right now
### response
- `articles` **array of articles**
- `isMore` **boolean** indicating if there are more articles. also for pagination, but still unused
## `/articles/homepage` [GET]
### query parameters
- `category` [optional] **string** used to filter query to a specific category. if blank, get from all categories
- `position` [optional] **string** used to find articles of specific position. if blank, get from all positions
### response
- **array** of homepages, which are just articles..?

NOTE: frontend displays articles in whatever order the api sends. api sends in whatever order it pleases, so the position stuff doesn't work too well (it's weird and someone should fix it...)
## `/articles/:slug` [GET]
### the parameter
- `slug` **string** of article's slugged title
### response
- **article** if article exists
- `404` if no article was found


***


# auth
note: if on the cms's `nuxt-3` branch, you should use the `20-uncookie-the-auth` backend branch.
the old version uses cookie 🍪 auth, the new version uses uncookied 🍤 auth (JWTs)
the below notes are for the old version, but i don't think much changes

## `/auth/signup` [POST]
handles signup... doesn't handle email verification though.
### body
- `name` can't be empty
- `email` must be a valid email
- `password` length must be between 8 and 24 characters. password gets trimmed
### response
- `200` if all is well
- `409` if user already exists
- `500` if the server is on fire oh great heavens

## `/auth/signin` [POST]
handles signin...
### body
- `email` must be a valid email
- `password` trimmed, can't be empty
### response
- `200` if all is well
  - sends **user** object with select fields removed. `token` field is added, containing JWT
  - sets cookies to same JWT with id, email, and role (expires in 6h)
- `401` if no user with email found / bad password

## `/auth/logout` [POST]
handles unsignin, better known as logging out
### body
- nothing
### response
- `204` no content

## `/auth/verify` [POST]
handles getting a new token for email verification

normally, this will be called after redirection from the signup/signin page
### parameters
- needs valid JWT in authorization header
  - cms gets JWT by aggressively signing in after signing up, so that's fine
- `newToken` **boolean**
  - if true, try to get a new token. if false, but this is the user's first time, get a new token anyway.
  - if false, just send the amount of time left in the emailing cooldown in seconds. used for setting cd on reload
### response
- `401` if no JWT or no user with JWT's email
- `200` if user is already verified
  - `verified` **boolean** always true
- `201` if things are good
  - if no new email was sent:
    - `message` **string** with value `"check in"`
    - `time` **number** with how long the cooldown is in seconds
  - if a new email was sent:
    - `message` **string** with value `"verify email"`
    - `time` **number** with how long the cooldown is in seconds
    - email contains link with JWT. JWT is just user's email, signed (20m)
- `429` if new token was requested but user is on email cooldown
    - `message` **string** with value `"email machine on cooldown"`
    - `time` **number** with how long the cooldown is in seconds

## `/auth/verify/:token` [GET]
handles verifying after clicking link in email

### parameters
- `token` the token in the email

### response
- `401` if no JWT, no user with token, or bad token (expired?)
- `500` if the server's .env is missing `JWT_KEY`
- `200` if all goes well, response is same as `/auth/signin`'s. user will also be verified! woohoo!

# cms
handles the article editing part
most of the endpoints here need the user to be signed in and verified, returning `401` unauthorized if not (this `401` won't be explicitly listed below)
## `/cms/` [GET]
gets the user's drafts (including the ones that don't have the literal "draft" status)
### parameters
- needs an authorization header. that's it
### response
- `200` an array of the user's drafts
- `401` if bad token

## `/cms/` [POST]
creates a new article
### body
- needs an authorization header. that's it
### response
- `201` the freshly created draft
- `401` if bad token

## `/cms/review` [GET]
gets articles in the "review" stage
**user must be an editor or admin**
### body
- needs an authorization header. that's it
### response
- `200` an array of articles in the "review" stage
- `401` unauthorized if user doesn't have proper role

## `/cms/ready` [GET]
gets articles in the "ready" stage
**user must be an admin**
### body
- needs an authorization header. that's it
### response
- `200` an array of articles in the "ready" stage
- `401` unauthorized if user doesn't have proper role

## `/cms/categories` [GET]
gets possible categories
### body
- nothing. not even an authorization header; no auth for this endpoint
### response
- `200` an array of category titles

## `/cms/force-publish` [POST]
manually deploys a new website
**user must be an admin**
### body
- needs an authorization header. that's it
### response
- `200` when deploying starts
- `500` if something breaks

## `/cms/:id` [GET]
gets an article by id
**if the user is a "writer", they will only be able to view their own articles**
### body
- authorization header
### response
- `404` if draft not found
- `401` if the user is illegally trying to view someone else's article
- `200` the draft

## `/cms/:id/` [PUT]
updates an article by id
**if the user is a "writer", they will only be able to view their own articles**
### body
- authorization header
### response
- `404` if draft not found
- `401` if the user is illegally trying to view someone else's article
- `200` the draft

## `/cms/:id/` [DELETE]
deletes an article by id
### body
- authorization header
### response
- `404` if draft not found
- `401` if the user is illegally trying to delete someone else's article
- `204` success

## `/cms/:id/publish` [POST]
publishes an article by id, **user must be an admin**
**if the user is a "writer", they will only be able to view their own articles**
### body
- authorization header
### response
- `404` if draft or author not found
- `500` if the mongodb connection fails

# user
handles user stuff (🤯) 
all need an authorization header and will return `401` if not authorized
## `/cms/` [GET]
returns all non-admin users **user must be an admin**
### parameters
- needs an authorization header
### response
- `200` an array of the users

## `/cms/:id` [GET]
returns all non-admin users **user must be an admin**
### parameters
- needs an authorization header
### response
- `404` if article not found
- `200` an array of the users

## `/cms/:id` [PUT]
allows user and admin to change profile picture, as well as admin to change a role
### parameters
- needs an authorization header
### response
- `404` if article not found
- `401` if trying to change someone elses stuff (for non-admins) OR if trying to change ones own role
- `200` success

## `/cms/:id` [DELETE]
allows admin to delete a user
### parameters
- needs an authorization header
### response
- `401` if unauthorized
- `204` success

# games
wow did you know we make games :video_game: i didn't know

## `/games/crosswords` [POST]
creates crosswords
### parameters
- needs an authorization header
### body
- `title` can't be empty (str)
- `gridSize` can't be empty (int)
- `data` can't be empty 
  - in the format [
     [ a, s, d ],
     [ a, s, d ]
   ]
- `clues` can't be empty
  - number is what word (int)
  - clue is the actual clue (str)
  - direction is enum ( "Across" or "Vertical" )
### response
- `201` if created ( also returns crossword )
- `401` if bad token ( yo chahco relogin boi )
- `500` if failed to create crossword or any error

## `/games/crosswords` [GET]
gets most recent crossword
### parameters
- literally nothing
### response
- `200` if found crossword ( also returns crossword )
- `404` if crossword no found
- `500` yeah the server fried

## `/games/crosswords/review` [GET]
gets crosswords for ready to review **user needs to be either editor or admin**
### parameters
- needs an authorization header
### response
- `200` if found and returns all crosswords ready for review
  - or returns empty list if nothing found
- `401` if bad token

## `/games/crosswords/update-status/:id` [PATCH]
wow update status
### parameters
- needs an authorization header
- needs id of crossword
### body
- `status` [required for editors/admins only] either "draft" or "published" 
### response
- `200` if status change success and returns new crossword
  - writers changes it to either "draft" or "review"
  - editors/admins can change to either "draft" "published"
- `400` if invalid status change
- `401` if bad token
- `403` invalid perms to change crossword status ( eg. editor tries to edit other editor's crossword )
- `404` no crossword found

## `/games/crosswords/update-data/:id` [PATCH]
wow data update
### parameters 
- needs an authorization header
  - only writers can update their own crosswords and no one else ( not even editors or admins )
- needs id of crossword
### body
**provide at least one of the fields**
- `gridSize` [optional] same format as `/games/crosswords` [POST]
- `data` [optional] same format as `/games/crosswords` [POST]
- `clues` [optional] same format as `/games/crosswords` [POST]
### response
- `200` if success and returns crossword
- `400` if body doesn't contain anything
- `401` if bad token
- `403` invalid perms to change crossword data ( eg. editor tries to edit other editor's crossword )
- `404` if crossword not found

## `/games/crosswords/delete/:id` [DELETE]
wow nuke this crossword :exploding_head::exploding_head::exploding_head::exploding_head:
### parameters
- needs an authorization header
- id of crossword
### response
- `204` wow it deleted
- `401` if bad token
- `403` invalid perms to delete ( eg. editor tries to delete other editor's crossword )
- `404` if crossword not found


