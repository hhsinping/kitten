# KITTEN Benchmark
KITTEN: A Knowledge-Integrated Evaluation of Image Generation on Visual Entities (TMLR 2026) <br />
> KITTEN evaluates the ability of text-to-image models to generate real-world entities grounded in knowledge sources.

Contact: Hsin-Ping Huang (hhuang79@ucmerced.edu) <br />
[[Paper]](https://openreview.net/pdf?id=wejaKS9Ps0) 
[[Project Page]](https://kitten-project.github.io)
[[Prior Work: OVEN]](https://open-vision-language.github.io/oven/) <br />

<div style="text-align:center;">
  <div style="width:80%; margin:auto;">
    <img src="teaser.png" style="width:100%;"><br>
  </div>
</div>

KITTEN benchmark is constructed from real-world entities across eight domains.
For each selected entity, we define five evaluation tasks of image-generation 
prompts incorporating the entity. KITTEN includes a support set of entity images 
from the knowledge source for evaluating retrieval-augmented models, and an 
evaluation set for assessing the fidelity of the generated entities.

## Introduction

Recent advances in text-to-image generation have improved the quality of synthesized images, but evaluations mainly focus on aesthetics or alignment with text prompts. Thus, it remains unclear whether these models can accurately represent a wide variety of realistic visual entities. To bridge this gap, we propose Kitten, a benchmark for Knowledge-InTegrated image generaTion on real-world ENtities. Using Kitten, we conduct a systematic study of recent text-to-image models, retrieval-augmented models, and unified understanding and generation models, focusing on their ability to generate real-world visual entities such as landmarks and animals. Analyses using carefully designed human evaluations, automatic metrics, and MLLMs as judges show that even advanced text-to-image and unified models fail to generate accurate visual details of entities. While retrieval-augmented models improve entity fidelity by incorporating reference images, they tend to over-rely on them and struggle to create novel configurations of the entities in creative text prompts.





## Dataset Documentation
- KITTEN focuses on evaluating faithfulness to knowledge-grounded concepts. To ensure diversity, we select entities from specialized domains and construct multiple prompts per domain for evaluation.

- Our domains are sampled from OVEN-Wiki, a dataset constructed from entities in 14 existing image recognition and visual question answering datasets, with all entity labels grounded in Wikipedia. From the image recognition portion of OVEN-Wiki, we select eight representative domains: iNaturalist2017, Cars196, Food101, Sports100, Aircraft, Oxford Flowers, and Google Landmarks v2. These correspond to the plant, insect, vehicle, cuisine, sport, aircraft, flower, and landmark domains in KITTEN. Human identities are intentionally excluded due to ethical and privacy considerations.

- For each domain, we select up to 50 entities. If a domain contains more than 50 entities, we first exclude entities with high Wikipedia page-click counts, then randomly sample 50 from the remaining set. This results in 322 entities across eight domains. For each entity, we randomly sample up to 10 images as the support set and up to 5 images as the evaluation set.

- We apply a general safety filter to remove non-imageable classes, classes containing undesired social bias, and non-entity classes. The KITTEN dataset will be released under the Apache-2.0 license, consistent with OVEN-Wiki.

## Dataset Download

- Please follow the instructions from [OVEN-eval](https://github.com/edchengg/oven_eval/tree/main/image_downloads) to download the datasets used in this project.
- The required datasets for each domain are listed below:

| Domain     | Dataset      | Download Link |
|------------|-------------|---------------|
| Aircraft   | Aircraft    | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_aircraft.sh) |
| Vehicle    | Cars196     | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_car196.sh) |
| Flower     | Oxford Flowers | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_oxfordflower.sh) |
| Insect     | iNaturalist2017 | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_inat.sh) |
| Plant      | iNaturalist2017 | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_inat.sh) |
| Landmark   | GLDv2       | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_gldv2.sh) |
| Cuisine    | Food101    | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_food101.sh) |
| Sport      | Sports100  | [Download](https://github.com/edchengg/oven_eval/blob/main/image_downloads/download_sports100.sh) |


## Dataset Structure

For each domain in our dataset, we provide two main components: a **prompt list** and an **entity list**. Each entity has a set of associated **support images** and **evaluation images**, which are used for model training and evaluation, respectively.

- **Support images:** For each entity, we provide up to 10 images as reference inputs to assess retrieval-augmented models. These images capture different appearances of the entity under various conditions.  
- **Evaluation images:** For each entity, we provide up to 5 images for evaluation. These images are separate from the support set and are used to assess the model’s ability to generalize.  
- **Evaluation prompts:** Each (prompt, entity) pair is used to construct a corresponding evaluation prompt, ensuring coverage across diverse scenarios.

The following table summarizes the dataset statistics across different domains:

| Domain    | Prompts | Entities | Support Images | Eval Images | #(Prompt, Entity) |
|-----------|---------|---------|----------------|-------------|------------------|
| Aircraft  | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/aircraft/prompt.txt)) | 48 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/aircraft/entity.txt)) | 480 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/aircraft/support.txt)) | 240 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/aircraft/evaluation.txt)) | 960 |
| Vehicle   | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/vehicle/prompt.txt)) | 50 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/vehicle/entity.txt)) | 500 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/vehicle/support.txt)) | 250 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/vehicle/evaluation.txt)) | 1000 |
| Flower    | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/flower/prompt.txt)) | 18 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/flower/entity.txt)) | 180 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/flower/support.txt)) | 90 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/flower/evaluation.txt)) | 360 |
| Insect    | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/insect/prompt.txt)) | 50 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/insect/entity.txt)) | 500 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/insect/support.txt)) | 250 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/insect/evaluation.txt)) | 1000 |
| Plant     | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/plant/prompt.txt)) | 48 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/plant/entity.txt)) | 480 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/plant/support.txt)) | 240 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/plant/evaluation.txt)) | 960 |
| Landmark  | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/landmark/prompt.txt)) | 50 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/landmark/entity.txt)) | 500 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/landmark/support.txt)) | 250 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/landmark/evaluation.txt)) | 1000 |
| Cuisine   | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/cuisine/prompt.txt)) | 31 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/cuisine/entity.txt)) | 310 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/cuisine/support.txt)) | 155 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/cuisine/evaluation.txt)) | 620 |
| Sport     | 20 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/sport/prompt.txt)) | 27 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/sport/entity.txt)) | 270 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/sport/support.txt)) | 135 ([link](https://github.com/hhsinping/kitten/blob/main/kitten/sport/evaluation.txt)) | 540 |

> **Note:** Each entity has up to 10 support images and up to 5 evaluation images. The `#(Prompt, Entity)` column represents the total number of evaluation prompts generated from all prompt-entity combinations.

We categorize evaluation tasks into five types: 1) generating the knowledge entity, 2) generating the knowledge entity in context, 3) composition of entities, 4) creation in different styles, and 5) creation in different materials. The distribution is summarized below:

| Evaluation Task | # Prompts | Percentage (%) |
|-----------------|-----------|----------------|
| Basic           | 295       | 4.58           |
| Location        | 1969      | 30.57          |
| Composition     | 1467      | 22.78          |
| Style           | 1365      | 21.20          |
| Material        | 1344      | 20.87          |


## Notebooks

- [eval_kitten.ipynb](https://github.com/hhsinping/kitten/blob/main/eval_kitten.ipynb) evaluates generated images along two dimensions using GPT-based MLLMs via the OpenAI API: **entity alignment**, which measures how faithfully a generated image represents a reference (support) entity, and **prompt alignment**, which assesses how well the image captures the details described in the textual prompt. The notebook loads and encodes images, sends them to the OpenAI API, and returns numeric scores (1–5) with explanations.
- [load_kitten.ipynb](https://github.com/hhsinping/kitten/blob/main/load_kitten.ipynb) prepares the KITTEN dataset for evaluation by organizing entities, prompts, and associated images. For each entity, it provides a support set of reference images, and an evaluation set to assess generation fidelity. The loader generates all prompt-entity combinations by filling template prompts with each entity name, and links each combination to the corresponding support and evaluation images.




## Citation

[KITTEN: A Knowledge-Integrated Evaluation of Image Generation on Visual Entities](https://openreview.net/pdf?id=wejaKS9Ps0) <br />
[Hsin-Ping Huang](https://hhsinping.github.io/)<sup>1,2</sup>&ensp;
[Xinyi Wang](https://cindyxinyiwang.github.io)<sup>1</sup>&ensp;
[Yonatan Bitton](https://yonatanbitton.github.io)<sup>1</sup>&ensp;
[Hagai Taitelbaum](https://scholar.google.com/citations?user=OLCuVVoAAAAJ&hl=en)<sup>1</sup>&ensp;
[Gaurav Singh Tomar](https://scholar.google.com/citations?user=p1SDN0oAAAAJ&hl=en)<sup>1</sup>&ensp; <br />
[Ming-Wei Chang](https://mingweichang.org)<sup>1</sup>&ensp;
[Xuhui Jia](https://scholar.google.com/citations?user=my-RGdcAAAAJ&hl=en)<sup>1</sup>&ensp;
[Kelvin C.K. Chan](https://ckkelvinchan.github.io)<sup>1</sup>&ensp;
[Hexiang Hu](http://www.hexianghu.com)<sup>1</sup>&ensp;
[Yu-Chuan Su](https://sammy-su.github.io)<sup>1</sup>&ensp;
[Ming-Hsuan Yang](http://faculty.ucmerced.edu/mhyang/index.html)<sup>1,2</sup>&ensp;

<sup>1</sup>Google DeepMind&ensp;
<sup>2</sup>University of California, Merced

Transactions on Machine Learning Research (TMLR), 2026 <br />

Please cite our paper if you find it useful for your research.

```
@article{huang_2026_kitten,
   title = {{KITTEN}: A Knowledge-Integrated Evaluation of Image Generation on Visual Entities},
   author={Huang, Hsin-Ping and Wang, Xinyi and Bitton, Yonatan and Taitelbaum, Hagai and Tomar, Gaurav Singh and Chang, Ming-Wei and Jia, Xuhui and Chan, Kelvin C.K. and Hu, Hexiang and Su, Yu-Chuan and Yang, Ming-Hsuan},
   journal={Transactions on Machine Learning Research},
   year={2026}
}
```



