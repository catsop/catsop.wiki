## Celery tasks related to guarantors:

These tasks correspond to data requests for [blocks or cores](Decompostion), being processed by the respective guarantors. Whenever one of the guarantors failed with a data request, the calling celery task has to forward the request. For that, lower-level guarantor tasks have to be submitted that will produce the requested data. A retry-task of the original request has to be submitted as well, which will be executed once the lower-level tasks finished.

The guarantor tasks are:

### SliceGuarantorTask
Can not fail.

### SegmentGuarantorTask
On fail, creates SliceGuarantorTasks and schedules itself for retry.

### SolutionGuarantorTask
On fail, creates SegmentGuarantorTasks and schedules itself for retry.

## Higher-level tasks

The guarantor tasks are submitted by higher level tasks that roughly correspond to the possible [use cases](Use Cases):

### SolveSubvolumeTask
Submits SolutionGuarantorTasks for an arbitrary subvolume. Needs to figure out which [cores](Decomposition) are needed.

### TraceNeuronTask
Starting from a point, submits a SolutionGuarantorTask for a [core](Decomposition) around that point. Adds additional cores wherever the reconstructed neuron including the point leaves the current set of cores.

### SliceGuarantorSubvolumeTask
Submits SliceGuarantorTasks for an arbitrary subvolume for preprocessing.
