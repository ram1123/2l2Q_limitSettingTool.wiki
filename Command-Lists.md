# General

```bash
cd /afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool
# To switch to container of el7
cmssw-el7
cmsenv
```

# 12 June 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s dc --log-level info -a debug_stat_UncDefault -sanityCheck --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s cc --log-level info -a debug_stat_UncDefault --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s rc --log-level info -a debug_stat_UncDefault --allDatacard --BinStatUnc 0 -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-2,2:CMS_zz2l2q_sigMELA_merged=-2,2 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 "
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s fs --log-level info -a debug_stat_Unc --BinStatUnc 0  -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-2,2:CMS_zz2l2q_sigMELA_merged=-2,2 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 "
```

# 11 June 2024

## Create new PR and merge it


```bash
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s dc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s all --log-level info -a newDefaultDataCard -sanityCheck --allDatacard

python makeDCsandWSs.py -y 2018 -f -1 -mi 500 -mf 550  -s dc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 500 -mf 550  -s cc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 500 -mf 550  -s rc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard

python makeDCsandWSs.py -y 2018 -f -1 -mi 3000 -mf 3050  -s dc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 3000 -mf 3050  -s cc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 3000 -mf 3050  -s rc --log-level info -a newDefaultDataCard -sanityCheck --allDatacard  -setParameterRanges r=-1,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:BTAG_resolved=-10,10:BTAG_merged=-5,5 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 "
```


```bash
# python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s dc --log-level error -a improved  --allDatacard
# python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s cc --log-level error -a improved  --allDatacard
# python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s rc --log-level error -a improved  --allDatacard

python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s dc --log-level error -a mainBranch  --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s cc --log-level error -a mainBranch  --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s rc --log-level error -a mainBranch  --allDatacard

python makeDCsandWSs.py -y 2018 -f -1 -mi 500 -mf 550  -s dc --log-level error -a mainBranch  --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 500 -mf 550  -s all --log-level info -a mainBranch  --allDatacard

python makeDCsandWSs.py -y 2018 -f -1 -mi 3000 -mf 3050  -s dc --log-level error -a mainBranch  --allDatacard
python makeDCsandWSs.py -y 2018 -f -1 -mi 3000 -mf 3050  -s rc --log-level error -a mainBranch  --allDatacard  -setParameterRanges r=-1,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:BTAG_resolved=-10,10:BTAG_merged=-5,5 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 "

```

# 11 June 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1 -mi 1000 -mf 1050  -s rc --log-level info -a UniformBins -sanityCheck --allDatacard -setParameterRanges r=0,20:CMS_scale_J_Abs_2018=-2,2:CMS_zz2l2q_sigMELA_merged=-2,2:CMS_zz2lJ_sigma_J_sig=-2,2:CMS_zz2lJ_mean_J_sig=-2,2:CMS_zz2l2q_sigma_j_sig=-2,2:CMS_zz2l2q_mean_m_sig=-2,2:CMS_zz2l2q_mean_e_sig=-2,2:frac_VBF=0,1 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10  --cminDefaultMinimizerTolerance 0.001  --X-rtd FAST_VERTICAL_MORPH -t -1 --cminDefaultMinimizerStrategy 0 "
```

# 29 May 2024

### Command for rebin 1D templates

```bash
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,20 -s dc --allDatacard --log-level info -a Rebin1D_NoStat --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,20 -s all --allDatacard --log-level info -a Rebin1D_NoStat --BinStatUnc 0

python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,10 -s dc --allDatacard --log-level info -a Rebin1D_WithStat --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,10 -s all --allDatacard --log-level info -a Rebin1D_WithStat --BinStatUnc 1

python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s fd --allDatacard --log-level info -a Rebin1D_WithStat --BinStatUnc 1 -setParameterRanges r=-20,20:CMS_scale_J_Abs_2018=-2,2:CMS_zz2l2q_sigMELA_merged=-2,2:CMS_zz2lJ_sigma_J_sig=-2,2:CMS_zz2lJ_mean_J_sig=-2,2:CMS_zz2l2q_sigma_j_sig=-2,2:CMS_zz2l2q_mean_m_sig=-2,2:CMS_zz2l2q_mean_e_sig=-2,2:frac_VBF=0,1 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10  --cminDefaultMinimizerTolerance 0.001  --X-rtd FAST_VERTICAL_MORPH -t -1 --cminDefaultMinimizerStrategy 0 " -combineVerbose 2
```

### Investigating the smoothness

```bash
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s dc --log-level error -a new_smooth
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s dc --log-level error -a new_smooth -sanityCheck
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s dc --log-level error -a new_smooth_rebin -sanityCheck

python check_stat_nuisance_add.py

python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,20 -s dc --allDatacard --log-level info -a NoStat --BinStatUnc 0
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,20 -s all --allDatacard --log-level info -a NoStat --BinStatUnc 0

python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,10 -s dc --allDatacard --log-level info -a WithStat --BinStatUnc 1 -sanityCheck
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,10 -s ws --allDatacard --log-level info -a WithStat --BinStatUnc 1
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -setParameterRanges r=0,10 -s all --allDatacard --log-level info -a WithStat --BinStatUnc 1


python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s fs --allDatacard --log-level info -a NoStat --BinStatUnc 0 -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10  --cminDefaultMinimizerTolerance 0.001  --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 1
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s fs --allDatacard --log-level info -a WithStat --BinStatUnc 1 -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10  --cminDefaultMinimizerTolerance 0.001  --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 1

```


# 25 May 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1 -s dc --log-level error

# For local run
python makeDCsandWSs.py -y 2018 -f -1 -s all -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1  -mi 400 -mf 3050 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001   --X-rtd FAST_VERTICAL_MORPH" --signalStrength 1 -mi 1000 -mf 1050


# For condor
python makeDCsandWSs.py -y 2018 -f -1 -s all -c -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1  -mi 400 -mf 3050 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001   --X-rtd FAST_VERTICAL_MORPH"


# remove mean and sigma from below command
python makeDCsandWSs.py -y 2018 -s ri -ss 1 -c -p -setParameterRanges r=-200,200:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:frac_VBF=0,1: -mi 400 -mf 3050 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001 --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 0
python makeDCsandWSs.py -y 2018 -s ri -ss 1 -c -p -setParameterRanges r=-200,200:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:frac_VBF=0,1: -mi 400 -mf 3050 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001 --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 1
```

# 24 May 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1  -mi 1000 -mf 1050 -s dc --log-level error -a new_el7
python makeDCsandWSs.py -y 2018 -f -1 -setParameterRanges r=-1,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:BTAG_resolved=-10,10:BTAG_merged=-5,5 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 " -mi 1000 -mf 1050 --allDatacard -s rc --log-level error -a new_el7
```
