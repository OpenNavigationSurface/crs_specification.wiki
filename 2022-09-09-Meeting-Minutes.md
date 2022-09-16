Attendees: Andre, Jack, Chris, Glen

### Action items:

- Can you put a [concatenated operation](https://docs.opengeospatial.org/is/18-010r7/18-010r7.html#145) into a BoundCRS?  Andre will ping Proj mailing list to see if anyone knows.
- BAG is specified as meters for the vertical unit?  Glen will check.
    - [Confirmed](https://github.com/OpenNavigationSurface/BAG/wiki/FSD-AxiomaticDefs#units)
- Test use of BoundCRS with GDAL. Glen will test.
    - Able to make OSR object, but to what end?
- Confirm Geographic CRS is okay in the BAG. Glen
    - [Confirmed](https://github.com/OpenNavigationSurface/BAG/wiki/FSD-AxiomaticDefs#units)
- Convert recommendations outline to full recommendations draft. Glen

### Outline of recommendations:

1. [Problem statement](https://github.com/OpenNavigationSurface/crs_specification/blob/main/docs/2022-05-19_ONSWG_VerticalDatumSpecification.docx) from original position paper from last ONSWG meeting

1. Thoughts on the purpose of the CRS

    1. Clear declaration of CRS

    1. Support of datum transformations

1. Validation

    1. XML Validation

    1. CRS Validation

1. Recommendations

    1. WKT2 is allowed

    1. CompoundCRS and 3D CRS

    1. BoundCRS - Shall be compound if used

    1. EPSG in the WKT is helpful if available, but not required

    1. Direction of the vertical WKT shall be consistent with the BAG spec, which is as an Elevation (positive up).

    1. Units of measure for the vertical shall be consistent with the BAG spec, which is meters.

1. Transformations

    1. Describe the meaning of the target CRS in a BoundCRS when doing transformations

    1. Meaning and availability of information provided in a BoundCRS

        1. Storage of corrector surface in the BAG as representing the total transformation described in the BoundCRS

    1. Expected consistency in systems between vertical and horizontal, making compound or 3D

    1. Use of PROJ strings for describing the abridged transformation in the BoundCRS.  Is there another option available?

    1. We expect the horizontal information in the BAG to be well known such that transformations will be supported, so additional information to support horizontal transformations isn't required in the BAG.
