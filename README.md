# Week 03: EDA and annotation quality

Project: Brain Tumor Detection, Classification and MRI Image Segmentation Using Hybrid Deep Learning

## What is in this folder

| Item | What it is |

| `brain_tumor_week03.ipynb` | Main notebook, already run, with every step explained |
| `outputs/` | All charts (PNG) and tables (CSV) made by the notebook |
| `outputs/manual_review_log.csv` | Observation and decision for each of the 112 flagged slices |
| `original_dataset/` | Put the 4 dataset ZIP files here before running |
| `requirements.txt` | Libraries used |

## Dataset

The dataset is about 880 MB, so it is not stored in this repository. GitHub does not accept files larger than 100 MB.

Download it from the official page: [Brain tumor dataset by Jun Cheng (figshare)](https://figshare.com/articles/dataset/brain_tumor_dataset/1512427)

You do not need the dataset to read the results. The notebook is saved with all its charts and tables.

## How to run

1. Download the dataset and copy these 4 files into `original_dataset/` (do not unzip them):
   - `brainTumorDataPublic_1-766.zip`
   - `brainTumorDataPublic_767-1532.zip`
   - `brainTumorDataPublic_1533-2298.zip`
   - `brainTumorDataPublic_2299-3064.zip`
2. Install the libraries (Python 3.12): `pip install -r requirements.txt`
3. Open the notebook and choose **Run All**. It takes a few minutes and needs about 1 GB of free space.

## Main results

- 3064 slices from 233 patients: glioma 1426, pituitary 930, meningioma 708.
- The median mask covers 1.84% (glioma), 1.52% (meningioma) and 0.67% (pituitary) of the image.
- No file has scanner information, so no scanner comparison was made up. Two brightness groups were found and reported instead.
- No empty masks. 112 slices were flagged and reviewed: 93 look fine and 19 need an expert check.
- No slice was removed.
