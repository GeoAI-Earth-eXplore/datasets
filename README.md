# Datasets

A curated collection of datasets for GeoAI, Earth observation, remote sensing, GIS, and environmental applications.

The goal of this repository is to make useful geospatial datasets easier to discover and compare across different research and application areas.

## Categories

- [Satellite Missions and Sensors](#satellite-missions-and-sensors)
- [Satellite and Aerial Imagery](#satellite-and-aerial-imagery)
- [Data Platforms and Catalogs](#data-platforms-and-catalogs)
- [LiDAR and 3D Geospatial Data](#lidar-and-3d-geospatial-data)
- [Climate and Meteorological Data](#climate-and-meteorological-data)
- [Water Quality and Inland Waters](#water-quality-and-inland-waters)
- [Elevation and Terrain](#elevation-and-terrain)
- [Soil Data](#soil-data)
- [Land Cover and Land Use](#land-cover-and-land-use)
- [Agriculture](#agriculture)
- [Forests and Vegetation](#forests-and-vegetation)
- [Biodiversity and Ecology](#biodiversity-and-ecology)
- [Biomass and Carbon](#biomass-and-carbon)
- [Protected Lands and Parks](#protected-lands-and-parks)
- [Socioeconomic and Demographic Data](#socioeconomic-and-demographic-data)
- [Benchmarks](#benchmarks)

---

## Satellite Missions and Sensors

Major Earth observation satellite missions and sensors relevant to GeoAI, remote sensing, and environmental applications.

| Mission / Sensor | Provider | Data Type | Key Products / Measurements | Spatial Resolution | Revisit / Cadence | Coverage | Access |
|---|---|---|---|---|---|---|---|
| [Landsat 8](https://www.usgs.gov/landsat-missions/landsat-8) | USGS / NASA | Multispectral / thermal | Long-term Earth observation for land cover, vegetation, agriculture, water, and surface temperature using OLI and TIRS. | 15 m panchromatic; 30 m multispectral; 100 m thermal | 16 days | Global | Open |
| [Landsat 9](https://www.usgs.gov/landsat-missions/landsat-9) | USGS / NASA | Multispectral / thermal | Continuation of the Landsat record using improved OLI-2 and TIRS-2 sensors for land surface, vegetation, water, and thermal monitoring. | 15 m panchromatic; 30 m multispectral; 100 m thermal | 16 days | Global | Open |
| [Landsat 10](https://www.usgs.gov/landsat-missions/landsat-10) | USGS / NASA | Superspectral / thermal | Next-generation land imaging with expanded spectral coverage for vegetation, water quality, agriculture, snow/ice, and surface monitoring | 10–20 m VSWIR; 60 m thermal / atmospheric bands | 18 days | Global | Future mission; expected 2031 |
| [Sentinel-1](https://sentiwiki.copernicus.eu/web/sentinel-1) | ESA / Copernicus | C-band SAR | Radar backscatter, surface change, flooding, agriculture, deformation | Product-dependent; commonly around 10 m | Orbit and product dependent | Global | Open |
| [Sentinel-2](https://sentiwiki.copernicus.eu/web/sentinel-2) | ESA / Copernicus | Multispectral optical | Surface reflectance, vegetation, agriculture, water, land cover | 10 m / 20 m / 60 m | Approximately 5 days | Global land | Open |
| [Sentinel-3](https://sentiwiki.copernicus.eu/web/sentinel-3) | ESA / Copernicus | Ocean and land monitoring / multispectral | Ocean color, land surface temperature, vegetation, water quality, altimetry | Sensor-dependent; approximately 300 m–1 km for major imaging products | Near-daily to multi-day depending on sensor/product | Global | Open |
| [MODIS — Terra / Aqua](https://modis.gsfc.nasa.gov/) | NASA | Multispectral | Vegetation indices, land surface temperature, LAI, albedo, land cover, fire | 250 m / 500 m / 1 km | Daily to multi-day products | Global | Open |
| [GEDI](https://www.earthdata.nasa.gov/data/instruments/gedi-lidar) | NASA | Spaceborne waveform LiDAR | Forest structure, canopy height, surface elevation, biomass-related measurements | Approximately 25 m footprints | Orbital sampling | Near-global land within ISS orbital range | Open |
| [WorldView-3](https://earth.esa.int/eogateway/missions/worldview-3) | Maxar | Very-high-resolution multispectral | Panchromatic, multispectral, SWIR imagery | Approximately 0.31 m pan; 1.24 m multispectral; 3.7 m SWIR | Tasking / acquisition dependent | Global | Commercial / limited research access |

---

## Satellite and Aerial Imagery

Satellite, aerial, multispectral, and other remotely sensed imagery resources.

| Resource | Description | Coverage | Resolution | Access |
|---|---|---|---|---|
| [NAIP Imagery](https://nrcs.app.box.com/v/naip/folder/17936490251) | USDA National Agriculture Imagery Program (NAIP) aerial imagery for the United States. | United States | Varies by year and location; commonly sub-meter to 1 m | Open |
| [WorldView-3](https://earth.esa.int/eogateway/missions/worldview-3#data-section) | Very-high-resolution commercial satellite imagery with panchromatic and multispectral capabilities. | Global | Up to approximately 0.31 m panchromatic | Commercial / limited research access |
| [NASA Earthdata Search – WorldView-3](https://search.earthdata.nasa.gov/search?as%5Bplatforms%5D%5B0%5D=Space-based%20Platforms%3AEarth%20Observation%20Satellites%3AWorldview%3AWORLDVIEW-3&fpb0=Space-based%20Platforms&fpc0=Earth%20Observation%20Satellites&fpsc0=Worldview&fps0=WORLDVIEW-3) | NASA Earthdata interface for discovering available WorldView-3-related datasets and collections. | Global | Varies by product | Depends on dataset |
| [Google Satellite Embedding](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) | Annual geospatial embedding dataset derived from Earth observation imagery for downstream mapping and analysis tasks. | Global | Varies by product | Available through Google Earth Engine |

### Satellite Data Products

| Product | Source Mission / Sensor | Variables / Data | Resolution | Temporal Availability | Coverage | Access |
|---|---|---|---|---|---|---|
| [NASA HLS L30](https://developers.google.com/earth-engine/datasets/catalog/NASA_HLS_HLSL30_v002) | Landsat 8 / 9 | Harmonized surface reflectance and derived spectral indices | 30 m | 2013–ongoing | Global land | Open |
| [NASA HLS S30](https://developers.google.com/earth-engine/datasets/catalog/NASA_HLS_HLSS30_v002) | Sentinel-2 | Harmonized surface reflectance and derived spectral indices | 30 m | 2015–ongoing | Global land | Open |
| [MODIS MCD43A3](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MCD43A3) | Terra / Aqua MODIS | Surface albedo | 500 m | 2000–ongoing | Global land | Open |
| [MODIS MOD11A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD11A1) | Terra MODIS | Land surface temperature | 1 km | 2000–ongoing | Global land | Open |
| [MODIS MOD15A2H](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD15A2H) | Terra MODIS | Leaf area index / FPAR | 500 m | 2000–ongoing | Global land | Open |
| [NAIP ArcGIS REST Services](https://imagery.geoplatform.gov/iipp/rest/services/NAIP) | ArcGIS REST service directory providing access to National Agriculture Imagery Program imagery services for programmatic GIS and web-mapping workflows. | United States | NAIP aerial imagery services | Open service |

---

## Data Platforms and Catalogs

Platforms and catalogs for discovering, accessing, exploring, and programmatically retrieving Earth observation and environmental datasets.

| Resource | Description | Coverage | Focus | Access |
|---|---|---|---|---|
| [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/) | Cloud-based platform providing access to large Earth observation and environmental datasets through STAC and related APIs. | Global | Earth observation / cloud data access | Open |
| [Microsoft Planetary Computer STAC API](https://planetarycomputer.microsoft.com/api/stac/v1) | Programmatic STAC interface for discovering and accessing datasets hosted by Microsoft Planetary Computer. | Global | STAC / programmatic data access | Open |
| [Microsoft Planetary Computer Data Catalog](https://planetarycomputer.microsoft.com/catalog) | Catalog interface for browsing Earth observation and environmental datasets available through Microsoft Planetary Computer. | Global | Dataset discovery | Open |
| [Microsoft Planetary Computer Explorer](https://planetarycomputer.microsoft.com/explore) | Interactive interface for exploring spatial datasets available through Microsoft Planetary Computer. | Global | Interactive data exploration | Open |

---

## LiDAR and 3D Geospatial Data

Airborne LiDAR, spaceborne LiDAR, point clouds, elevation, canopy structure, and other 3D geospatial datasets.

| Resource | Description | Coverage | Data Type | Access |
|---|---|---|---|---|
| [USGS 3DEP LiDAR](https://data.usgs.gov/datacatalog/data/USGS:b7e353d2-325f-4fc6-8d95-01254705638a) | Airborne LiDAR point-cloud collection supporting high-resolution elevation, terrain, surface structure, canopy height, and 3D analysis. | United States | LiDAR point clouds / elevation | Open |
| [USGS 3DEP LiDAR Basic Example](https://usgs-lidar.gishub.org/) | Interactive example and workflow for accessing and working with USGS 3DEP LiDAR data. | United States | LiDAR / elevation | Open |
| [OpenTopography](https://opentopography.org/) | Platform providing access to high-resolution topography, LiDAR, and related geospatial datasets. | Global | LiDAR / DEM / point clouds | Open / varies by dataset |
| [NOAA Miami-Dade 2021 LiDAR](https://portal.opentopography.org/noaaDataset?noaaID=10338) | NOAA LiDAR dataset covering Miami-Dade County, Florida. | Miami-Dade County, Florida | Airborne LiDAR | Open |
| [Florida LiDAR Resources](https://www.floridagio.gov/pages/lidar-resources) | Florida Geographic Information Office resources for locating LiDAR and elevation datasets. | Florida, United States | LiDAR / elevation | Open |
| [GEDI](https://www.earthdata.nasa.gov/data/instruments/gedi-lidar) | NASA Global Ecosystem Dynamics Investigation spaceborne LiDAR measurements of forest structure and surface elevation. | Near-global land coverage within GEDI orbital range | Spaceborne waveform LiDAR | Open |
| [NASA GEDI Sensor Information](https://www.earthdata.nasa.gov/sensors/gedi) | NASA Earthdata information and access resources for GEDI observations. | Near-global land coverage within GEDI orbital range | Spaceborne LiDAR | Open |
| [NEON LiDAR](https://www.neonscience.org/data-collection/lidar) | Airborne LiDAR collected by the National Ecological Observatory Network. | United States NEON sites | Airborne LiDAR | Open |
| [NEON Data Portal](https://www.neonscience.org/data) | NEON ecological and remote sensing datasets, including airborne observations. | United States NEON sites | Multiple | Open |
| [NEON Canopy Height Model](https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_CHM_001) | NEON canopy height model collection available through Google Earth Engine. | United States NEON sites | Canopy height model | Open |
| [Meta–WRI Global Tree Canopy Height](https://datasets.wri.org/datasets/meta-tree-canopy-height) | High-resolution canopy height products available through the Google Earth Engine Community Catalog. | Global | Canopy height | Open |
| [Global Canopy Height](https://langnico.github.io/globalcanopyheight/) | High-resolution global canopy height model derived from remote sensing observations. | Global | Canopy height | Open |

---

## Climate and Meteorological Data

Datasets for temperature, precipitation, radiation, wind, atmospheric pressure, and related environmental variables.

| Resource | Description | Coverage | Resolution / Cadence | Availability | Access |
|---|---|---|---|---|---|
| [NASA Daymet v4](https://developers.google.com/earth-engine/datasets/catalog/NASA_ORNL_DAYMET_V4) | Gridded daily meteorological dataset including temperature, precipitation, vapor pressure, and shortwave radiation. | North America, Hawaii, Puerto Rico | 1 km; daily | 1980–2025 | Open |
| [ECMWF ERA5](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_HOURLY) | Global atmospheric reanalysis providing longwave radiation and many additional climate variables. | Global | Approximately 31 km; hourly | 1940–near present | Open |
| [ECMWF ERA5-Land](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_HOURLY) | Land-focused reanalysis including wind components, surface pressure, temperature, and other land-surface variables. | Global land | Approximately 9 km; hourly | 1950–near present | Open |

---

## Water Quality and Inland Waters

Datasets and resources for lakes, inland waters, cyanobacteria, water quality, and aquatic environmental monitoring.

| Resource | Description | Coverage | Data Type / Resolution | Access |
|---|---|---|---|---|
| [Sentinel-3 OLCI Cyanobacteria Index](https://doi.org/10.5067/MERGED-S3/OLCI/L3M/CYAN/CI/6.0) | Merged Sentinel-3A and Sentinel-3B OLCI product for monitoring cyanobacteria conditions in inland and coastal waters. | United States / product coverage | Satellite-derived cyanobacteria index | Open |
| [Florida Lakes](https://geodata.dep.state.fl.us/datasets/97b765ff2b70400d8bcab23fbe2a5e88_0/about) | Geospatial dataset representing lakes and inland water bodies across Florida. | Florida, United States | Vector water-body boundaries | Open |
| [Florida LAKEWATCH](https://lakewatch.ifas.ufl.edu/) | UF/IFAS citizen-science and lake-monitoring program providing water-quality observations and information for lakes and other aquatic systems across Florida. | Florida, United States | Lake monitoring / water-quality data | Open |
| [Urban Land Use and Water Quality](https://www.usgs.gov/mission-areas/water-resources/science/urban-land-use-and-water-quality) | USGS resource supporting analysis of relationships between urban development, land use, and water-quality conditions. | United States | Water-quality / environmental data | Open |
| [CHNEP Water Atlas – Lake Okeechobee](https://chnep.wateratlas.usf.edu/waterbodies/lakes/1002667/) | Environmental and water-quality information for Lake Okeechobee provided through the Water Atlas system. | Lake Okeechobee, Florida | Water-quality / lake monitoring data | Open |
| [CalSim 3](https://data.ca.gov/@california-department-of-water-resources/calsim-3) | California water-resources planning and operations modeling data supporting analysis of reservoir, river, water-supply, and system-management scenarios. | California, United States | Water-resource modeling / planning data | Open |

---

## Elevation and Terrain

Datasets for elevation, slope, aspect, terrain analysis, and related topographic variables.

| Resource | Description | Coverage | Resolution | Access |
|---|---|---|---|---|
| [USGS 3DEP 1 m](https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_1m) | High-resolution bare-earth digital elevation models derived from USGS 3DEP LiDAR for detailed terrain and topographic analysis. | United States | 1 m | Open |
| [USGS 3DEP 10 m](https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m_collection) | Digital elevation data from the U.S. Geological Survey 3D Elevation Program that can support derivation of slope, aspect, and terrain variables. | United States | Approximately 10 m | Open |
| [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) | Global digital elevation model derived from radar satellite observations for terrain, elevation, slope, and topographic analysis. | Global | 30 m / 90 m products | Open |

---

## Soil Data

Datasets for soil properties, soil mapping, and related environmental modeling.

| Resource | Description | Coverage | Resolution / Data Type | Access |
|---|---|---|---|---|
| [gNATSGO](https://www.nrcs.usda.gov/resources/data-and-reports/gridded-national-soil-survey-geographic-database-gnatsgo) | Gridded national soil survey database derived from NRCS soil survey information. | CONUS | Gridded soil properties | Open |
| [SOLUS100](https://www.nrcs.usda.gov/resources/data-and-reports/soil-landscapes-of-the-united-states-solus) | Soil Landscapes of the United States product providing nationally consistent gridded soil information. | CONUS | Gridded soil properties | Open |
| [Florida Grazing Lands Soil Organic Carbon](https://zenodo.org/records/22000721) | Baseline soil organic carbon stock predictions for Florida grazing lands derived for the contemporary 2022–2024 sampling period. | Florida grazing lands | 30 m grid; 0–20 cm soil depth | Open / research |

---

## Land Cover and Land Use

National and global land-cover, land-use, surface characterization, and land-change datasets.

| Resource | Description | Coverage | Resolution | Access |
|---|---|---|---|---|
| [Dynamic World](https://dynamicworld.app/) | Near-real-time global land-cover dataset derived from Sentinel-2 imagery using machine learning. | Global | 10 m | Open |
| [National Land Cover Database](https://www.usgs.gov/centers/eros/science/national-land-cover-database) | U.S. land-cover and land-cover change products maintained by USGS. | United States | Typically 30 m | Open |
| [MRLC Annual NLCD Data](https://www.mrlc.gov/data?f%5B0%5D=category%3ALand%20Cover&f%5B1%5D=project_tax_term_term_parents_tax_term_name%3AAnnual%20NLCD) | Download portal for Annual NLCD land-cover products. | United States | Varies by product | Open |
| [Annual NLCD](https://www.usgs.gov/centers/eros/science/annual-national-land-cover-database) | Annual U.S. land-cover product supporting land-cover and land-change analysis. | CONUS | 30 m | Open |
| [NLCD Class Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description) | Official land-cover class definitions and descriptions for NLCD. | United States | Not applicable | Open |
| [NLCD ScienceBase Collection](https://www.sciencebase.gov/catalog/item/6345b637d34e342aee0863aa) | USGS ScienceBase record providing access to NLCD-related products. | United States | Varies by product | Open |
| [Florida Statewide Land Use and Land Cover](https://geodata.dep.state.fl.us/datasets/FDEP::statewide-land-use-land-cover/about) | Florida Department of Environmental Protection statewide land-use and land-cover dataset. | Florida, United States | Varies | Open |
| [Land-Use Harmonization](https://luh.umd.edu/data.shtml) | Global historical and future land-use datasets used in Earth system and climate modeling. | Global | Varies by product | Open |
| [FGDL Map Viewer](https://fgdl.org/fgdlmap/) | Florida Geographic Data Library map viewer providing access to numerous statewide geospatial layers. | Florida, United States | Varies | Open |
| [GEE Community Catalog – Data Themes](https://gee-community-catalog.org/projects/) | Community-maintained catalog of geospatial datasets available through or compatible with Google Earth Engine. | Global | Varies | Open |
| [Fractional Impervious Surface](https://www.mrlc.gov/data/type/fractional-impervious-surface) | MRLC/NLCD product estimating the percentage of each pixel covered by impervious surfaces such as roads, buildings, and other developed surfaces. | United States | 30 m | Open |
| [ESA WorldCover](https://esa-worldcover.org/) | Global land-cover product derived from Sentinel-1 and Sentinel-2 observations for land-cover and habitat characterization. | Global | 10 m | Open |
| [Esri 10m Annual Land Cover](https://livingatlas.arcgis.com/landcover/) | Global annual land-cover maps derived from Earth observation imagery with nine major land-cover classes. | Global | 10 m | Open / platform access |
| [Impact Observatory IO Monitor](https://www.impactobservatory.com/) | AI-powered land-cover monitoring products providing global 10 m mapping and on-demand higher-resolution land-cover products. | Global / on demand | 10 m / 3 m product-dependent | Commercial / product dependent |
| [Copernicus Global Dynamic Land Cover](https://land.copernicus.eu/en/products/global-dynamic-land-cover) | Global land-cover and vegetation-fraction products supporting environmental monitoring and land-surface analysis. | Global | Product-dependent; 10 m / 100 m products | Open |
| [GLC_FCS30D](https://doi.org/10.5194/essd-16-1353-2024) | Global fine-classification land-cover dynamic product derived from Landsat time series for long-term land-cover and change analysis. | Global | 30 m | Open |
| [NOAA Digital Coast High-Resolution Land Cover](https://coast.noaa.gov/digitalcoast/data/) | High-resolution coastal and regional land-cover products including tree canopy, impervious surfaces, and detailed land-cover classes. | Selected United States regions | Product-dependent; including approximately 1 m products | Open |

---

## Agriculture

Datasets related to crops, agricultural land, field boundaries, farmland, crop monitoring, and agricultural remote sensing.

| Resource | Description | Coverage | Resolution | Access |
|---|---|---|---|---|
| [USDA NASS Cropland Data Layer](https://developers.google.com/earth-engine/datasets/catalog/USDA_NASS_CDL) | Annual crop-specific land-cover dataset produced by USDA National Agricultural Statistics Service. | United States | Varies by year; commonly 30 m | Open |
| [AgriBound](https://montimaj.github.io/agribound/) | Agricultural field-boundary resource for remote sensing and GeoAI applications. | Varies by dataset | Field boundaries | Open / research |
| [Florida Statewide Land Use and Land Cover](https://geodata.dep.state.fl.us/datasets/FDEP::statewide-land-use-land-cover/about) | Statewide land-use dataset containing agricultural and related land-use classes. | Florida, United States | Varies | Open |
| [USDA NAIP Imagery](https://nrcs.app.box.com/v/naip/folder/17936490251) | High-resolution aerial imagery widely used for crop, field, farm, and agricultural mapping. | United States | Sub-meter to 1 m depending on year and location | Open |
| [USDA NASS Cropland Data Layer Releases](https://www.nass.usda.gov/Research_and_Science/Cropland/Release/) | Official USDA NASS download page for national Cropland Data Layer releases, cultivated layers, crop-frequency layers, and related products. | United States | 10 m and 30 m depending on year/product | Open |
| [ESA WorldCereal](https://esa-worldcereal.org/en/products/global-maps) | Global agricultural land products mapping temporary crops, crop types, and irrigation using Earth observation data. | Global | 10 m | Open |

---

## Forests and Vegetation

Datasets related to tree crowns, canopy structure, forest cover, vegetation, and tree species.

| Resource | Description | Coverage | Data Type / Resolution | Access |
|---|---|---|---|---|
| [3D Trees](https://3dtrees.earth/) | High-resolution tree and forest structure resource supporting tree-scale Earth observation research. | Varies | Tree / canopy structure | Open / research |
| [DeadTrees.Earth](https://deadtrees.earth/) | Geospatial resource focused on tree mortality and dead-tree mapping. | Varies | Tree-level / remote sensing | Open / research |
| [SelvaBox](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1c3e0cb1dd13ab2497a8ebd5129ad166-Abstract-Conference.html) | High-resolution dataset for tropical tree crown detection. | Tropical regions represented in dataset | High-resolution imagery / tree crowns | Research |
| [TreeSatAI Benchmark Archive](https://essd.copernicus.org/articles/15/681/2023/) | Multi-sensor, multi-label benchmark dataset for tree species classification using remote sensing. | Europe / study regions represented in dataset | Multi-sensor | Open / research |
| [StreetTree](https://arxiv.org/abs/2602.19123) | Large-scale global benchmark for fine-grained tree species classification. | Global | Street-level / tree species imagery | Research |
| [NEON Canopy Height Model](https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_CHM_001) | Canopy height models derived from NEON airborne LiDAR. | United States NEON sites | Canopy height | Open |
| [High Resolution 1 m Global Canopy Height Maps](https://gee-community-catalog.org/projects/meta_trees/) | High-resolution canopy height products for tree and vegetation analysis. | Global | Approximately 1 m | Open |
| [Global Canopy Height](https://langnico.github.io/globalcanopyheight/) | Global high-resolution canopy height dataset. | Global | High resolution | Open |
| [CanopyRS Available Datasets](https://hugobaudchon.github.io/CanopyRS/user-guide/data/#available-datasets) | Preprocessed tree and canopy datasets for model training and benchmarking, including SelvaBox, SelvaMask, Detectree2, NeonTreeEvaluation, OAM-TCD, BCI50ha, and QuebecTrees. | Multiple regions | Tree crowns / canopy / remote sensing | Open / research |
| [USDA Forest Service Tree Canopy Cover](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/) | USDA Forest Service tree canopy cover raster products for forest and vegetation analysis. | United States | Tree canopy cover raster | Open |
| [Urban Tree Canopy Data – Los Angeles](https://zenodo.org/records/17459767) | Urban tree canopy dataset containing manually delineated canopy polygons, NAIP imagery, spatial sampling data, and prepared deep-learning datasets for tree canopy mapping. | Boyle Heights and City Terrace, Los Angeles, California | NAIP imagery / canopy polygons / deep-learning data | Open / research |
| [Global Forest Watch Data](https://data.globalforestwatch.org/) | Global forest-monitoring datasets covering tree cover, forest extent, tree-cover loss and gain, and related forest-change indicators. | Global | Product-dependent | Open |

---

## Biodiversity and Ecology

Datasets for biodiversity, species richness, ecological communities, and temporal changes in biological diversity.

| Resource | Description | Coverage | Data Type / Resolution | Access |
|---|---|---|---|---|
| [BioTIME](https://biotime.st-andrews.ac.uk/download.php) | Global database of biodiversity time series containing ecological community observations through time. | Global | Species abundance / occurrence time series | Open / research |
| [eBird Status and Trends – Abundance Maps](https://science.ebird.org/en/status-and-trends/abundance-maps) | Species abundance maps and spatiotemporal estimates derived from eBird observations for studying bird distributions, seasonal patterns, and ecological change. | Large-scale / species-dependent | Bird abundance / distribution maps | Open / research |
| [USGS GAP Terrestrial Vertebrate Species Richness Maps](https://www.sciencebase.gov/catalog/item/5bef2935e4b045bfcadf732c) | Species-richness maps for terrestrial vertebrates, including mammals, birds, reptiles, and amphibians. | Conterminous United States | 30 m raster species-richness products | Open |
| [Temp_Biodiv_Change](https://github.com/irudik/Temp_Biodiv_Change) | Research data and code resources related to temporal biodiversity change and environmental analysis. | Study dependent | Biodiversity / environmental data | Open / research |

---

## Biomass and Carbon

Datasets related to aboveground biomass, forest carbon, vegetation carbon, and ecosystem carbon estimation.

| Resource | Description | Coverage | Data Type | Access |
|---|---|---|---|---|
| [FIA BIGMAP Tree Species Aboveground Biomass Layers](https://data.fs.usda.gov/geodata/rastergateway/bigmap/index.php) | USDA Forest Service raster products estimating tree-species-level aboveground biomass. | United States | Raster biomass layers | Open |
| [CTrees Aboveground Biomass Data](https://ctrees.org/news/2026-aboveground-biomass-data-release) | Aboveground biomass data products developed for forest carbon and ecosystem monitoring. | Large-area / global products | Aboveground biomass | Check dataset terms |
| [BioMassters](https://nascetti-a.github.io/BioMasster/) | Benchmark dataset for forest biomass estimation using multimodal satellite time series. | Study regions represented in dataset | Sentinel-1 / Sentinel-2 time series and biomass | Open / research |
| [Planet Forest Carbon](https://www.planet.com/products/forest-carbon/) | Forest carbon products derived from satellite and other Earth observation data. | Global / product-dependent | Forest carbon / biomass | Commercial |
| [GEDI](https://www.earthdata.nasa.gov/data/instruments/gedi-lidar) | Spaceborne LiDAR observations widely used for forest structure and biomass estimation. | Near-global land coverage within GEDI orbital range | LiDAR-derived structure and biomass products | Open |
| [FIA BIGMAP](https://data.fs.usda.gov/geodata/rastergateway/bigmap/index.php) | Forest Service spatial modeling products connecting Forest Inventory and Analysis observations with remote sensing. | United States | Raster | Open |

---

## Protected Lands and Parks

Datasets related to protected areas, national parks, state parks, conservation lands, recreation, and visitation.

| Resource | Description | Coverage | Data Type | Access |
|---|---|---|---|---|
| [PAD-US](https://www.usgs.gov/programs/gap-analysis-project/science/pad-us-data-download) | Protected Areas Database of the United States containing public lands and conservation areas. | United States | Vector boundaries / attributes | Open |
| [World Database on Protected Areas (WDPA)](https://www.protectedplanet.net/en/thematic-areas/wdpa) | Global database of protected areas and conservation designations used for biodiversity, conservation, and ecosystem-service analysis. | Global | Protected-area polygons / points | Open / terms apply |
| [National Park Service Visitor Use Statistics](https://irma.nps.gov/Stats/) | Official visitation statistics for units of the U.S. National Park System. | United States | Tabular visitation data | Open |
| [ParkServe Data](https://www.tpl.org/park-data-downloads) | Park and park-access datasets from Trust for Public Land. | United States | Parks / accessibility / urban park data | Open / terms vary |
| [Florida State Parks Boundaries](https://hub.arcgis.com/datasets/bd190cf3d3934fbd9529dfe1c8c8772c_0/explore) | Geospatial boundaries for Florida State Parks. | Florida, United States | Vector boundaries | Open |
| [Florida Forever](https://www.fnai.org/conslands/florida-forever) | Conservation lands and acquisition information associated with Florida Forever. | Florida, United States | Conservation lands | Open |
| [Florida Wildlife Corridor Maps](https://floridawildlifecorridor.org/maps/) | Mapping resources for the Florida Wildlife Corridor and connected conservation lands. | Florida, United States | Maps / conservation areas | Open |
| [NPS Vector Boundaries](https://roblabs.com/nps-vector-boundaries/) | Vector boundary resources for National Park Service units. | United States | Vector boundaries | Open |
| [Florida State Park Attendance Report](https://www.floridastateparks.org/sites/default/files/media/file/AttendanceReport_AllData.pdf) | Historical attendance statistics for Florida State Parks. | Florida, United States | Visitation statistics | Open |
| [U.S. National Park Visit Data](https://www.responsible-datasets-in-context.com/posts/np-data/) | Curated historical U.S. National Park visitation dataset and contextual documentation. | United States | Visitation statistics | Open |
| [Florida's Outdoor Recreation Inventory](https://mapdirect-fdep.opendata.arcgis.com/datasets/floridas-outdoor-recreation-inventory/about) | Statewide inventory of outdoor recreation sites and facilities supporting recreation, accessibility, and cultural ecosystem-service analysis. | Florida, United States | Recreation sites / facilities | Open |
| [Wikiloc](https://www.wikiloc.com/) | Crowdsourced outdoor recreation platform containing geolocated hiking, cycling, running, and other recreational routes that can support recreation and cultural ecosystem-service research. | Global | User-contributed GPS tracks / recreation routes | Platform access / terms apply |
| [NOAA Recreational Fishing Data](https://www.fisheries.noaa.gov/topic/recreational-fishing-data) | NOAA fisheries data and survey resources describing recreational fishing activity, effort, catch, and participation for marine recreation and human-environment analysis. | United States / marine regions | Recreational fishing / survey data | Open |

---

## Socioeconomic and Demographic Data

Population, demographic, parcel, socioeconomic, and other human-environment geospatial datasets.

| Resource | Description | Coverage | Data Type | Access |
|---|---|---|---|---|
| [U.S. Census Urban Areas](https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2023&layergroup=Urban+Areas) | Census-defined Urban Area boundaries available as TIGER/Line shapefiles. | United States | Vector boundaries | Open |
| [Census Geographic Identifiers](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html) | Documentation for GEOIDs used to connect Census geographic units with demographic and socioeconomic data. | United States | Geographic identifiers | Open |
| [Florida Statewide Parcels](https://www.arcgis.com/home/item.html?id=efa909d6b1c841d298b0a649e7f71cf2) | Statewide parcel dataset for Florida. | Florida, United States | Parcel polygons / attributes | Check source terms |
| [National Park Service Visitor Use Statistics](https://irma.nps.gov/Stats/) | Visitor-use statistics that can support human-environment and recreation analyses. | United States | Tabular visitation data | Open |
| [Florida State Park Attendance Report](https://www.floridastateparks.org/sites/default/files/media/file/AttendanceReport_AllData.pdf) | Historical state park attendance information useful for recreation and ecosystem-service studies. | Florida, United States | Tabular visitation data | Open |
| [LandScan](https://landscan.ornl.gov/) | High-resolution global population distribution dataset providing modeled ambient population estimates for population-density and human-environment analysis. | Global | Gridded population | Research / access terms apply |
| [2020 Rural-Urban Commuting Area Codes](https://www.ers.usda.gov/data-products/rural-urban-commuting-area-codes) | Census-tract-based classification describing rural and urban areas using population density, urbanization, and commuting relationships. | United States | Census tracts / ZIP-code approximations | Open |
| [National Household Travel Survey](https://nhts.ornl.gov/) | National survey dataset describing household travel behavior, trip characteristics, transportation use, and mobility patterns. | United States | Survey / tabular data | Open |
| [Geofabrik OpenStreetMap – Florida](https://download.geofabrik.de/north-america/us/florida.html) | Downloadable OpenStreetMap extract for Florida containing roads, paths, buildings, land use, points of interest, and other mapped features. | Florida, United States | OpenStreetMap vector data | Open |
| [WorldPop](https://www.worldpop.org/) | Global gridded population datasets providing spatially detailed population estimates for demographic, accessibility, and human-environment analysis. | Global | Product-dependent; commonly approximately 100 m–1 km | Open |
| [YFCC100M Core Dataset](https://multimediacommons.wordpress.com/yfcc100m-core-dataset/) | Large-scale collection of Flickr images and videos with metadata, including geolocation information for subsets of the data, supporting human-activity, tourism, recreation, and cultural ecosystem-service research. | Global | Geotagged multimedia / social-media metadata | Research / dataset terms apply |

---

## Benchmarks

Benchmark datasets for GeoAI, remote sensing, object detection, semantic segmentation, classification, multimodal learning, and related tasks.

| Resource | Task | Data Type | Coverage / Domain | Access |
|---|---|---|---|---|
| [DOTA](https://captain-whu.github.io/DOTA/dataset.html) | Oriented object detection | High-resolution aerial imagery | Multiple geographic regions | Open / research |
| [iSAID](https://captain-whu.github.io/iSAID/) | Instance segmentation | High-resolution aerial imagery | Derived from DOTA imagery | Open / research |
| [GEO-Bench-2](https://github.com/The-AI-Alliance/GEO-Bench-2) | GeoAI foundation model benchmarking | Multiple Earth observation datasets | Multiple tasks and regions | Open |
| [TreeSatAI Benchmark Archive](https://essd.copernicus.org/articles/15/681/2023/) | Multi-label tree species classification | Multi-sensor remote sensing | Forest / vegetation | Open |
| [StreetTree](https://arxiv.org/abs/2602.19123) | Fine-grained tree species classification | Street-level imagery | Global | Research |
| [SelvaBox](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1c3e0cb1dd13ab2497a8ebd5129ad166-Abstract-Conference.html) | Tree crown detection | High-resolution imagery | Tropical forests | Research |
| [BioMassters](https://nascetti-a.github.io/BioMasster/) | Forest biomass estimation | Multimodal satellite time series | Forest ecosystems | Open / research |
| [NeonTreeEvaluation Benchmark](https://zenodo.org/records/5914554) | Benchmark dataset for evaluating individual tree detection methods using high-resolution remote sensing data. | Tree detection / crown delineation | NEON sites / forest environments | Open / research |
| [FarmSeg-VL](https://zenodo.org/records/15860191) | Farmland segmentation / vision-language benchmark with high-resolution remote-sensing imagery, segmentation masks, and detailed farmland text descriptions across multiple regions and seasons. | Image-text segmentation benchmark | Agricultural regions / remote sensing | Open / research |
