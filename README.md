# Oil Palm Mapping in Edo State, Nigeria with Satellite Embeddings and Similarity Search

Finding areas that look like known oil palm plantations, using Google's Satellite Embedding dataset in Earth Engine. No classifier is trained: a few reference points are enough to search the whole state.

## How it works

Each 10 m pixel in the dataset is described by a 64-value vector that summarises a year of surface conditions, drawn from several sources including optical and radar imagery. Pixels with similar land cover tend to have similar vectors.

1. Sample the 2024 embeddings at oil palm reference points.
2. Compute the cosine similarity between each reference and every pixel in Edo State. The vectors have unit length, so this is their dot product.
3. Average the similarity across all references.
4. Keep pixels with a mean similarity of **0.9 or higher**.
5. Remove patches smaller than 10 connected pixels (0.1 ha).
6. Convert the remaining patches to polygons.

## Results

### 1. Reference points

![Oil palm reference points](figures/reference_points.png)

Five points (blue) placed inside an oil palm plantation.

### 2. Cosine similarity

![Cosine similarity map](figures/cosine_similarity.png)

Lighter colours are more similar to the reference points.

### 3. Detected oil palm

![Detected oil palm](figures/detected_oil_palm.png)

Most detections are in the south-western part of the state.

## Limitations

- **Missed oil palm:** some actual plantations were not detected. Young palms, smallholder plots and mixed farms may look different from the references.
- **False detections:** some areas that are not oil palm were classified as oil palm, possibly other tree cover with a similar signature.
- **Few references:** all points shown come from one plantation, so they do not capture the variety of oil palm across the state.
- **Fixed threshold:** 0.9 was chosen manually. A lower value would find more palm but also add more false detections.
- **No accuracy assessment:** the map has not been validated against independent ground data, so it should not be used to report oil palm area.

## Possible improvements

- Add reference points from different locations, ages and farm sizes.
- Collect labelled oil palm and non-oil palm points and train a classifier on the embeddings.
- Compare several thresholds and report precision and recall.

## How to run

You need a Google Earth Engine account and a project with Earth Engine enabled.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Satellite_Embeddings_and_Similarity_Search.ipynb
```

Before running:

- Replace `your-gee-project-id` with your own project ID.
- The study area and reference points are Earth Engine assets under `users/adewaleolayemi004/`. Use your own assets if you don't have access to them.
- To create the polygon asset, uncomment the export cell, run it and wait for the task to finish before running the final map.

## Data attribution

The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind. It is licensed under CC BY 4.0. See the [dataset page](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL).

## Author

**Adewale Olayemi**, Geospatial Data Scientist ([@adewale004](https://github.com/adewale004))
