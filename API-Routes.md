**Note:** All the responses will have `error: Boolean` and `message: string` properties.

1. `/api/shorten`: The route to shorten a long URL. <br />
   Method: `POST` <br />
   Content Type: `application/json` <br />
   Body Parameters:
   - `longURL` (`string`)(`required`): The URL to shorten.
   
   Response Type: `application/json` <br />
   Response Body Parameters:
   - `shortURL` (`string`): The shortened code which can be used as `pops.gq/:shortURL`

---  

2. `/api/shorten`: The route to get the URL a shortened code is linked to. Calling this will increment the `uses` for the shortcode. <br />
   Method: `GET` <br />
   Query Parameters:
   - `shortURL` (`string`)(`required`): The shortened code. Just the code, not with the domain.
   
   Response Type: `application/json` <br />
   Response Body Parameters:
   - `longURL` (`string`): The URL the shortened code was linked to.
   - `uses` (`number` or `integer`): The number of times the shortened code was used.

---

Shorten Example with REST Client (VSCode Extension)
```http
POST https://pops.gq/api/shorten
Content-Type: application/json

{
  "longURL": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
}
```

---

Get long URL from short code example with REST Client (VSCode Extension)
```http
GET https://pops.gq/api/shorten
  ?shortURL=9GEWWAFm
```