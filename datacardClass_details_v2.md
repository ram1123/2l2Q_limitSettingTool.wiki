# `DatacardClass` Implementation

## Initialization and Setup

### `__init__(self, year, DEBUG=False)`
- Initializes the class with the given year and debug flag.
- Calls methods to load necessary ROOT libraries and set up initial parameters.
- Initializes various dictionaries to store RooFit objects.

### `setup_parameters(self)`
- Sets up initial parameters like mass range (`low_M`, `high_M`), number of bins, and identifiers for different channels.

### `loadIncludes(self)`
- Loads necessary ROOT libraries and includes paths.

### `open_root_file(self, file_path)`
- Opens a ROOT file and returns the file object.

### `setup_workspace(self)`
- Sets up the RooWorkspace.

### `set_jet_type(self)`
- Sets the jet type based on the channel.

### `setup_observables(self)`
- Sets up the observables for the analysis, including the mass variable (`zz2l2q_mass`).

## Data Handling

### `get_tree_name(self)`
- Returns the tree name based on the channel and category.

### `getData(self)`
- Retrieves data from the ROOT file and returns the `RooDataSet`.

## Signal and Background Shapes

### `getRooProdPDFofMorphedSignal(self, TString_sig, templateSigName)`
- Creates the RooProdPDF of the morphed signal using provided templates.
- Uses FastVerticalInterpHistPdf2D to interpolate between different shapes and provides a smooth signal shape.
- Adds the resulting PDFs to the workspace.

### `get_Zjets_funcList(self)`
- Gets the function list for Zjets background and adds it to the `rooArgSets`.

### `getRooProdPDFofMorphedBackgrounds(self)`
- Creates the RooProdPDF of morphed backgrounds using provided templates.
- Adds the resulting PDFs to the workspace.

### `setup_background_shapes_ReproduceRate_fs(self)`
- Sets the histogram templates for the background shapes for the given final state.

### `setup_background_shapes_ReproduceRate_2l(self)`
- Sets the histogram templates for the background shapes for the inclusive 2l final state and inclusive jet category.

### `setup_background_shapes_ReproduceRate(self, process)`
- Smooths the background histograms.

### `setup_background_shapes(self)`
- Sets up the background shapes from the templates.

## Signal Shape Setup

### `get_signal_shape_mean_error(self, SignalShape)`
- Defines systematic variables for both electron and muon channels.
- Initializes RooRealVar objects for each variable.

### `setup_signal_shape(self, SignalShape, systematics, signal_type, channel)`
- Sets up the signal shape parameters using Double Crystal Ball Model for the given signal type and channel.
- Creates `RooRealVar` and `RooFormulaVar` for mean, sigma, and other parameters.

## Rates Calculation

### `getSignalRates(self, signal_type)`
- Calculates and returns the signal rates for ggH and VBF.

### `calculate_background_rates(self, process)`
- Calculates and returns background rates for various processes based on the histograms provided in `self.background_hists`.

### `calculate_background_rates_vz(self)`
- Calculates and returns background rates for vz process based on the histograms provided in `self.background_hists`.

## Miscellaneous

### `setup_nuisances(self, systematics)`
- Sets up the JES and BTAG nuisances and prepares RooArgList with all nuisances.

### `initialize_settings(self, theMH, theis2D, theOutputDir, theInputs, theCat, theFracVBF, SanityCheckPlot)`
- Initializes settings for the datacard.

### `initialize_workspace_and_observables(self, theMH, theInputs)`
- Initializes workspace and observables.

### `setup_signal_fractions(self, vbfRatioVBF)`
- Sets the VBF fraction based on condition.

### `calculate_signal_rates_next(self, frac_VBF, frac_ggH, ggH_vbf_ratio, vbfRatioVBF, ggH_btag_ratio, VBF_btag_ratio)`
- Calculates the signal rates for ggH and VBF and adds them to the workspace.

### `get_formulas(self, vbfRatioGGH, vbfRatioVBF, btagRatioGGH, btagRatioVBF)`
- Gets the formula strings based on category and jet type.

### `WriteDatacard(self, file, theInputs, nameWS, theRates, obsEvents, is2D)`
- Writes the datacard with the given parameters.

### `makeCardsWorkspaces(self, theMH, theis2D, theOutputDir, theInputs, theCat, theFracVBF, SanityCheckPlot=True)`
- Main function to create the datacards and workspaces.

## Visualizing the Model

### `visualize_workspace(workspace, output_file)`
- Generates a .dot file for the workspace visualization using ROOT's Print method.
