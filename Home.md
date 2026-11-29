Welcome to the FEDViz wiki!
# Getting started 

[FEDViz](https://kravitzlab.github.io/FEDViz/) is a free, browser-based tool for analyzing FED behavioral data, including FR1, PR1, and two-armed bandit tasks. It is based on [FED3VIZ](https://github.com/earnestt1234/FED3_Viz) created by Tom Earnest. **There's nothing to install, and your data stays in your browser.**

**[Launch FEDViz](https://kravitzlab.github.io/FEDViz/)**

## 1. Load your data

Click **Load FED data** and select your CSV files or a ZIP containing multiple recordings.

If you have a metadata Key (recommended!), load it using **Load key**. This can contain experimental groups, sex, genotype, body weight, or other information about your subjects. If you don't have a key you can Use **quick grouping** to select files and assign groups. And then export a key for nex time!  Just exploring?  You can load synthetic data to play around.

<img width="280" alt="image" src="https://github.com/user-attachments/assets/0c66659e-510b-4a54-a4bc-de6b337e0d71" />

## 2. Data Slicer

Choose how much of each recording you want to analyze.

- Synchronize recordings to a common clock time.
- Analyze the first or last N trials.
- Analyze the first or last N hours.
- Choose whether to include incomplete recordings.

The histograms show how much data is available and how much will be retained.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4217057c-b278-4c12-a210-85e56cfb5916" />

## 3. Quality Control

Review your recordings before analyzing them. Set minimum trial and reversal requirements where appropriate.

FEDViz also flags potential problems, including long recording gaps, counter resets, and possible pellet jams.

Click a warning to inspect the recording. You can manually exclude questionable files and export an updated metadata key containing your exclusions.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7831f392-7da4-49d6-b30c-e8c664d53cb8" />


## 4. Analysis

FEDViz automatically selects the appropriate analysis for your task.

- **Bandit:** Reversal-aligned performance, accuracy, win-stay, lose-shift, and other behavioral measures.
- **FR1:** Cumulative pellet intake and feeding behavior.
- **PR1:** Demand curves and breakpoint measures.

Use the sidebar to choose grouping variables, metrics to plot, and group colors.

Statistical comparisons are displayed below the graphs.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/03510d67-46f7-48c0-97d4-afdd29ad9458" />

## 5. Circadian analysis

Explore how behavior changes throughout the day.

Selected time-resolved metrics are plotted in hourly bins, alongside day/night comparisons. Adjust the lights-off slider to match your experiment's light cycle.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/2516a4aa-820a-49fb-8966-09d91763e99c" />

## 6. Meal analysis

Explore feeding patterns using the interpellet interval histogram.

Adjust the maximum within-meal interval and minimum number of pellets to define a meal. The grazing pellets graph shows the percentage of pellets consumed outside of defined meals.

Recordings lacking seconds resolution cannot be used for meal analysis.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/33bcb546-c108-4443-afcf-4d862c2e82a4" />


## 7. Correlational analyses

Select metrics to explore relationships between behavioral measures and numerical metadata, such as body weight.

Scatterplots include linear fits, R² values, and p-values.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6265c2b6-972c-4c10-af01-e2111efc12de" />


## 8. Export your results

Download figures as PNG or PDF files, export calculated metrics as CSV files, or save your updated metadata key.

FEDViz remembers your settings and most recently loaded dataset locally, making it easy to resume an analysis.

## Feedback

Found a bug or have an idea for a new feature?

[Report bugs or request new features](https://github.com/KravitzLab/FEDViz/issues/new)

Developed by the Kravitz Lab at Washington University in St. Louis.