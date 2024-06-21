# Summary of Signal Modeling and RooProdPdf Usage in DatacardClass

The `datacardClass` and `systematicsClass` in this code is responsible for creating datacards and workspaces used in high mass search analysis ($X\rightarrow ZZ \rightarrow 2l2q$), particularly for modeling the signal and background processes. This class integrates various components, such as histograms, probability density functions (PDFs), and systematic uncertainties, into a comprehensive framework for statistical analysis.

## Signal  and Background Modeling (Parameterization)

The final mass parameterization, for the narrow width approximation, is built from efficiency, resolution, and a 2D conditional template:

```math
P(m_{2l2q}, \mathcal{D}_{bkg}^{kin}) = \epsilon(m_{2l2q}^{gen}) \times \mathcal{R}(m_{2l2q} | m_{2l2q}^{gen}) \times \mathcal{D}_{bkg}^{kin}(m_{2l2q})
```

- **Efficiency and resolution** are obtained from full simulation.
- The **2D conditional** is built from $M_{2l2q}$ and $\mathcal{D}_{Zjj}$.

### Implementation in `datacardClass`

#### Method: `getRooProdPDFofMorphedSignal`

This method combines the PDF for the mass distribution with the PDF for the discriminant variable using `RooProdPdf`.

```python
def getRooProdPDFofMorphedSignal(self, TString_sig, templateSigName):
    # Load and prepare signal templates

    sample_list = ["ggH", "VBF"]
    for sample in sample_list:
        if sample == "ggH":
            tag_temp = "ggH"
        elif sample == "VBF":
            tag_temp = "qqH"

        TemplateName = "sigTemplateMorphPdf_" + sample + "_" + TString_sig + "_" + str(self.year)
        name = "sigCB2d_{}_{}".format(tag_temp, self.year)

        self.rooProdPdf[name] = ROOT.RooProdPdf(
            name,
            name,
            ROOT.RooArgSet(self.signalCBs["signalCB_{}_{}".format(sample, self.channel)]),
            ROOT.RooFit.Conditional(
                ROOT.RooArgSet(self.rooVars[TemplateName]),
                ROOT.RooArgSet(self.rooVars["D"]),
            ),
        )

        # Import the combined PDF into the workspace
        getattr(self.workspace, "import")(self.rooProdPdf[name], ROOT.RooFit.RecycleConflictNodes())
```

- **Inputs**:
  - `self.signalCBs["signalCB_{}_{}".format(sample, self.channel)]`: The `CrystalBall Function` representing the resolution of the mass distribution for the signal process.
  - `self.rooVars[TemplateName]`: Represents the PDF for the morphed signal, which is built using `FastVerticalInterpHistPdf2D`. This PDF takes into account the variations and interpolates between different shapes to provide a smooth signal shape.
  - `ROOT.RooFit.Conditional`: Specifies that the discriminant variable `D` is conditioned on the mass variable.

#### Detailed Explanation of `self.rooVars[TemplateName]` and `FastVerticalInterpHistPdf2D`

##### `self.rooVars[TemplateName]`

`self.rooVars[TemplateName]` is a `FastVerticalInterpHistPdf2D` object. It represents the probability density function (PDF) for the morphed signal. This PDF is built by interpolating between different signal shape templates, which are varied according to systematic uncertainties.

##### `FastVerticalInterpHistPdf2D`

`FastVerticalInterpHistPdf2D` is a class in the added in the HiggsCombine framework that allows for efficient interpolation of histograms. It is particularly useful when we have multiple histograms representing different systematic variations of the same distribution, and we want to create a smooth PDF that interpolates between these histograms.

**Key Features**:
1. **Multi-dimensional Interpolation**: It can handle 2D histograms, making it suitable for cases where the PDF depends on two variables (e.g., mass and discriminant).
2. **Efficient Interpolation**: Uses fast vertical interpolation to combine histograms and create a smooth PDF.
3. **Systematic Variations**: Capable of interpolating between different systematic variations of the same distribution.

**Usage in `datacardClass`**:

In the method `getRooProdPDFofMorphedSignal`, `FastVerticalInterpHistPdf2D` is used to create a smooth PDF for the signal that accounts for systematic variations.

```python
for sample in sample_list:
    if sample == "ggH":
        tag_temp = "ggH"
    elif sample == "VBF":
        tag_temp = "qqH"

    TemplateName = "sigTemplateMorphPdf_" + sample + "_" + TString_sig + "_" + str(self.year)
    self.rooVars[TemplateName] = ROOT.FastVerticalInterpHistPdf2D(
        TemplateName,
        TemplateName,
        self.zz2l2q_mass,
        self.rooVars["D"],
        True,
        self.rooVars["funcList_" + sample],
        self.rooVars["morphVarListSig_" + self.jetType],
        1.0,
        1,
    )
```

- **Inputs**:
  - `TemplateName`: The name of the PDF.
  - `self.zz2l2q_mass`: The mass variable.
  - `self.rooVars["D"]`: The discriminant variable.
  - `self.rooVars["funcList_" + sample]`: A list of histograms for different systematic variations.
  - `self.rooVars["morphVarListSig_" + self.jetType]`: A list of morphing variables representing systematic uncertainties.
  - `1.0, 1`: Smoothing parameters.

This creates a smooth PDF for the signal by interpolating between the histograms in `funcList_ggH` and `funcList_VBF`, using the morphing variables in `morphVarListSig`.


#### Method: `getRooProdPDFofMorphedBackgrounds`

This method combines the background histograms with the PDF for the discriminant variable using `RooProdPdf`.

```python
def getRooProdPDFofMorphedBackgrounds(self):
    background_list = ["vz", "ttbar", "zjets"]
    for process in background_list:
        vzTemplateName = "{}_{}_{}".format(process, self.appendName, self.year)
        vzTemplateMVV = self.background_hists["{}_template".format(process.replace("zjets", "zjet"))]

        self.rooDataHist[vzTemplateName] = ROOT.RooDataHist(
            vzTemplateName.replace("zjets", "zjet"),
            vzTemplateName.replace("zjets", "zjet"),
            ROOT.RooArgList(self.zz2l2q_mass),
            vzTemplateMVV,
        )

        vzTemplatePdfName = "{}Pdf".format(vzTemplateName.replace("zjets", "zjet"))
        self.rooDataHist[vzTemplatePdfName] = ROOT.RooHistPdf(
            vzTemplatePdfName,
            vzTemplatePdfName,
            ROOT.RooArgSet(self.zz2l2q_mass),
            self.rooDataHist[vzTemplateName],
        )

        TemplateName = "bkgTemplateMorphPdf_{}_{}_{}".format(process, self.jetType, self.year)
        self.rooVars[TemplateName] = ROOT.FastVerticalInterpHistPdf2D(
            TemplateName,
            TemplateName,
            self.zz2l2q_mass,
            self.rooVars["D"],
            True,
            self.rooArgSets["funcList_zjets"],
            self.rooArgSets["morphVarListBkg"],
            1.0,
            1,
        )

        name = "bkg2d_{}_{}".format(process, self.year)
        self.rooProdPdf[name] = ROOT.RooProdPdf(
            name,
            name,
            ROOT.RooArgSet(self.rooDataHist["{}Pdf".format(vzTemplateName.replace("zjets", "zjet"))]),
            ROOT.RooFit.Conditional(
                ROOT.RooArgSet(self.rooVars[
                    "bkgTemplateMorphPdf_{}_{}_{}".format(process, self.jetType, self.year)
                ]),
                ROOT.RooArgSet(self.rooVars["D"]),
            ),
        )

        # Import the combined PDF into the workspace
        getattr(self.workspace, "import")(self.rooProdPdf[name], ROOT.RooFit.RecycleConflictNodes())
```

- **Inputs**:
  - `self.rooDataHist[vzTemplateName]`: Histogram for the background process.
  - `self.rooVars[TemplateName]`: PDF for the discriminant variable `D`.
  - `ROOT.RooFit.Conditional`: Specifies that the discriminant variable `D` is conditioned on the mass variable.

