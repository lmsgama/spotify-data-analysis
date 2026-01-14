The Spotify Duration Paradox
Sub-title: Analyzing the relationship between song length and popularity across different genres.

Dataset: https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db/data


1. Summary
I investigated whether the "TikTok-ification" of music (the trend of shorter songs) is reflected in Spotify's popularity metrics. Using a dataset of over 200,000 tracks, I performed data cleaning, exploratory data analysis (EDA), and correlation testing.


2. Hypothesis:
   Shorter songs achieve higher popularity scores due to higher replayability in the streaming era.

Goal: Identify if song duration is a significant predictor of commercial success.


3. Tech Stack
Tools: Python (Pandas, Seaborn, Matplotlib), Google Colab.

Skills: Data Cleaning, Outlier Removal, Feature Engineering, Statistical Correlation, Data Visualization.

Methodology: Followed the PACE (Plan, Analyze, Construct, Execute) framework from the Google Data Analytics Certificate.


4. Data Processing
Conversion: Converted duration_ms to duration_min for better readability.

Filtering: Removed outliers (tracks < 1 min and > 10 min) to focus on standard musical content.

Segmentation: Grouped data by genre to avoid bias from long-form genres (e.g., Classical, World Music).


5. Key Insights
I. Average Duration by Genre
The analysis showed significant variation between genres. While genres like Pop and Hip-Hop lean towards the 3-minute mark, others remain significantly longer.

<img width="984" height="784" alt="image" src="https://github.com/user-attachments/assets/c46bfd2d-4886-404b-af26-6cb6df7ad388" />



II. The Popularity Correlation
Contrary to the initial hypothesis, the Pearson Correlation Coefficient was 0.0459, indicating a near-zero linear relationship between duration and popularity across the entire dataset.

<img width="1184" height="584" alt="image" src="https://github.com/user-attachments/assets/a4509dde-ca73-4b1a-b74b-650e2c5d3aba" />


*The Spotify Popularity Index, often referred to as the Spotify Popularity Score, is a dynamic metric that ranks songs, albums, and artists based on their current level of listener engagement and appeal on the platform. This score, between 0 and 100, encapsulates the recent play counts, frequency, and distribution of listens, offering a snapshot of an entity's current standing within the Spotify universe.


6. Final Conclusion
The data suggests that duration alone is not a driver of popularity. A song's success is more likely tied to genre-specific trends, marketing, and artist reach rather than just being "short." For a music label, this means quality and genre-fit are more important than simply cutting song length to fit streaming algorithms.
