# Lab 14.3 OAuth Integration

## Reflection

1.	CSRF and the state Parameter: In your own words, explain how an attacker could perform a Cross-Site Request Forgery (CSRF) attack on an OAuth flow. How does using the state parameter, as recommended, prevent this specific attack?

To perform a Cross-Site Request Forgery (CSRF) attack on an OAuth flow, an attacker could first set up an account on an Authorization Server such as Google.  Then the attacker could initiate their own OAuth flow with the client application and go to the Authorization Server to grant access to their account.  When the Authorization Server generates a code and prepares to redirect the client’s redirect_uri, the attacker intercepts that code.  The attacker would then create a malicious link and trick the user into clicking on it.  The victim’s browser then sends the forged request and the vulnerable application processes the request.  The application exchanges the code for a token and links the victims session to the attacker’s account on the Authorization Server.  To prevent this attack, a unique random value is generated as the state parameter.  It is stored as a cookie and sent with the Authorization Server request.  Upon receiving the callback, the returned state value must match the session value.

2.	Redirect URI Attacks: The article mentions that validating a redirect_uri by simply checking the domain or allowing subdomains is a common mistake. Describe a hypothetical scenario where a “leaky” redirect_uri validation (e.g., one that allows any path on a valid domain) could be exploited to steal an authorization code.

A “leaky” redirect_uri validation could be exploited to steal an authorization code when an attacker sets up a malicious app and creates a URL to trick a user into authorizing their service.  The attacker accomplishes this when the URL points to an attacker-controlled path on the same domain.  When the user logs in, the Authorization Server redirect’s the user’s browser a path where the attacker can intercept the user’s code and can exchange it for an access token.

3.	User Experience vs. Security: Adding a third-party login option like “Login with Google” is a significant user experience improvement. However, it also introduces complexity and new potential security risks. Based on the article and your own thoughts, describe one key trade-off a development team must consider when deciding to implement OAuth. (For example, think about the balance between convenience for the user and the responsibility of the application to protect user data).

While third-party logins may offer convenience to the user, there are several security risks to consider.  Once concern is single point of failure.  If the Identity Provider is breached, many connected accounts are at risk.


