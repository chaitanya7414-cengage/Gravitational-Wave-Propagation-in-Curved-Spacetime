# Linearised Gravity

## 1. Metric Perturbation

The flat-spacetime metric is

$$
g_{\mu\nu}=\eta_{\mu\nu},
$$

where the background geometry has no curvature. We write the perturbed spacetime metric as

$$
\boxed{g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}.}
$$

A small perturbation can describe a gravitational wave in an appropriate weak-field setting. The tensor $h_{\mu\nu}$ is called the **metric perturbation**.

We consider Cartesian coordinates with metric signature $(-,+,+,+)$, and assume

$$
|h_{\mu\nu}|\ll 1.
$$

Throughout this discussion, we retain only terms up to first order in the perturbation.

### 1.1 Inverse Metric

The inverse metric satisfies

$$
g_{\mu\alpha}g^{\alpha\nu}=\delta_\mu^\nu.
$$

We know that

$$
g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}.
$$

Suppose the inverse metric has the form

$$
g^{\mu\nu}=\eta^{\mu\nu}+k^{\mu\nu}.
$$

We need to determine $k^{\mu\nu}$. Substituting,

$$
(\eta_{\mu\alpha}+h_{\mu\alpha})
(\eta^{\alpha\nu}+k^{\alpha\nu})
=\delta_\mu^\nu.
$$

Expanding,

$$
\begin{aligned}
&\eta_{\mu\alpha}\eta^{\alpha\nu}
+h_{\mu\alpha}\eta^{\alpha\nu}\\
&+\eta_{\mu\alpha}k^{\alpha\nu}
+h_{\mu\alpha}k^{\alpha\nu}
=\delta_\mu^\nu.
\end{aligned}
$$

Discarding the product of perturbations, which is second order, gives

$$
h_{\mu\alpha}\eta^{\alpha\nu}
+\eta_{\mu\alpha}k^{\alpha\nu}=0.
$$

Multiplying by $\eta^{\mu\beta}$ and summing over $\mu$,

$$
h^{\beta\nu}+k^{\beta\nu}=0.
$$

Therefore,

$$
k^{\beta\nu}=-h^{\beta\nu}.
$$

Hence, to first order,

$$
\boxed{g^{\mu\nu}=\eta^{\mu\nu}-h^{\mu\nu}.}
$$

---

## 2. Linearised Christoffel Symbols

The Christoffel symbols are defined as

$$
\Gamma^\rho_{\mu\nu}
=\frac{1}{2}g^{\rho\sigma}
\left(
\partial_\mu g_{\sigma\nu}
+\partial_\nu g_{\sigma\mu}
-\partial_\sigma g_{\mu\nu}
\right).
$$

Starting with

$$
g_{\sigma\nu}=\eta_{\sigma\nu}+h_{\sigma\nu},
$$

we obtain

$$
\partial_\mu g_{\sigma\nu}
=\partial_\mu\eta_{\sigma\nu}
+\partial_\mu h_{\sigma\nu}.
$$

In Cartesian coordinates, the Minkowski metric has constant components. Therefore,

$$
\partial_\mu\eta_{\sigma\nu}=0,
$$

and consequently,

$$
\partial_\mu g_{\sigma\nu}
=\partial_\mu h_{\sigma\nu}.
$$

Substituting the inverse metric and retaining only first-order terms,

$$
\begin{aligned}
\Gamma^\rho_{\mu\nu}
&=\frac{1}{2}(\eta^{\rho\sigma}-h^{\rho\sigma})\\
&\quad\times
\left(
\partial_\mu h_{\sigma\nu}
+\partial_\nu h_{\sigma\mu}
-\partial_\sigma h_{\mu\nu}
\right)\\
&\simeq\frac{1}{2}\eta^{\rho\sigma}
\left(
\partial_\mu h_{\sigma\nu}
+\partial_\nu h_{\sigma\mu}
-\partial_\sigma h_{\mu\nu}
\right).
\end{aligned}
$$

Raising the appropriate index using the background Minkowski metric,

$$
\boxed{
\Gamma^\rho_{\mu\nu}
=\frac{1}{2}
\left(
\partial_\mu h^\rho{}_\nu
+\partial_\nu h^\rho{}_\mu
-\partial^\rho h_{\mu\nu}
\right).
}
$$

This is the **linearised Christoffel symbol**.

---

## 3. Linearised Riemann Curvature Tensor

We adopt the following convention for the Riemann curvature tensor:

$$
\begin{aligned}
R^\rho{}_{\sigma\mu\nu}
={}&\partial_\mu\Gamma^\rho_{\nu\sigma}
-\partial_\nu\Gamma^\rho_{\mu\sigma}\\
&+\Gamma^\rho_{\mu\lambda}\Gamma^\lambda_{\nu\sigma}
-\Gamma^\rho_{\nu\lambda}\Gamma^\lambda_{\mu\sigma}.
\end{aligned}
$$

We already know that the linearised Christoffel symbols are first order in the metric perturbation:

$$
\Gamma^\rho_{\mu\nu}=O(\partial h).
$$

Therefore, products of Christoffel symbols are second order in the perturbation, $O(h^2)$, and can be discarded in the linearised approximation.

Thus,

$$
R^\rho{}_{\sigma\mu\nu}
=\partial_\mu\Gamma^\rho_{\nu\sigma}
-\partial_\nu\Gamma^\rho_{\mu\sigma}.
$$

### Substitution of Linearised Christoffel Symbols

Recall that

$$
\Gamma^\rho_{\mu\nu}
=\frac{1}{2}
\left(
\partial_\mu h^\rho{}_\nu
+\partial_\nu h^\rho{}_\mu
-\partial^\rho h_{\mu\nu}
\right).
$$

Substituting into the expression for the Riemann tensor,

$$
\begin{aligned}
R^\rho{}_{\sigma\mu\nu}
=\frac{1}{2}\Big[&
\partial_\mu\partial_\nu h^\rho{}_\sigma
+\partial_\mu\partial_\sigma h^\rho{}_\nu
-\partial_\mu\partial^\rho h_{\nu\sigma}\\
&-\partial_\nu\partial_\mu h^\rho{}_\sigma
-\partial_\nu\partial_\sigma h^\rho{}_\mu
+\partial_\nu\partial^\rho h_{\mu\sigma}
\Big].
\end{aligned}
$$

For a sufficiently smooth perturbation, partial derivatives commute:

$$
\partial_\mu\partial_\nu h_{\rho\sigma}
=
\partial_\nu\partial_\mu h_{\rho\sigma}.
$$

Therefore,

$$
\partial_\mu\partial_\nu h^\rho{}_\sigma
-
\partial_\nu\partial_\mu h^\rho{}_\sigma
=0.
$$

The first and fourth terms cancel.

Hence, the resulting linearised Riemann curvature tensor is

$$
\boxed{
\begin{aligned}
R^\rho{}_{\sigma\mu\nu}
=\frac{1}{2}\Big(
&\partial_\mu\partial_\sigma h^\rho{}_\nu
-\partial_\nu\partial_\sigma h^\rho{}_\mu\\
&-\partial_\mu\partial^\rho h_{\nu\sigma}
+\partial_\nu\partial^\rho h_{\mu\sigma}
\Big).
\end{aligned}
}
$$
---

## 4. Linearised Ricci Tensor and Ricci Scalar

### 4.1 Ricci Tensor

The Ricci tensor is obtained by contracting the Riemann curvature tensor:

$$
R_{\sigma\nu}=R^\rho{}_{\sigma\rho\nu}.
$$

Setting $\mu=\rho$ in the linearised Riemann tensor,

$$
\boxed{
\begin{aligned}
R_{\mu\nu}^{(1)}
=\frac{1}{2}\Big(
&\partial_\rho\partial_\mu h^\rho{}_\nu
+\partial_\rho\partial_\nu h^\rho{}_\mu\\
&-\Box h_{\mu\nu}
-\partial_\mu\partial_\nu h
\Big).
\end{aligned}
}
$$

Here, we have introduced the trace of the perturbation,

$$
h=\eta^{\mu\nu}h_{\mu\nu}=h^\mu{}_\mu,
$$

and the d'Alembertian operator,

$$
\Box=\eta^{\beta\delta}\partial_\beta\partial_\delta
=\partial_\delta\partial^\delta.
$$

For coordinates $x^\mu=(ct,\mathbf{x})$ and signature $(-,+,+,+)$,

$$
\boxed{
\Box=-\frac{1}{c^2}\frac{\partial^2}{\partial t^2}
+\nabla^2.
}
$$

### 4.2 Ricci Scalar

The Ricci scalar is obtained by contracting the Ricci tensor:

$$
R=g^{\mu\nu}R_{\mu\nu}.
$$

To first order,

$$
R^{(1)}
=\eta^{\mu\nu}R_{\mu\nu}^{(1)}.
$$

This is because the product $h^{\mu\nu}R_{\mu\nu}^{(1)}$ is second order.

Substituting the linearised Ricci tensor,

$$
\begin{aligned}
R^{(1)}
=\frac{1}{2}\eta^{\mu\nu}\Big(
&\partial_\rho\partial_\mu h^\rho{}_\nu
+\partial_\rho\partial_\nu h^\rho{}_\mu\\
&-\Box h_{\mu\nu}
-\partial_\mu\partial_\nu h
\Big).
\end{aligned}
$$

Contracting the indices and simplifying,

$$
R^{(1)}
=\partial_\mu\partial_\nu h^{\mu\nu}-\Box h.
$$

Therefore,

$$
\boxed{
R^{(1)}=\partial_\mu\partial_\nu h^{\mu\nu}-\Box h.
}
$$

---

## 5. Linearised Einstein Tensor

The Einstein tensor is defined as

$$
G_{\mu\nu}=R_{\mu\nu}
-\frac{1}{2}g_{\mu\nu}R.
$$

To first order,

$$
G_{\mu\nu}^{(1)}
=R_{\mu\nu}^{(1)}
-\frac{1}{2}\eta_{\mu\nu}R^{(1)}.
$$

Substituting the expressions for the linearised Ricci tensor and Ricci scalar,

$$
\boxed{
\begin{aligned}
G_{\mu\nu}^{(1)}
=\frac{1}{2}\Big(
&\partial_\rho\partial_\mu h^\rho{}_\nu
+\partial_\rho\partial_\nu h^\rho{}_\mu\\
&-\Box h_{\mu\nu}
-\partial_\mu\partial_\nu h\\
&-\eta_{\mu\nu}\partial_\alpha\partial_\beta h^{\alpha\beta}
+\eta_{\mu\nu}\Box h
\Big).
\end{aligned}
}
$$

This is the linearised Einstein tensor in terms of the metric perturbation $h_{\mu\nu}$.

---

## 6. Trace-Reversed Perturbation

It is convenient to introduce a new tensor called the **trace-reversed metric perturbation**:

$$
\boxed{
\bar h_{\mu\nu}
=h_{\mu\nu}-\frac{1}{2}\eta_{\mu\nu}h.
}
$$

### 6.1 Trace of the Trace-Reversed Perturbation

Taking the trace,

$$
\bar h=\eta^{\mu\nu}\bar h_{\mu\nu}.
$$

Substituting the definition,

$$
\begin{aligned}
\bar h
&=\eta^{\mu\nu}h_{\mu\nu}
-\frac{1}{2}\eta^{\mu\nu}\eta_{\mu\nu}h\\
&=h-\frac{1}{2}(4)h\\
&=-h.
\end{aligned}
$$

Therefore,

$$
\boxed{\bar h=-h.}
$$

Since $h=-\bar h$, we can express the original perturbation as

$$
\boxed{
h_{\mu\nu}
=\bar h_{\mu\nu}
-\frac{1}{2}\eta_{\mu\nu}\bar h.
}
$$

### 6.2 Einstein Tensor in Terms of the Trace-Reversed Perturbation

Using the trace-reversed perturbation, the linearised Einstein tensor can be rewritten as

$$
\boxed{
\begin{aligned}
G_{\mu\nu}^{(1)}
=\frac{1}{2}\Big(
&\partial_\alpha\partial_\nu\bar h^\alpha{}_\mu
+\partial_\alpha\partial_\mu\bar h^\alpha{}_\nu\\
&-\Box\bar h_{\mu\nu}
-\eta_{\mu\nu}
\partial_\alpha\partial_\beta\bar h^{\alpha\beta}
\Big).
\end{aligned}
}
$$

This expression will simplify considerably after imposing a suitable gauge condition.

---

## 7. Lorenz Gauge and the Gravitational Wave Equation

### 7.1 Lorenz Gauge Condition

We impose the Lorenz gauge condition:

$$
\boxed{
\partial_\mu\bar h^{\mu\nu}=0.
}
$$

Under this condition, the first, second, and fourth terms in the expression for the linearised Einstein tensor vanish.

Consequently,

$$
\boxed{
G_{\mu\nu}^{(1)}
=-\frac{1}{2}\Box\bar h_{\mu\nu}.
}
$$

### 7.2 Linearised Einstein Field Equations

The Einstein field equations are

$$
G_{\mu\nu}=\frac{8\pi G}{c^4}T_{\mu\nu}.
$$

In the linearised approximation,

$$
-\frac{1}{2}\Box\bar h_{\mu\nu}
=\frac{8\pi G}{c^4}T_{\mu\nu}.
$$

Rearranging,

$$
\boxed{
\Box\bar h_{\mu\nu}
=-\frac{16\pi G}{c^4}T_{\mu\nu}.
}
$$

This is the **linearised gravitational field equation in the Lorenz gauge**.

### 7.3 Vacuum Case

In vacuum,

$$
T_{\mu\nu}=0.
$$

Therefore, the field equation becomes

$$
\boxed{
\Box\bar h_{\mu\nu}=0.
}
$$

Using the definition of the d'Alembertian,

$$
-\frac{1}{c^2}
\frac{\partial^2\bar h_{\mu\nu}}{\partial t^2}
+\nabla^2\bar h_{\mu\nu}=0.
$$

Rearranging,

$$
\boxed{
\frac{\partial^2\bar h_{\mu\nu}}{\partial t^2}
=c^2\nabla^2\bar h_{\mu\nu}.
}
$$

This is the standard wave equation.

Its solutions propagate at the speed $c$, the speed of light.

Thus, **gravitational perturbations in vacuum propagate as waves at the speed of light in linearised general relativity.**

---

## 8. Summary of Important Results

The principal equations derived in this document are collected below.

| Quantity | Linearised expression |
|---|---|
| Perturbed metric | $g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}$ |
| Inverse metric | $g^{\mu\nu}=\eta^{\mu\nu}-h^{\mu\nu}$ |
| Christoffel symbols | $\Gamma^\rho_{\mu\nu}=\frac12(\partial_\mu h^\rho{}_\nu+\partial_\nu h^\rho{}_\mu-\partial^\rho h_{\mu\nu})$ |
| Ricci tensor | $R_{\mu\nu}^{(1)}=\frac12(\partial_\rho\partial_\mu h^\rho{}_\nu+\partial_\rho\partial_\nu h^\rho{}_\mu-\Box h_{\mu\nu}-\partial_\mu\partial_\nu h)$ |
| Ricci scalar | $R^{(1)}=\partial_\mu\partial_\nu h^{\mu\nu}-\Box h$ |
| Trace-reversed perturbation | $\bar h_{\mu\nu}=h_{\mu\nu}-\frac12\eta_{\mu\nu}h$ |
| Lorenz gauge | $\partial_\mu\bar h^{\mu\nu}=0$ |
| Linearised field equation | $\Box\bar h_{\mu\nu}=-\frac{16\pi G}{c^4}T_{\mu\nu}$ |
| Vacuum wave equation | $\Box\bar h_{\mu\nu}=0$ |

---

**Next step:** The vacuum wave equation provides the starting point for studying gravitational wave solutions, plane waves, polarization states, transverse-traceless (TT) gauge, and gravitational wave propagation.
