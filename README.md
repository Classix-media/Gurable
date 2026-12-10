# Gurable benchmark

A single-page speed test for Gurable's editing engine. It checks whether a budget phone can handle 10 layers, blur, glow, gradients and large exports before the full app is built.

## Put it online (GitHub Pages)
1. Create a new public repository.
2. Upload `index.html` (and `README.md`) to the top level of the repository.
3. Go to Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute or two your link appears: `https://YOURNAME.github.io/REPONAME/`

## Run it
1. Open the link in Chrome on the phone you want to test.
2. Close other apps, keep the screen on, and tap **Run benchmark**.
3. When it finishes, tap **Copy results** and paste them to Claude.

If the browser restarts during the 4000 px export, reopen the page. It will show where the run stopped.

Results from a phone are what count. Nothing here has been timed on a real phone yet.

## Version 2: stress test and reload test
- **Run stress test** adds big layers (2000 px, then 4000 px) one at a time until the phone slows below 24 fps or runs out of graphics memory. It reports how many layers stayed smooth. The 600 MB "planning line" is our estimate of what a 4 GB phone can safely hold. It is a guess, not a measured limit.
- **Test save and reload** saves 20 MB to the browser, reloads the page, and checks the data came back intact. This is how the app's auto-save will work.
- If the browser restarts during the stress test, reopen the page. The last result it saved is shown.
