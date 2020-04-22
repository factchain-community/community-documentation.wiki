## Multi-party Transaction Guide
If you followed our [Simple Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide), you went through an easy example of setting up a FactChain Envelope, Two-factor digitally signing it, and using FactChain to help validate your copy of it's data against the BlockChain receipt.

There are likely cases where that use case is too rigid. Take, for example, you have a NDA agreement on a PDF, and you want to have a shared record [digitally] signed between both parties.  

Let's walk through how you would use the API to do this.

### Create the Envelope
First step is to create a FactChain Envelope to store everything that goes with this mult-party Transaction. 

    curl --location --request POST 'https://api.factchain.com/api/envelopes/' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "name": "NDA Agreement with Troy",
      "ownerAuthId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
      "clientData": "<stringified json stored on the blockchain permanently>",
      "blockchainClientData": "<stringified json stored on the blockchain permanently>",
      "contents": [
        {
          "name": "NDA Agreement with Troy",
          "clientData": "<stringified json stored on the blockchain permanently>",
          "blockchainClientData": "<stringified json stored on the blockchain permanently>",
          "fingerprint": "<sha 256 hash of the non-e-signed NDA PDF>",
          "writeToBlockchain": true,
          "signers": [
            "auth0|5e8b3f7f7d9c710ca6f0bc86",
            "auth0|5e8cc64dff9b0a0cab35821b"
          ]
        }
      ],
      "writeWhenComplete": true
    }'

### 