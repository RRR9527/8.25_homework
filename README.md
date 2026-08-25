# 作业

### 一、基本题

1.1 

$$\
\begin{align*}
    R &= R(Y_A, \psi) \times R(X_A, \phi) \times R(Z_B, \theta) \\
    &= 
    \begin{bmatrix}
        \cos \psi & 0 & \sin \psi \\ 
        0 & 1 & 0 \\
        -\sin \psi & 0 & \cos \psi
    \end{bmatrix}
    \begin{bmatrix}
        1 & 0 & 0 \\
        0 & \cos \phi & -\sin \phi \\
        0 & \sin \phi & \cos \phi \\
    \end{bmatrix}
    \begin{bmatrix}
        \cos \theta & -\sin \theta & 0 \\
        \sin \theta & \cos \theta & 0 \\
        0 & 0 & 1 \\
    \end{bmatrix}
\end{align*}
$$

1.2 

$$\
\begin{align*}
    R &= R(Z_A, \alpha) \times R(Z_A, \theta) \times R(X_A, \phi) \times R(X_B, \psi) \\
    &= 
    \begin{bmatrix}
        \cos \alpha & -\sin \alpha & 0 \\
        \sin \alpha & \cos \alpha & 0 \\
        0 & 0 & 1 \\
    \end{bmatrix}
    \begin{bmatrix}
        \cos \theta & -\sin \theta & 0 \\
        \sin \theta & \cos \theta & 0 \\
        0 & 0 & 1 \\
    \end{bmatrix}
    \begin{bmatrix}
        1 & 0 & 0 \\
        0 & \cos \phi & -\sin \phi \\
        0 & \sin \phi & \cos \phi \\
    \end{bmatrix}
    \begin{bmatrix}
        1 & 0 & 0 \\
        0 & \cos \psi & -\sin \psi \\
        0 & \sin \psi & \cos \psi \\
    \end{bmatrix}
\end{align*}
$$

1.3 

$$
R = 
\begin{bmatrix}
    0 & 0 & -1 \\
    0 & 1 & 0 \\
    1 & 0 & 0 \\    
\end{bmatrix}
\begin{bmatrix}
    1 & 0 & 0 \\
    0 & 0 & -1 \\
    0 & 1 & 0 \\    
\end{bmatrix}
=
\begin{bmatrix}
    0 & -1 & 0 \\
    0 & 0 & -1 \\
    1 & 0 & 0 \\    
\end{bmatrix}
$$

图片如下：



1.4 


$$R_3^2 = R_1^2 \times R_3^1 = (R_2^1)^T \times R_3^1 $$

$$
R_3^2 = 
\begin{bmatrix}
    1 & 0 & 0 \\
    0 & \frac{1}{2} & \frac{\sqrt{3}}{2} \\ 
    0 & -\frac{\sqrt{3}}{2} & \frac{1}{2}
\end{bmatrix}
\begin{bmatrix}
    0 & 0 & -1 \\
    0 & 1 & 0 \\
    1 & 0 & 0 \\    
\end{bmatrix}
= 
\begin{bmatrix}
    0 & 0 & -1 \\
    \frac{\sqrt{3}}{2} & \frac{1}{2} & 0 \\
    \frac{1}{2} & -\frac{\sqrt{3}}{2} & 0 \\    
\end{bmatrix}
$$

1.5 

$$
o_2 =  
\begin{bmatrix}
    1 & 0 & 0 & 0 \\
    0 & 1 & 0 & 1 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & 0 & 1 \\
\end{bmatrix}
\begin{bmatrix}
    0 & -1 & 0 & 0 \\
    1 & 0 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & 0 & 1 \\
\end{bmatrix}
\begin{bmatrix}
    1 & 0 & 0 & 3 \\
    0 & 1 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & 0 & 1 \\
\end{bmatrix}
= 
\begin{bmatrix}
    0 & 1 & 0 & 3 \\
    -1 & 0 & 0 & 1 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

所以，变换后的原点相对于原坐标系的坐标是$(3, 1, 0)$

### 二、应用题

2.1 

$$
o_1x_1y_1z_1 :
\begin{bmatrix}
    1 & 0 & 0 & 0 \\
    0 & 1 & 0 & 1 \\
    0 & 0 & 1 & 1 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

$$
o_2x_2y_2z_2 :
\begin{bmatrix}
    1 & 0 & 0 & -\frac{1}{2} \\
    0 & 1 & 0 & \frac{3}{2} \\
    0 & 0 & 1 & 1 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

$$
o_3x_3y_3z_3 :
\begin{bmatrix}
    0 & 1 & 0 & -\frac{1}{2} \\
    1 & 0 & 0 & \frac{3}{2} \\
    0 & 0 & -1 & 3 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

2.2 

$$
(o_3x_3y_3z_3)^\prime :
\begin{bmatrix}
    0 & 1 & 0 & -\frac{1}{2} \\
    1 & 0 & 0 & \frac{3}{2} \\
    0 & 0 & -1 & 3 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
\begin{bmatrix}
    0 & -1 & 0 & 0 \\
    1 & 0 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
=
\begin{bmatrix}
    1 & 0 & 0 & -\frac{1}{2} \\
    0 & -1 & 0 & \frac{3}{2} \\
    0 & 0 & -1 & 3 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

2.3

此时，
$$
{}_2^0 R = 
\begin{bmatrix}
    0 & -1 & 0 & 0 \\
    1 & 0 & 0 & 1.8 \\
    0 & 0 & 1 & 1.1 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix} 
$$

$$
{}_3^2 R = {}_0^2 R {}_3^0 R = ({}_2^0 R)^T \cdot {}_3^0 R
=
\begin{bmatrix}
    0 & 1 & 0 & -1.8 \\
    -1 & 0 & 0 & 0 \\
    0 & 0 & 1 & 1.1 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix} 
\begin{bmatrix}
    0 & 1 & 0 & -\frac{1}{2} \\
    1 & 0 & 0 & \frac{3}{2} \\
    0 & 0 & -1 & 3 \\0
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
= 
\begin{bmatrix}
    1 & 0 & 0 & -0.3 \\
    0 & -1 & 0 & 0.5 \\
    0 & 0 & -1 & 1.9 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

$$
{}_2^3 R = {}_0^3 R {}_2^0 R = {}_3^0 R \cdot ({}_2^0 R)^T
=
\begin{bmatrix}
    0 & 1 & 0 & -\frac{1}{2} \\
    1 & 0 & 0 & \frac{3}{2} \\
    0 & 0 & -1 & 3 \\0
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
\begin{bmatrix}
    0 & 1 & 0 & -1.8 \\
    -1 & 0 & 0 & 0 \\
    0 & 0 & 1 & 1.1 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix} 
= 
\begin{bmatrix}
    1 & 0 & 0 & 0.3 \\
    0 & -1 & 0 & 0.5 \\
    0 & 0 & -1 & 1.9 \\
    0 & 0 & 0 & 1 \\ 
\end{bmatrix}
$$

### 三、实车测量

1. 平移向量（直接读取）
Delta X、Delta Y、Delta Z 就是坐标系4原点相对于坐标系3原点的位置偏移。
\[
t = \begin{bmatrix} 744.97 \\ 315.71 \\ 32.01 \end{bmatrix}
\]

1. 旋转矩阵

对应的旋转矩阵为 \(R = R_x(\Phi) \cdot R_y(\Theta) \cdot R_z(\Psi)\)。

**已知角度**：
\(\Phi = 71.42^\circ\)，\(\Theta = 51.76^\circ\)，\(\Psi = 104.09^\circ\)

**代入三角函数值**：
- \(\cos\Phi=0.3187\)，\(\sin\Phi=0.9479\)
- \(\cos\Theta=0.6186\)，\(\sin\Theta=0.7857\)
- \(\cos\Psi=-0.2436\)，\(\sin\Psi=0.9699\)

**计算得到的旋转矩阵 \(R\)**：
\[
R = 
\begin{bmatrix}
-0.1507 & -0.5999 & 0.7857 \\
0.1277 & -0.7999 & -0.5862 \\
0.9804 & 0.0117 & 0.1971
\end{bmatrix}
\]

3. 组合成齐次变换矩阵

\[
T_{3 \to 4} =
\begin{bmatrix}
-0.1507 & -0.5999 & 0.7857 & 744.97 \\
0.1277 & -0.7999 & -0.5862 & 315.71 \\
0.9804 & 0.0117 & 0.1971 & 32.01 \\
0 & 0 & 0 & 1
\end{bmatrix}
\]

![alt text](<屏幕截图 2026-08-25 224614.png>)
