train.csv：训练数据，共 891 名乘客，包含真实的 Survived 幸存标签，用于训练模型。
test.csv：测试数据，共 418 名乘客，不包含幸存标签，需要模型进行预测。
gender_submission.csv：Kaggle 提供的提交格式示例，仅用于参考，不是最终结果。
titanic_survival_prediction.ipynb：项目核心文件，包含数据分析、特征处理、模型训练、结果评估、图表生成和预测代码。
submission.csv：模型生成的最终预测结果，包含 PassengerId 和 Survived 两列。这个就是上传 Kaggle 的文件，也说明 Notebook 已经成功运行到生成结果这一步。
