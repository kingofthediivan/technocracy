# technocracy
Supplementary data for Long-term Evolution of Technocracy: Evidence from 54 countries, 1900–2020 by Anna-Kati Pahker and Laur Kanger. 

## Start here

Open **Technocracy.html** for the precomputed results. The report opens locally. The source is **Technocracy.Rmd**. It contains the analysis for the paper and Appendices A–H, including the preliminary classifications discussed in Section 3.7. The tables and plots are also available individually under **tables** and **figures**.

Unzip the complete folder before running the analysis. Open the notebook in RStudio and use Knit, or run the commands below from the extracted folder in a fresh R session. Rendering requires Pandoc, which is included with RStudio. The tested versions are recorded in **sessionInfo.txt**. The reference run used R 4.5.0 and dplyr 1.1.4. Use dplyr 1.1.1 or later for the explicit many-to-many join.

~~~r
# Install once if the packages are missing.
install.packages(c("rmarkdown", "knitr", "dplyr", "tidyr", "readr", "tibble",
                   "ggplot2", "patchwork", "ggrepel", "stringr", "cluster", "mclust"))
rmarkdown::render("Technocracy.Rmd")
~~~

The default run uses the five files in **data**. It recalculates both indices, the diagnostics, the country classification and all figures. It writes the report and replaces previously rendered results under **tables** and **figures**. The files under **data** remain unchanged. Generating the 54 profile pages can take several minutes.

## Data included

| File in data | Role |
|---|---|
| combined_techno_index_results.csv | Reference panel of 54 countries and 13 periods. The 19 unscaled, reconstructed indicators and the 19 record-availability flags are the inputs for the default analysis. The saved normalized values, dimensions and two indices serve as checks. |
| country_screen.csv | Counts of calendar years, percentages missing and eligibility for the 62 countries represented in all three source families. |
| donor_years.csv | Years and counts of institutional substitutions obtained by comparing the v15 national observations with the prepared annual file. These records underlie Table B2. |
| annual_missingness.csv | Annual proportions expressed as percentages for the 19 indicators in Figure 1. Survey items use interview years. |
| case_events.csv | The 16 event markers for the five illustrative cases in Figures 6–10 and Table G1. The 1918 markers refer to independent Estonia and the Soviet constitutional provision in Russia. |

In the panel, **cohort** is the period label. Columns without a prefix contain the 19 source-scale period values. The prefix **imp_** marks periods without a record at the audit stage in Appendix B. **norm_** gives the 0–1 score in the final scoring direction. **dim_** denotes a dimension. The two index columns are **technocracy_index** and **countertech_index**. Reported gaps equal CTI minus TI. The reference panel contains 702 rows and 71 fields including the country and period keys.

## Optional reconstruction from earlier stages

Keep the five files above in place. Copy the relevant extra inputs into **data** using the names below. Only one input option is needed for a run. Rebuilds write to separate directories under **rebuild** and compare the results with the archived panel. No individual survey records or source distributions are bundled.

| Input option | Additional files | Starting point |
|---|---|---|
| panel | None | Completed indicators and coverage summaries. This is the default. |
| exports | vdem_data.csv, manifesto_data.csv, survey_data.csv | Annual V-Dem export after donor substitution, programme-level records and harmonized survey responses. Repeats country selection and joining. |
| merged | techno_df.csv | Existing joined records for the selected sample. Uses the supplied screen and donor summary. |
| raw | V-Dem-CY-Full+Others-v15.csv, MPDataset_MPDS2025a.csv, ZA7503_v3-0-0.dta, WVS_Time_Series_1981-2022_csv_v5_0.csv | Original source releases. Also requires the haven and countrycode packages. |

~~~r
# Select the appropriate line for the inputs available.
rmarkdown::render("Technocracy.Rmd", params = list(input = "exports"),
                  output_file = "exports.html")
rmarkdown::render("Technocracy.Rmd", params = list(input = "merged"),
                  output_file = "merged.html")
# install.packages(c("haven", "countrycode"))
rmarkdown::render("Technocracy.Rmd", params = list(input = "raw"),
                  output_file = "raw.html")
~~~

The **panel**, **exports** and **merged** paths were tested. The native source files for all four releases were unavailable together, so the **raw** import path has not been tested end to end. Preserve the original order of programme rows. Different release versions, country-name dictionaries or a different row order may change the result. A rebuild writes **B_rebuild_check.csv** with one comparison per country-period and **B_field_check.csv** with the maximum absolute difference in each of the 69 non-key fields. The notebook stops if a difference reaches 10⁻⁹. **verification.csv** records the checks from both tested reconstructions.

## Source and measurement decisions

- The V-Dem screen counts missing cells across nine annual variables from 1900 through 2024 after donor substitution. It allows up to 20% missing. The 50-year minimum counts distinct rows on the completed calendar. Every candidate has 125 rows. Eight of the 62 candidates exceed 20%. Eleven retained countries exceed 10%.
- The merged data retain all combinations of programme and survey rows matching the same country and year. The survey key for this join is birth year. Programme values carry forward from the last non-missing row. As a result, rows have equal weight and years can have unequal weight. Aggregating the sources independently would change the estimand.
- Survey duplicates are removed on the selected fields before recoding negative responses. This can combine distinct respondents with identical retained values. Attitudes are placed in the decade in which the respondent turned 18. The plotted interview years in Figure 1 and the cohort period labels in Appendix D have different meanings.
- The flags are computed after institutional substitution and cohort assignment, before manifesto carry-forward and period interpolation. A false flag can therefore include donor values or retrospective reports. The last period is partial and covers the available records from 2020 through 2025.
- The five pathways use Ward.D2 with weights of 50%, 25% and 25% on the three blocks. Descriptive names are assigned after the cut. The alternative k-means check uses seed 123 and 100 starts. The reference ARI is 0.4423. Each country omission recalculates the three block scales.
- Figure 2 and the Appendix C matrices use the same normalized indicators and the same 702 observations. For single-indicator dimensions, omission removes that dimension and averages the four remaining ones. In Table F1, countries are averaged over 1980–2020 before standardizing each dimension across the 54 countries.

## Locating published results

| Article or appendix | Files |
|---|---|
| Figures 1–10 | figures/Figure_01.png through figures/Figure_10.png |
| Tables 1–2 and A1–A3 | The indicator specification is defined in the first code chunk. The source-scale bounds, direction and weights appear in tables/A2_A3_C3_indicator_diagnostics.csv. Table A1 is a textual comparison with Ertelt et al. |
| Appendix B | tables/B_country_screen.csv and tables/B2_donor_* |
| Appendix C | tables/C1_*, tables/C2_* and tables/A2_A3_C3_indicator_diagnostics.csv |
| Appendix D | tables/D1_*, tables/D2_* and tables/D3_* |
| Appendix E | tables/E_preliminary_*, tables/E1_* through tables/E4_* |
| Appendix F | tables/F1_*, tables/F_country_*, tables/F_pathway_balance.csv and figures/Figure_F1_* through figures/Figure_F5_* |
| Appendix G | tables/G1_case_events.csv |
| Appendix H | tables/H1_profile_guide.csv and figures/Appendix_H.pdf |

## Original releases

- Coppedge et al. (2025). [V-Dem Country-Year Dataset, version 15](https://doi.org/10.23696/vdemds25).
- Lehmann et al. (2025). [Manifesto Project Dataset, version 2025a](https://doi.org/10.25522/manifesto.mpds.2025a).
- EVS (2022). [EVS Trend File 1981–2017, ZA7503, version 3.0.0](https://doi.org/10.4232/1.14021).
- Inglehart et al. (2022). [World Values Survey, all rounds, country-pooled datafile, version 5.0](https://doi.org/10.14281/18241.17).

See the manuscript bibliography for the complete references and Appendices A and B for the source metrics, coding and preparation sequence.
