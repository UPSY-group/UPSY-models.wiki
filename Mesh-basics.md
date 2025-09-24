# Triangulation

The core of UPSY is the unstructured triangular grid (the _mesh_). UPSY has its own data structure to describe the mesh, which is explained here.

To get everyone on the same page, let's briefly review some basic concepts in mesh geometry. Consider the following simple mesh:

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_dummy_mesh_01.png|alt=A five-vertex dummy mesh]]

This _mesh_ consist of five _vertices_, spanning eight _edges_ and four _triangles_. Four of the five vertices are _border vertices_, lying on the border between the mesh interior and exterior; similarly, four of the eight edges are _border edges_, and all four triangles are _border triangles_.

***

For a given collection of points in $\mathbb{R}^{2}$, a _triangulation_ is a way to connect the points with straight lines, such that each point is connected to at least two others by lines spanning triangles (and nothing else), without any intersecting lines or overlapping triangles. While there are generally many possible triangulations for a collection of points, the vertices in an UPSY mesh are connected by the _[Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation)_. This is a unique triangulation, which has several interesting properties that make it useful for numerical modelling. Formally, the Delaunay triangulation is defined as the triangulation where the circumcircle of any triangle contains does not contain any points inside it other than the three points spanning the triangle. However, this definition is not very easy to comprehend. Instead, it is more intuitive to define the Delaunay triangulation from the concept of Voronoi cells.

For a given collection of points in $\mathbb{R}^{2}$, each point lies inside a region of $\mathbb{R}^{2}$ that is closer to that point than to any other point. This region is called the _[Voronoi cell](https://en.wikipedia.org/wiki/Voronoi_diagram)_ belonging to that point. The Delaunay triangulation is the triangulation where a point is connected to another point if and only if their Voronoi cells share a boundary.

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_Voronoi_Delaunay_demo_01.png|alt=A collection of points in R2]]

A collection of points in $\mathbb{R}^{2}$.

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_Voronoi_Delaunay_demo_02.png|alt=The Voronoi cells of the points]]

The Voronoi cells of the points.

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_Voronoi_Delaunay_demo_03.png|alt=The Delaunay triangulation]]

The Delaunay triangulation.

Some useful properties of the Delaunay triangulation, the proof of which we will leave to any particularly enthusiastic reader, are that:
* the line connecting two points is always perpendicular to the shared boundary of their respective Voronoi cells.
* the smallest internal angle of all the triangles is largest in the Delaunay triangulation.

Any triangulation of a set of points can be changed into any other triangulation (including the Delaunay triangulation) by iteratively "flipping" pairs of adjacent triangles. To find the Delaunay triangulation, one must iteratively check if any pair of adjacent triangles violates the _local Delaunay criterion_, which states that the circumcircle of each of the two triangles should not include the fourth point.

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_Delaunay_flip_01.png|alt=A pair of triangles that violates the local Delaunay criterion]]

A pair of triangles that violates the local Delaunay criterion.

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_Delaunay_flip_02.png|alt=A pair of triangles that satisfies the local Delaunay criterion]]

The triangles have been "flipped", and now satisfy the local Delaunay criterion.

The _global Delaunay criterion_ states that all pairs of adjacent triangles in the triangulation satisfy the local Delaunay criterion.

# Data structure

UPSY describes a mesh by storing several different connectivity lists. These can be either _vertex-based_, _triangle-based_, or _edge-based_. The vertex-based lists list the indices of all the vertices, triangles, or edges that each vertex is connected to:

| Name | Description | Size |
| --- | --- | --- |
| V | Vertex x/y-coordinates | nV-by-2 |
| nC | Number of connected vertices | nV |
| C | Indices of connected vertices | nV-by-32 |
| niTri | Number of connected triangles | nV |
| iTri | Indices of connected triangles | nV-by-32 |
| VE | Indices of connected edges | nV-by-32 |

The following rules apply to these lists:

* **C**: connected vertices are listed in counter-clockwise order, and only the first _nC_ of the 32 columns per vertex are used; all subsequent columns are zero. For vertices in the mesh interior, there is no rule for which neighbour is listed first; for vertices on the border, the neighbour lying counter-clockwise along the domain border is listed first. This implies that the list of neighbours of a border vertex will begin and end on the domain border, and will not 'jump' through the exterior.
* **iTri**: the same as for **C**; connected triangles are listed counter-clockwise. Since both of them can list any connection first, there is no relation between the position of connected vertices in **C**, and connected triangles in **iTri**.
* **VE**: the same as for **C**, with the additional rule that they have the same ordering as **C**, so that the i<sup>th</sup> edge in **VE** will point to the i<sup>th</sup> vertex in **C**.

The triangle-based lists follow the same general pattern:

| Name | Description | Size |
| --- | --- | --- |
| Tri | Indices of vertices spanning the triangles | nTri-by-3 |
| Tricc | Triangle circumcentre x/y-coordinates | nTri-by-2 |
| TriC | Indices of connected triangles | nTri-by-3 |
| TriE | Indices of connected edges | nTri-by-3 |

Rules:

* **Tri**: vertices are listed in counter-clockwise order; no rules for which vertex is listed first.
* **TriC**: the three neighbouring triangles are sorted such that the first one lies across from the first vertex, the second one across from the second vertex, etc. If no neighbouring triangle exists (i.e. when that side of the triangle is part of the domain boundary), a zero is listed.
* **TriE**: the same as for **TriC**, except that here, a zero entry is impossible.

Lastly, the edge-based lists:

| Name | Description | Size |
| --- | --- | --- |
| E | Edge midpoint x/y-coordinates | nE-by-2 |
| EV | Indices of connected vertices | nE-by-4 |
| ETri | Indices of connected triangles | nE-by-2 |

Rules:

* **EV**: the first two entries are the two vertices spanning the edge, with no rule for which one comes first; the third and fourth entries are the vertices lying to the left and right of the edge. If and only if the edge lies on the domain border, one of these vertices does not exist, and a zero is listed instead.
* **ETri**: the triangles lying to the left and right of the edge (i.e. being spanned by **EV**(1,2,3) and **EV**(1,4,2), respectively); here too, a zero is listed if and only if the edge is a border edge and one of the triangles does not exist.

## Example

Consider the following simple mesh:

[[https://github.com/UPSY-group/UPSY-models/blob/main/wiki/images/Fig_demo_mesh_01.png|alt=A simple demo mesh]]

A simple demo mesh. The 13 vertices are numbered in black, the 14 triangles in red, and the 26 edges in green.

The vertex-based connectivity lists for this mesh are:

| vi | nC | C(1:nC) | niTri | iTri(1:niTri) | VE(1:nC) |
| --- | --- | --- | --- | --- | --- |
|  1 | 3 | 7,9,10 | 2 | 7,12 | 6,26,13 |
|  2 | 4 | 8,6,9,7 | 3 | 5,11,2 | 12,20,17,1 |
|  3 | 3 | 10,5,13 | 2 | 13,14 | 9,2,25 |
|  4 | 3 | 11,6,12 | 2 | 10,3 | 22,10,7 |
|  5 | 6 | 13,3,10,9,6,11 | 6 | 4,14,13,1,8,9 | 24,2,23,8,15,5 |
|  6 | 7 | 8,12,4,11,5,9,2 | 7 | 11,5,6,3,10,9,8 | 4,18,10,14,15,3,20 |
|  7 | 3 | 2,9,1 | 2 | 2,7 | 1,19,6 |
|  8 | 3 | 12,6,2 | 2 | 6,5 | 16,4,12 |
|  9 | 6 | 2,6,5,10,1,7 | 6 | 1,12,7,2,11,8 | 17,3,8,21,26,19 |
| 10 | 4 | 1,9,5,3 | 3 | 12,1,13 | 13,21,23,9 |
| 11 | 4 | 13,5,6,4 | 3 | 4,9,10 | 11,5,14,22 |
| 12 | 3 | 4,6,8 | 2 | 3,6 | 7,18,16 |
| 13 | 3 | 3,5,11 | 2 | 14,4 | 25,24,11 |

The triangle-based connectivity lists are:

| ti | Tri | TriC | TriE |
| --- | --- | --- | --- |
|  1 | 9,5,10 | 13,12,8 | 23,21,8 |
|  2 | 7,2,9 | 11,7,0 | 17,19,1 |
|  3 | 6,12,4 | 0,10,6 | 7,10,18 |
|  4 | 13,5,11 | 9,0,14 | 5,11,24 |
|  5 | 6,2,8 | 0,6,11 | 12,4,20 |
|  6 | 12,6,8 | 5,0,3 | 4,16,18 |
|  7 | 9,1,7 | 0,2,12 | 6,19,26 |
|  8 | 5,9,6 | 11,9,1 | 3,15,8 |
|  9 | 6,11,5 | 4,8,10 | 5,15,14 |
| 10 | 6,4,11 | 0,9,3 | 22,14,10 |
| 11 | 9,2,6 | 5,8,2 | 20,3,17 |
| 12 | 9,10,1 | 0,7,1 | 13,26,21 |
| 13 | 3,10,5 | 1,14,0 | 23,2,9 |
| 14 | 13,3,5 | 13,4,0 | 2,24,25 |

Lastly, the edge-based connectivity lists are:

| ei | EV | ETri |
| --- | --- | --- |
|  1 | 7,2,9,0 | 2,0 |
|  2 | 3,5,13,10 | 14,13 |
|  3 | 6,9,2,5 | 11,8 |
|  4 | 6,8,12,2 | 6,5 |
|  5 | 5,11,13,6 | 4,9 |
|  6 | 7,1,0,9 | 0,7 |
|  7 | 12,4,6,0 | 3,0 |
|  8 | 9,5,10,6 | 1,8 |
|  9 | 3,10,5,0 | 13,0 |
| 10 | 4,6,12,11 | 3,10 |
| 11 | 13,11,0,5 | 0,4 |
| 12 | 2,8,6,0 | 5,0 |
| 13 | 1,10,0,9 | 0,12 |
| 14 | 6,11,5,4 | 9,10 |
| 15 | 6,5,9,11 | 8,9 |
| 16 | 8,12,6,0 | 6,0 |
| 17 | 9,2,6,7 | 11,2 |
| 18 | 12,6,8,4 | 6,3 |
| 19 | 7,9,1,2 | 7,2 |
| 20 | 6,2,8,9 | 5,11 |
| 21 | 9,10,1,5 | 12,1 |
| 22 | 11,4,0,6 | 0,10 |
| 23 | 5,10,9,3 | 1,13 |
| 24 | 5,13,3,11 | 14,4 |
| 25 | 3,13,0,5 | 0,14 |
| 26 | 1,9,10,7 | 12,7 |