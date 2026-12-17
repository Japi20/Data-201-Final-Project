# Estimating Protein Structure Quality Using Neural Networks and Random Forests

Jorge Pineda | DATA 201 Final Project | Montgomery College

## Research question

How accurately can a neural network estimate a candidate protein structure's RMSD when every candidate for the protein being evaluated is excluded from model development?

Researchers may have several proposed three-dimensional structures for the same protein before its structure is determined in the lab. Estimating how closely each candidate matches the lab structure could help researchers decide which candidates to investigate first.

## Data and approach

The [RF-PCP dataset](https://sourceforge.net/projects/rf-pcp/files/RF-PCP-DataSet.zip/download) contains 99,987 observations from several collections. The analysis retained 33,990 candidate structures for 342 proteins from rounds 5 through 10 of the Critical Assessment of protein Structure Prediction (CASP).

Both models used six properties of each candidate to estimate its root-mean-square deviation (RMSD) from the lab structure. Protein identifiers were used to keep candidates for the same protein together during splitting. The primary test held out 55 proteins from CASP5–9. The network with 20 hidden neurons and an initial learning rate of 0.1 achieved the lowest validation error among the settings tested.

## Main finding

**On the 55 unseen proteins, the neural network reduced test RMSE by 20.67% compared with the random forest.** The random forest performed better when individual candidates were split randomly. In that experiment, all 275 proteins from CASP5–9 appeared in both training and testing. The grouped test more closely reflects the goal of estimating structural error for unfamiliar proteins.

## Final results

Root-mean-square error (RMSE) measures how far predicted RMSD values were from the recorded values across candidates. Lower values indicate better predictions. All errors are in ångströms (Å).

| Model | Grouped RMSE (Å) | Random RMSE (Å) | CASP10 RMSE (Å) |
|---|---:|---:|---:|
| Random Forest | 6.035 | 2.954 | 8.153 |
| Neural Network | 4.788 | 4.643 | 8.159 |

The random split is exploratory because the test rows differed from those in the grouped split and some may have contributed to earlier tuning. For the CASP10 evaluation, both models were fitted again on all 26,657 CASP5–9 candidates using the selected settings. Both had higher errors on the 7,333 candidates from CASP10, where the difference between the two models was only 0.006 Å.

## Running the notebook

Keep the notebook and [RF-PCP-Full-dataset.csv](RF-PCP-Full-dataset.csv) in the same folder. Open the notebook in Jupyter or VS Code with pandas, Matplotlib and scikit-learn installed. Restart the kernel and run all cells in order.

## Sources

- [RF-PCP dataset](https://sourceforge.net/projects/rf-pcp/files/RF-PCP-DataSet.zip/download). Only `RF-PCP-Full-dataset.csv` was used.
- Rana, P. S., Sharma, H., Bhattacharya, M., & Shukla, A. (2015). [Quality assessment of modeled protein structure using physicochemical properties](https://doi.org/10.1142/S0219720015500055). Journal of Bioinformatics and Computational Biology, 13(2), 1550005.
- Protein Structure Prediction Center. [CASP](https://predictioncenter.org/), [submission format](https://predictioncenter.org/CASP9/src/cgi-bin/index.cgi?page=format) and [CASP10 target list](https://predictioncenter.org/casp10/targetlist.cgi).
- Alberts et al. (2002). [The Shape and Structure of Proteins](https://www.ncbi.nlm.nih.gov/books/NBK26830/). Molecular Biology of the Cell, 4th edition.
- Scikit-learn documentation. [GroupShuffleSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupShuffleSplit.html), [StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html), [RandomForestRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html) and [MLPRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html).
- Alraee, M. DATA 201 course materials, neural networks lecture and lab.
- Pineda, J. [DATA 201 Project 2](https://github.com/Japi20/Data-201-Project2). Earlier analysis of protein structure quality.
