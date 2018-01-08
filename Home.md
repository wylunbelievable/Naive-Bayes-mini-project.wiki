# 欢迎
##  课程3 什么是机器学习
1. 决策树的例子是按照年龄和性别进行APP推荐  
2. 朴素贝叶斯算法的例子是‘Spam’邮件  
3. 线性回归的例子是预测房价  
4. 对数几率回归(逻辑回归)的例子是学生是否录取，这个例子很像分类算法。给出已知结果的一些训练集，然后判断新数据的分类，是监督学习。  
5. 支持向量机找到分类最好的线。找到点到线的最小距离，取最小距离最大的线。  
6. 核函数在SVM中很常用，例子就是当一条简单的直线不能很好的分割类时，考虑到曲线或者三维平面，找到方法把两类点分开。  
7. 神经网络输入层、中间层、输出层，中间层根据各自约束条件对输出数据进行判断，汇总到输出层，根据一个判断条件最后输出结果。
8. K均值聚类算法就是非监督学习，事先没有给出数据的分类结果，通过算法分类。
## 课程4 配置Anaconda
1. 安装包：conda install package_name=版本号  
2. 卸载包：conda remove package_name  
3. 更新包：conda update package_name 更新所有包：conda update --all  
4. 列出已经安装的包：conda list  
5. 搜索包：conda search search_term  
6. 创建环境：conda create -n env_name list of packages 例：conda create -n py2 python=2  
7. 进入环境：activate my_env    退出环境：deactivate  
8. 保存包：conda env export > environnent.yaml  
9. 通过环境文件创建环境：conda env create -f environment.yaml  
10. 列出所有创建的环境：conda env list  
11. 删除指定的环境：conda env remove -n env_name  
12. 生成一个pip安装的需求表：pip freeze > requirement.txt  
## 课程5 配置jupyter notebook  
1. 启动服务器：jupyter notebook  
2. Esc变成命令模式  
3. shift+tab显示使用提示  
4. markdown模式下：#：一级标题；##：二级标题；###：三级标题  
链接：[名字]（URL)  
斜体：_words_/*word*  
粗体：**words**/__words__  
5. 内联代码：'代码' ,代码块：'''代码块'''/每行4缩进
6. Latex格式数学符号：内联：$数学符号$ 数学符号块：$$符号$$  
7. magic命令：%作用于编辑行的命令；%%作用于单元格的命令  
8. magic命令预测运行时间：%timeit  
9. 开启交互式调试器：%pdb；推出调试器：q  
10. 转换notebook格式：终端中jupyter nbconvert --to html notebook.ipynb  
11. 转换成幻灯片:jupyter nbconvert notebook.ipynb --to slides --post serve  
# 机器学习基础
## 课程2
1. 频率最高处的值为众数。  
2. 分布的中间称为中位数。  
3. 众数会根据样本的不同而有差异  
4. 中位数就是去掉一个最大值和去掉一个最小值直到剩下一个值。中位数受奇异值得影响较小  
5. 众数、平均数、中位数称为中心测量方法。
## 课程3 
1. 值域就是最大值减去最小值，值域能反映一个数据集的分散程度，但会受到异常值的影响。统计学一般会将数据上砍25%，下砍25%，以去除异常值。  
2. IQR是4分位差，Q3-Q1  
3. outlier(异常值) > Q1 - 1.5(IQR), outlier < Q3 + 1.5(IQR)  
4. 均值不一定在IQR之间。  
5. 标准差是平均平方差的平方根。  
6. 在标准正态分布中，68%的数据与平均值的偏差不超过一个标准差，95%的数据与平均值得偏差不超过两个标准差。  
7. 贝塞尔校正就是平方差和除以（n-1），开平方。表示的是样本标准差，与总体标准差不同。它是用来估算总体标准差的。  
## 课程6
1. 贝叶斯规则就是将测试中的某些证据加入到你的先验概率中以便获得后验概率。  
2. 只考虑了频率，没有考虑次序。  
3. 全概率的概念P(C, Pos) = P(C) • P(Pos|C)，P(ℸC, Pos) = P(ℸC)• P(Pos|ℸC)，P(Pos) = P(C, Pos) + P(ℸC, Pos), P(C|Pos) = P(C, Pos)/P(Pos)  
## 课程8
1. SVM(support vector machines)——找到一个超平面很好的分割数据集。  
2. 这个超平面要最大化点到超平面的最小距离。数据点到超平面的最小距离就叫margin。  
3. 在保证分类正确的情况下，最大化margin。但是允许有异常值。  
4. 核技巧（kernal trick），把低维度的特征，投影到超高维度，使其可线性分割。  
5. SVM三个比较重要的参数，kernel，C，γ。其中kernel影响边界类型，C(正则化系数)控制边界的光滑程度，C的值越大，训练点的分类的正确分类就越多，边界也就越复杂，γ控制....  
6. 过度拟合。过度拟合后，分类边界奇怪，复杂并且无意义，并不能很好的正确的描述分类。一定要避免。通过调节kernel，C，γ等参数来避免过拟合。  
7. SVM在明显的分割边界领域表现的非常出色，但是在大量数据里面表现不好。SVM的训练时间是立方的，也就是复杂度是3次方。在噪声过多时，SVM会出现问题，当出现严重的类重叠时，你需要考虑独立证据
## 课程9
1. 决策树可以用线性决策面做出非线性决策。
2. 最小样本分割就是决策树在分到什么情况下停止。比如min_sample_split = 2那么决策树的最小分割样本就是2。这个会影响分割边界和过拟合。  
3. 熵（Entropy)决定了决策树在何处分割数据。度量一系列样本杂质.最大值为1，最小为0.为0时，数据最纯。  
4. 信息增益（informatin gain) = entropy(parent)-[weight average]entropy(children),决策树会最大化信息增益。  
5. 决策树再有大量数据的情况下容易过拟合。
## 课程12  
1. 数据类型包括：数据型（numerical）、分类特征（categorical）、时序数据（time series）、文本（text）。  
## 课程13
1. 回归的输出是连续值。  
2. error = actual-predicted  
3. 用最小平方误差来得到回归拟合。  
4. 最小化误差平方和的算法：普通最小二乘法（OLS ordinary least squares）、梯度下降法（gradient descent）
5. 如果使用距离的绝对值作为拟合参数的话会出现模糊性的问题。平行的拟合线之间，点到线距离的绝对值的和是相等的或近似的，这样会得到多条拟合线，不能得到最优结果。  
6. 最小平方和也有一个不足，数据点增多必然导致最小平方和误差增大。  
7. R平方指标没有以上问题。r&sup2; answers the question: how much of my change in the output (y) explained by the change in the input (x)  
8. 0.0 < r&sup2; < 1.0（存疑） 越接近1代表拟合得越好，r&sup2; 不受训练数据点数量的影响。  
## 课程15  
1. 残差：拟合过后，数据点到拟合线之间的误差。  
2. 去除异常值：先拟合，求残差，去掉最大残差~10%，再拟合......  
## 课程17  
1. 交叉验证--将数据集平均分成k个子集，然后每个子集都作为一次测试集，剩余的k-1个子集作为训练集，以此拟合k次。最终取k次拟合的平均值为拟合结果。这样最大化了测试点数量和训练点数量，但是会增加训练时间和运行时间。  
## 课程19  
1. 精确率/查准率（precision）= true positive/（true positive + false positive）  
2. 召回率/查全率（recall）= true positive/（true positive + false negative）  
3. F1 = 2 * (精确率 * 召回率) / (精确率 + 召回率) 可将 F1 分数理解为精确率和召回率的加权平均值，其中 F1 分数的最佳值为 1、最差值为0.有关 F1 分数和如何在 sklearn 中使用它的更多信息，请查看此链接[此处](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html#sklearn.metrics.f1_score)  
4. 平均绝对误差的计算方法是，将各个样本的绝对误差汇总，然后根据数据点数量求出平均误差。通过将模型的所有绝对值加起来，可以避免因预测值比真实值过高或过低而抵销误差，并能获得用于评估模型的整体误差指标。  
有关平均绝对误差和如何在 sklearn 中使用它的更多信息，请查看此链接[此处](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_error.html#sklearn.metrics.mean_absolute_error)  

5. 均方误差是另一个经常用于测量模型性能的指标。与绝对误差相比，残差（预测值与真实值的差值）被求平方。

对残差求平方的一些好处是，自动将所有误差转换为正数、注重较大的误差而不是较小的误差以及在微积分中是可微的（可让我们找到最小值和最大值）。

有关均方误差和如何在 sklearn 中使用它的更多信息，请查看此链接[此处](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_squared_error.html#sklearn.metrics.mean_squared_error)  

6. 除了误差指标之外，scikit-learn还包括了两个分数指标，范围通常从0到1，值0为坏，而值1为最好的表现，看起来和分类指标类似，都是数字越接近1.0分数就越好。

其中之一是[R2分数](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html#sklearn.metrics.r2_score)，用来计算真值预测的可决系数。在 scikit-learn 里，这也是回归学习器默认的分数方法。

另一个是[可释方差分数](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.explained_variance_score.html#sklearn.metrics.explained_variance_score)

虽然眼下我们不会详细探讨这些指标，一个要记住的重点是，回归的默认指标是“分数越高越好”；即，越高的分数表明越好的表现。而当我们用到前面讲的误差指标时，我们要改变这个设定。

## 课程21  
1. 如果模型具有足够的数据，但因不够复杂而无法捕捉基本关系，则会出现偏差。这样一来，模型一直会系统地错误表示数据，从而导致准确率降低。这种现象叫做欠拟合（underfitting）  
2. 方差（variance）用来测量预测结果对于任何给定的测试样本会出现多大的变化。方差过高表明模型无法将其预测结果泛化到更多的数据。  
3. 对训练集高度敏感也称为过拟合（overfitting），而且通常出现在模型过于复杂或我们没有足够的数据支持它时。  
4. 通常，可以利用更多数据进行训练，以降低模型预测结果的方差并提高精度。如果没有更多的数据可以用于训练，还可以通过限制模型的复杂度来降低方差。  
5. `from sklearn.model_selection import learning_curve # sklearn 0.18  `
`learning_curve(estimator, X, y, cv=cv, n_jobs=n_jobs, train_sizes=train_sizes)`  
这里estimator是我们正在用来预测的模型，例如它可以是GaussianNB()，X和y是特征和目标。cv是交叉验证生成器，例如KFold()，'n_jobs'是平行运算的参数，train_sizes是多少数量的训练数据用来生成曲线  
## 课程22  
1. 在学习曲线中，当训练曲线和测试曲线均达到稳定阶段，并且两者之间的差距不再变化时，则可以确认模型已尽其所能地了解数据。  
2. **偏差** 在训练误差和测试误差收敛并且相当高时，这实质上表示模型具有偏差。无论我们向其提供多少数据，模型都无法表示基本关系，因而出现系统性的高误差。  
3. **方差** 如果训练误差与测试误差之间的差距很大，这实质上表示模型具有高方差。与偏差模型不同的是，如果有更多可供学习的数据，或者能简化表示数据的最重要特征的模型，则通常可以改进具有方差的模型。  
4. **理想学习曲线** 测试曲线和训练曲线均收敛，并且误差极低。  
5. **模型复杂度** 模型复杂度图形呈现的是模型复杂度如何改变训练曲线和测试曲线，而不是用以训练模型的数据点的数量。一般趋势是，随着模型增大，模型对固定的一组数据表现出更高的变化性。  
6. **学习曲线与模型复杂度** 如果我们获取具有同一组固定数据的相同机器学习算法的学习曲线，但为越来越高的模型复杂度创建几个图形，则所有学习曲线图形均代表模型复杂度图形。这就是说，如果我们获取了每个模型复杂度的最终测试误差和训练误差，并依据模型复杂度将它们可视化，则我们能够看到随着模型的增大模型的表现有多好。  
# 监督学习
## 课程2
1. 决策树中，OR\AND问题是线性的，复杂度是O（1）。XOR问题的复杂度是指数型的，复杂度是O(n&sup2;)  
2. ID3算法：ID3算法是一种贪心算法，用来构造决策树。ID3算法起源于概念学习系统（CLS），以信息熵的下降速度为选取测试属性的标准，即在每个节点选取还尚未被用来划分的具有最高信息增益的属性作为划分标准，然后继续这个过程，直到生成的决策树能完美分类训练样例。
3. 信息熵：<script type="text/javascript" async src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-MML-AM_CHTML">
</script>$H = -\sum _{i=1}^{n}p(x_{i})log_{2}p(x_{i})$
4. ID3算法倾向于：  
**1.在顶部分割较好的决策树**  
**2.分类正确的决策树**  
**3.较短的决策树**
5. 
