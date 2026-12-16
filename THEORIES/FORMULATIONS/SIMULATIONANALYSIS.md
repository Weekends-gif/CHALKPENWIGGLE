# 物理量分析

## $F_\tau$

$$
\dot{\theta}^2 = \frac{}{}
$$
## $F_n$

### 约束A：质心为握点且水平位置 $x_c$ 不变

我们对 $F_n$ 的分析在地面上进行，因而我们可以采用从竖直方向的直线运动方程和末端在地面上的几何约束推出：
$$
\begin{align}
    F_n &= m \ddot{y_c} + F_y\nonumber \\
    &= -ml \cdot ( \sin\theta\cdot\dot{\theta}^2-\cos\theta\cdot\ddot{\theta}) + F_y \nonumber \\
    &= -ml\cdot \left(\sin\theta\cdot\dot{\theta}^2-\frac{1}{2}\cos\theta \cdot \frac{\mathrm{d}(\dot{\theta}^2)}{\mathrm{d}\theta} \right) + F_y
\end{align}
$$
这个方程是普适的（仅限末端在地面且握点水平位置不变的情况下），即无论对于滑动 $\Phi _1$ 、 $\Phi _1 '$ ，亦或是黏着运动 $\Phi _2$ 都是成立的。我们用 $\Phi$ 代替 $\dot{\theta}^2$ 就可以把 $F_n$ 写为一个关于 $\theta$ 和 $\Phi$ （即 $\dot{\theta}^2$ ）的函数，也可改写为 $\theta$ 和 $\dot{\theta}$ 的函数：
$$
\begin{align}
    F_n &= -ml\cdot \left(\sin\theta\cdot \Phi -\frac{1}{2}\cos\theta \cdot \frac{\mathrm{d} \Phi}{\mathrm{d}\theta} \right) + F_y
\end{align}
$$
或者
$$
\begin{align}
    F_n &= -ml\varphi\cdot \left(\varphi\sin\theta -\frac{\mathrm{d} \varphi}{\mathrm{d}\theta}\cos\theta \right) + F_y
\end{align}
$$
这是以能量空间或相空间参数和这个空间上的斜率场为自变量的函数，因而我们需要代入特定的微分方程才能给出它的二维函数表达。

在滑动运动中我们可以算出：
$$
\begin{align}
    F_n &= -ml\cdot \left[\sin\theta\cdot \dot{\theta }^2 - \frac{\cos\theta}{I_1} \cdot \left(I_2\dot{\theta }^2+k_R(\theta -\theta _\mu)  +\eta _{\theta} \dot{\theta}\right)  \right] + F_y \nonumber \\
    &= -ml\cdot \left[\left(\cos\theta \cdot \frac{I_2}{I_1} + \sin\theta\right)\cdot \dot{\theta }^2 + \frac{\eta _{\theta}}{I_1} \dot{\theta} + \frac{k_R}{I_1}(\theta -\theta _\mu)    \right] + F_y
\end{align}
$$
在黏着运动中我们可以算出：
$$
\begin{align}
    F_n = -\frac{m {v_0}^2}{l} \csc^3\theta +F_y
\end{align}
$$

#### 滑动

$$
r_{\mu} m l^2 \sin \theta \cdot \dot{\theta }^2+k_R(\theta -\theta _0) - r_{\mu} F_y l +\eta _{\theta} \dot{\theta}=0
$$

$$
\dot{\theta }^2 = -\frac{k_R(\theta -\theta _0) - r_{\mu} F_y l +\eta _{\theta} \dot{\theta}}{r _{\mu} ml^2 \sin 
\theta}
$$



# 参数分析