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

I used TidesDB's own benchmark suite, <a target="_blank" href="https://github.com/tidesdb/tidesdb/tree/master/bench">tidesdb_bench</a>, on a dedicated box as seen below:
```
Intel i9-13900, 24 threads online, 8 P-core (5.3-5.6 GHz) + 16 E-core (4.2 GHz)
Ubuntu 24.04.4 LTS (6.8.0-136-generic)
125.5 GiB DDR5, no ECC
NVMe Micron 7450, xfs, separate from the OS disk
gcc 13.3.0
glibc
```

Every pass loads a fresh store of 10 million operations across 8 threads, then runs each workload for 20 seconds.  I threw the first pass away to warm the box, then ran five rounds alternating the two versions.  What I report is the median.

![Throughput change by workload](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/change_ecore.png)

Scans are the headline.  A scan of 100 entries went from 9.18 million entries a second to 14.68 million, about 1.6x, and the median scan dropped from 87 microseconds to 55.

![Scans](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/scans.png)

That came out of profiling.  An iterator was doing work up front for tables a scan never touches, and now it only does it for the ones it reaches.

![Point reads](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/point_reads.png)

Point reads improved at all isolation levels, 9% at snapshot isolation, where a transaction no longer keeps a read set nothing looked at.

Writes moved the least.  Committing 1,000 puts at a time is about 5% faster, and single puts are flat, half a percent lower to be exact.

The 8 performance cores agree.  Scans gain 60%, snapshot point reads 5% and batch commits 11%.

![Throughput change by workload on the performance cores](/analysis-on-tidesdb-v10-2-2-and-v10-3-0/change_pcore.png)

Performance is only part of this release.  It also carries correctness fixes for the manifest, compaction and the value log, along with two new transaction calls, and the details are in the <a target="_blank" href="https://github.com/tidesdb/tidesdb/releases/tag/v10.3.0">v10.3.0 release notes</a>.

Thank you for reading.

--

For article data, figures, reproducible scripts: <a href="/analysis-on-tidesdb-v10-2-2-and-v10-3-0/tidesdb-v10.2.2-vs-v10.3.0.zip">tidesdb-v10.2.2-vs-v10.3.0.zip (sha256: 2654865a53c342f1409f70082aa3e4ac386cfbc9569dfa5b6a17e0ab9b21a48e)</a>
