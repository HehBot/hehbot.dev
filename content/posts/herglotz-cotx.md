---
date: '2026-08-27T18:51:08+05:30'
title: "Herglotz's trick and cot(x)"
slug: "herglotz-cotx"
post_num: 1
---
We will retrace the steps laid out in [this nice exposition](https://www.youtube.com/watch?v=To6NpTSqREw) of [Herglotz's](https://en.wikipedia.org/wiki/Gustav_Herglotz) trick for the following identity
$$
\cot(x) = \frac{1}{x} + \sum\limits_{k=1}^\infty\left(\frac{1}{x+k\pi}+\frac{1}{x-k\pi}\right)
$$

## Notation
Let us define $f_n: \R \setminus \{ n \pi \mid n \in \Z_{\neq 0} \} \rightarrow \R $ as
$$
f_n(x) = \sum\limits_{k=1}^n\left(\frac{1}{x+k\pi}+\frac{1}{x-k\pi}\right)
$$
and $f: \R \setminus \{ n \pi \mid n \in \Z \} \rightarrow \R $ as
$$
f(x) = \frac{1}{x} + \lim_{n\rightarrow\infty}f_n(x)
$$

## Continuity

Now for $ x \in \left[-\frac{\pi}{2},\frac{\pi}{2}\right] $ and $ k \geq 1 $ let
$$
a_k(x) = \frac{1}{x+k\pi} + \frac{1}{x-k\pi}
$$
Then
$$
\begin{aligned}
|a_k(x)| &= \left|\frac{1}{x+k\pi}+\frac{1}{x-k\pi}\right| \\
 &\leq \left|\frac{1}{\frac{\pi}{2}+k\pi}+\frac{1}{\frac{\pi}{2}-k\pi}\right| \\
 &= \frac{2}{\pi}\left(\frac{1}{2k-1}-\frac{1}{2k+1}\right)
\end{aligned}
$$
The right hand side is independent of $x$, and
$$
\begin{aligned}
\sum\limits_{k=1}^\infty\frac{2}{\pi}\left(\frac{1}{2k-1}-\frac{1}{2k+1}\right) = \frac{2}{\pi} < \infty
\end{aligned}
$$

Therefore, by the Weierstrass M-test, the series
$$
\sum\limits_{k=1}^\infty a_k(x)
$$

converges [uniformly](https://en.wikipedia.org/wiki/Uniform_convergence) on $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$, and the convergence is [absolute](https://en.wikipedia.org/wiki/Absolute_convergence).

Moreover, for each fixed $x\not\in\pi\Z$,
$$
|a_k(x)| = \frac{2|x|}{|k^2\pi^2-x^2|} = \mathcal{O}(1/k^2)
$$
so the series converges absolutely pointwise. Hence $f$ is well-defined on its entire domain.

Since $f_n$ is continuous on $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$, we infer that $\lim\limits_{n\rightarrow\infty}f_n$ is also continuous on the same interval.

Therefore, $f$ is continuous on $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]\setminus\{0\}$.

## Periodicity
For $x\in \R \setminus \{ n \pi \mid n \in \Z \}$,
$$
\begin{aligned}
\frac{1}{x+\pi} + f_n(x+\pi) &= \frac{1}{x+\pi} + \sum\limits_{k=1}^n\left(\frac{1}{x+(k+1)\pi} + \frac{1}{x-(k-1)\pi}\right) \\
&= \cancel{\frac{1}{x+\pi}} + \frac{1}{x+(n+1)\pi} + \frac{1}{x} - \cancel{\frac{1}{x+\pi}} - \frac{1}{x-n\pi} + \sum\limits_{k=1}^n\left(\frac{1}{x+k\pi} + \frac{1}{x-k\pi}\right) \\
&= \frac{1}{x} + f_n(x) + \frac{1}{x+(n+1)\pi} - \frac{1}{x-n\pi}
\end{aligned}
$$
Thus, as $n\rightarrow\infty$,
$$
f(x+\pi) = f(x)
$$
and so $f$ is periodic with period $\pi$. This also extends the continuity of $f$ to its entire domain.

## Double-angle identity
Now we show that $2f(2x) = f(x) + f(x+\frac{\pi}{2})$ for $x\not\in\frac{\pi}{2}\Z$.

Consider
$$
\begin{aligned}
2\left(\frac{1}{2x} + f_{2n}(2x)\right) &= \frac{1}{x} + \sum\limits_{k=1}^{2n}\left(\frac{1}{x+\frac{k}{2}\pi} + \frac{1}{x - \frac{k}{2}\pi}\right)
\end{aligned}
$$
Let's split the sum into sums with even and odd $k$.
$$
\begin{aligned}
2\left(\frac{1}{2x} + f_{2n}(2x)\right) &= \frac{1}{x} + \sum\limits_{k=1}^{n}\left(\frac{1}{x+\frac{2k}{2}\pi} + \frac{1}{x-\frac{2k}{2}\pi}\right) + \sum\limits_{k=1}^{n}\left(\frac{1}{x+\frac{2k-1}{2}\pi} + \frac{1}{x-\frac{2k-1}{2}\pi}\right) \\
 &= \frac{1}{x} + \sum\limits_{k=1}^{n}\left(\frac{1}{x+k\pi} + \frac{1}{x-k\pi}\right) + \sum\limits_{k=1}^{n}\left(\frac{1}{x+\frac{\pi}{2}+(k-1)\pi} + \frac{1}{x+\frac{\pi}{2}-k\pi}\right) \\
 &= \frac{1}{x} + f_n(x) + \frac{1}{x+\frac{\pi}{2}} + f_n(x+\tfrac{\pi}{2}) - \frac{1}{x+\frac{\pi}{2}+n\pi}
\end{aligned}
$$

Thus, in the limit $n\rightarrow\infty$, the last term goes to $0$ and we get
$$
2f(2x) = f(x) + f(x+\tfrac{\pi}{2})
$$

## Herglotz's trick
So far, we have shown that
 - $f$ is continuous on its domain,
 - $f$ is periodic with period $\pi$, and
 - $f$ obeys the above double-angle identity.

Recall that $\cot$ has the same domain and has the above three properties as well.

So $h(x) = f(x) - \cot(x)$ with the same domain also satisfies the above three properties.

If we can show that $h$ is 0 everywhere in its domain we will be done. This is where we use Herglotz's trick.

Consider the interval $[-\frac{\pi}{2},\frac{\pi}{2}]$. $h$ is defined everywhere in this interval except at 0. Let us investigate the limit of $h$ as we go to 0.

We know that $\lim\limits_{x\rightarrow 0} (\frac{1}{x} - \cot(x)) = 0$, and that $\lim\limits_{x\rightarrow 0} \sum\limits_{k=1}^\infty \left(\frac{1}{x+k\pi}+\frac{1}{x-k\pi}\right) = 0$ (we can exchange the sum and the limit by uniform convergence.) Thus we conclude that

$$
\lim\limits_{x\rightarrow 0} h(x) = \lim\limits_{x\rightarrow 0} \left(\frac{1}{x} - \cot(x) + \sum\limits_{k=1}^\infty \left(\frac{1}{x+k\pi}+\frac{1}{x-k\pi}\right)\right) = 0
$$

Consider now the function $h^*:\R\rightarrow\R$, defined as
$$
h^*(x) = \begin{cases}
 h(x) & x\not\in \pi\Z\\
 0 & x\in\pi\Z
\end{cases}
$$

By the periodicity of $h$, its continuity on its domain, and its vanishing limit at 0, we conclude that $h^*$ is continuous on $\R$.

We can now use the [Extreme Value Theorem](https://en.wikipedia.org/wiki/Extreme_value_theorem) on the interval $[0,\pi]$.

Let $x_0\in[0,\pi]$ be the value where $h^*$ attains its maximum in $[0,\pi]$, and let this maximum value be $M$. Using the double-angle identity,
$$
\begin{aligned}
2h^*(x_0) &= h^*(\tfrac{x_0}{2}) + h^*(\tfrac{x_0+\pi}{2}) \\
M &= \frac{h^*(\tfrac{x_0}{2}) + h^*(\tfrac{x_0+\pi}{2})}{2} 
\end{aligned}
$$

If $h^*(\tfrac{x_0}{2}) < M$ then $h^*(\tfrac{x_0+\pi}{2}) > M$ which is a contradiction, and we know $h^*(\tfrac{x_0}{2}) \leq M$. Thus we conclude that $h^*(\frac{x_0}{2}) = M$.

The same argument can be repeated to show that for each $n\in\N$
$$
h^*\left(\frac{x_0}{2^n}\right) = M
$$
Since $h^*$ is continuous, we can now take the limit $n\rightarrow\infty$ and conclude that
$$
M = h^*(0) = 0
$$

Thus the maximum value of $h^*$ over $[0,\pi]$ is 0. The dual of the above steps show that the minimum value over the same interval is also 0. Thus by periodicity of $h^*$ we conclude it is 0 on $R$ and thus,

for all $x\in\R\setminus\pi\Z$,
$$
\boxed{f(x) = \cot(x)}
$$

Herglotz's "trick" was the propagation of the extreme values to a known vanishing point.
