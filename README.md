USE career_data;

-- 1. Master's ROI by Field Category (Completion-Adjusted)
SELECT
    degree_field_category,
    COUNT(*) AS program_count,
    ROUND(AVG(CAST(REPLACE(lifetime_roi, ',', '') AS DECIMAL(12,2))), 0) AS avg_lifetime_roi,
    ROUND(AVG(CAST(REPLACE(roi_weighted_completion, ',', '') AS DECIMAL(12,2))), 0) AS avg_roi_completion_adj,
    ROUND(AVG(CAST(REPLACE(all_years_tuition, ',', '') AS DECIMAL(12,2))), 0) AS avg_tuition
FROM freopp_roi
WHERE credential_level_desc = "Master's"
  AND lifetime_roi IS NOT NULL
  AND lifetime_roi != ''
GROUP BY degree_field_category
HAVING COUNT(*) >= 10
ORDER BY avg_roi_completion_adj DESC;

-- 2. Master's vs. Bachelor's Baseline Earnings (Ages 35 & 45)
SELECT
    degree_field_category,
    ROUND(AVG(CAST(REPLACE(est_earnings_age_35, ',', '') AS DECIMAL(12,2))), 0) AS masters_age_35,
    ROUND(AVG(CAST(REPLACE(est_cf_earnings_age_35, ',', '') AS DECIMAL(12,2))), 0) AS bachelors_baseline_age_35,
    ROUND(AVG(CAST(REPLACE(est_earnings_age_45, ',', '') AS DECIMAL(12,2))), 0) AS masters_age_45,
    ROUND(AVG(CAST(REPLACE(est_cf_earnings_age_45, ',', '') AS DECIMAL(12,2))), 0) AS bachelors_baseline_age_45
FROM freopp_roi
WHERE credential_level_desc = "Master's"
  AND est_earnings_age_45 IS NOT NULL
  AND est_earnings_age_45 != ''
GROUP BY degree_field_category
HAVING COUNT(*) >= 10
ORDER BY (masters_age_45 - bachelors_baseline_age_45) DESC;
