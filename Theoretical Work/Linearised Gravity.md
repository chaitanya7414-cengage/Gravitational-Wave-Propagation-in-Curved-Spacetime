\documentclass[12pt,a4paper]{article}

\usepackage[margin=1in]{geometry}
\usepackage{amsmath,amssymb,mathtools,bm}
\usepackage{physics}
\usepackage{hyperref}
\usepackage{enumitem}
\usepackage{microtype}
\usepackage[T1]{fontenc}
\usepackage{lmodern}

\title{Linearised Gravity}
\author{}
\date{}

\begin{document}
\maketitle

\section{Metric perturbation}

The flat-spacetime metric is
\begin{equation}
    g_{\mu\nu}=\eta_{\mu\nu},
\end{equation}
where the background geometry has no curvature. We write the perturbed spacetime metric as
\begin{equation}
    g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}.
\end{equation}
A small perturbation can describe a gravitational wave in an appropriate weak-field setting. The tensor $h_{\mu\nu}$ is called the metric perturbation. In the chosen Cartesian coordinates, it satisfies
\begin{equation}
    \abs{h_{\mu\nu}}\ll 1.
\end{equation}

\subsection{Inverse metric}

The inverse metric satisfies
\begin{equation}
    g_{\mu\alpha}g^{\alpha\nu}=\delta_{\mu}^{\nu}.
\end{equation}
We know that
\begin{equation}
    g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}.
\end{equation}
Suppose the inverse has the form
\begin{equation}
    g^{\mu\nu}=\eta^{\mu\nu}+k^{\mu\nu}.
\end{equation}
We need to determine $k^{\mu\nu}$. Substituting,
\begin{align}
    (\eta_{\mu\alpha}+h_{\mu\alpha})
    (\eta^{\alpha\nu}+k^{\alpha\nu})
    &=\delta_{\mu}^{\nu},\\
    \eta_{\mu\alpha}\eta^{\alpha\nu}
    +h_{\mu\alpha}\eta^{\alpha\nu}
    +\eta_{\mu\alpha}k^{\alpha\nu}
    +h_{\mu\alpha}k^{\alpha\nu}
    &=\delta_{\mu}^{\nu}.
\end{align}
Discarding the product of perturbations, $h_{\mu\alpha}k^{\alpha\nu}$, gives
\begin{equation}
    \delta_{\mu}^{\nu}
    +h_{\mu\alpha}\eta^{\alpha\nu}
    +\eta_{\mu\alpha}k^{\alpha\nu}
    =\delta_{\mu}^{\nu}.
\end{equation}
Thus,
\begin{equation}
    h_{\mu\alpha}\eta^{\alpha\nu}
    +\eta_{\mu\alpha}k^{\alpha\nu}=0.
\end{equation}
Multiplying by $\eta^{\mu\beta}$ and summing over $\mu$ gives
\begin{equation}
    h^{\beta\nu}+k^{\beta\nu}=0
    \quad\Longrightarrow\quad
    k^{\beta\nu}=-h^{\beta\nu}.
\end{equation}
Therefore, to first order in the perturbation,
\begin{equation}
    \boxed{g^{\mu\nu}=\eta^{\mu\nu}-h^{\mu\nu}.}
\end{equation}

\section{Linearised Christoffel symbols}

The Christoffel symbols are
\begin{equation}
    \Gamma^{\rho}_{\mu\nu}
    =\frac{1}{2}g^{\rho\sigma}
    \left(\partial_{\mu}g_{\sigma\nu}
    +\partial_{\nu}g_{\sigma\mu}
    -\partial_{\sigma}g_{\mu\nu}\right).
\end{equation}
Start with
\begin{equation}
    g_{\sigma\nu}=\eta_{\sigma\nu}+h_{\sigma\nu},
    \qquad
    \partial_{\mu}g_{\sigma\nu}
    =\partial_{\mu}\eta_{\sigma\nu}+\partial_{\mu}h_{\sigma\nu}.
\end{equation}
In Cartesian coordinates, the metric has constant components. Therefore,
\begin{equation}
    \partial_{\mu}\eta_{\sigma\nu}=0,
    \qquad
    \partial_{\mu}g_{\sigma\nu}=\partial_{\mu}h_{\sigma\nu}.
\end{equation}
Substituting the inverse metric and discarding terms of order $h^2$,
\begin{align}
    \Gamma^{\rho}_{\mu\nu}
    &=\frac{1}{2}(\eta^{\rho\sigma}-h^{\rho\sigma})
    \left(\partial_{\mu}h_{\sigma\nu}
    +\partial_{\nu}h_{\sigma\mu}
    -\partial_{\sigma}h_{\mu\nu}\right)\\
    &\simeq \frac{1}{2}\eta^{\rho\sigma}
    \left(\partial_{\mu}h_{\sigma\nu}
    +\partial_{\nu}h_{\sigma\mu}
    -\partial_{\sigma}h_{\mu\nu}\right).
\end{align}
Hence,
\begin{equation}
    \boxed{\Gamma^{\rho}_{\mu\nu}
    =\frac{1}{2}\left(
    \partial_{\mu}h^{\rho}{}_{\nu}
    +\partial_{\nu}h^{\rho}{}_{\mu}
    -\partial^{\rho}h_{\mu\nu}\right).}
\end{equation}

\section{Linearised Riemann curvature tensor}

The Riemann curvature tensor is taken to be
\begin{equation}
    R^{\rho}{}_{\sigma\mu\nu}
    =\partial_{\mu}\Gamma^{\rho}_{\nu\sigma}
    -\partial_{\nu}\Gamma^{\rho}_{\mu\sigma}
    +\Gamma^{\rho}_{\mu\lambda}\Gamma^{\lambda}_{\nu\sigma}
    -\Gamma^{\rho}_{\nu\lambda}\Gamma^{\lambda}_{\mu\sigma}.
\end{equation}
We already know that
\begin{equation}
    \Gamma^{\rho}_{\mu\nu}=O(\partial h).
\end{equation}
Therefore, the products of Christoffel symbols are second order, $O((\partial h)^2)$, and are discarded. Thus,
\begin{equation}
    R^{\rho}{}_{\sigma\mu\nu}
    =\partial_{\mu}\Gamma^{\rho}_{\nu\sigma}
    -\partial_{\nu}\Gamma^{\rho}_{\mu\sigma}.
\end{equation}
Substituting the linearised Christoffel symbols,
\begin{align}
R^{\rho}{}_{\sigma\mu\nu}
=\frac{1}{2}\Big[&
\partial_{\mu}\partial_{\sigma}h^{\rho}{}_{\nu}
+\partial_{\mu}\partial_{\nu}h^{\rho}{}_{\sigma}
-\partial_{\mu}\partial^{\rho}h_{\nu\sigma}\\
&-\partial_{\nu}\partial_{\sigma}h^{\rho}{}_{\mu}
-\partial_{\nu}\partial_{\mu}h^{\rho}{}_{\sigma}
+\partial_{\nu}\partial^{\rho}h_{\mu\sigma}
\Big].
\end{align}
For a sufficiently smooth perturbation, partial derivatives commute. Hence,
\begin{equation}
    \boxed{
    R^{\rho}{}_{\sigma\mu\nu}
    =\frac{1}{2}\left(
    \partial_{\mu}\partial_{\sigma}h^{\rho}{}_{\nu}
    -\partial_{\nu}\partial_{\sigma}h^{\rho}{}_{\mu}
    -\partial_{\mu}\partial^{\rho}h_{\nu\sigma}
    +\partial_{\nu}\partial^{\rho}h_{\mu\sigma}
    \right).}
\end{equation}

\section{Linearised Ricci tensor and Ricci scalar}

The Ricci tensor is
\begin{equation}
    R_{\sigma\nu}=R^{\rho}{}_{\sigma\rho\nu}.
\end{equation}
Setting $\mu=\rho$ in the linearised Riemann tensor,
\begin{equation}
    \boxed{
    R_{\mu\nu}^{(1)}
    =\frac{1}{2}\left(
    \partial_{\rho}\partial_{\mu}h^{\rho}{}_{\nu}
    +\partial_{\rho}\partial_{\nu}h^{\rho}{}_{\mu}
    -\Box h_{\mu\nu}
    -\partial_{\mu}\partial_{\nu}h
    \right),}
\end{equation}
where the trace of the perturbation and the d'Alembertian are defined below. Define
\begin{equation}
    h=\eta^{\mu\nu}h_{\mu\nu}=h^{\mu}{}_{\mu},
    \qquad
    \Box=\eta^{\beta\delta}\partial_{\beta}\partial_{\delta}
    =\partial_{\delta}\partial^{\delta}.
\end{equation}
For coordinates $x^{\mu}=(ct,\mathbf{x})$ and signature $(-,+,+,+)$,
\begin{equation}
    \boxed{\Box=-\frac{1}{c^2}\frac{\partial^2}{\partial t^2}+\nabla^2.}
\end{equation}

The linearised Ricci scalar is
\begin{align}
    R^{(1)}&=g^{\mu\nu}R_{\mu\nu}\\
    &=(\eta^{\mu\nu}-h^{\mu\nu})R_{\mu\nu}.
\end{align}
Since we are considering first-order terms only, the product $h^{\mu\nu}R_{\mu\nu}$ is second order. Therefore,
\begin{align}
    R^{(1)}&=\eta^{\mu\nu}R_{\mu\nu}^{(1)}\\
    &=\frac{1}{2}\eta^{\mu\nu}
    \left(\partial_{\rho}\partial_{\mu}h^{\rho}{}_{\nu}
    +\partial_{\rho}\partial_{\nu}h^{\rho}{}_{\mu}
    -\Box h_{\mu\nu}
    -\partial_{\mu}\partial_{\nu}h\right)\\
    &=\partial_{\mu}\partial_{\nu}h^{\mu\nu}-\Box h.
\end{align}
Thus,
\begin{equation}
    \boxed{R^{(1)}=\partial_{\mu}\partial_{\nu}h^{\mu\nu}-\Box h.}
\end{equation}

\section{Linearised Einstein tensor}

The Einstein tensor is defined by
\begin{equation}
    G_{\mu\nu}=R_{\mu\nu}-\frac{1}{2}g_{\mu\nu}R.
\end{equation}
To first order, this becomes
\begin{equation}
    G_{\mu\nu}^{(1)}=R_{\mu\nu}^{(1)}
    -\frac{1}{2}\eta_{\mu\nu}R^{(1)}.
\end{equation}
Substituting the expressions for the linearised Ricci tensor and scalar,
\begin{align}
G_{\mu\nu}^{(1)}=\frac{1}{2}\Big(&
\partial_{\rho}\partial_{\mu}h^{\rho}{}_{\nu}
+\partial_{\rho}\partial_{\nu}h^{\rho}{}_{\mu}
-\Box h_{\mu\nu}
-\partial_{\mu}\partial_{\nu}h\\
&-\eta_{\mu\nu}\partial_{\alpha}\partial_{\beta}h^{\alpha\beta}
+\eta_{\mu\nu}\Box h\Big).
\end{align}

\section{Trace-reversed perturbation}

Let us construct the trace-reversed perturbation:
\begin{equation}
    \boxed{\bar h_{\mu\nu}
    =h_{\mu\nu}-\frac{1}{2}\eta_{\mu\nu}h.}
\end{equation}
Calculate its trace:
\begin{align}
    \bar h&=\eta^{\mu\nu}\bar h_{\mu\nu}\\
    &=\eta^{\mu\nu}h_{\mu\nu}
    -\frac{1}{2}\eta^{\mu\nu}\eta_{\mu\nu}h\\
    &=h-\frac{1}{2}(4)h\\
    &=-h.
\end{align}
Since $h=-\bar h$, we can rewrite
\begin{equation}
    \boxed{h_{\mu\nu}
    =\bar h_{\mu\nu}-\frac{1}{2}\eta_{\mu\nu}\bar h.}
\end{equation}
Using this, the linearised Einstein tensor can be written as
\begin{equation}
    \boxed{
    G_{\mu\nu}^{(1)}=\frac{1}{2}\left(
    \partial_{\alpha}\partial_{\nu}\bar h^{\alpha}{}_{\mu}
    +\partial_{\alpha}\partial_{\mu}\bar h^{\alpha}{}_{\nu}
    -\Box\bar h_{\mu\nu}
    -\eta_{\mu\nu}\partial_{\alpha}\partial_{\beta}
    \bar h^{\alpha\beta}
    \right).}
\end{equation}

\section{Lorenz gauge and the gravitational wave equation}

Impose the Lorenz gauge condition
\begin{equation}
    \boxed{\partial_{\mu}\bar h^{\mu\nu}=0.}
\end{equation}
Under this condition, the first, second, and fourth terms in the expression for the linearised Einstein tensor vanish. Therefore,
\begin{equation}
    \boxed{G_{\mu\nu}^{(1)}=-\frac{1}{2}\Box\bar h_{\mu\nu}.}
\end{equation}

Using the Einstein field equations,
\begin{equation}
    G_{\mu\nu}=\frac{8\pi G}{c^4}T_{\mu\nu},
\end{equation}
we obtain
\begin{align}
    -\frac{1}{2}\Box\bar h_{\mu\nu}
    &=\frac{8\pi G}{c^4}T_{\mu\nu},\\
    \boxed{\Box\bar h_{\mu\nu}
    =-\frac{16\pi G}{c^4}T_{\mu\nu}.}
\end{align}

\subsection{Vacuum case}

In vacuum,
\begin{equation}
    T_{\mu\nu}=0.
\end{equation}
Therefore,
\begin{equation}
    \boxed{\Box\bar h_{\mu\nu}=0.}
\end{equation}
Using the definition of the d'Alembertian,
\begin{equation}
    -\frac{1}{c^2}\frac{\partial^2\bar h_{\mu\nu}}{\partial t^2}
    +\nabla^2\bar h_{\mu\nu}=0.
\end{equation}
Rearranging,
\begin{equation}
    \boxed{\frac{\partial^2\bar h_{\mu\nu}}{\partial t^2}
    =c^2\nabla^2\bar h_{\mu\nu}.}
\end{equation}
This is the standard wave equation. Its solutions propagate at speed $c$, the speed of light.

\end{document}
