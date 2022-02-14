If any of these steps should fail, abort the release-cutting process.

1. For major or minor version releases, alert the current product owner that there will be a WordPress Edge Integration plugin release and gain their approval. Patch releases can be shipped as soon as Engineering is satisfied.

2. Confirm that all PRs intended for the release have been merged into the `main` branch.

3. On your local machine, move into the plugin's root directory and check out the `main` branch. Update the branch by using git pull to ensure it is up to date.

4. Fetch the tags from the remote repo: `git fetch --all --tags`

5. This plugin uses [semantic versioning](https://semver.org/#summary). Create your new tag locally using the format `major.minor.patch`, e.g. `git tag 1.0.0`.

6. Push the new tag to GitHub: `git push origin 1.0.0`.

7. Browse to Actions · pantheon-systems/pantheon-wordpress-edge-integrations where you can see a GitHub Actions workflow has kicked off. This will create a release automatically with the build files and source code attached.

7. After pushing a new tag, Github Actions will create a new release and tag containing the build files and source code.