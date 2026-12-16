---
title: The Apache SIS™ library
---

<div class="hero">
  <img class="hero-globe" src="/images/sis-hero.svg" alt="Globe with a discrete global grid, satellites in orbit and a flight from Paris to New York"/>
  <div class="hero-text">
    <p class="hero-tagline">Space <span>and</span> time, in Java.</p>
    <ul>
      <li>Coordinate reference systems and operations, backed by the <abbr>EPSG</abbr> geodetic dataset.</li>
      <li>Multi-dimensional data: time axes, 4D+ envelopes, moving features.</li>
      <li>Rasters and features from GeoTIFF, netCDF, {{% GPX %}}, {{% SQL %}} databases and more.</li>
      <li>Metadata and services following {{% OGC %}} and {{% ISO %}} standards.</li>
    </ul>
    <p class="hero-buttons">
      <a class="button" href="/downloads.html">Download</a>
      <a class="button secondary" href="/howto/index.html">How to…</a>
    </p>
  </div>
</div>

Apache Spatial Information System (SIS) is a free software, Java language library for developing geospatial applications.
SIS provides data structures for geographic features and associated metadata along with methods to manipulate those data structures.
The library is an implementation of [GeoAPI 3.0.2][geoapi] interfaces and can be used for desktop or server applications.
The library is provided under [Apache 2 license](https://www.apache.org/licenses/LICENSE-2.0).

The SIS metadata module enables the creation of metadata objects
which comply with the model of {{% OGC %}}/{{% ISO %}} international standards.
The SIS referencing module enables the construction of data structures for
[coordinate reference system definitions](tables/CoordinateReferenceSystems.html),
along with the [associated operations](tables/CoordinateOperationMethods.html)
which enable the transformation of coordinates between different systems of reference.
The SIS storage modules provide a common approach to the reading and writing of metadata, features and coverages
applicable to simple imagery as to many dimensional data structures.
SIS provides processing functions such as multi-threaded rasters reprojection and isolines computation from raster data.
The API and the data encodings follow [international standards](standards.html) when available.

<details>
  <summary>
    More information on international standards and features supported by Apache {{% SIS %}}:
  </summary>

* Raster formats:
  * Read [NetCDF-3 Classic and 64-bit Offset Format][netCDF].
  * Read GeoHEIF files (experimental).
  * Read/write [GeoTIFF][geoTIFF] or Cloud Optimized GeoTIFF (COG), including BigTIFF extension.
  * Read Landsat (groups of GeoTIFF files).
  * Read ESRI BIL/BIP/BSQ and read/write ERSI ASCII Grid.
  * Read/write World Files with any image format supported by Image I/O.
  * If the [GDAL library][GDAL] is installed, read other two-dimensional raster formats supported by GDAL.
* Feature formats:
  * Read [Moving Feature Comma Separated Values (CSV) encoding][MF_CSV].
  * Read [Moving Feature netCDF encoding][netCDF_MF].
  * Read/Write {{% GPX %}} (a {{% XML %}} schema for {{% GPS %}} data).
  * Read [features from {{% SQL %}} spatial databases][SF_SQL] by analysing the database schema.
* Geographic metadata (ISO 19115):
  * Read ISO 19115 metadata from all above-listed raster and feature formats.
  * Read and write XML documents compliant with ISO 19115-3 (current standard) or ISO 19139 (older standard).
  * Automatic conversions between the old metadata model published in 2003 and the revision published in 2014.
* Units of measurement:
  * Implementation of [JSR-385][JSR_385]
    with parsing, formating and unit conversion functionalities.
  * The same implementation is available as a [small standalone separated project][seshat].
* Referencing by coordinates (ISO 19111):
  * Read and write Well Known Text (WKT) version 1 and 2 (ISO 19162).
  * Read and write [Geographic Markup Language][GML] (GML) version 3.2 (ISO 19136).
  * Use [EPSG geodetic dataset](epsg.html) for geodetic definitions and for coordinate operations.
    * More than 8000 [supported coordinate reference systems](tables/CoordinateReferenceSystems.html).
    * Mercator, Transverse Mercator, Lambert Conic Conformal, stereographic
      and more [supported operation methods](tables/CoordinateOperationMethods.html).
* Referencing by identifiers (ISO 19112):
  * Geohashes (a simple encoding of geographic coordinates into short strings of letters and digits).
  * Military Grid Reference System (MGRS), also used for some civilian uses.
* Processing:
  * Multi-threaded raster reprojection.
  * Multi-threaded isolines computation from raster data.
  * [Filtering of features][filter] (ISO 19143 conceptual model).
</details>



# Using Apache SIS    {#using}

The latest SIS release is {{% version %}}, released in October 2026,
and can be [downloaded](downloads.html) as a `zip` files or as Maven dependencies.
The EPSG geodetic dataset is optional for licensing reasons, but recommended.
EPSG database installation is [described in a separated page](epsg.html).
This Apache SIS version requires Java 11 or later and uses the Java Module System.
Applications should declare SIS JAR files on their module-path rather than their class-path,
but a compatibility mechanism makes possible to nevertheless use SIS on the class-path.
Note that this class-path compatibility may be removed in future versions.

Apache {{% SIS %}} is a Java library for use by other applications.
Leveraging the full SIS capabilities or getting the best performance require that users write their own applications on top of SIS.
The [developer guide](book/en/developer-guide.html), [online Javadoc](apidocs/index.html) and [recommended code patterns](code-patterns.html) page
provide instructions about developing with SIS.
A [command-line tool](command-line.html) and a [JavaFX application](javafx.html)
are also provided for allowing users to experiment some SIS functionalities before writing code.


## Backward compatibility policy    {#compatibility}

All {{% API %}} (classes and interfaces) in the `org.opengis.*` packages are stable,
with full source and binary compatibility for all Apache {{% SIS %}} 1._x_ versions.
The `org.opengis.*` packages are owned by the Open Geospatial Consortium (OGC)
and change only with new versions of GeoAPI.
If any incompatible change happens in the `org.opengis` {{% API %}},
the Apache {{% SIS %}} version number will be increased to 2._x_.

Most of public {{% API %}} in the `org.apache.sis.*` packages are stable.
If an API needs to be changed, the old API is annotated as deprecated and a Javadoc comment explains the replacement.
If the API is deprecated for removal, it is usually kept for one SIS release and effectively removed in the next one.
Therefore, if an {{% API %}} seems to have disappeared between two versions of Apache {{% SIS %}},
the replacement can be found by incrementing the SIS version one-by-one and looking at the compiler warnings.
The range of versions to test can be bounded by looking at the `@version` tag in the [Javadoc](apidocs/index.html),
which gives the last version when a class, package or module got a significant change.

In some rare occasions, an incompatible API change may be applied without deprecation cycle.
It may happen when it is difficult to have the old and new API coexisting.
Such cases are documented in an "Incompatible changes" section of the [release notes](release-notes/index.html)
and should not impact the most commonly used APIs.


[geoapi]:    https://www.geoapi.org/
[GML]:       https://www.ogc.org/standards/gml
[SF_SQL]:    https://www.ogc.org/standards/sfs
[filter]:    https://www.ogc.org/standards/filter
[geoTIFF]:   https://www.ogc.org/standards/geotiff
[netCDF]:    https://www.ogc.org/standards/netcdf
[netCDF_MF]: https://docs.opengeospatial.org/bp/16-114r3/16-114r3.html
[MF_CSV]:    https://docs.opengeospatial.org/is/14-084r2/14-084r2.html
[JSR_385]:   https://jcp.org/en/jsr/detail?id=385
[seshat]:    https://unitsofmeasurement.github.io/seshat/
[GDAL]:      https://gdal.org/
