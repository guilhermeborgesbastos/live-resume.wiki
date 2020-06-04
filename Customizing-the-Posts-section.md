[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **Posts** section. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

# Posts component customizations

![Posts Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/posts-preview.png?raw=true&cache=off)

The entire code that belongs to the **Posts component** can be found [here](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/posts):
```
/src/app/posts
```

## Component schema

The **Posts component** files are based on the schema below:

| File  |  Description |
|---|---|
| posts.molule.ts | A `@NgModule` used to encapsulation |
| posts-interfaces.ts | Contains the `interfaces` used to standardize inputs |
| posts.component.html | Contains the view template |
| posts.component.scss | Contains the styles |
| posts.component.responsivity.scss | Contains the responsive styles |
| posts.component.ts | Contains the component's logic |

### Understanding the component structure

The _Posts_ section is **built dynamically**, in case of keeping the original structure, no _coding_ is required. For content customization, it is only required a few changes on the [posts.json](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/posts.json) file. 

**In order to avoid issues and re-work, make sure to understand the JSON file data structure in the next topics.**

### Understanding each interface

The _Posts_ component uses the [posts-interfaces.ts](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/app/posts/posts-interfaces.ts) in order to standardize the inputs coming from the `src/assets/data/posts.json`. Below, it's described the structure of each property in the [IPost](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L1) interface.

| Property Name | Type | Is Mandatory | Description |
|---|:---:|:---:|---|
| thumbnail | String | ✔️ | The thumbnail picture of the post |
| http | String | ✔️ | The URL of the post |
| date | String | ✔️ | The date of the post |
| internationalization | [IPostInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L8) | ✔️ | Array of [IPostInternationalization](Customizing-the-Posts-section#ipostinternationalization-interface-properties) |

#### _IPostInternationalization_ interface properties

The table below describes the properties of the [IPostInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L8) interface:

| Property Name | Type | Description |
|:---:|:---:|---|
| [language](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L9) | String | Must contain a valid [LOCALE_ID](https://angular.io/api/core/LOCALE_ID) value |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L10) | String | The posts title description per language |
| [description](https://github.com/guilhermeborgesbastos/live-resume/blob/c9d4f3bea0a694287fc3b9a81ff22640939d8dc5/src/app/posts/posts-interfaces.ts#L11) | String | The posts text description per language |

**Preview & JSON example**

![Post Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/post-preview.png?raw=true&cache=off)

```json
{
    "thumbnail": "https://assets.guilhermeborgesbastos.com/live-resume/posts/post-05-21-2016.jpg",
    "http": "https://www.linkedin.com/pulse/push-notification-para-android-totorial-open-source-borges-bastos/",
    "date": "05-21-2016",
    "internationalizations": [
        {
            "language": "en",
            "title": "Push Notification for Android - <i>Open-source component</i>.",
            "description": "A complete component for those who need a deck of dynamic cards with interactive charts for Android. Much like what we found in <i>Tinder</i>. Fully open-source for changes and improvements."
        },
        {
            "language": "pt",
            "title": "Notificação de usuário no Android - <i>Componente de código aberto</i>.",
            "description": "Um componente completo para quem precisa de um baralho de cartas dinâmicas com gráficos interativos para Android. Muito parecido com o que encontramos em <i> Tinder </i>. Código-fonte totalmente aberto para alterações e melhorias."
        }
    ]
}
```