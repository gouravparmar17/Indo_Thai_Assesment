INDO THAI – QUANT ANALYST ASSESSMENT
Corporate Announcement Event Study

PROJECT OVERVIEW
----------------
This project analyzes the relationship between corporate announcements and stock-market behavior for five Indian companies:

- RELIANCE
- HDFCBANK
- NYKAA
- HAL
- RVNL

The analysis uses corporate announcement data and one-minute OHLCV market data to measure short-term price reactions, trading-volume changes, intraday price range, longer-term drift, and post-earnings announcement drift (PEAD).


APPROACH
--------
1. Cleaned and validated the announcement and one-minute market data.

2. Used DissemDT as the primary announcement timestamp, with DT_TM as a fallback.

3. Aligned each announcement with the first valid one-minute market bar at or after dissemination.

4. Excluded incomplete trading sessions from event-window calculations.

5. Clustered closely timed announcements from the same stock and subject to reduce double-counting.

6. Classified announcements into seven subject groups:
   - Financial Results
   - Orders / Contracts
   - Board / Management
   - Corporate Actions
   - Investor Relations
   - Strategic / M&A
   - Other

7. Measured price impact over:
   - 5 minutes
   - 30 minutes
   - 60 minutes
   - Announcement-day session close

8. Measured trading activity using a 30-minute event-volume ratio against a historical same-minute baseline.

9. Measured 30-minute intraday price range.

10. Measured post-event returns at:
    - D+1
    - D+5
    - D+10
    - D+20

11. Defined a strong-impact event as an absolute 60-minute return of at least 2%.

12. Compared announcement subjects using mean, median, sample size, confidence intervals, and the Kruskal-Wallis test.

13. Performed a dedicated Post-Earnings Announcement Drift (PEAD) analysis for Financial Results announcements.

14. Tested whether post-earnings returns continued in the same direction as the initial D0 reaction.

15. Used the Wilcoxon signed-rank test to evaluate whether post-earnings returns differed from zero.


KEY OUTPUTS
-----------
The analysis produces:

- Event-level results
- Subject-level summary statistics
- PEAD summary
- PEAD directional continuation
- PEAD statistical tests
- Stock-wise PEAD results
- Event-study visualizations


INSIGHTS PRESENTED
------------------
The accompanying screenshots/PDF present the main quantitative findings from the analysis, including:

- Announcement frequency by subject
- 60-minute price impact by subject
- Trading-volume response
- Stock-wise price impact
- Post-earnings drift across D0, D+1, D+5, D+10 and D+20

The conclusions are based on observed effect sizes, sample sizes and statistical evidence rather than statistical significance alone.


IMPORTANT LIMITATIONS
---------------------
The analysis identifies associations between announcements and market movements; it does not establish causation.

Stock prices may also be affected by broader market conditions, sector movements, other announcements, macroeconomic events, liquidity and other information released around the same time.

The announcement taxonomy and event-clustering rules are rule-based and may not perfectly capture every underlying information event.

The PEAD analysis is observational and should not be interpreted as proof of a profitable trading strategy.


REPRODUCIBILITY
---------------
The analysis was implemented in Python using:

- Pandas
- NumPy
- SciPy
- Matplotlib
- Google Colab
- Google Drive

The supplied assessment data was kept outside the public GitHub repository where redistribution was not permitted.


AUTHOR
------
Aayush Joshi
