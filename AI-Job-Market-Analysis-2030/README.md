# 2030年人工智能对就业市场影响分析报告
数据集下载链接：https://www.kaggle.com/datasets/muhammadwaqas023/ai-impact-in-future-on-jobs-market-in-2030?select=AI_Impact_on_Jobs_2030.csv
## 1. 项目背景与目标
本项目基于 "AI Impact in future on jobs market in 2030" 数据集，旨在通过探索性数据分析（EDA），量化评估人工智能对未来不同职业、行业及技能需求的替代风险。
**核心目标：** 识别高风险行业，分析薪资与替代率的关系，并挖掘能够抵御 AI 冲击的关键技能，为职业规划提供数据支持。

## 2. 核心发现 (Key Insights)
通过对数据的深入挖掘，得出以下关键结论：

- **风险分布特征：** AI 替代风险分数均值为 **0.50**，整体呈现较为均匀的分布，但尾部存在极值，说明部分岗位面临极高的被替代风险。
- **高危行业 TOP10：** **金融 (Finance)** 和 **政府 (Government)** 行业的平均替代风险最高（>0.52）。这可能是因为这些行业包含大量规则明确、重复性高的数据处理工作。
- **薪资并非护身符：** 薪资与 AI 替代风险的相关系数仅为 **-0.007**。这意味着**高薪并不代表安全**，许多高收入的白领工作（如初级分析师）同样面临严峻的自动化挑战。
- **“反脆弱”技能：** 词云分析显示，**领导力 (Leadership)**、**沟通 (Communication)** 等软技能，以及 **深度学习 (Deep Learning)**、**网络安全 (Cybersecurity)** 等高阶技术技能，与低替代风险强相关。

## 3. 可视化展示
以下是分析过程中的关键图表：

### 3.1 AI 替代风险分布
![风险分布](images/hist_risk_distribution.png)
*解读：风险分数在 0-1 之间广泛分布，均值线位于 0.5 处。*

### 3.2 受 AI 冲击最大的 Top 10 行业
![高危行业](images/bar_industry_risk.png)
*解读：金融与政府行业位居榜首，科技行业紧随其后。*

### 3.3 薪资水平与 AI 风险的相关性
![薪资相关性](images/scatter_salary_vs_risk.png)
*解读：散点图显示两者几乎无线性关系，打破了“高薪即安全”的刻板印象。*

### 3.4 低替代风险关联技能词云
![技能词云](images/wordcloud_low_risk_skills.png)
*解读：管理类和深层技术类词汇占据主导。*

## 4. 技术栈
- **编程语言：** Python 3.x
- **数据处理：** Pandas, NumPy
- **数据可视化：** Matplotlib, Seaborn, WordCloud
- **开发环境：** Jupyter Notebook

## 5. 如何运行本项目
1. 克隆仓库：`git clone <你的仓库地址>`
2. 安装依赖库：
   ```bash
   pip install pandas matplotlib seaborn wordcloud
3. 启动 Jupyter Notebook 并打开 AI_Impact_Analysis.ipynb。
4. 依次运行所有单元格即可复现分析结果。   
## 6. 作者
   myuxxx - 数据分析初学者
