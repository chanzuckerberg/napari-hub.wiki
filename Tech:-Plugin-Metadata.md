# High-level tech documentation: Plugin Metadata

* * *
Summary: This feature details how we fetch metadata for plugins from various data sources. After aggregating all the metadata we need for plugins in the backend codebase, we display this information on the plugin detail page, e.g. [https://www.napari-hub.org/plugins/{plugin}](https://www.napari-hub.org/plugins/%7Bplugin). See below for more details on type of metadata, the specific fields we pull, and how often this runs.

Check out the napari hub tech diagram for high-level architecture of our system: https://lucid.app/lucidchart/1ad7e89e-7265-4a04-b37b-135e7a57432c/edit?page=0_0&invitationId=inv_045b5080-5a15-4d03-90dd-f6c285fa7c66

Reminder: It may be a good idea to revisit this document in `January 2023`, to ensure it is up to date.

## PyPI Metadata

`pypi.py` contains the logic to get metadata through `PyPI` API for a given plugin and version.

For more information about `PyPI` Metadata, check out https://pypi.org/.

```
# Below are fields returned by PyPI for each plugin and version
name
summary
description
description_content_type
authors
license
python_version
operating_system
release_date
version
first_released
development_status
requirements
project_site
documentation
support
report_issues
twitter
code_repository
```

## GitHub Metadata

`github.py` contains the logic to get metadata through `GitHub` API. 

The following are fields included in GitHub Metadata 

* `citation`
* `license`
* `authors`, `visibility`, `conda`, `category`` are fetched from `.napari-hub/config.yml.`
* `description` is fetched from `.napari-hub/DESCRIPTION.md`

#### **_Note_**

* `project_urls` will be deprecated soon.
* We only look in `napari-hub` if we already do not have the metadata from `PyPI` metadata; we additionally check `.napari/config.yml` and `.napari/DESCRIPTION.md` 
* `.napari` is also going to be deprecated

## npe2-enabled Metadata & Manifest Files

For more information regarding this topic, check out https://napari.org/stable/plugins/manifest.html.

For more information regarding the `contributions` field, check out https://napari.org/stable/plugins/contributions.html.

In `S3`, each plugin generates the [`version]-manifest.json` file that could have the following fields, as some fields are optional.

```
# Below are fields of manifests for each plugin and version for .yml files on s3
name
display_name
schema_version
on_activate
on_deactivate
contributions
`# auto generated when we generate manifests for legacy plugins`
# see more: https://github.com/napari/npe2/blob/main/npe2/manifest/schema.py#L199
npe1_shim
```

## Fetching New Plugin Data (Cron Job)

In `model.py -> update_cache()` of the backend codebase, we update the following files on `S3`:

```
excluded_plugins.json
cache/public-plugins.json
cache/hidden-plugins.json
cache/index.json
cache/{plugin}/{version}.json
cache/{plugin}/{version}-manifest.json
```

`CloudWatch` event rule triggers the lambda update event every 5 minutes to refresh the cache in `S3` bucket. For more information, check out https://us-west-2.console.aws.amazon.com/cloudwatch/home#rules.

## S3 Data Storage

* `napari-hub-dev,` `napari-hub-staging`, and `napari-hub-prod` are our existing `S3` buckets used by application. Check out https://s3.console.aws.amazon.com/s3/home?region=us-west-2 for more information.
* `S3` buckets napari-hub-{env} are used to hold the files specified in the above section, and are the ground truth data sources that populate the napari hub website: https://www.napari-hub.org/.
* In `napari-hub-dev`, each dev-branch has its own subfolder at the top level, which contains the cache.
