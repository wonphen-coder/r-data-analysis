# 分析方法详细指南

> 本文档是 r-data-analysis 技能的参考文档，包含完整的 EDA 流程、特征工程、建模方法、多模型对比和可视化规范。

---

## 第一部分：探索性数据分析（EDA）三阶段流程

### 阶段1：单变量分析（Univariate Analysis）

**目标**：了解每个变量的分布特征、统计量、缺失情况、异常值。

**核心检查项**：
```r
# 连续变量
- 分布形状：正态分布、偏态分布、多峰分布
- 集中趋势：均值、中位数、众数
- 离散程度：方差、标准差、四分位距、极差
- 异常值：箱线图检测、3σ原则、百分位数法

# 分类变量
- 类别数量与频率分布
- 类别不平衡情况
- 缺失值占比
```

**可视化方法**：
```r
# 连续变量
library(ggplot2)
library(patchwork)

# 直方图 + 密度图
p_hist <- ggplot(data, aes(x = var)) +
  geom_histogram(aes(y = ..density..), bins = 30, fill = "steelblue", alpha = 0.7) +
  geom_density(color = "red", linewidth = 1) +
  labs(title = "变量分布直方图", x = "变量值", y = "密度")

# 箱线图
p_box <- ggplot(data, aes(y = var)) +
  geom_boxplot(fill = "steelblue", alpha = 0.7) +
  labs(title = "变量箱线图", y = "变量值")

# 统计量汇总
stat_summary <- data %>%
  summarise(
    n = n(),
    na_count = sum(is.na(var)),
    mean_val = mean(var, na.rm = TRUE),
    median_val = median(var, na.rm = TRUE),
    sd_val = sd(var, na.rm = TRUE),
    min_val = min(var, na.rm = TRUE),
    max_val = max(var, na.rm = TRUE),
    q25 = quantile(var, 0.25, na.rm = TRUE),
    q75 = quantile(var, 0.75, na.rm = TRUE)
  )
```

### 阶段2：双变量分析（自变量与因变量）

**目标**：探索自变量与因变量之间的关系，为后续特征工程提供指导。

**核心分析**：
```r
# 连续型自变量 vs 连续型因变量
- 散点图 + 趋势线
- 相关系数（Pearson、Spearman、Kendall）
- 分组统计（如按分位数分组后计算因变量均值）

# 分类自变量 vs 连续型因变量
- 分组箱线图、小提琴图
- ANOVA分析
- 效应大小（Cohen's d、η²）

# 分类自变量 vs 分类因变量
- 交叉表 + 卡方检验
- 堆叠柱状图
- 优势比（Odds Ratio）
```

**可视化模板**：
```r
# 连续自变量 vs 连续因变量
p_scatter <- ggplot(data, aes(x = predictor, y = response)) +
  geom_point(alpha = 0.5, size = 2) +
  geom_smooth(method = "lm", se = TRUE, color = "red") +
  labs(title = "自变量-因变量散点图", x = "自变量", y = "因变量")

# 分类自变量 vs 连续因变量
p_box_group <- ggplot(data, aes(x = factor(group_var), y = response)) +
  geom_boxplot(aes(fill = factor(group_var)), alpha = 0.7) +
  stat_summary(fun = mean, geom = "point", shape = 18, size = 3, color = "red") +
  labs(title = "分组箱线图", x = "分组变量", y = "因变量")

# 添加统计显著性标记（需要ggpubr包）
library(ggpubr)
p_box_group + stat_compare_means(method = "anova", label.y = max(data$response) * 1.1)
```

### 阶段3：相关性分析（全变量相关性矩阵）

**目标**：识别变量间的多重共线性、发现潜在模式。

**核心方法**：
```r
# 计算相关性矩阵
cor_matrix <- cor(data_numeric, use = "complete.obs", method = "pearson")

# 相关性热力图
library(reshape2)
library(ggplot2)

cor_melted <- melt(cor_matrix)
p_heatmap <- ggplot(cor_melted, aes(x = Var1, y = Var2, fill = value)) +
  geom_tile(color = "white") +
  scale_fill_gradient2(
    low = "blue", high = "red", mid = "white",
    midpoint = 0, limit = c(-1, 1), space = "Lab",
    name = "Pearson\nCorrelation"
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 45, vjust = 1, hjust = 1),
    axis.title = element_blank()
  ) +
  coord_fixed() +
  geom_text(aes(label = round(value, 2)), color = "black", size = 3)

# 多重共线性检测
library(car)
vif_values <- vif(lm(response ~ ., data = data_numeric))
vif_df <- data.frame(
  Variable = names(vif_values),
  VIF = vif_values
)
# VIF > 10 表示严重多重共线性
```

---

## 第二部分：特征工程指导

**EDA目标**：为特征工程提供决策依据。

### 1. 数据转换需求识别

```r
# 检查变量是否需要log转换
需要转换的信号：
1. 偏度 > 1 或 < -1
2. 分布严重不对称
3. 存在极端异常值
4. 方差与均值相关（异方差性）

# 转换决策流程
if (skewness > 1 | skewness < -1) {
  # 尝试 log(x + 1) 转换
  # 重新检查分布改善情况
}

# 其他转换方法：
- Box-Cox转换（连续正数）
- Yeo-Johnson转换（包含0和负数）
- 标准化（z-score）
- 归一化（min-max）
- 分箱处理（连续变量离散化）
```

### 2. 异常值处理策略

```r
# 异常值检测方法
1. IQR方法：Q1 - 1.5*IQR ~ Q3 + 1.5*IQR
2. Z-score方法：|z| > 3
3. MAD方法：Median Absolute Deviation
4. 百分位数方法：99.5%分位数

# 处理策略
处理选项：
- 保留（如果异常值有业务意义）
- 截尾（Winsorization）
- 删除
- 用中位数/众数填充
- 创建新特征："是否异常值"
```

### 3. 缺失值处理策略

```r
# 缺失模式分析
1. 完全随机缺失（MCAR）
2. 随机缺失（MAR）
3. 非随机缺失（MNAR）

# 处理方法
处理选项：
- 删除：缺失率 < 5%，且为MCAR
- 填充：均值/中位数/众数/预测值
- 多重插补（MICE）
- 使用"缺失"作为新类别
```

### 4. 特征生成灵感

```r
从EDA中发现的特征工程机会：
1. 交互项：如果两个变量都显著影响因变量，考虑交互
2. 多项式特征：如果发现非线性关系
3. 分组统计：计算组内均值、标准差、排名
4. 时间特征：如果数据有时间维度
5. 文本特征：如果包含文本信息
```

---

## 第三部分：可视化配色规范

### 全局采用科学配色方案

**核心配色方案（SCI风格）**：

```r
# 1. Nature配色方案
nature_colors <- c("#1F77B4", "#FF7F0E", "#2CA02C", "#D62728", 
                   "#9467BD", "#8C564B", "#E377C2", "#7F7F7F", 
                   "#BCBD22", "#17BECF")

# 2. Science配色方案
science_colors <- c("#0072B2", "#D55E00", "#009E73", "#CC79A7",
                    "#E69F00", "#56B4E9", "#F0E442", "#000000")

# 3. IBM配色方案（色觉友好）
ibm_colors <- c("#648FFF", "#785EF0", "#DC267F", "#FE6100",
                "#FFB000", "#000000", "#785EF0", "#DC267F")

# 4. Tol配色方案（色盲友好）
tol_colors <- c("#332288", "#117733", "#44AA99", "#88CCEE",
                "#DDCC77", "#CC6677", "#AA4499", "#882255")
```

### 全局主题设置

```r
library(ggplot2)

# 设置全局主题
theme_set(theme_minimal(base_size = 12))

# 自定义SCI风格主题
theme_sci <- function(base_size = 12, base_family = "Arial") {
  theme_minimal(base_size = base_size, base_family = base_family) +
  theme(
    # 网格线
    panel.grid.major = element_line(color = "grey90", linewidth = 0.2),
    panel.grid.minor = element_blank(),
    
    # 背景
    panel.background = element_rect(fill = "white", color = NA),
    plot.background = element_rect(fill = "white", color = NA),
    
    # 文本
    axis.text = element_text(color = "black"),
    axis.title = element_text(face = "bold", color = "black"),
    plot.title = element_text(face = "bold", size = base_size * 1.2, hjust = 0.5),
    plot.subtitle = element_text(size = base_size * 0.9, hjust = 0.5, color = "grey40"),
    
    # 图例
    legend.position = "bottom",
    legend.title = element_text(face = "bold"),
    legend.background = element_rect(fill = "white", color = NA),
    
    # 边距
    plot.margin = margin(15, 15, 15, 15),
    
    # 坐标轴
    axis.line = element_line(color = "black", linewidth = 0.5),
    axis.ticks = element_line(color = "black")
  )
}

# 应用主题
theme_set(theme_sci())

# 设置配色方案
fill_scale_sci <- scale_fill_manual(values = nature_colors)
color_scale_sci <- scale_color_manual(values = nature_colors)
```

### 可视化颜色使用规范

```r
# 不同分析目的的颜色选择
颜色使用规范：

1. 分类变量（无序）：使用定性配色（Nature/Science）
2. 顺序变量：使用顺序配色（viridis/plasma）
3. 发散数据：使用发散配色（RdBu/PRGn）
4. 二元对比：使用高对比度双色
5. 时间序列：使用连续色阶

# 顺序配色（连续变量）
library(viridis)
scale_fill_viridis(discrete = FALSE, option = "plasma")
scale_color_viridis(discrete = FALSE, option = "magma")

# 发散配色（如相关性）
scale_fill_gradient2(low = "blue", mid = "white", high = "red", midpoint = 0)
```

---

## 第四部分：预测分析多模型对比（tidymodels + workflowsets）

### 1. 多模型对比框架

```r
# 核心包加载
library(tidymodels)
library(workflowsets)
library(finetune)

# 模型定义
models <- list(
  
  # 线性模型家族
  lm_spec = linear_reg() %>% set_engine("lm"),
  
  # 正则化回归
  ridge_spec = linear_reg(penalty = tune(), mixture = 0) %>% 
    set_engine("glmnet"),
  
  lasso_spec = linear_reg(penalty = tune(), mixture = 1) %>% 
    set_engine("glmnet"),
  
  # 树模型
  dt_spec = decision_tree(cost_complexity = tune(), tree_depth = tune()) %>% 
    set_engine("rpart") %>% 
    set_mode("regression"),
  
  rf_spec = rand_forest(mtry = tune(), trees = tune(), min_n = tune()) %>% 
    set_engine("ranger") %>% 
    set_mode("regression"),
  
  # 梯度提升
  xgb_spec = boost_tree(
    trees = tune(), 
    tree_depth = tune(), 
    learn_rate = tune(),
    loss_reduction = tune()
  ) %>% 
    set_engine("xgboost") %>% 
    set_mode("regression")
)
```

### 2. 工作流集定义

```r
# 数据拆分
set.seed(123)
split <- initial_split(data, prop = 0.8)
train_data <- training(split)
test_data <- testing(split)

# 创建重采样
folds <- vfold_cv(train_data, v = 5, repeats = 2)

# 预处理配方
recipe_basic <- recipe(response ~ ., data = train_data) %>%
  step_impute_median(all_numeric_predictors()) %>%
  step_impute_mode(all_nominal_predictors()) %>%
  step_log(all_of(skewed_vars), offset = 1) %>%
  step_normalize(all_numeric_predictors()) %>%
  step_dummy(all_nominal_predictors(), one_hot = FALSE)

# 工作流集
workflow_set <- workflow_set(
  preproc = list(basic = recipe_basic),
  models = models
)
```

### 3. 超参数调优与模型对比

```r
# 并行计算设置
library(doParallel)
cl <- makePSOCKcluster(parallel::detectCores() - 1)
registerDoParallel(cl)

# 调优参数
grid_ctrl <- control_grid(
  save_pred = TRUE,
  save_workflow = TRUE,
  verbose = TRUE,
  parallel_over = "resamples"
)

# 执行调优
tuned_models <- workflow_set %>%
  workflow_map(
    resamples = folds,
    grid = 20,
    control = grid_ctrl,
    metrics = metric_set(rmse, rsq, mae),
    verbose = TRUE
  )

# 停止并行
stopCluster(cl)

# 模型比较
model_metrics <- tuned_models %>%
  collect_metrics() %>%
  filter(.metric %in% c("rmse", "rsq")) %>%
  select(wflow_id, .metric, mean, std_err) %>%
  pivot_wider(names_from = .metric, values_from = c(mean, std_err))

# 可视化对比
library(ggplot2)

p_model_compare <- tuned_models %>%
  autoplot(metric = "rmse") +
  labs(
    title = "多模型性能对比",
    subtitle = "基于5折交叉验证",
    x = "模型",
    y = "RMSE"
  ) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

### 4. 模型集成与最终选择

```r
# 选择最佳模型
best_model <- tuned_models %>%
  extract_workflow_set_result("basic_lm_spec") %>%
  select_best(metric = "rmse")

# 最终模型拟合
final_workflow <- tuned_models %>%
  extract_workflow("basic_lm_spec") %>%
  finalize_workflow(best_model)

# 在完整训练集上训练
final_fit <- fit(final_workflow, data = train_data)

# 测试集评估
test_results <- test_data %>%
  bind_cols(predict(final_fit, new_data = test_data)) %>%
  metrics(truth = response, estimate = .pred)

# 模型解释
library(vip)
vip_plot <- final_fit %>%
  extract_fit_parsnip() %>%
  vip(num_features = 10, geom = "point") +
  labs(title = "特征重要性")
```

---

## 第五部分：Tidyverse编码规范

### 1. 核心编码风格

```r
# 1. 管道操作符 %>%
# 正确用法：从数据开始，逐步转换
result <- data %>%
  filter(condition) %>%
  group_by(group_var) %>%
  summarise(
    mean_val = mean(value, na.rm = TRUE),
    sd_val = sd(value, na.rm = TRUE)
  ) %>%
  arrange(desc(mean_val))

# 2. 变量命名
# 使用下划线分隔的小写字母
good_names <- c("customer_id", "order_date", "total_amount")
bad_names <- c("CustomerID", "orderDate", "TotalAmount")

# 3. 函数定义
# 使用动词命名，清晰描述功能
calculate_summary_stats <- function(data, var) {
  data %>%
    summarise(
      n = n(),
      mean = mean({{var}}, na.rm = TRUE),
      median = median({{var}}, na.rm = TRUE),
      sd = sd({{var}}, na.rm = TRUE),
      min = min({{var}}, na.rm = TRUE),
      max = max({{var}}, na.rm = TRUE)
    )
}

# 4. 注释规范
# 每个代码块前添加注释说明目的
# 复杂计算添加行内注释
```

### 2. 常用tidyverse模式

```r
# 1. 数据清洗模式
clean_data <- raw_data %>%
  # 重命名列
  rename_with(tolower) %>%
  # 选择需要的列
  select(id, date, value, category) %>%
  # 过滤无效行
  filter(!is.na(value), value > 0) %>%
  # 转换数据类型
  mutate(
    date = as.Date(date, format = "%Y-%m-%d"),
    category = as.factor(category),
    value_log = log(value + 1)
  ) %>%
  # 处理缺失值
  mutate(across(where(is.numeric), ~replace_na(.x, median(.x, na.rm = TRUE)))) %>%
  # 去重
  distinct(id, .keep_all = TRUE)

# 2. 汇总统计模式
summary_stats <- clean_data %>%
  group_by(category, year = year(date)) %>%
  summarise(
    n = n(),
    total = sum(value, na.rm = TRUE),
    mean = mean(value, na.rm = TRUE),
    median = median(value, na.rm = TRUE),
    sd = sd(value, na.rm = TRUE),
    .groups = "drop"
  ) %>%
  arrange(year, desc(total))

# 3. 可视化数据准备模式
plot_data <- summary_stats %>%
  pivot_longer(
    cols = c(total, mean, median),
    names_to = "stat_type",
    values_to = "stat_value"
  ) %>%
  mutate(
    stat_type = factor(stat_type, levels = c("total", "mean", "median"))
  )
```

### 3. 错误处理与调试

```r
# 1. 检查中间结果
# 使用 glimpse() 查看数据结构
data %>%
  filter(condition) %>%
  glimpse()

# 2. 验证假设
# 检查分组是否有效
data %>%
  group_by(group_var) %>%
  tally() %>%
  print(n = Inf)

# 3. 调试管道
# 使用管道调试技术
debug_result <- data %>%
  filter(condition) %T>%
  { print(paste("过滤后行数:", nrow(.))) } %>%
  group_by(group_var) %T>%
  { print(paste("分组数量:", n_groups(.))) } %>%
  summarise(mean_val = mean(value))

# 4. 错误捕获
safe_function <- safely(function_name)
result <- safe_function(arguments)
if (!is.null(result$error)) {
  warning("函数执行出错:", result$error)
}
```

---

## 第六部分：分析报告图形嵌入规范

### 1. 图形文件管理

```r
# 1. 创建图形目录
dir.create("plots", showWarnings = FALSE)
dir.create("plots/eda", showWarnings = FALSE)
dir.create("plots/models", showWarnings = FALSE)

# 2. 图形保存函数
save_plot <- function(plot_obj, filename, width = 10, height = 8, dpi = 300) {
  ggsave(
    filename = file.path("plots", filename),
    plot = plot_obj,
    width = width,
    height = height,
    dpi = dpi,
    bg = "white"
  )
}

# 3. 批量保存图形
plots_list <- list(
  "eda/histogram.png" = p_hist,
  "eda/boxplot.png" = p_box,
  "eda/scatter.png" = p_scatter,
  "eda/heatmap.png" = p_heatmap,
  "models/comparison.png" = p_model_compare,
  "models/vip.png" = vip_plot
)

# 保存所有图形
walk2(plots_list, names(plots_list), save_plot)
```

### 2. 报告嵌入规范

```markdown
# 分析报告示例

## 1. 数据探索性分析

### 1.1 单变量分析

变量 `price` 的分布情况如下：

![价格分布直方图](plots/eda/histogram.png)

从图中可以看出，价格呈右偏分布，中位数为 XXX，均值为 XXX。

### 1.2 双变量分析

价格与面积的关系如下图所示：

![价格-面积散点图](plots/eda/scatter.png)

散点图显示价格与面积呈正相关关系，相关系数为 0.XX。

### 1.3 相关性分析

所有数值变量的相关性矩阵：

![相关性热力图](plots/eda/heatmap.png)

## 2. 建模分析

### 2.1 多模型对比

各模型性能对比结果：

![模型性能对比](plots/models/comparison.png)

### 2.2 特征重要性

最终模型的特征重要性：

![特征重要性](plots/models/vip.png)
```

### 3. 图形命名规范

```r
# 图形命名规则
命名格式：类型_变量_分析方法.png

# 示例
- eda_hist_price.png           # EDA-直方图-价格
- eda_box_area.png             # EDA-箱线图-面积
- eda_scatter_price_area.png   # EDA-散点图-价格与面积
- corr_heatmap_all.png         # 相关性热力图-全部变量
- model_comparison_rmse.png    # 模型对比-RMSE
- vip_top10_features.png       # 特征重要性-前10特征

# 在报告中引用
![价格分布直方图](plots/eda_hist_price.png)
![模型性能对比](plots/model_comparison_rmse.png)
```

---

## 第七部分：回归诊断（强制执行）

> 做完回归分析后，必须进行回归诊断。诊断结果必须在报告第7章附图说明。

### 为什么必须做回归诊断？

回归分析建立在一系列统计假设之上：线性关系、误差正态性、同方差性、误差独立性、无多重共线性。如果这些假设被违反，回归系数估计和假设检验结果将不可靠，结论无效。

### 1. 残差分析四图（核心诊断）

```r
library(ggplot2)
library(gridExtra)
library(broom)

# 获取回归模型诊断数据
model_augmented <- augment(fitted_model)

# 图1：残差 vs 拟合值（检验线性性和同方差性）
p_resid_fitted <- ggplot(model_augmented, aes(x = .fitted, y = .resid)) +
  geom_point(alpha = 0.6, size = 2) +
  geom_hline(yintercept = 0, color = "red", linetype = "dashed") +
  geom_smooth(method = "loess", se = TRUE, color = "blue") +
  labs(
    title = "残差 vs 拟合值",
    subtitle = "理想情况：残差随机分布在0附近，无系统性模式",
    x = "拟合值", y = "残差"
  ) +
  theme_minimal(base_size = 14)

# 图2：QQ图（检验残差正态性）
p_qq <- ggplot(model_augmented, aes(sample = .resid)) +
  stat_qq(alpha = 0.6) +
  stat_qq_line(color = "red") +
  labs(
    title = "正态Q-Q图",
    subtitle = "理想情况：点沿对角线分布",
    x = "理论分位数", y = "样本分位数"
  ) +
  theme_minimal(base_size = 14)

# 图3：标准化残差 vs 拟合值（检验同方差性）
p_scale_loc <- ggplot(model_augmented, aes(x = .fitted, y = sqrt(abs(.std.resid)))) +
  geom_point(alpha = 0.6, size = 2) +
  geom_smooth(method = "loess", se = TRUE, color = "blue") +
  labs(
    title = "Scale-Location图",
    subtitle = "理想情况：水平线，残差均匀分布",
    x = "拟合值", y = "√|标准化残差|"
  ) +
  theme_minimal(base_size = 14)

# 图4：库克距离（检验强影响点）
p_cook <- ggplot(model_augmented, aes(x = seq_along(.cooksd), y = .cooksd)) +
  geom_bar(stat = "identity", fill = "steelblue", alpha = 0.7) +
  geom_hline(yintercept = 4/nrow(model_augmented), 
             color = "red", linetype = "dashed") +
  labs(
    title = "库克距离（强影响点检测）",
    subtitle = "红线以上为强影响点（Cook's D > 4/n）",
    x = "观测序号", y = "库克距离"
  ) +
  theme_minimal(base_size = 14)

# 组合四图
p_diagnostics <- grid.arrange(
  p_resid_fitted, p_qq, p_scale_loc, p_cook, 
  ncol = 2, nrow = 2
)

# 保存高清图
ggsave("plots/regression_diagnostics.png", 
       p_diagnostics, width = 14, height = 10, dpi = 300, bg = "white")
```

### 2. 多重共线性检验（VIF）

```r
library(car)

# 计算VIF
vif_values <- vif(fitted_model)
vif_df <- data.frame(
  变量 = names(vif_values),
  VIF值 = round(vif_values, 2),
  诊断 = case_when(
    vif_values < 4 ~ "正常",
    vif_values < 10 ~ "轻度共线性",
    TRUE ~ "严重共线性（需处理）"
  )
)

# 输出诊断表
cat("\n=== 多重共线性检验（VIF）===\n")
print(vif_df)
cat("\n判断标准：VIF < 4（无问题）；4-10（轻度，可接受）；>10（严重，需处理）\n")

# VIF可视化
p_vif <- ggplot(vif_df, aes(x = reorder(变量, VIF值), y = VIF值, 
                             fill = 诊断)) +
  geom_bar(stat = "identity", width = 0.7) +
  geom_hline(yintercept = 4, color = "orange", linetype = "dashed", size = 1) +
  geom_hline(yintercept = 10, color = "red", linetype = "dashed", size = 1) +
  coord_flip() +
  scale_fill_manual(values = c("正常" = "#2CA02C", "轻度共线性" = "#FF7F0E", 
                                "严重共线性（需处理）" = "#D62728")) +
  labs(title = "方差膨胀因子（VIF）检验", 
       x = "变量", y = "VIF值",
       subtitle = "橙线=4（轻度），红线=10（严重）") +
  theme_minimal(base_size = 14) +
  theme(axis.text.y = element_text(size = 12))

ggsave("plots/vif_check.png", p_vif, width = 10, height = 6, dpi = 300, bg = "white")
```

### 3. 异方差检验（Breusch-Pagan检验）

```r
library(lmtest)

# Breusch-Pagan检验
bp_test <- bptest(fitted_model)
cat("\n=== 异方差检验（Breusch-Pagan Test）===\n")
cat("统计量:", round(bp_test$statistic, 4), "\n")
cat("p值:", round(bp_test$p.value, 4), "\n")
if (bp_test$p.value < 0.05) {
  cat("结论：存在异方差性（p < 0.05），建议使用稳健标准误或WLS\n")
} else {
  cat("结论：无显著异方差性（p ≥ 0.05），满足同方差假设\n")
}

# 如果存在异方差，使用稳健标准误
library(sandwich)
library(lmtest)
coeftest(fitted_model, vcov = vcovHC(fitted_model, type = "HC3"))
```

### 4. 正态性检验

```r
# Shapiro-Wilk检验（样本量 < 5000时）
residuals_val <- residuals(fitted_model)
if (length(residuals_val) < 5000) {
  sw_test <- shapiro.test(residuals_val)
  cat("\n=== 残差正态性检验（Shapiro-Wilk）===\n")
  cat("统计量:", round(sw_test$statistic, 4), "\n")
  cat("p值:", round(sw_test$p.value, 4), "\n")
  if (sw_test$p.value < 0.05) {
    cat("结论：残差不服从正态分布（p < 0.05），需注意推断结论的稳健性\n")
  } else {
    cat("结论：残差服从正态分布（p ≥ 0.05）\n")
  }
}

# Kolmogorov-Smirnov检验（样本量 >= 5000时）
if (length(residuals_val) >= 5000) {
  ks_test <- ks.test(scale(residuals_val), "pnorm")
  cat("\n=== 残差正态性检验（K-S）===\n")
  cat("p值:", round(ks_test$p.value, 4), "\n")
}
```

### 5. 回归诊断结果汇总模板

```markdown
### 回归诊断结果

| 诊断项 | 检验方法 | 统计量 | p值 | 结论 |
|--------|---------|-------|-----|-----|
| 多重共线性 | VIF | 最大VIF=X.XX | — | 正常/轻度/严重 |
| 同方差性 | Breusch-Pagan | X.XX | X.XXX | 满足/违反 |
| 正态性 | Shapiro-Wilk | X.XX | X.XXX | 满足/违反 |
| 强影响点 | Cook's D | 发现X个 | — | 已处理/未处理 |

**诊断图**：

![回归诊断四图](plots/regression_diagnostics.png)
![VIF检验](plots/vif_check.png)

**结论**：[基于诊断结果说明回归结论的可靠性，以及如有违反假设时的处理方式]
```

---

## 第八部分：样本不平衡处理策略（强制执行）

> 当分类问题中少数类占比 < 15% 时，必须在建模前执行重采样策略，否则模型等同于无效。

### 为什么样本不平衡是致命问题？

在类别不平衡的数据集中（如ST占5%），模型会学会"对所有样本预测为多数类"这一捷径：
- **Accuracy 虚高**：95%的准确率，但完全没有识别出任何ST公司
- **Recall = 0**：少数类的召回率为零，模型对业务毫无价值
- **AUC ≈ 0.5**：等同于随机猜测

### 方法一：SMOTE过采样（推荐）

```r
library(themis)
library(recipes)
library(tidymodels)

# 在recipe中加入SMOTE步骤
recipe_smote <- recipe(ST ~ ., data = train_data) %>%
  step_normalize(all_numeric_predictors()) %>%
  step_smote(ST, over_ratio = 1)  # over_ratio=1 表示将少数类上采样至与多数类相同

# 或者使用step_rose（ROSE算法，适合小样本）
recipe_rose <- recipe(ST ~ ., data = train_data) %>%
  step_normalize(all_numeric_predictors()) %>%
  step_rose(ST)

# 验证重采样效果
smote_baked <- recipe_smote %>% 
  prep() %>% 
  bake(new_data = NULL)
cat("SMOTE后样本分布：\n")
print(table(smote_baked$ST))
```

### 方法二：欠采样（适合大数据集）

```r
# 在recipe中加入欠采样步骤
recipe_under <- recipe(ST ~ ., data = train_data) %>%
  step_normalize(all_numeric_predictors()) %>%
  step_downsample(ST, under_ratio = 1)  # under_ratio=1 表示多数类降采样至少数类数量

# 验证效果
under_baked <- recipe_under %>% 
  prep() %>% 
  bake(new_data = NULL)
cat("欠采样后样本分布：\n")
print(table(under_baked$ST))
```

### 方法三：调整分类阈值（不改变数据分布）

```r
# 方法三：不重采样，但降低预测阈值
# 先训练普通模型
fit_result <- fit(workflow, train_data)

# 获取概率预测
pred_probs <- predict(fit_result, test_data, type = "prob")

# 使用不同阈值，找最优F1或Recall
thresholds <- seq(0.05, 0.5, by = 0.05)
threshold_results <- map_dfr(thresholds, function(t) {
  pred_class <- factor(
    if_else(pred_probs$.pred_ST > t, "ST", "正常"), 
    levels = c("正常", "ST")
  )
  pred_df <- bind_cols(
    test_data %>% select(ST),
    .pred_class = pred_class,
    pred_probs
  )
  tibble(
    threshold = t,
    recall = recall(pred_df, truth = ST, estimate = .pred_class)$.estimate,
    precision = precision(pred_df, truth = ST, estimate = .pred_class)$.estimate,
    f1 = f_meas(pred_df, truth = ST, estimate = .pred_class)$.estimate,
    accuracy = accuracy(pred_df, truth = ST, estimate = .pred_class)$.estimate
  )
})

# 可视化不同阈值效果
p_threshold <- threshold_results %>%
  pivot_longer(c(recall, precision, f1, accuracy), 
               names_to = "指标", values_to = "值") %>%
  ggplot(aes(x = threshold, y = 值, color = 指标)) +
  geom_line(linewidth = 1.2) +
  geom_point(size = 2) +
  scale_color_manual(values = c("recall" = "#D62728", "precision" = "#1F77B4",
                                 "f1" = "#2CA02C", "accuracy" = "#9467BD")) +
  labs(title = "不同预测阈值下的模型性能",
       x = "分类阈值", y = "指标值",
       subtitle = "根据业务需求选择：高Recall优先降低阈值") +
  theme_minimal(base_size = 14)

ggsave("plots/threshold_analysis.png", p_threshold, 
       width = 10, height = 6, dpi = 300, bg = "white")

# 选择最优阈值（以F1最大化为例）
best_threshold <- threshold_results %>% 
  slice_max(f1, n = 1) %>% 
  pull(threshold)
cat("最优阈值（F1最大）:", best_threshold, "\n")
```

### 方法四：代价敏感学习（设置类别权重）

```r
# 方法四：设置class_weight
# 在模型定义时设置类别权重
rf_weighted <- rand_forest(mtry = tune(), trees = 500, min_n = tune()) %>%
  set_engine("ranger", 
             class.weights = c("正常" = 1, "ST" = sum(train_data$ST == "正常") / sum(train_data$ST == "ST"))) %>%
  set_mode("classification")

# XGBoost 设置 scale_pos_weight
xgb_weighted <- boost_tree(trees = tune()) %>%
  set_engine("xgboost", 
             scale_pos_weight = sum(train_data$ST == "正常") / sum(train_data$ST == "ST")) %>%
  set_mode("classification")
```

### 重采样策略选择指南

```
样本不平衡程度
├── 轻度（15% > 少数类 > 5%）
│   ├── 首选：SMOTE过采样
│   └── 备选：调整分类阈值
│
├── 中度（5% ≥ 少数类 > 1%）
│   ├── 首选：SMOTE + 调整阈值组合
│   └── 备选：代价敏感学习
│
└── 严重（少数类 ≤ 1%）
    ├── 首选：异常检测方法（孤立森林、自编码器）
    ├── 备选：SMOTE + 代价敏感学习
    └── 注意：获取更多少数类样本是根本解决方案
```

### 重采样效果验证

```r
# 必须验证重采样后的模型提升效果
# 对比：未处理 vs SMOTE vs 欠采样 vs 调整阈值

comparison_results <- bind_rows(
  no_resampling_metrics %>% mutate(策略 = "未处理（基准）"),
  smote_metrics %>% mutate(策略 = "SMOTE过采样"),
  under_metrics %>% mutate(策略 = "欠采样"),
  threshold_metrics %>% mutate(策略 = "调整阈值(0.2)")
) %>%
  filter(.metric %in% c("roc_auc", "recall", "f_meas", "accuracy"))

# 可视化策略对比
p_strategy_comparison <- ggplot(
  comparison_results, 
  aes(x = 策略, y = .estimate, fill = 策略)
) +
  geom_bar(stat = "identity", width = 0.6) +
  facet_wrap(~.metric, scales = "free_y") +
  scale_fill_manual(values = c(
    "未处理（基准）" = "#D62728", "SMOTE过采样" = "#1F77B4",
    "欠采样" = "#2CA02C", "调整阈值(0.2)" = "#FF7F0E"
  )) +
  labs(title = "重采样策略对比",
       subtitle = "对比关键指标：AUC、Recall（少数类识别能力）、F1",
       x = NULL, y = "指标值") +
  theme_minimal(base_size = 14) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1),
        legend.position = "none")

ggsave("plots/resampling_comparison.png", p_strategy_comparison,
       width = 12, height = 8, dpi = 300, bg = "white")
```



### EDA执行检查清单
- [ ] 单变量分析完成（分布、统计量、异常值）
- [ ] 双变量分析完成（自变量 vs 因变量）
- [ ] 相关性分析完成（热力图、多重共线性检测）
- [ ] 特征工程需求已识别（转换、异常值处理、缺失值处理）
- [ ] 所有图形已保存并采用统一SCI配色

### 建模执行检查清单
- [ ] 多模型对比框架已建立（tidymodels + workflowsets）
- [ ] 超参数调优已完成
- [ ] 模型性能对比可视化
- [ ] 最佳模型已选择并解释
- [ ] 所有建模图形已保存

### 报告生成检查清单
- [ ] 所有图形已按规范命名
- [ ] 图形已正确嵌入报告对应位置
- [ ] 图形引用路径正确
- [ ] 配色统一，风格一致
- [ ] 代码符合tidyverse风格规范