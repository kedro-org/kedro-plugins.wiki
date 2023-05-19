## Plugins 🔌 
[Kedro-Docker](https://github.com/kedro-org/kedro-plugins/tree/main/kedro-docker)

[Kedro-Airflow](https://github.com/kedro-org/kedro-plugins/tree/main/kedro-airflow)

[Kedro-Telemetry](https://github.com/kedro-org/kedro-plugins/tree/main/kedro-telemetry)

[Kedro-Datasets](https://github.com/kedro-org/kedro-plugins/tree/main/kedro-datasets)

## New release workflow 🚀 
> NOTE: Currently, the automatic release setup is not configured to deal with the release of multiple plugins at the same time. Please make sure to only release one plugin at a time.
1. Pick the latest stable commit from main.
2. Agree on a version number with the team.
3. Make sure the documentation is not out of date.
4. Create a new release branch named after the new version, e.g. `release/<plugin_name>/<version_number>`.
5. Ensure that `RELEASE.md` file is up to date
    * Make sure all the changes since the last release of the plugin have been added to the `<plugin-name>/RELEASE.md`
    * Rename the **"Upcoming Release"** headline to **"Release <version_number>"**. (Note: This is important for the release notes to be automatically generated)
6. Rename the old version to the new version everywhere it is mentioned.
7. Create a new Pull Request from the release branch to `main`.
8. Once approved by two reviewers, merge the pull request.
9. Check to see if the [GitHub Actions release workflow](https://github.com/kedro-org/kedro-plugins/actions/workflows/check-release.yml) was executed properly. 
    * There should be a [new GitHub release published](https://github.com/kedro-org/kedro-plugins/releases) for the plugin automatically.
    * The package should have been successfully published to PyPI. You can verify this by running the following command: `pip install kedro-<plugin>==<new-version>`
10. Let the team know that the release is done and reach out to the Kedro devrel team to announce it on the Kedro Slack!