All events are expected to be dispatched on the `Document` object on any page on flattr.com.

### Identification

The extension should indicate that it is installed by using `sessionStorage` to set the key to _"extension"_ and the value to the extension's version string.

Furthermore, the extension should dispatch a _"flattr-installed"_ event when its content script gets loaded and a _"flattr-uninstalled"_ event when its content script gets unloaded.

### Authentication

#### Initiated by webpage

1. Webpage starts [Handshake](#handshake)
2. Extension dispatches _"flattr-authenticated"_ event
      - **boolean** authenticated

#### Initiated by extension

##### Manual

1. Extension opens [webpage](https://flattr.com/oauth/ext) in new tab when user clicks the _"Sign in"_ button
2. Webpage starts [Handshake](#handshake)
3. Extension closes tab

##### Automatic

1. Extension attempts to [submit flattrs](#request)
2. Server responds with status `401 Unauthorized`
3. Extension removes stored token

#### Handshake

1. Webpage dispatches _"flattr-trigger"_ event
    - **string** action (_"authentication"_)
2. Extension dispatches _"flattr-authenticate"_ event
    - **string** build – This is the build ID.
    - **string** id – This is the extension ID.
    - **string** version – This is the extension version.
3. Webpage dispatches _"flattr-token"_ event
    - **string** accessToken
    - **[Subscription](#subscription)** subscription
4. Extension stores the token and updates the subscription accordingly

### Subscription Change

#### Initiated by webpage

1. Webpage dispatches _"flattr-subscription"_ event
    - **[Subscription](#subscription)** subscription
2. Extension updates the subscription accordingly

#### Initiated by extension

1. Extension attempts to [submit Flattrs](#request)
2. Server responds with status `402 Payment Required`
3. Extension deactivates the currently active subscription

#### Subscription

- **boolean** active

### Flattr Submission

The extension should [submit flattrs](#request) as soon as it determines which URL to flattr and it should retry the submission in the case of any of the following network errors:
- 408 Request Timeout
- 409 Conflict
- 500 Internal Server Error
- 502 Bad Gateway
- 503 Service Unavailable
- 504 Gateway Time-out
- 525 SSL Handshake Failed
- 599 Network Connection Timeout Error

#### Request

API Endpoint: https://api.flattr.com/rest/v2/flattr/bulk

Method: `POST`

Headers:
```
Content-Type: application/json
Authorization: Bearer <token>
```

Body:
```js
[
  {
    "url": "<url>"
  },
  ...
]
```