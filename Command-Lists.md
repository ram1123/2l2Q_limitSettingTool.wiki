# General

```bash
cd /afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/src/2l2Q_limitSettingTool
# To switch to container of el7
cmssw-el7
cmsenv
```

# 25 May 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1 -s dc --log-level error

# For local run
python makeDCsandWSs.py -y 2018 -f -1 -s all -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1  -mi 400 -mf 3050 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001   --X-rtd FAST_VERTICAL_MORPH" --signalStrength 1 -mi 1000 -mf 1050


# For condor
python makeDCsandWSs.py -y 2018 -f -1 -s all -c -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:frac_VBF=0,1  -mi 400 -mf 3050 -AdditionalFitOptions " --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001   --X-rtd FAST_VERTICAL_MORPH"


# remove mean and sigma from below command
python makeDCsandWSs.py -y 2018 -s ri -ss 1 -c -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:BTAG_resolved=-20,20:frac_VBF=0,1:BTAG_merged=-20,20 -mi 400 -mf 3050 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001 --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 1
python makeDCsandWSs.py -y 2018 -s ri -ss 1 -c -p -setParameterRanges r=0,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:CMS_zz2lJ_sigma_J_sig=-10,10:CMS_zz2lJ_mean_J_sig=-10,10:CMS_zz2l2q_sigma_j_sig=-10,10:CMS_zz2l2q_mean_m_sig=-10,10:CMS_zz2l2q_mean_e_sig=-10,10:BTAG_resolved=-20,20:frac_VBF=0,1:BTAG_merged=-20,20 -mi 400 -mf 3050 -AdditionalFitOptions "--setRobustFitStrategy 0 --cminFallbackAlgo Minuit,1:10 --cminDefaultMinimizerTolerance 0.001 --setRobustFitTolerance 0.001 --X-rtd FAST_VERTICAL_MORPH" -signalStrength 0

```

# 24 May 2024

```bash
python makeDCsandWSs.py -y 2018 -f -1 -setParameterRanges r=-1,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:BTAG_resolved=-10,10:BTAG_merged=-5,5 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 " -mi 1000 -mf 1050 --allDatacard -s dc --log-level debug -a new
python makeDCsandWSs.py -y 2018 -f -1 -setParameterRanges r=-1,2:CMS_scale_J_Abs_2018=-10,10:CMS_zz2l2q_sigMELA_merged=-10,10:BTAG_resolved=-10,10:BTAG_merged=-5,5 -AdditionalFitOptions " --rAbsAcc 0 --rRelAcc 0.0005 " -mi 1000 -mf 1050 --allDatacard -s all --log-level error -a new
```
