### Extending functionality
To add, update, and delete pokemon cards tothe grid we would need to add these endpoints to the grid controller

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
For storing the grid data, because of how many fields there are and future proofing I would recommend using a relational DB such as Postgres. 

For storing the user decks, since it can change more often and requires speedy access, I would recommend a noSQL db such as MongoDB. In between we can implement redis to cache recently read decks and have them expire efficiently one way by looking up the average user session times.


### Scaling images
We can host images anywhere on the cloud (eg. s3 buckets) and throw a cdn in front so it gets replicated to specific regions.


### Metrics
We can use pendo or mixpanel to capture user metrics. Some important metrics can include: card added (successfully, error - deck full), card removed, deck saved.

