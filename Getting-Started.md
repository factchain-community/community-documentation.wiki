# Getting Started

## Get your appId and API key
In order to make any API calls, you need to be a known entity. It's as simple as heading over to https://manage.factchain.com/login and registering an account with us. 

Once you are setup, you need to register your Application that will be using the API calls. 

[[images/Registering_An_App.png]]

Once your Application is registered, it has been given an **Application ID**, and we generated a **Secret Key**. _**Think of these two things as a username and password. You do not want your Secret Key public. You do not want to keep this information in a client library. This information is best stored in a database, and/or on a server for security. If your Secret Key is compromised, you can request us to generate a new one for you.**_

[[images/Getting_Your_API_Creds.png]]

Record your Application ID and Secret Key. Now you're all set to start creating FactChain Envelopes and Sending notifications to User's FactChain Pens to digitally sign those Envelopes.

### Getting your AuthId
Last but not least, you'll need your own authId to test Pen signatures with your own Pen. The easiest way to get your own AuthId, is from one of our FactChain Demo sites. [https://app.genusign.com/profile](https://app.genusign.com/profile) or [https://trustedsocialnetwork.com/profile/<YourUsername>](https://trustedsocialnetwork.com/profile/)

## Create a Simple Envelope
[Simple Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Simple-Transaction-Guide)

## Trigger a Pen signature
[Notify A User To Sign](https://github.com/factchain-community/community-documentation/wiki/Notify-User-Signature)

## Validate the Envelope
[Validate A Transaction](https://github.com/factchain-community/community-documentation/wiki/Validate-A-Transaction)

## Next Steps
[Mult-party Transaction Guide](https://github.com/factchain-community/community-documentation/wiki/Multi-Party-Transaction-Guide)

## Explore the API and Data Model
[Swagger API Docs](https://app.swaggerhub.com/apis/MikeFC/factchain-rest_api/1.0)

## Chat with other developers on the community Slack
[FactChain-Community Slack](https://join.slack.com/t/factchain-community/shared_invite/zt-dl2pbn3m-pLV8sUJk0VwGgAmsyBoPbA)
