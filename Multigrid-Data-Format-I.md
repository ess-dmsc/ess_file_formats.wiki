File format for multigrid

Multigrid files can be read using batchreader from the event formation unit repository.

Dat files conssit of 12 column ASCII text files
      "%-40s, %5d, %10d, %10d, %10d, %10d, %7d, %7d, %6d, %12d, %12d, %12d\n";

The columns include
1. stats.readouts,
2. stats.discards, 
3. local.entries,
4. global.entries, local.nonzero,
              local.firstnonzero, local.lastnonzero, global.nonzero,
              global.firstnonzero, global.lastnonzero

https://github.com/ess-dmsc/event-formation-unit/tree/master/dataformats/multigrid



