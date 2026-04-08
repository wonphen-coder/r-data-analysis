# 统一可视化主题规范

> 本文档是 r-data-analysis 技能的参考文档，包含 R 图表可视化审核标准、SCI配色方案、全局主题设置。

---

## 第一部分：DS可视化审核清单（强制执行）

每次分析执行后，DS必须审核所有可视化图表，确认以下检查项：

### 分类变量柱状图四步检查法

```
┌─────────────────────────────────────────────────────────────┐
│  【Step 1】因子水平顺序检查                                    │
│  - 分组变量是否明确指定了 factor(levels = c(...))？           │
│  - levels顺序是否与期望的X轴显示顺序一致？                     │
│  - 如果是if_else创建的标签，是否在分组后转因子？               │
├─────────────────────────────────────────────────────────────┤
│  【Step 2】颜色映射检查                                       │
│  - scale_fill_manual()的颜色向量顺序是否与levels一致？        │
│  - 或使用命名向量明确指定：c("标签A" = COLOR_P, "标签B" = COLOR_S)│
│  - 是否采用SCI配色方案（Nature/Science/IBM/Tol）？            │
├─────────────────────────────────────────────────────────────┤
│  【Step 3】Y轴范围检查                                        │
│  - 是否使用 coord_cartesian(ylim = ...) 而非 scale_y_continuous(limits = ...)│
│  - Y轴上限是否留有10%边距（max(value) * 1.1）？                │
│  - 是否有数据点被截断（检查console是否有Removed rows警告）？  │
├─────────────────────────────────────────────────────────────┤
│  【Step 4】X轴标签与坐标轴方向检查（结合高清规范）             │
│  标签长度规则：                                              │
│  - 标签 ≤ 4个汉字：无需旋转                                  │
│  - 标签 > 4个汉字且 ≤ 8个汉字：旋转45°                       │
│    theme(axis.text.x = element_text(angle=45, hjust=1))    │
│  - 标签 > 8个汉字：必须 coord_flip() 改为水平柱状图           │
│  坐标轴方向规则：                                            │
│  - 特征重要性排名：必须 coord_flip()，按值排序               │
│  - 长标签分类比较：必须 coord_flip()                         │
│  高清图片规范（强制）：                                       │
│  - dpi = 300，base_size ≥ 14，width ≥ 8英寸                │
│  - 每张图必须在报告对应章节嵌入（Markdown图片语法）           │
└─────────────────────────────────────────────────────────────┘
```

### 审核标记规范

DS审核可视化后，必须在报告中明确标注：

```markdown
**可视化审核确认**：
- [x] 所有分组柱状图已执行四步检查
- [x] 无数据点被Y轴截断
- [x] X轴标签无重叠
- [x] 颜色映射与标签一致
- [x] 采用统一SCI配色方案
```

如果发现问题，DS必须打回DA修正，**不允许带着可视化错误进入业务结论审核阶段**。

---

## 第二部分：SCI配色方案与全局主题

### 核心配色方案（SCI风格）

**所有分析报告必须采用以下配色方案之一，确保可视化风格统一**：

```r
# 1. Nature配色方案（默认）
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

# 5. viridis顺序配色（连续变量）
# 用于顺序变量或发散数据
viridis_colors <- c("#440154", "#414487", "#2A788E", "#22A884",
                    "#7AD151", "#FDE725")
```

### 配色使用规范

```r
# 不同分析场景的颜色选择规范

# 1. 分类变量（无序）→ 使用定性配色
# 默认使用Nature配色方案
scale_fill_manual(values = nature_colors)
scale_color_manual(values = nature_colors)

# 2. 顺序变量（如低、中、高）→ 使用顺序配色
scale_fill_viridis_d(option = "plasma")
scale_color_viridis_d(option = "magma")

# 3. 发散数据（如相关性、差异）→ 使用发散配色
scale_fill_gradient2(low = "#2166AC", mid = "#F7F7F7", high = "#B2182B", midpoint = 0)
scale_color_gradient2(low = "#2166AC", mid = "#F7F7F7", high = "#B2182B", midpoint = 0)

# 4. 二元对比（如A/B测试）→ 使用高对比度双色
binary_colors <- c("#1F77B4", "#D62728")  # 蓝 vs 红

# 5. 时间序列 → 使用连续色阶
scale_fill_viridis_c(option = "viridis")
scale_color_viridis_c(option = "viridis")
```

### 全局主题设置

```r
# 全局SCI风格主题函数
# ⚠️ 核心改进：base_size 强制 >= 14，确保图片字体清晰可读
theme_sci <- function(base_size = 14, base_family = "sans") {
  theme_minimal(base_size = base_size, base_family = base_family) +
  theme(
    # 网格线
    panel.grid.major = element_line(color = "grey90", linewidth = 0.2),
    panel.grid.minor = element_blank(),
    
    # 背景
    panel.background = element_rect(fill = "white", color = NA),
    plot.background = element_rect(fill = "white", color = NA),
    
    # 文本（字体放大）
    axis.text = element_text(color = "black", size = base_size * 0.9),
    axis.title = element_text(face = "bold", color = "black", size = base_size * 1.1),
    plot.title = element_text(face = "bold", size = base_size * 1.3, hjust = 0.5),
    plot.subtitle = element_text(size = base_size * 1.0, hjust = 0.5, color = "grey40"),
    plot.caption = element_text(size = base_size * 0.8, color = "grey60", hjust = 1),
    
    # 图例
    legend.position = "bottom",
    legend.title = element_text(face = "bold", size = base_size * 0.9),
    legend.text = element_text(size = base_size * 0.85),
    legend.background = element_rect(fill = "white", color = NA),
    legend.box.background = element_rect(fill = "white", color = "grey80"),
    
    # 边距
    plot.margin = margin(15, 15, 15, 15),
    
    # 坐标轴
    axis.line = element_line(color = "black", linewidth = 0.5),
    axis.ticks = element_line(color = "black"),
    axis.ticks.length = unit(0.15, "cm"),
    
    # 分面
    strip.background = element_rect(fill = "grey95", color = "grey80"),
    strip.text = element_text(face = "bold", size = base_size * 0.95)
  )
}

# 应用全局主题（分析开始时必须执行，base_size 不能低于 14）
theme_set(theme_sci(base_size = 14))
```

### 图形保存规范（高清强制要求）

```r
# ⚠️ 强制规范：dpi = 300，确保图片清晰可读，可放大显示
save_plot <- function(plot_obj, filename, 
                      width = 10, height = 8, 
                      dpi = 300, bg = "white") {
  ggsave(
    filename = filename,
    plot = plot_obj,
    width = width,
    height = height,
    dpi = dpi,        # 强制300dpi，不可低于此值
    bg = bg,
    device = "png"
  )
  cat("图片已保存：", filename, "\n")
  cat("尺寸：", width, "x", height, "英寸，", dpi, "dpi\n")
}

# 使用示例
save_plot(p_eda, "plots/eda_distribution.png", width = 12, height = 8)
save_plot(p_heatmap, "plots/correlation_heatmap.png", width = 10, height = 9)
save_plot(p_model, "plots/model_comparison.png", width = 12, height = 7)
```

### 绘图函数模板

```r
# 标准绘图函数模板
create_sci_plot <- function(data, x_var, y_var, fill_var = NULL, 
                           plot_type = "scatter", title = "", 
                           subtitle = "", color_palette = "nature") {
  
  # 选择配色方案
  palette_colors <- switch(
    color_palette,
    "nature" = nature_colors,
    "science" = science_colors,
    "ibm" = ibm_colors,
    "tol" = tol_colors,
    nature_colors  # 默认
  )
  
  # 创建基础绘图
  p <- ggplot(data, aes_string(x = x_var, y = y_var, fill = fill_var, color = fill_var))
  
  # 添加几何对象
  if (plot_type == "scatter") {
    p <- p + geom_point(alpha = 0.7, size = 2.5)
  } else if (plot_type == "boxplot") {
    p <- p + geom_boxplot(alpha = 0.8, outlier.shape = 16, outlier.size = 2)
  } else if (plot_type == "bar") {
    p <- p + geom_bar(stat = "identity", alpha = 0.8, position = position_dodge())
  } else if (plot_type == "line") {
    p <- p + geom_line(linewidth = 1.2) + geom_point(size = 3)
  } else if (plot_type == "density") {
    p <- p + geom_density(alpha = 0.6, linewidth = 1)
  }
  
  # 应用配色和主题
  if (!is.null(fill_var)) {
    if (is.factor(data[[fill_var]]) || is.character(data[[fill_var]])) {
      # 分类变量使用定性配色
      p <- p + scale_fill_manual(values = palette_colors) +
              scale_color_manual(values = palette_colors)
    } else {
      # 连续变量使用顺序配色
      p <- p + scale_fill_viridis_c(option = "viridis") +
              scale_color_viridis_c(option = "viridis")
    }
  }
  
  # 添加标签和标题
  p <- p +
    labs(
      title = title,
      subtitle = subtitle,
      x = x_var,
      y = y_var,
      fill = if(!is.null(fill_var)) fill_var else NULL,
      color = if(!is.null(fill_var)) fill_var else NULL
    )
  
  return(p)
}

# 使用示例
# p <- create_sci_plot(data, "area", "price", fill_var = "district", 
#                     plot_type = "boxplot", title = "价格按地区分布",
#                     color_palette = "nature")
```

---

## 第三部分：图形文件管理与报告嵌入

### 图形文件管理规范

```r
# 1. 创建标准化目录结构
dir.create("analysis_plots", showWarnings = FALSE)
dir.create("analysis_plots/eda", showWarnings = FALSE)
dir.create("analysis_plots/models", showWarnings = FALSE)
dir.create("analysis_plots/diagnostics", showWarnings = FALSE)

# 2. 图形命名规范
# 格式：分析类型_变量_方法_序号.png
# 示例：
# - eda_hist_price_01.png
# - eda_box_area_district_01.png
# - corr_heatmap_all_01.png
# - model_comparison_rmse_01.png
# - vip_top10_01.png

# 3. 图形保存函数
save_sci_plot <- function(plot_obj, filename, width = 10, height = 8, dpi = 300) {
  ggsave(
    filename = file.path("analysis_plots", filename),
    plot = plot_obj,
    width = width,
    height = height,
    dpi = dpi,
    bg = "white",
    device = "png"
  )
}

# 4. 批量保存图形
plots_to_save <- list(
  "eda/eda_hist_price_01.png" = price_hist_plot,
  "eda/eda_box_area_district_01.png" = area_box_plot,
  "eda/eda_scatter_price_area_01.png" = price_area_scatter,
  "eda/corr_heatmap_all_01.png" = corr_heatmap,
  "models/model_comparison_rmse_01.png" = model_comparison_plot,
  "models/vip_top10_01.png" = vip_plot
)

# 保存所有图形
walk2(plots_to_save, names(plots_to_save), save_sci_plot)
```

### 报告嵌入规范

```markdown
# 分析报告示例（包含图形嵌入）

## 1. 探索性分析

### 1.1 单变量分析

**价格变量分布**：

![价格分布直方图](analysis_plots/eda/eda_hist_price_01.png)

从图中可以看出，价格呈右偏分布，中位数为 XXX，均值为 XXX。

### 1.2 双变量分析

**价格与面积关系**：

![价格-面积散点图](analysis_plots/eda/eda_scatter_price_area_01.png)

散点图显示价格与面积呈正相关关系，相关系数为 0.XX。

### 1.3 相关性分析

**全变量相关性矩阵**：

![相关性热力图](analysis_plots/eda/corr_heatmap_all_01.png)

## 2. 建模分析

### 2.1 多模型对比

**各模型性能对比结果**：

![模型性能对比](analysis_plots/models/model_comparison_rmse_01.png)

### 2.2 特征重要性

**最终模型的特征重要性排名**：

![特征重要性](analysis_plots/models/vip_top10_01.png)
```

### 可视化审核检查清单

DS审核时必须检查以下项目：

- [ ] **配色一致性**：所有图表采用统一SCI配色方案
- [ ] **主题统一性**：所有图表使用相同主题设置
- [ ] **图形质量**：分辨率足够（300 dpi），无模糊
- [ ] **文件管理**：图形按规范命名和存储
- [ ] **报告嵌入**：图形正确嵌入报告对应位置
- [ ] **引用正确**：报告中的图形引用路径正确
- [ ] **配色合理**：根据变量类型选择合适的配色方案
- [ ] **可访问性**：配色方案考虑色觉障碍用户

---

## 第四部分：EDA三阶段可视化规范

### 阶段1：单变量分析可视化

```r
# 连续变量
# 1. 直方图 + 密度图
p_hist <- create_sci_plot(data, "variable", NULL, plot_type = "density", 
                         title = "变量分布", color_palette = "nature")

# 2. 箱线图
p_box <- ggplot(data, aes(y = variable)) +
  geom_boxplot(fill = nature_colors[1], alpha = 0.8) +
  labs(title = "变量箱线图", y = "变量值")

# 3. QQ图（正态性检验）
p_qq <- ggplot(data, aes(sample = variable)) +
  stat_qq() + stat_qq_line(color = "red") +
  labs(title = "QQ图（正态性检验）")
```

### 阶段2：双变量分析可视化

```r
# 连续自变量 vs 连续因变量
p_scatter <- create_sci_plot(data, "predictor", "response", 
                           plot_type = "scatter",
                           title = "自变量-因变量关系",
                           subtitle = "散点图与趋势线")

# 分类自变量 vs 连续因变量
p_box_group <- create_sci_plot(data, "group_var", "response", 
                              fill_var = "group_var",
                              plot_type = "boxplot",
                              title = "按分组变量对比",
                              color_palette = "science")

# 添加统计显著性
library(ggpubr)
p_box_group <- p_box_group +
  stat_compare_means(
    method = "anova",
    label = "p.format",
    label.y = max(data$response) * 1.1
  )
```

### 阶段3：相关性分析可视化

```r
# 相关性热力图
library(reshape2)
cor_matrix <- cor(data_numeric, use = "complete.obs")
cor_melted <- melt(cor_matrix)

p_heatmap <- ggplot(cor_melted, aes(x = Var1, y = Var2, fill = value)) +
  geom_tile(color = "white") +
  scale_fill_gradient2(
    low = "#2166AC", mid = "#F7F7F7", high = "#B2182B",
    midpoint = 0, limit = c(-1, 1),
    name = "Pearson相关系数"
  ) +
  theme_sci() +
  theme(
    axis.text.x = element_text(angle = 45, hjust = 1),
    axis.title = element_blank()
  ) +
  coord_fixed() +
  geom_text(aes(label = sprintf("%.2f", value)), 
            color = "black", size = 3, fontface = "bold")
```

---

## 第五部分：预测分析多模型对比可视化

### 多模型性能对比

```r
# 使用workflowsets的自动可视化
library(workflowsets)

# 1. 模型性能对比图
p_model_compare <- autoplot(tuned_models, metric = "rmse") +
  labs(
    title = "多模型性能对比",
    subtitle = "基于5折交叉验证的RMSE",
    x = "模型",
    y = "RMSE（越小越好）"
  ) +
  theme_sci() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# 2. 超参数调优过程图
p_tuning <- autoplot(tuned_models, type = "performance") +
  labs(
    title = "超参数调优过程",
    subtitle = "不同超参数组合的性能表现"
  ) +
  theme_sci()

# 3. 学习曲线分析
p_learning <- autoplot(tuned_models, type = "learning_curve") +
  labs(
    title = "学习曲线分析",
    subtitle = "训练集大小对模型性能的影响"
  ) +
  theme_sci()
```

### 模型解释可视化

```r
# 1. 特征重要性（VIP图）
library(vip)
p_vip <- final_fit %>%
  extract_fit_parsnip() %>%
  vip(
    num_features = 15,
    geom = "point",
    fill = nature_colors[1],
    color = nature_colors[1]
  ) +
  labs(
    title = "特征重要性排名",
    subtitle = "基于最终模型"
  ) +
  theme_sci()

# 2. 部分依赖图（PDP）
library(pdp)
p_pdp <- partial(
  final_fit %>% extract_fit_parsnip(),
  pred.var = "important_var",
  train = train_data
) %>%
  autoplot() +
  labs(
    title = "部分依赖图",
    subtitle = "重要变量对预测的影响",
    x = "重要变量",
    y = "预测值"
  ) +
  theme_sci() +
  geom_line(color = nature_colors[2], linewidth = 1.5)

# 3. 残差分析图
p_residuals <- augment(final_fit, new_data = test_data) %>%
  ggplot(aes(x = .fitted, y = .resid)) +
  geom_point(alpha = 0.6, color = nature_colors[3]) +
  geom_hline(yintercept = 0, linetype = "dashed", color = "red") +
  geom_smooth(method = "loess", color = nature_colors[1], se = FALSE) +
  labs(
    title = "残差分析图",
    subtitle = "检查模型假设是否满足",
    x = "拟合值",
    y = "残差"
  ) +
  theme_sci()
```

---

## 总结：可视化执行检查清单

### EDA可视化检查
- [ ] 单变量分析图形完整（直方图、箱线图、QQ图）
- [ ] 双变量分析图形完整（散点图、分组箱线图）
- [ ] 相关性分析图形完整（热力图、网络图）
- [ ] 所有图形采用统一SCI配色方案
- [ ] 图形标题、标签清晰完整

### 建模可视化检查
- [ ] 多模型对比图完整
- [ ] 超参数调优过程图完整
- [ ] 特征重要性图完整
- [ ] 部分依赖图（如适用）完整
- [ ] 残差分析图完整
- [ ] 所有模型图形采用统一配色

### 报告与文件管理检查
- [ ] 所有图形按规范命名和保存
- [ ] 图形文件组织有序（按EDA/Models/Diagnostics分类）
- [ ] 报告中的图形引用路径正确
- [ ] 图形分辨率足够（300 dpi）
- [ ] 图形背景为白色，适合打印和展示

### DS可视化审核确认
**每次分析完成后，DS必须在报告中明确标注**：

```markdown
## 可视化审核确认（DS）

- [x] 所有EDA图形已执行四步检查法
- [x] 所有建模图形配色统一、风格一致
- [x] 无数据点被Y轴截断
- [x] X轴标签清晰无重叠
- [x] 采用Nature/Science配色方案
- [x] 图形文件已按规范保存和管理
- [x] 报告图形嵌入位置正确

**审核人**：数据科学家（DS）
**审核时间**：YYYY-MM-DD
```

> **重要提醒**：如果任何可视化不符合规范，DS必须打回DA修正，不允许带着可视化问题进入业务结论审核阶段。
