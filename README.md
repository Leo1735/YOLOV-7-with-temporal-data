# 🐦 Bird Detection with Temporal Context using YOLOv7

> Investigating whether temporal information improves object detection accuracy in time-lapse wildlife imagery using YOLOv7.

---

## 📌 Overview

This project explores how incorporating temporal data across image sequences affects object detection performance in ecological monitoring.

Standard YOLO-based approaches operate on individual frames. This project extends this by leveraging temporal relationships between frames to improve detection consistency and accuracy.

---

## 🎯 My Contribution

- Implemented an object detection pipeline using YOLOv7  
- Designed a temporal method using time-separated images  
- Evaluated performance against a single-frame baseline  
- Analysed results and trade-offs  

---

## 🧠 Temporal Method

The approach tests whether using images taken at different time intervals can improve detection.

- Compared images **7 hours apart vs 24 hours apart**
- Used changes in **lighting and shadows** to highlight movement
- Hypothesis: longer time gaps improve object visibility and reduce noise

---

## 🔬 Initial Testing

To validate the idea, experiments were conducted on small image samples:

- **7-hour gap** → minimal visible difference  
- **24-hour gap** → clearer bird outline due to environmental changes  

This suggests temporal separation can help isolate meaningful motion.

![Temporal comparison](https://github.com/user-attachments/assets/4baa96d9-5d6d-4ee0-bbd5-64eced333e7c)

---

## 📊 Results

The temporal method was evaluated on the full dataset.

### Performance Comparison

| Method                | mAP@0.5 | mAP@0.5–0.95 |
|----------------------|--------|--------------|
| Baseline             | 0.254  | 0.110        |
| TA12                 | 0.382  | 0.173        |
| 24h before           | 0.375  | 0.170        |
| **24h before & after** | **0.402** | **0.182** |

### Key Improvements

- **+58% mAP@0.5** over baseline  
- **+65% mAP@0.5–0.95** over baseline  

These results show that incorporating 24-hour temporal context significantly improves detection performance.

---

## 🧾 Conclusion

This project demonstrates that temporal feature extraction can improve object detection performance in time-lapse ecological datasets.

By leveraging environmental changes such as lighting and shadows, the model is better able to distinguish birds from background noise.

A Java-based application was also developed to visualise detection outputs and support ecological analysis.

---

## 🔮 Future Work

- Learnable temporal feature weighting  
- Integration with sequence/video-based models  
- Further optimisation using pre-trained weights  

---

## 🙏 Acknowledgements

Based on YOLOv7 by Wang et al.
