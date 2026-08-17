# E-Commerce-Daily-Revenue-Trend-Growth-Analysis-March-April-2026

## Objective:
Clean daily transaction data, remove short-term noise to identify macro trends, and calculate Month-over-Month (MoM) revenue growth.

## Tools Used:
Python, Pandas (.resample(), .rolling(), .pct_change()), Matplotlib.

## Visualization:
<img width="630" height="302" alt="Screenshot 2026-08-17 072949" src="https://github.com/user-attachments/assets/367b608e-11dd-4482-866d-29dfd5bcb2db" />

## Key Technical Steps:

### Time Indexing:
Set timestamp as the index (DatetimeIndex) to unlock time-based computations.

### Resampling:
Aggregated daily records into end-of-month buckets ('ME') to quantify overall revenue performance.

### Rolling Window:
Calculated a 7-day moving average (window=7) to smooth daily fluctuations and reveal true sales momentum.

### Growth Metrics:
Applied .pct_change() to calculate exact period-over-period percentage growth.

## Business Insights & Key Takeaways:

### Total Sales:
Revenue increased from $14,695 in March to $15,319 in April.

### MoM Growth:
Achieved a +4.25% Month-over-Month growth rate heading into Q2.

### Trend Analysis:
While daily sales fluctuate widely between ~$200 and ~$780 due to short-term spikes, the 7-day moving average confirms a steady upward trend peaking in mid-April before stabilizing above the $450/day baseline.

## Author
Sehrish Khalid
