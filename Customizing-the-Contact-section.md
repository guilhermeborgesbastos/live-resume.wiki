[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **Contact** section. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

# Contact component customizations

![Contact Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/contact-preview.png?raw=true)

The entire code that belongs to the **Contact component** can be found [here](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/contact):
```
/src/app/contact
```

## Component schema

The **Posts component** files are based on the schema below:

| File  |  Description |
|---|---|
| contact.service.ts | The service that connects to the Firestore |
| contact.component.html | Contains the view template |
| contact.component.scss | Contains the styles |
| contact.component.responsivity.scss | Contains the responsive styles |
| contact.component.ts | Contains the component's logic |

***

## Updating Firebase info

> *This step is mandatory in order to enable the contact form.*

The contact form uses _Firestore_ from `Firebase` to store the form submissions. Follow the next steps in order to set up your Firebase credentials:

### Create/Use Firebase account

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

After that, refresh the application, fill and submit the contact form. Go to the [Firebase Console](https://console.firebase.google.com/) and open the Database tab, on the sidebar. You should see a new `document` in the `contacts` collection:

![contact-firebase-preview](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/contact-firebase-preview.jpg)

## Updating contact info

Access the [contact template file](https://github.com/guilhermeborgesbastos/live-resume/blob/1ac04ea0132eccfe864664194e7f0efd83592850/src/app/contact/contact.component.ts#L65) and update the value of the variables `name`, `email`, `phone` and `location`:

```javascript
...
ngOnInit(): void {
    this.name = "Your name";
    this.email = "your-email@gmail.com";
    this.phone = "+1 (xxx) xxx-xx-xx"; // optional, hide it from the resume by setting its value as empty "".
    this.location = "your location";
}
...
```

### Preview

![Contact Custom Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/contact-custom-preview.png?raw=true&cache=off)

## Updating contact photo

In order to update the `Contact` profile picture, go to the [about.component.scss:129](https://github.com/guilhermeborgesbastos/live-resume/blob/1ac04ea0132eccfe864664194e7f0efd83592850/src/app/contact/contact.component.scss#L129) and update the `background-image: url(...)` with the URL of the desired profile image. 

> P.S: use the `/src/assets` folder for placing your assets.

