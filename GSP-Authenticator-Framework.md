# Authentication through GWT-SyncProxy

RPC calls through GSP often require some level of authentication in order to perform their work. Typically, much of these authentication details must be sent through the HTTP header's (including cookies) since GWT RPC uses the RequestBody for its data. Until GSP is able to provide support for the RequestBuilder systems that GWT has, we provide the Authenticator framework which should cover some of the most common authentication needs. This framework is of course in-development, so if you find a need, submit an issue or fork and submit a PR. The GSP Library and Android library provide a few Authenticators for common use against Google's App Engine.

If you create a custom Authenticator and set it within the SyncProxy's ProxySettings object, the authenticator's data will be retrieved with each individual RPC call. So if your authentication data changes between calls (such as token's being refreshed), as long as your authenticator is up to date, you don't need to make any changes to the service instance as the GSP framework will simply retrieve the data at the RPC network calling point.

More Guide data coming soon.
