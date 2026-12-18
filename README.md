# EasyRG
an all-in-one tool for automatic bulk analysis of ffERG waveforms in preclinical studies - ERG made easy!

### Licensing
The EasyRG program is published under a GNU General Public 3.0 License. The example data are licensed under a CC BY-NC-SA 4.0 license. Please consult "LICENSE" for more information on the licensing of the code.
If you wish to re-use this code under a different license, please contact IXA: info@IXA.nl

All Files & Source Code is Copyright of Amsterdam UMC 2026 &copy; 

## Quickstart guide
### Set-up
<img width="1111" height="472" alt="Screenshot 2026-07-06 at 10 59 53" src="https://github.com/user-attachments/assets/ae261b92-4a56-4006-a76e-91fdfa949893" />

The program starts with a chunk of modifiable code. This is the only part that has to be modified by the user.

First, fill in the pathnames to:
1) A folder containing all your raw CSV files (or your file with pre-processed data). This folder should not contain other files.
2) A file containing the metadata, formatted according to the metadata_template
3) An output folder to export the excel file to. This folder can contain other files.

Set `output_name` to name the exported Excel workbook. For example, `"Rat study"` saves `Rat study.xlsx` in the output folder. The default is `output.xlsx`.

Second, fill in the time_label and the grouping_var to specify the set-up of your experiment (e.g. "weeks since treatment" x "treatment", or "days of age" x "genotype". Please note that the grouping_var is case sensitive and must match the label in the metadata.

### Waveform timing

For Roland CSVs, EasyRG reads `Length` and `Dist[s]` from each plot group and reconstructs each waveform using its raw-data offsets. The first sample is at 0 ms. Subsequent samples are spaced by `Dist[s]` converted to milliseconds. Each flash waveform is filtered at its own sampling rate. The bundled CSVs contain 512-point sweeps spanning about 350 ms and 160 ms from the first to the last sample.

Set `scotopic_prestimulus_ms` and `photopic_prestimulus_ms` from your acquisition protocol. These are elapsed times from the start of the sweep to the flash. The example defaults are 20 ms for scotopic and 16 ms for photopic flash, based on the references reconstructed from Roland's exported markers and raw samples. EasyRG uses the configured time directly, including when it falls between recorded samples. For example, a peak at 50.10 ms with a 16 ms pre-stimulus time has an implicit time of 34.10 ms.

EasyRG computes the flash baseline before the reference and searches for flash peaks after it. Flicker filtering uses the original recording order on the combined traces at each sampling rate. The highest three peaks and deepest three valleys are then selected for each trace. `flicker_start_ms` defines the initial interval used to center the trace and exclude early maxima. Flicker filtering, the initial interval, and the reported flicker times and frequencies all use the sampling interval from the CSV header. Flicker analysis is skipped when the dataset contains no flicker traces. For preprocessed workbooks, set `nr_timepoints` and `timespan_perwave` for the time axis.

### Running the code
<img width="1137" height="477" alt="Screenshot 2026-07-06 at 11 06 17" src="https://github.com/user-attachments/assets/c2f6645d-61c2-43ea-aebe-874a25e16b42" />
<img width="1130" height="456" alt="Screenshot 2026-07-06 at 11 06 31" src="https://github.com/user-attachments/assets/207a770a-3420-4af5-8934-cae27b1b90da" />

Run the code by knitting to html (recommended option), word, or pdf. You can also run the code within Rstudio by running all chunks.

### Output
<img width="1170" height="833" alt="Screenshot 2026-07-06 at 11 08 00" src="https://github.com/user-attachments/assets/0a0a270e-12cd-4ea4-aff6-494ab788ad8c" />

When knitting to html, a pop-up will appear containing all the main data. Here you can see the first overview plot of the testing data.

<img width="982" height="615" alt="Screenshot 2026-07-06 at 11 10 15" src="https://github.com/user-attachments/assets/3d4ef423-5887-4d96-8bcc-68a760df6777" />
<img width="982" height="777" alt="Screenshot 2026-07-06 at 11 10 28" src="https://github.com/user-attachments/assets/d9c2edc8-21ab-45e6-8732-926eac34571b" />

The HTML report contains the plotted waveforms and group means with standard error bars for a-wave amplitude, b-wave amplitude, a- and b-wave implicit times, and flicker amplitude. For each fitted outcome, it shows ANOVA results, significant Tukey comparisons, residual plots, and Q–Q plots.

<img width="1467" height="851" alt="Screenshot 2026-07-06 at 11 14 05" src="https://github.com/user-attachments/assets/020b414b-0c3f-44ef-90c7-d57478dd9b46" />

The Excel workbook contains the flash and flicker measurements and all Tukey comparisons. It also contains separate ANOVA and Tukey sheets for a-wave and b-wave implicit time when those models can be fitted.

### Interactive plot

<img width="1130" height="580" alt="Screenshot 2026-07-06 at 16 02 34" src="https://github.com/user-attachments/assets/22cd6a43-181f-41df-87b5-554361d3b17c" />


To create the interactive plot, first run the main code in R (so do not knit).
Then run the chunk called "test_ui" and the plot will appear in a pop-up.


<img width="1506" height="819" alt="Screenshot 2026-07-08 at 12 59 57" src="https://github.com/user-attachments/assets/0ad884e5-e755-4be0-a9c6-a977c5ef0bdb" />


You can play with the facets and coloring of the plot here to explore your data and identify any interesting group differences. This is especially useful if you are not sure what differences to expect and do not want to waste time running many different analyses.

### Automated artifact removal (BETA)

Set `remove_artifacts = TRUE` to try the beta artifact filter. It scores each waveform using pre-flash baseline variability (flash traces only), the difference between the mean voltages in the first and last 20 ms, and the ratio of that difference to total voltage movement. High-certainty mode removes scores of 2 or higher. Low-certainty mode removes scores of 1 or higher. Removed waveforms are plotted in the HTML report and listed on the `Removed_artifacts` sheet in the Excel workbook. The handbook describes the scoring thresholds and the beta status of this option.

<img width="1240" height="400" alt="Screenshot 2026-09-24 at 12 14 03" src="https://github.com/user-attachments/assets/3ab24340-7297-43c7-868d-f7a516babee2" />

### For more detailed instructions on how to run the code, please consult the handbook.

PLEASE NOTE!

This program was created in Rstudio as a .rmd file and was optimized for ffERG data from Brown Norway rats, retrieved from a Roland ERG machine (RETImap full flash Ganzfeld).

Modifications may be necessary to run properly on data from other animal models.

It is possible to upload pre-processed data from other ERG machines. We encourage researchers to create and share their own pre-processing modules for different machines.

### Bugs or questions?
Please contact us through the "Issues" page on this repository.
For bugs, mention the error you received and the lines on which you received the error.

