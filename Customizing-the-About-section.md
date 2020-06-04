[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **About** section. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

# About component customizations

![Welcome Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/about-preview.png?raw=true&cache=off)

The entire code that belongs to the About component can be found [here](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/about):
```
/src/app/about
```

## Component schema

The **About component** files are based on the schema below:

| File  |  Description |
|---|---|
| about-interfaces.ts | Contains the `interfaces` used to standardize inputs |
| about.component.html | Contains the view template |
| about.component.scss | Contains the styles |
| about.component.responsivity.scss | Contains the responsive styles |
| about.component.ts | Contains the component's logic |

## Understanding the component structure

The _About Me_ section is **built dynamically**, in case of keeping the original structure, no _coding_ is required. For content customization, it is only required a few changes on the [about.json](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/about.json) file. 

**In order to avoid issues and re-work, make sure to understand the JSON file data structure in the next topics.**

### Understanding each interface

The _About Me_ component uses the [about-interfaces.ts]() in order to standardize the inputs coming from the `src/assets/data/about.json`. Below, it's described the structure of each property in the `IAbout` [interface](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L1).

| Property Name | Type Interface | Is Mandatory |
|---|---|:---:|
| internationalization | [IAboutInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L7) | ✔️ |
| medias | [IAboutMedia](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L12) | ❌ |
| hobbies | [IAboutHobby](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L18) | ❌ |

* _IAboutInternationalization_ interface properties

The table below describes the properties of the [IAboutInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L7) interface:

| Property Name | Type | Description |
|---|:---:|---|
| [language](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L8) | String | Must contain a valid [LOCALE_ID](https://angular.io/api/core/LOCALE_ID) value  |
| [description](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L9) | String | The profile text description per language |

* _IAboutMedia_ interface properties

The table below describes the properties of the [IAboutMedia](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L12) interface:

| Property Name  | Type | Description |
|---|:---:|---|
| [icon](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L13) | String | The social media icon description according to the [Font Awesome catalog](https://www.w3schools.com/icons/fontawesome_icons_brand.asp) |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L14) | String | The value displayed in the `alt` attribute of the icon |
| [http](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L15) | String | The HTTP address used in the anchor that wraps the icon |

* _IAboutHobby_ interface properties

The table below describes the properties of the [IAboutHobby](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L18) interface:

| Property Name  | Type | Description |
|---|:---:|---|
| [icon](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L19) | String | The hobby icon description according to the [Font Awesome catalog](https://www.w3schools.com/icons/fontawesome_icons_brand.asp) |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L20) | String | The value displayed in the `alt` attribute of the icon |

## Updating the profile picture

In order to update the `About Me` profile picture, go to the [about.component.scss:96](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about.component.scss#L96) and update the `background-image: url(...)` with the URL of the desired profile image. 

> P.S: use the `/src/assets`folder for placing your assets.

## Updating _About me_ text contents

All the text content is placed into a single JSON [file](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/about.json), placed in the `src/assets/data/about.json`. By updating the JSON file, the _About me_ section will reflect those changes.