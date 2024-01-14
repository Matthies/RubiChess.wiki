```
RubiChess.exe -bench -epdfile ...\arasan21.epd -maxtime 60 > nul

Benchmark results for RubiChess 20220223 NN-d458c (avx2) (Build Feb 23 2022 18:30:37 commit 86d1db6 Clang 9):
System: AMD Ryzen 9 4900H with Radeon Graphics           Family: 23  Model: 96
CPU-Features of system: sse2 ssse3 popcnt lzcnt bmi1 avx2
CPU-Features of binary: sse2 ssse3 popcnt lzcnt bmi1 avx2
=============================================================================================================
...
Overall:                   150/200 = 75.0%                    12000.406250 sec. 23978197524 nodes    1998115 nps

--- ab hier mit moveoverhead 100 ---

RubiChess 20220706 NN-b1c33 (avx2) (Build Jul 10 2022 19:09:45 commit f6adc6f Clang 9)
Overall:                   148/200 = 74.0%                    11980.066406 sec. 23943656642 nodes    1998624 nps

--- erstes V5 Netz ---

RubiChess 20220826 NN-ede2e (avx2) (Build Aug 26 2022 19:35:58 commit f94d3c2 Clang 9)
Overall:                   169/200 = 84.5%                    11980.071289 sec. 17698143607 nodes    1477298 nps

--- erstes V5-512 Netz ---
RubiChess 20220902 NN-df29a (avx2) (Build Sep  3 2022 11:25:15 commit 914d776 Clang 9)
Overall:                   162/200 = 81.0%                    11980.070313 sec. 23588611216 nodes    1968987 nps

RubiChess 20221008 NN-a2bb5 (avx2) (Build Oct 10 2022 17:21:26 commit 8575b0f Clang 9)
Overall:                   164/200 = 82.0%                    11980.064453 sec. 23430953752 nodes    1955828 nps

Failed:
#	Rubi	Eval
3	e2f3	67	
10	g6e4	455
22	a6a7	0
23	e4d5	417
27	c5e6	173
37	b8a8	0
41	c6c7	10
43	g4h2	305
44	b3d2	266
46	b3f7	330
53	g2b7	324
60	h3h2	170
71	h4g5	106
82	b1c1	97
91	f3f2	243
94	e2h5	189
96	f1h1	-595
116	h4g5	0
120	d4g1	378
121	f6f5	187
122	d7f5	412
124	c3c4	1403
134	d4a7	194
137	e6a2	184
146	e2h5	469
147	c3e2	454
153	c3b3	48
169	a5a4	917
171	e3d3	290
173	f1f2	586
179	a2b3	236
184	h4h5	158
189	e8d7	396
192	f3g3	339
194	b1d1	487
198	e8e6	106

RubiChess 20221229 NN-5e38b (avx2) (Build Dec 29 2022 19:00:02 commit f29b964 Clang 9)
Overall:                   162/200 = 81.0%                    11980.063477 sec. 24090184846 nodes    2010856 nps

--- erstes V5-768 Netz ---
RubiChess 20230121 NN-0cea6 (avx2) (Build Jan 21 2023 14:25:03 commit 74c5de6 Clang 9)
Overall:                   172/200 = 86.0%                    11980.064453 sec. 20049771420 nodes    1673594 nps

RubiChess 20230918 NN-c257b (avx2) 64Bit (Build commit 198ce08 Clang 16)
Overall:                   155/200 = 77.5%                    11980.075195 sec. 19084838047 nodes    1593048 nps

RubiChess 20240112 NN-c257b (avx2) 64Bit (Build commit 7239e10 Clang 16)
Overall:                   161/200 = 80.5%                    11980.069336 sec. 19231717584 nodes    1605309 nps
```

