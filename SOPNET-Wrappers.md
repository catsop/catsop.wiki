Each level of the SOPNET data pyramid is made available via Python wrappers. The wrappers are supposed to guarantee the presence of data in certain [blocks](Decomposition) of the volume and are therefore called /guarantors/. Each of the guarantors can fail to provide the desired content because of missing data in a lower level. In this case, it returns with a data request addressed to a lower level guarantor. These requests will be handled by the celery task that called the wrapper.

## SliceGuarantor

Extracts slices for a set of blocks and stores them in the database.

### Parameters:
* Django-URL
* block IDs
* slice extraction parameters

### Returns:
* image data request (only if membrane probability images are not always present)

## SegmentGuarantor

Extracts segments for a set of blocks and stores them in the database.

### Parameters
* Django-URL
* block IDs
* segment extraction parameters

### Returns:
* slice data request, if the operation could not be finished because of missing slices

## SolutionGuarantor

Runs the SOPNET [CoreSolver](Sopnet Integration) for a given [core](Decomposition) and annotates the selected segments in the database.

### Parameters
* Django-URL
* core IDs
* solver parameters (timeout, [margin](Decomposition) size)

### Returns:
* segment data request, if not all of the needed segments are available

