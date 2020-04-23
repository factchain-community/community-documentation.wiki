## Create a quick and simple Transaction

The FactChain API has a lot of configurations for what can go into a FactChain Envelope and various implementations of how to sign it. For convenience there is an /api/envelopes/simple you can POST to with the following Curl command. (I will break down some of the important parameters below the code.)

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

`Basic <Base64 encoded "$applicationId:$secretKey">`

https://learning.postman.com/docs/postman/sending-api-requests/authorization/#basic-auth

### OwnerAuthId
This is the AuthId of the owner of the Envelope. In this simple example, that would be you. 

### Fingerprint
This is the unique fingerprint(sha 256 hash) of the content you wish to have digitally signed.

(GenuSign uses a handy utility library https://github.com/indutny/hash.js) 
(TSN uses a built-in function https://www.php.net/manual/en/function.hash.php)

### Client data
This can be used to store any optional metadata about this transaction in FactChain. This will not be written to the BlockChain.

### Blockchain Client data
This can be used to store any optional metadata about this transaction on the Blockchain. This will be publicly visible, so if you wish to keep that information verifiable, yet private you should either hash it in with your content, or you can hash it in this field. 

### Signer AuthId
This field stores the identifier for the user that will be notified to sign on their FactChain Pen. In this simple example, it should be you. (same as owner)

### More configurability
* We have put another guide together with a more in-depth example using some of the configurations to show multiple signers digitally signing a PDF. [https://github.com/factchain-community/community-documentation/wiki/Multi-Party-Transaction-Guide](https://github.com/factchain-community/community-documentation/wiki/Multi-Party-Transaction-Guide)
* You can find more information on this API endpoint [here](https://app.swaggerhub.com/apis/MikeFC/factchain-rest_api/1.0#/Envelope%20Management/createSimpleEnvelopeUsingPOST)