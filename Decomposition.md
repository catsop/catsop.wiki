There are two levels of decomposition in Catsop: The volume is decomposed into _blocks_, which are further decomposed into _cores_.

## Blocks

A block is the atomic unit of the data guarantors. Each slice, segment, and neuron will be associated to one or more blocks. Predicates ("segments present", "dirty", and so on) are stored per block.

## Cores

A core is the largest set of blocks that, when augmented by the margin (see below), can still be solved by the ILP in reasonable time. It is the atomic request unit for reconstructions.

## SOPNET Parallelization

Each core is intended to be solved independently in parallel. To minimize disagreement at the boundaries between cores, a margin is added to each problem. The margin is the smallest number of blocks that ensures almost complete independence between decisions outside the margins and the core.