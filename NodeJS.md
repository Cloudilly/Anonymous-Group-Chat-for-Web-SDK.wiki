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
[Download sample codes](https://github.com/Cloudilly/Javascript/tree/master/NodeJS). ExpressJS codes can be found in [app.js](https://github.com/Cloudilly/Javascript/blob/master/NodeJS/app.js)