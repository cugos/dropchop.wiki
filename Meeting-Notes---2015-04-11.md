## General Design Goals

**Data first GIS rather than Operation first GIS**: The data should dictate which operations are available, rather than selecting data within an operation contextual window. 


## Milestone:

Create milestone: _(0.1 or 1.0?)_

- Support all currently advertised features (those listed in dropdown)
- Create tests
- Download data


## Leaflet.js

What do you get when you extend from a Leaflet Class? Check out the [source](https://github.com/Leaflet/Leaflet/blob/master/src/core/Class.js).

Best in class plugins: 
  - [Leaflet Draw](https://github.com/Leaflet/Leaflet.draw)
  - [Leaflet Panel Layers](https://github.com/stefanocudini/leaflet-panel-layers)


## Geoprocessing Component

What makes up a geoprocessing component:

- Types Supported (Points, Polygons, FeatureCollection, etc)
- Number of args of supported
- Menu Settings
  - Which menu it belongs in (_can we support submenus?_)
  - How it looks in menu (HTML)
- Dialog Settings
  - Form components
  - Reorder Layers


## Glossary

Terms to be familiar with:

- UI Components
  - **Dropzone**: Where to drop files to upload
  - **Layerlist**: Display of layers
  - **Menu**: Topbar with dropdowns
  - **Mapview** Where the map is

## Future Features

A dump of possible features for the project:

- Layerlist
  - View metadata of layers via right-click
    - Source Attribution
      - Filename of uploaded file (if uploaded)
      - Layer name of source layers (if derived from other layers)
  - Toggle layer visibility
- Menu
  - Only show supported operations based on selection
- Mapview
  - Dialog support - Some way to allow input into geoprocessing operations
- Selection
  - Support selection via clicking on polygon
  - Support selection via boundingbox
  - Support selection via attribute
