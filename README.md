# NetAigis OTP

Android OTP authenticator based on a FreeOTP+ fork, rebranded for NetAigis.

## Latest release

**NetAigis OTP 4.1.2** (version code 33)

Highlights since 4.0.0:

- Token alias, optional icon, and categories for organizing the list
- Settings and About with legal documents, licenses and in-app changelog
- Field help on Add/Edit token forms
- Screenshot protection on all screens when Screenshot mode is off; the mode can only be changed in Settings
- Configurable export folder for backups
- Optional password-encrypted export and import
- Settings import/export with format dropdown and Import/Export actions
- Shared surface styling for menus, dialogs, switches and text fields
- Landscape layout keeps content clear of side navigation
- About includes a Crowdin translation link; translations updated across supported languages

## Support

- [GitHub Sponsors](https://github.com/sponsors/net-aigis?metadata_project=NetAigis-OTP)
- [PayPal](https://www.paypal.com/ncp/payment/FL4HN96RNY5YQ)

## Packages

- Free: `de.wittmer.app.otp.free`
- Pro: `de.wittmer.app.otp` (default flavor)

Features are currently the same for Free and Pro.

## Build

```bash
./gradlew :app:assembleFreeDebug
./gradlew :app:assembleProDebug
```

APKs:

```text
app/build/outputs/apk/free/debug/otp-free-debug.apk
app/build/outputs/apk/pro/debug/otp-debug.apk
```

## Requirements

* Android 10+ (minSdk 29)

## Screenshots

<p>
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/001.png" alt="Token list" width="180" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/002.png" alt="OTP code shown" width="180" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/003.png" alt="Category filter" width="180" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/004.png" alt="Edit token" width="180" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/005.png" alt="Add token" width="180" />
</p>

## Build Dependencies

* Android SDK (minSDK 29)
* Android Studio

## Token list: Alias, icons and categories

- **Alias**: Optional display name in the token list (shown instead of the issuer). Does not affect OTP calculation. Included in search. Can be carried in key URI as query parameter `alias`.
- **Icon**: Optional built-in icon name (`iconKey`). Used when no custom token image is set. Can be carried in key URI as `icon` / `iconKey`.
- **Automatic thumbnail resolution** (no custom image): **Icon** → **Alias** → **Issuer**. First match wins.
- **Category**: Optional free-text group (e.g. Work / Personal) for organizing tokens. List filters: All, None (uncategorized), and each existing category. Stored in Room; currently not exported as a key-URI query parameter.

Example: keep issuer `Ourcloud`, set alias `Nextcloud` for the list title and Nextcloud icon; or set **Icon** explicitly when alias/issuer matching is not enough.

## Import Notes

### Encrypted backups

Backups can optionally be protected with a password during export and decrypted again during import. JSON and Key-URI exports are supported; unencrypted files remain supported as well.

### When importing from JSON.

* Both issuerExt and label are required, if missing the entry will be silently ignored
* secret is required and needs to be an array/list of unsigned char integer values
* tokenOrder is required, any tokens NOT listed will be silently ignored

## Heritage

Originally forked from [FreeOTP+](https://github.com/helloworld1/FreeOTPPlus) / FreeOTP (Red Hat).
See `COPYING` for license details.
