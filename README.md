## 1.个人简介
喜欢自学和捣鼓东西，自2023年意识到知道分子一无是处后开始对个人科技树进行剪枝，目前保留数据科学作为深度最高的子树，相信一切人类文化皆为语言，正在构造以数学语言为蓝图，计算机语言为检验真理的工具，文字语言为智慧交换协议的个人知识体系。平日里喜欢养狗，不爱洗头，嗜好小酒会友，退役二刺螈，二旬老登。

## 2.个人科技树（截至25年9月）

```mermaid
graph TD
    A[Root] --> B[数学语言]
    A --> C[计算机语言]
    A --> D[文字语言]
    
    B --> B1[数学分析]
    B --> B2[线性代数]
    B --> B3[概率论,含随机过程]
    B --> B4[凸优化]
    B1 --> B1_1[Elementary Analysis Ed2 --Ross]
    B1 --> B1_2[Real Mathematical Analysis Ed2 --Pugh]
    B1 --> B1_3[Principles of Mathematical Analysis --Rudin]
    B1 --> B1_4[Measure, Integration, and Real Analysis -- Axler]

    B2 --> B2_1[Linear Algebra Done Right --Axler]
    B2 --> B2_2[Intro to Linear Algebra]

    B3 --> B3_1[Essentials of Stochastic Processes -Richard Durrett]
    B3 --> B3_2[A Course in Probability Theory, Third Edition -Kai Lai Chung]

    B4 --> B4_1[Convex Optimization --Stephen Boyd, Lieven Vandenberghe]
    C --> C1[编程语言]
    C --> C2[算法]
    C --> C3[数据结构]
    C1 --> C1_1[Python]
    C1 --> C1_2[Linux]
    C1 --> C1_3[JavaScript]
    C1_1 --> C1_1_1[pytorch, sk-learn, numpy, pandas, matplotlib, seaborn, etc.]
    C1_2 --> C1_2_1[主要用于本地计算机调试与GPU服务器运维]
    C1_3 --> C1_3_1[主要用于JS逆向]
    C2 --> C2_1[CNN,RNN,ResNet等DL基础算法]
    C2 --> C2_2[动态规划、整数规划、混合规划、图论等运筹优化算法]
    C2 --> C2_3[目前主攻动态规划与RL]
    C3 --> C3_1[树、图、搜索、排序、链表等大学数据结构课程内容]
    
    D --> D1[中文] 
    D --> D2[英文]

    D1 --> D1_1[无障碍听说写（仅限学术领域与日常交流）]
    D2 --> D2_1[无障碍听说读（仅限STEM领域与日常交流）]
```
## 3. 账号统计
![GitHub Stars](https://img.shields.io/github/stars/YouChengyuan/1688-spyder?style=for-the-badge&logo=star)
![GitHub Forks](https://img.shields.io/github/forks/YouChengyuan/1688-spyder?style=for-the-badge)
![GitHub Issues](https://img.shields.io/github/issues/YouChengyuan/1688-spyder?style=for-the-badge)
![GitHub Last Commit](https://img.shields.io/github/last-commit/YouChengyuan/1688-spyder?style=for-the-badge)
![Contribution Grid](https://github-readme-activity-graph.vercel.app/graph?username=YouChengyuan&theme=github-light&hide_border=true)

![Your Name's GitHub stats](https://github-readme-stats.vercel.app/api?username=YouChengyuan&show_icons=true&theme=radical)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YouChengyuan&layout=compact&theme=radical)

![Repo Stats](https://github-readme-stats.vercel.app/api/pin/?username=YouChengyuan&repo=1688-spyder&theme=dark)

## 4. 个人项目
- **2024-2025阿里巴巴1688平台JS逆向爬虫**：使用JS逆向技术破解sign签名加密，227,228验证，获取电商店铺及商品详细数据。
- **2024-2025基于集成学习的A股波段套利策略研究**: 基于Logistic,XGboost,randomforest的集成学习分类系统使用11种基本K线特征，7种空间特征，9种时序特征如三次多项式回归的绝对残差极值乖离率等多维度信息特征对处于波动上涨区间的股票进行窗口期预测，基于预测值及大数据样本统计结果进行买入与卖出决策，使用2024年数据回测，总收益率52.38%，胜率 64%，最大回撤0.88，平均持仓周期 37.31天。
- **一些latex数学笔记**：涉及线性代数和机器学习，主要是一些个人写的证明和一些小研究发现。
