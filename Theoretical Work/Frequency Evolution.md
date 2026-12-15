# Gravitational-Wave Frequency Evolution

## 1. Orbital Frequency and Binary Energy

Consider a binary system consisting of two point masses, \(m_1\) and \(m_2\), moving in a circular orbit. Define the total mass of the system as

$$
M=m_1+m_2.
$$

For a Newtonian circular orbit, the orbital angular frequency is

$$
\omega_{\mathrm{orb}}^2=\frac{GM}{r^3},
$$

where \(r\) is the separation between the two masses, \(G\) is Newton's gravitational constant, and \(\omega_{\mathrm{orb}}\) is the orbital angular frequency.

The dominant gravitational-wave (GW) radiation from a circular binary is emitted at twice the orbital frequency. Therefore,

$$
\omega_{\mathrm{GW}}=2\omega_{\mathrm{orb}}.
$$

Squaring this relation gives

$$
\omega_{\mathrm{GW}}^2=4\omega_{\mathrm{orb}}^2.
$$

Using the Newtonian circular-orbit relation,

$$
\omega_{\mathrm{GW}}^2
=4\frac{GM}{r^3}
=\frac{4GM}{r^3}.
$$

Rearranging for the orbital separation,

$$
r^3=\frac{4GM}{\omega_{\mathrm{GW}}^2},
$$

and hence

$$
\boxed{
r=\left(\frac{4GM}{\omega_{\mathrm{GW}}^2}\right)^{1/3}.
}
$$

### 1.1 Newtonian orbital energy as a function of GW frequency

The total Newtonian mechanical energy of a circular binary is

$$
E=-\frac{Gm_1m_2}{2r}.
$$

Substitute the expression for \(r\) in terms of \(\omega_{\mathrm{GW}}\):

$$
E=-\frac{Gm_1m_2}{2}
\left(\frac{4GM}{\omega_{\mathrm{GW}}^2}\right)^{-1/3}.
$$

Taking the power \(-1/3\) inside the parentheses gives

$$
E=-\frac{Gm_1m_2}{2}
\left(\frac{\omega_{\mathrm{GW}}^2}{4GM}\right)^{1/3}.
$$

Separate the factors:

$$
E=-\frac{Gm_1m_2}{2}
\frac{\omega_{\mathrm{GW}}^{2/3}}{4^{1/3}G^{1/3}M^{1/3}}.
$$

Since \(4^{1/3}=2^{2/3}\), the numerical factor in the denominator is

$$
2\,4^{1/3}=2\cdot 2^{2/3}=2^{5/3}.
$$

Also, \(G/G^{1/3}=G^{2/3}\). Thus,

$$
E=-\frac{1}{2^{5/3}}G^{2/3}
\omega_{\mathrm{GW}}^{2/3}
m_1m_2M^{-1/3}.
$$

Using \(M=m_1+m_2\), this can also be written as

$$
\boxed{
E=-\frac{1}{2^{5/3}}G^{2/3}
\omega_{\mathrm{GW}}^{2/3}
m_1m_2(m_1+m_2)^{-1/3}.
}
$$

### 1.2 Time derivative of the orbital energy

The masses are treated as constant in this approximation, so the time dependence of \(E\) enters through \(\omega_{\mathrm{GW}}\). Apply the chain rule:

$$
\frac{dE}{dt}
=\frac{dE}{d\omega_{\mathrm{GW}}}
\frac{d\omega_{\mathrm{GW}}}{dt}.
$$

Differentiate the energy expression:

$$
\frac{dE}{d\omega_{\mathrm{GW}}}
=-\frac{1}{2^{5/3}}G^{2/3}
m_1m_2M^{-1/3}
\frac{2}{3}\omega_{\mathrm{GW}}^{-1/3}.
$$

Combine the numerical factors:

$$
\frac{2}{3\,2^{5/3}}
=\frac{1}{3\,2^{2/3}}.
$$

Therefore,

$$
\boxed{
\frac{dE}{dt}
=-\frac{1}{3\,2^{2/3}}G^{2/3}
\omega_{\mathrm{GW}}^{-1/3}
m_1m_2M^{-1/3}
\frac{d\omega_{\mathrm{GW}}}{dt}.
}
\tag{1}
$$

This relation connects the rate of change of the binary's orbital energy to the rate of change of its GW angular frequency.

---

## 2. Quadrupole Radiation from a Circular Binary

In the weak-field and slow-motion approximation, the total power radiated by an isolated source is given by the quadrupole luminosity formula:

$$
\boxed{
L_{\mathrm{GW}}
=\frac{G}{5c^5}
\left\langle
\dddot{Q}_{ij}\dddot{Q}_{ij}
\right\rangle.
}
\tag{2}
$$

Here:

- \(L_{\mathrm{GW}}\) is the gravitational-wave luminosity, or energy radiated per unit time.
- \(c\) is the speed of light in vacuum.
- Angle brackets denote an average over time.
- Repeated spatial indices \(i,j\) are summed over.
- \(Q_{ij}\) is the symmetric, trace-free mass quadrupole tensor.

The trace-free mass quadrupole tensor is defined by

$$
Q_{ij}
=\int \rho(\mathbf{x},t)
\left(
x_i x_j-\frac{1}{3}\delta_{ij}\mathbf{x}^2
\right)d^3x,
$$

where \(\rho(\mathbf{x},t)\) is the mass density, \(\delta_{ij}\) is the Kronecker delta, and \(\mathbf{x}^2=x_kx_k\).

For two point masses, the integral becomes a sum over the two particles:

$$
Q_{ij}
=\sum_{a=1}^{2}m_a
\left(
x_i^{(a)}x_j^{(a)}
-\frac{1}{3}\delta_{ij}r_a^2
\right),
$$

where \(r_a^2=\mathbf{x}_a\cdot\mathbf{x}_a\).

### 2.1 Quadrupole tensor in the centre-of-mass frame

Choose the centre-of-mass (COM) frame. In this frame, the COM position is the origin:

$$
\mathbf{R}_{\mathrm{cm}}
=\frac{m_1\mathbf{x}_1+m_2\mathbf{x}_2}{m_1+m_2}
=0.
$$

Multiplying by the total mass gives the COM condition

$$
m_1\mathbf{x}_1+m_2\mathbf{x}_2=0.
$$

Define the relative position vector, directed from \(m_2\) to \(m_1\), by

$$
\mathbf{r}=\mathbf{x}_1-\mathbf{x}_2.
$$

We now express the positions of the two masses in terms of \(\mathbf{r}\). From the COM condition,

$$
m_1\mathbf{x}_1=-m_2\mathbf{x}_2,
$$

so

$$
\mathbf{x}_2=-\frac{m_1}{m_2}\mathbf{x}_1.
$$

Substitute this into the definition of the relative position:

$$
\mathbf{r}
=\mathbf{x}_1+\frac{m_1}{m_2}\mathbf{x}_1
=\frac{m_1+m_2}{m_2}\mathbf{x}_1.
$$

Since \(M=m_1+m_2\),

$$
\mathbf{x}_1=\frac{m_2}{M}\mathbf{r}.
$$

Similarly,

$$
\mathbf{x}_2
=\mathbf{x}_1-\mathbf{r}
=\frac{m_2}{M}\mathbf{r}-\mathbf{r}
=-\frac{m_1}{M}\mathbf{r}.
$$

Thus,

$$
\boxed{
\mathbf{x}_1=\frac{m_2}{M}\mathbf{r},
\qquad
\mathbf{x}_2=-\frac{m_1}{M}\mathbf{r}.
}
$$

Substitute these expressions into the point-mass quadrupole tensor:

$$
\begin{aligned}
Q_{ij}
={}&m_1\left[
\frac{m_2^2}{M^2}r_i r_j
-\frac{1}{3}\delta_{ij}\frac{m_2^2}{M^2}r^2
\right]\\
&+m_2\left[
\frac{m_1^2}{M^2}r_i r_j
-\frac{1}{3}\delta_{ij}\frac{m_1^2}{M^2}r^2
\right].
\end{aligned}
$$

Factor out the common trace-free tensor:

$$
Q_{ij}
=\left(
\frac{m_1m_2^2+m_2m_1^2}{M^2}
\right)
\left(
r_i r_j-\frac{1}{3}\delta_{ij}r^2
\right).
$$

The mass factor in parentheses simplifies as

$$
\begin{aligned}
\frac{m_1m_2^2+m_2m_1^2}{M^2}
&=\frac{m_1m_2(m_1+m_2)}{M^2}\\
&=\frac{m_1m_2M}{M^2}\\
&=\frac{m_1m_2}{M}.
\end{aligned}
$$

Define the reduced mass,

$$
\mu=\frac{m_1m_2}{m_1+m_2}
=\frac{m_1m_2}{M}.
$$

The quadrupole tensor therefore takes the compact form

$$
\boxed{
Q_{ij}
=\mu\left(
r_i r_j-\frac{1}{3}\delta_{ij}r^2
\right).
}
$$

### 2.2 Relative motion for a circular orbit

Choose the orbital plane to be the \(xy\)-plane. For a circular orbit, the separation \(r\) is constant, and the relative position vector is

$$
\mathbf{r}(t)=
\begin{pmatrix}
r\cos(\omega_{\mathrm{orb}}t)\\
r\sin(\omega_{\mathrm{orb}}t)\\
0
\end{pmatrix}.
$$

Consequently,

$$
r_x=r\cos(\omega_{\mathrm{orb}}t),
\qquad
r_y=r\sin(\omega_{\mathrm{orb}}t),
\qquad
r_z=0.
$$

The squared separation is

$$
r^2=r_x^2+r_y^2+r_z^2=r^2,
$$

as required for a circular orbit.

Using

$$
Q_{ij}
=\mu\left(r_i r_j-\frac{1}{3}\delta_{ij}r^2\right),
$$

we calculate the independent non-zero components.

For the \(xx\)-component,

$$
\begin{aligned}
Q_{xx}
&=\mu\left(r_x^2-\frac{1}{3}r^2\right)\\
&=\mu r^2\left(\cos^2(\omega_{\mathrm{orb}}t)-\frac{1}{3}\right).
\end{aligned}
$$

Use the trigonometric identity

$$
\cos^2\theta=\frac{1+\cos 2\theta}{2}.
$$

Then

$$
\begin{aligned}
Q_{xx}
&=\mu r^2\left[
\frac{1+\cos(2\omega_{\mathrm{orb}}t)}{2}
-\frac{1}{3}
\right]\\
&=\mu r^2\left[
\frac{1}{2}-\frac{1}{3}
+\frac{1}{2}\cos(2\omega_{\mathrm{orb}}t)
\right]\\
&=\mu r^2\left[
\frac{1}{6}
+\frac{1}{2}\cos(2\omega_{\mathrm{orb}}t)
\right].
\end{aligned}
$$

For the \(yy\)-component,

$$
\begin{aligned}
Q_{yy}
&=\mu\left(r_y^2-\frac{1}{3}r^2\right)\\
&=\mu r^2\left(\sin^2(\omega_{\mathrm{orb}}t)-\frac{1}{3}\right).
\end{aligned}
$$

Using

$$
\sin^2\theta=\frac{1-\cos 2\theta}{2},
$$

we obtain

$$
\begin{aligned}
Q_{yy}
&=\mu r^2\left[
\frac{1-\cos(2\omega_{\mathrm{orb}}t)}{2}
-\frac{1}{3}
\right]\\
&=\mu r^2\left[
\frac{1}{6}
-\frac{1}{2}\cos(2\omega_{\mathrm{orb}}t)
\right].
\end{aligned}
$$

For the \(zz\)-component, \(r_z=0\), so

$$
Q_{zz}
=\mu\left(0-\frac{1}{3}r^2\right)
=-\frac{1}{3}\mu r^2.
$$

For the \(xy\)-component, \(\delta_{xy}=0\), and hence

$$
\begin{aligned}
Q_{xy}=Q_{yx}
&=\mu r_xr_y\\
&=\mu r^2\sin(\omega_{\mathrm{orb}}t)
\cos(\omega_{\mathrm{orb}}t)\\
&=\frac{1}{2}\mu r^2
\sin(2\omega_{\mathrm{orb}}t),
\end{aligned}
$$

where the identity \(2\sin\theta\cos\theta=\sin 2\theta\) was used.

Therefore, the non-zero components are

$$
\boxed{
\begin{aligned}
Q_{xx}
&=\mu r^2\left[
\frac{1}{6}+\frac{1}{2}\cos(2\omega_{\mathrm{orb}}t)
\right],\\
Q_{yy}
&=\mu r^2\left[
\frac{1}{6}-\frac{1}{2}\cos(2\omega_{\mathrm{orb}}t)
\right],\\
Q_{zz}&=-\frac{1}{3}\mu r^2,\\
Q_{xy}=Q_{yx}
&=\frac{1}{2}\mu r^2\sin(2\omega_{\mathrm{orb}}t).
\end{aligned}
}
$$

All other components vanish. As a check, the tensor is trace-free:

$$
Q_{xx}+Q_{yy}+Q_{zz}=0.
$$

### 2.3 Third time derivatives of the quadrupole components

The quadrupole luminosity depends on the third time derivatives of \(Q_{ij}\). Let

$$
\Omega=\omega_{\mathrm{orb}}
$$

temporarily to make the differentiations easier to read. The required derivatives are

$$
\frac{d}{dt}\cos(2\Omega t)=-2\Omega\sin(2\Omega t),
$$

$$
\frac{d^2}{dt^2}\cos(2\Omega t)
=-4\Omega^2\cos(2\Omega t),
$$

$$
\frac{d^3}{dt^3}\cos(2\Omega t)
=8\Omega^3\sin(2\Omega t),
$$

and

$$
\frac{d}{dt}\sin(2\Omega t)=2\Omega\cos(2\Omega t),
$$

$$
\frac{d^2}{dt^2}\sin(2\Omega t)
=-4\Omega^2\sin(2\Omega t),
$$

$$
\frac{d^3}{dt^3}\sin(2\Omega t)
=-8\Omega^3\cos(2\Omega t).
$$

The constant terms in the quadrupole components vanish after differentiation. Thus,

$$
\begin{aligned}
\dddot{Q}_{xx}
&=\frac{1}{2}\mu r^2
\left[8\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t)\right]\\
&=4\mu r^2\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t),
\end{aligned}
$$

and

$$
\begin{aligned}
\dddot{Q}_{yy}
&=-\frac{1}{2}\mu r^2
\left[8\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t)\right]\\
&=-4\mu r^2\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t).
\end{aligned}
$$

Since \(Q_{zz}\) is constant,

$$
\dddot{Q}_{zz}=0.
$$

For the off-diagonal components,

$$
\begin{aligned}
\dddot{Q}_{xy}
=\dddot{Q}_{yx}
&=\frac{1}{2}\mu r^2
\left[-8\omega_{\mathrm{orb}}^3
\cos(2\omega_{\mathrm{orb}}t)\right]\\
&=-4\mu r^2\omega_{\mathrm{orb}}^3
\cos(2\omega_{\mathrm{orb}}t).
\end{aligned}
$$

Collecting the results,

$$
\boxed{
\begin{aligned}
\dddot{Q}_{xx}
&=4\mu r^2\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t),\\
\dddot{Q}_{yy}
&=-4\mu r^2\omega_{\mathrm{orb}}^3
\sin(2\omega_{\mathrm{orb}}t),\\
\dddot{Q}_{zz}&=0,\\
\dddot{Q}_{xy}=\dddot{Q}_{yx}
&=-4\mu r^2\omega_{\mathrm{orb}}^3
\cos(2\omega_{\mathrm{orb}}t).
\end{aligned}
}
$$

### 2.4 Contraction of the third derivatives

The repeated indices in \(\dddot{Q}_{ij}\dddot{Q}_{ij}\) mean that we sum over all ordered pairs \(i,j\). In particular, both \(xy\) and \(yx\) terms must be included:

$$
\begin{aligned}
\dddot{Q}_{ij}\dddot{Q}_{ij}
={}&(\dddot{Q}_{xx})^2
+(\dddot{Q}_{yy})^2
+(\dddot{Q}_{zz})^2\\
&+(\dddot{Q}_{xy})^2
+(\dddot{Q}_{yx})^2.
\end{aligned}
$$

Substitute the third derivatives:

$$
\begin{aligned}
\dddot{Q}_{ij}\dddot{Q}_{ij}
={}&16\mu^2r^4\omega_{\mathrm{orb}}^6
\sin^2(2\omega_{\mathrm{orb}}t)\\
&+16\mu^2r^4\omega_{\mathrm{orb}}^6
\sin^2(2\omega_{\mathrm{orb}}t)\\
&+16\mu^2r^4\omega_{\mathrm{orb}}^6
\cos^2(2\omega_{\mathrm{orb}}t)\\
&+16\mu^2r^4\omega_{\mathrm{orb}}^6
\cos^2(2\omega_{\mathrm{orb}}t).
\end{aligned}
$$

Factor out the common factor:

$$
\begin{aligned}
\dddot{Q}_{ij}\dddot{Q}_{ij}
&=16\mu^2r^4\omega_{\mathrm{orb}}^6
\left[
2\sin^2(2\omega_{\mathrm{orb}}t)
+2\cos^2(2\omega_{\mathrm{orb}}t)
\right]\\
&=32\mu^2r^4\omega_{\mathrm{orb}}^6
\left[
\sin^2(2\omega_{\mathrm{orb}}t)
+\cos^2(2\omega_{\mathrm{orb}}t)
\right].
\end{aligned}
$$

Using \(\sin^2\theta+\cos^2\theta=1\),

$$
\boxed{
\dddot{Q}_{ij}\dddot{Q}_{ij}
=32\mu^2r^4\omega_{\mathrm{orb}}^6.
}
$$

This expression is constant in time for a circular orbit. Its time average is therefore the same expression:

$$
\left\langle
\dddot{Q}_{ij}\dddot{Q}_{ij}
\right\rangle
=32\mu^2r^4\omega_{\mathrm{orb}}^6.
$$

Substituting this result into the quadrupole luminosity formula (2),

$$
\begin{aligned}
L_{\mathrm{GW}}
&=\frac{G}{5c^5}
\left(32\mu^2r^4\omega_{\mathrm{orb}}^6\right)\\
&=\frac{32G}{5c^5}
\mu^2r^4\omega_{\mathrm{orb}}^6.
\end{aligned}
$$

Hence,

$$
\boxed{
L_{\mathrm{GW}}
=\frac{32G}{5c^5}
\mu^2r^4\omega_{\mathrm{orb}}^6.
}
\tag{3}
$$

---

## 3. Luminosity in Terms of the Binary Masses and Separation

For a Newtonian circular binary,

$$
\omega_{\mathrm{orb}}^2=\frac{GM}{r^3}.
$$

Therefore,

$$
\omega_{\mathrm{orb}}^6
=\left(\omega_{\mathrm{orb}}^2\right)^3
=\left(\frac{GM}{r^3}\right)^3
=\frac{G^3M^3}{r^9}.
$$

Substitute this into Eq. (3):

$$
\begin{aligned}
L_{\mathrm{GW}}
&=\frac{32G}{5c^5}\mu^2r^4
\left(\frac{GM}{r^3}\right)^3\\
&=\frac{32G}{5c^5}\mu^2r^4
\frac{G^3M^3}{r^9}\\
&=\frac{32G^4}{5c^5}
\frac{\mu^2M^3}{r^5}.
\end{aligned}
$$

Using the reduced mass,

$$
\mu=\frac{m_1m_2}{M},
$$

we have

$$
\mu^2M^3
=\frac{m_1^2m_2^2}{M^2}M^3
=m_1^2m_2^2M.
$$

Consequently,

$$
\boxed{
L_{\mathrm{GW}}
=\frac{32G^4}{5c^5}
\frac{m_1^2m_2^2M}{r^5}.
}
\tag{4}
$$

This gives the leading-order GW luminosity directly in terms of the component masses and their separation.

---

## 4. Energy Balance and Frequency Evolution

The GW luminosity is the energy carried away by gravitational radiation per unit time. If the binary loses orbital energy only through this radiation, energy balance gives

$$
\boxed{
L_{\mathrm{GW}}=-\frac{dE}{dt}.
}
$$

The minus sign appears because the orbital energy becomes more negative as the binary loses energy.

Using Eq. (4),

$$
\frac{dE}{dt}
=-\frac{32G^4}{5c^5}
\frac{m_1^2m_2^2M}{r^5}.
$$

From Section 1,

$$
r=\left(\frac{4GM}{\omega_{\mathrm{GW}}^2}\right)^{1/3}.
$$

Raise this expression to the fifth power:

$$
r^5
=\left(\frac{4GM}{\omega_{\mathrm{GW}}^2}\right)^{5/3}.
$$

Taking its reciprocal,

$$
\frac{1}{r^5}
=\left(\frac{\omega_{\mathrm{GW}}^2}{4GM}\right)^{5/3}.
$$

Substitute this into the energy-loss equation:

$$
\begin{aligned}
\frac{dE}{dt}
={}&-\frac{32G^4}{5c^5}m_1^2m_2^2M
\left(\frac{\omega_{\mathrm{GW}}^2}{4GM}\right)^{5/3}\\
={}&-\frac{32G^4}{5c^5}m_1^2m_2^2M
\frac{\omega_{\mathrm{GW}}^{10/3}}
{4^{5/3}G^{5/3}M^{5/3}}.
\end{aligned}
$$

Now simplify the powers separately:

$$
\frac{32}{4^{5/3}}
=\frac{2^5}{(2^2)^{5/3}}
=2^{5-10/3}
=2^{5/3},
$$

$$
G^4/G^{5/3}=G^{7/3},
$$

and

$$
M/M^{5/3}=M^{-2/3}.
$$

Thus,

$$
\boxed{
\frac{dE}{dt}
=-\frac{2^{5/3}}{5}\frac{G^{7/3}}{c^5}
m_1^2m_2^2M^{-2/3}
\omega_{\mathrm{GW}}^{10/3}.
}
\tag{5}
$$

### 4.1 Equating the two expressions for the energy derivative

Equation (1) gives the energy derivative in terms of the frequency derivative:

$$
\frac{dE}{dt}
=-\frac{1}{3\,2^{2/3}}G^{2/3}
\omega_{\mathrm{GW}}^{-1/3}
m_1m_2M^{-1/3}
\frac{d\omega_{\mathrm{GW}}}{dt}.
$$

Equation (5) gives the energy loss due to GW emission. Equate the two:

$$
\begin{aligned}
&-\frac{1}{3\,2^{2/3}}G^{2/3}
\omega_{\mathrm{GW}}^{-1/3}
m_1m_2M^{-1/3}
\frac{d\omega_{\mathrm{GW}}}{dt}\\
&\qquad
=-\frac{2^{5/3}}{5}\frac{G^{7/3}}{c^5}
m_1^2m_2^2M^{-2/3}
\omega_{\mathrm{GW}}^{10/3}.
\end{aligned}
$$

Cancel the common minus signs. To isolate \(d\omega_{\mathrm{GW}}/dt\), multiply both sides by

$$
3\,2^{2/3}G^{-2/3}
\omega_{\mathrm{GW}}^{1/3}
(m_1m_2)^{-1}M^{1/3}.
$$

This gives

$$
\begin{aligned}
\frac{d\omega_{\mathrm{GW}}}{dt}
={}&
\frac{3\,2^{2/3}2^{5/3}}{5}
\frac{G^{7/3}}{G^{2/3}}
\frac{1}{c^5}
\frac{m_1^2m_2^2}{m_1m_2}\\
&\times
M^{-2/3}M^{1/3}
\omega_{\mathrm{GW}}^{10/3}
\omega_{\mathrm{GW}}^{1/3}.
\end{aligned}
$$

Combine the powers:

$$
2^{2/3}2^{5/3}=2^{7/3},
\qquad
G^{7/3}/G^{2/3}=G^{5/3},
$$

$$
\frac{m_1^2m_2^2}{m_1m_2}=m_1m_2,
\qquad
M^{-2/3}M^{1/3}=M^{-1/3},
$$

and

$$
\omega_{\mathrm{GW}}^{10/3}
\omega_{\mathrm{GW}}^{1/3}
=\omega_{\mathrm{GW}}^{11/3}.
$$

Therefore,

$$
\boxed{
\frac{d\omega_{\mathrm{GW}}}{dt}
=\frac{3\,2^{7/3}}{5}
\left(\frac{G}{c^3}\right)^{5/3}
\frac{m_1m_2}{(m_1+m_2)^{1/3}}
\omega_{\mathrm{GW}}^{11/3}.
}
\tag{6}
$$

This is the leading-order evolution equation for the GW angular frequency of a circular binary.

---

## 5. Chirp Mass and the Frequency-Evolution Equation

The mass combination appearing in Eq. (6) can be expressed using a single parameter called the **chirp mass**. Define it by

$$
\boxed{
\mathcal{M}_c
\equiv
\frac{(m_1m_2)^{3/5}}{(m_1+m_2)^{1/5}}.
}
$$

Raise both sides to the power \(5/3\):

$$
\begin{aligned}
\mathcal{M}_c^{5/3}
&=
\left[
\frac{(m_1m_2)^{3/5}}
{(m_1+m_2)^{1/5}}
\right]^{5/3}\\
&=
\frac{(m_1m_2)^{(3/5)(5/3)}}
{(m_1+m_2)^{(1/5)(5/3)}}\\
&=
\frac{m_1m_2}{(m_1+m_2)^{1/3}}.
\end{aligned}
$$

Thus,

$$
\boxed{
\mathcal{M}_c^{5/3}
=\frac{m_1m_2}{(m_1+m_2)^{1/3}}.
}
$$

Substitute this into Eq. (6):

$$
\boxed{
\frac{d\omega_{\mathrm{GW}}}{dt}
=\frac{3\,2^{7/3}}{5}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
\omega_{\mathrm{GW}}^{11/3}.
}
\tag{7}
$$

### 5.1 Convert angular frequency to ordinary frequency

Angular frequency and ordinary frequency are related by

$$
\omega_{\mathrm{GW}}=2\pi f_{\mathrm{GW}},
$$

where \(f_{\mathrm{GW}}\) is measured in cycles per second (hertz).

Since \(2\pi\) is constant,

$$
\frac{d\omega_{\mathrm{GW}}}{dt}
=2\pi\frac{df_{\mathrm{GW}}}{dt}.
$$

Substitute these relations into Eq. (7):

$$
2\pi\frac{df_{\mathrm{GW}}}{dt}
=\frac{3\,2^{7/3}}{5}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
(2\pi f_{\mathrm{GW}})^{11/3}.
$$

Expand the frequency factor:

$$
(2\pi f_{\mathrm{GW}})^{11/3}
=2^{11/3}\pi^{11/3}f_{\mathrm{GW}}^{11/3}.
$$

Divide both sides by \(2\pi\):

$$
\frac{df_{\mathrm{GW}}}{dt}
=\frac{3}{5}
2^{7/3}2^{11/3-1}
\pi^{11/3-1}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
f_{\mathrm{GW}}^{11/3}.
$$

The powers simplify as

$$
2^{7/3}2^{11/3-1}
=2^{7/3+11/3-1}
=2^{18/3-1}
=2^5=32,
$$

and

$$
3\times 32=96,
\qquad
\pi^{11/3-1}=\pi^{8/3}.
$$

Therefore, the leading-order GW frequency-evolution equation is

$$
\boxed{
\frac{df_{\mathrm{GW}}}{dt}
=\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
f_{\mathrm{GW}}^{11/3}.
}
\tag{8}
$$

This equation describes the inspiral chirp: as the binary loses orbital energy, its orbital separation decreases and its GW frequency increases.

---

## 6. Time-Domain Solution

We now solve Eq. (8) to obtain the GW frequency as an explicit function of time.

For convenience, define the constant

$$
A=\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}.
$$

Then Eq. (8) becomes

$$
\frac{df_{\mathrm{GW}}}{dt}
=A f_{\mathrm{GW}}^{11/3}.
$$

### 6.1 Separate the variables

Move all frequency-dependent terms to the left-hand side and all time-dependent terms to the right-hand side:

$$
f_{\mathrm{GW}}^{-11/3}\,df_{\mathrm{GW}}=A\,dt.
$$

Integrate both sides:

$$
\int f_{\mathrm{GW}}^{-11/3}\,df_{\mathrm{GW}}
=\int A\,dt.
$$

Since \(A\) is constant,

$$
\int f_{\mathrm{GW}}^{-11/3}\,df_{\mathrm{GW}}
=At+C_1,
$$

where \(C_1\) is an integration constant.

Using the power rule,

$$
\int f^{-11/3}\,df
=\frac{f^{-11/3+1}}{-11/3+1}
=-\frac{3}{8}f^{-8/3}.
$$

Therefore,

$$
-\frac{3}{8}f_{\mathrm{GW}}^{-8/3}
=At+C_1.
$$

Multiply both sides by \(-8/3\):

$$
f_{\mathrm{GW}}^{-8/3}
=-\frac{8A}{3}t+C,
$$

where \(C=-8C_1/3\) is another integration constant. Substitute the value of \(A\):

$$
\begin{aligned}
f_{\mathrm{GW}}^{-8/3}
&=-\frac{8}{3}
\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t+C\\
&=-\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t+C.
\end{aligned}
$$

Hence,

$$
\boxed{
f_{\mathrm{GW}}^{-8/3}
=-\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t+C.
}
\tag{9}
$$

### 6.2 Introduce the coalescence time

The **coalescence time**, denoted by \(t_c\), is the formal time at which this leading-order inspiral solution predicts that the frequency diverges. It is found by setting the right-hand side of Eq. (9) to zero:

$$
-\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t_c+C=0.
$$

Solving for \(C\),

$$
\boxed{
C=\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t_c.
}
$$

Substitute this integration constant back into Eq. (9):

$$
\begin{aligned}
f_{\mathrm{GW}}^{-8/3}
={}&-\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t\\
&+\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}t_c.
\end{aligned}
$$

Factor out the common coefficient:

$$
\boxed{
f_{\mathrm{GW}}^{-8/3}
=\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
(t_c-t).
}
\tag{10}
$$

### 6.3 Solve for the frequency

Raise both sides of Eq. (10) to the power \(-3/8\):

$$
f_{\mathrm{GW}}
=
\left[
\frac{256}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
(t_c-t)
\right]^{-3/8}.
$$

Apply the exponent \(-3/8\) to each factor:

$$
\begin{aligned}
f_{\mathrm{GW}}(t)
={}&
\left(\frac{256}{5}\right)^{-3/8}
\left(\pi^{8/3}\right)^{-3/8}\\
&\times
\left[
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
\right]^{-3/8}
(t_c-t)^{-3/8}.
\end{aligned}
$$

Simplify each factor:

$$
\left(\frac{256}{5}\right)^{-3/8}
=\left(\frac{5}{256}\right)^{3/8},
$$

$$
\left(\pi^{8/3}\right)^{-3/8}
=\pi^{-1},
$$

and

$$
\left[
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
\right]^{-3/8}
=
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{-5/8}.
$$

The resulting time-domain frequency evolution is

$$
\boxed{
f_{\mathrm{GW}}(t)
=\frac{1}{\pi}
\left(\frac{5}{256}\right)^{3/8}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{-5/8}
(t_c-t)^{-3/8}.
}
\tag{11}
$$

Equivalently, the mass-dependent factor may be written as

$$
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{-5/8}
=
\left(\frac{c^3}{G\mathcal{M}_c}\right)^{5/8}.
$$

Thus,

$$
\boxed{
f_{\mathrm{GW}}(t)
=\frac{1}{\pi}
\left(\frac{5}{256}\right)^{3/8}
\left(\frac{c^3}{G\mathcal{M}_c}\right)^{5/8}
(t_c-t)^{-3/8}.
}
$$

**Correction to the supplied final line:** the exponent of \(G\mathcal{M}_c/c^3\) must be \(-5/8\), not \(+5/8\). This follows directly from raising Eq. (10) to the power \(-3/8\). The positive exponent in the supplied expression would also give the wrong mass dependence and dimensions.

The solution is a leading-order inspiral result. Its formal divergence at \(t=t_c\) signals the breakdown of this approximation near merger; it does not describe the actual merger or post-merger evolution.

---

## 7. Physical Interpretation and Important Results

### 7.1 Why the frequency increases

The binary emits gravitational waves and loses orbital energy:

$$
\frac{dE}{dt}=-L_{\mathrm{GW}}<0.
$$

For a Newtonian circular orbit,

$$
E=-\frac{Gm_1m_2}{2r}.
$$

As the binary loses energy, its orbital separation decreases. Kepler's relation,

$$
\omega_{\mathrm{orb}}^2=\frac{GM}{r^3},
$$

then implies that the orbital angular frequency increases. Since

$$
\omega_{\mathrm{GW}}=2\omega_{\mathrm{orb}},
$$

the GW frequency also increases. This increasing frequency is called the **chirp**.

### 7.2 Summary of the principal equations

| Quantity | Expression |
|---|---|
| Total mass | \(M=m_1+m_2\) |
| Reduced mass | \(\displaystyle \mu=\frac{m_1m_2}{M}\) |
| Chirp mass | \(\displaystyle \mathcal{M}_c=\frac{(m_1m_2)^{3/5}}{M^{1/5}}\) |
| GW and orbital angular frequencies | \(\omega_{\mathrm{GW}}=2\omega_{\mathrm{orb}}\) |
| Newtonian circular-orbit relation | \(\displaystyle \omega_{\mathrm{orb}}^2=\frac{GM}{r^3}\) |
| Quadrupole luminosity | \(\displaystyle L_{\mathrm{GW}}=\frac{G}{5c^5}\left\langle\dddot Q_{ij}\dddot Q_{ij}\right\rangle\) |
| Circular-binary luminosity | \(\displaystyle L_{\mathrm{GW}}=\frac{32G}{5c^5}\mu^2r^4\omega_{\mathrm{orb}}^6\) |
| Luminosity in terms of masses and separation | \(\displaystyle L_{\mathrm{GW}}=\frac{32G^4}{5c^5}\frac{m_1^2m_2^2M}{r^5}\) |
| GW frequency evolution | \(\displaystyle \frac{df_{\mathrm{GW}}}{dt}=\frac{96}{5}\pi^{8/3}\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}f_{\mathrm{GW}}^{11/3}\) |
| Time-domain frequency | \(\displaystyle f_{\mathrm{GW}}(t)=\frac{1}{\pi}\left(\frac{5}{256}\right)^{3/8}\left(\frac{G\mathcal{M}_c}{c^3}\right)^{-5/8}(t_c-t)^{-3/8}\) |

### 7.3 Assumptions and scope

The derivation uses the following assumptions:

1. The binary consists of two point masses.
2. The orbit is circular.
3. The orbital dynamics are Newtonian.
4. The emitted radiation is calculated using the leading-order mass-quadrupole formula.
5. The system is in the weak-field, slow-motion regime in which the quadrupole approximation applies.
6. The orbital energy loss is assumed to be entirely due to gravitational-wave emission.
7. The component masses are constant during the inspiral.

The frequency-evolution equation and its time-domain solution are therefore leading-order results. They do not include post-Newtonian corrections, eccentricity, spin effects, tidal effects, or the detailed dynamics of the merger.

---

## 8. Final Result

For a quasi-Newtonian, circular binary whose orbital energy loss is governed by leading-order quadrupole radiation, the gravitational-wave frequency evolves according to

$$
\boxed{
\frac{df_{\mathrm{GW}}}{dt}
=\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{5/3}
f_{\mathrm{GW}}^{11/3}.
}
$$

Integrating this equation gives

$$
\boxed{
f_{\mathrm{GW}}(t)
=\frac{1}{\pi}
\left(\frac{5}{256}\right)^{3/8}
\left(\frac{G\mathcal{M}_c}{c^3}\right)^{-5/8}
(t_c-t)^{-3/8}.
}
$$

The chirp mass \(\mathcal{M}_c\) controls the leading-order rate of frequency increase. The frequency rises as the coalescence time is approached, following the power law \(f_{\mathrm{GW}}\propto(t_c-t)^{-3/8}\) within the validity of the leading-order inspiral approximation.
