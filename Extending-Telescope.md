There are a few patterns and objects available to easily extend Telescope through packages.

### addToPostSchema

You can add properties to the `Posts` collection's schema by adding them to the `addToPostSchema` array:

```
addToPostSchema.push(
  {
    propertyName: 'categories',
    propertySchema: {
      type: [CategorySchema],
      optional: true
    }
  }
);
```

### adminNav

You can add items to the admin menu by adding them to the `adminNav` array:

```
adminNav.push({
  route: 'categories',
  label: 'Categories'
});
```