# Video Game Sales - EDA Project

This dataset contains detailed records of video game sales from 1980-2017, providing insights into game rankings, platform distribution, yearly trends, genres, publishers, and sales performance.

[source](https://www.kaggle.com/datasets/volodymyrpivoshenko/video-game-sales-dataset)


## Results 

1. Most common Platform: DS with 2162 records

2. Most common Genre: Action with 3316 records

3. Regional sales trends: Japan had the highest average sales (~500k) around 1983 with high variability, remaining the leader until ~1997. After that, North America surpassed Japan with an average of ~100k.

<img src="./imgs/region_sales.png"/>

4. Top-selling game (with outliers): Wii Sports sold 80M copies. The Platform Genre had the highest average sales (~0.9M) compared to other genres.

<img src="./imgs/global_sales_outliers.png"/>

5. Trends without outliers:
  - Game releases peaked in 2008–2009 (~1,200 games per year).
  - From 2000-2010 most games were selling in the range from 0 to 700k. 
  - Platform Genre had the highest average sales (~270k).
  - Action genre has the best probability distribution curve 

<img src="./imgs/eu_sales_w_outliers.png"/> 

6. Regional sales visualization: Europe, North America, and Japan

<p align="center">
  <img src="./imgs/eu_sales_w_outliers.png" width="30%" />
  <img src="./imgs/na_sales_w_outliers.png" width="30%" />
  <img src="./imgs/jp_sales_w_outliers.png" width="30%" />
</p>

7. Correlation analysis: Pearson Correlation method to measure the strength of the relationships between Global Sales & North America Sales with other continuous variables

<p align="center">
  <img src="./imgs/global_sales_corr.png" width="45%" />
  <img src="./imgs/na_sales_corr.png" width="45%" />
</p>

8. Hypothesis testing: Platform and Genre significantly impact Global Sales

<img src="./imgs/test_platform.png"/>
<img src="./imgs/test_genre.png"/>

## To View JupyterLab File:
- install uv
```bash
pip install uv
```
- initialize and install dependencies
```bash
uv sync
```
- launch jupyterlab
```bash 
uv run jupyter lab
```

## Tools:
- Jupyterlab 
- pandas
- numpy
- scipy 
- matplotlib 
- seaborn 

## Process:
### Data Cleaning:
1. Checking for missing values
2. Formatting values
3. Checking for duplicate 
### Data Exploration:
1. Generating summary statistics
2. Manipulating data and making charts to visualize the result
3. Removing outliers
4. Finding patterns
5. Measuring Correlation 
6. Performing hypothesis testing 
