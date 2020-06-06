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

The _Experience_ section is **built dynamically**, in case of keeping the original structure, no _coding_ is required. For content customization, it is only required a few changes on the [experience.json](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/assets/data/experience.json) file. 

**In order to avoid issues and re-work, make sure to understand the JSON file data structure in the next topics.**

