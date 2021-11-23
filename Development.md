# Branches

**main** is used to deploy releases to Maven central.

Pushes to **develop** are deployed as SNAPSHOTS to Maven central.

# Releasing

Gitflow is used in the project with the [gitflow-maven-plugin](https://github.com/aleksandr-m/gitflow-maven-plugin).

To create a release simply execute

    mvn gitflow:release


