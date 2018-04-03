### 后向传播

首先，我们对所有的权值$w$，给定一个初始值， 然后根据前向传播的方式来计算出输出值$y$，为了评估此次训练模型是否合理，我们取网络所有输出层节点的误差平方和作为目标函数，对于样本$k$，其误差表达式为：

$$
E\_{k} = \frac{1}{2} \sum\_{j=1}^{output}\left [ t\_j-  y\_j \right ] ^2 
\tag{8}\label{8}
$$


有了目标函数之后，现在我们采用梯度下降来寻找最优解。

**1）输出层**

对于输出层节点，第$i$个输出节点与第$j$个隐藏节点的权值更新规则为：



$$
w\_{ij}^{(2)}\gets w\_{ij}^{(2)}-\eta\frac{\partial{E\_k}}{\partial{w\_{ij}}}
\tag{9}\label{9}
$$


其中$\eta$为学习率，由于$E\_k$是$y\_i$的函数，$y\_i$是$h$的函数，$h$是$w\_{ij}$的函数，因此根据链式求导法则，有：

$$
\frac{\partial{E\_k}}{\partial{w\_{ij}}} = \frac{\partial{E\_k}}{\partial{ y\_i }} \frac{\partial{y\_i}}{\partial{net\_{i}}} \frac{\partial{net\_{i}}}{\partial{w\_{ij}}} 
\tag{10}\label{10}
$$


根据上述公式，可以分别求出偏导数：


$$
\begin{align}
\frac{\partial{E\_k}}{\partial{y\_i}}
&=\frac{\partial}{\partial{y\_i}} \left [\frac{1}{2}\sum\_{j}^{outputs}(t\_j-y\_j)^2 \right ] \\\\
&=\frac{\partial}{\partial{y\_i}} \left [\frac{1}{2}(t\_j-y\_j)^2 \right ]\_{j=i} + \frac{\partial}{\partial{y\_i}} \left [\frac{1}{2}\sum\_{j}^{outputs}(t\_j-y\_j)^2 \right ]\_{\color{red}{j \neq i}} \\\\
&=\frac{\partial}{\partial{y\_i}} \left [ \frac{1}{2}(t\_i-y\_i)^2 \right ] + 0\\\\
&=-(t\_i-y\_i)
\end{align}
$$


$$
\frac{\partial{y\_i}}{\partial{net\_{i}}} =y\_i(1-y\_i)
$$



$$
\frac{\partial{net\_{i}}}{\partial{w\_{ij}}} = h\_j
$$

由此可得，



$$
\begin{align}
\frac{\partial{E\_k}}{\partial{w\_{ij}}} = -(t\_i-y\_i) \cdot y\_i(1-y\_i) \cdot h\_j
\end{align}
\tag{11}\label{11}
$$

令$\delta\_i=-\frac{\partial{E\_k}}{\partial{net\_i}}=-(t\_i-y\_i) \cdot y\_i(1-y\_i)$，则：


$$
w\_{ij}^{(2)} = w\_{ij}^{(2)} + \eta \delta\_i h\_j
\tag{12}\label{12}
$$



**2）隐藏层**

首先，对于隐藏层的任意一个神经元，输出层的每个神经单元的误差对其都有影响。因此，对于隐藏层第$i$个神经元，它与输入层的第$j$个神经元的权值更新规则为：

$$
w\_{ij}^{(1)}\gets w\_{ij}^{(1)}-\eta \color{red}{\frac{\partial{E\_k}}{\partial{w\_{ij}}}}
$$

接着由链式法则，我们对上面红色部分进行展开：

$$
\begin{align}
\frac{\partial{E\_k}}{\partial{w\_{ij}}} 
&= \frac{ \partial{}}{\partial{w\_{ij}}} \left ( \sum\_s^{outputs} E\_s \right ) \\\\
&= \sum\_s^{outputs}  
	\frac{ \partial{  E\_s }}{\partial{net^{(2)}\_{s}}}  
	\frac{ \partial{  net^{(2)}\_{s} }}{\partial{  net^{(1)}\_{i} }}  
	\frac{ \partial{  net^{(1)}\_{i} }}{\partial{w\_{ij}}} \\\\
&= \sum\_s^{outputs} \left ( -\delta\_{s} \cdot  
	\frac{ \partial{  net^{(2)}\_{s} }}{\partial{  net^{(1)}\_{i} }}   
	\frac{ \partial{  net^{(1)}\_{i} }}{\partial{w\_{ij}}}     \right ) \\\\
&= \sum\_s^{outputs} \left ( -\delta\_{s} \cdot  
	\frac{ \partial{  net^{(2)}\_{s} }}{\partial{  h\_{i} }}  
	\frac{ \partial{  h\_{i} }}{\partial{  net^{(1)}\_{i} }}   
	\frac{ \partial{  net^{(1)}\_{i} }}{\partial{w\_{ij}}}  \right )	\\\\
&= \sum\_s^{outputs} \left ( -\delta\_{s} \cdot  
	w\_{si} \cdot  
	\frac{ \partial{  h\_{i} }}{\partial{  net^{(1)}\_{i} }}   
	\frac{ \partial{  net^{(1)}\_{i} }}{\partial{w\_{ij}}}  \right )    \\\\
&= \sum\_s^{outputs} \left ( -\delta\_{s} \cdot  
	w\_{si} \cdot  
	h\_i(1-h\_i)\cdot  
	\frac{ \partial{  net^{(1)}\_{i} }}{\partial{w\_{ij}}}  \right )    \\\\
&= \sum\_s^{outputs} \left ( -\delta\_{s}  
	w\_{si}   
	h\_i(1-h\_i)  
	x\_j  \right )	\\\\
&= -h\_i(1-h\_i) \left ( \sum\_s^{outputs}  \delta\_{s}  w\_{si}   \right ) x\_j
\end{align}
$$

带入到上式，得到隐藏层的权值更新公式：


$$
w\_{ij}^{(1)} = w\_{ij}^{(1)}+\eta h\_i(1-h\_i) \left ( \sum\_s^{outputs}  \delta\_{s}  w\_{si}   \right ) x\_j
\tag{13}\label{13}
$$


令$\delta\_i=-\frac{\partial{E\_k}}{\partial{net\_i}}=h\_i(1-h\_i) \left ( \sum\_s \delta\_{s}  w\_{si}   \right ) $，则公式简化为：

$$
w\_{ij}^{(1)} = w\_{ij}^{(1)}+ \eta \delta\_i x\_j
\tag{14}\label{14}
$$


### 权值更新归纳

通过BP推导，现在我们知道如何更新权值了，下面来总结一下。假定每个节点的误差项为$\delta_i$，那么权值更新规则为：

$$
w\_{ij} \gets w\_{ij}+ \eta \delta\_i x\_j
\tag{15} \label{15}
$$

当节点为输出层神经元时，

$$
\delta\_i=y\_i(1-y\_i)(t\_i-y\_i)  
\tag{15-1} \label{15-1}
$$

当节点为隐藏层神经元时，

$$
\delta\_i=h\_i(1-h\_i) \left ( \sum\_s \delta\_{s}  w\_{si}   \right ) 
\tag{15-2} \label{15-2}
$$

其中，$\delta_i$ 是节点的误差项，$y_i$是输出节点的输出值，$t_i$是样本$i$对应的目标值。

## Conclusion

在实际编码中，整个参数训练过程大致如下：

1. 初始化权值；
2. 根据前向传播算法计算出输出层的输出，并计算出误差;
3. 判断误差是否小于某个阈值，
4. 误差满足阈值条件，则终止训练；
5. 误差太大，则使用后向传播来更新权值，并转至步骤2，循环执行。


OK，终于完成了BP算法的推导过程，说实在的，公式敲得真是累人，不过看着充满逻辑的公式，心里还真有点成就感。关于具体的例子，可参考[A Step by Step Backpropagation Example](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)一文。至此，深度学习的大门似乎已经慢慢打开了，接下来，开始探索深度学习更深层的奥秘吧！

## References

- [Neural Networks - A Systematic Introduction](https://page.mi.fu-berlin.de/rojas/neural/)
- [The Backpropagation Algorithm
](https://page.mi.fu-berlin.de/rojas/neural/chapter/K7.pdf)
- [A Step by Step Backpropagation Example](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)