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

### Understanding the component structure

The _About Me_ section is **built dynamically**, in case of keeping the original structure, no _coding_ is required. For content customization, it is only required a few changes on the [about.json](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/about.json) file. 

**In order to avoid issues and re-work, make sure to understand the JSON file data structure in the next topics.**

### Understanding each interface

The _About Me_ component uses the [about-interfaces.ts](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/app/about/about-interfaces.ts) in order to standardize the inputs coming from the `src/assets/data/about.json`. Below, it's described the structure of each property in the `IAbout` [interface](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L1).

| Property Name | Type Interface | Is Mandatory |
|---|---|:---:|
| internationalization | [IAboutInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L7)[ ] | ✔️ |
| medias | [IAboutMedia](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L12)[ ] | ❌ |
| hobbies | [IAboutHobby](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L18)[ ] | ❌ |

#### _IAboutInternationalization_ interface properties

The table below describes the properties of the [IAboutInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L7) interface:

| Property Name | Type | Description |
|:---:|:---:|---|
| [language](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L8) | String | Must contain a valid [LOCALE_ID](https://angular.io/api/core/LOCALE_ID) value  |
| [description](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L9) | String | The profile text description per language |

**JSON example**

```json
"internationalizations": [
    {
        "language": "pt",
        "description": "Minha caminhada como <i>programador</i> teve início aos nove anos de idade quando me apaixonei pelo <i>Logo</i>, uma linguagem de programação educacional usada para cativar crianças nas maravilhosas terras da <i>Programação</i>. Costumava passar horas seguidas tentando criar figuras e animações, usando matemática e geometria. Naquela época, eu simplesmente não conhecia os desafios emocionantes que ainda estavam por vir.<br><br>Alguns anos depois, consegui um estágio como <i>Webmaster</i>, desde então, nunca mais parei, sendo mais de uma década, onde venho tendo a chance de trabalhar com pessoas maravilhosas, aprendendo todos os dias, viajando pelo mundo e, principalmente, sempre fazendo grandes amizades.<br><br>Tive experiência como empreendedor, quando um amigo apresentou-me <i>Magento</i>, um framework de comércio eletrônico extremamente popular. Depois de fazer vários cursos e muita prática, consegui contratos com agências de São Paulo e Rio de Janeiro, Brasil. Essa experiência de empreendedorismo me deu a chance de ver o outro lado da moeda, o que contribuiu para expandir um pouco mais minha consciência como colaborador.<br><br>Atualmente, continuo buscando novas habilidades, aprendendo e compartilhando meu humilde conhecimento, tanto quanto possível."
    },
    {
        "language": "en",
        "description": "My path as a <i>programmer</i> has started at nineish years old, when I've fallen in love with <i>Logo</i>, an educational programming language used to captivate kids in the wonderful lands of <i>Programming</i>. I used to spend hours in a row trying to build figures and animations, using math and geometry. At that time, I just did not know the exciting challenges that were yet to come.<br><br>A few years later, I got an internship as a <i>Webmaster</i>, since then, I have never stopped. It has been more than a decade, where I'm having the chance to work with marvelous people, learning every day, traveling the world, and mainly, always making great friendships.<br><br>I had an entrepreneurship experience, when a friend of mine presented me <i>Magento</i>, an extremely popular e-commerce framework. After doing several courses and a lot of practice, I got contracts with agencies from São Paulo and Rio de Janeiro, Brazil. This entrepreneurship experience gave me the chance to see the other side of the coin, which contributed to sort of expand a bit more my consciousness as an employee.<br><br>Nowadays, I keep seeking new skills, learning and sharing my humble knowledge as much as possible."
    }
]
```

#### _IAboutMedia_ interface properties

The table below describes the properties of the [IAboutMedia](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L12) interface:

| Property Name  | Type | Description |
|:---:|:---:|---|
| [icon](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L13) | String | The social media icon according to the [Font Awesome catalog](https://www.w3schools.com/icons/fontawesome_icons_brand.asp) |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L14) | String | The value displayed in the `alt` attribute of the icon |
| [http](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L15) | String | The HTTP address used in the anchor that wraps the icon |

**Preview and JSON example**

![about-social-media-preview](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/about-social-media-preview.png)

```json
"medias": [        
    {
        "icon": "linkedin",
        "title": "LinkedIn",
        "http": "https://www.linkedin.com/in/guilhermeborgesbastos/"
    },
    {
        "icon": "github",
        "title": "GitHub",
        "http": "https://github.com/guilhermeborgesbastos"
    },
    {
        "icon": "facebook",
        "title": "Facebook",
        "http": "https://www.facebook.com/guilherme.borgesbastos"
    }
]
```

#### _IAboutHobby_ interface properties

The table below describes the properties of the [IAboutHobby](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L18) interface:

| Property Name  | Type | Description |
|:---:|:---:|---|
| [icon](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L19) | String | The hobby icon according to the [Font Awesome catalog](https://www.w3schools.com/icons/fontawesome_icons_brand.asp) |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about-interfaces.ts#L20) | String | The value displayed in the `alt` attribute of the icon |

**Preview and JSON example**

![about-hobbies-preview](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/about-hobbies-preview.png)

```json
"hobbies": [        
    {
        "icon": "biking",
        "title": "Cycling"
    },
    {
        "icon": "dumbbell",
        "title": "Gym"
    },
    {
        "icon": "suitcase-rolling",
        "title": "Travel"
    },
    {
        "icon": "book",
        "title": "Read"
    }
]
```

***

## Updating the profile picture

In order to update the `About Me` profile picture, go to the [about.component.scss:96](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about.component.scss#L96) and update the `background-image: url(...)` with the URL of the desired profile image. 

> P.S: use the `/src/assets` folder for placing your assets.

## Updating social media

Access the [about.json:12](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/assets/data/about.json#L12) and update the JSON accordingly to your expectations:

> In case of doubt read about the [IAboutMedia interface properties](Customizing-the-About-section#iaboutmedia-interface-properties).

## Updating hobbies

Access the [about.json:29](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/assets/data/about.json#L29) and update the JSON accordingly to your expectations:

> In case of doubt read about the [IAboutHobby interface properties](Customizing-the-About-section#iabouthobby-interface-properties).

## Updating _About me_ text elements

All the _About me_ text elements are placed into [about.json](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/assets/data/about.json#L2) file or in the [template file](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about.component.ts#L30). By updating those files, the _About me_ section will reflect the changes. See examples below:

### Updating _name_ & _years old_

Access the [template file](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/app/about/about.component.ts#L30) and update the value of the variables `name` and `yearsOld`:

```javascript
...
ngOnInit(): void {
    this.name = 'Guilherme Borges Bastos' // Sets here, your full name
    this.yearsOld = this.calcAge("1993-06-29"); // Sets here, your date birthday [ format YYYY-MM-DD]
}
...
```

### Updating _profile text_ description(s)

Access the [about.json](https://github.com/guilhermeborgesbastos/live-resume/blob/2fc33e1de368f366ce1797a5506df4a73e4afd25/src/assets/data/about.json#L2) file and update the `description` text for each available language.

```json
"internationalizations": [
    {
        "language": "pt",
        "description": "Minha caminhada como <i>programador</i> teve início aos nove anos de idade quando me apaixonei pelo <i>Logo</i>, uma linguagem de programação educacional usada para cativar crianças nas maravilhosas terras da <i>Programação</i>. Costumava passar horas seguidas tentando criar figuras e animações, usando matemática e geometria. Naquela época, eu simplesmente não conhecia os desafios emocionantes que ainda estavam por vir.<br><br>Alguns anos depois, consegui um estágio como <i>Webmaster</i>, desde então, nunca mais parei, sendo mais de uma década, onde venho tendo a chance de trabalhar com pessoas maravilhosas, aprendendo todos os dias, viajando pelo mundo e, principalmente, sempre fazendo grandes amizades.<br><br>Tive experiência como empreendedor, quando um amigo apresentou-me <i>Magento</i>, um framework de comércio eletrônico extremamente popular. Depois de fazer vários cursos e muita prática, consegui contratos com agências de São Paulo e Rio de Janeiro, Brasil. Essa experiência de empreendedorismo me deu a chance de ver o outro lado da moeda, o que contribuiu para expandir um pouco mais minha consciência como colaborador.<br><br>Atualmente, continuo buscando novas habilidades, aprendendo e compartilhando meu humilde conhecimento, tanto quanto possível."
    },
    {
        "language": "en",
        "description": "My path as a <i>programmer</i> has started at nineish years old, when I've fallen in love with <i>Logo</i>, an educational programming language used to captivate kids in the wonderful lands of <i>Programming</i>. I used to spend hours in a row trying to build figures and animations, using math and geometry. At that time, I just did not know the exciting challenges that were yet to come.<br><br>A few years later, I got an internship as a <i>Webmaster</i>, since then, I have never stopped. It has been more than a decade, where I'm having the chance to work with marvelous people, learning every day, traveling the world, and mainly, always making great friendships.<br><br>I had an entrepreneurship experience, when a friend of mine presented me <i>Magento</i>, an extremely popular e-commerce framework. After doing several courses and a lot of practice, I got contracts with agencies from São Paulo and Rio de Janeiro, Brazil. This entrepreneurship experience gave me the chance to see the other side of the coin, which contributed to sort of expand a bit more my consciousness as an employee.<br><br>Nowadays, I keep seeking new skills, learning and sharing my humble knowledge as much as possible."
    }
]
```

> In case of doubt read about the [IAboutInternationalization interface properties](Customizing-the-About-section#iaboutinternationalization-interface-properties).
