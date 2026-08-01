Konfederacja 2023 — Social Media & Vote Share

Code for an MSc thesis analysing whether social media engagement and audience sentiment relate to candidate vote share among Konfederacja candidates in Poland's 2023 Sejm election. Three Google Colab notebooks run in sequence: collect data → classify sentiment → run the analysis.

Notebooks (run in this order)
#	Notebook	Original	Consumes	Produces
1	01_data_collection.ipynb	DATA	raw candidate list, FB/TikTok exports, PKW returns, GUS + WiFi tables	engagement stats, comments, election results, socioeconomic panel
2	02_llm_classification.ipynb	LLM	the comment files from step 1	per-comment labels, support_rate_by_candidate.xlsx
3	03_analysis_results.ipynb	Results	outputs of steps 1–2	merged dataset, regressions, LASSO, figures

Each notebook reads/writes .xlsx files under a shared Google Drive folder (MyDrive/Thesis/, with Thesis/Analysis/ and Thesis/LLM/ subfolders). Change the path / THESIS_PATH / se variables at the top of each section to run elsewhere.

What the code does
1 · 01_data_collection

TikTok — pulls each candidate's videos, comments, and profile stats from the TikTok Research API.

get_access_token() fetches a client token; the collection loop refreshes it as it expires.
date_windows() splits the campaign period into ≤30-day chunks (API limit).
Video / comment / user-info queries request explicit field lists; results are checkpointed per username (_collected_usernames.json) so runs are resumable.
Aggregates to a per-candidate summary (tiktok_all_candidates_summary.xlsx) and a comment table.

Facebook — loads scraped posts from FB_posts.json, normalizes columns (reactions, shares, URLs), and matches posts to candidates by profile URL (with a hardcoded manual_map for URLs that don't match cleanly). Comment exports (Mentzen_FB.xlsx, Wilk_FB.xlsx, Zajaczkowska_FB.xlsx, FB_Comments_rest.xlsx, fb_comments_ad1–4.xlsx) are concatenated and matched back to candidates by post URL. Outputs fb_posts.xlsx, fb_comments.xlsx, and per-candidate engagement stats.

PKW (election results) — reads the multi-sheet elections_raw.xlsx, reshapes to long format, sums Konfederacja votes per powiat within each okręg, computes each candidate's intra-list vote share, and matches to the sampled candidates by normalized name + district. Outputs elections_results.xlsx.

Socioeconomic (SE) panel — merges ~17 GUS powiat-level tables (unemployment, income, population, density, physicians, age, cars, crime, transport stops, preschools, marriages, local-government gender, earnings, etc.), derives per-capita ratios, then merges WiFi/broadband coverage (16 voivodeship *_zasiegi.xlsx files → coverage ratio per powiat). Outputs se_merged.xlsx, wifi.xlsx, se_wifi_merged.xlsx.

Descriptives & maps — correlation matrix, summary statistics, and geopandas choropleth panels of the SE variables and Konfederacja support across powiaty.

2 · 02_llm_classification
Combines the FB and TikTok comment files into one frame with a platform flag (~34,860 comments, 99 candidates).
classify_batch() / classify_dataframe() send comments in JSON batches to GPT-4.1-mini with a fixed SYSTEM_PROMPT (zero-shot + 10 few-shot examples). The key rule: sentiment is judged toward the candidate — attacking a political opponent = POSITIVE, attacking the candidate/Konfederacja = NEGATIVE, no clear stance = NEUTRAL. Progress is written to *_progress.json so long runs resume.
Validation: a 300-comment stratified sample is hand-labelled and compared to the model — accuracy, macro-F1, Cohen's κ, confusion matrix. A smaller "nano" model is run over the same set as a comparison.
Computes SupportRate (share of non-neutral comments that are positive) per candidate, overall and per platform → support_rate_by_candidate.xlsx.

Validation (n=300): GPT-4.1-mini — accuracy 0.69, macro-F1 0.67, κ 0.51.

3 · 03_analysis_results
Merges elections_results × se_wifi_merged × support_rate_by_candidate × engagement (fb_engagement_stats_final, tiktok_all_candidates_summary), matching on TERYT codes and normalized candidate names → merged_elections_se_support.xlsx.
Builds an Activity composite (avg likes + comments + shares), log-transforms it, and forms the Activity × SupportRate interaction.
run_reg() fits OLS of VoteShare on log(Activity), SupportRate, their interaction, female, list position, and SE controls, with candidate-clustered standard errors; reports marginal effects at the mean.
Robustness models: comments-only, FB-only, TikTok-only subsample, angry-reaction share, negative_rate, net_sentiment.
Diagnostics: VIF, residual-vs-fitted and Q–Q plots.
LASSO: LassoCV (standardized features, 10-fold CV) on powiat-level Konfederacja vote share for variable selection, with coefficient-path and importance plots.
Reproducing
1. Environment

Python 3 / Google Colab. Install:

bash
pip install pandas numpy requests openpyxl openai scikit-learn statsmodels matplotlib geopandas
2. Credentials (do not hardcode)
python
import os
TIKTOK_CLIENT_KEY    = os.environ["TIKTOK_CLIENT_KEY"]
TIKTOK_CLIENT_SECRET = os.environ["TIKTOK_CLIENT_SECRET"]
OPENAI_API_KEY       = os.environ["OPENAI_API_KEY"]

In Colab use google.colab.userdata. Requires TikTok Research API access and an OpenAI API key.

3. Provide the raw inputs

Place these in MyDrive/Thesis/ (the notebooks read them by name):

File	What it is
Facebook+Tiktol.xlsx	master candidate list: names, districts, list position, gender, FB/TikTok URLs
FB_posts.json	scraped Facebook posts
Mentzen_FB.xlsx, Wilk_FB.xlsx, Zajaczkowska_FB.xlsx, FB_Comments_rest.xlsx, fb_comments_ad1–4.xlsx	Facebook comment exports
elections_raw.xlsx	official PKW returns (multi-sheet)
~17 GUS SE tables	bezrobotni.xlsx, Dochody na 1 mieszkanca.xlsx, Dochody Powiatów.xlsx, ludnosc.xlsx, mediana wieku.xlsx, Przestepstwa.xlsx, …
16 *_zasiegi.xlsx	WiFi/broadband coverage, one per voivodeship
vote_share.xlsx	powiat-level Konfederacja vote share (maps + LASSO)

TikTok content is collected via API, so no raw TikTok file is needed beyond the candidate list.

4. Run order and hand-offs

Run the three notebooks top-to-bottom in sequence. The pipeline passes data through Drive:

01_data_collection
   ├─ tiktok_all_candidates_summary.xlsx
   ├─ fb_posts.xlsx / fb_comments.xlsx / fb engagement stats
   ├─ elections_results.xlsx
   └─ se_wifi_merged.xlsx
        │   (manual step: clean comment files, save as
        │    FINAL_fb_comments.xlsx and FINAL_Tiktok_comments_FINAL.xlsx
        │    under Thesis/LLM/; save engagement as *_final.xlsx)
        ▼
02_llm_classification
   └─ support_rate_by_candidate.xlsx   (→ copy to Thesis/Analysis/)
        ▼
03_analysis_results
   ├─ merged_elections_se_support.xlsx
   └─ regression tables, LASSO output, figures

Manual hand-offs to watch for: notebook 2 reads FINAL_fb_comments.xlsx / FINAL_Tiktok_comments_FINAL.xlsx (cleaned versions of the comment files written by notebook 1), and notebook 3 reads fb_engagement_stats_final.xlsx and files from Thesis/Analysis/. Rename/move these between steps, or edit the paths to point at the notebook-1 outputs directly.

5. Notes
Raw social media and API-collected data are not redistributed — the repo is code + methodology; supply your own inputs.
Add a .gitignore excluding *.xlsx, *.json, and secrets before pushing.
