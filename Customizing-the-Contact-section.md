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