The canvas/symfony api bundle is built to provide a reusable service in multiple symfony applications for the access of Canvas specific api's. 

To get started you need to generate an application specific API token, it's probably a good idea to have different tokens for each application in-case one gets compromised.
* https://community.canvaslms.com/docs/DOC-10806-4214724194

Their primary documentation portal can be found here: 
* https://canvas.instructure.com/doc/api/

## Initial Configuration/Set-Up:
```
composer require bridgewatercollege/canvas-api-bundle
```

Once installed you need to run "Symfony Migrate" and get the entities into the database. Make sure your database is configured before hand.

After the table's are created you can run the setup configuration command from your installed directory. Answer the prompted questions as they appear.
```
php bin/console canvas-api:create-canvas-configuration
```

