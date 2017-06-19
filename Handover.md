# Handover

This document describes the steps required to migrate the current deployment to a new environment. It is recommended to follow the [Getting Started](Getting-Started) guide first.

## Database content

A dump of the database can be obtained from the current maintainers. This can be placed in `.docker/db` to keep the old indexed posts.

## Android

The API url in the app has to be changed to the new url. The app has to be redeployed with the new settings. The signing keys can be obtained from the current maintainers.

## Known Issues
See [Known Issues](Known-Issues).