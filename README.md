# Comparative Unsupervised Anomaly Detection & Explainable AI (XAI) for Operational ISP Networks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1wPfX0KzZdsFS5KWlWPK-kGevvfEpqbLP?usp=sharing)
[![Dataset](https://img.shields.io/badge/Dataset-Google%20Drive-blue)](https://drive.google.com/file/d/1kiHEJ6hzMuoa48y3BS45Y1-N1-T_SkX9/view?usp=sharing)
[![License: Research Only](https://img.shields.io/badge/License-Academic%20%26%20Research%20Only-green)](#license--ethics)

This repository provides the reproducible implementation code and dataset access accompanying our study:  
**"A Comparative Analysis of Unsupervised Anomaly Detection Models and Explainability Techniques in Operational ISP Networks."**

The framework evaluates four architecturally distinct unsupervised anomaly detectors—**Autoencoder (AE)**, **Isolation Forest (IF)**, **One-Class Support Vector Machine (OCSVM)**, and **Local Outlier Factor (LOF)**—against a **2-out-of-4 consensus reference** across multiple contamination thresholds (`1%`, `2%`, and `5%`), complemented by **global (SHAP)** and **local (LIME)** post-hoc interpretability analyses.

---

## 🔗 Quick Links

| Resource | Access Link |
| :--- | :--- |
| **Replication Code (Google Colab)** | [Open New Colab Notebook](https://drive.google.com/file/d/1kiHEJ6hzMuoa48y3BS45Y1-N1-T_SkX9/view?usp=sharing) |
| **Anonymized Dataset (`CSV`)** | [Download from Google Drive](https://drive.google.com/file/d/1kiHEJ6hzMuoa48y3BS45Y1-N1-T_SkX9/view?usp=sharing) |
| **Prior Dataset Repository** | [saiful-cse/isp-user-behavior-anomaly-dataset](https://github.com/saiful-cse/isp-user-behavior-anomaly-dataset) |

---

## 🧠 Experimental Framework

1. **Data Aggregation:** Event-level ISP metadata (**546,277** anonymized records) is aggregated into subscriber-level behavioral profiles (**398** unique users) using five non-payload attributes:
   - `total_events`
   - `mean_packet_length`
   - `max_packet_length`
   - `unique_src_ports`
   - `unique_dst_ports`
2. **Unsupervised Modeling:**
   - **Autoencoder (AE)** — Reconstruction-error based
   - **Isolation Forest (IF)** — Tree-partitioning based
   - **One-Class SVM (OCSVM)** — Boundary-estimation based
   - **Local Outlier Factor (LOF)** — Local density based
3. **Consensus & Sensitivity Analysis:** Models are evaluated across `1%`, `2%`, and `5%` contamination thresholds using a **2-out-of-4 consensus baseline** to examine model divergence, stability, and false-positive behavior.
4. **Comparative XAI:**
   - **Global Explanations:** `SHAP` feature importance ranking across the subscriber population.
   - **Local Explanations:** `LIME` instance-level diagnostic breakdowns for flagged subscribers.

---

## 📊 Dataset Summary

The experiments utilize the anonymized operational ISP event log (`user_logs_anonymized_546278_row.csv`) containing header- and metadata-level records only:

- **Fields:** `timestamp`, `user_id` (hashed/encoded), `protocol`, `src_port`, `dst_port`, `length`
- **Privacy Preservation:** All IP addresses, packet payloads, ISP identifiers, and personally identifiable information (PII) are strictly excluded. Original timestamps are retained without alteration.


---

## 🚀 How to Reproduce

1. Click the **[Open In Colab](https://drive.google.com/file/d/1kiHEJ6hzMuoa48y3BS45Y1-N1-T_SkX9/view?usp=sharing)** button above to launch the notebook.
2. Download `user_logs_anonymized_546278_row.csv` from the [Google Drive link](https://drive.google.com/file/d/1kiHEJ6hzMuoa48y3BS45Y1-N1-T_SkX9/view?usp=sharing) (or mount it from your Google Drive).
3. Run all cells sequentially to reproduce preprocessing, model comparison, confusion matrices, and SHAP/LIME visualizations.

---

## 📜 License & Ethics

This repository and the linked dataset are shared strictly for **academic and non-commercial research purposes**. They are not intended for user surveillance, profiling, traffic blocking, or production enforcement. No consent-sensitive or payload data is included.

---

## 📝 Citation

If you use this code or framework in your research, please cite both the current work and the foundational dataset publication:

**Current Study:**
```bibtex
@inproceedings{ullah2026comparative,
  title={A Comparative Analysis of Unsupervised Anomaly Detection Models and Explainability Techniques in Operational ISP Networks},
  author={Ullah, Saif},
  year={2026}
}
