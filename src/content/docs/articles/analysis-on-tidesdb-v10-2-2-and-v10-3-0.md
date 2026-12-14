---
title: "Performance Analysis on TidesDB v10.2.2 and v10.3.0"
description: "Performance analysis of TidesDB v10.3.0, the year end minor, against v10.2.2 using TidesDB's own benchmark suite."
head:
  - tag: meta
    attrs:
      property: og:image
      content: https://tidesdb.com/pexels-tu-n-vu-2153773491-41544789.jpg
  - tag: meta
    attrs:
      name: twitter:image
      content: https://tidesdb.com/pexels-tu-n-vu-2153773491-41544789.jpg
---

<div class="article-image">

![Performance Analysis on TidesDB v10.2.2 and v10.3.0](/pexels-tu-n-vu-2153773491-41544789.jpg)
<a target="_blank" href="https://www.instagram.com/tuanvushots">Tuấn Vũ</a>
</div>

*by <a target="_blank" href="https://alexpadula.com">Alex Gaetano Padula</a>*

*published on December 14th, 2026*

With the year coming to an end and great work from awesome contributors all around the world to TidesDB I ran analysis on the year end minor release v10.3.0 which accumulates bug fixes, optimization work and more against the former v10.2.2.  We are always striving for performance and correctness so regression testing is rather important.

I ran this analysis using TidesDB's own benchmark suite, <a target="_blank" href="https://github.com/tidesdb/tidesdb/tree/master/bench">tidesdb_bench</a>, on a dedicated box as seen below:
```
Intel i9-13900, 24 threads online, 8 P-core (5.3-5.6 GHz) + 16 E-core (4.2 GHz)
Ubuntu 24.04.4 LTS (6.8.0-136-generic)
125.5 GiB DDR5, no ECC
NVMe Micron 7450, xfs, separate from the OS disk
gcc 13.3.0
glibc
```

Every pass loads a fresh store of 10 million operations across 8 threads, then runs each workload for 20 seconds against it.  I threw one pass away to warm the box and ran five rounds, alternating the two versions and swapping which goes first, and what I report is the median.  I also made sure every pass read from a store of the same shape, since a load that ends in fewer tables reads 10 to 30 percent faster no matter the version.

![Throughput change by workload](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/change_ecore.png)

Scans are the headline.  A scan of 100 entries went from 9.18 million entries a second to 14.68 million, between 56 and 60 percent more in every round, and the median scan fell from 87 microseconds to 55.

![Scans](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/scans.png)

That is two changes that came out of profiling.  The merge iterator asked every table of a level whether a range delete covered each key, even when no table carried one, and an iterator opened a cursor into every table of the column family before it read a key, 63 of them here for a scan that touches a handful.  Now a level with no range deletes is never asked, and a cursor opens when the scan reaches its table.

![Point reads](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/point_reads.png)

Point reads are up at every isolation level, 9 percent at snapshot isolation.  A snapshot transaction recorded every read into a read set nothing ever looked at, and every transaction built an index over its own writes even when it never wrote.  Both are gone.

Writes change least.  A load that commits 1,000 puts at a time is about 5 percent faster because a commit no longer looks up every key of a batch that wrote none twice, and the single put load is flat, half a percent lower in every round, which I am reporting as it is.

The 8 performance cores tell the same story, with scans 60 percent faster, snapshot point reads 5 percent and the batch load 11 percent.

![Throughput change by workload on the performance cores](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/change_pcore.png)

Performance is only half of this release.  A flipped bit in the manifest could be taken for a torn tail and lead the engine to delete live tables, a compaction split across threads could drop range deletes, and a value log reclaim could remove segments a flush had just installed, reported in <a target="_blank" href="https://github.com/tidesdb/tidesdb/issues/712">#712</a>.  All three are fixed with tests that fail on the old code.  The release is a minor because <a target="_blank" href="https://github.com/tidesdb/tidesdb/pull/711">#711</a> adds two calls to the transaction API, and the on-disk format is unchanged.

Thank you to everyone who contributed code, reports and reviews this year.

Thank you for reading.

--

For article data, figures, reproducible scripts: <a href="/analysis-on-tidesdb-v10-2-2-and-v10-3-0/tidesdb-v10.2.2-vs-v10.3.0.zip">tidesdb-v10.2.2-vs-v10.3.0.zip (sha256: 2654865a53c342f1409f70082aa3e4ac386cfbc9569dfa5b6a17e0ab9b21a48e)</a>
