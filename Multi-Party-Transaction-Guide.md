## Multi-party Transaction Guide
If you followed our [Simple Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide), you went through an easy example of setting up a FactChain Envelope, Two-factor digitally signing it, and using FactChain to help validate your copy of it's data against the BlockChain receipt.

There are likely cases where that use case is too rigid. Take, for example, you have a NDA agreement on a PDF, and you want to have a shared record [digitally] signed between both parties.
* You will want to control when notifications are sent to the customer's FactChain Pen to sign.
* You will want a record of each digital signature, and a record of the composite transaction for both your receipt.
* you will want more than one signer.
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
          "signers": [
            "auth0|5e8b3f7f7d9c710ca6f0bc86",
            "auth0|5e8cc64dff9b0a0cab35821b"
          ]
        }
      ],
      "writeWhenComplete": true
    }'

You will notice I added the empty NDA PDF to the content array of this FactChain Envelope. At any point you can `GET /API/envelopes/{envelopedId}` to retrieve any information about it. 

### Have the first person digitally sign their copy
So let's take for example your Application sent Troy an email letting him know there is an NDA Agreement he needs to both E-sign (draw his signature on the PDF in the correct spot), as well as Digitally-sign (using the FactChain Pen) to add verifiability. 

You have taken care of aiding him in E-signing his PDF in your application. You now have a copy of the original PDF WITH an image of his signature on it. This PDF has a new Fingerprint. Let's add it to the Envelope and have Troy sign it. 

    curl --location --request POST 'https://api.factchain.com/api/envelopeContents/613' \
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
            "auth0|5e8b3f7f7d9c710ca6f0bc86",
            "auth0|5e8cc64dff9b0a0cab35821b"
          ]
        }
      ]
    }'

Now let's notify Troy's FactChain Pen for him to Digitally Sign.

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8cc64dff9b0a0cab35821b/573' \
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
        "envelopeId": 613,
        "contentId": 573,
        "challenge": null,
        "waitResponse": {
            "result": "SUCCESS",
            "signedContentId": 557
        }
    }

And now when you `GET /api/envelopes/613` you will see under contents

    {
            "id": 573,
            "createdAt": 1587566254000,
            "name": "NDA PDF E-signed by Troy",
            "description": null,
            "clientData": "<stringified json stored on the blockchain permanently>",
            "blockchainClientData": "<stringified json stored on the blockchain permanently>",
            "fingerprint": "<new sha 256 of the E-signed PDF with Troys signature>",
            "writeToBlockchain": true,
            "signedContents": [
                {
                    "id": 557,
                    "authId": "auth0|5e8cc64dff9b0a0cab35821b",
                    "signedAt": 1587566597000
                },
                {
                    "id": 556,
                    "authId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
                    "signedAt": null
                }
            ]
        }

Now in your software, you probably need to setup your E-signature on the document Troy already signed. Once you do that, it's time to send yourself a notification to Sign

    curl --location --request POST 'https://api.factchain.com/api/signature/start/auth0|5e8b3f7f7d9c710ca6f0bc86/573' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials' \
    --data-raw '{
      "notify": true,
      "notificationText": "Ryan, please digitally sign your copy of this NDA.",
      "wait": true
    }'