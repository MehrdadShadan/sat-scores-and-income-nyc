# SAT scores in New York City schools

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Which schools and boroughs have the best SAT scores?

- How much do scores differ inside each borough?
- Do schools with more low-income students have lower scores?

## 2. Data and source
478 schools with 2012 SAT results, and the 2011-2012 school demographics. Both tables come from [NYC Open Data](https://opendata.cityofnewyork.us/) ([SAT results](https://data.cityofnewyork.us/d/f9bf-2cp4)). I used copies of the two files from GitHub.

## 3. Tools
Python, pandas, Matplotlib

## 4. What I did
- Changed the scores from text to numbers.
- Removed 57 schools without a published score. 421 schools are left.
- Found the borough from the school code.
- Joined a second table to compare scores with low income.

## 5. What I found
**Schools:** Stuyvesant High School is first with 2,096 of 2,400 points.

![Top schools](images/top_schools.png)

**Boroughs:** Staten Island has the highest average (1,359), but only 12 schools. The Bronx has the lowest (1,145).

![Boroughs](images/boroughs.png)

**Income:** schools with more low-income students have lower scores (correlation -0.72).

![Income](images/income.png)

## 6. What was tricky in this project
- The score columns were text. The reason was the letter "s", which hides results when very few students took the test.
- There is no borough column in the SAT file. The third character of the school code gives it.

## 7. Limits
- The data is from 2012 and the SAT has changed since then.
- Correlation is not a cause. Some of the best schools choose their students with an entrance exam.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook sat_scores_income.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
