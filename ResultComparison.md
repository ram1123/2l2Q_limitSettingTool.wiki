# Result Comparison Summary

![alt text](image-2.png)

# Result Comparison

Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **MAIN_noSmooth** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits
 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0141
Expected 16.0%: r < 0.0206
Expected 50.0%: r < 0.0322
Expected 84.0%: r < 0.0525
Expected 97.5%: r < 0.0834

Done in 0.29 min (cpu), 0.30 min (real)
Singularity>
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **MAIN_default** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits
 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0141
Expected 16.0%: r < 0.0208
Expected 50.0%: r < 0.0327
Expected 84.0%: r < 0.0523
Expected 97.5%: r < 0.0836

Done in 0.34 min (cpu), 0.35 min (real)
Singularity>
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **DEBUG_default** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits
 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0040
Expected 16.0%: r < 0.0075
Expected 50.0%: r < 0.0142
Expected 84.0%: r < 0.0282
Expected 97.5%: r < 0.0426
Done in 0.92 min (cpu), 0.93 min (real)
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **DEBUG_noSmooth** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits
 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0040
Expected 16.0%: r < 0.0075
Expected 50.0%: r < 0.0142
Expected 84.0%: r < 0.0282
Expected 97.5%: r < 0.0426
Done in 0.97 min (cpu), 1.00 min (real)
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **DEBUG_Smooth** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits

 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0040
Expected 16.0%: r < 0.0075
Expected 50.0%: r < 0.0142
Expected 84.0%: r < 0.0282
Expected 97.5%: r < 0.0426

Done in 0.96 min (cpu), 1.00 min (real)
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **DEBUG_noSmooth_customBins** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits

 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0040
Expected 16.0%: r < 0.0075
Expected 50.0%: r < 0.0142
Expected 84.0%: r < 0.0282
Expected 97.5%: r < 0.0426

Done in 0.89 min (cpu), 0.92 min (real)
Singularity> python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a **DEBUG_noSmooth_customBin_errors** --BinStatUnc 1 --allDatacard
[INFO] - [makeDCsandWSs.py:#1605] - Setting log level to 20
+-----------------------+
|      Year = 2018      |
+-----------------------+
+-----------------------------------------------------+
|      Running step rc for mass 1000, year: 2018      |
+-----------------------------------------------------+
[INFO] - [utils.py:#72] - COMMAND TO RUN: combine   -M AsymptoticLimits -d hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000   -n .mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged  --run blind    | tee mH1000_2018_29aug_blind_BkgOnlyHypothesis_mumuqq_Merged_b_tagged.log
 <<< Combine >>>
 <<< v9.2.1 >>>
>>> Random number generator seed is 123456
Will use a-priori instead of a-posteriori expected background.
>>> Method used is AsymptoticLimits

 -- AsymptoticLimits ( CLs ) --
Expected  2.5%: r < 0.0032
Expected 16.0%: r < 0.0059
Expected 50.0%: r < 0.0112
Expected 84.0%: r < 0.0223
Expected 97.5%: r < 0.0338

Done in 0.85 min (cpu), 0.86 min (real)
Singularity>
