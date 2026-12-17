---
author: Gabriel Roldan
date: 2026-12-16
layout: post
title: GeoServer 3.0.3 Release
categories:
- Announcements
tags:
- Release
release: release_302
version: 3.0.3
jira_version: 18142
--- 

GeoServer [3.0.3](/release/3.0.3/) release is now available
with downloads
([bin](https://sourceforge.net/projects/geoserver/files/GeoServer/3.0.3/geoserver-3.0.3-bin.zip/download),
[war](https://sourceforge.net/projects/geoserver/files/GeoServer/3.0.3/geoserver-3.0.3-war.zip/download),
[windows](https://sourceforge.net/projects/geoserver/files/GeoServer/3.0.3/GeoServer-3.0.3-winsetup.exe/download)), along with 
[docs](https://sourceforge.net/projects/geoserver/files/GeoServer/3.0.3/geoserver-3.0.3-htmldoc.zip/download) and
[extensions](https://sourceforge.net/projects/geoserver/files/GeoServer/3.0.3/extensions/).

This is a stable release of GeoServer recommended for production use.
GeoServer 3.0.3 includes the latest [GeoTools 35.3](https://github.com/geotools/geotools/releases/tag/35.3) and [GeoWebCache 2.0.3](https://github.com/GeoWebCache/geowebcache/releases/tag/2.0.3), along with [ImageN 0.9.4](https://github.com/eclipse-imagen/imagen/releases/tag/0.9.4).

Thanks to Gabriel Roldan (Camptocamp) and Jody Garnett (GeoCat) for making this release.

## GeoServer 3 Upgrade Reminder

This is a quiet release of GeoServer 3 focused just on bug fixes and improvements. With this in mind we would like to encourage everyone to upgrade to GeoServer 3.

We have received a wide range of positive feedback as organizations upgrade. For encouragement here is a [quote from the user forum](https://discourse.osgeo.org/t/geoserver-3-0-1-thanks/155483):

> I want to say thank you to all the geoserver/geotools people. We’ve done the upgrade to the 3.x series this month, and it was probably the most boring major upgrade I’ve done in a long time.

We have provided a longer support window for GeoServer 3.0.x and GeoServer 2.28.x to ease this transition. Please take advantage of this opportunity and upgrade, see the [GeoServer 3 upgrade notes](https://docs.geoserver.org/3.0.x/en/user/installation/upgrade3/) for details.

## OGC API Maps

The OGC API Maps community module continues to improve following its [alignment with OGC API - Maps 1.0.0]({% post_url 2026-10-19-geoserver-3-0-2-released %}) in the last release. This release applies the layer default time and elevation when no `datetime` is requested, as WMS does.

<a href="/img/posts/3.0.3/maps-landing-page.png" target="_blank" rel="noopener">
  <img src="/img/posts/3.0.3/maps-landing-page.png" alt="OGC API Maps landing page" class="screensnap"/>
</a>

We welcome feedback and encourage everyone to try out the new service. For more information see [OGC API Maps](https://docs.geoserver.org/3.0.x/en/user/community/ogc-api/maps/) in the user manual.

## Protomaps basemaps

GeoServer can now render the [Protomaps basemap](https://protomaps.com/) styles from a PMTiles archive, with results close to what MapLibre shows in the browser. The [PMTiles](https://docs.geoserver.org/3.0.x/en/user/community/pmtiles-store/) community store reads the archive, and the MBStyle extension renders it with the Protomaps style, so the same basemap is available as WMS, WMTS or a printable map.

<a href="/img/posts/3.0.3/protomaps-basemap.png" target="_blank" rel="noopener">
  <img src="/img/posts/3.0.3/protomaps-basemap.png" alt="Protomaps light basemap of New York rendered by GeoServer through WMS, with road shields, POI icons and wrapped park names" class="screensnap"/>
</a>

Most of the work happened in GeoTools 35.3, where the MBStyle module learned the parts of the MapLibre style specification that the Protomaps styles use:

* expressions: `format`, `in`, `interpolate`, `step`, `match` on numbers and arrays, `is-supported-script`, the `!` filter operator, and colors returned by `rgb()` or `hsl()`;
* label placement: `text-variable-anchor`, `text-radial-offset`, `text-letter-spacing`, `symbol-sort-key`, a `text-max-width` that wraps like MapLibre, and road shields that stay upright;
* zoom levels that match the web clients, so a style renders the same at the same zoom whatever the client.

Some of these needed new label vendor options, which work in SLD and CSS styles too:

* `autoWrapBalanced` splits a label into lines of about the same width;
* `displacementAnchor` keeps a displaced label to one side of its point;
* `groupPriority` ranks a group of labels by its highest priority, so a long minor road does not win over a short major one;
* `spaceAround`, `maxDisplacement`, `autoWrap` and `charSpacing` accept per-feature expressions.

See the [labeling reference](https://docs.geoserver.org/3.0.x/en/user/styling/sld/reference/labeling/) for details. The PMTiles store also gets a Browse button, to pick the archive from object storage and see its tile format, layers and zoom levels before saving the store.

Thanks to Andrea Aime (GeoSolutions) for the MBStyle and labeling work, and to Gabriel Roldan (Camptocamp) for the PMTiles store.

## Rendering performance

GeoTools 35.3 also makes map rendering faster in several places:

* faster rendering of lines with very small dash arrays ([GEOT-8024](https://osgeo-org.atlassian.net/browse/GEOT-8024));
* label conflict detection looks only at nearby labels, and builds fewer throwaway objects ([GEOT-7926](https://osgeo-org.atlassian.net/browse/GEOT-7926), [GEOT-7925](https://osgeo-org.atlassian.net/browse/GEOT-7925));
* optimized style management in the renderer ([GEOT-7985](https://osgeo-org.atlassian.net/browse/GEOT-7985));
* PostGIS geometries are read in bulk from WKB ([GEOT-7972](https://osgeo-org.atlassian.net/browse/GEOT-7972)).

## New community modules

Three new community modules come with this release.

The Check for Updates module tells the administrator when a newer GeoServer release is out ([GEOS-12228](https://osgeo-org.atlassian.net/browse/GEOS-12228)).

<a href="/img/posts/3.0.3/updates-checker-status.png" target="_blank" rel="noopener">
  <img src="/img/posts/3.0.3/updates-checker-status.png" alt="Check for Updates status page" class="screensnap"/>
</a>

The PgSTAC module publishes a [pgSTAC](https://github.com/stac-utils/pgstac) database as a STAC API, with rules to control which collections and items each user sees ([GEOS-12320](https://osgeo-org.atlassian.net/browse/GEOS-12320)).

<a href="/img/posts/3.0.3/pgstac-landing-page.png" target="_blank" rel="noopener">
  <img src="/img/posts/3.0.3/pgstac-landing-page.png" alt="PgSTAC STAC API landing page" class="screensnap"/>
</a>

The GWC in-memory tile cache keeps hot tiles in memory, on each node or shared across a cluster with Hazelcast ([GEOS-12287](https://osgeo-org.atlassian.net/browse/GEOS-12287)).

<a href="/img/posts/3.0.3/memorycache-heap.png" target="_blank" rel="noopener">
  <img src="/img/posts/3.0.3/memorycache-heap.png" alt="In-memory tile cache configuration" class="screensnap"/>
</a>

## Build Updates

This release includes some improvements to how GeoServer is built and released:

* The assembly workflow now checks that each extension includes a "module status" entry. This shows up on the [module status](https://docs.geoserver.org/3.0.x/en/user/configuration/status/#config_serverstatus_module) page (listing what has been installed) and is also available for scripts to check via the REST API.

  As module status is a non-functional addition it was an easy item to overlook when publishing an extension. These status entries can also report back on their health and happiness with details such as driver version used.

  <a href="/img/posts/3.0.3/module-status-postgis.png" target="_blank" rel="noopener">
    <img src="/img/posts/3.0.3/module-status-postgis.png" alt="PostGIS DataStore module status reporting the PostgreSQL JDBC driver version" class="screensnap"/>
  </a>

* This release completes the [GSIP-226](https://github.com/geoserver/geoserver/wiki/GSIP-226) GeoServer 3.0.0 branch policy activity, changing nightly builds to `3.0.4-SNAPSHOT` (indicating 3.0.4 is next release on the 3.0.x branch).

  The way in which this version number is applied has changed with the adoption of [Maven CI Friendly Versions](https://maven.apache.org/maven-ci-friendly.html), where a property `revision` is defined once, rather than being managed in each of the 39 GeoServer module `pom.xml` files, 98 extension modules, and 132 community modules.

  Together these changes can be seen on the `3.0.x` branch [pom.xml](https://github.com/geoserver/geoserver/blob/3.0.x/src/pom.xml):

  ```xml
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.geoserver</groupId>
    <artifactId>geoserver</artifactId>
    <version>${revision}</version>
    <packaging>pom</packaging>
    <name>GeoServer</name>
    <inceptionYear>2006</inceptionYear>
    
    ...
    <properties>
      <!-- ================================ -->
      <!-- Project version management       -->
      <!-- ================================ -->
      <revision>3.0.4-SNAPSHOT</revision>
  ```

* The build and release scripts, which were written in a mix of `bash` and `ant`, have been combined into a bash `functions` import on `main`, so the build server obtains a script from `main` and then change branches to `3.0.x` to make the release. Previously some scripts would need to be back ported to prior branches to be effective. 

The upstream GeoTools and GeoWebCache projects have had similar improvements made. Thanks to Jody Garnett (GeoCat) for these improvements, and to Gabriel Roldan (Camptocamp) for being brave enough to try this initial release with the new scripts.

## Release notes

Improvement:

* [GEOS-12093](https://osgeo-org.atlassian.net/browse/GEOS-12093) GSIP 226 - GeoServer 3.0.0 branch policy
* [GEOS-12215](https://osgeo-org.atlassian.net/browse/GEOS-12215) Do not load complete catalog in workspace-scoped requests
* [GEOS-12242](https://osgeo-org.atlassian.net/browse/GEOS-12242) About GeoServer page never updated for GS3
* [GEOS-12252](https://osgeo-org.atlassian.net/browse/GEOS-12252) Control flow rules make requests wait on a lock even below the limit
* [GEOS-12253](https://osgeo-org.atlassian.net/browse/GEOS-12253) Global GWC requests look up a workspace and a layer group named gwc
* [GEOS-12254](https://osgeo-org.atlassian.net/browse/GEOS-12254) Add a per request cache for catalog and configuration lookups, use in JDBCConfig
* [GEOS-12265](https://osgeo-org.atlassian.net/browse/GEOS-12265) Importing a GeoPackage into a PostGIS store fails
* [GEOS-12266](https://osgeo-org.atlassian.net/browse/GEOS-12266) SLDService custom ramp gives wrong colors when there are more classes than colors
* [GEOS-12267](https://osgeo-org.atlassian.net/browse/GEOS-12267) Use overviews by default in WCS GetCoverage
* [GEOS-12317](https://osgeo-org.atlassian.net/browse/GEOS-12317) WPS reports unknown execution ids as NoApplicableCode errors
* [GEOS-12328](https://osgeo-org.atlassian.net/browse/GEOS-12328) Image processing tile cache keeps the tiles of asynchronous WPS processes until eviction
* [GEOS-12342](https://osgeo-org.atlassian.net/browse/GEOS-12342) REST upload cannot replace the file of an existing GeoPackage or MBTiles store on Windows

Bug:

* [GEOS-7707](https://osgeo-org.atlassian.net/browse/GEOS-7707) Startup log complains about unrecognized gwcConfig element
* [GEOS-8000](https://osgeo-org.atlassian.net/browse/GEOS-8000) WPS process cleanup error - date paring error
* [GEOS-11167](https://osgeo-org.atlassian.net/browse/GEOS-11167) Editing layer not shows default style image when global services are disabled
* [GEOS-11703](https://osgeo-org.atlassian.net/browse/GEOS-11703) HEAD and OPTIONS requests on the REST API return a 403
* [GEOS-11924](https://osgeo-org.atlassian.net/browse/GEOS-11924) NullPointerException on reload with relinquishLog4jControl enabled
* [GEOS-12128](https://osgeo-org.atlassian.net/browse/GEOS-12128) Warn that "Compute from SRS bounds" is unavailable for CRS without a defined extent (EPSG:404000)
* [GEOS-12190](https://osgeo-org.atlassian.net/browse/GEOS-12190) ConfigLoader.loadService() logging error when new module available
* [GEOS-12220](https://osgeo-org.atlassian.net/browse/GEOS-12220) the excel-wfs module cannot be used with the ogc-api-features service
* [GEOS-12243](https://osgeo-org.atlassian.net/browse/GEOS-12243) MapML startup fails with empty GEOWEBCACHE_CACHE_DIR
* [GEOS-12250](https://osgeo-org.atlassian.net/browse/GEOS-12250) Regression: GeoServerTileCache not tracking images for cleanup
* [GEOS-12251](https://osgeo-org.atlassian.net/browse/GEOS-12251) Double check Assembles include working Module Status
* [GEOS-12255](https://osgeo-org.atlassian.net/browse/GEOS-12255) Vector tiles include every feature in the bounding box when the style has more than five active rules
* [GEOS-12256](https://osgeo-org.atlassian.net/browse/GEOS-12256) Coverage view shows nodata where overlapping granules have valid data in the selected band
* [GEOS-12262](https://osgeo-org.atlassian.net/browse/GEOS-12262) ClassCastException on WMS requests with TIME or ELEVATION ranges when the max requested dimension values is set
* [GEOS-12278](https://osgeo-org.atlassian.net/browse/GEOS-12278) 3.0.x CSS extension package lacks the asm jars
* [GEOS-12279](https://osgeo-org.atlassian.net/browse/GEOS-12279) Mapbox vector tiles drop feature ids that are not in the typeName.number form
* [GEOS-12280](https://osgeo-org.atlassian.net/browse/GEOS-12280) Tile requests fail while saving the caching defaults
* [GEOS-12288](https://osgeo-org.atlassian.net/browse/GEOS-12288) Regression: exception when opening batch import with cascaded WMS
* [GEOS-12289](https://osgeo-org.atlassian.net/browse/GEOS-12289) Monitoring records the JWT object instead of the username on bearer token requests
* [GEOS-12294](https://osgeo-org.atlassian.net/browse/GEOS-12294) The disabled disk quota scans the whole tile cache at startup
* [GEOS-12296](https://osgeo-org.atlassian.net/browse/GEOS-12296) Allow per-feature expressions in the spaceAround, maxDisplacement, autoWrap and charSpacing label vendor options
* [GEOS-12300](https://osgeo-org.atlassian.net/browse/GEOS-12300) WMS remote SLD loading ignores JVM HTTP/HTTPS proxy settings
* [GEOS-12301](https://osgeo-org.atlassian.net/browse/GEOS-12301) gdal-wcs fails GeoServer startup with GDAL 3.9
* [GEOS-12305](https://osgeo-org.atlassian.net/browse/GEOS-12305) OIDC: Bearer tokens get 401 when a filter chain has OIDC filters of two providers
* [GEOS-12314](https://osgeo-org.atlassian.net/browse/GEOS-12314) OIDC Redirect Base URI does not resolve Proxy Base URL parameters
* [GEOS-12315](https://osgeo-org.atlassian.net/browse/GEOS-12315) WPS storage cleaner runs one status query per temporary directory
* [GEOS-12319](https://osgeo-org.atlassian.net/browse/GEOS-12319) sec-oidc does not resolve environment placeholders in the OIDC filter configuration
* [GEOS-12330](https://osgeo-org.atlassian.net/browse/GEOS-12330) Active role service that fails to initialize is replaced by the default one without a home page warning
* [GEOS-12331](https://osgeo-org.atlassian.net/browse/GEOS-12331) WCS exception handlers fail with a NPE on GET requests without parameters
* [GEOS-12332](https://osgeo-org.atlassian.net/browse/GEOS-12332) OIDC: response mode of a login filter is not sent when another OIDC filter comes first on the chain
* [GEOS-12333](https://osgeo-org.atlassian.net/browse/GEOS-12333) Security migrations and password re-encryption replace environment placeholders with their values
* [GEOS-12334](https://osgeo-org.atlassian.net/browse/GEOS-12334) OIDC: warning about placeholders with no value for redirect URIs saved by an earlier version
* [GEOS-12337](https://osgeo-org.atlassian.net/browse/GEOS-12337) WCS read limit estimate ignores overviews and overestimates the pixel size
* [GEOS-12339](https://osgeo-org.atlassian.net/browse/GEOS-12339) Proxy Base URL from headers: improve the replacement of the template placeholders
* [GEOS-12340](https://osgeo-org.atlassian.net/browse/GEOS-12340) Proxy Base URL from headers: a forwarded header with a list of values is copied in whole

Task:

* [GEOS-12212](https://osgeo-org.atlassian.net/browse/GEOS-12212) Update org.apache.tika:tika-core from 3.3.2 to 4.0.0
* [GEOS-12257](https://osgeo-org.atlassian.net/browse/GEOS-12257) [GSIP-226] Adopt standard maven 3.0.3-SNAPSHOT versioning
* [GEOS-12258](https://osgeo-org.atlassian.net/browse/GEOS-12258) mkdocs: Nightly download links
* [GEOS-12263](https://osgeo-org.atlassian.net/browse/GEOS-12263) Upgrade httpclient5 from 5.4.x to 5.6.x
* [GEOS-12313](https://osgeo-org.atlassian.net/browse/GEOS-12313) Update Spring framework, security, integration and ldap libraries
* [GEOS-12324](https://osgeo-org.atlassian.net/browse/GEOS-12324) Remove unused com.ibm.icu:icu4j dependency

For the complete list see [3.0.3](https://github.com/geoserver/geoserver/releases/tag/3.0.3) release notes. 

## Community Updates

Community module development:

* [GEOS-12196](https://osgeo-org.atlassian.net/browse/GEOS-12196) Drop ogcapi-images
* [GEOS-12197](https://osgeo-org.atlassian.net/browse/GEOS-12197) Drop ogcapi-tiled-features
* [GEOS-12228](https://osgeo-org.atlassian.net/browse/GEOS-12228) Check for Updates community module
* [GEOS-12287](https://osgeo-org.atlassian.net/browse/GEOS-12287) Integrate the GWC distributed in-memory tile cache, with its Hazelcast implementation
* [GEOS-12298](https://osgeo-org.atlassian.net/browse/GEOS-12298) monitor-kafka plugin misses Jackson 2 dependencies on GeoServer 3, update to Confluent 8.4 / Kafka 4.4
* [GEOS-12304](https://osgeo-org.atlassian.net/browse/GEOS-12304) OpenSearch for EO: REST layer creation ignores mosaicCRS
* [GEOS-12316](https://osgeo-org.atlassian.net/browse/GEOS-12316) Document sorting, paging and the rejectFullScanSort option of the vector mosaic store
* [GEOS-12318](https://osgeo-org.atlassian.net/browse/GEOS-12318) OGC API Maps landing page JSON fails with 500 when no layer has bounds
* [GEOS-12320](https://osgeo-org.atlassian.net/browse/GEOS-12320) PgSTAC community module
* [GEOS-12338](https://osgeo-org.atlassian.net/browse/GEOS-12338) OGC API Maps does not apply the default time and elevation when datetime is missing
* [GEOS-12341](https://osgeo-org.atlassian.net/browse/GEOS-12341) Upgrade GeoServer ACL to 3.1.0

Community modules are shared as source code to encourage collaboration. If a topic being explored is of interest to you, please contact the module developer to offer assistance. 

# About GeoServer 3.0 Series

Additional information on GeoServer 3.0 series:

* [GeoServer 3.0 User Manual](https://docs.geoserver.org/3.0.x/en/user/)
* [GeoServer 3.0-RC, a crowdfunded success story]({% post_url 2026-04-21-geoserver-3-rc-crowdfunding-success %})
* [GSIP-221](https://github.com/geoserver/geoserver/wiki/GSIP-221) MkDocs Migration
* [GSIP-226](https://github.com/geoserver/geoserver/wiki/GSIP-226) GeoServer 3
* [GSIP-233](https://github.com/geoserver/geoserver/wiki/GSIP-233) Community Pending Profile
* [GSIP-236](https://github.com/geoserver/geoserver/wiki/GSIP-236) Lightening up the Core for GeoServer 3
* [GSIP-238](https://github.com/geoserver/geoserver/wiki/GSIP-238) UI / UX Refresh
* [GSIP 239](https://github.com/geoserver/geoserver/wiki/GSIP-239) Promote OIDC Community Module to Extension

Release notes:
( [3.0.3](https://github.com/geoserver/geoserver/releases/tag/3.0.3)
| [3.0.2](https://github.com/geoserver/geoserver/releases/tag/3.0.2)
| [3.0.1](https://github.com/geoserver/geoserver/releases/tag/3.0.1)
| [3.0.0](https://github.com/geoserver/geoserver/releases/tag/3.0.0)
) 

