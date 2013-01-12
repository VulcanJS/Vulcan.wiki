Posts are pretty simple objects. Here is a quick overview of their structure.

Note that since Telescope uses MongoDB, a lot of data is denormalized, which simply means it can appear in multiple place. 

A good example would be the number of comments: we could get it from a simple "count" database query on the comments collection, but we also store it on each post object to avoid having to redo that operation every time we display a post. 

## A Sample Post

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

### _id (string)

The MongoDB ID.

### Author (string)

The name of the author, denormalized into the post object for faster access according to MongoDB best practices.

### baseScore (int)

The total number of points this post has received up to now.

### body (string)

Post contents.

### categories (array)

An array of the categories assigned to the post. 

### comments (int)

The number of comments this post has received.

### createdAt (int)

Timestamp of the post creation.

### headline (string)

Post headline.

### inactive (bool)

A flag that is set when posts are older than a certain length of time. Inactive posts get their score recalculated less often. 

Upvoting/downvoting a post automatically sets the flag to false until the next scoring cycle.

### postId

### score (float)

The final score used to rank posts. Depends both on the `baseScore` and the time from submission, and is recalculated an regular intervals.

### status (int)

Posts can be Pending (status = 1), Approved (status = 2), or Rejected (status = 3). Depending your settings, this can affect how a post is displayed publicly. 

### sticky (bool)

Sticky posts are always shown at the top of the list.

### submitted (int)