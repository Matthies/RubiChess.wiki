```
RubiChess.exe -bench -epdfile ...\arasan21.epd -maxtime 60 > nul

Benchmark results for RubiChess 20220223 NN-d458c (avx2) (Build Feb 23 2022 18:30:37 commit 86d1db6 Clang 9):
System: AMD Ryzen 9 4900H with Radeon Graphics           Family: 23  Model: 96
CPU-Features of system: sse2 ssse3 popcnt lzcnt bmi1 avx2
CPU-Features of binary: sse2 ssse3 popcnt lzcnt bmi1 avx2
=============================================================================================================
...
Overall:                   150/200 = 75.0%                    12000.406250 sec. 23978197524 nodes    1998115 nps
...

--- ab hier mit moveoverhead 100 ---

========================================================================================
RubiChess 20220706 NN-b1c33 (avx2) (Build Jul 10 2022 19:09:45 commit f6adc6f Clang 9)
UCI compatible chess engine by Andreas Matthies
----------------------------------------------------------------------------------------
System: AMD Ryzen 9 4900H with Radeon Graphics           Family: 23  Model: 96
CPU-Features of system: sse2 ssse3 popcnt lzcnt bmi1 avx2
CPU-Features of binary: sse2 ssse3 popcnt lzcnt bmi1 avx2
========================================================================================
...
Overall:                   148/200 = 74.0%                    11980.066406 sec. 23943656642 nodes    1998624 nps
...

--- erste V5 Netz ---
========================================================================================
RubiChess 20220826 NN-ede2e (avx2) (Build Aug 26 2022 19:35:58 commit f94d3c2 Clang 9)
UCI compatible chess engine by Andreas Matthies
----------------------------------------------------------------------------------------
System: AMD Ryzen 9 4900H with Radeon Graphics           Family: 23  Model: 96
CPU-Features of system: sse2 ssse3 popcnt lzcnt bmi1 avx2
CPU-Features of binary: sse2 ssse3 popcnt lzcnt bmi1 avx2
========================================================================================
...
Overall:                   169/200 = 84.5%                    11980.071289 sec. 17698143607 nodes    1477298 nps

```