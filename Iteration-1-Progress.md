# Major Fixes/Updates
- Fixed endless glitch where popup.html would gatekeep authentication, but popup wouldn't appear if authenticated, by adding logic from background.js into popup.js.
- Created different tabs for each streaming platform (more to be added potentially), kick and youtube have no backend yet, just display dummy login buttons.
- **(Needs to be reworked)** Added a login button, every time you click off, it will reprompt a login even if you have already been authenticated, for obvious reasons the logic can be made so that if already authenticated, then it doesn't have to prompt login. In this case, we need to add a sign-out button.
- Added styling to make the app look cooler, made each tab based on the platform's respective logo.