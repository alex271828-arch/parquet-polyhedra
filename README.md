# Parquet Atlas

[Explore the classification](https://alex271828-arch.github.io/parquet-polyhedra/classification.html) · [Open the 3D viewer](https://alex271828-arch.github.io/parquet-polyhedra/)

The Atlas groups convex parquet polyhedra into four infinite families and thirteen finite construction families. The finite catalogue contains 53,319,718 types, counting mirror images together.

Start with the classification table to compare families and filter by face type. Choose a family to explore its constructions and inspect individual models.

## Run locally

Serve this directory over HTTP so the viewer can load its data files and filter indexes.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open [the classification table](http://127.0.0.1:8000/classification.html).

The bundled DM Sans typeface is distributed under the [SIL Open Font License](DM-Sans-LICENSE.txt).
