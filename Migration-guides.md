# Corporate UI Migration Guide v3 to v4

## Before update

 - [ ] Install or add script for scania-theme together with corporate-ui latest version.
[Installation guide](https://github.com/scania/corporate-ui/tree/master#styling)
- [ ] Bootstrap has been upgraded to the latest version of Bootstrap 4. Check your project if you use any Bootstrap 3 features. Check out [Bootstrap migration guide](https://getbootstrap.com/docs/4.0/migration/) for the things you need to apply to your project.
- [ ] We have moved from Polyfill to Stencil to create custom elements. Remove any dependencies to polyfill if there's any.


## Migration guide checklist

- [ ] Add c-theme component in HTML body

  `<c-theme name="scania" global="true"></c-theme>`

- [ ] Update custom element name
  - c-corporate-header >> c-header
  - c-main-navigation >> c-navigation
  - c-main-content >> c-content
  - c-corporate-footer>> c-footer
  - c-social-media is deprecated, use c-icon instead to generate social media icons'

- [ ] Check out all components guideline in corporate-ui 4.0 [here](https://scania.github.io/corporate-ui-site/elements/overview)

- [ ] `nav-item` is deprecated. We use slot instead of nav-item inside c-header and c-navigation. You can put an `a` element to replace `nav-item`. Example:

  ```html
  <c-header site-name='App'>
    <a href='global' slot='items'>global</a>
  </c-header>
  ```

- [ ] `primary-items` and `secondary-items` in main navigation is now used as a slot name. Example:

  ```html
  <c-navigation>
    <a href='/' slot='primary-items' active=''>home</a>
    <a href='/user' slot='secondary-items'>user</a>
  </c-navigation>
  ```

- [ ] Dealer header component

   In corporate-ui v3, dealer header component was used as a variation in the `c-corporate-header`. It is now a separated component. Use `c-dealer-header` instead. [Read more](https://scania.github.io/corporate-ui-site/elements/dealer-header)
   
- [ ] FontAwesome icons

   FontAwesome is no longer provided in corporate-ui. Replace FontAwesome with your own FontAwesome license or replace with our new icon set. [See all available Scania icons](https://scania.github.io/corporate-ui-site/utilities/icons)

## Useful Links

- [Component Status](https://github.com/scania/corporate-ui-dev/wiki/Component-status)
- [Browser support](https://github.com/scania/corporate-ui-dev/wiki/Browser-Support)