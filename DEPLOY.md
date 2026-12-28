# Deploy CineMatch on Vercel

1. Extract this ZIP. Create a GitHub repository and upload the contents of this folder, including index.html, data, and assets.
2. In Vercel choose Add New > Project and import the repository.
3. Select Other as Framework Preset. Leave Build Command empty and set Output Directory to . (the project root).
4. Click Deploy. Open the generated .vercel.app URL.

The app runs in the browser. Three.js is loaded from jsDelivr and needs an internet connection. Python utilities are not needed for the deployed site.

If posters are missing, the included data may reference files that were never downloaded. Run the original project's poster downloader locally with your TMDB key, then update data/movies.json and assets in your repository. Keep keys out of GitHub.

This package includes 39 title placeholders for missing poster files. To replace them, use the original ZIP’s TMDB downloader and upload the updated JSON and poster assets.

Genre fix: replace cinema.js in your GitHub repository and commit. Vercel will redeploy automatically if connected to GitHub.
