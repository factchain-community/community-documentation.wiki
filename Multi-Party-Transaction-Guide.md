## Multi-party Transaction Guide
If you followed our [Simple Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide), you went through an easy example of setting up a FactChain Envelope, Two-factor digitally signing it, and using FactChain to help validate your copy of it's data against the BlockChain receipt.

There are more likely cases where that use case is too rigid. Take, for example, you have a NDA agreement on a PDF, and you want to have a shared record [digitally] signed between both parties.
* You will want to control when notifications are sent to the customer's FactChain Pen to sign.
* You will want a record of each digital signature.
* you will want more than one signer.
* you will also want to manage your own e-signing.
* etc

Let's walk through how you would use the API to do something like this.
1. First, we will create a FactChain envelope to store everything in. 
2. Second, we will add a record of the original Fingerprint of the document to the Envelope.
3. Next, we will have Troy both E-sign and D-sign (digitally sign with the FactChain Pen)
4. Then, we will E-sign and D-sign our copy of the NDA.
5. Then, we will cement the cryptographic evidence of this transaction to the Blockchain.
6. Finally, we will validate our copy of the NDA with both signatures on it against the Blockchain to ensure we have the correct NDA PDF File.

### 1. Create the Envelope
First step is to create a FactChain Envelope to store everything that goes with this mult-party Transaction.

    curl --location --request POST 'https://api.factchain.com/api/envelopes/' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "name": "NDA Agreement with Troy",
      "ownerAuthId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
      "clientData": "<stringified json stored on the blockchain permanently>",
      "blockchainClientData": "<stringified json stored on the blockchain permanently>",
      "contents": [],
      "writeWhenComplete": false
    }'

At any point you can `GET /API/envelopes/{envelopedId}` to retrieve any information about it. 

    {
        "id": 615,
        "createdAt": 1587569851000,
        "name": "NDA Agreement with Troy",
        "description": null,
        "ownerAuthId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
        "clientData": "<stringified json stored on the blockchain permanently>",
        "blockchainClientData": "<stringified json stored on the blockchain permanently>",
        "writeWhenComplete": false,
        "locked": false,
        "blockchainId": null,
        "blockchainNetwork": null,
        "contents": [],
        "gasUsed": null,
        "gasPrice": null
    }

### 2. Add a record of the original Fingerprint of the document to the Envelope.

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/615' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "contents": [
        {
           "name": "NDA Agreement with Troy",
          "clientData": "<stringified json stored on the blockchain permanently>",
          "blockchainClientData": "<stringified json stored on the blockchain permanently>",
          "fingerprint": "<sha 256 hash of the non-e-signed NDA PDF>",
          "writeToBlockchain": true,
          "signers": []
        }
      ]
    }'

### 3. Have Troy both E-sign and D-sign the NDA
So let's assume your Application sent Troy an email letting him know there is an NDA Agreement he needs to both:
* E-sign (draw his signature on the PDF in the correct spot)
* as well as Digitally-sign (using the FactChain Pen) to add cryptographic verifiability. 

Assume your software has taken care of aiding him in E-signing his PDF in your application. You now have a copy of the original PDF **WITH** an image of his signature on it. This PDF has a new Fingerprint. Let's add it to the Envelope and have Troy sign it. 

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/615' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "contents": [
        {
          "name": "NDA PDF E-signed by Troy",
          "clientData": "<stringified json stored on the blockchain permanently>",
          "blockchainClientData": "<stringified json stored on the blockchain permanently>",
          "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
          "writeToBlockchain": true,
          "signers": [
            "auth0|5e8cc64dff9b0a0cab35821b"
          ]
        }
      ]
    }'

Ok now we need him to digitally sign that content. Let's notify Troy's FactChain Pen for him to Digitally Sign.

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8cc64dff9b0a0cab35821b/578' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "notify": true,
      "notificationText": "Troy, please digitally sign your copy of this NDA.",
      "wait": true
    }'

This will give Troy 20 seconds to digitally sign on his FactChain Pen. If he takes longer, it will time out, and you can POST again.

The Response will show this.

    {
        "envelopeId": 615,
        "contentId": 578,
        "challenge": null,
        "waitResponse": {
            "result": "SUCCESS",
            "signedContentId": 560
        }
    }

And now when you `GET /api/envelopes/615` you will see under contents

        {
            "id": 578,
            "createdAt": 1587568221000,
            "name": "NDA PDF E-signed by Troy",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
            "writeToBlockchain": true,
            "signedContents": [
                {
                    "id": 560,
                    "authId": "auth0|5e8cc64dff9b0a0cab35821b",
                    "signedAt": 1587568372000
                }
            ]
        }

### 4. Now you need to E-sign and D-sign the version of the document containing his E-signature
So let's assume you received your email, and it's time to sign the document next to Troy's signature. Let's also assume you already E-signed and affixed your E-signature to the PDF. This PDF now has a new Fingerprint. Let's add that to the Envelope and Sign it with our Pen.

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/615' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "contents": [
        {
          "name": "NDA PDF E-signed by Troy and Ryan",
          "clientData": "<stringified json stored on the blockchain permanently>",
          "blockchainClientData": "<stringified json stored on the blockchain permanently>",
          "fingerprint": "<new sha 256 of the E-signed PDF with both Yours and Troys signature>",
          "writeToBlockchain": true,
          "signers": [
            "auth0|5e8b3f7f7d9c710ca6f0bc86"
          ]
        }
      ]
    }'

And now you need to digitally sign that

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8b3f7f7d9c710ca6f0bc86/579' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "notify": true,
      "notificationText": "Ryan, please digitally sign copy of this NDA with both signatures.",
      "wait": true
    }'

### Pause: What do we have
Let's take a second to look at the envelope and go over everything in it.

    curl --location --request GET 'https://api.factchain.com/api/envelopes/615' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw ''

Returns

    {
        "id": 615,
        "createdAt": 1587569851000,
        "name": "NDA Agreement with Troy",
        "description": null,
        "ownerAuthId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
        "clientData": "<stringified json stored on the blockchain permanently>",
        "blockchainClientData": "<stringified json stored on the blockchain permanently>",
        "writeWhenComplete": false,
        "locked": false,
        "blockchainId": null,
        "blockchainNetwork": null,
        "contents": [
            {
                "id": 577,
                "createdAt": 1587570063000,
                "name": "NDA Agreement with Troy",
                "description": null,
                "clientData": "<stringified json stored on the blockchain permanently>",
                "blockchainClientData": "<stringified json stored on the blockchain permanently>",
                "fingerprint": "<sha 256 hash of the non-e-signed NDA PDF>",
                "writeToBlockchain": true,
                "signedContents": []
            },
            {
                "id": 578,
                "createdAt": 1587570318000,
                "name": "NDA PDF E-signed by Troy",
                "description": null,
                "clientData": "<stringified json stored on the blockchain permanently>",
                "blockchainClientData": "<stringified json stored on the blockchain permanently>",
                "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
                "writeToBlockchain": true,
                "signedContents": [
                    {
                        "id": 560,
                        "authId": "auth0|5e8cc64dff9b0a0cab35821b",
                        "signedAt": 1587570480000
                    }
                ]
            },
            {
                "id": 579,
                "createdAt": 1587570779000,
                "name": "NDA PDF E-signed by Troy and Ryan",
                "description": null,
                "clientData": "<stringified json stored on the blockchain permanently>",
                "blockchainClientData": "<stringified json stored on the blockchain permanently>",
                "fingerprint": "<new sha 256 of the E-signed PDF with both Yours and Troys signature>",
                "writeToBlockchain": true,
                "signedContents": [
                    {
                        "id": 561,
                        "authId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
                        "signedAt": 1587570910000
                    }
                ]
            }
        ],
        "gasUsed": null,
        "gasPrice": null
    }

This envelope contains:
* A record of the fingerprint of the original non-signed NDA PDF
* A record of the fingerprint of the NDA PDF with Troy's E-signature stamped on it
** that it was digitally signed by him and when.
* A record of the fingerprint of the NDA PDF with both Troy and your E-signatures stamped on it
** that it was digitally signed by you and when.

### 5. Cement the cryptographic evidence of this transaction to the Blockchain.
So now that both people have E-signed and D-signed this PDF, and we have put all the information we need for verifiability into the Envelope, let's go ahead and lock the Envelope and write it to the BlockChain.

The easy way to do it, is to set `writeWhenComplete` to true. Because every piece of content that has a signer, has completed signing. 

    curl --location --request PATCH 'https://api.factchain.com/api/envelopes/615' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
    	"writeWhenComplete": true
    }'

Writing to the BlockChain is not immediate, but FactChain takes care of this for you. 

Check back shortly with `GET /api/envelopes/615` to notice the following updates:

    ...
    "contents" : null,
    "locked": true,
    "blockchainId": "0x9bd30edd16b5c729feb416d6753f1edc4b4bef3f",
    "blockchainNetwork": {
        "id": 1,
        "blockchain": "ethereum",
        "network": "ropsten",
        "identifier": "ropsten",
        "writeUsers": false,
        "testNetwork": true
    },
    "gasUsed": 1309443,
    "gasPrice": 20000000000
    ...

These fields will inform you on which BlockChain and transaction the information was written to. (You'll also notice FactChain no longer stores the contents.)

In this case, you can see what was written to the ledger by heading to [https://ropsten.etherscan.io/address/0x9bd30edd16b5c729feb416d6753f1edc4b4bef3f](https://ropsten.etherscan.io/address/0x9bd30edd16b5c729feb416d6753f1edc4b4bef3f)

**Important Note**: 0x9bd30edd16b5c729feb416d6753f1edc4b4bef3f was the transaction that created the Contract 0x399bb8e811aff081dbb1185208c4797e64db6a3e364aa0494897721aceeebbf9. The Contract holds the important Envelope information.

For example, using Etherscan you can see the data by going to [https://ropsten.etherscan.io/tx/0x399bb8e811aff081dbb1185208c4797e64db6a3e364aa0494897721aceeebbf9#eventlog](https://ropsten.etherscan.io/tx/0x399bb8e811aff081dbb1185208c4797e64db6a3e364aa0494897721aceeebbf9#eventlog)

[[images/etherscan_event_text_example.png]]

### 6. Validate our copy of the final PDF
So your software sent Troy and yourself a copy of the final PDF for your records. Let's assume it's been some time, and you want to not only make sure you have the correct PDF in your possession. 

(TODO: insert steps to validate a PDF)