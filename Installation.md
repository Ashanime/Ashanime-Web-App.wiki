

## Firebase Installation

To use Ashanime with firebase, create a firebaseConfig.js file in Ashanime-Web-App/src/firebase and insert your firebase config details therein.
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


You need to have `nodejs` and `git` installed on your pc for the upcoming steps.

First download the repository using

```
git clone https://github.com/Ashanime/Ashanime-Web-App
```

This should download this repository to your computer. Next, to download the dependencies run

```
npm install
```

Now start the production build of the site using

```
npm start
```

This will start the app on http://localhost:3000
