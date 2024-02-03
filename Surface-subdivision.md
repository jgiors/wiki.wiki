# Intro

I've been looking at various techniques for subdividing surfaces, primarily for the purposes of generating fractals. There does not seem to be a lot of information on the particular topic. Perhaps I am not looking for the right thing.

# Subdivision Acute Angle Problem

In any case, one of the problems I have run into occurred when I tried to subdivide a surface along lines that are not rectilinear. If subdivisions are allowed to cut through a region at arbitrary angles, pieces with acute angles are (eventually) formed. Continuing to subdivide always leaves a region with that same angle, and may result in even smaller angles. In other words, though it may seem obvious in retrospect, there is no way to "widen" an angle back out once it has formed (assuming the original point and edges are in place).

I have tried to search for references to this issue, but haven't found anything.

# Proposed Solutions to the Acute Angle Problem

I have investigated some potential solutions to the acute angle problem, but none of them stands out as a superior solution yet.

## Trim the offending acute angle

This is the simplest solution, but unfortunately generates an empty area.

It is possible the area could be treated as "negative image" which has mostly empty space, but some positive space in it. However, this still implies further subdivision, so it is probably not an ultimate solution. Even in this case, it is probably best to eventually trim the corner and turn it fully into negative space, though it could be postponed a little instead of being done immediately.

## Unaligned recursion

## Maintain local orthogonality and interpolate with splines