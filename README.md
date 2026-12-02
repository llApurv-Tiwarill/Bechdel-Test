# Bechdel Test: Analyzing Gender Disparity in Hollywood

Data analysis and visualization of how films score on the Bechdel test, using Python.

A film passes the Bechdel test if it has:
1. at least two women,
2. who talk to each other,
3. about something other than a man.

## Questions explored
1. Have Bechdel scores improved over the years?
2. Do films with higher IMDb ratings have higher Bechdel scores?
3. Do films with female directors have higher Bechdel scores?
4. Does a film's budget affect its Bechdel score?
5. Do films with higher Bechdel scores earn more revenue?

## Files
| File | Description |
|---|---|
| `Bechdel_score_data_visualization.ipynb` | The analysis notebook (with outputs from a full run) |
| `raw_bechdel.csv` | Bechdel scores for 8,839 films up to 2021, saved from the bechdeltest.com API |
| `movies.csv` | IMDb ratings dataset |
| `movielatest.csv` | Kaggle movie dataset (directors, budget, gross, genre) |
| `requirements.txt` | Python libraries needed (tested versions) |

## How to run
```bash
git clone https://github.com/<your-username>/Bechdel-Test.git
cd Bechdel-Test
pip install -r requirements.txt
jupyter notebook Bechdel_score_data_visualization.ipynb
```
Run the cells from top to bottom (or **Kernel → Restart & Run All**). Keep the CSV files in the same folder as the notebook.

## Changes from the original notebook
- The original first cell downloaded data from `bechdeltest.com/api/v1/getAllMovies`, which is no longer available. It now reads `raw_bechdel.csv`, a saved copy of the same data (up to 2021).
- Five plotnine charts were updated to the current call style, `ggplot(data, aes(...))`, which newer plotnine versions require.
- `requirements.txt` pins library versions that work together.

Because the data now runs to 2021, charts and numbers may differ slightly from the original article.

## Credits
Article, analysis and notebook by Natassha Selvaraj: [The Bechdel Test: Analyzing gender disparity in Hollywood](https://medium.com/data-science/the-bechdel-test-analyzing-gender-disparity-in-hollywood-263cd4bcd9d). Used here for learning, with her permission.

Data: bechdeltest.com (CC BY-NC 3.0), via the TidyTuesday project; Kaggle; and the IMDb ratings dataset. Please check each source's terms before reusing the data.
