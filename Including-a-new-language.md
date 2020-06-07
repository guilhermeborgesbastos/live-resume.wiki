[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the steps of adding support for additional languages. Currently, the **Live Resume** is internationalized in `en-US` and `pt-BR`. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

## Introduction to i18n

The **Live Resume** uses [Angular's internationalization (i18n)](https://angular.io/guide/i18n) tools for making the application available in multiple languages. Prior to move on to the topics below, it's recommended to read the [i18n documentation](https://angular.io/guide/i18n#internationalization-i18n).

### How to use it?

The built-in i18n functionality extracts from the template the elements containing the `i18n` attributes, e.g: `i18n`, `i18n-title`, `i18n-placeholder`, etc...

```html
<article>
  <h1 i18n="index@@hello">Hello</h1>
</article>
```

By adding those attributes, the content will be extracted and internationalized. In order to extract the contents for translation, execute the following command:

```
npm run int:extract
```

Then, open up the `messages.xlf` file and you'll see the contents extracted. For each item that needs translating (i.e. has the i18n directive), a `trans-unit` will be created:

```xml
<trans-unit id="48a16ab522feaff81571155668deb1a4304291f4" datatype="html">
  <source>Hello</source>
  <context-group purpose="location">
    <context context-type="sourcefile">app/app.component.html</context>
    <context context-type="linenumber">3</context>
  </context-group>
</trans-unit>
```

Copy all the extracted `<trans-unit>` from `messages.xlf` into the specific location file(s), e.g: `messages.pt.xlf`. After that, add a `target` attribute for each item, which is equal to the translation in that language:

```xml
<body>
  <trans-unit id="index" datatype="html">
    <source>Hello</source>
    <target>Olá</target>
    <context-group purpose="location">
      <context context-type="sourcefile">app/app.component.html</context>
      <context context-type="linenumber">3</context>
    </context-group>
  </trans-unit>
</body>
```
### Locale builds

The `Live Resume` uses the `Angular CLI` to generate specific builds for each locale that we want to support.

Head over to [angular.json](https://github.com/guilhermeborgesbastos/live-resume/blob/375014c554f6049098f0f8b3895bc95fa1c89dc4/angular.json#L62) and inside of the build settings, there are the configurations for each supported language. By default, the `Live resume` supports `en-US`and `pt-BR`.

For more information how to add more language support, read the following posts:
* [How to implement localization in Angular using i18n tools](https://www.freecodecamp.org/news/how-to-implement-localization-in-angular-using-i18n-tools-a88898b1a0d0/);
* [Angular Internationalization](https://www.digitalocean.com/community/tutorials/angular-internationalization);
* [Angular i18n Guide](https://angular.io/guide/i18n).
