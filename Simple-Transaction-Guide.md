## Create a quick and simple Transaction

The FactChain API has a lot of configurations for what can go into a FactChain Envelope and various implementations of how to sign it. For convenience there is an /api/envelopes/simple you can POST to with the following Curl command. (I will break it down below the code)

    curl --location --request POST 'https://api.factchain.com/api/envelopes/simple' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
      "name": "Example Envelope Name",
      "ownerAuthId": "<paste your AuthId in here>",
      "contentName": "Simple Content",
      "fingerprint": "<sha 256 hash of my example post>",
      "clientData": "<optional stringified json stored, but not on the blockchain permanently>",
      "blockchainClientData" : "<optional stringified json stored on the blockchain permanently>",
      "signer": "<paste your AuthId in here>",
      "notify": true,
      "wait": true
    }'

### Authorization
For the Authorization, FactChain uses Basic Authorization. In the request Headers, you need an Authorization header of a Base64 encoded string representing your username(applicationId) and password(secretKey) values, appended to the text "Basic " as follows:

`Basic <Base64 encoded applicationId and secretKey>`

https://learning.postman.com/docs/postman/sending-api-requests/authorization/#basic-auth
