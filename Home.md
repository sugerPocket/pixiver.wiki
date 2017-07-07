# PIXIV API
## Auth
- ### `GET https://oauth.secure.pixiv.net/auth/token`
  - Headers
    ```javascript
    {
      Content-Type: 'application/x-www-form-urlencoded'
    }
    ```
  - Body
    ```javascript
    {
      grant_type: 'password',
      client_id: 'bYGKuGVw91e0NMfPGp44euvGt59s',
      client_secret: 'HP3RmkgAmEGro0gn1x9ioawQE8WMfvLXDz3ZqxpK',
      username: 'your pixiv name',
      password: 'your pixiv password'
    }
    ```
## ranking
- ### `GET https://public-api.secure.pixiv.net/v1/ranking/:type`
  - Headers
   ```javascript
   {
     Authorization: `Bearer ${/* your access token */ accessToken}`,
     Referer: 'http://spapi.pixiv-app.net/',
     Host: 'public-api.secure.pixiv.net'
   }
   ```
  - params
    - type
      - all
      - illust
      - manga
      - ugoira
  - query
    ```javascript
    {
      mode,
      page: 1,
      per_page: to || 1,
      include_sanity_level: true,
      profile_image_sizes: 'px_50x50',
      include_stats: true,
      image_sizes: 'small,px_480mw,medium,large'
    }

