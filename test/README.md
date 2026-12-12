# Bus features test

`test` directory contains files for testing a rework of bus features to develop a coherent rendering of bus guideway, busways and service roads dedicated to buses. The directory is for development only and should be removed in the final PR.

**Bus_features_test.osm** Test sheet which can be edited e.g. in JOSM

This needs to be renumbered before it can be loaded by `osm2pgsql`:

```osmium renumber --overwrite -o Bus_features_test_renumbered.osm Bus_features_test.osm```

(`sudo apt-get install osmium-tool` to install `osmium`)

The test area can then be loaded alongside any existing test area, e.g. a Geofabrik extract, by adding to the `osm2pgsql` import:
`TEST_REGION-latest.osm.pbf Bus_features_test.osm```

It is easiest then to generate a rendering of this area using [`nik4`](https://github.com/Zverik/Nik4) (requires Mapnik Python bindings to be installed) or [`nik5`](https://codeberg.org/Geofabrik/Nik5), e.g.

```nik4.py --zoom 17 --bbox 0.03 53.656 0.035 53.659 openstreetmap-carto/project.xml Bus_features_test_Z17.png```

The output file can be in any format supported by `mapnik`, but it is recommended to output a standard resolution bitmap.
 
This PR updates functions and the line-widths table, so these need to be reloaded the first time:
```sh
psql -d gis -f functions.sql
psql -d gis -f line-widths.sql
```
(assuming that `gis` is the PostgresSQL renderer user)
