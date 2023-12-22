# Metrics

The easiest way to see the up-to-date and complete list of metrics collected by the plugin is to visit [ToAppsInfraPayload](https://github.com/Automattic/measure-builds-gradle-plugin/blob/main/measure-builds/src/main/java/com/automattic/android/measure/networking/ToAppsInfraPayload.kt) file.

## Metrics format

### Metadata and metrics

Metrics and metadata uploaded to Apps Metrics are built in a specific format:

`<project>-<metric_key>`

e.g.

- `woocommerce-build-status`
- `tumblr-configure-on-demand`

### Executed tasks

Data about tasks execution has a slightly different format:

`<project>-task-<name_of_the_task>`

e.g.

- `woocommerce-task-:WooCommerce:preWasabiDebugBuild`

## How does the plugin calculate configuration phase duration?

Please refer to the description and code of this PR: https://github.com/Automattic/measure-builds-gradle-plugin/pull/27


