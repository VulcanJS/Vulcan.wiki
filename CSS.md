## Intro
Telescope's CSS uses SASS with the SCSS syntax. 

The SCSS is automatically compiled using the [fourseven:scss](https://github.com/fourseven/meteor-scss/) package, which is backed by [node-sass](https://github.com/sass/node-sass), which is a node interface into [libsass](https://github.com/sass/libsass). What does all that mean for you? You can just write SCSS and it will just work, but it does come with some limitations. Here's the important excerpt from the node-sass [README](https://github.com/sass/node-sass/blob/master/README.md):

> The libsass library is not currently at feature parity with the 3.2 Ruby Gem that most Sass users will use, and has little-to-no support for 3.3 syntax. While we try our best to maintain feature parity with libsass, we can not enable features that have not been implemented in libsass yet.

> If you'd like to see what features are still upcoming in libsass, Jo Liss has written a blog post on the subject.

> Please check for issues on the libsass repo (as there is a good chance that it may already be an issue there for it), and otherwise create a new issue there.

tl;dr: Most SASS features are supported, but not quite all of them. Check the libsass project for the current status of various features.

## Editing Telescope's SCSS
Just open any .scss file and add or edit rules as necessary. See the [official docs](http://sass-lang.com/guide) for an intro to how to write SCSS.

## Adding new .scss files
All SCSS for Telescope should exist inside packages. See http://www.telesc.pe/docs/custom-themes/ for info on custom theming. For node-sass to pick up new files they must be explicitly added in the package with addFiles, which need to have a list of the .scss files passed in as the first argument and 'client' as the second argument. Here's what that looks like in the telescope-theme-bubble [package.js](https://github.com/TelescopeJS/Telescope/blob/master/packages/telescope-theme-hubble/package.js):

```js
  api.addFiles(
    [
      // modules
      'lib/client/scss/modules/_accounts.scss',
      'lib/client/scss/modules/_comments.scss',
      'lib/client/scss/modules/_dialogs.scss',
      'lib/client/scss/modules/_errors.scss',
      'lib/client/scss/modules/_nav.scss',
      'lib/client/scss/modules/_posts.scss',
      'lib/client/scss/modules/_share.scss',
      'lib/client/scss/modules/_user-profile.scss',

      // partials
      'lib/client/scss/partials/_colors.scss',
      'lib/client/scss/partials/_grid.scss',
      'lib/client/scss/partials/_icons.scss',
      'lib/client/scss/partials/_mixins.scss',
      'lib/client/scss/partials/_tooltips.scss',
      'lib/client/scss/partials/_typography.scss',

      // screen
      'lib/client/scss/screen.scss'
    ],
    'client'
  );
```