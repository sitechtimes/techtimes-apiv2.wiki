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