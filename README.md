# S2C2Seg++ on maritime benchmarks

**[Open the supplementary PDF (9 pages)](https://yhflq.github.io/S2C2Seg-Sup/sup.pdf)**

*Training-Free Maritime Scene Segmentation on USV Benchmarks*  
Yuhao Qing, Yueying Wang, Weidong Zhang, Jie Wen, and Xin Xu

How well can a model segment water, sky, and obstacles from an unmanned surface vehicle (USV) without training on maritime images? This supplement evaluates S2C2Seg and S2C2Seg++ alongside eight training-free baselines and the supervised WaSR model. We use MaSTr1325 for configuration selection and reserve GBA for held-out testing.

## Results on GBA

S2C2Seg++ achieves **90.7% mIoU** with its released configuration, 7.2 percentage points above ProxyCLIP. With the configuration selected on MaSTr1325, it reaches **93.2% mIoU**. The report also measures how closely the predicted water edge follows the annotated boundary.

## Guide to the figures and tables

| Topic | Where to look |
| --- | --- |
| Datasets, evaluation metrics, and configuration selection | Section II |
| Overall accuracy and results across seven GBA sequences | Section III, Tables I–III |
| Water-edge localization errors | Section IV, Figure 1 |
| Performance with 150- and 171-class vocabularies | Section V, Table IV |
| Error maps and segmentation examples on held-out images | Section VI, Figures 2–3 |
| Category pruning with small vocabularies | Section VII |
