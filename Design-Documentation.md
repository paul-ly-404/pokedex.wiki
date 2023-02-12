### Extending functionality
To add, update, and delete pokemon cards to the grid we would need to add these endpoints to the grid controller

```
Add
Request type: POST
Request uri: /grid
Request body: {name, types, sprite, …}

Update
Request type: PUT/PATCH
Request uri: /grid/:id
Request body: {name, types, sprite, …}

Delete
Request type: DELETE
Request uri: /grid/:id
```

Notes: if we would like to handle different sets of grids in the future we would use the uri /grids/:id/grid/[:id]


To extend it where a user can store multiple decks we would add a deck controller with the following endpoints

```
Add
Request type: POST
Request uri: /deck
Request body: {pokemonIds}

Update
Request type: PUT/PATCH
Request uri: /deck/:id
Request body: {pokemonIds}

Delete
Request type: DELETE
Request uri: /deck/:id
```

Notes: userId would already be available after authentication from the backend


### Databases
For storing the grid data, because of how many fields there are and future proofing a relational DB such as Postgres would be ideal.

For storing the user decks, since it can change more often and requires speedy access, a noSQL db such as MongoDB is ideal.

We can use sharding to scale horizontally when data and traffic increases, or master slave replication for read intensive operations.

In between we can implement a cache layer to prevent unnecessary hits to the db. We can also have them expire (maybe looking up the average user session length) to either save space or for keeping the data fresh.

### Scaling images
We can host images anywhere on the cloud (eg. s3 buckets) and throw a cdn in front so it gets replicated to specific regions. We can also create a job that creates the exact resolutions of the images we need as well as apply a color palette to it to reduce its size.


### Metrics
We can capture user metrics by using tools such as pendo or mixpanel. Some important metrics can include: card added (successfully, error - deck full), card removed, deck saved.

We can also monitor resource usage, performance, and errors by using tools such as datadog or new relic to gauge the health of our apps.


### Scaling the app
We would need to load balance the app servers. If everyone is accessing the same grid we can use round robin. If users are accessing different grids we'd use session based.

Breaking down the application into smaller independent microservices will also allow us to scale horizontally when traffic increases.

Using docker or kubernetes containers to virtualize our app or services will help us easily scale and manage across multiple servers.

For things that need to be processed asynchronously, we can implement a job queue to prevent users from having to wait for the process to finish if it is not needed immediately.  Using a message queue or background jobs can accomplish this.


### Other considerations
* Throttling the requests would be ideal. We can also monitor how long each request takes to improve on its performance
* Use a UI component library to speed up development and look consistent throughout the app
* Use a CSS preprocessor like SASS to better organize the CSS
* Use a linter to keep code uniform across all developers
* As a team, agree on code syntaxes to reduce code review comments
