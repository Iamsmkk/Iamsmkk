# Swapnil Kamthe

**Computer Science student · Data Science & AI**  
Government College of Engineering, Chandrapur

I build projects around questions I want to answer, from why customers leave to how a neural network learns patterns in music. I use Python, Pandas, Streamlit, Plotly, and Keras to turn those questions into things people can explore.

[Churn case study](#telecom-churn-case-study) · [AI music experiment](#ai-music-experiment) · [CSV challenge](#try-the-csv-challenge)

## Telecom churn case study

[![3D bar chart. Churn was 42.41% without renewal and 11.50% with renewal. Overall churn was 14.49% across 3,333 customers.](https://raw.githubusercontent.com/Iamsmkk/Iamsmkk/main/assets/churn-in-3d.svg)](https://github.com/Iamsmkk/telecom-customer-churn-analysis)

I built a **Streamlit + Plotly** dashboard to explore how churn varied with contract renewal, customer service calls, and plan usage.

<details>
<summary><b>What would I investigate next?</b></summary>

Churn was about **3.7× as common** among customers who hadn't renewed. I'd compare groups with similar tenure and plan usage next to see whether the gap persists. This dataset shows an association. A targeted experiment could help test whether renewal reminders improve retention.

</details>

[Explore the dashboard code and dataset →](https://github.com/Iamsmkk/telecom-customer-churn-analysis)

## AI music experiment

I trained an **LSTM in Keras** on musical notes extracted from MIDI files and used it to generate a new sequence.

<details>
<summary><b>How did the model generate music?</b></summary>

The training script converts note sequences into examples. The model learns to predict the next note from the ones it has already seen. The generation script feeds each prediction back into the sequence and saves the result as a MIDI file.

</details>

[Explore the training and generation code →](https://github.com/Iamsmkk/codealpha_tasks-music-generation-ai-)

## Try the CSV challenge

I wrote a CSV analysis tool using Python's standard library. Open the ten-row sample and see if you can spot which products are tied for most frequent.

[Open the sample CSV →](https://github.com/Iamsmkk/data-insights-generator/blob/main/data/sales_data.csv) · [View the generated report →](https://github.com/Iamsmkk/data-insights-generator/blob/main/sample_output.txt)

<details>
<summary><b>Reveal the answer</b></summary>

**Laptop and Phone appear four times each.** The report displays one most frequent product. Checking the source rows shows why it helps to report ties explicitly.

</details>

---

I'm interested in **data science and AI internships** where I can work with real datasets, test ideas, and explain what I find.
