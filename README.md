# 🐦 Bird Detection with Temporal Context using YOLOv7

> Investigating whether temporal information improves object detection accuracy in time-lapse wildlife imagery using YOLOv7.

---

## 📌 Overview

This final-year university project explores how incorporating temporal data across image sequences affects object detection performance in ecological monitoring.

Standard YOLO-based approaches operate on individual frames. This project extends this by leveraging temporal relationships between frames to improve detection consistency and accuracy.

The model was developed using **Python, PyTorch and OpenCV**, with training performed on a **Linux High Performance Computing (HPC) cluster** using **Bash** batch scripts.

---

## 🛠 Technologies

- Python
- PyTorch
- YOLOv7
- OpenCV
- Linux
- Bash
- High Performance Computing (HPC)

---

## 🎯 My Contribution

- Implemented an end-to-end object detection pipeline using YOLOv7.
- Designed a temporal detection method using time-separated images.
- Trained models on a Linux HPC cluster using Bash batch jobs.
- Evaluated model performance against a single-frame baseline.
- Analysed results and documented findings in a technical dissertation.
- Developed a Java application to visualise detection outputs.

---

## 🧠 Temporal Method

The approach tests whether using images taken at different time intervals can improve detection.

- Compared images **7 hours apart** and **24 hours apart**.
- Used changes in **lighting and shadows** to highlight movement.
- Hypothesis: longer time gaps improve object visibility and reduce background noise.

---

## 🔬 Initial Testing

To validate the idea, experiments were conducted on small image samples.

- **7-hour gap** → Minimal visible difference.
- **24-hour gap** → Clearer bird outline due to environmental changes.

This suggested that greater temporal separation could help isolate meaningful motion.

![Temporal comparison](https://github.com/user-attachments/assets/4baa96d9-5d6d-4ee0-bbd5-64eced333e7c)

---

## 📊 Results

The temporal method was evaluated on the full dataset.

### Performance Comparison

| Method | mAP@0.5 | mAP@0.5–0.95 |
|---------|---------|--------------|
| Baseline | 0.254 | 0.110 |
| TA12 | 0.382 | 0.173 |
| 24h Before | 0.375 | 0.170 |
| **24h Before & After** | **0.402** | **0.182** |

### Key Improvements

- **58% improvement** in mAP@0.5 over the baseline.
- **65% improvement** in mAP@0.5–0.95 over the baseline.

These results demonstrate that incorporating 24-hour temporal context significantly improves object detection performance.

---

## 🧾 Conclusion

This project demonstrates that temporal feature extraction can improve object detection performance in time-lapse ecological datasets.

By leveraging environmental changes such as lighting and shadows, the model is better able to distinguish birds from background noise.

Alongside the machine learning pipeline, a **Java desktop application** was developed to visualise detection outputs and support ecological analysis.

---

## 🔮 Future Work

- Learnable temporal feature weighting.
- Integration with sequence-based deep learning models.
- Further optimisation using transfer learning and pre-trained weights.
- Real-time deployment on ecological monitoring systems.

---

## 🙏 Acknowledgements

This project builds upon the **YOLOv7** object detection framework by Wang et al.
