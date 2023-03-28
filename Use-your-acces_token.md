You have two different options to set you `acces_token` in the `Microsoft Graph`-Collection before you can play around with the Graph-Api:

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

