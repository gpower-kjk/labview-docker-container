# labview-docker-container
GPower LabVIEW windows docker container

## Validate and publish

1. Run **Test Windows Docker Runner** from the repository’s Actions tab. The Windows x64 self-hosted runner needs the `docker` label, Docker in Windows container mode, Docker Compose, and GitHub CLI for tagged releases.
2. Run **Build and Release LabVIEW Container** manually. The default run builds the image and checks that LabVIEWCLI can start LabVIEW headlessly. The startup check runs MassCompile on an empty directory.
3. To verify that Actions can publish to GHCR, enable **Push the tested image to GHCR under its build tag** when starting the build. This publishes `ghcr.io/<owner>/<repository>:build-<run-id>-<attempt>`. **Test GHCR Login** checks credentials only. If login succeeds and the push is denied for an existing package, grant this repository **Write** under the package’s **Manage Actions access** settings.
4. Once the build and push work, push a new version tag such as `v1.2.3` on the commit with the workflow changes. The workflow publishes that image tag and creates a GitHub Release. The highest stable release also gets the `latest` image tag.
