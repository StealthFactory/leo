# Releasing Leo

The [Release workflow](workflows/release.yml) runs on tags that start with
`v`. GoReleaser builds signed and notarized macOS binaries for Apple Silicon
and Intel, publishes the archives and checksums on GitHub, and updates
`Casks/leo.rb` in the [Homebrew tap](https://github.com/StealthFactory/homebrew-leo).

## First-time setup

Add these as Actions repository secrets in `StealthFactory/leo`.

- `HOMEBREW_TAP_TOKEN`
- `MACOS_SIGN_P12`
- `MACOS_SIGN_PASSWORD`
- `MACOS_NOTARY_KEY`
- `MACOS_NOTARY_KEY_ID`
- `MACOS_NOTARY_ISSUER_ID`

Create a fine-grained GitHub token for `HOMEBREW_TAP_TOKEN`. Set
`StealthFactory` as the resource owner, select only `homebrew-leo`, and grant
the repository **Contents: Read and write** permission. Save the token as a
secret in the Leo repository.

The signing and notarization credentials require an Apple Developer Program
membership.

1. Create a **Developer ID Application** certificate in the Apple Developer
   portal. Import the `.cer` file into Keychain Access and export the
   certificate and private key as a password-protected `.p12`. Save the password
   as `MACOS_SIGN_PASSWORD`.
2. In App Store Connect, go to **Users and Access → Integrations → App Store
   Connect API** and create a team API key. Download the `.p8` file and save
   the key ID as `MACOS_NOTARY_KEY_ID` and the issuer ID as
   `MACOS_NOTARY_ISSUER_ID`. Apple only lets you download the key once.
3. Base64-encode the `.p12` file without line breaks and save the result as
   `MACOS_SIGN_P12`.

   ```sh
   base64 -i DeveloperIDApplication.p12 | tr -d '\n' | pbcopy
   ```

   Do the same for the `.p8` file and save the result as `MACOS_NOTARY_KEY`.

Keep the original keys, certificate, and password in a credential store. See
[GoReleaser's notarization docs](https://goreleaser.com/customization/sign/notarize/).

## Check and publish

Run the local checks and build unsigned test archives.

```sh
brew install goreleaser
make release-check
```

Tag the release commit and push the tag.

```sh
git tag -a vX.Y.Z -m "leo vX.Y.Z"
git push origin vX.Y.Z
```

For a stable release, the workflow audits and installs the published Homebrew
cask, runs a smoke test, and then removes the old formula if it's still in
the tap.
