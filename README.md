# 🎬 IMDB Top 250 Movies Analysis

This project analyzes the **IMDB Top 250 Movies** dataset by scraping movie information directly from the IMDB website.  
The dataset includes details such as movie **rank, title, release year, and rating**, which are then cleaned, stored, and explored to answer key questions about audience preferences over time.

---

## 📌 Project Objectives
1. Extract the **Top 250 Movies** from IMDB, including rank, title, year, and rating.  
2. Identify the **Top 10 highest-rated movies overall**.  
3. Determine which **decades had the highest average movie ratings**.  

---

## 🛠️ Tools & Libraries
- **Python**  
- **requests** → Send HTTP requests to fetch the IMDB page  
- **BeautifulSoup (bs4)** → Parse and extract movie details from HTML  
- **pandas** → Organize, clean, and analyze the dataset  
- **numpy** → Handle numerical operations  
- **re** → Use regular expressions for text pattern matching  
- **time** & **random** → Introduce delays between requests to avoid blocking  
- **os** → File handling and path operations  
- **logging** → Record logs for debugging and monitoring  
- **datetime** → Work with timestamps for logs and file naming  
- **urllib.parse (urljoin)** → Handle relative and absolute URLs safely  
- **requests.adapters (HTTPAdapter)** & **Retry** → Add retry logic for stable scraping  

---

## Project Workflow
1. **Web Scraping** – Access the IMDB Top 250 movies page and extract relevant details.  
2. **Data Cleaning** – Convert release years and ratings into numeric format.  
3. **Data Storage** – Save the dataset into a CSV file (`imdb_top250_movies.csv`).  
4. **Analysis** –  
   - Find the **Top 10 movies overall**.  
   - Calculate the **average rating per decade** to see historical trends.  

---

## Results
- A ranked list of the **Top 10 highest-rated movies** on IMDB.  
- Insights into which **decades produced the most highly rated films** on average.  

---

## Future Improvements
- Expand analysis by looking at **genres, directors, or actors**.  
- Visualize results with **graphs and charts** for clearer storytelling.  
- Automate updates so the dataset refreshes as IMDB rankings change.

---

