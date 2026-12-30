# Installation and runtime prerequisites

## Required software

- Python 3.11+.
- rio-cogeo CLI/package and its compatible Rasterio/GDAL runtime.
- A GeoTIFF input for live conversion; no external data is required for the offline fixture if used.
- TiTiler is a separate optional service for pattern 04 and is not a rio-cogeo dependency.

The README records rio-cogeo in a historical fleet environment but does not pin its version or provide a dependency lock. Create an isolated Python environment, then select an exact rio-cogeo release from the official [rio-cogeo documentation](https://cogeotiff.github.io/rio-cogeo/) and pin it together with its resolved Rasterio/GDAL-compatible dependencies before running any pattern.

Verify the installed CLI and its GDAL runtime:

```bash
rio cogeo --version
rio cogeo validate --help
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__)"
```

The four examples are design-only; this guide does not claim that conversion, profiles, validation, or TiTiler pairing have been executed. Use synthetic input, keep outputs disposable, and do not label a tiled GeoTIFF a conformant COG without running the relevant validator.

**Status: prerequisite/runtime relationship documented; exact package pins and all example execution remain unverified.**
