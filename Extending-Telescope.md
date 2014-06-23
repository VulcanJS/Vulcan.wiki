There are a few patterns and objects available to easily extend Telescope through packages.

Note that whenever using one of these arrays, it might be prudent to first make sure of its existence with:

```
myArray = typeof myArray === 'undefined' ? [] : myArray;
```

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

### viewNav

You can add items to the views menu by adding them to the `viewNav` array:

```
viewNav = viewNav.concat([
  {
    route: 'posts_top',
    label: 'Top'
  },
  {
    route: 'posts_new',
    label: 'New'
  }
]);
```

### preloadSubscriptions

You can add subscriptions to be preloaded by the router by adding them to the `preloadSubscriptions` array:

```
preloadSubscriptions.push({subName: 'posts', subArguments: {limit: 10}});
```

### navItems

You can add items to the top search bar by adding template names to the `navItems` array:

```
navItems.push('searchNav');
```

### viewParameters

You can add post list views (like `new`, `pending`, `search`, etc.) by adding objects to the `viewParameters` array:

```
viewParameters.push({
  search: function (terms, baseParameters) {
    if(typeof terms.query != 'undefined' && !!terms.query){
      var parameters = deepExtend(true, baseParameters, {
        find: {
          $or: [
            {title: {$regex: terms.query, $options: 'i'}},
            {url: {$regex: terms.query, $options: 'i'}},
            {body: {$regex: terms.query, $options: 'i'}}
          ]
        }
      });
    }else{
      // if query is empty, just return parameters that 
      // will result in an empty collection
      var parameters = {find:{_id: 0}};
    }
    return parameters;
  }
});
```

The parameter function should take query terms (`terms`) and an optional base parameters (`baseParameters`) object (if you want to extend common parameters), and return a `parameters` object which will be used to find the desired posts. 

This function will then be called in `lib/parameters.js`.