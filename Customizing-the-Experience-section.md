[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **Experience** section. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

# Experience component customizations

![Experience Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/experience-preview.jpg?raw=true)

The entire code that belongs to the Experience component can be found [here](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/experience):
```
/src/app/experience
```

## Component schema

The **Experience component** files are based on the schema below:

| File  |  Description |
|---|---|
| experience.molule.ts | A `@NgModule` used to encapsulation |
| experience-interfaces.ts | Contains the `interfaces` used to standardize inputs |
| experience.component.html | Contains the view template |
| experience.component.scss | Contains the styles |
| experience.component.responsivity.scss | Contains the responsive styles |
| experience.component.ts | Contains the component's logic |
| experience-timeline | A folder containing the experience's timeline child component |

### Understanding the component structure

The _Experience_ section is **built dynamically**, in case of keeping the original structure, no _coding_ is required. For content customization, it is only required a few changes on the [experiences.json](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/experiences.json) file. 

**In order to avoid issues and re-work, make sure to understand the JSON file data structure in the next topics.**

### Understanding each interface

The _Experience_ component uses the [experience-interfaces.ts](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/app/experience/experience-interfaces.ts) in order to standardize the inputs coming from the `src/assets/data/experiences.json`. Below, it's described each property of the [IExperience](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L1) interface.

| Property Name | Type or Interface | Description | Is Mandatory |
|:---:|:---:|---|:---:|
| position | number | Chronicle order experience position - _Unique value_ | ✔️ |
| startAt | string | The experience's start date - _MM-DD-YYYY_ | ✔️ |
| endAt | string | The experience's end date - _MM-DD-YYYY_ | ✔️ |
| companyName | string | The company name | ✔️ |
| website | string | The company's website URL | ❌ |
| backgroundUrl | string | The city's background image URL | ✔️ |
| internationalizations | [IExpInterna...](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L13)[] | [Read interface description](Customizing-the-Experience-section#iexperienceinternationalization-interface-properties)  | ✔️ |

#### _IExperienceInternationalization_ interface properties

The table below describes the properties of the [IExperienceInternationalization](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L13) interface:

| Property Name | Type | Description |
|:---:|:---:|---|
| [language](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L14) | String | Must contain a valid [LOCALE_ID](https://angular.io/api/core/LOCALE_ID) value |
| [city](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L15) | String | The internationalized city name per language |
| [country](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L16) | String | The internationalized country name per language |
| [role](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L17) | String | The internationalized role name per language |
| [description](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L18) | String | The internationalized experience description per language |

**JSON example**

```json
{
    "language": "en",
    "city": "Uberaba",
    "country": "Brazil",
    "role": "Webmaster intern",
    "description": "The <b>Fácil Tecnologias LTDA</b> is a company focused in solutions for education, its main product is a set of solutions for studying for getting the <i>driver license</i>, among them, there are multimedia, online applications, mobile apps, books, and others.<br><br>At <i>Fácil Tecnologias LTDA</i>, I got in touch with senior developers, learning best practices, patterns, and how to debate ideas and offer various solutions for the very same problem. It was the start point, a unique opportunity to turn theoretical knowledge into concrete solutions that were being used by hundreds of people every day."
}
```

#### _IExperienceMedia_ interface properties

The table below describes the properties of the [IExperienceMedia](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L21) interface:

| Property Name  | Type | Description |
|:---:|:---:|---|
| [icon](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L22) | String | The social media icon according to the [Font Awesome catalog](https://www.w3schools.com/icons/fontawesome_icons_brand.asp) |
| [title](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L23) | String | The value displayed in the `alt` attribute of the icon |
| [http](https://github.com/guilhermeborgesbastos/live-resume/blob/4054533b71b350b1ab6d1953f7f51b147f93a832/src/app/experience/experience-interfaces.ts#L24) | String | The HTTP address used in the anchor that wraps the icon |

**JSON example**

```json
{
    "icon": "linkedin",
    "title": "LinkedIn QAT Global",
    "http": "https://www.linkedin.com/company/qat/"
}
```