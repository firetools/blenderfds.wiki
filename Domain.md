> :information_source: Updated to BlenderFDS 6.0.x

This wiki page explains how to set and manage
the FDS computational domain in BlenderFDS
for serial and parallel runs.

## Work in progress

FIXME

All FDS calculations must be performed within a domain that is made up
of rectilinear volumes. Each volume is divided into rectangular cells,
the number of which depends on the desired resolution
of the flow dynamics. `MESH` is the namelist group that defines the computational domain.

The computational domain can consist of more than one computational `MESH`,
usually connected although this is not required.
The order in which these `MESH` lines are entered in the input file matters.
In general, the meshes should be entered from finest to coarsest.
FDS assumes that a mesh listed first in the input file has
precedence over a mesh listed second if the two meshes overlap.

To run FDS in parallel, you must break up the computational
domain into multiple `MESH` volumes so that the workload can
be divided among the processes.

See the [FDS documentation](https://pages.nist.gov/fds-smv/manuals.html) for further details.


Multiples, Splits, MPI_PROCESS