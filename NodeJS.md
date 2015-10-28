#####Create app > Secret
If you have not already done so, first create an account on [Cloudilly](https://cloudilly.com). Next create an app with a unique app identifier and a cool name. Once done, you should arrive at the app page with all the access keys for the different platforms. Take note of "Secret" under Web SDK. This is the secret key shared between the developer and Cloudilly. It will be used by the token generator to sign JSON Web Tokens.

![Get secret](https://github.com/cloudilly/images/blob/master/web_getSecret.png)

#####Instantiate ExpressJS server
We will be using ExpressJS as our application server. Deploy the below dependencies.
```
npm install jsonwebtoken
npm install body-parser
npm install express
```

#####Download sample codes
[Download the NodeJS files](https://github.com/Cloudilly/Javascript/tree/master/NodeJS) and save them to a local directory. Insert "Secret" obtained earlier into [app.js](https://github.com/Cloudilly/Javascript/blob/master/NodeJS/app.js) where appropriate. App.js is the ExpressJS file that dispenses out signed tokens at _'/tokens'_ endpoint. Later the [Web plugin](https://github.com/Cloudilly/Javascript/blob/master/Cloudilly/web.js) will be pointing to this endpoint to retrieve the token needed for subsequent authentication.