You have two different options to set you `acces_token` in the `Microsoft Graph`-Collection:

### 1:
You can set this as your `Pre-request Script` and replace `<your acces_token>` with your `acces_token`:
```jsa
acces_token = "<your acces_token>"

pm.request.addHeader({
    key: "Authorisation",
    value: "Bearer " + acces_token
});
```

### 2:
or you set the Authorisation Type to `Bearer Token`
and paste your `acces_token` in the token-text-box.

![postman](https://user-images.githubusercontent.com/80584154/228253012-3dd3ac41-28b4-4ee5-9e95-d76aaafce901.jpeg)

## Play around and have fun :)
Now you can just play around with the Graph-Api.

A few things to note:
- with the current setup you can only use requests that are in the `Delegated` folder.
- Requests that need a higher/other permission than your scope is, WILL throw an error.
- When changing the scope of your `acces_token`, you must complete the Authorisation code flow from the complete beginning (means you have to create another `acces_code` with the msAuthHelper).

The required permissions for each request can be found in the [Documentation](https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-1.0) in the corresponding Article.

The docs are also a good resource to learn more about the API.
