# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Doubled maximum areas of permutation polygons from three through twenty-eight vertices

## Original statement

    Choose a cyclic ordering of $n$ lattice points in the plane. The list of first coordinates and the list of second coordinates must each be a permutation of $1,\ldots,n$. Join consecutive vertices by straight segments, including the last vertex to the first. Require a simple polygon with no two sides parallel. Let $a(n)$ be the greatest possible value of twice its area.
    
    The reported values of $a(n)$ for $3\le n\le 15$ are
    
    $$3,8,18,28,44,65,88,118,151,189,226,272,323.$$
    
    For $16\le n\le 28$ they are
    
    $$377,433,493,558,627,701,778,860,945,1034,1127,1224,1325.$$
    
    The values in each row are in increasing order of the number of vertices.

## Source or original work

    Hugo Pfoertner compiled the table in A288249. Michael Collier reported exhaustive searches through twelve sides. Tom Sirgedas supplied coordinate lists. In Open Math Agents, longvvy proved an upper bound from twenty-three sides onward and winsid96 supplied further finite examples. The table states the original reported maxima.

## Definitions and assumptions

    Nonconsecutive closed sides must be disjoint, including at their endpoints. The direction restriction also applies to consecutive sides and to opposite directions. Convexity is optional. A maximum must be attained.
