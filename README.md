# 🧠 Medical Signal Processing Laboratory (MSPL) — Open Source

**Department of Biomedical Engineering (BME), Beijing University of Technology (BJUT)**

> Official affiliation: *Medical Signal Processing Laboratory (MSPL), Department of Biomedical Engineering (BME), Beijing University of Technology (BJUT)*
>
> This is the unified open-source repository of our laboratory. All released code is organized as self-contained subdirectories and indexed below. / 本仓库为实验室统一开源仓库，所有公开代码以独立子目录形式存放，并通过下方索引查找。

---

## 📰 News / 动态

- **2026-12-23**: The unified open-source repository of MSPL is launched / 实验室统一开源仓库正式建立。
- **2026-03-13**: **SQI-DOANet** — end-to-end workflow released / 端到端代码流程已发布。
- **2026-03-12**: **EFFNet** — end-to-end workflow released / 端到端代码流程已发布。

---

## 📚 Project Index / 项目索引

| # | Project | Signal | Task | Published in | Code |
|---|---------|--------|------|:---:|:---:|
| 01 | **MRASleepNet** | Single-channel EEG | Sleep stage classification / 睡眠分期 | J. Neural Eng., 2022 | [→](01%20MRASleepNet/) |
| 02 | **SQI-DOANet** | EEG (intraoperative) | Signal quality index & depth of anaesthesia / 信号质量与麻醉深度估计 | J. Neural Eng., 2024 | [→](02%20SQI-DOANet/) |
| 03 | **EFFNet** | 12-lead ECG | LVH identification / 左心室肥厚识别 | Heart Rhythm, 2026 | [→](03%20EFFNet/) |

*More projects coming soon / 更多项目持续更新中……*

---

## 🗂️ Projects / 项目一览

### 01 · MRASleepNet

**EN** | A multi-resolution attention network (FE + MRA + gMLP modules) for sleep stage classification using single-channel EEG, validated on Sleep-EDF and CAP.

**中文** | 基于单导联 EEG 的多分辨率注意力网络（特征提取 + MRA + gMLP 模块），用于睡眠分期，在 Sleep-EDF 与 CAP 数据库上验证。

Details & usage: [`01 MRASleepNet/README.md`](01%20MRASleepNet/README.md)

<details>
<summary>Citation / 引用</summary>

```bibtex
@article{10.1088/1741-2552/aca2de,
	author={Yu, Rui and Zhou, Zhuhuang and Wu, Shuicai and Gao, Xiaorong and Bin, Guangyu},
	title={MRASleepNet: A multi-resolution attention network for sleep stage classification using single-channel EEG},
	journal={Journal of Neural Engineering},
	url={http://iopscience.iop.org/article/10.1088/1741-2552/aca2de},
	year={2022}
}
```

</details>

---

### 02 · SQI-DOANet

**EN** | An EEG-based deep neural network combining SQINet (signal quality assessment) and DOANet (depth of anaesthesia estimation with dual attention + gated MLP), trained and evaluated on VitalDB with BIS as reference.

**中文** | 基于 EEG 的深度网络，由 SQINet（信号质量评估）与 DOANet（麻醉深度估计，含双注意力 + 门控 MLP 模块）组成，在 VitalDB 数据库上以 BIS 为参考训练与评估。

Details & usage: [`02 SQI-DOANet/README.md`](02%20SQI-DOANet/README.md)

<details>
<summary>Citation / 引用</summary>

```bibtex
@article{yu2024sqi_doanet,
  title   = {SQI-DOANet: electroencephalogram-based deep neural network for estimating signal quality index and depth of anaesthesia},
  author  = {Yu, Rui and Zhou, Zhen and Xu, Meng and Gao, Meng and Zhu, Ming and Wu, Shuliang and Gao, Xin and Bin, Gui},
  journal = {Journal of Neural Engineering},
  year    = {2024},
  volume  = {21},
  number  = {4},
  doi     = {10.1088/1741-2552/ad6592}
}
```

</details>

---

### 03 · EFFNet

**EN** | An efficient feature fusion network (CNN backbone + handcrafted features + fusion module + MoE) for left ventricular hypertrophy identification from 12-lead ECG, validated on UK Biobank (AUC = 0.933) with an external Qinghai cohort.

**中文** | 高效特征融合网络（CNN 骨干 + 手工特征 + 融合模块 + MoE），基于 12 导联 ECG 识别左心室肥厚，在 UK Biobank（AUC = 0.933）及青海外部队列上验证。

Details & usage: [`03 EFFNet/README.md`](03%20EFFNet/README.md)

<details>
<summary>Citation / 引用</summary>

```bibtex
@article{yu2026effnet,
  title   = {EFFNet: Efficient feature fusion network for left ventricular hypertrophy identification based on 12-lead electrocardiogram signals},
  author  = {Yu, Rui and Jia, Lei and Pu, Yu and Zhou, Zhuhuang and Lin, Lan and Gao, Xiaofeng and Bin, Guangyu},
  journal = {Heart Rhythm},
  publisher = {Elsevier},
  year    = {2026},
  issn    = {1547-5271},
  doi     = {10.1016/j.hrthm.2026.02.046},
  url     = {https://doi.org/10.1016/j.hrthm.2026.02.046}
}
```

</details>

---

## 🧭 Repository Conventions / 仓库约定

- **Self-contained projects / 项目自包含** — each subdirectory keeps its own `README.md`, `requirements.txt`, code, figures, and citation. / 每个子目录自带 README、依赖清单、代码、图与引用条目，可独立使用。
- **Numbered naming / 编号命名** — new projects are added as `04 <Name>`, `05 <Name>`, …, and registered in the index table above. / 新项目按序号命名，并在上方索引表中登记一行。
- **Data access / 数据获取** — databases used in each project (PhysioNet, VitalDB, UK Biobank, …) are publicly documented in the corresponding subdirectory README. / 各项目所用数据库及其申请方式见对应子目录 README。
- **Contact / 联系方式** — questions and collaboration inquiries are welcome via GitHub Issues. / 欢迎通过 GitHub Issues 提问或洽谈合作。
