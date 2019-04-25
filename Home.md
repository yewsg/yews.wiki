![logo](https://github.com/lijunzh/yews/blob/master/logo/logo.gif)

Yews is an open-source project dedicated to providing a **deep learning framework for processing seismological** data. It contains abstract classes for deep learning tasks as well as automation tools for preparing seismic dataset.

## Contents

 * [News](#news)
 * [Roadmap](#roadmap)
 * [Acknowledging](#acknowledging)

## News
##### [April 25 2019] CPIC model on Marina dataset was trained up to 99.5% accuracy.
* Add `yews.datasets.mariana` module
* Training used the same setup as `examples/wenchuan.py`
##### [April 17 2019] Add tests
* `yews.transforms` is covered 100%
* `yews.datasets` is covered 100%
##### [April 16 2019] Redesigne datasets classes
* Refactorize ``yews.datasets``
* Add ``memmap`` support to ``.npy`` datasets
##### [April 15 2019] Documentation online
* Documentation is now available on the custom domain at https://www.yews.info
##### [April 14 2019] Unit Test added
* `yews.transforms` module is under unit test
##### [April 12 2019] Improvement for the GitHub repo
* A [logo](https://github.com/lijunzh/yews/blob/master/logo/logo.gif) added on the top of README.md
* Travis-CI and Codecov have been set up for Linux platform
* AppVeyor have been set up for Windows platform

##### [April 10 2019] Workshop @ GT ML for Seismic
We held our first internal workshop to introduce the Yews package and open for the internal alpha test.

## Roadmap
### Long-term goal

- Processing seismic waveform data by deep learning
- Peripheral tools to facilitate research in seismic processing

### Short-term goal

- [x] Release an alpha test version (0.0.1) in April 2019
- [ ] Additional alpha test version (0.0.2 - 0.0.3)
- [ ] Release beta test version (tentatively v0.0.5) in August 2019
- [ ] Release the first stable version (v0.1.0) in December 2019

### To-do list

- [ ] Refactorization of `yews.dataset` and add unittest
- [ ] Refactorization of `yews.train` (tentatively renamed to `yews.utils`) and add unittest
- [ ] Get a list of feature request from EAS scholars

## Acknowledging

Please support the project by acknowledging the use of it. The citations help us keep it alive. If you use Yews  for work resulting in an academic publication, we would be grateful if you cite one of the following papers:

- <em>Zhu, L., Peng, Z., McClellan, J., Li, C., Yao, D., Li, Z., & Fang, L.</em> (2019).<br> 
  [Deep learning for seismic phase detection and picking in the aftershock zone of 2008 Mw7. 9 Wenchuan.](https://arxiv.org/pdf/1901.06396) <br> 
  arXiv preprint <br> 
  [arXiv:1901.06396](https://arxiv.org/abs/1901.06396). <br>

- <em>Zhu, L., Peng, Z., & McClellan, J.</em> (2018, October). <br>
  [Deep learning for seismic event detection of earthquake aftershocks.](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8645360) <br>
  In 2018 52nd Asilomar Conference on Signals, Systems, and Computers (pp. 1121-1125). IEEE. <br>
  DOI: [10.1109/ACSSC.2018.8645360](https://ieeexplore.ieee.org/abstract/document/8645360)

- <em>Zhu, L., Peng, Z., & McClellan, J. </em> (2018, June). <br> 
  [Event Detection and Phase Picking Based on Deep Convolutional Neural Networks.](http://www.earthdoc.org/publication/publicationdetails/?publication=92440) <br>
  In 80th EAGE Conference and Exhibition 2018. <br>
  DOI: [10.3997/2214-4609.201801052](http://www.earthdoc.org/publication/publicationdetails/?publication=92440)

- <em>Zhu, L., Li, Z., Li, C., Wang, B., Chen, Z., McClellan, J. H., & Peng, Z.</em> (2017, December). <br>
  [Machine-Learning Inspired Seismic Phase Detection for Aftershocks of the 2008 MW7. 9 Wenchuan Earthquake.](http://adsabs.harvard.edu/abs/2017AGUFM.S41D..08Z) <br>
  In AGU Fall Meeting Abstracts, 2017.