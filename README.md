# MIMS: Medical Image Mining System

A content-based medical image retrieval (CBIR) system. Given a query image such as an X-ray, CT or MRI scan, MIMS returns the most similar images from a database. It extracts **SURF** features from every image, indexes them with a **KD-tree**, and uses a **K-Nearest-Neighbour (KNN)** classifier to find and rank matches.

The system was prototyped in **MATLAB** and described in the paper *"Medical Image Mining System: MIMS"* (WCI '15, Kochi, India, August 2015; DOI: [10.1145/2791405.2791516](http://dx.doi.org/10.1145/2791405.2791516)) by Neethu Joseph C and Aswathy Wilson, Jyothi Engineering College, Thrissur, Kerala.

## Why this project

Text-based image search depends on manual annotation, which is slow for large collections, tied to one language, and subjective. Medical images make this worse: they are mostly grayscale, so colour-based descriptors help little, and small details can matter clinically (for example, signs of a tumour). Content-based retrieval avoids annotation by comparing the images themselves. Existing systems such as IRMA concentrate on specific modalities (radiographs), so MIMS aims at a simple method that works across modalities.

## How it works

```
Query image ─► SURF feature extraction ─► KD-tree search / KNN ─► Match counting ─► Ranked similar images
                                               ▲
Image database ─► SURF features ─► KD-tree index
```

1. **Feature extraction (SURF).** Speeded-Up Robust Features are extracted from the query image and from every database image. SURF finds interest points with a Fast-Hessian detector (determinant of the Hessian plus non-maximum suppression) and describes each one with Haar wavelet responses over a 4x4 grid of sub-regions. It is robust to scale, rotation and illumination changes and is quick to compute.
2. **Indexing (KD-tree).** The feature vectors of the database images are organised in a KD-tree. This reduces the number of comparisons needed without affecting the validity of the results, which matters for databases with thousands of images.
3. **Classification (KNN).** Matched feature points are assigned to their nearest neighbours. The number of classes equals the number of images in the database.
4. **Similarity checking.** A histogram count gives the number of matching points per database image. The images with the most matching points are returned first.

## Data

- Thousands of medical images covering several modalities, mainly X-ray and CT.
- Main source: SUN Medicals and Research Center, Thrissur. Hundreds more images were collected from the web.
- Images are grouped by modality, and the test set is kept independent of the training set to avoid overfitting.
- The hospital images are private, so they are not part of this repository.

## Results

Four test cases were used: X-ray only, CT only, MRI only, and a mix of all modalities.

| Test case | Precision | Recall | F-measure |
|---|---|---|---|
| 1 (X-ray) | 0.77 | 0.87 | 0.81 |
| 2 (CT) | 0.88 | 0.80 | 0.83 |
| 3 (MRI) | 0.66 | 0.66 | 0.66 |
| 4 (mixed) | 0.77 | 0.70 | 0.73 |

**Mean average precision: 0.77.** The paper reports that similar images are retrieved in seconds.

### Comparison with IRMA

Four images were run through the public IRMA demo and through MIMS (precision):

| Query image ID | IRMA | MIMS |
|---|---|---|
| 1899 | 0.50 | 0.55 |
| 1919 | 0.65 | 0.44 |
| 5924 | 0.41 | 0.55 |
| 190808 | 0.83 | 0.88 |
| **Mean** | **0.59** | **0.61** |

### Limitations

- The evaluation is small: four test cases, and only four images in the IRMA comparison. MIMS scores higher on three of the four images and the mean difference is 0.02, so this shows the approach is competitive, not that it is better.
- IRMA's full dataset was not available, so the comparison covers only images that could be run through its public demo.
- MRI performance (0.66) is clearly lower than X-ray and CT.
- Part of the data is private hospital imagery, so the results cannot be reproduced exactly from this repository.

## Repository structure

Adapt this to match your files:

```
.
├── README.md
├── src/          # MATLAB code: SURF extraction, KD-tree indexing, KNN search, interface
├── data/         # image database (not included, private)
├── results/      # screenshots of search results and performance graphs
└── paper/        # the MIMS paper (PDF)
```

## Requirements

- MATLAB, with the toolboxes that provide SURF detection/description and KD-tree/KNN search (typically the Computer Vision and Statistics and Machine Learning toolboxes)
- Your own set of medical images, grouped by modality

## How to use

The paper describes a user interface in which you upload a query image:

1. Put your images in the database folder, grouped by modality.
2. Build the SURF feature dataset and KD-tree index once.
3. Upload a query image through the interface and run the search.
4. The most similar images are shown, ordered by number of matching points.

## Future work

The paper points to these directions:

- Cover localised pathology, which existing systems (IRMA, FIRE) handle poorly
- Support disease prediction by comparing normal images with abnormal ones

Beyond the paper, a larger public benchmark would make the results reproducible and easier to compare.

## Citation

```
Neethu Joseph C and Aswathy Wilson. Medical Image Mining System: MIMS.
Proceedings of WCI '15, Kochi, India, August 10-13, 2015. ACM.
DOI: 10.1145/2791405.2791516
```

## License

Add a license of your choice here (for example MIT).
