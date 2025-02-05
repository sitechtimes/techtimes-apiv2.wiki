# articles
## `/articles` `[GET]`
handles fetching finished articles from the news site
### query parameters
- `category` [optional] **string** used to filter query to a specific category. if blank, get from all categories
- `limit` [optional] **number** of articles to fetch. if blank, try for 20 articles
- `sort` [optional] **string**, if it's `dateDes` then sort from old to new. any other value will sort from new to old
- `skip` [optional] **number** of articles to skip. this was supposed to be for pagination, but there is no pagination right now
### response
- `articles` **array of articles**
- `isMore` **boolean** indicating if there are more articles. also for pagination, but still unused
## `/articles/homepage` `[GET]`
### query parameters
- `category` [optional] **string** used to filter query to a specific category. if blank, get from all categories
- `position` [optional] **string** used to find articles of specific position. if blank, get from all positions
### response
- **array** of homepages, which are just articles..?

NOTE: frontend displays articles in whatever order the api sends. api sends in whatever order it pleases, so the position stuff doesn't work too well (it's weird and someone should fix it...)
## `/articles/:slug` `[GET]`
### the parameter
- `slug` **string** of article's slugged title
### response
- `200` **article** if article exists
- `404` if no article was found