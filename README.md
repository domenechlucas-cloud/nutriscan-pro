# NutriScan Pro

Installable iPhone web app with photo-based meal estimates, a local meal diary,
water tracking, and a daily calorie goal. The Gemini API key stays on the
server and is never included in the browser code.

[Deploy this app to Render](https://render.com/deploy?repo=https://github.com/domenechlucas-cloud/nutriscan-pro)

## Run locally

Requires Node.js 20 or later:

```sh
GEMINI_API_KEY=your-key npm start
```

Open `http://localhost:3000`. The app shell works without the key, but photo
analysis returns a configuration error until `GEMINI_API_KEY` is set. Do not
put the key in `public/index.html` or commit it to source control.

## Deploy on Render

1. Open the **Deploy this app to Render** link above and sign in to Render.
2. Connect your GitHub account and select the private `nutriscan-pro` repository.
3. Add `GEMINI_API_KEY` as a secret environment variable when prompted.
4. Deploy and open the HTTPS URL Render provides in Safari.
5. In Safari, tap **Share** and then **Add to Home Screen**.

The app must be online for Gemini analysis. The diary, goal, and water values
are stored locally in the browser on that device.

## Notes

The installed version uses a streamlined implementation of the main flows in
the supplied HTML: scanning, meal logging, water tracking, and calorie goals.
Nutri-Score, ingredient quantities, and nutrient values are AI estimates and
are not medical advice.
