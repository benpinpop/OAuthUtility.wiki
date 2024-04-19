# Basic Installation and Usage

To install OAuthUtility, retrieve the latest [release from the GitHub page.](https://github.com/benpinpop/OAuthUtility/releases), then choose your preferred file type. (.luau or .rbxm) 

## RBXM Model 

Download the model, and insert it into studio. You can then require the module with the following code:

```lua
local OAuthUtility = require(pathHere.OAuthUtility)
```

To generate a simple header, we can call the following code:

```lua
local newAuth = OAuthUtility.new({
    consumerKey = "consumerKey",
    consumerSecret = "consumerSecret",
    signatureMethod = "HMAC-SHA256",
    requestType = "GET",
    requestUrl = "https://www.google.com/",
})

-- overrideNonce = FDRMnsTvyF1 and overrideTimestamp = 1462028997
print(newAuth:generateHeader("FDRMnsTvyF1",1462028997))

--OUTPUT: "OAuth oauth_consumer_key=consumerKey,oauth_nonce=FDRMnsTvyF1,oauth_signature=08J2SOdsoIktspyvNDzJaJDvBpo43avWqgp7TR3hWDE%3D,oauth_signature_method=HMAC-SHA256,oauth_timestamp=1462028997,oauth_token=accessToken,oauth_version=1.0"
```

## Pure Luau 

Unzip the folder, and place OAuthUtility and the dependencies within your workspace. You can then require OAuthUtility with the following code:

```lua
local OAuthUtility = require("OAuthUtility")
```

You can generate a header using the code provided from the RBXM Model.

# Index

- [API](https://github.com/benpinpop/OAuthUtility/wiki/API)
- [Signature Method Considerations](https://github.com/benpinpop/OAuthUtility/wiki/Signature-Method-Considerations)

