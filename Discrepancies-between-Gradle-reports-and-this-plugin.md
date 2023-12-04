This plugin might report different data to what Gradle logs at the end of a build.

### Number of tasks

Gradle log (console or Gradle Scan) filters out [lifecycle tasks](https://docs.gradle.org/current/userguide/more_about_tasks.html#sec:lifecycle_tasks), while `measure-builds` plugin doesn't.

### Build time

`measure-builds` plugin uses `BuildStartedTime` internal service to determine the start of the build, the same as Gradle. The end of the build though is defined by [FlowAction](https://docs.gradle.org/current/userguide/dataflow_actions.html) and might be slightly different from what Gradle uses. The discrepancy is minor.

