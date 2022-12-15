
## Firebase rules configuration

To secure your firebase app and allow it to correctly work with Ashanime, please access your realtime database rules:

<img width="602" alt="image" src="https://user-images.githubusercontent.com/96653465/205239377-ec33c27c-e629-474c-ac9c-27fd9ca30c7f.png">

Then, insert the following code into your rules:

```
{
"rules": {
"users": {
"$userId": {
// grants write access to the owner of this user account
// whose uid must exactly match the key ($userId)
".write": "$userId === auth.uid",
".read" : "$userId === auth.uid"
}
}
}
}
```
Like seen here:

<img width="702" alt="image" src="https://user-images.githubusercontent.com/96653465/205239495-428c7bd3-631f-4a40-9992-b24433d170dd.png">



<br /> <br />






## Installation


Now go to Firebase / Project Settings / General and scroll Down and Copy the Firebase Config.
<br /> <br />

Press here to deploy

<a href="https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAshanime%2FAshanime-Web-App&project-name=ashanime-web-app&repository-name=ashanime-web-app&redirect-url=https%3A%2F%2Fgithub.com%2FAshanime%2FAshanime-Web-App%2Fwiki&demo-title=Ashanime%20Web%20App&demo-description=An%20Ad%20free%20responsive%20web%20application%20built%20with%20the%20intention%20of%20providing%20a%20pleasent%20anime%20experience.&demo-url=https%3A%2F%2Fashanime.pro%2F&demo-image=https%3A%2F%2Fuser-images.githubusercontent.com%2F96653465%2F187176391-6052d729-561b-4ee8-b967-4092d66b6a52.jpeg"><img src="https://vercel.com/button" alt="Deploy with Vercel"/></a>

It will say failed to deploy.


Then Create a firebaseConfig.js file in Ashanime-Web-App/src/firebase and insert your previosly copied Firebase Config details therein.
Be sure to create an export const with the name "firebaseConfig".
See example below:

```ts
export const firebaseConfig = {
	apiKey: "your api key",
	authDomain: "yourdomain.firebaseapp.com",
	databaseURL: "your database url",
	projectId: "your project id",
	storageBucket: "projectid.appspot.com",
	messagingSenderId: "333747474747477",
	appId: "your app id",
	measurementId: "R-FKJHSJW",
};
```

<br />




After that go in your Vercel app and press redeploy. <br /> <br />
You should be done now.

<br /> <br /><br /> <br />



