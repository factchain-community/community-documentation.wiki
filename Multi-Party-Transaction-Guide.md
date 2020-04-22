## Multi-party Transaction Guide
If you followed our [Simple Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide), you went through an easy example of setting up a FactChain Envelope, Two-factor digitally signing it, and using FactChain to help validate your copy of it's data against the BlockChain receipt.

There are more likely cases where that use case is too rigid. Take, for example, you have a NDA agreement on a PDF, and you want to have a shared record [digitally] signed between both parties.
* You will want to control when notifications are sent to the customer's FactChain Pen to sign.
* You will want a record of each digital signature, and a record of the composite transaction for both your receipt.
* you will want more than one signer.
* you will also want to manage your own e-signing.
* etc

Let's walk through how you would use the API to do something like this.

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
          "signers": []
        }
      ],
      "writeWhenComplete": false
    }'

You will notice I added the empty NDA PDF to the content array of this FactChain Envelope. You could optionally have folks digitally sign this, but let's keep this simple.

At any point you can `GET /API/envelopes/{envelopedId}` to retrieve any information about it. 

    {
        "id": 614,
        "createdAt": 1587567867524,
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
                "id": 574,
                "createdAt": 1587567867534,
                "name": "NDA Agreement with Troy",
                "description": null,
                "clientData": "<stringified json stored on the blockchain permanently>",
                "blockchainClientData": "<stringified json stored on the blockchain permanently>",
                "fingerprint": "<sha 256 hash of the non-e-signed NDA PDF>",
                "writeToBlockchain": true,
                "signedContents": []
            }
        ],
        "gasUsed": null,
        "gasPrice": null
    }

### Let's have Troy digitally sign his copy
So let's take for example your Application sent Troy an email letting him know there is an NDA Agreement he needs to both:
* E-sign (draw his signature on the PDF in the correct spot)
* as well as Digitally-sign (using the FactChain Pen) to add verifiability. 

Your software will have taken care of aiding him in E-signing his PDF in your application. You now have a copy of the original PDF WITH an image of his signature on it. This PDF has a new Fingerprint. Let's add it to the Envelope and have Troy sign it. 

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/614' \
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

Ok now we need hi to digially that content. Now let's notify Troy's FactChain Pen for him to Digitally Sign.

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8cc64dff9b0a0cab35821b/575' \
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
        "envelopeId": 614,
        "contentId": 575,
        "challenge": null,
        "waitResponse": {
            "result": "SUCCESS",
            "signedContentId": 558
        }
    }

And now when you `GET /api/envelopes/614` you will see under contents

        {
            "id": 575,
            "createdAt": 1587568221000,
            "name": "NDA PDF E-signed by Troy",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
            "writeToBlockchain": true,
            "signedContents": [
                {
                    "id": 558,
                    "authId": "auth0|5e8cc64dff9b0a0cab35821b",
                    "signedAt": 1587568372000
                }
            ]
        }

Now in your software, you probably need yourself to setup your E-signature on the document Troy already signed. Once you do that, you should have a PDF document with Troy's E-signature, and your own E-signature. Again, this is now a new document fingerprint. Let's add this to the Envelope.

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/614' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "contents": [
        {
          "name": "NDA PDF E-signed by Troy and Ryan",
          "clientData": "<stringified json stored on the blockchain permanently>",
          "blockchainClientData": "<stringified json stored on the blockchain permanently>",
          "fingerprint": "<new sha 256 of the E-signed PDF with both Troys and Your signature>",
          "writeToBlockchain": true,
          "signers": [
            "auth0|5e8b3f7f7d9c710ca6f0bc86"
          ]
        }
      ]
    }'

And now you need to digitally sign that

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8b3f7f7d9c710ca6f0bc86/576' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw '{
      "notify": true,
      "notificationText": "Ryan, please digitally sign copy of this NDA with both signatures.",
      "wait": true
    }'

### What do we have
Let's take a second to look at the envelope and go over everything in it.

    curl --location --request GET 'https://api.factchain.com/api/envelopes/614' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw ''

Returns

    {
        "id": 614,
        "createdAt": 1587567868000,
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
            "id": 574,
            "createdAt": 1587567868000,
            "name": "NDA Agreement with Troy",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<sha 256 hash of the non-e-signed NDA PDF>",
            "writeToBlockchain": true,
            "signedContents": []
        },
        {
            "id": 575,
            "createdAt": 1587568221000,
            "name": "NDA PDF E-signed by Troy",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
            "writeToBlockchain": true,
            "signedContents": [
                {
                    "id": 558,
                    "authId": "auth0|5e8cc64dff9b0a0cab35821b",
                    "signedAt": 1587568372000
                }
            ]
        },
        {
            "id": 576,
            "createdAt": 1587568593000,
            "name": "NDA PDF E-signed by Troy and Ryan",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<new sha 256 of the E-signed PDF with both Troys and Your signature>",
            "writeToBlockchain": true,
            "signedContents": [
                    {
                        "id": 559,
                        "authId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
                        "signedAt": 1587568713000
                    }
                ]
            }
        ],
        "gasUsed": null, 
        "gasPrice": null
    }

This envelope contains:
* A record of the fingerprint of the original unsigned NDA PDF
* A record of the fingerprint of the NDA PDF with Troy's E-signature
** that it was digitally signed and when.
* A record of the fingerprint of the NDA PDF with both Troy and your E-signatures
** that it was digitally signed and when.