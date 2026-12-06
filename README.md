The Brightest Stars in the Night Sky: Is Apparent Brightness Proportional to Distance from Earth?

About Me
Hi! I am 高于雅, a freshman interested in astronomy and data analysis. Through this project, I wanted to combine my curiosity about the universe with basic Python programming to explore the real data behind the stars we see every night.

My Question
Are the bright stars we see with the naked eye in the night sky close to Earth, or are they simply intrinsically massive and luminous?

My Dataset
The dataset (`data/bright_stars.csv`) contains astronomical data for the top 15 brightest stars visible from Earth, compiled from standard astronomical reference catalogs (such as SIMBAD). Each record includes the star's English and Chinese names, distance from Earth in light-years (`Distance_LightYears`), apparent magnitude (`Apparent_Magnitude`), and absolute magnitude (`Absolute_Magnitude`).

Python Tools
- Google Colab: Cloud environment used to write and run the Python analysis.
- pandas: Used to load the CSV dataset and calculate summary statistics such as the average distance.
- matplotlib: Used to create scatter plots visualizing the relationship between distance and brightness.

Results
Based on the dataset, the average distance of these 15 brightest stars is approximately 221.80 light-years, ranging from 4.37 light-years (Rigil Kentaurus / 南門二) to 860.00 light-years (Rigel / 參宿七).

![Distance vs. Apparent Magnitude](images/figure1.png)

Figure 1 Interpretation: There is no clear linear relationship between a star's distance from Earth and its apparent brightness. Stars like Rigel (860 light-years away) appear almost as bright in our sky as stars that are dozens of times closer.

![Distance vs. Absolute Magnitude](images/figure2.png)

Figure 2 Interpretation: When comparing distance against absolute magnitude (intrinsic luminosity), a clear pattern emerges: the distant bright stars have extremely negative absolute magnitudes, meaning they are massive supergiants emitting tremendous amounts of light.

Code I Can Explain

```python
df = pd.read_csv("bright_stars.csv")