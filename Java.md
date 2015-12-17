#####Create app > Secret
If you have not already done so, first create an account on [Cloudilly](https://cloudilly.com). Next create an app with a unique app identifier and a cool name. Once done, you should arrive at the app page with all the access keys for the different platforms. Under Web SDK, you will find the parameters required for your web application. _"Secret"_ refers to the secret key shared between the developer and Cloudilly. It will be used by the server side token generator to sign the JSON Web Tokens. _"Access"_ refers to the access keys to be embedded in the client side codes. _"Domains"_ refer the URLs of your web application authorized to make use of the access key. Note that _'example.com'_ and _'www.example.com'_ are considered 2 separate URLs.

![Web Console](https://github.com/cloudilly/images/blob/master/web_console.png)

#####Instantiate Java application server
We will be using Tomcat as our application server. Once done, add [JWT library](https://github.com/auth0/java-jwt) as dependency. JWT library 2.1.0 in [JAR format](../tree/master/Java/WebContent/WEB-INF/lib) has been added together with this sample project.

#####Update Secret
[Download the Java files](../tree/master/Java) and save them to a local directory. Insert _"Secret"_ obtained earlier into [TokensServlet.java](../blob/master/Java/src/com/cloudilly/web/java/TokensServlet.java#L21) where appropriate. TokensServlet.java is the Java file that dispenses out signed tokens at _'/tokens'_ endpoint. The [Web plugin](../blob/master/Cloudilly/web.js) will point to this endpoint to retrieve the token needed for subsequent authentication.

#####Update Access
Insert your _"App Name"_ and _"Access"_ into [custom.js](../blob/master/Java/WebContent/custom.js#L1-L2) where appropriate. _Custom.js_ is the frontend Javascript that calls Cloudilly. Once done, export project into a _ROOT.WAR_ for upload onto the Tomcat server. Finally, navigate to the authorized URL on your browser to verify connection to Cloudilly. If you have setup the anonymous chat app for other platforms, you should also test if you can send messages across platforms, ie from Web to iOS / Android and vice versa.