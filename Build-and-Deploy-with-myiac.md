# Building and deploying services into GKE

This should be done with cloudbuild on merges to `master`

## GraphQL Server

### Build

```
myiac dockerBuild --project moneycol --app moneycolserver --buildPath ~/development/repos/moneycol/server --version 0.6.4 --commit b2e259
```

### Deploy

## Collections API

### Build

```
$ ./gradlew clean shadowjar
$ myiac dockerBuild --project moneycol --app collections-api --buildPath ~/development/repos/moneycol/collections --version 0.6.4 --commit b2e259
```

### Deploy
```
$ myiac deploy 
```

## Frontend

### Build

```
./myiac dockerBuild --project moneycol --app moneycolfrontend --buildPath ~/development/repos/moneycol/frontend --version 0.6.4 --commit b2e259
```
