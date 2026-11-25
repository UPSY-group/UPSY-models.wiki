# Conservative remapping

## Derivation

The derivation shown here is based on the work by Jones (1999). That paper derived the expressions in spherical coordinates; here, we adapt them to Cartesian coordinates.

Consider a domain $`\Omega`$ in the 2-D Cartesian plane. We define two different discretisations of this domain: a source grid, whose grid points $`x_s^i`$ lie inside their cells $`s^i`$ and the destination grid, whose grid points $`x_d^i`$ lie inside their cells $`d^i`$. Let $`f_s^i = f(x_s^i)`$ be a discrete function on the source grid. We then define a continuous function $`f_s(x,y)`$, similar to the concept of basis functions in finite elements:

```math
\tag{1}
f_s(x,y) = \sum_{s^i} f_s^i + (x - x_s^i) (\frac{\partial f}{\partial x})_s^i + (y - y_s^i) (\frac{\partial f}{\partial y})_s^i \text{ for } (x,y) \in s^i
```

Second-order conservative remapping defines the discrete destination function $`f_d^i`$ as:

```math
\tag{2}
f_d^i = \frac{1}{A_d^i} \iint_{d^i} f_s(x,y) \, dA
```

Here, $`A_d^i`$ is the area of destination grid cell $`d^i`$. Substituting Eq. 1 into Eq. 2 yields:

```math
\tag{3}
f_d^i = \frac{1}{A_d^i} \iint_{d^i} \left[ \sum_{s^j} f_s^j + (x - x_s^j) (\frac{\partial f}{\partial x})_s^j + (y - y_s^j) (\frac{\partial f}{\partial y})_s^j \right] \, dA
```

We can switch the integral and the summation, keeping in mind that we must then sum only over the intersection $`C^{ij} = d^i \cap s^j`$ between source grid cell $`s^j`$ and destination grid cell $`d^i`$:

```math
\begin{align}
f_d^i &= \frac{1}{A_d^i} \sum_{s^j} \iint_{C^{ij}} \left[
  f_s^j
  + (x - x_s^j) (\frac{\partial f}{\partial x})_s^j
  + (y - y_s^j) (\frac{\partial f}{\partial y})_s^j \right] \, dA \tag{4} \\
&= \frac{1}{A_d^i} \sum_{s^j} \left[
  f_s^j \iint_{C^{ij}} \, dA
  + (\frac{\partial f}{\partial x})_s^j \iint_{C^{ij}} (x - x_s^j) \, dA
  + (\frac{\partial f}{\partial y})_s^j \iint_{C^{ij}} (y - y_s^j) \, dA \right] \tag{5} \\
&= \frac{1}{A_d^i} \sum_{s^j} \left[
  (f_s^j - x_s^j (\frac{\partial f}{\partial x})_s^j - y_s^j (\frac{\partial f}{\partial y})_s^j) \iint_{C^{ij}} \, dA
  + (\frac{\partial f}{\partial x})_s^j \iint_{C^{ij}} x \, dA
  + (\frac{\partial f}{\partial y})_s^j \iint_{C^{ij}} y \, dA
 \right] \tag{6}
\end{align}
```

Since the intersection $`C^{ij} = d^i \cap s^j`$ is generally an irregular polygon, evaluating the three area integrals in Eq. 6 is not trivial. However, they can be simplified to line integrals by applying the divergence theorem:

```math
\begin{align}
\iint_{C^{ij}}   \, dA &= \oint_{\partial C^{ij}} x \, dy \tag{7} \\
\iint_{C^{ij}} x \, dA &= \oint_{\partial C^{ij}} -xy \, dx \tag{8} \\
\iint_{C^{ij}} y \, dA &= \oint_{\partial C^{ij}} xy \, dy \tag{9}
\end{align}
```

Since $`\partial C^{ij} = d^i \cap s^j`$ consists of straight line segments, these line integrals can be evaluated as the sum of the integrals over these segments. The exact solutions to these integrals along a straight line $`pq`$, with $`p = \left[ x_p, y_p \right]`$ and $`q = \left[ x_q, y_q \right]`$, are:

```math
\begin{align}
\int_p^q  x  \, dy &= \frac{1}{2} (x_p + x_q) (y_q - y_p) \tag{10} \\
\int_p^q -xy \, dx &= \frac{1}{6} (x_p - x_q) \left(
  2 x_p y_p + 2 x_q y_q + x_p y_q + x_q y_p
\right) \tag{11} \\
\int_p^q xy \, dy &= \frac{1}{6} (y_q - y_p) \left(
  2 x_p y_p + 2 x_q y_q + x_p y_q + x_q y_p
\right) \tag{12}
\end{align}
```

Substituting Eqs. 7-9 into Eq. 6 yields:

```math
\tag{13}
f_d^i = \frac{1}{A_d^i} \sum_{s^j} \left[
  (f_s^j - x_s^j (\frac{\partial f}{\partial x})_s^j - y_s^j (\frac{\partial f}{\partial y})_s^j)
    \oint_{\partial C^{ij}} x \, dy
  + (\frac{\partial f}{\partial x})_s^j \oint_{\partial C^{ij}} -xy \, dx
  + (\frac{\partial f}{\partial y})_s^j \oint_{\partial C^{ij}} xy \, dy
 \right]
```

We simplify this expression by defining three matrices:

```math
\begin{align}
M_{x   \, dy}^{ij} &= \oint_{\partial C^{ij}} x \, dy \tag{14} \\
M_{-xy \, dx}^{ij} &= \oint_{\partial C^{ij}} -xy \, dx \tag{15} \\
M_{xy  \, dy}^{ij} &= \oint_{\partial C^{ij}} xy \, dy \tag{16}
\end{align}
```

We combine these into the three weights matrices:

```math
\begin{align}
W_{0  }^{ij} &= \frac{M_{x   \, dy}^{ij}}{A_d^i} \tag{17} \\
W_{1,x}^{ij} &= \frac{M_{-xy \, dx}^{ij}}{A_d^i} - W_{0}^{ij} x_s^j \tag{18} \\
W_{1,y}^{ij} &= \frac{M_{xy  \, dy}^{ij}}{A_d^i} - W_{0}^{ij} y_s^j \tag{19}
\end{align}
```

Substituting Eqs. 17-19 into Eq. 13 yields:

```math
\tag{20}
f_d^i =
  W_{0}^{ij} f_s^j
+ W_{1,x}^{ij} (\frac{\partial f}{\partial x})_s^j
+ W_{1,y}^{ij} (\frac{\partial f}{\partial y})_s^j
```

We can express the gradients using the matrix operators on the source grid:

```math
\begin{align}
(\frac{\partial f}{\partial x})_s^j &= M_{\partial/\partial x,s}^{jk} f_s^k \tag{21} \\
(\frac{\partial f}{\partial y})_s^j &= M_{\partial/\partial y,s}^{jk} f_s^k \tag{22}
\end{align}
```

Substituting Eqs. 21-22 into Eq. 20 yields:

```math
\begin{align}
f_d^i &=
  W_{0}^{ij} f_s^j
+ W_{1,x}^{ik} M_{\partial/\partial x,s}^{kj} f_s^j
+ W_{1,y}^{ik} M_{\partial/\partial y,s}^{kj} f_s^j \tag{23} \\
&= M^{ij} f_s^j \tag{21}
\end{align}
```

Here, the remapping matrix is defined as:

```math
\tag{24}
M^{ij} =
  W_{0}^{ij}
+ W_{1,x}^{ik} M_{\partial/\partial x,s}^{kj}
+ W_{1,y}^{ik} M_{\partial/\partial y,s}^{kj}
```

This describes *second-order* conservative remapping; the operator for first-order conservative remapping is simply $`W_{0}^{ij}`$.

## Conserving integrals or extrema?

Conserved quantities in the ice-sheet model (ice thickness, ice temperature) are defined on the Arakawa a grid, i.e., the mesh vertices, with their cells being the Voronoi cells. However, if we consider Eq. 1, then defining $`f_s^j`$ and its gradients on the vertices implies that $`f_s(x,y)`$ becomes discontinuous on the cell boundaries. Consider the following simple one-dimensional source function:

![A simple discretised source function](pictures/Fig_remapping_01.png)

Using two-sided differencing to compute $`\frac{\partial f}{\partial x}_s^j`$ produces the following curve for $`f_s(x)`$:

![The continuous function isn't](pictures/Fig_remapping_02.png)

Zooming in, we clearly see the jumps at the cell boundaries:

![Discontinuities at the cell boundaries](pictures/Fig_remapping_03.png)

We also see that the extrema of $`f_s(x)`$ are not bounded by the extrema of $`f_s^j`$. A practical issue arising from this, is that remapping a field like ice thickness can result in some destination grid cells lying just outside the original ice margin, can receive negative values.

The solution to this problem is to first map the discrete function to the staggered grid, defining both $`f_s^j`$ and its gradients there. This turns $`f_s(x)`$ into a piecewise smooth curve (in the 1-D case, simply connecting the dots of $`f_s^j`$). On the UPSY mesh, we can use the Arakawa b-grid (i.e., the mesh triangles) for this. $`f_s(x,y)`$ then is piecewise smooth, with the pieces joined at the triangle edges. The remapping operator then becomes:

```math
\tag{25}
M^{ij} =
  W_{0}^{ik} M_{\text{map},a \to b,s}^{kj}
+ W_{1,x}^{ik} M_{\partial/\partial x, a \to b,s}^{kj}
+ W_{1,y}^{ik} M_{\partial/\partial y, a \to b,s}^{kj}
```

While the W-matrices are conservative, the a-to-b-grid mapping operator is not, so that this approach is no longer conservative (although it is very close, and the error decreases with increasing resolution). However, this approach *does* conserve the extrema of $`f_s^i`$, which in practice is a more desirable property.

## References

Jones, P. W.: First- and Second-Order Conservative Remapping
Schemes for Grids in Spherical Coordinates, Mon. Weather Rev.,
127, 2204–2210, 1999.