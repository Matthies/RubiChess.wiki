### Destroying the faith to testsuite results
Where we come from:
```Benchmark results
========================================================================================
RubiChess 20230211 NN-0cea6 (avx2) (Build Feb 14 2023 15:28:27 commit 5bffa9d GCC 12)
UCI compatible chess engine by Andreas Matthies
----------------------------------------------------------------------------------------
System: AMD Ryzen 3 PRO 4450U with Radeon Graphics  Family: 23  Model: 96
CPU-Features of system: sse2 ssse3 popcnt lzcnt bmi1 avx2
CPU-Features of binary: sse2 ssse3 popcnt lzcnt bmi1 avx2
========================================================================================
Bench #   1 (               / 10): +    f1f4   -85 cp  26 ply   4.901404 sec.    4489849 nodes     916033 nps
Bench #   2 (               / 10): -    g4g5  -806 cp  25 ply   4.900626 sec.    4671267 nodes     953198 nps
Bench #   3 (               / 10): +    f4f5   293 cp  26 ply   4.901324 sec.    5130827 nodes    1046824 nps
Bench #   4 (               / 10): -    e3g5   154 cp  32 ply   4.901405 sec.    4870111 nodes     993615 nps
Bench #   5 (               / 10): +    b3f7   353 cp  22 ply   4.901251 sec.    4150229 nodes     846769 nps
Bench #   6 (               / 10): -    e4f5    86 cp  27 ply   4.901186 sec.    4819572 nodes     983348 nps
Bench #   7 (               / 10): +    d7e5   191 cp  27 ply   4.900475 sec.    4706032 nodes     960321 nps
Bench #   8 (               / 10): +    b3d5    62 cp  25 ply   4.900807 sec.    4160716 nodes     848985 nps
Bench #   9 (               / 10): +    e5g6   203 cp  25 ply   4.909121 sec.    4108332 nodes     836877 nps
Bench #  10 (               / 10): +    d5d4   463 cp  26 ply   4.907310 sec.    4666988 nodes     951027 nps
Bench #  11 (               / 10): +    d4e5   251 cp  30 ply   4.901472 sec.    4637613 nodes     946167 nps
Bench #  12 (               / 10): -    b8a7   318 cp  23 ply   4.901381 sec.    4716025 nodes     962182 nps
Bench #  13 (               / 10): +    e2d2    50 cp  29 ply   4.901343 sec.    5160618 nodes    1052898 nps
Bench #  14 (               / 10): -    f5e7   215 cp  30 ply   4.901091 sec.    4526575 nodes     923585 nps
Bench #  15 (               / 10): -    h3f1   429 cp  37 ply   4.901310 sec.    7948090 nodes    1621625 nps
Bench #  16 (               / 10): +    a5c6    15 cp  26 ply   4.901589 sec.    4092717 nodes     834977 nps
Bench #  17 (               / 10): -    d6e5    74 cp  25 ply   4.901336 sec.    4350865 nodes     887689 nps
Bench #  18 (               / 10): +    g2g4   283 cp  28 ply   4.900712 sec.    4559577 nodes     930390 nps
Bench #  19 (               / 10): -    f7f8   102 cp  23 ply   4.901366 sec.    4013869 nodes     818928 nps
Bench #  20 (               / 10): +    d3h7   412 cp  24 ply   4.901192 sec.    4042218 nodes     824741 nps
Bench #  21 (               / 10): +    d8c8  -101 cp  24 ply   4.901024 sec.    4853231 nodes     990248 nps
Bench #  22 (               / 10): -    f3f4   159 cp  23 ply   4.901002 sec.    5003376 nodes    1020888 nps
Bench #  23 (               / 10): +    h4g6   254 cp  25 ply   4.901525 sec.    4304053 nodes     878105 nps
Bench #  24 (               / 10): -    b6a4     0 cp  32 ply   4.901178 sec.    4060791 nodes     828533 nps
Bench #  25 (               / 10): -    g5h6    77 cp  31 ply   4.902363 sec.    4289494 nodes     874984 nps
Bench #  26 (               / 10): +    h4g6   138 cp  26 ply   4.901085 sec.    4495159 nodes     917176 nps
Bench #  27 (               / 10): +    g2g4   711 cp  36 ply   4.901216 sec.    8371789 nodes    1708104 nps
Bench #  28 (               / 10): -    f1h1  -671 cp  20 ply   4.901415 sec.    5698471 nodes    1162617 nps
Bench #  29 (               / 10): +    c1c5   143 cp  27 ply   4.901305 sec.    5131057 nodes    1046875 nps
Bench #  30 (               / 10): +    f3h4   173 cp  28 ply   4.901314 sec.    4786659 nodes     976607 nps
Bench #  31 (               / 10): +    b3b4   682 cp  43 ply   4.901103 sec.   11202901 nodes    2285791 nps
Bench #  32 (               / 10): -    h2h3    48 cp  25 ply   4.901408 sec.    4818178 nodes     983019 nps
Bench #  33 (               / 10): +    f3e5    76 cp  26 ply   4.901625 sec.    4619620 nodes     942467 nps
Bench #  34 (               / 10): -    c2c6   371 cp  28 ply   4.901520 sec.    4729095 nodes     964822 nps
Bench #  35 (               / 10): +    a3b5   188 cp  26 ply   4.901402 sec.    4660920 nodes     950936 nps
Bench #  36 (               / 10): -    e5d3   241 cp  27 ply   4.901177 sec.    4569672 nodes     932362 nps
Bench #  37 (               / 10): -    e1a5  -425 cp  26 ply   4.901547 sec.    4108557 nodes     838216 nps
Bench #  38 (               / 10): -    g7e8   166 cp  34 ply   4.901135 sec.    6387829 nodes    1303336 nps
Bench #  39 (               / 10): +    a2a3    24 cp  26 ply   4.901326 sec.    4868178 nodes     993236 nps
Bench #  40 (               / 10): -    g5f6     0 cp  31 ply   4.901966 sec.    4159373 nodes     848511 nps
Bench #  41 (               / 10): +    f3g5   537 cp  22 ply   4.901493 sec.    3980758 nodes     812152 nps
Bench #  42 (               / 10): +    c7b7   -83 cp  35 ply   4.901395 sec.    6085158 nodes    1241515 nps
Bench #  43 (               / 10): +    d4f5   324 cp  26 ply   4.901257 sec.    5073394 nodes    1035121 nps
Bench #  44 (               / 10): -    d6a3     0 cp  33 ply   4.902203 sec.    4505080 nodes     918990 nps
Bench #  45 (               / 10): -    b7b6   293 cp  24 ply   4.901222 sec.    5010115 nodes    1022217 nps
Bench #  46 (               / 10): -    h4g5     0 cp  35 ply   4.901181 sec.    4714965 nodes     962005 nps
Bench #  47 (               / 10): +    c5b7     0 cp  32 ply   4.901412 sec.    4802737 nodes     979868 nps
Bench #  48 (               / 10): +    c4d5    51 cp  27 ply   4.901453 sec.    5411273 nodes    1104013 nps
Bench #  49 (               / 10): +    f2f4   142 cp  26 ply   4.901687 sec.    4441363 nodes     906088 nps
Bench #  50 (               / 10): +    e5f3   402 cp  29 ply   4.900780 sec.    5034873 nodes    1027361 nps
Bench #  51 (               / 10): +    g7h6   -76 cp  30 ply   4.901046 sec.    4691765 nodes     957298 nps
Bench #  52 (               / 10): -    f1g2    49 cp  26 ply   4.900722 sec.    4611129 nodes     940908 nps
Bench #  53 (               / 10): +    c5c4  -104 cp  29 ply   4.900793 sec.    4797676 nodes     978959 nps
Bench #  54 (               / 10): -    e8d8   222 cp  29 ply   4.900855 sec.    5281302 nodes    1077628 nps
Bench #  55 (               / 10): +    f4h6   121 cp  26 ply   4.900788 sec.    4820461 nodes     983609 nps
Bench #  56 (               / 10): -    g2g4   109 cp  25 ply   4.900750 sec.    4887776 nodes     997352 nps
Bench #  57 (               / 10): -    e2c3    94 cp  25 ply   4.900540 sec.    4289841 nodes     875381 nps
Bench #  58 (               / 10): -    a6a3  -309 cp  31 ply   4.900777 sec.    6109082 nodes    1246553 nps
Bench #  59 (               / 10): +    e3d3   288 cp  28 ply   4.900780 sec.    5071330 nodes    1034800 nps
Bench #  60 (               / 10): -    d1c1   100 cp  26 ply   4.900704 sec.    4860444 nodes     991784 nps
Bench #  61 (               / 10): +    f8f6   401 cp  26 ply   4.900720 sec.    5585460 nodes    1139722 nps
Bench #  62 (               / 10): -    g4h4    32 cp  24 ply   4.900917 sec.    5248603 nodes    1070943 nps
Bench #  63 (               / 10): -    f5f6  -497 cp  28 ply   4.900652 sec.    6297452 nodes    1285023 nps
Bench #  64 (               / 10): -    h4h5   256 cp  28 ply   4.900692 sec.    5588061 nodes    1140259 nps
Bench #  65 (               / 10): -    d7b5   -73 cp  27 ply   4.900665 sec.    5402404 nodes    1102381 nps
Bench #  66 (               / 10): -    d5d4    54 cp  33 ply   4.900778 sec.    5607958 nodes    1144299 nps
Bench #  67 (               / 10): -    f8a8   130 cp  27 ply   4.900721 sec.    5150520 nodes    1050971 nps
Bench #  68 (               / 10): -    d2e4   159 cp  28 ply   4.900833 sec.    5403301 nodes    1102527 nps
Bench #  69 (               / 10): +    h4h5   305 cp  27 ply   4.900692 sec.    5743847 nodes    1172048 nps
Bench #  70 (               / 10): +    a2a3    66 cp  26 ply   4.900472 sec.    5231429 nodes    1067535 nps
Bench #  71 (               / 10): +    f4f5   218 cp  27 ply   4.900595 sec.    5600181 nodes    1142755 nps
Bench #  72 (               / 10): +    a8d5   182 cp  26 ply   4.900984 sec.    5314938 nodes    1084463 nps
Bench #  73 (               / 10): -    g4h5    93 cp  27 ply   4.900808 sec.    5290592 nodes    1079534 nps
Bench #  74 (               / 10): -    a3a5    19 cp  29 ply   4.901093 sec.    4950488 nodes    1010078 nps
Bench #  75 (               / 10): -    g4h3  -500 cp  26 ply   4.901042 sec.    4886721 nodes     997078 nps
Bench #  76 (               / 10): -    d2f1     0 cp  26 ply   4.900939 sec.    5260512 nodes    1073368 nps
Bench #  77 (               / 10): -    g2g1  -239 cp  28 ply   4.900887 sec.    4230145 nodes     863138 nps
Bench #  78 (               / 10): +    f1f6   519 cp  27 ply   4.900617 sec.    4838047 nodes     987232 nps
Bench #  79 (               / 10): -    h4g5   145 cp  26 ply   4.900851 sec.    4684777 nodes     955910 nps
Bench #  80 (               / 10): +    g5c1   243 cp  27 ply   4.900495 sec.    5667811 nodes    1156579 nps
Bench #  81 (               / 10): +    h6g7   401 cp  28 ply   4.900706 sec.    5233896 nodes    1067988 nps
Bench #  82 (               / 10): -    f3d3    97 cp  25 ply   4.900698 sec.    4874933 nodes     994742 nps
Bench #  83 (               / 10): +    c3b5   269 cp  29 ply   4.900900 sec.    5411038 nodes    1104090 nps
Bench #  84 (               / 10): -    e2e4   164 cp  26 ply   4.900707 sec.    5016769 nodes    1023682 nps
Bench #  85 (               / 10): +    e5g4   231 cp  31 ply   4.900890 sec.    5789033 nodes    1181220 nps
Bench #  86 (               / 10): -    f2e3    99 cp  23 ply   4.900597 sec.    4734818 nodes     966171 nps
Bench #  87 (               / 10): +    e4e5   423 cp  27 ply   4.900516 sec.    5614933 nodes    1145784 nps
Bench #  88 (               / 10): +    g3g4   686 cp  28 ply   4.900612 sec.    6930017 nodes    1414112 nps
Bench #  89 (               / 10): -    d5d1  2995 cp  23 ply   4.900706 sec.    8355693 nodes    1704997 nps
Bench #  90 (               / 10): -    e8d7   385 cp  33 ply   4.900974 sec.    7052033 nodes    1438904 nps
Bench #  91 (               / 10): -    d5b7     0 cp  35 ply   4.900694 sec.    5818424 nodes    1187265 nps
Bench #  92 (               / 10): -    a8b7     0 cp  31 ply   4.900813 sec.    4594583 nodes     937514 nps
Bench #  93 (               / 10): -    h4f3    94 cp  27 ply   4.900882 sec.    4763794 nodes     972027 nps
Bench #  94 (               / 10): -    g5e3   211 cp  30 ply   4.900899 sec.    5248087 nodes    1070841 nps
Bench #  95 (               / 10): +    f3g5   366 cp  27 ply   4.900869 sec.    4747608 nodes     968727 nps
Bench #  96 (               / 10): -    f3f8     0 cp  34 ply   4.900803 sec.    6027532 nodes    1229907 nps
Bench #  97 (               / 10): -    f2e3   288 cp  49 ply   4.900654 sec.   23153317 nodes    4724535 nps
Bench #  98 (               / 10): -    f2h3    77 cp  32 ply   4.900610 sec.   16800777 nodes    3428303 nps
Bench #  99 (               / 10): +    g4h6   121 cp  28 ply   4.901455 sec.    4945753 nodes    1009037 nps
Bench # 100 (               / 10): +    d4f5    89 cp  29 ply   4.900653 sec.    5698435 nodes    1162790 nps
Bench # 101 (               / 10): +    d7e5   361 cp  25 ply   4.900922 sec.    4571161 nodes     932714 nps
Bench # 102 (               / 10): +    a6b4    91 cp  28 ply   4.901034 sec.    5411999 nodes    1104256 nps
Bench # 103 (               / 10): -    b2b4    66 cp  26 ply   4.901138 sec.    5274401 nodes    1076158 nps
Bench # 104 (               / 10): +    c6e7   100 cp  27 ply   4.900764 sec.    4521002 nodes     922509 nps
Bench # 105 (               / 10): -    e7a7   -91 cp  27 ply   4.900686 sec.    5057932 nodes    1032086 nps
Bench # 106 (               / 10): -    c4c2   121 cp  26 ply   4.901063 sec.    5077259 nodes    1035950 nps
Bench # 107 (               / 10): +    b8b5  -270 cp  30 ply   4.900755 sec.    5463855 nodes    1114900 nps
Bench # 108 (               / 10): -    b7b6     0 cp  31 ply   4.901049 sec.    4846438 nodes     988857 nps
Bench # 109 (               / 10): +    c4d4     0 cp  29 ply   4.900772 sec.    4624891 nodes     943706 nps
Bench # 110 (               / 10): -    a4a5   179 cp  24 ply   4.900874 sec.    4577639 nodes     934045 nps
Bench # 111 (               / 10): +    a2a3  -508 cp  39 ply   4.900974 sec.    7860652 nodes    1603895 nps
Bench # 112 (               / 10): -    a6a7     0 cp  29 ply   4.900424 sec.    4838045 nodes     987270 nps
Bench # 113 (               / 10): -    d4c3   102 cp  28 ply   4.900529 sec.    5449903 nodes    1112105 nps
Bench # 114 (               / 10): -    c1c6     0 cp  28 ply   4.901060 sec.    3954718 nodes     806910 nps
Bench # 115 (               / 10): -    f8d8   -28 cp  23 ply   4.900774 sec.    4196413 nodes     856275 nps
Bench # 116 (               / 10): -    f3g1    89 cp  24 ply   4.900582 sec.    3357053 nodes     685031 nps
Bench # 117 (               / 10): -    e6e5     0 cp  25 ply   4.901443 sec.    3725057 nodes     759992 nps
Bench # 118 (               / 10): -    e1e2     8 cp  26 ply   4.900914 sec.    3999561 nodes     816084 nps
Bench # 119 (               / 10): -    g4e3  -204 cp  27 ply   4.900868 sec.    3571212 nodes     728689 nps
Bench # 120 (               / 10): +    h2h6     0 cp  28 ply   4.900921 sec.    3646384 nodes     744020 nps
=============================================================================================================
Overall:                    55/120 = 45.8%                    588.135803 sec.  638241310 nodes    1085193 nps
```

Command to generate training positions with branch trainonepd (wip):

```
gensfen loop 10000000 book C:\Entwicklung\EPD\EN-Test_2022.epd random_book_pos 0 result_on_bm 1 write_minplay 0 maxply 20 depth 9 disable_prune 1 random_multi_pv 5 random_multi_pv_depth 7 random_multi_pv_diff 100
```

