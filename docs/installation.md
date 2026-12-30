# Installation and runtime prerequisites

## Recommended isolated Python installation

The historical fleet observation is rio-cogeo 7.0.4. The upstream 7.0.4 release requires Python 3.11+ and declares Rasterio >=1.3.3, Morecantile >=5.0,<8.0, Pydantic 2.x, and Click. For the current Rasterio 1.5+ line, use Python 3.12+ and GDAL 3.8+; Rasterio's binary wheels are the easiest local installation route, but they do not guarantee every optional GDAL driver available in a QGIS/Conda/system build.

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "rio-cogeo==7.0.4"
rio cogeo --version
python -c "import rasterio; print('Rasterio', rasterio.__version__, 'GDAL', rasterio.__gdal_version__)"
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "rio-cogeo==7.0.4"
rio cogeo --version
python -c "import rasterio; print('Rasterio', rasterio.__version__, 'GDAL', rasterio.__gdal_version__)"
```

The rio-cogeo package installs its declared Python dependencies, including Rasterio, Morecantile, Pydantic, and Click. Do not separately `pip install gdal` into this environment. If your workflow requires a specific native GDAL driver or must share libraries with QGIS/PDAL, prefer one coherent Conda-forge or vendor-managed environment rather than mixing binary distributions.

To capture the exact resolved environment for later review:

```bash
python -m pip freeze > requirements-resolved.txt
```

Review and commit a lock/constraints file only after confirming the resolved versions on the supported OS/architecture. The cookbook does not currently publish a tested lockfile.

## Verify the CLI

```bash
rio cogeo --version
rio cogeo validate --help
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__)"
```

A working CLI does not prove that every input format or GDAL driver is available. Record the Rasterio and GDAL versions and verify the required driver before processing.

## Inputs and optional TiTiler

A GeoTIFF input is required for live conversion. Use a synthetic or explicitly authorized source and keep outputs in a disposable directory. TiTiler is a separate optional service for pattern 04; installing rio-cogeo does not install or configure TiTiler.

## Validation status

The cookbook patterns are design-only and have not been runtime-validated on the fleet. Run the offline fixture/tests first, then validate COG creation and strict validation against a synthetic raster before claiming runtime success.

**Status: copyable Python installation for rio-cogeo 7.0.4 and dependency/ABI checks documented; no package installation or pattern execution performed.**
