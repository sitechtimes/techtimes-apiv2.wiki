- you will need to have the sitechtimes repo next to this repo's folder for proper netlify deploying
- don't expect netlify to deploy itself with webhooks; deploying is handled locally

- the editor stages work like this:
  - `draft` only the person who wrote the article can see this. they can send it to the editors for review
  - `review` editors (and admins) review the article. they cannot edit it. they can send it back to the writer, or mark it as ready
  - `ready` admins review the article. they cannot edit it. they can send it back to the writer, or publish it