# Recommendations from the sub-working group for Vertical Coordinate Reference Systems (CRS) to the Open Navigation Surface Working Group
2022-10-xx Draft
## Background
Historically maps were static products, but the advent of Geographic Information Systems has driven a need for declared coordinate reference systems that can facilitate display and use of data in concert with other data sources.  Using data with different coordinate reference systems requires transformations so downstream processes can display or perform work on the data in the same context.  The uncertainty associated with these transformations is often not well tracked leading to ambiguity in the data quality, but data quality is a central to navigational use.

The vertical part of coordinate reference systems has often been secondary to the horizontal part, as data were often collected relative to the targeted vertical datum and the uncertainty associated with the vertical datum was not considered to be significant relative to the quality requirements for navigational use.  As the tolerance for vertical uncertainty has become smaller for navigation, the United States is approaching a change in tidal epoch, and more data collected for other uses than navigation and in different vertical datums becomes more common, a clear declaration of the vertical coordinate reference system is important for the Bathymetric Attributed Grid (BAG) format.  A statement of “MLLW” is no longer sufficient for use of the data.

The sub-working group for vertical coordinate reference systems was tasked with finding a solution that exists in current standards to facilitate use of the BAG ([ONSWG Meeting minutes 2022-06-09]( https://github.com/OpenNavigationSurface/crs_specification/blob/main/docs/onswg_mtg_2022-06-09.docx)) after a decision could not be made to address the concerns raised in the position paper ([Vertical CRS Storage in BAG Metadata](https://github.com/OpenNavigationSurface/crs_specification/blob/main/docs/2022-05-19_ONSWG_VerticalDatumSpecification.docx)).  Goals and Guidance for the group, meeting minutes from the group and any code generated for testing can be found in the working group’s [GitHub repository and Wiki](https://github.com/OpenNavigationSurface/crs_specification).

## Discussion
The central issue is how to explicitly define a vertical coordinate reference system in the BAG format, but complicating this challenge is how to handle 3D or compound coordinate reference systems in the BAG XML.  The BAG library currently expects the coordinate reference system to be broken into two parts with the first being the horizontal CRS and the second being the vertical CRS.

### EPSG codes
 While EPSG codes have become common for horizontal coordinate systems, many vertical systems either do not have an EPSG code or are an ensemble definition which limits use for navigation as it obfuscates the quality information.  The creation of EPSG codes or a registry for the ONSWG for all members of an ensemble is also not considered a tenable solution.  Although it was strongly recommended by the working group to consider an EPSG solution, the sub-working group does not consider EPSG codes to be a complete solution to having well specified coordinate reference system, and since nearly all BAGs currently are specified with WKT converting to a EPSG solution would be an anti-pattern.

### Well Known Text (WKT)

WKT is currently the common way to express coordinate reference systems in the BAG for versions later than 1.4.  The OGC WKT2 standard was published in 2019 and becoming more common.  As it currently stands, the georeferencing information in the BAG is simply passed through to and from the user so it would be up to the user to distinguish between WKT2 and the original format.  If WKT is used in the BAG, at the very least the vertical descriptions should contain a name, the vertical direction (must be up for BAG), vertical units (must be meters for BAG), epoch (if time dependent, such as tidal datums), and optionally the ESPG code (if it exists and does not conflict with any information in the WKT or with the BAG specification).

WKT2 has the advantage of supporting the BoundCRS construct, which allows one to express a coordinate reference system which is bound to another through an (abridged) transformation.  In a BoundCRS the source (used in the data) coordinate reference system is described, as is the target coordinate reference system with the transformation.  The transformation is specific about the parameters or parameter files used to define the transformation, making the definition of the source explicit relative to the target.  It is worth noting that the position vector for transformations is included in WKT2 definitions which may lead to deprecating the BAG specification for the position vector.

### Handling the current state

Ideally the CRS for the BAG would be collapsed to a single XML entry, removing the need to a second and often ambiguous field.  In this case a Compound or 3D coordinate reference system would be used.  Systems that still do not describe the vertical would simply describe a horizontal CRS, leaving the vertical unknown as it is often in the BAG currently.  In the current situation with two fields, if a compound or 3D CRS is used for the BAG, the first field shall contain the georeferencing information and the second should be ignored.  In the future perhaps a compound or 3D CRS should be required and the second field omitted.

Older BAGs that do not contain sufficient information in the vertical part will require either updating by the issuing agency or some continued manual intervention by the data user.

We recognize that the decision to accommodate WKT2 may make translation to other formats more difficult.  While [we were able to demonstrate the use of a BoundCRS in a GeoTIFF](https://github.com/OpenNavigationSurface/crs_specification/blob/main/examples/test_boundcrs_geotiff.py), as a common and open format, using GDAL, the result made use of a sidecar file rather than storing the georeferencing information internal to the GeoTIFF.  While this risks loss of the georeferencing information when using a GeoTIFF, it does demonstrate the translation to a common format. 

### Coordinate transformation support
The next step after explicitly defining a coordinate reference system, and perhaps the purpose, is enabling transformations.  The previous BAG specification does contain reference to a "datum transformation parameter group" ([BAG spec geo-referencing](https://github.com/OpenNavigationSurface/BAG/wiki/FSD-AxiomaticDefs#coordinate-system-orientation-and-geo-referencing)), but no other reference to this information in the BAG specification or BAG library was found.

We think using a BoundCRS is a reasonable way to explicitly specify a coordinate reference system that is not well defined through some form of registry.  We have demonstrated the creation and use of a BoundCRS as part of the examples found in the repository associated with this sub-working group.  While perhaps not ideal, we believe permitting the use of PROJ strings in the transformation field is reasonable for datums that are described relative to other datums through several parameter files.  Indeed, another option to describe the vertical datums as described through VDatum files as an abridged transformation could not be found.  While the goal of this approach is reference the parameter files explicitly, the potential lack of access to these files could remove the utility for direct transformations.  While it is the job of the issuing agency to provide access through a content delivery network or similar, the separation surface contained in the BAG could be used to described the transformation and referenced through the BoundCRS, although this operation was not tested.  In this situation a way to reference the original files used to create the separation surface should be specified to maintain explicit definitions.  If using a BoundCRS, we recommend that it is a CompoundCRS to enforce consistency between the horizontal and vertical frames.  Preferably the target coordinate system would be well known and have an EPSG code to facilitate further transformations from the target.  In general we expect the horizontal coordinate reference system (if distinct from the vertical system within a CompoundCRS) to be well known and not need to be described as part of the transformation.

It is important to note that transformation uncertainties are expected to be applied appropriately to the uncertainty layer, thereby ensuring suitability for navigation.  We do not expect transformation histories to be incorporated into the BAG.

Time dependent transformations need a reference time for when the provided coordinate reference system is valid.  Within the BAG metadata XML, processing time can be found in the Process_Step_Info in the dataQualityInfo XML Node.  Since this is the time that the data were processed to the provided coordinate system, we recommend this time be used as the reference time for transformations. 

### Validation
While it would be beneficial to validate BAGs written by the BAG library, it is important to consider BAGs written by other means, such as GDAL, may not meet all of the specifications unless they are well spelled out in the format specification document.  Validation of the BAG as a whole is outside of the scope of this working group.

As far as coordinate reference system validation, it is important to recognize that the coordinate reference systems are currently just passed through to and from the user.  Adding validation would in turn add significant code to the BAG which would need to be maintained, with the obvious benefit of improving overall quality of BAGs written by the BAG library.  If the larger working group feels that this additional overhead is worth adding, we recommend adding [PROJ](https://proj.org/) as a dependency to minimize the work to keep validation up to date.  An important part of the validation process should be to enforce the BAG specification as elevation (positive up) and as meters in the vertical.

If the transformation position vector specification in the BAG is not deprecated there should be some form of validation on a WKT2 string to ensure it is consistent with the specification.

## Examples
**BoundCRS**

[BoundCRS examples from OGC specification.](http://docs.opengeospatial.org/is/18-010r7/18-010r7.html#155:~:text=defined%20in%2017.2.6.-,20.3%C2%A0%C2%A0%20Examples%20of%20WKT%20describing%20a%20bound%20CRS,-EXAMPLE%201%C2%A0%C2%A0%C2%A0%C2%A0%C2%A0)

[BoundCRS as proposed by Coast Survey to deal with VDatum definitions](https://github.com/OpenNavigationSurface/crs_specification/blob/0065dd634dd1b82c75232b6cd54e6db293972d0a/examples/boundcrs_compound.py#L63)

**Jack to add NSRS example**

**General WKT2 examples**

[WKT2 with deriving converstion.](https://epsg.org/crs/wkt/id/6357)

[WKT2 chart datum with minimal information.](https://epsg.org/crs/wkt/id/9672)

# Recommendations
- WKT2 is allowed, and even preferred, in the BAG, but the version of WKT must be consistent between the two coordinate reference fields if both are used.
- The original WKT (WKT1) should no longer be preferred but should continue to be supported for backward compatibility.
- If a CompoundCRS or 3D CRS is used it shall be placed in the first XML field.
- BoundCRS shall be compound if used.
- PROJ strings can be used to describe transformations in the BoundCRS.
- EPSG in the WKT is helpful if available, but not required.


# References

[ONSWG Meeting minutes 2022-06-09]( https://github.com/OpenNavigationSurface/crs_specification/blob/main/docs/onswg_mtg_2022-06-09.docx)

[Vertical CRS Storage in BAG Metadata](https://github.com/OpenNavigationSurface/crs_specification/blob/main/docs/2022-05-19_ONSWG_VerticalDatumSpecification.docx)

[Sub-working group GitHub repository]( https://github.com/OpenNavigationSurface/crs_specification)

[Open Geospatial Consortium Well Known Text](https://www.ogc.org/standards/wkt-crs)

[BAG spec geo-referencing](https://github.com/OpenNavigationSurface/BAG/wiki/FSD-AxiomaticDefs#coordinate-system-orientation-and-geo-referencing)

[PROJ](https://proj.org/)