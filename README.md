# GeoTIFF Viewer

View large drone orthomosaics and other GeoTIFF maps in an ordinary web browser. Count features, draw, measure and export results, with no GIS software, installation or high-end computer needed.

![GeoTIFF Viewer](docs/cover.png)

## Why

Drone surveys produce very detailed maps, but an orthomosaic is usually a GeoTIFF of several gigabytes. Opening one needs GIS software, a capable computer and someone trained to use both. In practice this means the people who make decisions rarely explore the maps themselves. They rely on reports, screenshots and PDF extracts instead.

GeoTIFF Viewer removes that barrier. Double-click the app, choose a `.tif` file, and the map opens in the browser on top of a street map.

## Download

**[Download the latest version for Windows](https://github.com/kohilan0007/geotiff-viewer/releases/latest)**

1. Download `GeoTIFF_Viewer_v1.2.zip` from the release page. You do not need the "Source code" links.
2. Right-click the zip and choose **Extract All**.
3. Open the extracted folder and double-click **GeoTIFF Viewer.exe**.

The download includes a short illustrated guide (`How to Use.pdf`), which is also available [here](docs/User-Guide.pdf).

Requirements: Windows 10 or 11 (64-bit) and about 1.7 GB of free space. An internet connection is only needed for the background street map. Your GeoTIFF never leaves your computer.

## Features

- **Any file size.** Map tiles are generated on the fly from the original GeoTIFF, with no conversion or uploading. Tested on orthomosaics of up to 279,451 x 221,753 pixels (22 GB). Very large maps without built-in preview levels get a one-time preparation step with a progress bar.
- **Incomplete files are detected.** If a download or export was cut off, the viewer says so, and repairs the file when only empty edge tiles are missing.
- **Smooth zoom** from a full scheme overview down to the full detail of the file (up to zoom 25 for sub-centimetre imagery), plus two extra levels of magnification for precise counting.
- **Automatic coordinate system detection.** Reads the CRS stored in the file. If none is stored, it checks whether the data is geographic, then tries Sri Lankan systems (UTM 43N to 45N and the SLD99 and Kandawala national grids).
- **Counting.** Pick a type (Coconut Palm, Mango, Jackfruit, Banana, Teak, Rubber or your own) and click on the map. Points can have notes and a live summary is shown.
- **Measurement** of distances (m, km) and areas (m², ha).
- **Drawing** of polygons, lines, rectangles, circles and markers, with area and length shown for each shape.
- **Layer control** for the drone map, street map and boundary, with an opacity slider.
- **Export** to CSV, GeoJSON and Shapefile (WGS 84). Drawings are exported as separate polygon, line and point Shapefiles, with area, perimeter and length attributes.
- **Save and load projects** so counts and drawings can be picked up later.

![Screenshot](docs/screenshot.png)

## How it works

The app reads the GeoTIFF with Rasterio, GDAL and PROJ, and runs a small tile server on your own computer. Only the part of the image you are looking at is read from disk, so very large files open straight away and memory use stays low. The map interface is built with Leaflet.js and opens in your usual web browser.

## Source code and licence

The source code is not public. Copyright © 2026 Kohilan. All rights reserved.

You are free to download and use the app. Please do not redistribute, modify or reverse-engineer it without permission. For questions, collaboration or access to the source code, get in touch via [kolan.pro](https://kolan.pro).
