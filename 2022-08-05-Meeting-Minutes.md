Agenda
1. Action Items from previous discussion

    1.1 Make repo, add notes, links, and examples (xml, kinds of transformations NOAA wants to store as part of CRS) - Done

    1.2 Confirm BAG lib operation with the CRS fields as they exist - In work

2. BoundCRS as a solution - example in repo examples in section 2.

    2.1 [Abridged Transformation](https://docs.opengeospatial.org/is/18-010r7/18-010r7.html#151) - Appears to "work" the the example provided by NOAA/OCS for creating a BoundCRS.  Making this operational has not been tested yet, but at least contains the components to carry the desired information.

    2.2 The example provided is based on a PROJ string.  Should this be converted to a concatenated coordinate operation for generality?

    2.3 Would a BoundCRS be better if not compound?

        2.3.1 There will be a need to support more sophisticated transformations.  Just focusing on the current case does not address larger issue of supporting transformations.

    2.4 Should we require EPSG transformations operations to facilitate use?

        2.4.1 

3. DerivedCRS as a solution - PROJ mailing list thread "Derived Vertical CRS"

    3.1 Based on our understanding of a DerivedCRS, this is for making different versions of the same datums and so is not applicable for the case provided (see Andre's response on PROJ mailing list).

# Set next meeting
# Action items for next meeting