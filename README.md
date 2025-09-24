import pypandoc

# Text content for the README
text = """
#  Netflix Movies Dataset Analysis

## Overview  
This project analyzes the Netflix movies dataset to explore genres, popularity, and trends across different years. The main goal is to identify patterns in the dataset such as the most frequent genres, movies with highest and lowest popularity, and the most active year of film production.

---

## Key Findings  

### Q1: Most Frequent Genre  
- **Drama** is the most frequent genre in the dataset.  
- It appears in **more than 14%** of the titles among **19 different genres**.  

---

### Q2: Genres with Highest Votes  
- About **25.5%** of movies (6520 rows) fall into the **“popular vote”** category.  
- **Drama** again dominates with **18.5%** of these popular movies.  

---

### Q3: Movies with Popularity Extremes  
- **Highest Popularity:**  
  - *Spider-Man: No Way Home*  
  - Genres: **Action, Adventure, Science Fiction**  

- **Lowest Popularity:**  
  - *The United States, Thread*  
  - Genres: **Music, Drama, War, Sci-Fi, History**  

---

### Q4: Year with the Most Movies Filmed  
- **2020** recorded the **highest number of movies filmed** in the dataset.  

---

## Conclusion  
- Drama consistently emerges as the most dominant genre, both in frequency and popularity.  
- Popularity distribution highlights blockbuster movies like *Spider-Man: No Way Home*, while niche films with multiple genres appear at the lower end.  
- The year 2020 shows a production peak, making it a significant year in Netflix movie releases.  
"""

# Export to README.md
output_path = "/mnt/data/README.md"
pypandoc.convert_text(text, 'md', format='md', outputfile=output_path, extra_args=['--standalone'])

output_path
