# Deep Plankton — ML Model Optimization

> Performance optimization research for a deep learning pipeline that classifies marine plankton species from microscopy images. Developed during my research internship at **INRIA Chile** (January–March 2025).

---

## About the Project

This repository documents my work optimizing the inference pipeline of a deep learning model for automated plankton classification, carried out at **INRIA Chile** — the Chilean branch of France's National Institute for Research in Digital Science and Technology ([INRIA](https://inria.fr)).

Plankton classification is a critical task in marine biology and oceanographic research. Manual classification is time-consuming and requires deep domain expertise; automated deep learning pipelines can process thousands of microscopy images per hour, but performance bottlenecks limit real-world deployment efficiency.

## What I Did

- Applied **Python performance profiling tools** to identify computational bottlenecks across the entire model inference pipeline
- Analyzed hotspots in data loading, image preprocessing, model forward pass, and postprocessing stages
- Worked alongside international researchers in a bilingual (Spanish/English) environment

## Tools & Technologies

| Category | Tools |
|---|---|
| Deep Learning | PyTorch |
| Profiling | cProfile, line_profiler, PyTorch Profiler |
| Data Processing | NumPy, pandas |
| Environment | Python 3.x, Linux |

## Key Insight

Performance profiling in deep learning pipelines consistently reveals that GPU utilization is undercut by CPU-bound preprocessing steps — not the model itself. Identifying and resolving these bottlenecks is what separates a research prototype from a production-ready system.

## Related Work

During the same internship, I also contributed to an ML optimization model in collaboration with **Concha y Toro** (the world's second-largest wine exporter by volume), applying similar profiling and optimization techniques to a different production domain.

## About INRIA Chile

INRIA Chile is a joint research center between France's INRIA and Chilean universities, funded by the Chilean government. INRIA (Institut National de Recherche en Sciences et Technologies du Numérique) is consistently ranked among the world's top computer science research institutions.

---

**Brandon Andrés Torres Bello**  
Computer Engineering student — Universidad de Valparaíso (graduating 2027)  
📧 brandontorres.dev@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/btorresdev) | [GitHub](https://github.com/brandontorresdev)
