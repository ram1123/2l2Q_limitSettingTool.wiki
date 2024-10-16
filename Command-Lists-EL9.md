# General Info

# Path

```bash
cd /afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool
```

# Command Lists

## 16 October 2024

python makeDCsandWSs.py -y 2018 -mi 400 --log-level info -a DevUpdateSysFromJialin_Oct16 -s rc -setParameterRanges r=0,20  -c -p

dev/CustomBinsOnly
python makeDCsandWSs.py -y 2018 -mi 400 --log-level info -a MainBr_CustomBinsOnly_Oct16 -s rc -c -p -setParameterRanges r=0,20
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a MainBr_NOCustomBins_Oct16 -s rc -setParameterRanges r=0,20  -c -p

root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"MainBr_CustomBinsOnly_Oct16\"\)
root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"MainBr_NOCustomBins_Oct16\"\)


```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a MainBr_TempOct16 -s dc --log-level debug
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a MainBr_TempOct16 -s ws --allDatacard
root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"MainBr_TempOct16\"\)


python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a DevUpdateSysFromJialin_Oct16 -s dc  --log-level debug
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a DevUpdateSysFromJialin_Oct16 -s ws --allDatacard
root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"DevUpdateSysFromJialin_Oct16\"\)
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a DevUpdateSysFromJialin_Oct16 -s plot
```


ProcessNormalization::n_exp_binMerged_mumuqq_Merged_mumuqq_Merged_untagged_proc_bkg_vz[ thetaList=(CMS_eff_m,QCDscale_vz,lumi_13TeV_2018,lumi_13TeV_correlated_16_17_18,lumi_13TeV_correlated_17_18,pdf_qqbar) asymmThetaList=(CMS_Vtagging,CMS_scale_J_Abs,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1,CMS_scale_J_BBEC1_2018,CMS_scale_J_FlavQCD,CMS_scale_J_RelBal,CMS_scale_J_RelSample_2018) otherFactorList=() ] = 241.781

ProcessNormalization::n_exp_binMerged_mumuqq_Merged_mumuqq_Merged_untagged_proc_bkg_vz[ thetaList=(QCDscale_vz,lumi_13TeV_2018,lumi_13TeV_correlated_16_17_18,lumi_13TeV_correlated_17_18,pdf_qqbar,CMS_eff_m) asymmThetaList=(CMS_Vtagging,CMS_scale_J_Abs,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1,CMS_scale_J_BBEC1_2018,CMS_scale_J_FlavQCD,CMS_scale_J_RelBal,CMS_scale_J_RelSample_2018) otherFactorList=() ] = 511.966


## 16 October 2024


```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a TempOct16 -s dc
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a TempOct16 -s cc
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a TempOct16 -s ws
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 --log-level info -a TempOct16 -s rc

root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"TempOct16\"\)


root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"Temp\"\)
root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"TempBin\"\)
root -l -b -q scripts/PrintWorkspaceToTextFile.C\(\"NewDefault_09Oct2024\"\)
```

## 09 October 2024

```bash
git checkout debug_stat_Unc -- makeDCsandWSs.py
git checkout debug_stat_Unc -- datacardClass.py
git checkout debug_stat_Unc -- systematicsClass.py
git checkout debug_stat_Unc -- inputReader.py
git checkout debug_stat_Unc -- HM_inputs_2018UL
git checkout debug_stat_Unc -- HM_inputs_2017UL
git checkout debug_stat_Unc -- HM_inputs_2016UL
git checkout debug_stat_Unc -- Resolution
git checkout debug_stat_Unc -- SigEff
git checkout debug_stat_Unc -- templates1D
git checkout debug_stat_Unc -- templates2D


python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a NewDefault_09Oct2024
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s ws --log-level info -a NewDefault_09Oct2024

python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s dc --log-level info -a Temp --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s cc --log-level info -a Temp --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s ws --log-level info -a Temp --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a Temp --BinStatUnc 0


python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s dc --log-level info -a TempBin --BinStatUnc 1

```


# 08 September 2024
## Debugging

```bash
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s dc --log-level info -a debug_stat_Unc_RemoveZjetMC
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s all --log-level info -a debug_stat_Unc_RemoveZjetMC
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a debug_stat_Unc_RemoveZjetMC  # Fit failed
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a debug_stat_Unc_RemoveZjetMC -setParameterRanges r=0,10   # Fit failed
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s fs --log-level info -a debug_stat_Unc_RemoveZjetMC -setParameterRanges r=0,10

# Trial 2
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s dc --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s all --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s plot --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0  # Fit failed
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s rc --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0 -setParameterRanges r=0,10   # Fit failed
python makeDCsandWSs.py -y 2018 -mi 1000 -mf 1050 -s fs --log-level info -a debug_stat_Unc_RemoveZjetMC --BinStatUnc 0 -setParameterRanges r=0,10


root -l -b datacards_HIG_23_001/cards_2018_main_default_bugFix_noSmooth/HCG/1000/hzz2l2q_13TeV_xs.root
root -l -b datacards_HIG_23_001/cards_2018_debug_stat_Unc_RemoveZjetMC/HCG/1000/hzz2l2q_13TeV_xs.root

vimdiff cards_2018_main_default_bugFix_noSmooth.txt cards_2018_debug_stat_Unc_RemoveZjetMC.txt

code -d datacards_HIG_23_001/cards_2018_main_default_bugFix_noSmooth/HCG/1000/hzz2l2q_13TeV_xs.txt  datacards_HIG_23_001/cards_2018_debug_stat_Unc_RemoveZjetMC/HCG/1000/hzz2l2q_13TeV_xs.txt
```

## Running

```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a debug_stat_Unc
python makeDCsandWSs.py -y 2018 -mi 400 -s all --log-level info -a debug_stat_Unc -p -c
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a debug_stat_Unc

python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 1
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 2
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 3
```

```bash
python makeDCsandWSs.py -y 2018 -mi 400 -s dc --log-level info -a debug_stat_Unc
python makeDCsandWSs.py -y 2018 -mi 400 -s all --log-level info -a debug_stat_Unc -p -c
python makeDCsandWSs.py -y 2018 -mi 400 -s plot --log-level info -a debug_stat_Unc

python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 1
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 2
python makeDCsandWSs.py -y 2018 -mi 400 -s ri --log-level info -a debug_stat_Unc -p -c -ss 3
```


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
