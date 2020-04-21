## Validate A Transaction
One of the main byproducts of a FactChain Signed Envelope, is that FactChain writes all the cryptographic evidence for that transaction to a Permanent, Public, and Transparent BlockChain ledger. This allows anyone [with the technical means] to prove/verify a public key, and fingerprint of content are not being gamed or fraudulent. 

They can trust the information, because it cryptographically verifies [even outside of FactChain]. 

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

If you have access, you can inspect the envelope.

    curl --location --request GET 'https://api.factchain.com/api/envelopes/611' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Basic REJxRU0yVk5VVTNDMjJOa0tDQXZxN1pJaDhVemlpZnE6eFRTNi04cEJFZXlNcWpuVDJpNGd1aVBYRm1oUW5uOTJ6elRqc1BnUGF2YURPWmx5UG9EbDRGNHZORHY1UGtPaw==' \
    --data-raw ''

