Welcome to the tmdb-movies wiki!
# in this project 
we take the data from about 10,000 movies collected from The Movie Database (TMDb), including user ratings and revenue and budget_adj and revenue_adj are calculated in terms of 2010 dollars, accounting for inflation over time.

So,I decided to drop some columns, not used in analysis, and I created the new df_e with columns on spot.

## From the new df_e we will going through the following :
### 1. Cleaning the data:
* Remove unwanted columns that will not be used during our statistics
* from info() release_date type is object, so it will be changed to datetime.
* Remove duplicated rows and confirm no duplicated row or id exists in the data set
* start dealing with columns with no Null values
* then, dealing with remain columns

### Then, we will going through the following questions:
> 1. what is the effect of release_year on the following:
>  * Number of movies 
>  * Quality of movies

2. what is the effect of release_year on the following:
A. budget_adj for movies production depending on yearly average budget_adj 
B. revenue_adj from movies depending on yearly average revenue_adj 
C. profit of movies production depending on yearly average profit

3. what is the effect of runtime on the following:
A. Number of watching using vote_number 
B. Top 10 runtime of total vote_count over years 
C. Best runtime period in minites attracting more vote_counts (watching times)

4. From production_companies we will answer the following:
A. Most sharing production companies over the years regardless of their position in production_companies column
B. Most sharing production companies over the years depending on their position in production_companies column
C. The most total sharing production company (company name and its share no.) per decade.
D. The most total sharing production company (company name and its share no.) per year.

5. From genre we will answer the following:
A. Most produced genre over the years regardless of their position in genre column
B. Most produced genre over the years depending on their position in genre column
C. The most total produced genre (genre name and number) per decade.
D. The most total produced genre (genre name and number) per year.