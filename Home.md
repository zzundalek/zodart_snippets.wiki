Welcome to the ZodArt Snippets wiki!

# Release steps

* Create a branch named `release/v<version>` e.g. `release/v0.3.0`
* Update `CHANGELOG.md`
* Update version in `package.json`
* Test the extension using launch in VS Code
* Create PR named `release/v<version>` e.g. `release/v0.3.0` and merge to `main` branch (**don't delete the release branch yet**)
* Pull main and create a signed tag e.g. `git tag -s v0.3.0 -m "Release version 0.3.0"`
* Push the signed release tag: `git push origin v0.3.0`
* Package the app using `vsce package`
* Manually deploy the package to the [VS marketplace](https://marketplace.visualstudio.com/manage/publishers/mergepanic)
* Create a PR from **the release branch** to `develop` named `v<version> to develop` e.g. `v0.3.0 to develop` and merge
* Check the deployed extension by installing it in VS Code
* Delete the release branch
