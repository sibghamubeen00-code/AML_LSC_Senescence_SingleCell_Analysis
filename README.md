# Changes made to the 18 notebooks

No data paths were changed. Only plot/CSV names that are new are listed.

## Problems found and fixed
| Notebook | Problem | Fix |
|---|---|---|
| 01 | "Each sample maps to one donor/condition/timepoint" was stated but never checked | Added a check that stops if violated |
| 03 | A sample with no metadata rows was skipped with a warning | Now stops (all 16 samples are required); fixed indentation |
| 04 | Rendered HTML was stale (M52 failed, "15 of 16"); no cross-check with metadata | Added metadata cell-count cross-check, "Samples passing X of 16" and total cells. Re-knit after confirming Notebook 03 output |
| 05 | Number of signature genes found in the matrix was never reported (Notebook 11 listed it as "still needs to be verified") | Added `signature_gene_coverage.csv` and a warning below 80%. Scores unchanged |
| 06 | Lines joined unrelated samples in the per-sample plots | Removed the lines |
| 07 | Wide label-count table was cut to one column in the HTML | Wider console, plus distinct-label counts per column |
| 08 | Duplicate `print(p_cells)` | Removed |
| 09 | Comment said "broader" labels but code used the refined labels (29); between-population correlation gave a 3-cell group the same weight as a 30,000-cell group; 29-colour legend | Comment corrected; between-population plot and test limited to populations with at least 30 cells; legend removed; FDR column added |
| 10 | Pooled 75th-percentile cutoffs include treated cells | Added a sensitivity analysis with cutoffs from Control cells only |
| 11 | Gene-coverage note was unresolved | Reads `signature_gene_coverage.csv` |
| 12 | "14 broad populations" included the "Unannotated" group (31 cells); heading typo | Now reports 13 annotated populations and the unannotated cell count |
| 13 | Checked donors but not the 16 samples | Added "All 16 expected samples represented" |
| 14 | Used the refined 29-label set, unreadable boxplots | Uses broad labels (matches 12 and README); filtered plots; composition plot; donor x cell-type heatmaps |
| 15 | Relapse n = 1 not shown on the plot; only donor means shown | Caption and shapes; new per-sample paired plot |
| 16 | Second plot never displayed; unseeded jitter | `p_sen` displayed; jitter seed |
| 17 | Only tables | Cell-vs-sample figure and forest plot |
| 18 | Hard-coded numbers; bullets without blank lines; empty "Cell-Level and Cell-Population Summaries" | Numbers read from saved tables; empty section filled; key figures embedded |
| 14-17 | `cat(..., "\\n")` printed a literal `\n` | Fixed to `"\n"` |

## Not changed, but you should know
* Notebook 05 computes library size after dropping genes with missing or duplicated symbols. This is a small effect, but it means the library size is not the full count total. Changing it would alter every score slightly, so it was left alone.
* Scores average all signature genes present in the matrix (zeros included), not only detected genes. Update the README wording accordingly.
* Because the Notebook 14 label set changed, its CSVs differ from before. Notebook 18 does not read them.

## README corrections
* "14 broad SingleR-annotated hematopoietic populations" -> "13 broad annotated populations (SingleR Novershtern labels) plus 31 unannotated cells".
* "mean expression of detected genes" -> "mean log-normalized expression of the signature genes present in the expression matrix".
* Report the signature genes found in the matrix (see `signature_gene_coverage.csv`) next to 129 and 77.
