# brapkit.app

The files served at https://brapkit.app so iPhone and Android trust the Brapkit app with saved passwords
(Password AutoFill, iCloud Keychain, 1Password, Google Password Manager).

- `.well-known/apple-app-site-association`: `webcredentials` for Team 6A92RUSQ9Z, bundle com.trailguyproducts.garage.
  The app lists `webcredentials:brapkit.app` and `webcredentials:www.brapkit.app` in app.json `ios.associatedDomains`
  (store builds from 1.2.1 on; Expo Go and older builds can't use it).
- `.well-known/assetlinks.json`: the Android app's signing keys. Today only the EAS upload key; add Google Play's
  **app signing key** SHA-256 (Play Console › Test and release › App integrity › App signing) before the Play release.
- `index.html`: a one-screen page so the domain isn't blank.

Apple fetches the file through its own CDN when the app is installed or updated, so changes reach phones only on the
next install/update. Check with: `curl -sI https://brapkit.app/.well-known/apple-app-site-association` (200, no redirect).
