In order to make Telescope's codebase lighter and cleaner (and help with testing), non-core features should be made into packages whenever possible.

Candidates for packaging could include: 

- Tags
- Search
- Digest
- RSS Feeds
- API
- Mailchimp integration
- Notifications
- Invites
- 

Even if these packages are included by default, removing them should not break the app. 

Down the road, Telescope packages could even be generalized into regular Meteor packages (to make any content taggable, or easily add search to your app). 