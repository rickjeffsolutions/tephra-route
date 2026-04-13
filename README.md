# TephraRoute
> Volcanic ash dispersion intelligence for crop insurance adjusters and regional airspace planners — finally.

TephraRoute ingests real-time satellite aerosol data and wind model feeds to map volcanic ash plume trajectories at the county level. Insurance adjusters use it to pre-stage field teams before ash fall hits crops, and regional flight planners get automated SIGMET correlation that the big guys charge $40k/year for. I built this after watching an adjuster in Oregon pull up a five-day-old USGS PDF and call it "current data" — never again.

## Features
- Real-time plume trajectory mapping updated on sub-hourly satellite passes
- County-level ash deposition forecasts across a 312-variable atmospheric model
- Automated SIGMET correlation and airspace impact scoring via NOAA feed integration
- Pre-staged field team routing with drive-time optimization baked in. No add-ons.
- Insurance policy exposure aggregation by ash intensity band

## Supported Integrations
NOAA HYSPLIT, NASA FIRMS, Salesforce Financial Services Cloud, ArcGIS Online, FlightAware AeroAPI, SkyVector, CropGuard Pro, PolygonLayer, VaultBase, NeuroSync Weather, ESRI Velocity, PrecisionAg Connect

## Architecture

TephraRoute runs as a set of decoupled microservices — ingestion, modeling, routing, and delivery — each independently deployable behind an internal gRPC mesh. Plume trajectory state is persisted in MongoDB for fast geospatial querying, and all session and threshold alert data lives in Redis for long-term retention across adjuster workflows. The wind model pipeline pulls from three concurrent NOAA ensemble feeds and resolves conflicts via a weighted consensus layer I wrote from scratch. It is not simple, and it was not supposed to be.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.