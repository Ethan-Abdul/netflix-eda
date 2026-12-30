<h1>Netflix Exploratory Data Analysis (EDA) & Statistical Testing</h1>



<h2> 📌 Overview</h2>
This personal project utilises <b>EDA</b>, <b>Statistical Testing</b>, and external research to examine Netflix's catalogue expansion and release-scheduling tactics to drive user engagement and mitigate subscriber churn.

<h3>Exploratory Data Analysis Uncovers Netflix's:</h3>

- Favoured content format (movies vs. TV shows)
- Content scheduling preferences to mitigate churn
- Desire to become more globally diverse
- Target audiences over time

<h3>Statistical Testing Verifies if Netflix is:</h3>

- Gradually shifting from standalone feature films to TV shows
- Centering content releases around the New Year to combat holiday attrition
- Attempting to cultivate a more family-oriented viewer base

The two inference pipelines implemented in statistical testing are:

1. A <b>Chi-Square Test of Independence</b> with <b>Cramer's V</b>
2. A <b>One-Way Analysis of Variance (ANOVA)</b>  with <b>Eta-Squared</b> 

Both Chi-Square and One-Way ANOVA return p-values to determine whether there is a significant dependence between variables, with Cramer's V and Eta-Squared, respectively, providing context regarding the effect size of the dependence.



<h2> 👨🏻‍💻 Languages & Libraries Used</h2>

<h3>Python:</h3>

- <b>DataFrame Manipulation:</b> numpy, pandas
- <b>Visualisation:</b> geopandas, matplotlib, seaborn
- <b>Statistics:</b> pingouin, scipy



<h2> 📊 Main Data Findings</h2>
<h3>1. January Front-Loading proves a viable Churn Mitigation Strategy until 2021</h3>

<p align="center">
<br />
<img width="450" height="450" alt="image" src="https://github.com/user-attachments/assets/04fcde4a-f6a2-40ad-8df3-59521bbb26ae" />
</p>

<h3>2. The US Dominates as the Leading Region in Netflix Releases</h3>

<p align="center">
<br />
<img width="859" height="547" alt="figure_8a" src="https://github.com/user-attachments/assets/04a5f715-333e-41c1-a434-6b8d277672f6" />
</p>

<h3>3. Catering to Younger Audiences after a Historic Mature-Audience Focus</h3>

<table>
 <br />
  <tr>
    <td width="50%">
      <img width="850" height="547" alt="figure_15a" src="https://github.com/user-attachments/assets/66c515f2-7341-4fd6-8000-539817bfd2e8" />
    </td>
    <td width="50%">
      <img width="850" height="547" alt="figure_15b" src="https://github.com/user-attachments/assets/4763fe51-1f20-4973-9e7c-f100352bb10d" />
    </td>
  </tr>
</table>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
