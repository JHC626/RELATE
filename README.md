<h1 align="center"> ReLATE: Reliable Evidence Learning for Degraded UAV--Satellite Geo-Localization </h1>
<h5 align="center"><em>
    <a href="https://github.com/JHC626" target="_blank">Haochen Jiang</a>, 
    Tianzhu Liu, 
    and Yanfeng Gu
</em></h5>
<h5 align="center"><em>
    Harbin Institute of Technology
</em></h5>



## Abstract
Unmanned aerial vehicle (UAV) -satellite cross-view geo-localization matches UAV images against satellite imagery and has achieved impressive accuracy on clean (non-degraded) image benchmarks. In real-world flights, however, UAV observations are frequently affected by adverse weather, illumination changes, platform motion, sensor noise, and compression, while the robustness of existing methods under such degradations remains largely unexamined. In this paper, we present UAVSat-Deg, a large-scale robustness benchmark for degraded UAV-satellite geo-localization, comprising University-1652-Deg and SUES-200-Deg. UAVSat-Deg covers 27 corruption types, including 19 core and 8 compound corruptions, at three severity levels, supports bidirectional drone-to-satellite and satellite-to-drone retrieval as well as multi-height UAV acquisition, and contains more than 11.7 million pre-generated corrupted test images. Benchmarking representative methods under this protocol reveals substantial robustness gaps, particularly under severe and compound corruptions. To address this problem, we propose ReLATE, a Reliable Evidence Learning framework with Adaptive Token Evidence Regulation. ReLATE estimates a structure-smoothed reliability field over visual tokens to identify trustworthy spatial evidence and adaptively regulates its contribution to the cross-view descriptor, without relying on corrupted-image training, corruption labels, severity information, or prompts. Across both benchmarks and retrieval directions, ReLATE achieves the best average corrupted-test performance among the compared methods while maintaining competitive accuracy on clean images. The code and dataset
	will be available at https://github.com/JHC626/RELATE.

---
