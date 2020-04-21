## Validate A Transaction
One of the main byproducts of a FactChain Signed Envelope, is that FactChain writes all the cryptographic evidence for that transaction to a Permanent, Public, and Transparent BlockChain ledger. This allows anyone [with the technical means] to prove/verify a public key, and fingerprint of content are not being gamed or fraudulent. 

They can trust the information, because it cryptographically verifies [even outside of FactChain]. 

"Identity Validation" means ensuring that "identity" data represents real data, for example ensuring that a Social Security Number has been issued by the Social Security Administration is not associated with a deceased individual. In our case, you can validate that FactChain issued the correct authId, that authId digitally signed, and that the content in question was digitally signed with a FactChain Pen. 

If you already [created a simple envelope](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide), then you should have been returns the following information:

    {
        "envelopeId": 611,
        "contentId": 568,
        "challenge": null,
        "waitResponse": {
            "result": "SUCCESS",
            "signedContentId": 550
        }
    }

### Inspect an Envelope
If you have access, you can inspect the envelope.

    curl --location --request GET 'https://api.factchain.com/api/envelopes/611' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw ''

The response will contain things, for example, like the blockChain transaction Id if you wanted to link to the public record. 

    {
        "id": 611,
        "createdAt": 1587404433000,
        "name": null,
        "description": null,
        "ownerAuthId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
        "clientData": null,
        "blockchainClientData": null,
        "writeWhenComplete": true,
        "locked": true,
        "blockchainId": "0xc5e4eea5e6e621bc44585147cbcf79f7ec4c3d09",
        "blockchainNetwork": {
            "id": 1,
            "blockchain": "ethereum",
            "network": "ropsten",
            "identifier": "ropsten",
            "writeUsers": false,
            "testNetwork": true
        },
        "contents": null,
        "gasUsed": 888179,
        "gasPrice": 20000000000
    }

### Validate an Envelope
Since most individuals either don't have the technical means, nor the desire to do their own 3rd party cryptographic validation, FactChain supplies two mechanisms for validation. 

Using just the Envelope Id (FactChain will check all fingerprints and authIds associated and validate each of them against what is on the BlockChain)

    curl --location --request GET 'https://api.factchain.com/api/envelopes/validate/611' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic <insert base64 encoded credentials>' \
    --data-raw ''

With the response of

    {
        "errorCode": 0,
        "errorMessage": null,
        "envelopeId": 611,
        "blockchainAddress": "0xc5e4eea5e6e621bc44585147cbcf79f7ec4c3d09",
        "clientData": "<stringified json stored on the blockchain permanently>",
        "contents": [
            {
                "contentId": 568,
                "fingerprint": "<sha 256 hash of my example post>",
                "clientData": null,
                "signatures": [
                    {
                        "signedContentId": 550,
                        "authId": "auth0|5e8b3f7f7d9c710ca6f0bc86",
                        "signatureVerified": true
                    }
                ]
            }
        ]
    }

Or extra validation that the Fingerprint of the content in question, Author in question, and the Envelope on record... all validate.

    curl --location --request GET 
        'https://api.factchain.com/api/envelopes/validate/auth0|5e8b3f7f7d9c710ca6f0bc86/<sha 256 hash of my example post>/611' \
        --header 'Content-Type: application/json' \
        --header 'Authorization: Basic <insert base64 encoded credentials>' \
        --data-raw ''

The response will look like

    {
        "errorCode": 0,
        "errorMessage": null,
        "envelopeId": 611,
        "blockchainAddress": "0xc5e4eea5e6e621bc44585147cbcf79f7ec4c3d09",
        "clientData": "<stringified json stored on the blockchain permanently>",
        "signatureVerified": true
    }