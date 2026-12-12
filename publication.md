---
layout: page
title: 
subtitle: Publications
full-width: true
---

<style>
  /* Custom style for highlighted font (for your name) */
  .yutongasauthor {
    color: #9E7BB5; 
    font-weight: bold; 
  }
  /* Custom styles for publications */
  .publication {
    display: flex;
    align-items: center;
    margin-bottom: 15px;
    padding: 20px;
    border-bottom: 1px solid #ddd;
    width: 80%;
    margin: 0 auto;
  }

  .publication .left-column {
    width: 30%;
    margin-right: 5px;
  }

  .publication .right-column {
    width: 70%;
  }

  .publication img {
    max-width: 90%;
    border-radius: 10px;
  }

  /* Custom font size and style for h2 */
  .publication h2 {
    font-size: 18px;
/*     font-family: 'Arial', sans-serif; */
    font-weight: bold;
    color: #333;
  }

  /* Custom font size and style for p */
  .publication p {
    font-size: 16px;
/*     font-family: 'Georgia', serif; */
    line-height: 1.6;
    color: #666;
  }

  /* Optional: You can add specific styles for links */
  .publication a {
    text-decoration: none;
    color: #e1b05d;
  }

  .publication a:hover {
    text-decoration: underline;
  }

  @media (max-width: 768px) {
  .publication {
    flex-direction: column;
    width: 100%;
    padding: 10px;
  }

  .publication .left-column,
  .publication .right-column {
    width: 100%;
    margin: 0;
    text-align: center;
  }

  .publication img {
    max-width: 100%;
    height: auto;
  }

  .publication h2,
  .publication p {
    text-align: left;
    padding: 0 10px;
  }
}

</style>


<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/multicut-objmap-v3.gif" alt="Multicut 3D object mapping" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>Learning Affinities, Optimizing Identities: Minimum Cost Multicut for 3D Object Mapping</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span>, Shaoxuan Yuan, Nikolai Kalischek, Sergey Prokudin, and Siyu Tang.</p>
    <p>Preprint 2026.</p>
    <p>
      <a href="https://multicut-3dobjmap.github.io/" target="_blank">Project page</a> | 
      <a href="https://drive.google.com/file/d/1BZS4Chbnw43_mZ1ZTMsbEWVOaBxq3drE/view?usp=sharing" target="_blank">Paper</a> | 
      <a href="https://github.com/ChenYutongTHU/3D-Object-Mapping-via-Minimum-Cost-Multicut" target="_blank">Code</a>
    </p>
  </div>
</div>



<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/ggpt.gif" alt="GGPT" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>GGPT: Geometry-Grounded Point Transformer</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span>, Yiming Wang, Xucong Zhang, Sergey Prokudin, and Siyu Tang.</p>
    <p>CVPR 2026.</p>
    <p>
      <a href="https://chenyutongthu.github.io/research/ggpt/" target="_blank">Project page</a> | 
      <a href="https://arxiv.org/abs/2603.11174" target="_blank">arXiv</a> | 
      <a href="https://github.com/ChenYutongTHU/GGPT" target="_blank">Code</a>
    </p>
  </div>
</div>



<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/scaffold3d.gif" alt="scaffold3d" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-view 3D Reconstruction</strong></h2>
    <p>Frano Rajic, <span class="yutongasauthor">Yutong Chen</span>, Haofei Xu, Zador Pataki, Marc Pollefeys, and Siyu Tang.</p>
    <p>NeurIPS 2026.</p>
    <p>
      <a href="https://ethz-vlg.github.io/scaffold3d/" target="_blank">Project page</a> | 
      <a href="https://arxiv.org/abs/2611.41905" target="_blank">arXiv</a> | 
      <a href="https://github.com/ethz-vlg/scaffold3d" target="_blank">Code</a>
    </p>
  </div>
</div>


<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/mvdvrk.png" alt="mvdvrk" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>MV-dVRK: A Multi-Viewpoint Benchmark for Spatial Surgical Perception</strong></h2>
    <p>Guido Caccianiga, Sergey Prokudin, <span class="yutongasauthor">Yutong Chen</span>, Bernard Javot, Rachael L'Orsa, Omer Burak Aladag, Yarden Sharon, Jens Rolinger, Ivan Capobianco, Anton Deguet, Siyu Tang, and Katherine J. Kuchenbecker.</p>
    <p>WACV 2026.</p>
    <p>
      <a href="https://arxiv.org/abs/2609.02717" target="_blank">arXiv</a> 
    </p>
  </div>
</div>

<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/splatformer2.gif" alt="splatformer" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>SplatFormer: Point Transformer for Robust 3D Gaussian Splatting</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span>, Yiming Wang, Xucong Zhang, Sergey Prokudin, and Siyu Tang.</p>
    <p>ICLR 2025 Spotlight.</p>
    <p>
      <a href="https://sergeyprokudin.github.io/splatformer/" target="_blank">Project page</a> | 
      <a href="https://arxiv.org/abs/2411.06390" target="_blank">arXiv</a> | 
      <a href="https://github.com/ChenYutongTHU/SplatFormer" target="_blank">Code</a>
    </p>
  </div>
</div>


<div class="publication">
  <div class="left-column">
    <img src="https://egom2p.github.io/images/teaser.png" alt="egom2p" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>EgoM2P: Egocentric Multimodal Multitask Pretraining</strong></h2>
    <p>Gen Li, <span class="yutongasauthor">Yutong Chen</span>, Yiqian Wu, Kaifeng Zhao, Marc Pollefeys, and Siyu Tang.</p>
    <p>ICCV 2025.</p>
    <p>
      <a href="https://egom2p.github.io/" target="_blank">Project page</a> | 
      <a href="https://www.arxiv.org/abs/2506.07886" target="_blank">arXiv</a> | 
      <a href="https://github.com/ligengen/EgoM2P" target="_blank">Code</a>
    </p>
  </div>
</div>

<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/dyco.gif" alt="Dyco" class="publication-image" style="margin-right: 20px; margin-left: 20px; width: 80%; height: auto;" >
  </div>
  <div class="right-column">
    <h2><strong>Within the Dynamic Context: Inertia-aware 3D Human Modeling with Pose Sequence</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span><sup>*</sup>, Yifan Zhan<sup>*</sup>, Zhihang Zhong, Wei Wang, Xiao Sun, Yu Qiao,
Yinqiang Zheng (<sup>*</sup> indicates equal contribution)</p> 
    <p>ECCV 2024.</p>
    <p>
      <a href="https://ai4sports.opengvlab.com/Dyco/" target="_blank">Project page</a> | 
      <a href="https://arxiv.org/pdf/2403.19160" target="_blank">arXiv</a> | 
      <a href="https://github.com/Yifever20002/Dyco" target="_blank">Code</a>
    </p>
  </div>
</div>

<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/Xsign.jpg" alt="XCross" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>Improving continuous sign language recognition with cross-lingual signs</strong></h2>
    <p>Fangyun Wei, <span class="yutongasauthor">Yutong Chen</span></p>
    <p>ICCV 2023.</p>
    <p>
      <a href="https://arxiv.org/abs/2308.10809" target="_blank">arXiv</a>
    </p>
  </div>
</div>


<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/TwoStream.png" alt="TwoStream" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>Two-stream network for sign language recognition and translation</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span><sup>*</sup>, Ronglai Zuo<sup>*</sup>, Fangyun Wei<sup>*</sup>, Yu Wu, Shujie Liu, Brian Mak</p>
    <p>NeurIPS 2022 Spotlight.</p>
    <p>
      <a href="https://arxiv.org/abs/2211.01367" target="_blank">arXiv</a> | 
      <a href="https://github.com/FangyunWei/SLRT" target="_blank">code</a> 
    </p>
  </div>
</div>


<div class="publication">
  <div class="left-column">
    <img src="https://raw.githubusercontent.com/ChenYutongTHU/ChenYutongTHU.github.io/master/assets/img/simple.png" alt="SLT" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>A simple multi-modality transfer learning baseline for sign language translation</strong></h2>
    <p><span class="yutongasauthor">Yutong Chen</span>, Fangyun Wei, Xiao Sun, Zhirong Wu, Stephen Lin</p>
    <p>CVPR 2022.</p>
    <p>
      <a href="http://arxiv.org/abs/2203.04287" target="_blank">arXiv</a> | 
      <a href="https://github.com/FangyunWei/SLRT" target="_blank">code</a> 
    </p>
  </div>
</div>

<div class="publication">
  <div class="left-column">
    <img src="https://github.com/ChenYutongTHU/ChenYutongTHU.github.io/blob/master/assets/img/manipulate2.png" alt="ObjCen" class="publication-image">
  </div>
  <div class="right-column">
    <h2><strong>Learning to manipulate individual objects in an image</strong></h2>
    <p>Yanchao Yang<sup>*</sup>, <span class="yutongasauthor">Yutong Chen</span><sup>*</sup>, Stefano Soatto</p>
    <p>CVPR 2020.</p>
    <p>
      <a href="https://arxiv.org/pdf/2004.05495" target="_blank">arXiv</a> | 
      <a href="https://github.com/ChenYutongTHU/Learning-to-manipulate-individual-objects-in-an-image-Implementation" target="_blank">code</a> 
    </p>
  </div>
</div>

