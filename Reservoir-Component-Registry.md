# Reservoir Component Registry

A component registry should be built to provide serving of over the air (OTA) update packages for components of projects.

* As a consumer
    * Should be able to make use of the latest available packages for a given public component of a given public project
    * Should be able to verify installed OTA packages using publically available public keys and hashes
    * Each request to check for a new package version should be recorded as a session
    * Each download of a new OTA package should be recorded as a download

* As a free component author
    * Should be able to create one project consisting of infinite components and infinite packages
    * Limited number of user sessions and OTA downloads over some time period
    * Should be able to view analytics for user sessions and OTA downloads
    * Should be able to publish infinite new packages for each component

* As a paid component author
    * Should have usage limits increased/removed by pricing tier

## Example workflows:
### Consuming a Reservoir Component:
```dart
RunFromRegistry(
   project: "example-project",
   component: "counter-example",
   publicKey: "", //default to empty for no install time verification
   registryUrl: "", //default to hosted URL
   //Should also be able to override persistence after download
   //Should be able to specify initial package location in root asset bundle
)
```

### Publishing a Package for a Reservoir Component:
```bash
npx hydroc codepush --project=myProject.hydro.json --private-key=mypublishingkey.pem
```
Where `myProject.hydro.json` could be:
```json
{
    "project": "example-project",
    "components": [
        {
            "name": "counter-example",
            "chunks": [
                {
                    "type": "mountable",
                    "entryPoint": "ota/index.ts"
                }
            ]
        }
    ]
}
```
