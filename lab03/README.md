# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Ponjat Chotibal_ |
| **Nickname** | _Tor_ |
| **Student ID** | _692115031_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

_`fetch` needs `await` twice because the first `await` waits for the server's HTTP response headers, and the second `await res.json()` waits to read and parse the response body into JSON data. While waiting for data, the page shows `"Loading menu…"`, and if the request fails, it displays an error message (`"Sorry, the menu could not be loaded (HTTP 500). Please try again later."`) in a red box._

## AI-use statement

_I used Gemini to help explain `async/await` concepts, debug errors, and review my implementation for the lab tasks._
