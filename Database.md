MongoDB
3 collections: 
* directMessage
* group
* userInfo

### Post method (using postman) example
http://localhost:3000/api/directMessage

Body (Json):
`{`

  `"users": [`

    `{`

      `"id": "google-oauth2|000000000000000000000",`

      `"username": "user1",`

      `"url": "http://example.com/user1"`

    `},`

    `{`

      `"id": "google-oauth2|000000000000000000000",`

      `"username": "user2",`

      `"url": "http://example.com/user2"`

    `}`

  `]`

`}`

### Get method (using postman) example
http://localhost:3000/api/directMessage?userID=google-oauth2|000000000000000000000

Hopefully this get method still works, may have been updated since last time?