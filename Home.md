# MGSM Howto

## Installation

MGSM is a BEAST 2 package, so you need to [get BEAST 2](http://www.beast2.org/) first.

To run an multi-gamma site model analysis, you need the MGSM package. The easiest way to do this is by starting BEAUti, and open the package manager using the File/Mange packages menu. A dialog pops up that looks like this:

![Package manager](https://raw.githubusercontent.com/BEAST2-Dev/MGSM/master/doc/howto/packageManager.png)

Select the MGSM package and click the Install/Upgrade button. Restart BEAUti in order for the multi-gamma site model to be available.

## Setting up an analysis in BEAUti

Start BEAUti, load an alignment as per usual. Now, when you go to the Site model panel, there is a choice of site models shown in the combobox at the top of the panel:

![site model panel](https://raw.githubusercontent.com/BEAST2-Dev/MGSM/master/doc/howto/siteModelPanel.png)

Select the Multi-Gamma Site Model for the model where each branch has independently selected gamma shape parameters.
Select the Relaxed Gamma Site Model for models where the shape parameter is drawn from a log-normal distribution (recommended).

You can now select whether you want to estimate the proportion invariant, the relative substitution rate (if you have multiple partitions on the same tree) and the number of gamma categories. If you have a significant number of constant sites, it makes sense to estimate the proportion invariant. Failing to do so causes the slowest gamma category to cover the invariant sites, and results in a highly distorted gamma shape to accommodate these constant sites.

## Interpreting results

Compare to no gamma
Compare to single gamma site
Compare marginal likelihoods
