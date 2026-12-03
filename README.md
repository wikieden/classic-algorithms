# 经典算法一图流

**在线阅读：<https://wikieden.github.io/classic-algorithms/>** · [讲义目录](https://wikieden.github.io/classic-algorithms/lessons/index.html) · [全部动画](https://wikieden.github.io/classic-algorithms/animations/index.html) · [全部讲义书](https://wikieden.github.io/ai-books/)

> 32 个经典算法 · 32 张一图流海报 · 32 个动画（GIF + 可交互页面）· 计算机经典算法、经典机器学习、深度学习核心、强化学习与生成模型各 8 个

## 这本书讲什么

从快速排序、Dijkstra、动态规划，到 SVM、PCA、EM，再到反向传播、Attention、Adam、ResNet，最后是 Q-learning、PPO、VAE、GAN、扩散模型和 DPO：每个算法一页，一张图讲清楚它在做什么、怎么一步步走、复杂度多少、哪里最容易错。

- **适合谁**：学过但记不清的人用来复习，刚入门的人用来建立整体印象；面试前把 32 张过一遍。
- **读完能做什么**：每个算法能用一句话说出核心思想，能在纸上把小例子走一遍，知道它的复杂度和常见坑。
- **怎么读**：按顺序或按需跳着看都行。先看图，再拖动画里的滑块；最后合上图做每页末尾的自测。

## 讲解的特点

- **一张图讲一个算法**：海报左栏固定是"核心思想 → 步骤 → 公式 / 伪代码 → 复杂度 → 易错点"，右栏是一个小例子真的跑一遍。
- **数字都是算出来的**：排序轨迹、DP 表、梯度、聚类中心、价值表都由生成脚本现场计算；示意的地方在图注里写明。
- **每个算法一个可交互动画**：▶ 播放、→ 单步、↺ 从头，有滑块的可以拖参数（学习率、投影方向、概率比、t……）。
- **想深入有去处**：需要推导、练习和代码时，链接到对应的讲义书（Transformer、强化学习、扩散模型等）。

## 示例动画

<table>
<tr>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/01-quicksort.gif" width="100%" alt="快速排序"><br><b>1 · 快速排序</b><br>一次划分让一个数归位<br><a href="https://wikieden.github.io/classic-algorithms/lessons/01-quicksort.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/01-quicksort.html">▶ 交互</a></td>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/06-dijkstra.gif" width="100%" alt="Dijkstra 最短路径"><br><b>6 · Dijkstra 最短路径</b><br>每次确定最近的那个点，再用它松弛邻居<br><a href="https://wikieden.github.io/classic-algorithms/lessons/06-dijkstra.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/06-dijkstra.html">▶ 交互</a></td>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/11-svm.gif" width="100%" alt="支持向量机 SVM"><br><b>11 · 支持向量机 SVM</b><br>转动方向，找“马路”最宽的那一个<br><a href="https://wikieden.github.io/classic-algorithms/lessons/11-svm.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/11-svm.html">▶ 交互</a></td>
</tr>
<tr>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/20-attention.gif" width="100%" alt="注意力机制"><br><b>20 · 注意力机制</b><br>一个词的 Query 去问所有词的 Key<br><a href="https://wikieden.github.io/classic-algorithms/lessons/20-attention.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/20-attention.html">▶ 交互</a></td>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/26-q-learning.gif" width="100%" alt="Q-learning"><br><b>26 · Q-learning</b><br>边走边学，终点的奖励一回合回合往回传<br><a href="https://wikieden.github.io/classic-algorithms/lessons/26-q-learning.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/26-q-learning.html">▶ 交互</a></td>
<td width="33%" valign="top"><img src="https://wikieden.github.io/classic-algorithms/animations/31-diffusion.gif" width="100%" alt="扩散模型 DDPM"><br><b>31 · 扩散模型 DDPM</b><br>一步直接算出任意 t 时刻的加噪结果<br><a href="https://wikieden.github.io/classic-algorithms/lessons/31-diffusion.html">图解</a> · <a href="https://wikieden.github.io/classic-algorithms/animations/31-diffusion.html">▶ 交互</a></td>
</tr>
</table>

## 目录

### 一、计算机经典算法

排序、查找、图和动态规划：后面所有算法的底子。

| # | 算法 | 一句话 | 动画 |
|---|---|---|---|
| 1 | [快速排序](https://wikieden.github.io/classic-algorithms/lessons/01-quicksort.html) | 选一个基准，小的放左、大的放右，两边各自再排 | [▶](https://wikieden.github.io/classic-algorithms/animations/01-quicksort.html) |
| 2 | [归并排序](https://wikieden.github.io/classic-algorithms/lessons/02-merge-sort.html) | 一直对半拆到只剩一个数，再两两合并成有序段 | [▶](https://wikieden.github.io/classic-algorithms/animations/02-merge-sort.html) |
| 3 | [二分查找](https://wikieden.github.io/classic-algorithms/lessons/03-binary-search.html) | 每次看中间那个，扔掉不可能的一半 | [▶](https://wikieden.github.io/classic-algorithms/animations/03-binary-search.html) |
| 4 | [堆与优先队列](https://wikieden.github.io/classic-algorithms/lessons/04-heap.html) | 数组存的完全二叉树，父亲总比两个孩子小 | [▶](https://wikieden.github.io/classic-algorithms/animations/04-heap.html) |
| 5 | [BFS 与 DFS](https://wikieden.github.io/classic-algorithms/lessons/05-bfs-dfs.html) | BFS 一圈圈往外扩（队列），DFS 一条路走到黑再回头（栈） | [▶](https://wikieden.github.io/classic-algorithms/animations/05-bfs-dfs.html) |
| 6 | [Dijkstra 最短路径](https://wikieden.github.io/classic-algorithms/lessons/06-dijkstra.html) | 每次确定最近的未定点，再用它松弛邻居 | [▶](https://wikieden.github.io/classic-algorithms/animations/06-dijkstra.html) |
| 7 | [动态规划](https://wikieden.github.io/classic-algorithms/lessons/07-dynamic-programming.html) | 大问题拆成会重复的小问题，每个只算一次、记在表里 | [▶](https://wikieden.github.io/classic-algorithms/animations/07-dynamic-programming.html) |
| 8 | [并查集](https://wikieden.github.io/classic-algorithms/lessons/08-union-find.html) | 每组是一棵树，合并就是挂根，查找顺手压平 | [▶](https://wikieden.github.io/classic-algorithms/animations/08-union-find.html) |

### 二、经典机器学习

深度学习之前的主力：回归、分类、聚类、降维和概率模型。

| # | 算法 | 一句话 | 动画 |
|---|---|---|---|
| 9 | [线性回归 + 梯度下降](https://wikieden.github.io/classic-algorithms/lessons/09-linear-regression.html) | 平方误差最小的直线；顺着梯度往下走一步步逼近 | [▶](https://wikieden.github.io/classic-algorithms/animations/09-linear-regression.html) |
| 10 | [逻辑回归](https://wikieden.github.io/classic-algorithms/lessons/10-logistic-regression.html) | 线性打分过 sigmoid 变概率，交叉熵当损失 | [▶](https://wikieden.github.io/classic-algorithms/animations/10-logistic-regression.html) |
| 11 | [支持向量机 SVM](https://wikieden.github.io/classic-algorithms/lessons/11-svm.html) | 两类之间修一条最宽的"马路"，支持向量决定一切 | [▶](https://wikieden.github.io/classic-algorithms/animations/11-svm.html) |
| 12 | [决策树与 GBDT](https://wikieden.github.io/classic-algorithms/lessons/12-decision-tree-gbdt.html) | 一串是 / 否问题切空间；许多小树接力修残差 | [▶](https://wikieden.github.io/classic-algorithms/animations/12-decision-tree-gbdt.html) |
| 13 | [K-Means 聚类](https://wikieden.github.io/classic-algorithms/lessons/13-kmeans.html) | 点归最近的中心，中心挪到均值，交替到不动 | [▶](https://wikieden.github.io/classic-algorithms/animations/13-kmeans.html) |
| 14 | [主成分分析 PCA](https://wikieden.github.io/classic-algorithms/lessons/14-pca.html) | 找方差最大的方向，只留前几个方向降维 | [▶](https://wikieden.github.io/classic-algorithms/animations/14-pca.html) |
| 15 | [EM 与高斯混合 GMM](https://wikieden.github.io/classic-algorithms/lessons/15-em-gmm.html) | E 步猜归属，M 步按猜测估参数，交替到不动 | [▶](https://wikieden.github.io/classic-algorithms/animations/15-em-gmm.html) |
| 16 | [朴素贝叶斯](https://wikieden.github.io/classic-algorithms/lessons/16-naive-bayes.html) | 贝叶斯公式 + 特征独立假设，概率连乘（对数相加） | [▶](https://wikieden.github.io/classic-algorithms/animations/16-naive-bayes.html) |

### 三、深度学习核心

训练一个神经网络要用到的几个关键零件。

| # | 算法 | 一句话 | 动画 |
|---|---|---|---|
| 17 | [反向传播](https://wikieden.github.io/classic-algorithms/lessons/17-backprop.html) | 前向存下中间值，反向用链式法则一层层传梯度 | [▶](https://wikieden.github.io/classic-algorithms/animations/17-backprop.html) |
| 18 | [卷积神经网络 CNN](https://wikieden.github.io/classic-algorithms/lessons/18-cnn.html) | 小卷积核滑过全图，对应相乘求和，权重共享 | [▶](https://wikieden.github.io/classic-algorithms/animations/18-cnn.html) |
| 19 | [RNN 与 LSTM](https://wikieden.github.io/classic-algorithms/lessons/19-rnn-lstm.html) | 隐状态把过去带到现在；LSTM 加传送带和三个门 | [▶](https://wikieden.github.io/classic-algorithms/animations/19-rnn-lstm.html) |
| 20 | [注意力机制](https://wikieden.github.io/classic-algorithms/lessons/20-attention.html) | Query 和所有 Key 比相似度，按权重平均 Value | [▶](https://wikieden.github.io/classic-algorithms/animations/20-attention.html) |
| 21 | [BatchNorm](https://wikieden.github.io/classic-algorithms/lessons/21-batchnorm.html) | 每个特征在 batch 内减均值除标准差，再 γ、β 缩放平移 | [▶](https://wikieden.github.io/classic-algorithms/animations/21-batchnorm.html) |
| 22 | [Adam 优化器](https://wikieden.github.io/classic-algorithms/lessons/22-adam.html) | 动量定方向，梯度平方的均值给每个参数调步长 | [▶](https://wikieden.github.io/classic-algorithms/animations/22-adam.html) |
| 23 | [Dropout](https://wikieden.github.io/classic-algorithms/lessons/23-dropout.html) | 训练时随机关神经元、留下的放大，推理时全开 | [▶](https://wikieden.github.io/classic-algorithms/animations/23-dropout.html) |
| 24 | [残差网络 ResNet](https://wikieden.github.io/classic-algorithms/lessons/24-resnet.html) | 输出 = 输入 + F(输入)，梯度多一条直达的路 | [▶](https://wikieden.github.io/classic-algorithms/animations/24-resnet.html) |

### 四、强化学习与生成模型

从贝尔曼方程到 PPO，从 VAE 到扩散模型和 DPO。

| # | 算法 | 一句话 | 动画 |
|---|---|---|---|
| 25 | [价值迭代](https://wikieden.github.io/classic-algorithms/lessons/25-value-iteration.html) | 已知规则时反复用贝尔曼最优方程更新价值 | [▶](https://wikieden.github.io/classic-algorithms/animations/25-value-iteration.html) |
| 26 | [Q-learning](https://wikieden.github.io/classic-algorithms/lessons/26-q-learning.html) | 不知道规则，边试边用 TD 目标修正 Q | [▶](https://wikieden.github.io/classic-algorithms/animations/26-q-learning.html) |
| 27 | [策略梯度 REINFORCE](https://wikieden.github.io/classic-algorithms/lessons/27-policy-gradient.html) | 回报高于基线的动作推高概率，低的压低 | [▶](https://wikieden.github.io/classic-algorithms/animations/27-policy-gradient.html) |
| 28 | [近端策略优化 PPO](https://wikieden.github.io/classic-algorithms/lessons/28-ppo.html) | 一批数据多训几轮，概率比剪在 [1−ε, 1+ε] | [▶](https://wikieden.github.io/classic-algorithms/animations/28-ppo.html) |
| 29 | [变分自编码器 VAE](https://wikieden.github.io/classic-algorithms/lessons/29-vae.html) | 编码成分布再采样，重建误差 + KL 拉向标准正态 | [▶](https://wikieden.github.io/classic-algorithms/animations/29-vae.html) |
| 30 | [生成对抗网络 GAN](https://wikieden.github.io/classic-algorithms/lessons/30-gan.html) | 生成器造假、判别器打假，对着练到分不清 | [▶](https://wikieden.github.io/classic-algorithms/animations/30-gan.html) |
| 31 | [扩散模型 DDPM](https://wikieden.github.io/classic-algorithms/lessons/31-diffusion.html) | 训练时学预测加进去的噪声，生成时一步步去噪 | [▶](https://wikieden.github.io/classic-algorithms/animations/31-diffusion.html) |
| 32 | [从 RLHF 到 DPO](https://wikieden.github.io/classic-algorithms/lessons/32-dpo.html) | 不训奖励模型，直接在偏好对上做分类式损失 | [▶](https://wikieden.github.io/classic-algorithms/animations/32-dpo.html) |

## 联系与合作

欢迎来信：<wikieden@gmail.com>。可以合作的方向：

- 讲义勘误与建议
- 课程 / 企业内训
- 内容合作与转载授权
- 赞助本系列持续更新

赞助请发邮件联系。

---

本仓库由私有学习仓库里的脚本 `tools/publish-transformer/build.py` 自动生成，内容摘自讲义目录，不要直接修改这里的文件。
