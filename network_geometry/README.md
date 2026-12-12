# Network geometry

Real locations for the released network and its detectors, for all ten
corridors. Coordinates are WGS84 decimal degrees.

- `links.csv`: one row per link in `corridors/<corridor>/network/links.csv` of the
  release (1,583 links). It gives the link's end nodes and their coordinates,
  plus the released `length_km`, `lanes`, `free_speed_kmh` and `capacity_vph`.
- `nodes.csv`: every node those links use (2,031 nodes), with `lon` and `lat`.
- `detectors.csv`: the 1,965 real detector stations behind the release (993
  mainline, 537 on-ramp, 435 off-ramp), with `real_station_id`, `lat`, `lon`,
  absolute postmile, lanes and station name.
  - `link_id` is the released mainline link the detector sits on. For a ramp it
    is the nearest mainline link.
  - `release_id` is the ID used in the release. A ramp's `release_id` is that
    ramp itself. A mainline `release_id` is the one synthetic detector on that
    link, so several real stations on the same link share it.

Join to the release on `corridor_id` and `link_id`, or on `release_id`. Node
IDs are unique within a corridor, not across corridors.

## Sources

- Detector station IDs, locations, absolute postmiles, lanes and names come from
  the Caltrans Performance Measurement System (PeMS) station metadata: District 7
  (Los Angeles) as of 2023-12-22 and District 12 (Orange County) as of 2023-12-05.
- Link and node coordinates come from the OpenStreetMap freeway geometry
  (© OpenStreetMap contributors), converted to a GMNS network with osm2gmns.
  Each detector is assigned to its nearest link.
