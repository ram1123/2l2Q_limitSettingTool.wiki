```bash
COMMAND: text2workspace.py hzz2l2q_mumuqq_Merged_b_tagged_13TeV.txt -m 1000 -o hzz2l2q_mumuqq_Merged_b_tagged_13TeV.root

Traceback (most recent call last):
  File "/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/bin/slc7_amd64_gcc900/text2workspace.py", line 104, in <module>
    MB.doModel(justCheckPhysicsModel=options.justCheckPhysicsModel)
  File "/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/python/HiggsAnalysis/CombinedLimit/ModelTools.py", line 194, in doModel
    self.doIndividualModels()
  File "/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/python/HiggsAnalysis/CombinedLimit/ShapeTools.py", line 132, in doIndividualModels
    self.getPdf(b, p),
  File "/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/python/HiggsAnalysis/CombinedLimit/ShapeTools.py", line 891, in getPdf
    shapeUp = self.getShape(channel, process, systShapeName + "Up")
  File "/afs/cern.ch/work/r/rasharma/h2l2Q/EL7_Container/Limit_Extraction_FW/CMSSW_11_3_4/python/HiggsAnalysis/CombinedLimit/ShapeTools.py", line 705, in getShape
    raise RuntimeError("Cannot find systematic " + syst + " for process '%s', channel '%s'" % (process, channel))
RuntimeError: Cannot find systematic vz_untagged_PdfUp for process 'bkg_vz', channel 'mumuqq_Merged_b_tagged'
```


```
Singularity> root -l -b hzz2l2q_mumuqq_Merged_b_tagged_13TeV.input.root
w->root [0]
Attaching file hzz2l2q_mumuqq_Merged_b_tagged_13TeV.input.root as _file0...
Pri(TFile *) 0x4adb850
root [1] w->Print()

RooWorkspace(w) workspace contents

variables
---------
(BR,CMS_scale_J_Abs,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1,CMS_scale_J_BBEC1_2018,CMS_scale_J_EC2,CMS_scale_J_EC2_2018,CMS_scale_J_FlavQCD,CMS_scale_J_HF,CMS_scale_J_HF_2018,CMS_scale_J_RelBal,CMS_scale_J_RelSample_2018,CMS_zz2l2q_bkgMELA_merged,CMS_zz2l2q_mean_m_sig,CMS_zz2l2q_sigMELA_merged,CMS_zz2l2q_sigma_m_sig,CMS_zz2lJ_mean_J_sig,CMS_zz2lJ_sigma_J_sig,Dspin0,LUMI_13_2018,MH,a1_VBF_mumuqq_Merged_2018,a1_ggH_mumuqq_Merged_2018,a2_VBF_mumuqq_Merged_2018,a2_ggH_mumuqq_Merged_2018,bias_VBF_mumuqq_Merged,bias_ggH_mumuqq_Merged,frac_VBF,mean_J_err,mean_m_err,n1_VBF_mumuqq_Merged_2018,n1_ggH_mumuqq_Merged_2018,n2_VBF_mumuqq_Merged_2018,n2_ggH_mumuqq_Merged_2018,sigma_J_err,sigma_VBF_mumuqq_Merged,sigma_ggH_mumuqq_Merged,sigma_m_err,zz2lJ_mass)

p.d.f.s
-------
FastVerticalInterpHistPdf2D::bkgTemplateMorphPdf_ttbar_merged_2018[ funcList=(zjetsTemplatePdf_DY_merged_2018,zjetsTemplatePdf_DY_merged_Up_2018,zjetsTemplatePdf_DY_merged_Down_2018) coefList=(CMS_zz2l2q_bkgMELA_merged) x=zz2lJ_mass y=Dspin0 ] = 0.483972
FastVerticalInterpHistPdf2D::bkgTemplateMorphPdf_vz_merged_2018[ funcList=(zjetsTemplatePdf_DY_merged_2018,zjetsTemplatePdf_DY_merged_Up_2018,zjetsTemplatePdf_DY_merged_Down_2018) coefList=(CMS_zz2l2q_bkgMELA_merged) x=zz2lJ_mass y=Dspin0 ] = 0.483972
FastVerticalInterpHistPdf2D::bkgTemplateMorphPdf_zjets_merged_2018[ funcList=(zjetsTemplatePdf_DY_merged_2018,zjetsTemplatePdf_DY_merged_Up_2018,zjetsTemplatePdf_DY_merged_Down_2018) coefList=(CMS_zz2l2q_bkgMELA_merged) x=zz2lJ_mass y=Dspin0 ] = 0.483972
RooProdPdf::bkg_ttbar[ ttbar_mumuqq_Merged_b_tagged_2018Pdf * bkgTemplateMorphPdf_ttbar_merged_2018(Dspin0) ] = 1.29979e-05
RooProdPdf::bkg_vz[ vz_mumuqq_Merged_b_tagged_2018Pdf * bkgTemplateMorphPdf_vz_merged_2018(Dspin0) ] = 0.00339894
RooProdPdf::bkg_zjets[ zjet_mumuqq_Merged_b_tagged_2018Pdf * bkgTemplateMorphPdf_zjets_merged_2018(Dspin0) ] = 0
RooProdPdf::ggH_hzz[ signalCB_ggH_mumuqq_Merged * sigTemplateMorphPdf_ggH_sig_merged_2018(Dspin0) ] = 9.75039e-07
RooProdPdf::qqH_hzz[ signalCB_VBF_mumuqq_Merged * sigTemplateMorphPdf_VBF_sig_merged_2018(Dspin0) ] = 9.75039e-07
FastVerticalInterpHistPdf2D::sigTemplateMorphPdf_VBF_sig_merged_2018[ funcList=(sigTemplatePdf_VBF_sig_merged_2018,sigTemplatePdf_VBF_sig_merged_Up_2018,sigTemplatePdf_VBF_sig_merged_Down_2018) coefList=(CMS_zz2l2q_sigMELA_merged) x=zz2lJ_mass y=Dspin0 ] = 0.431061
FastVerticalInterpHistPdf2D::sigTemplateMorphPdf_ggH_sig_merged_2018[ funcList=(sigTemplatePdf_ggH_sig_merged_2018,sigTemplatePdf_ggH_sig_merged_Up_2018,sigTemplatePdf_ggH_sig_merged_Down_2018) coefList=(CMS_zz2l2q_sigMELA_merged) x=zz2lJ_mass y=Dspin0 ] = 0.431061
RooHistPdf::sigTemplatePdf_VBF_sig_merged_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000285664
RooHistPdf::sigTemplatePdf_VBF_sig_merged_Down_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000306305
RooHistPdf::sigTemplatePdf_VBF_sig_merged_Up_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000306305
RooHistPdf::sigTemplatePdf_ggH_sig_merged_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000285664
RooHistPdf::sigTemplatePdf_ggH_sig_merged_Down_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000306305
RooHistPdf::sigTemplatePdf_ggH_sig_merged_Up_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000306305
RooDoubleCB::signalCB_VBF_mumuqq_Merged[ x=zz2lJ_mass xp=NULL mean=rfv_mean_VBF_mumuqq_Merged width=rfv_sigma_VBF_mumuqq_Merged alpha1=a1_VBF_mumuqq_Merged_2018 n1=n1_VBF_mumuqq_Merged_2018 alpha2=a2_VBF_mumuqq_Merged_2018 n2=n2_VBF_mumuqq_Merged_2018 x=zz2lJ_mass xp=NULL mean=rfv_mean_VBF_mumuqq_Merged width=rfv_sigma_VBF_mumuqq_Merged alpha1=a1_VBF_mumuqq_Merged_2018 n1=n1_VBF_mumuqq_Merged_2018 alpha2=a2_VBF_mumuqq_Merged_2018 n2=n2_VBF_mumuqq_Merged_2018 ] = 2.26195e-06
RooDoubleCB::signalCB_ggH_mumuqq_Merged[ x=zz2lJ_mass xp=NULL mean=rfv_mean_ggH_mumuqq_Merged width=rfv_sigma_ggH_mumuqq_Merged alpha1=a1_ggH_mumuqq_Merged_2018 n1=n1_ggH_mumuqq_Merged_2018 alpha2=a2_ggH_mumuqq_Merged_2018 n2=n2_ggH_mumuqq_Merged_2018 x=zz2lJ_mass xp=NULL mean=rfv_mean_ggH_mumuqq_Merged width=rfv_sigma_ggH_mumuqq_Merged alpha1=a1_ggH_mumuqq_Merged_2018 n1=n1_ggH_mumuqq_Merged_2018 alpha2=a2_ggH_mumuqq_Merged_2018 n2=n2_ggH_mumuqq_Merged_2018 ] = 2.26195e-06
RooHistPdf::ttbar_btagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::ttbar_btagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::ttbar_mumuqq_Merged_b_tagged_2018Pdf[ pdfObs=(zz2lJ_mass) ] = 2.68567e-05
RooHistPdf::ttbar_untagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 7.52389e-06
RooHistPdf::ttbar_untagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 4.38525e-05
RooHistPdf::ttbar_vbftagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::ttbar_vbftagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::vz_btagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::vz_btagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 0.000678479
RooHistPdf::vz_mumuqq_Merged_b_tagged_2018Pdf[ pdfObs=(zz2lJ_mass) ] = 0.007023
RooHistPdf::vz_untagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0.000188115
RooHistPdf::vz_untagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 0.00357726
RooHistPdf::vz_vbftagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::vz_vbftagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::zjet_btagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::zjet_btagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::zjet_mumuqq_Merged_b_tagged_2018Pdf[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::zjet_untagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::zjet_untagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::zjet_vbftagged_PdfDown[ pdfObs=(zz2lJ_mass) ] = 0
RooHistPdf::zjet_vbftagged_PdfUp[ pdfObs=(zz2lJ_mass) ] = 2.002e-05
RooHistPdf::zjetsTemplatePdf_DY_merged_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000186355
RooHistPdf::zjetsTemplatePdf_DY_merged_Down_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000186355
RooHistPdf::zjetsTemplatePdf_DY_merged_Up_2018[ pdfObs=(zz2lJ_mass,Dspin0) ] = 0.000186355

functions
--------
RooFormulaVar::bkg_vz_norm[ actualVars=(CMS_scale_J_Abs,CMS_scale_J_BBEC1,CMS_scale_J_EC2,CMS_scale_J_FlavQCD,CMS_scale_J_HF,CMS_scale_J_RelBal,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1_2018,CMS_scale_J_EC2_2018,CMS_scale_J_HF_2018,CMS_scale_J_RelSample_2018) formula="(1+0.2*x[0])*(1-0.1*(x[0]+x[1]+x[2]+x[3]+x[4]+x[5]+x[6]+x[7]+x[8]+x[9]+x[10])*0.0543947929625)" ] = 1
RooFormulaVar::frac_ggH[ actualVars=(frac_VBF) formula="(1-x[0])" ] = 0.264552
RooFormulaVar::ggH_hzz_norm[ actualVars=(CMS_scale_J_Abs,CMS_scale_J_BBEC1,CMS_scale_J_EC2,CMS_scale_J_FlavQCD,CMS_scale_J_HF,CMS_scale_J_RelBal,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1_2018,CMS_scale_J_EC2_2018,CMS_scale_J_HF_2018,CMS_scale_J_RelSample_2018,LUMI_13_2018,frac_ggH,BR) formula="(1+0.08*x[0])*(1-0.1*(x[0]+x[1]+x[2]+x[3]+x[4]+x[5]+x[6]+x[7]+x[8]+x[9]+x[10])*0.0586781578249)*x[11]*x[12]*x[13]" ] = 1489.96
RooFormulaVar::mean_VBF_mumuqq_Merged[ actualVars=(MH,bias_VBF_mumuqq_Merged) formula="x[0]+x[1]" ] = 1007.3
RooFormulaVar::mean_err_mumuqq_Merged[ actualVars=(MH,CMS_zz2l2q_mean_m_sig,CMS_zz2lJ_mean_J_sig,mean_m_err,mean_J_err) formula="(x[0]*x[1]*x[3] + x[0]*x[2]*x[4])/2" ] = 0
RooFormulaVar::mean_ggH_mumuqq_Merged[ actualVars=(MH,bias_ggH_mumuqq_Merged) formula="x[0]+x[1]" ] = 1007.3
RooFormulaVar::qqH_hzz_norm[ actualVars=(CMS_scale_J_Abs,CMS_scale_J_BBEC1,CMS_scale_J_EC2,CMS_scale_J_FlavQCD,CMS_scale_J_HF,CMS_scale_J_RelBal,CMS_scale_J_Abs_2018,CMS_scale_J_BBEC1_2018,CMS_scale_J_EC2_2018,CMS_scale_J_HF_2018,CMS_scale_J_RelSample_2018,LUMI_13_2018,frac_VBF,BR) formula="(1+0.07*x[0])*(1-0.05*(x[0]+x[1]+x[2]+x[3]+x[4]+x[5]+x[6]+x[7]+x[8]+x[9]+x[10])*0.735447867657)*x[11]*x[12]*x[13]" ] = 4142.06
RooFormulaVar::rfv_mean_VBF_mumuqq_Merged[ actualVars=(mean_VBF_mumuqq_Merged,mean_err_mumuqq_Merged) formula="x[0]+x[1]" ] = 1007.3
RooFormulaVar::rfv_mean_ggH_mumuqq_Merged[ actualVars=(mean_ggH_mumuqq_Merged,mean_err_mumuqq_Merged) formula="x[0]+x[1]" ] = 1007.3
RooFormulaVar::rfv_sigma_VBF_mumuqq_Merged[ actualVars=(sigma_VBF_mumuqq_Merged,sigma_SF_mumuqq_Merged) formula="x[0]*x[1]" ] = 31.1956
RooFormulaVar::rfv_sigma_ggH_mumuqq_Merged[ actualVars=(sigma_ggH_mumuqq_Merged,sigma_SF_mumuqq_Merged) formula="x[0]*x[1]" ] = 31.1956
RooFormulaVar::sigma_SF_mumuqq_Merged[ actualVars=(CMS_zz2l2q_sigma_m_sig,CMS_zz2lJ_sigma_J_sig,sigma_m_err,sigma_J_err) formula="TMath::Sqrt((1+0.05*x[0]*x[2])*(1+x[1]*x[3]))" ] = 1

datasets
--------
RooDataSet::data_obs(zz2lJ_mass,Dspin0)

embedded datasets (in pdfs and functions)
-----------------------------------------
RooDataHist::vz_untagged_template_up(zz2lJ_mass)
RooDataHist::vz_untagged_template_down(zz2lJ_mass)
RooDataHist::vz_vbftagged_template_up(zz2lJ_mass)
RooDataHist::vz_vbftagged_template_down(zz2lJ_mass)
RooDataHist::vz_btagged_template_up(zz2lJ_mass)
RooDataHist::vz_btagged_template_down(zz2lJ_mass)
RooDataHist::zjet_untagged_template_up(zz2lJ_mass)
RooDataHist::zjet_untagged_template_down(zz2lJ_mass)
RooDataHist::zjet_vbftagged_template_up(zz2lJ_mass)
RooDataHist::zjet_vbftagged_template_down(zz2lJ_mass)
RooDataHist::zjet_btagged_template_up(zz2lJ_mass)
RooDataHist::zjet_btagged_template_down(zz2lJ_mass)
RooDataHist::ttbar_untagged_template_up(zz2lJ_mass)
RooDataHist::ttbar_untagged_template_down(zz2lJ_mass)
RooDataHist::ttbar_vbftagged_template_up(zz2lJ_mass)
RooDataHist::ttbar_vbftagged_template_down(zz2lJ_mass)
RooDataHist::ttbar_btagged_template_up(zz2lJ_mass)
RooDataHist::ttbar_btagged_template_down(zz2lJ_mass)
RooDataHist::sigTempDataHist_sig_merged_2018(zz2lJ_mass,Dspin0)
RooDataHist::sigTempDataHist_sig_merged_Up_2018(zz2lJ_mass,Dspin0)
RooDataHist::sigTempDataHist_sig_merged_Down_2018(zz2lJ_mass,Dspin0)
RooDataHist::vz_mumuqq_Merged_b_tagged_2018(zz2lJ_mass)
RooDataHist::zjetsTempDataHist_DY_merged_2018(zz2lJ_mass,Dspin0)
RooDataHist::zjetsTempDataHist_DY_merged_Up_2018(zz2lJ_mass,Dspin0)
RooDataHist::zjetsTempDataHist_DY_merged_Down_2018(zz2lJ_mass,Dspin0)
RooDataHist::ttbar_mumuqq_Merged_b_tagged_2018(zz2lJ_mass)
RooDataHist::zjet_mumuqq_Merged_b_tagged_2018(zz2lJ_mass)

root [2]
```
