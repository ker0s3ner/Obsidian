Related: [[The Wave Equation]] · [[PDEs]] · [[Classification of Second-Order PDEs]]

---

## First-Order PDEs

For $a(x,y) u_x + b(x,y) u_y = c(x,y,u)$, the **method of characteristics** converts the PDE into a system of ODEs along curves $(x(s), y(s))$ satisfying:

$$\frac{dx}{ds} = a, \qquad \frac{dy}{ds} = b, \qquad \frac{du}{ds} = c$$

Along these **characteristic curves**, $u$ satisfies an ODE — reducing the PDE to a family of 1D problems.

---

## Worked Example

Solve $u_x + u_y = 0$, $u(x,0) = f(x)$.

Characteristics: $\frac{dx}{ds}=1, \frac{dy}{ds}=1 \implies x - y = \text{const}$, and $\frac{du}{ds}=0$ so $u$ is constant along each line $x - y = c$. Thus:

$$u(x,y) = f(x-y)$$

> [!tip] Second-order hyperbolic PDEs
> The same idea generalizes: hyperbolic PDEs like the wave equation have real characteristic curves along which information propagates, which is exactly why d'Alembert's formula has the shape it does.

---

## Characteristic curves

For a first-order PDE $a(x,u)u_x+b(x,u)u_y=c(x,u)$, characteristic curves solve an ODE system along which the PDE reduces to ordinary differential equations. Initial data must be noncharacteristic for a local solution to be uniquely determined in the standard setting. Characteristics can intersect, creating shocks or loss of classical regularity in nonlinear equations. Check compatibility between the initial curve and the principal direction.

## Example: transport equation

For $u_t+c u_x=0$ with initial data $u(0,x)=f(x)$, characteristics satisfy $x(t)=x_0+ct$ and $u$ is constant along them, giving $u(t,x)=f(x-ct)$. For nonlinear transport, characteristic speeds can depend on $u$, causing curves to cross and classical solutions to break down. Entropy or weak solutions are then needed.

---

---

## Noncharacteristic Initial Data

For $a(x,y,u)u_x+b(x,y,u)u_y=c(x,y,u)$, the characteristic ODEs are $x'=a$, $y'=b$, and $u'=c$. Given data on an initial curve $s\mapsto(x_0(s),y_0(s),u_0(s))$, local solvability requires the curve's tangent not to be parallel to the characteristic direction $(a,b)$ at the initial point. If it is characteristic, the data may fail to determine a unique solution or may need a compatibility condition.

For nonlinear transport $u_t+u u_x=0$ with initial profile $u(0,x)=f(x)$, characteristics move at speed $u=f(x_0)$. Thus $x=x_0+t f(x_0)$ and $u=f(x_0)$ along each curve. If $f'$ is negative somewhere, neighboring characteristics can cross in finite time, so the classical solution develops an unbounded gradient even while $u$ remains bounded. A weak entropy solution is then needed to select the physically meaningful continuation.

The characteristic method is local for smooth solutions; it does not by itself resolve shocks or guarantee global regularity.

---

## Practice Problems

1. Solve $u_x - 2u_y = 0$, $u(x,0) = \sin x$ using characteristics.
2. Explain why characteristics can cross for nonlinear first-order PDEs, producing shocks.
3. Find the characteristic curves for $x u_x + y u_y = u$.

---
