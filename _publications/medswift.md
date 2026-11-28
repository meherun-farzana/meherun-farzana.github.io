---
layout: publication
title: "MedSWIFT: Resolving Region, Scale, and Extent for Training-Free Text-Prompted Medical Image Segmentation"
status: preprint
description: >
  <ul>
    <li>Introduced a training-free framework for text-prompted medical image segmentation using frozen DINOv3 and MedSigLIP representations, resolving region identity, spatial granularity, and mask extent through counterfactual region ranking, adaptive granularity selection, and bidirectional propagation.</li>
    <li>Achieved the highest average mDice of 77.7% among compared text-prompted methods across 13 datasets and six imaging modalities, outperforming the strongest training-free baseline by 6.6 percentage points while using 16× fewer parameters.</li>
  </ul>
image: /assets/img/publications/medswift_archi.png
venue: <strong>2026</strong> <i>(Under Review)</i>
authors: Md. Mahmudul Hasan*, <strong>Meherun Farzana*</strong>, Xingjian Li, Mehrajul Abadin Miraj, Tianyang Wang, Md Mahmudur Rahman, Md Mosaddek Khan, Min Xu
collaboration: University of Dhaka, Carnegie Mellon University, and University of Alabama at Birmingham.
# paper_link: /assets/papers/medswift.pdf
# website_link: https://medswift-project.github.io/
date: 2026-11-17
---
Text prompts offer a reusable interface for automatic medical image segmentation without per-image manual intervention. Large-scale supervised approaches require extensive expert-annotated data and costly training, while lighter adaptations can struggle with out-of-domain generalization. Training-free alternatives avoid both task specific training costs and coupling the model to the training distribution, yet often rely on mask-supervised models and computationally demanding multi-stage pipelines. We therefore introduce <strong>MedSWIFT</strong>, a simple, training-free framework for text-prompted medical image segmentation that constructs masks from frozen dense self-supervised visual and medical vision-language features without a segmentation decoder. MedSWIFT comprises three components: counterfactual region ranking identifies the target region by assessing the specificity of its semantic evidence; adaptive granularity selection chooses a scale for clustering visual features into candidate regions to limit target fragmentation and its merging with surrounding areas; and bidirectional propagation refines mask extent by recovering missing target areas and removing incorrectly included non-target areas. Across 13 datasets spanning six modalities, MedSWIFT achieves the highest average mDice (77.7%) among compared text-prompted methods, surpassing the strongest training-free baseline by 6.6% points with 16× fewer parameters.