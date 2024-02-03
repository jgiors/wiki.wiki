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

## Offset recursion

This is a technique that I believe is already in use (at least for regular grids, but not necessarily for the kinds of grids I want to develop) and reasonably well understood in the cases it's used for. At each level of recursion, the grid is offset by half of the next sized subdivision. This reduces aliasing of higher-level recursions by preventing the generation of fixed points and nearly-fixed edges. A downside is that each point has a rather large radius of effect and the sub-divided squares of the grid are not self-contained regions which are not further affected from beyond their boarders.

## Maintain local orthogonality and interpolate with splines

This technique seems interesting because it would allow generating fractals out of curved shapes, but probably very difficult to implement correctly. It's also difficult to describe in words. The idea is that, when we're recursing, we use four-sided shapes, and assign them a local coordinate system, which is always orthogonal. Then, at each corner of the four-sided shape, we "twist" the coordinate system a little (rotate it while maintaining orthogonality). Then, to connect the corners, we use smooth curves instead of straight lines (e.g. use cubic splines).

To recurse, the splines are interpolated to obtain dividing points, and the interpolated coordinate system at that point is also found, then twisted a little from that orientation. The original patch is now split into four patches with slightly different shape, and this continues recursively.

This technique ensures that all points have a well-defined right-angle basis there is no possibility of acute angles during recursion (even though, in the limit of this kind of fractal, the local coordinate systems would not be differentiable).

## Overlapping regions

This technique does not seem feasible, but I am documenting it as one of the ideas I am not pursuing. The idea is to allow regions to overlap in some way.

One way is to define it in terms of points, each with a specified radius of effect. The effect decays linearly from the point, so that the effect is 100% at the point and tapers to 0% at the radius (and beyond). Then, random points with smaller radius of effect are placed within the radius of the first point. If the radii of these smaller points overlap, that is fine (in fact, the entire original circle should be covered, which requires overlap. This process is repeated recursively.

The problem is that, when overlap is allowed, there are going to be regions over multiple overlap within multiple overlap, so there will be places where the number of overlaps grow exponentially with increasing zoom. This will result in unacceptable performance, and I haven't found any solution to this problem.