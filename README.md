# Anna app – launcher pages

Small pages that give the Apps Script app a proper home-screen icon and name.

- `anna/` – Anna's app. Setup link: `https://<user>.github.io/anna-app/anna/?k=<APP_KEY>`
- `szulo/` – parent view. Setup link: `https://<user>.github.io/anna-app/szulo/?p=<PARENT_KEY>`
- Add `&teszt=1` to either setup link for the test version.

On the first visit the page stores the key on that phone, removes it from the address bar
and shows how to add the page to the home screen. Later launches go straight to the app.
The keys are never stored in this repository.

If the Apps Script web app URL ever changes, edit `EXEC` in `anna/index.html` and `szulo/index.html`.
