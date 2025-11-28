# 木材树脂浸注/聚合物填充改性数据特征说明（中文）

本文档对 CSV 模板中每一列特征进行详细中文说明，便于数据积累、文献提取及机器学习建模。

---

## 一、文献信息模块（Metadata）

- **Paper_ID**：文献唯一编号，用于数据管理。
- **Title**：论文标题。
- **Authors**：作者列表，按照原文顺序。
- **Year**：发表年份。
- **Journal**：期刊名称。
- **DOI**：数字对象唯一标识符。
- **Country**：实验进行国家。
- **Notes**：其他备注或特殊说明。

## 二、木材基本信息（Wood Material）

- **Species**：树种名称，如杉木、松木等。
- **Wood_Type**：心材（heartwood）、边材（sapwood）或混合。
- **Botanical_Group**：植物学分类，如针叶材/阔叶材。
- **Density_unmodified (g/cm³)**：未改性木材密度。
- **Moisture_content_before_treatment (%)**：改性前含水率。
- **Initial_Condition**：初始状态，如鲜材、风干或烘干。
- **Anatomical_info**：木材解剖特征，如导管直径、射线宽度、纤维长度等。
- **Growth_ring_orientation**：年轮方向（径向、切向、混合）。
- **Sample_source**：样品来源（种植林或天然林）。

## 三、试件信息（Specimen Geometry）

- **Specimen_length (mm)**：试件长度。
- **Specimen_width (mm)**：试件宽度。
- **Specimen_thickness (mm)**：试件厚度。
- **Number_of_replicates**：重复样品数量。
- **Standard_used_for_preparation**：试件制备标准（ISO/ASTM/GB等）。
- **Density_after_conditioning (g/cm³)**：调湿后的密度。

## 四、树脂/聚合物体系（Resin / Polymer System）

- **Resin_type**：树脂类型，如PF、UF、FA、PMMA、环氧等。
- **Polymer_name_full**：聚合物全名。
- **Resin_form (monomer/prepolymer)**：树脂形态（单体/预聚物）。
- **Resin_solid_content (%)**：树脂固含量。
- **Resin_molecular_weight**：分子量（若已报告）。
- **Resin_viscosity (mPa·s)**：粘度。
- **Solvent_type**：溶剂类型。
- **Catalyst_type**：催化剂类型。
- **Catalyst_ratio (%)**：催化剂比例。
- **Resin_concentration (%)**：溶液中树脂浓度。
- **Monomer_content (%)**：单体含量。
- **Dilution_ratio**：稀释比例。

## 五、浸注工艺参数（Impregnation Process）

- **Process_flow**：总体工艺流程描述。
- **Vacuum_pressure (MPa)**：真空阶段压力。
- **Vacuum_time (min)**：真空时间。
- **Pressure_level (MPa)**：加压阶段压力。
- **Pressure_time (min)**：加压时间。
- **Temperature_during_impregnation (°C)**：浸注温度。
- **Curing_temperature (°C)**：固化温度。
- **Curing_time (h)**：固化时间。
- **Curing_method**：固化方式（烘箱、蒸汽、微波等）。
- **Post-curing_temperature (°C)**：后固化温度。
- **Post-curing_time (h)**：后固化时间。
- **Drying_temperature (°C)**：干燥温度。
- **Drying_time (h)**：干燥时间。
- **Conditioning_RH (%)**：调湿相对湿度。
- **Conditioning_temperature (°C)**：调湿温度。

## 六、改性效果指标（Treatment Outcomes）

- **WPG (%)**：重量百分比增益。
- **Density_after_treatment (g/cm³)**：改性后密度。
- **Density_increase (%)**：密度提升百分比。
- **Resin_uptake (kg/m³)**：树脂吸收量。
- **Penetration_depth (μm)**：树脂渗透深度。
- **Bulking (%)**：膨胀率。
- **Swelling_after_modification (%)**：改性后膨胀率。

## 七、力学性能（Mechanical Properties）

- **MOE_unmodified (GPa)**：未改性抗弯弹性模量。
- **MOE_modified (GPa)**：改性后抗弯弹性模量。
- **MOE_improvement (%)**：弹性模量提升率。
- **MOR_unmodified (MPa)**：未改性抗弯强度。
- **MOR_modified (MPa)**：改性后抗弯强度。
- **MOR_improvement (%)**：抗弯强度提升率。
- **Compression_strength_unmodified (MPa)**：压缩强度（未改性）。
- **Compression_strength_modified (MPa)**：压缩强度（改性后）。
- **Compression_improvement (%)**：压缩强度提升率。
- **Tensile_strength_unmodified (MPa)**：拉伸强度（未改性）。
- **Tensile_strength_modified (MPa)**：拉伸强度（改性后）。
- **Tensile_improvement (%)**：拉伸强度提升率。
- **Shear_strength_unmodified (MPa)**：剪切强度（未改性）。
- **Shear_strength_modified (MPa)**：剪切强度（改性后）。
- **Hardness_unmodified**：硬度（未改性）。
- **Hardness_modified**：硬度（改性后）。
- **Impact_unmodified (J/m)**：冲击韧性（未改性）。
- **Impact_modified (J/m)**：冲击韧性（改性后）。

## 八、物理性能（Physical Properties）

- **Water_absorption (%)**：吸水率。
- **Dimensional_stability (%)**：尺寸稳定性。
- **Anti-swelling_efficiency (ASE, %)**：抗膨胀效率。
- **EMC (%)**：平衡含水率。
- **Contact_angle (°)**：接触角。

## 九、热/化学性能（Thermal/Chemical）

- **TG_Tonset (°C)**：热重分析起始分解温度。
- **TG_char_yield (%)**：热重分析残炭率。
- **FTIR_peaks_changes**：傅里叶红外峰变化。
- **DSC_Tg (°C)**：玻璃转变温度。
- **Chemical_retention (%)**：化学固着率。

## 十、微观表征（Microscopy / Structure）

- **SEM_observation**：扫描电子显微镜观察（渗透、填充情况）。
- **Cell_wall_thickness_change (%)**：细胞壁厚度变化。
- **Lumen_filling**：导管/射线充填情况（完全/部分/无）。
- **Polymer_distribution**：聚合物分布（细胞壁/管腔/两者）。

## 十一、实验标准（Standards）

- **Mechanical_test_standard**：力学测试标准。
- **Conditioning_standard**：调湿标准。
- **Sample_preparation_standard**：样品制备标准。

## 十二、环境与耐久性（Environmental / Durability）

- **Durability_test**：耐久性测试类型（真菌腐蚀、白蚁等）。
- **UV_aging_time (h)**：紫外老化时间。
- **Weathering_cycles**：风化循环次数。
- **Mass_loss (%)**：质量损失百分比。

## 十三、机器学习相关（ML Targets）

- **Target_property**：机器学习预测的目标属性。
- **Prediction_task**：任务类型（回归/分类）。
- **Feature_importance_notes**：特征重要性或备注。

---

此模板覆盖了木材改性实验可能涉及的几乎所有参数、工艺和性能特征，确保数据积累和机器学习建模时不会遗漏关键信息。

