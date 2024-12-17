# Step

1. Login npm

```
npm login
```

2. Confirm login status
```
npm whoami
```

It's correct if the login username is displayed.

3. Update the version in package.json

````
"name": "@checkpicks/checkpicks-rpc-ts",
"version": "1.0.1", // update
````

4. Publish a scoped package with public access
```
npm publish --access public
```
