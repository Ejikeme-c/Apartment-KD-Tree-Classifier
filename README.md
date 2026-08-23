# Apartment KD-Tree Classifier

A Python implementation of a 3-dimensional KD-tree used to classify Toronto apartment
buildings as `PRIVATE`, `TCHC`, or `SOCIAL HOUSING` based on their city inspection risk
scores (cosmetic, moderate, and high risk assessments).

The tree is built from a training set of real apartment building evaluation records and
used to predict the ownership type of buildings in a held-out test set via
nearest-neighbour lookup.

## How it works

1. **Data model** (`abstractions.py`)
   - `Location` — a simple latitude/longitude pair.
   - `Apartment` — represents a single building: its owner/property type, year built,
     location, overall score, and a `(cosmetic, moderate, high)` risk score tuple.
   - `ApartmentReader` — reads a CSV file of building evaluations into a list of
     `Apartment` objects.

2. **KD-tree** (`kdtree.py`)
   - `_KDTNode` — a tree node holding one `Apartment`, a pivot value, and left/right
     children.
   - `KDTree` — builds a balanced 3-D KD-tree over the apartments' risk scores,
     splitting on cosmetic score at depth 0, moderate risk at depth 1, and high risk at
     depth 2 (mod 3), using the median value at each level.
   - Core operations:
     - `build_tree` — recursively partitions the data by median risk score.
     - `lookup` — checks whether an exact `(cosmetic, moderate, high)` point exists in
       the tree.
     - `get_closest_point` — finds the nearest apartment (by Euclidean distance in
       risk-score space) to a given `(cosmetic, moderate, high)` point.
     - `predict` — classifies a list of apartments by looking up the nearest neighbour
       in the tree and using its owner type as the prediction.
     - `calculate_year_average` — computes the average construction year of all
       buildings stored in the tree.
     - `display_tree` — pretty-prints the tree structure to the console.
   - `calculate_accuracy` — compares predicted vs. ground-truth owner labels and
     returns percent accuracy.

3. **Data** (`apartment-data/`)
   - `training-2026.csv` — training set used to build the KD-tree.
   - `testing-2026.csv` — held-out set used to evaluate prediction accuracy.
   - `tiny-2026.csv` — a small 6-row sample, useful for quick manual testing/debugging.

   Each row contains: `YEAR BUILT, PROPERTY TYPE, LATITUDE, LONGITUDE, COSMETIC, HIGH,
   MODERATE, OVERALL`.

4. **Pickled tree** (`kdtree.pkl`) — a pre-built `KDTree` instance used by the doctests
   in `kdtree.py`, so results can be verified without rebuilding the tree from scratch.

## Running

Build the tree from the training data, classify the test data, and print accuracy:

```bash
cd starter
python kdtree.py
```

This will:
- Load and display the pickled example tree (`kdtree.pkl`).
- Run all doctests in `kdtree.py` and `abstractions.py`.
- Build a new `KDTree` from `apartment-data/training-2026.csv`.
- Predict ownership types for `apartment-data/testing-2026.csv`.
- Print the resulting classification accuracy.

To run the doctests only:

```bash
python -m doctest abstractions.py -v
python -m doctest kdtree.py -v
```

## Requirements

- Python 3.10+ (uses `list[...]`/`tuple[...]` generics and `from __future__ import
  annotations`)
- No third-party dependencies — only the standard library (`csv`, `math`, `pickle`).

## Project structure

```
starter/
├── abstractions.py          # Location, Apartment, ApartmentReader
├── kdtree.py                # _KDTNode, KDTree, accuracy helpers, main script
├── kdtree.pkl                # pre-built tree used for doctests
└── apartment-data/
    ├── training-2026.csv
    ├── testing-2026.csv
    └── tiny-2026.csv
```

## Notes

- Accuracy is reported as a simple percentage of correct predictions, but as the
  original assignment prompts point out, raw accuracy may not be the best measure of
  quality for this classification task (e.g. class imbalance between `PRIVATE`,
  `TCHC`, and `SOCIAL HOUSING` buildings) — precision/recall or a confusion matrix per
  class may give a more informative picture.
