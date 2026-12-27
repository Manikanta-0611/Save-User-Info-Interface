# Save User Info

![Save, refresh, load · JavaScript + Storage](docs/cover.svg)

A small browser demo that shows how a name and age survive a page reload. **Save** writes a single record to local storage. **Load** reads it back and builds a greeting.

## Try it in a browser

From the repository root, run this with Python 3 to serve the page from a consistent local address.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory app
```

Open [localhost:8000](http://127.0.0.1:8000/) and try the following sequence.

1. Click **Load** before saving anything. A fresh browser profile shows *No data found.*
2. Enter `Asha` and `21`, then select **Save**.
3. Refresh the page and click **Load**. The greeting should still contain Asha’s name and age.
4. Save a different name and load again. The new record replaces the first.

## What gets stored?

[app/script.js](app/script.js) serializes the form values using `JSON.stringify` and stores the result under the key `userInfo`. Both input values are strings, including the age.

```json
{"name":"Asha","age":"21"}
```

`JSON.parse` converts the saved string back into an object. You can inspect or remove the entry in your browser’s **Local Storage** panel. Use sample values on a shared device.

The interface lives in [app/index.html](app/index.html). The separate `npm start` command runs [demo.js](app/demo.js), which only prints a console greeting.
