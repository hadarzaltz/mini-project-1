# AI usage

## Tools used
Claude (Anthropic's AI assistant), in its chat interface, for both questions. No other AI tools.

## What I delegated to the AI
- **Writing code:** the spike-train simulation, the statistics and plots in Q1, and the data cleaning, analysis and plots in Q2.
- **Logical and statistical bottlenecks:** for example how to start a recording so the activity is stationary, what the Fano factor adds to the CV, how to compare Apple with other makers fairly (price ratio within the same RAM size), and how to define and handle outliers.
- **Phrasing:** helping me word and proofread my answers and notes, and drafting the README. I kept my own wording as far as possible.

## What I did myself
- Chose the modelling decisions and parameters (for example the bursting neuron's specification) and approved or rejected each suggestion.
- Decided what to check in the Q2 audit, how storage should be represented (drive types kept in order plus a capacity column per drive), which questions to ask in Part C, and that outliers and the CSV file are not modified or removed.
- Wrote the interpretation text in both notebooks. The AI corrected numbers and typos. For Q2 Part E I wrote a first draft, and the AI added the numbers, the "supports" section and the limitations, which I reviewed.

## Examples of important AI-generated code or suggestions
- Q1: `simulate_neurons`, which gives each neuron its own random stream (`np.random.SeedSequence(seed).spawn(3)`); the QUIET → BURST → SILENT model of the bursting neuron; `validate_spike_train`, which stops the notebook if a spike train is invalid.
- Q2: `parse_memory`, a regular-expression parser that converts GB and TB to GB and splits the two drives; the C3 method (each price divided by the median price of Ultrabooks with the same RAM, plus checks that also match screen, storage and CPU); the C2 "price from specs" regression, which I accepted only as a rough extra.

## How the results were verified
- Both notebooks were run from top to bottom in a clean folder, with warnings treated as errors and only NumPy, pandas and Matplotlib available.
- Q1: the Part C checks compare the code with the intended model, not just whether it runs (for example the observed CV against SD / mean, and 1 ms bursts against the expected rate of about 2.2 Hz). I checked the numbers quoted in my answers against the printed outputs.
- Q2: Part B asserts and a second, independent reading of every capacity, plus a stratified manual look at rows of every storage type. The main results were recomputed independently (the C3 medians, the before/after table in Part D), the flagged rows were checked against other listings of the same model, and the CSV was compared byte for byte with the original after the notebooks ran.
- Claude also deliberately broke the Part B validation code to confirm that it fails when it should.

## Assumptions or suggestions I challenged, changed or verified
- **First Q2 audit too elaborate.** I asked to restart it and gave my own instructions (visual inspection, then code for specific error cases).
- **Storage representation.** The AI proposed a single total and an "Other combination" label; I rejected both and asked for drive types kept in order plus two capacity columns.
- **Flagged rows.** I asked whether "17" in a product name could be a year and whether small but heavy laptops can be real. Checking other listings of the same model confirmed that "17" is a screen size and that a few rows really have odd specs, so those rows were kept and flagged, not removed.
- **Dating the dataset.** My idea that a weaker correlation shows the data is old was corrected: it cannot. The evidence used instead is the CPU generations and the Macs having no Apple silicon, so the data is from before late 2020.
- **Price-from-specs model.** The first version used raw RAM and predicted about €57,000 for the 64 GB laptop, so it was changed to log2(RAM).
- **Outliers.** I did not want data removed, so no outliers are dropped. The with and without comparison uses a filtered copy only.
- **Errors in my own text, found in a final review.** The C3 text said 8 Ultrabooks were removed but the code removes 6, and the C2 text said 3 of the 5 top laptops cost double the predicted price, when only one does. Both were corrected, and the unsupported conclusion that the specs "justify" the prices was reworded.
- **Mistakes by the AI that were caught and fixed:** a claim that each row is one model (there are 618 names in 1275 rows), and a claim that its scan had missed a 508 GB drive (the audit rules had already flagged it).
