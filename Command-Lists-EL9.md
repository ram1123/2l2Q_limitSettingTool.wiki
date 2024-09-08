# General Info

# Path

```bash
cd /afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool
```

# Command Lists

# 07 September 2024


```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a main_default_bugFix_noSmooth
python makeDCsandWSs.py -y 2018 -mi 400 -s all --log-level info -a main_default_bugFix_noSmooth -p -c
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a main_default_bugFix_noSmooth

python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix_noSmooth -p -c -ss 1
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix_noSmooth -p -c -ss 2
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix_noSmooth -p -c -ss 3
```

# 05 September 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a main_default_bugFix
python makeDCsandWSs.py -y 2018 -mi 400 -s all --log-level info -a main_default_bugFix -p -c
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a main_default_bugFix

python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix -p -c -ss 1
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix -p -c -ss 2
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a main_default_bugFix -p -c -ss 3
```

# 04 September 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s dc --log-level info -a ReWriteDataCardClass_1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s cc --log-level info -a ReWriteDataCardClass_1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s ws --log-level info -a ReWriteDataCardClass_1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a ReWriteDataCardClass_1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a ReWriteDataCardClass_1 --allDatacard -AdditionalFitOptions " --freezeParameters allConstrainedNuisances "
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a ReWriteDataCardClass_1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a ReWriteDataCardClass_1 -AdditionalFitOptions " --freezeParameters allConstrainedNuisances "
```

```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a main_default
python makeDCsandWSs.py -y 2018 -mi 400 -s cc --log-level info -a main_default -p
python makeDCsandWSs.py -y 2018 -mi 400 -s ws --log-level info -a main_default -p
python makeDCsandWSs.py -y 2018 -mi 400 -s rc --log-level info -a main_default -p -c --allDatacard
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a main_default

python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s cc --log-level info -a main_BugFix -p
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s ws --log-level info -a main_BugFix -p
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix -p  -howToBlind '-t -1' --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix -p  -howToBlind '-t -1'
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix -p
```

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix --allDatacard -AdditionalFitOptions " --freezeParameters allConstrainedNuisances "
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a main_BugFix -AdditionalFitOptions " --freezeParameters allConstrainedNuisances "
```


```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a ANv9
python makeDCsandWSs.py -y 2018 -mi 400 -s cc --log-level info -a ANv9 -p
python makeDCsandWSs.py -y 2018 -mi 400 -s ws --log-level info -a ANv9 -p
python makeDCsandWSs.py -y 2018 -mi 400 -s rc --log-level info -a ANv9 -p -c --allDatacard
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a ANv9
```

```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s ri  --log-level info -a ANv9_DataCardZjetChangedToANv3_FixFastVertical -c -p -ss 1
```

# 02 September 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -s rc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 -setParameterRanges r=0,10 -c -p
```

# 29 August 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s dc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s cc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s ws --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 --allDatacard

# v1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s fs --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 --allDatacard

# v2
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1  --allDatacard -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-2,2:CMS_zz2l2q_sigMELA_merged=-2,2 -c


python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a MAIN_noSmooth --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a MAIN_default --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_default --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_noSmooth --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_Smooth --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_noSmooth_customBins --BinStatUnc 1 --allDatacard
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 --allDatacard

```


```bash
python makeDCsandWSs.py -y 2018 -mi 400 -mf 1000   -s dc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 400 -mf 1000   -s cc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 400 -mf 1000   -s ws --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 --allDatacard
```


# 28 August 2024

```bash
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_MAIN_default/HCG/1000/hzz2l2q_13TeV_xs.txt
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_MAIN_noSmooth/HCG/1000/hzz2l2q_13TeV_xs.txt
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_DEBUG_default/HCG/1000/hzz2l2q_13TeV_xs.txt
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_DEBUG_Smooth/HCG/1000/hzz2l2q_13TeV_xs.txt
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_DEBUG_noSmooth_customBins/HCG/1000/hzz2l2q_13TeV_xs.txt
/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool/datacards_HIG_23_001/cards_2018_DEBUG_noSmooth_customBin_errors/HCG/1000/hzz2l2q_13TeV_xs.txt



ls datacards_HIG_23_001/cards_2018_MAIN_default/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_MAIN_noSmooth/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_DEBUG_default/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_DEBUG_noSmooth/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_DEBUG_Smooth/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_DEBUG_noSmooth_customBins/HCG/1000/hzz2l2q_13TeV_xs.txt
ls datacards_HIG_23_001/cards_2018_DEBUG_noSmooth_customBin_errors/HCG/1000/hzz2l2q_13TeV_xs.txt
```

# 27 August 2024

```bash
# Main Default
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s dc --log-level info -a MAIN_default
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s cc --log-level info -a MAIN_default
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s ws --log-level info -a MAIN_default

python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a MAIN_default
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a MAIN_default -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a MAIN_default -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a MAIN_default -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a MAIN_default

# Main Without Smooth
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s dc --log-level info -a MAIN_noSmooth
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s cc --log-level info -a MAIN_noSmooth
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s ws --log-level info -a MAIN_noSmooth

python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a MAIN_noSmooth
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a MAIN_noSmooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a MAIN_noSmooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a MAIN_noSmooth -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a MAIN_noSmooth

# Main: After bug fix in FastVerticalInterpHistPdf (Without Smooth)
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a MAIN_noSmooth_BugFix
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a MAIN_noSmooth_BugFix -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a MAIN_noSmooth_BugFix -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a MAIN_noSmooth_BugFix -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a MAIN_noSmooth_BugFix


python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s dc --log-level info -a MAIN_noSmooth_BugFix
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a MAIN_noSmooth_BugFix --allDatacard  -AdditionalFitOptions " --freezeParameters allConstrainedNuisances "


# debug_stat_Unc Default (Without Smooth)
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a DEBUG_default
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a DEBUG_default -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a DEBUG_default -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a DEBUG_default -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a DEBUG_default

# debug_stat_Unc Default (Without Smooth)
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a DEBUG_noSmooth
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a DEBUG_noSmooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a DEBUG_noSmooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a DEBUG_noSmooth -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a DEBUG_noSmooth

# debug_stat_Unc With Smooth : **Running**
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a DEBUG_Smooth
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a DEBUG_Smooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a DEBUG_Smooth -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a DEBUG_Smooth -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a DEBUG_Smooth


# debug_stat_Unc : no Smooth + Custom Bins
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a DEBUG_noSmooth_customBins
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a DEBUG_noSmooth_customBins -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a DEBUG_noSmooth_customBins -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a DEBUG_noSmooth_customBins -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a DEBUG_noSmooth_customBins

# debug_stat_Unc : no Smooth + Custom Bins + BinErrors
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 400   -s cc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 -p
python makeDCsandWSs.py -y 2018 -mi 400   -s ws --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 -p
python makeDCsandWSs.py -y 2018 -mi 400   -s rc --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1 -p -c
python makeDCsandWSs.py -y 2018 -mi 400   -s plot --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s fs --log-level info -a DEBUG_noSmooth_customBin_errors --BinStatUnc 1
```

# 27 August 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s dc --log-level info -a test_27Aug --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s cc --log-level info -a test_27Aug --BinStatUnc 0 -p
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s ws --log-level info -a test_27Aug --BinStatUnc 0 -p
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s rc --log-level info -a test_27Aug --BinStatUnc 0 -p
```

## 14 August 2024

```bash
python makeDCsandWSs.py -y 2018 -mi 400   -s dc --log-level info -a test_BinStats --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050   -s ws --log-level info -a test_BinStats --BinStatUnc 0 -p
```

```bash
python makeDCsandWSs.py -y 2018 -mi 900 -mf 950  -s dc --log-level info -a test_BinStats --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 900 -mf 950  -s cc --log-level info -a test_BinStats --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 900 -mf 950  -s ws --log-level info -a test_BinStats --BinStatUnc 0

python makeDCsandWSs.py -y 2018 -mi 900 -mf 950  -s rc --log-level info -a test_BinStats --BinStatUnc 0  -howToBlind '-t -1' -setParameterRanges r=0,5:CMS_Vtagging=-2,2:CMS_eff_e=-2,2:CMS_eff_m=-2,2  -signalStrength 1 --allDatacard
```
