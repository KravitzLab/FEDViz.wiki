
# FEDViz User Guide
FEDViz is a free, open-source, browser-based tool for analyzing FED and BEAM recordings, including FR1, PR1, two-armed bandit, free feeding, and activity data. It was inspired by [FED3VIZ](https://github.com/earnestt1234/FED3_Viz), created by Tom Earnest.
**There's nothing to install, and your experimental data stay in your browser.**

[![Launch FEDViz](https://img.shields.io/badge/Launch%20FEDViz-3478c5?style=for-the-badge)](https://kravitzlab.github.io/FEDViz/)

## 1. Load data
Drag and drop CSV files, ZIP files, or folders containing your recordings. FEDViz automatically identifies recording types.
You can load multiple datasets and switch between them using the dataset selector. Select Append to add recordings without replacing existing data.
Just exploring? Load synthetic data to try the available analyses.

<img width="280" alt="Loading data" src="https://github.com/user-attachments/assets/0c66659e-510b-4a54-a4bc-de6b337e0d71" />

## 2. Load Key
The Key is a spreadsheet that describes your experimental files, subjects, and groups. FEDViz creates a generic Key when you first load data.
- Keep the **Filename** column so FEDViz can identify your recordings.
- Fill in **Group** or **Genotype** to compare experimental groups.
- Use consistent **Mouse_ID** values to identify the same animal across recordings and tasks.
- Add any other useful metadata, such as sex, age, body weight, or treatment.

Edit the Key directly, use Quick grouping, or upload your own CSV or Excel Key. When done, export your Key and keep it with your raw data for future analyses!

## 3. Filter data
Choose which portion of your recordings to analyze:
- Analyze all data or the first or last N hours or trials.
- Align recordings to a common clock time.
- Choose whether to include incomplete recordings or blocks.

The recording preview shows which data will be retained or omitted. Check the number of retained recordings before proceeding. Filtering does not modify your original files.

<img width="600" alt="Data filtering" src="https://github.com/user-attachments/assets/4217057c-b278-4c12-a210-85e56cfb5916" />

## 4. Quality Control
Review individual recordings and set minimum recording duration, trial, or reversal requirements where appropriate. FEDViz flags potential problems, including long recording gaps, counter resets, and possible pellet jams.
Click a warning to inspect the recording. You can manually exclude questionable files and export an updated Key containing your exclusions. Warnings indicate potential problems, not necessarily invalid recordings.

<img width="600" alt="Quality control" src="https://github.com/user-attachments/assets/7831f392-7da4-49d6-b30c-e8c664d53cb8" />

## 5. Analysis
FEDViz provides analyses appropriate for each recording type:
- **Bandit:** Accuracy, reversal-aligned performance, win-stay, lose-shift, and choice behavior.
- **FR1:** Cumulative pellet intake, poking behavior, and feeding performance.
- **PR1:** Demand curves, breakpoint, and response effort.
- **Free feeding:** Intake, meal patterns, and circadian feeding.
- **BEAM:** Activity, inactivity, circadian rhythms, and environmental measurements.

Use the sidebar to choose grouping variables, metrics, and group colors. Click individual points on summary plots to inspect the corresponding recording.

<img width="600" alt="Behavioral analysis" src="https://github.com/user-attachments/assets/03510d67-46f7-48c0-97d4-afdd29ad9458" />

## 6. Circadian
Explore how behavior changes throughout the day. Selected metrics are plotted in hourly bins, alongside light/dark phase comparisons. Adjust the lights-off setting to match your experiment's light cycle.
BEAM circadian analyses are available within its main Analysis tab.

<img width="600" alt="Circadian analysis" src="https://github.com/user-attachments/assets/2516a4aa-820a-49fb-8966-09d91763e99c" />

## 7. Meals
Explore how feeding is organized into meals using the interpellet interval histogram. Adjust the maximum interval between pellets and the minimum number of pellets required to define a meal.
Compare meal size, frequency, duration, intermeal intervals, and pellets consumed outside of meals. Meal analyses require sufficient timestamp resolution, and changing your meal definition can substantially influence results.

<img width="600" alt="Meal analysis" src="https://github.com/user-attachments/assets/33bcb546-c108-4443-afcf-4d862c2e82a4" />

## 8. Learning
For Bandit recordings, explore changes in accuracy across successive trial bins. Adjust the bin size to examine performance over time. The Learning Index summarizes changes in accuracy per 100 trials. Recordings with insufficient trials may be excluded.

## 9. Correlations
Explore relationships between behavioral metrics and numerical metadata, such as body weight. Select metrics to generate a correlation matrix. Click individual correlations to view scatterplots, linear fits, and statistical results.
Remember that correlations may be driven by differences between experimental groups and do not establish causation.

<img width="600" alt="Correlational analyses" src="https://github.com/user-attachments/assets/6265c2b6-972c-4c10-af01-e2111efc12de" />

## 10. PCA
Principal component analysis (PCA) summarizes variation across multiple metrics. Use score plots to visualize similarities and differences between recordings and loading plots to identify which metrics contribute to each principal component. Metrics with insufficient or incompatible data may be omitted.

## 11. Stats
Review statistical comparisons between experimental groups and download results as a CSV file. P-values are not corrected for multiple comparisons. Consider sample size, recording duration, missing data, and experimental design when interpreting results. Multiple recordings from the same animal should not automatically be treated as independent observations.

## 12. Beta features
Enable Beta features at the bottom of FEDViz to explore experimental analyses, including:
- Reinforcement learning
- Cross-task correlations and PCA
- Permutation-based relationship discovery
- Within-meal satiation
- Daily analyses, where available

Cross-task analyses use Mouse_ID to match subjects across datasets. Beta features are under active development and should be independently validated before publication.

## 13. Save and export
Download figures, calculated metrics, statistical results, and your updated Key using the available export buttons. Save a complete session as a JSON file to preserve your recordings, metadata, and analysis settings.
FEDViz remembers your settings and most recently loaded dataset locally. Use **Load recent session** to resume previous work. Download important sessions and Keys for permanent storage rather than relying on browser storage.

## Privacy
All experimental data and analyses remain local to your browser. Anonymous usage tracking helps us understand how FEDViz is being used. This is optional and can be disabled using the **Usage Tracking** button.
**No experimental data, metadata, or results are uploaded.**

## Feedback
Found a bug or have an idea for a new feature? [Report bugs or request new features](https://github.com/KravitzLab/FEDViz/issues/new).
FEDViz is under active development. Feedback is always welcome!
Developed by the Kravitz Lab at Washington University in St. Louis.
