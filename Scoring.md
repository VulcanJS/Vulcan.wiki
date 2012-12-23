Telescope's scoring algorithm is fairly standard, but does include a few subtleties. 

## The Goal of All Popularity Algorithms

If you want to dress fashionably, you don't really care that orange was popular 3 years ago. You want to know if it's popular *now*. Similarly, popularity algorithms are concerned with two factors: popularity (number of votes) and time (time since those votes). 

## Our Algorithm

Calculating popularity based on the time of individual votes would be ideal, but it would also be fairly complex. So instead, we're using the time of item submission as a milestone. 

So, to sum things up: getting votes makes an item more popular, and getting older makes it less popular. Kinda like in politics, actually. 

The formular looks something like this:

```
  score = numberOfVotes / Math.pow(age, 1.3);
```

We're raising the age to the power of 1.3 (which is a more or less random value by the way) because we don't want score to decrease linearly, but exponentially. 

## Unequal Votes

Unlike in a democracy, Telescope doesn't even try to pretend that everybody has the same voting power. 

No, in Telescope everybody's not equal and who you are affects your vote's power. For example, regular users have a power of 1, while admins have a power of 5. 

So our formular becomes: 

```
  score = numberOfPoints / Math.pow(age, 1.3);
```

Where `numberOfPoints` can be greater than `numberOfVotes` if an admin has cast their vote. 

In the future, voting power will also be affected by karma. So a user with a very high karma will have a louder voice than a newcomer. 

## Lazy Scoring

The scoring algorithm runs every 30 seconds. 