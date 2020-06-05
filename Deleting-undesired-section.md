[< Applying Customizations page](applying-customizations)

This Wiki page will lead you through the necessary steps to remove a section from the resume template. In case of issues, feel free to enter in our community on [![Gitter](https://badges.gitter.im/live-resume/community.svg)](https://gitter.im/live-resume/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) and post your questions.

# How to delete an existing _section_?

Let's suppose you don't have any post or article published, therefore, you want to remove the **Posts section** from the resume template. In the topics below, the removal of the _posts_ section will be explained:

## Removing the link from the header - nav-bar

To remove the link from the header go to the [header template file](https://github.com/guilhermeborgesbastos/live-resume/blob/1e5d2cd471e7171529b57f961209dc131a8d6cca/src/app/header/header.component.html#L15) and remove the `<li>` element(s) of the deleted section(s), in our this example, the **posts** section is the one that will be removed:

```html
<ul>
    <li><a (click)="resetMenu()" href="#about" i18n="nav@@aboutMe" itemprop="url"><span itemprop="name">About me</span></a></li>
    <li><a (click)="resetMenu()" href="#experience" i18n="nav@@experiences" itemprop="url"><span itemprop="name">Experiences</span></a></li>
    <!-- <li><a (click)="resetMenu()" href="#posts" i18n="nav@@posts" itemprop="url"><span itemprop="name">Posts</span></a></li> // Removed section -->
    <li><a (click)="resetMenu()" href="#contact" i18n="nav@@contact" itemprop="url"><span itemprop="name">Contact</span></a></li>
</ul>
```

### Preview

Notice that the _posts menu_ has been removed:

![Welcome Preview Image](https://github.com/guilhermeborgesbastos/live-resume/blob/master/markdown/remove-posts-section-header-preview.png?raw=true)