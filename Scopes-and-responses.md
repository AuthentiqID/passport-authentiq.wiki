Authentiq adds the capability to request personal information like name, email, phone number, and address from the Authentiq ID app (iOS, Android). During authentication, and only after the user consents, this information will be shared by the Authentiq ID app.

Requesting specific information or "scopes" is done by modifying the scope parameter in the basic usage example.

Available scopes are: 
- `aq:name` for name, providing `:name`, `:first_name`, `:last_name` and additionally `:middle_name` will be available in `:extra`
- `email` providing `:email` and additionally `:email_verified` will be available in `:extra`
- `phone` providing `:phone` and additionally `:phone_type` and `:phone_number_verified` will be available in `:extra`
- `address` providing `:location` with the following format: 
```ruby
"location" => {
    "country" => "Country",
    "formatted" => "Street\nCity\nPostal Code\nState\nCountry",
    "locality" => "City",
    "postal_code" => "Postal Code",
    "state" => "State",
    "street_address" => "Street"
}
```
- `aq:location` providing `:geolocation` (geo coordinates and address from a reverse lookup) with the following format: 
```ruby
"geolocation" => {
    "accuracy" => 20.509,
    "address" => {
        "country" => "Geo country",
        "formatted" => "Geo street\nGeo city\nGeo postal_code\nGeo country",
        "locality" => "Geo city",
        "postal_code" => "Geo postal_code",
        "street_address" => "Geo street"
    },
    "altitude" => 0.0,
    "latitude" => 55.340157,
    "longitude" => -30.555491,
    "speed" => 0.0
}
```
- `aq:push` to request permission to sign in via Push Notifications in the Authentiq ID app

`:locale` and `:zoneinfo` will be available in `:extra` regardless of the requested scopes. The format of these strings is:
- `locale` providing `:locale` in the `language_territory` format
- `zoneinfo` providing `:zoneinfo` in the `Continent/City` format

Append `~r` to a scope to explicitly require it from the user.

Append `~s` to phone or email scope to explicitly require a verified (signed) scope.

The `~s` and `~r` can be combined to `~rs` to indicate that the scope is both required and should be / have been verified.

```javascript
    Authentiq
    logout

authenticated as user:

{
    "id": "user id",
    "displayName": "First Middle Last name",
    "name": {
        "familyName": "Last Name",
        "givenName": "First name",
        "middleName": "Middle name"
    },
    "_raw": "the raw json values as a (long) string",
    "_json": {
        "address": {
            "country": "declared country",
            "formatted": "formatted declared address",
            "locality": "declared city/locality",
            "postal_code": "declared postcode",
            "state": "declared state",
            "street_address": "declared address"
        },
        "aq:location": {
            "accuracy": accuracy,
            "address": {
                "country": "located country",
                "formatted": "formatted located address",
                "locality": "located city",
                "postal_code": "located postal code",
                "street_address": "located street address"
            },
            "altitude": alt,
            "latitude": lat,
            "longitude": lon,
            "speed": speed
        },
        "aud": [
            "cfdc2f14-cf6f-44b6-a8bb-59594d56c27d",
            "https://connect.authentiq.io/session/sessionid"
        ],
        "azp": "cfdc2f14-cf6f-44b6-a8bb-59594d56c27d",
        "email": "email@example.com",
        "email_verified": true or false,
        "exp": 1494889591,
        "family_name": "Last Name",
        "given_name": "First Name",
        "iat": 1494885991,
        "iss": "eFSRohyCreNT0jaDAubj_-y51LTjgBeYPHaA2kzQdUw",
        "jti": "sulkWujIC7rA2pNUVnwhJQ",
        "locale": "language_territory", #eg en_US
        "middle_name": "Middle",
        "name": "First Middle Last",
        "nbf": 1494885991,
        "phone_number": "+15417543010",
        "phone_number_verified": true or false,
        "phone_type": "mobile" or "landline",
        "scope": "aq:name email address phone aq:location",
        "sub": "c58f32b1-47a1-5582-a3d3-4fd9e586e8ea",
        "token": "id_token",
        "zoneinfo": "Continent/City" #eg Europe/Amsterdam
    }
}
```