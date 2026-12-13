# O2O 优惠券核销预测

使用天池公开 O2O 数据，预测线下优惠券领取记录在领取后 0–15 天（包含第 15 天）内是否核销。项目包含探索性分析、按时间切分的验证、历史统计特征、XGBoost 基线、消融实验和用户与商家聚类实验。

数据来源：[天池 O2O 优惠券使用预测数据集](https://tianchi.aliyun.com/dataset/137322)。

## 运行

安装 Python 环境和依赖：

```bash
pip install -r requirements.txt
jupyter notebook O2O_Coupon_Prediction.ipynb
```

将数据集文件按 notebook 中的相对路径放置：

```text
offline_train.csv/offline_train.csv
online_train.csv/online_train.csv
offline_test.csv/offline_test.csv
```

从项目目录启动 Jupyter，并按单元格顺序运行。特征生成和多组模型实验使用完整数据，运行时间和内存占用较大。原始数据与 notebook 的历史运行输出未包含在仓库中。

## 实验口径

- 标签使用完整观察期内的领券记录，0–15 天核销为正样本。
- 使用 5 月和 6 月上半月的时间验证，比较增长训练窗口与滑动训练窗口。
- 历史特征按领券月份建立月初快照，包括用户、商家、优惠券和用户—商家交互统计。
- 评估按优惠券分别计算 ROC AUC，对可计算的券组等权平均；本地实现跳过单类别券组并报告数量。
- 聚类使用用户和商家的历史行为，分别生成三个群组，并与相同参数的基线进行逐折对比。

已运行的滑动窗口全特征基线两折 Coupon AUC 分别为 0.5996 和 0.6141；加入聚类特征后分别约为 0.6014 和 0.6151。这是离线验证结果。最终测试预测及提交尚未完成。

## 文件

- `O2O_Coupon_Prediction.ipynb`：从 EDA 到聚类对照的项目 notebook。
- `requirements.txt`：运行依赖。
