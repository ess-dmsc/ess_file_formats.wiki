File format for multigrid

Multigrid files can be read using batchreader from the event formation unit repository.

Dat files conssit of 12 column ASCII text files
      "%-40s, %5d, %10d, %10d, %10d, %10d, %7d, %7d, %6d, %12d, %12d, %12d\n";

The columns include
1. stats.readouts,
2. stats.discards, 
3. local.entries,
4. global.entries
5. local.nonzero,
6. local.firstnonzero, 
7. local.lastnonzero, 
8. global.nonzero,
9. global.firstnonzero, 
10. global.lastnonzero

https://github.com/ess-dmsc/event-formation-unit/tree/master/dataformats/multigrid



