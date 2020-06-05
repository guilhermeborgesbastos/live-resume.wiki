[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **Analytics** account. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

## Updating Analytics info

> *This step is mandatory in order to enable the Firebase Analytics.*

The resume application uses _Firebase_ to enable `Google Analytics`. Follow the next steps in order to set up your Firebase credentials:

### Set up Firebase account

On this [official link](https://firebase.google.com/docs/web/setup), do **steps 1 and 2 only**, which explains the necessary steps for the creation of a Firebase account. As soon as you reach the point where Firebase provides the `firebaseConfig` information, copy this information and keep it:

**firebaseConfig example**

```javascript
var firebaseConfig = {
  apiKey: "api-key",
  authDomain: "project-id.firebaseapp.com",
  databaseURL: "https://project-id.firebaseio.com",
  projectId: "project-id",
  storageBucket: "project-id.appspot.com",
  messagingSenderId: "sender-id",
  appID: "app-id",
};
```

Go to the [environments.ts](https://github.com/guilhermeborgesbastos/live-resume/blob/01c1259d089849c49e4b49b38b362e4375f335b0/src/environments/environment.ts#L5) file, paste the `firebaseConfig` information and save it.

After that, you should start to see data in at most a couple of days. To access the Analytics panel on _Firebase_, go to the [Firebase Console](https://console.firebase.google.com/) and open the `Analytics -> Dashboard` page, on the sidebar. 

![analytics-firebase-preview](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/analytics-firebase-preview.jpg)