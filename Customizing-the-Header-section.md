[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the customization of the **Header** component. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge).

## Header component

The entire code that belongs to the Header can be found at [see on GitHub](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/header):
```
/src/app/header
```

### Component schema

The Header component files are based on the schema below:

| File  |  Description |
|---|---|
| header.component.html | Contains the view template |
| header.component.scss | Contains the styles |
| header.component.responsivity.scss | Contains the responsive styles |
| header.component.ts | Contains the component's logic |

## Customizing the LOGO

Currently, the logo **GBASTOS** is a text element that can be updated at `header.component.html:8`:

```html
<div class="child logo-container" itemprop="brand" itemscope itemtype="https://schema.org/Brand">
    <a (click)="resetMenu()" href="#" class="logo" itemprop="name" itemprop="logo">gbastos</a>
</div>
```

You can also replace the _text element_ with an image tag `<img>`.

## Customizing the NAV-BAR

The nav-container is correlated to each `section` that composes the resume template, look the snippet below:

```html
<ul>
    <li><a (click)="resetMenu()" href="#about" i18n="nav@@aboutMe" itemprop="url"><span itemprop="name">About me</span></a></li>
    <li><a (click)="resetMenu()" href="#experience" i18n="nav@@experiences" itemprop="url"><span itemprop="name">Experiences</span></a></li>
    <li><a (click)="resetMenu()" href="#posts" i18n="nav@@posts" itemprop="url"><span itemprop="name">Posts</span></a></li>
    <li><a (click)="resetMenu()" href="#contact" i18n="nav@@contact" itemprop="url"><span itemprop="name">Contact</span></a></li>
</ul>
```

Notice that each `<li>` contains an anchor tag `<a>` that points to the `ID` attribute of each section of the template _(e.g: #about_). The main [router file](https://github.com/guilhermeborgesbastos/live-resume/blob/master/src/app/app-routing.module.ts) knows how to handle each _path_. Basically, the `fragment routing` is being used, to relate the anchor `<a href="#about">` with an `<section id="about">` inner the [About component template](https://github.com/guilhermeborgesbastos/live-resume/tree/master/src/app/about).
