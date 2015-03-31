Previewing in version 0.6 of GWT-SyncProxy is a new authentication method for accessing secured GWT RPC Endpoints hosted on App Engine. App Engine is currently supporting OAuth 1.0, but with a few modifications and some provided templates, this wiki will show you how to use OAuth 2.0 to access your secured Servlets.

# Android

Android is a special case since it has many of the authentication systems built into the OS. As such, we can leverage those tools so that we never actually have to deal with the user's credentials at all. The example test app in the source code, SPAAppTest, has a specific implementation of these tools to show you how to leverage known accounts to authenticate against App Engine hosted GWT RPC Servlets. The structure of the library is done so that you can create your own authenticator systems as you choose. By default, the library provides an implementation of the `ServiceAuthenticator` to use: `AndroidGAECrossClientAuthenticator`. This authenticator leverages the specific cross client identity systems made available for this type of use case (https://developers.google.com/accounts/docs/CrossClientAuth). The GSP Android Library leverages this tool by sending the identity information in the header of each RPC. We also provide an example sub-class for your servlet to extend from that automatically handles this header information, and makes available a `User` object, similar to the one GAE provides through it's `UserService`.

## Android GAE Cross Client Authenticator

This class, we'll call it AGAECC for short, is the primary tool to utilize on the android client side. AGAECC has the ability to handle the user's account selection and handle any issues that go along with provide authorization and such to this app. One thing the AGAECC depends on is the web server's OAuth Client ID. Typically, this should be a secured, but for example purposes, the SPAAppTest uses the following `GoogleOAuthIdManager` to provide this information to AGAECC:

```java
GoogleOAuthIdManager manager = new GoogleOAuthIdManager() {
	@Override
	public String getServerClientId(Context context) {
		return context.getString(R.string.gae_client_id);
	}
};
```

In your Activity's (or Fragment's) `onCreate`, initialize the AGAECC:

```java
authenticator = new AndroidGAECrossClientAuthenticator(getActivity(),
	this, manager, new ServiceAuthenticationListener() {
		@Override
		public void onAuthenticatorPrepared(String accountName) {
			EditText selected = (EditText) getActivity()
					.findViewById(R.id.choosen_account);
			selected.setText(accountName);
			verify.setEnabled(true);
		}
});
```

Here you'll see that we pass along a `ServiceAuthenticationListener` to react to once the authenticator is prepared to send authenticated RPCs. Next, we'll utilize the library class `ServiceAsyncTask`, which makes it easier to run an RPC call in Android since network calls must be done away from the main thread. This class takes as a parameter the `AsyncCallback` that is typically supplied to the RPC call itself. The purpose behind this is that UI actions done in the callback need to be completed on the main thread. If you call the RPC `AsyncCallback` from a different thread, then you'll get an error. This class ensures that the `AsyncCallback`'s are called on the main thread. You will override the `#serviceCall` method in a specific way in order to call the RPC method with your expected parameters. It also takes care of create the service for you with standard expectations. If you need to customize it, you may need to override other methods in this class (see Javadoc API). Specifically, you'll access your service, which is created automatically within the `AsyncTask`, using the method `#getAsyncService()`. You'll call your target method with the parameters you wish, and lastly you'll provide the method with the `AsyncCallback` provided by the method `#getCallback()`. The AsyncCallback provided by `#getCallback` is a small delegator which returns the results of the RPC call (success or failure) back to your `AsyncCallback` on the main thread (from `#onPostExecute()`).

```java
ServiceAsyncTask<ServiceAsync, ReturnType> serviceTask = new ServiceAsyncTask<ServiceAsync, ReturnType>(
	Service.class, new AsyncCallback<ReturnType>() {
	@Override
	public void onSuccess(ReturnType arg0) {
		// TODO Work with the RPC result
	}
        @Override
	public void onFailure(Throwable arg0) {
	        // TODO Deal with the RPC Failure
	}
}, authenticator) {

	@Override
	public void serviceCall() {
                // getAsyncService accesses the designated service created automatically within the Task
                // getCallback provides a delegating AsyncCallback which will call your specified AsyncCallback from the main thread
		getAsyncService().rpcTargetMethod(getCallback());
	}
};
```

Don't forget that this is an AsyncTask, so it must be executed `serviceTask.execute()`.
