---
title: "Puerto Rico Historic Railway GIS"
description: "Downloadable geometry for historic Puerto Rico passenger carriers"
date: 2026-12-25
draft: false
---

In putting together the Digital Model Railway I've generally been able to rely on various resources (public railway shapefiles, OpenStreetMap and hobbyist websites) to assemble railway geometry. I have had to do blessedly little hand-tracing of lost railways.

This has not been the case for Puerto Rico.  Puerto Rico was once home to a nearly-circular network of narrow-gauge railways, including the 1948 passenger carriers: the American Railroad of Porto Rico and the Ponce & Guayama, as well as numerous sugar cane lines.  However, this network closed in 1957 as traffic moved to the highways, and subsequent suburban development and road construction have obliterated the network so thoroughly that databases like OpenStreetMap, which I have been able to use extensively in Cuba and Central America, are next to useless (OpenStreetMap logs many abandoned railways, but discourages tracing lines that have left no visible trace).  Hobbyist websites did not seem to have logged the area either.

What I do have, however, are USGS quads from [TopoView](https://ngmdb.usgs.gov/topoview/#lat=18.4663&lng=-66.1052&zoom=12.00), including a selection of 1:30,000 and 1:10,000 scale maps from the 1940s covering most of the island.  In the past I would have loaded these into Google Earth and traced them out by hand, a labour-intensive process to say the least.  But machines have gotten quite good at visual and cartographic material lately. Instead of hand tracing KMLs from the USGS maps, why not point a few agents at the problem and let the robots do the work? I've been impressed with the speed and completeness of the results, which can now be seen on the Digital Model Railway.

<figure>
  <img src="/images/puerto-rico-railway-traces.jpg" alt="Map of Puerto Rico showing the traced railway lines in colour, running along the north, west and south coasts and around the east end of the island." width="1346" height="542" />
  <ul class="legend">
    <li><span style="background:#8c75d8"></span>American Railroad Co. of Porto Rico</li>
    <li><span style="background:#0dce3d"></span>Asociacion Azucarera Cooperativa Lafayette</li>
    <li><span style="background:#7de335"></span>Eastern Sugar Associates</li>
    <li><span style="background:#e44414"></span>Fajardo Development Co</li>
    <li><span style="background:#bf35ce"></span>Ferrocarril de Pasto Viejo</li>
    <li><span style="background:#d86d9c"></span>Ferrocarriles del Este</li>
    <li><span style="background:#31d9c8"></span>Guanica Central</li>
    <li><span style="background:#eedc11"></span>Ponce and Guayama Railroad</li>
    <li><span style="background:#6f97cb"></span>Operator not identified (military and industrial spurs)</li>
  </ul>
  <figcaption>Basemap &copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>.</figcaption>
</figure>

The file is comprehensive for the passenger-serving American Railroad and Ponce & Guayama lines, with less thorough coverage of the Fajardo Development Co, Ferrocarril de Pasto Viejo, Ferrocarriles del Este, Guanica Central and several sugar lines.  I stopped after I had the lines I needed, but this can be a base for further work.  Since this data seems to be difficult to find otherwise, I have shared my traces below.

<p><a class="button" href="/downloads/puerto-rico-railways-1940s.geojson" download>Download the GeoJSON (158 KB)</a></p>
