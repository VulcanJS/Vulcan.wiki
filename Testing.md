## Automated Testing
**Note**: The test runner is currently disabled in master while we figure out how roll this out to all developers. To enabled the test runner (strongly encouraged!) remove the `#` from the following lines in `.meteor/packages`
```
# sanjo:jasmine
# velocity:html-reporter
```

Disclaimer: Automated testing is pretty new for Telescope and is still in development for Meteor in general so some of this may change, but it should be relatively stable.

Telescope uses the standard [velocity framework](http://velocity.meteor.com/) and the [meteor-jasmine](https://github.com/Sanjo/meteor-jasmine) package for automated testing. It was chosen because it's the most stable and covers the most [testing modes](http://www.meteortesting.com/blog/e72fe/the-7-testing-modes-of-meteor).

### Meteor Testing Resources 
- http://www.meteortesting.com/
- https://doctorllama.wordpress.com/2014/09/22/bullet-proof-internationalised-meteor-applications-with-velocity-unit-testing-integration-testing-and-jasmine/
- https://github.com/Sanjo/meteor-jasmine
- http://velocity.meteor.com/

**Please add to this list!**


## Manual Testing
Since Telescope isn't fully covered by automated testing and just for good measure, here's a list of things to manually test when making changes:

### Posts

* Submitting a new post
  * With default settings
  * Pending
  * With custom date/time
* Editing a post
* Deleting a post
* Upvoting a post
* Downvoting a post
* Adding a tag to a post
* Removing a tag from a post

### Comments

* Submitting a new root comment
* Submitting a new child comment
* Editing a comment
* Deleting a comment
* Upvoting a comment
* Downvoting a comment

### Categories

* Creating a new category
* Editing a category
* Deleting a category

### Settings

* Changing a setting

### Search

* Searching