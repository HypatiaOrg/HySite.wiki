Currently pinned at 8.2. VBsed on [issue 44](https://github.com/HypatiaOrg/HySite/issues/44)

To upgrade, we need to set the `featureCompatibilityVersion` appropriately. 

# Upgrade example: 8.0 to 8.2.3
 
We need to set `featureCompatibilityVersion` to 7.0-8.0 to upgrade to 8.1, 8.2, or 8.3 and perform some restarts. This allows us to gradually perform the upgrades.  Here is the documentation I used: https://www.mongodb.com/docs/upcoming/release-notes/8.2-upgrade-standalone/#std-label-8.2-upgrade-standalone.

I used MongoDB Compass to open the MongoDB shell (command-line interface). From there, I can get a set of system values on the running system.

The version that is running is given with:

```
> db.version()
< 8.0.17
```

The compatibility has been set since we started this database. We can see the compatibility version with: 
```
> db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})
< { featureCompatibilityVersion: { version: '7.0' }, ok: 1 }
```

To upgrade to 8.2, we must first set the compatibility version to 8.0, which matches the current version.

```
> db.adminCommand( { setFeatureCompatibilityVersion: "8.0", confirm: true } )
< { ok: 1 }
```

Then I need to restart the Docker container on the website.

```
cd HySite
docker compose restart mongo-db
```

Next, I will need to update the MongoDB version in the compose.yaml file. 


This is now up-to-date.

```
> db.version()
< 8.2.3
> db.adminCommand({getParameter: 1, featureCompatibilityVersion: 1})
< { featureCompatibilityVersion: { version: '8.2' }, ok: 1 } 
```

Also, we have pinned the server at the minor release version 8.2. From this, we understand that updates need to be applied manually. 
