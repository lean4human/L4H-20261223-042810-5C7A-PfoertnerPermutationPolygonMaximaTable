# Doubled maximum areas of permutation polygons from three through twenty-eight vertices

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

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Maximum area of permutation polygons with pairwise nonparallel sides

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A288/A288249.seq

Paper 6b2b449048baa47a9b8b33fb / 3 / root

SHA-256: 726bd372eb6ad65779fa47a5c5949e390b451e947bf2f99a8e7be30580efd2c0

OEIS A288249, revision six, lines two to four and nine, the table of doubled maxima starting at three sides

%S A288249 3,8,18,28,44,65,88,118,151,189,226,272,323,377,433,493,558,627,701,
%T A288249 778,860,945,1034,1127,1224,1325
%N A288249 2 * largest possible area of a simple n-sided lattice polygon whose vertex coordinates x and y are both independent permutations of the integers 1 ... n, subject to the condition that none of its edges are mutually parallel.
%C A288249 It is conjectured that a(n) = 2*n^2 - 9*(n-1) for all n>22.
%D A288249 For references and links see A288247.
%Y A288249 Cf. A288247, A288250.
%K A288249 nonn,more
%O A288249 3,1
