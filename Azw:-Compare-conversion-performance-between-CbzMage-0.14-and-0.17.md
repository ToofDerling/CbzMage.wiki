The dataset is 260 books from one publisher. Mostly collections from 100 pages and up, but also a few singles. 

The comparison was run on two different 8 core machines (one with hyper-threading, one without). 

In both cases CbzMage was configured to have the title files on the system SSD and the azw files on a data HDD. And to use the default number of threads, and not save covers.

The tests differs in where the cbz files were created (the SSD or the HDD) or which cbz compression were used (Fastest or NoCompression). The size difference between Fastest and NoCompression for the tested books is 1.9 % (51.7 vs 52.7 GB)

The raw numbers are below, here's the summary: speed increases from 6 to 69 % (and one case of -2 %).  
**CbzMage 0.17 is on average 40 % faster than 0.14.**


**Machine 1:**

<pre>CbzDir: SSD
CompressionLevel: Fastest
CbzMage 0.14
56504 pages converted in 00:46:23 (0,05 sec/page)   2783
56504 pages converted in 00:46:54 (0,05 sec/page)   2814
56504 pages converted in 00:45:16 (0,05 sec/page)   2716    
56504 pages converted in 00:44:58 (0,05 sec/page)   2698    
56504 pages converted in 00:44:27 (0,05 sec/page)   2667    
Average:                                            2726.4
CbzMage 0.17
56504 pages converted in 00:30:46 (0,03 sec/page)   1846
56504 pages converted in 00:29:45 (0,03 sec/page)   1785
56504 pages converted in 00:30:08 (0,03 sec/page)   1808
56504 pages converted in 00:30:14 (0,03 sec/page)   1814
56504 pages converted in 00:30:46 (0,03 sec/page)   1846
Average:                                            1819.8
Faster: 39.9%

CbzDir: SSD
CompressionLevel: NoCompression
CbzMage 0.14
56504 pages converted in 00:59:03 (0,06 sec/page)   3543
56504 pages converted in 00:58:07 (0,06 sec/page)   3487
56504 pages converted in 00:58:51 (0,06 sec/page)   3531    
56504 pages converted in 01:02:06 (0,07 sec/page)   3726
56504 pages converted in 00:57:30 (0,06 sec/page)   3450
Average:                                            3547.4
CbzMage 0.17
56504 pages converted in 00:28:46 (0,03 sec/page)   1726
56504 pages converted in 00:29:12 (0,03 sec/page)   1752
56504 pages converted in 00:28:42 (0,03 sec/page)   1722  
56504 pages converted in 00:28:57 (0,03 sec/page)   1737
56504 pages converted in 00:28:16 (0,03 sec/page)   1696
Average:                                            1722.6
Faster: 69.2%

CbzDir: HDD
CompressionLevel: Fastest
CbzMage 0.14
56504 pages converted in 01:05:06 (0,07 sec/page)   3906
56504 pages converted in 00:56:14 (0,06 sec/page)   3374    
56504 pages converted in 00:56:28 (0,06 sec/page)   3388
56504 pages converted in 00:59:40 (0,06 sec/page)   3580    
56504 pages converted in 00:55:16 (0,06 sec/page)   3316
Average:                                            3512.8
CbzMage 0.17
56504 pages converted in 00:46:35 (0,05 sec/page)   2795
56504 pages converted in 00:47:31 (0,05 sec/page)   2851    
56504 pages converted in 00:47:21 (0,05 sec/page)   2841    
56504 pages converted in 00:47:32 (0,05 sec/page)   2852
56504 pages converted in 00:46:51 (0,05 sec/page)   2811    
Average:                                            2830
Faster: 21.5%

CbzDir: HDD
CompressionLevel: NoCompression
CbzMage 0.14
56504 pages converted in 01:00:39 (0,06 sec/page)   3639
56504 pages converted in 01:00:22 (0,06 sec/page)   3622
56504 pages converted in 01:01:36 (0,07 sec/page)   3699
56504 pages converted in 01:02:02 (0,07 sec/page)   3722
56504 pages converted in 01:01:34 (0,07 sec/page)   3694
Average:                                            3675.2
v0.17
56504 pages converted in 00:44:58 (0,05 sec/page)   2698
56504 pages converted in 00:45:08 (0,05 sec/page)   2708
56504 pages converted in 00:45:08 (0,05 sec/page)   2708
56504 pages converted in 00:44:59 (0,05 sec/page)   2699
56504 pages converted in 00:44:32 (0,05 sec/page)   2672    
Average:                                            2697                                            
Faster: 30.7%</pre>

**Machine 2:**

<pre>CbzDir: SSD  
CompressionLevel: Fastest  
CbzMage 0.14  
56504 pages converted in 00:24:36 (0,03 sec/page)   1476   
56504 pages converted in 00:24:50 (0,03 sec/page)   1490  
56504 pages converted in 00:24:21 (0,03 sec/page)   1461  
56504 pages converted in 00:24:28 (0,03 sec/page)   1468  
56504 pages converted in 00:24:51 (0,03 sec/page)   1491  
Average:                                            1477.2  
CbzMage 0.17  
56504 pages converted in 00:20:01 (0,02 sec/page)   1201  
56504 pages converted in 00:19:30 (0,02 sec/page)   1170   
56504 pages converted in 00:19:38 (0,02 sec/page)   1178  
56504 pages converted in 00:19:36 (0,02 sec/page)   1176  
56504 pages converted in 00:19:44 (0,02 sec/page)   1184  
Average:                                            1181.8  
Faster: 22.2%

CbzDir: SSD
CompressionLevel: NoCompression
CbzMage 0.14
56504 pages converted in 00:20:52 (0,02 sec/page)   1252  
56504 pages converted in 00:20:45 (0,02 sec/page)   1245  
56504 pages converted in 00:20:54 (0,02 sec/page)   1254  
56504 pages converted in 00:20:39 (0,02 sec/page)   1239  
56504 pages converted in 00:20:37 (0,02 sec/page)   1237  
Average:					    1245.4  
CbzMage 0.17  
56504 pages converted in 00:19:21 (0,02 sec/page)   1161  
56504 pages converted in 00:19:24 (0,02 sec/page)   1164  
56504 pages converted in 00:19:28 (0,02 sec/page)   1168  
56504 pages converted in 00:19:40 (0,02 sec/page)   1180  
56504 pages converted in 00:19:28 (0,02 sec/page)   1168    
Average:					    1168.2  
Faster: 6.4%

CbzDir: HDD
CompressionLevel: Fastest
CbzMage 0.14
56504 pages converted in 00:37:59 (0,04 sec/page)   2279
56504 pages converted in 00:31:46 (0,03 sec/page)   1906
56504 pages converted in 00:35:59 (0,04 sec/page)   2159
56504 pages converted in 00:33:09 (0,04 sec/page)   1989 
56504 pages converted in 00:37:02 (0,04 sec/page)   2222
Average:                                            2111.2
CbzMage 0.17
56504 pages converted in 00:31:39 (0,03 sec/page)   1899
56504 pages converted in 00:31:57 (0,03 sec/page)   1917   
56504 pages converted in 00:32:10 (0,03 sec/page)   1870   
56504 pages converted in 00:32:10 (0,03 sec/page)   1870
56504 pages converted in 00:32:14 (0,03 sec/page)   1874
Average:                                            1886.2
Faster: 11.3%

CbzDir: HDD
CompressionLevel: NoCompression
CbzMage 0.14
56504 pages converted in 00:29:56 (0,03 sec/page)   1796   
56504 pages converted in 00:29:47 (0,03 sec/page)   1787
56504 pages converted in 00:29:30 (0,03 sec/page)   1770   
56504 pages converted in 00:29:11 (0,03 sec/page)   1751
56504 pages converted in 00:29:26 (0,03 sec/page)   1766
Average:                                            1774
CbzMage 0.17
56504 pages converted in 00:30:49 (0,03 sec/page)   1849   
56504 pages converted in 00:29:54 (0,03 sec/page)   1794 
56504 pages converted in 00:30:08 (0,03 sec/page)   1808  
56504 pages converted in 00:30:50 (0,03 sec/page)   1850 
56504 pages converted in 00:29:23 (0,03 sec/page)   1763  
Average:                                            1812.8
Faster: -2.2%</pre>