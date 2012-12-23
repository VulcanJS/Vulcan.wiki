Telescope's scoring algorithm is fairly standard, but does include a few subtleties. 

## The Goal of All Popularity Algorithms

If you want to dress fashionably, you don't really care that orange was popular 3 years ago. You want to know if it's popular *now*. Similarly, popularity algorithms are concerned with two factors: popularity (number of votes) and time (time since those votes). 

## Our Algorithm

Calculating popularity based on the time of individual votes would be ideal, but it would also be fairly complex. So instead, we're using the time of item submission as a milestone. 