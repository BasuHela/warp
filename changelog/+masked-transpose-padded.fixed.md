Fix an out-of-bounds read in `warp.sparse.bsr_set_transpose()` with `topology="masked"` when the destination has unused row capacity. The read could crash the process.
