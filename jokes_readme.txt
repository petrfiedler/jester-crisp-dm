# jokes

Jokes and their ratings (-10.00 to +10.00). The zip file contains:

* The text of the 150 jokes: jokes_texts.xlsx
  - An excel spreadsheet with 150 rows
  - The row number corresponds to the joke ID referred to in the Excel files above
* The Ratings Data: jokes_ratings.xls
  - An excel spreadsheet with 54 905 rows and 151 columns, with rows as users and columns as jokes
  - The left-most column contains the total amount of jokes rated by the user.
* The HTML format of first 100 jokes: *.html files in jokes directory

Notes:
* 22 of these jokes have few ratings as they were removed as of May 2009 deemed to be out of date (eg, Bill Clinton jokes;) their ids are: {1, 2, 3, 4, 5, 6, 9, 10, 11, 12, 14, 20, 27, 31, 43, 51, 52, 61, 73, 80, 100, 116}.
* Each rating is from (-10.00 to +10.00) and 99 corresponds to a null rating (user did not rate that joke). 
* As of May 2009, the jokes {7, 8, 13, 15, 16, 17, 18, 19} are the "gauge set" (as discussed in the Eigentaste paper). 