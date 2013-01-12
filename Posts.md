Posts are pretty simple objects. Here is a quick overview of their structure.

Note that since Telescope uses MongoDB, a lot of data is denormalized, which simply means it can appear in multiple place. 

A good example would be the number of comments: we could get it from a simple "count" database query on the comments collection, but we also store it on each post object to avoid having to redo that operation every time we display a post. 

```
_id: "a05eba73-cdd9-4d64-933d-2586ffc58739"
author: "Sacha Greif"
baseScore: 119
body: ""
categories: Array[0]
comments: 77
headline: "Introducing Telescope"
postId: "0e0b26c9-c06c-4e02-8a71-29351714825d"
score: 0.013237893608981862
status: 2
sticky: true
submitted: 1354079460000
upvoters: Array[115]
url: "http://sachagreif.com/introducing-telescope/"
userId: "e68e20f6-f313-467f-8bad-5ef9737d631e"
votes: 115
```

### _id

The MongoDB ID.

### Author

The name of the author, denormalized into the post object for faster access according to MongoDB best practices.

### baseScore

The total number of points this post has received up to now.

### body

Post contents.

### categories

An array of the categories assigned to the post. 

### comments

The number of comments this post has received.