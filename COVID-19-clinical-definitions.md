I find myself reusing the same definitions over and over, but often need to improve the definitions while making sure every project uses the same definition. This is an attempt to fix that.

### Table of Contents
  
[SARS-CoV-2 infection test result](#test)<br/>
[COVID-19 diagnosis](#diagnosis)<br/>
[Diabetes mellitus](#diabetes)<br/>
[Obesity](#obesity)<br/>

## SARS-CoV-2 infection test result <a name="test"/>

RT-PCR tests for SARS-CoV-2 RNA

People receive multiple tests. The strategy here is to find the maximum test value for each person, then find the earliest date they received such a result.

```SQL
SELECT pat_mrn_id, MIN(result_date) AS cov_result_date, MAX(cov_pos) AS cov_pos
FROM (
    SELECT pat_mrn_id, result_date, CAST(ord_value LIKE "Detected%" AS DECIMAL(2, 0)) AS cov_pos
    FROM 1_covid_labs_noname
    WHERE date_retrieved="{date}" AND 
        ord_value NOT IN ("Invalid", "Indeterminate", "Nasopharyngeal", "Not Given", 
                          "Void", "See Comment", "Yes")
) AS all_test_patients
INNER JOIN 
(
    SELECT pat_mrn_id, MAX(CAST(ord_value LIKE "Detected%" AS DECIMAL(2, 0))) AS cov_pos
    FROM 1_covid_labs_noname
    WHERE date_retrieved="{date}"
    GROUP BY pat_mrn_id
) AS any_test_positive USING (pat_mrn_id, cov_pos)
GROUP BY pat_mrn_id
```

## COVID-19 diagnosis <a name="diagnosis"/>

Diagnosis codes for COVID-19

```SQL
SELECT pat_mrn_id, DATE(MIN(contact_date_string)) AS covid_diagnosis_date, 
    CAST(1 AS DECIMAL(2, 0)) AS covid_diagnosed
FROM 1_covid_patients_noname
WHERE date_retrieved="{date}" AND covid_diagnosis = "Y"
GROUP BY pat_mrn_id
```

## Diabetes mellitus <a name="diabetes"/>

Defined using descendants of [OMOP 201820](https://athena.ohdsi.org/search-terms/terms/201820), [ICD 10 CM E08-E13](https://www.icd10data.com/ICD10CM/Codes/E00-E89/E08-E13), or [HbA1c >= 6.5%](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3799221/).

HbA1c measured using any of the following:
1. [LOINC 4548-4 (Hemoglobin A1c/Hemoglobin.total in Blood)](https://athena.ohdsi.org/search-terms/terms/3004410) 
2. [LOINC 17856-6 (Hemoglobin A1c/Hemoglobin.total in Blood by HPLC)](https://athena.ohdsi.org/search-terms/terms/3005673) 
3. [LOINC 55454-3 (Deprecated Hemoglobin A1c in Blood)](https://athena.ohdsi.org/search-terms/terms/40758583) 

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    # From OMOP table (SNOMED)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor 
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id = 201820

    UNION ALL

    # From COVID table (ICD10)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = "{date}" AND (
        icd10_code LIKE "E08%" OR icd10_code LIKE "E09%" OR 
        icd10_code LIKE "E10%" OR icd10_code LIKE "E11%" OR icd10_code LIKE "E13%"
    )

    UNION ALL 

    # From OMOP table (HbA1c >= 6.5)
    SELECT DISTINCT pat_mrn_id
    FROM measurement 
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id IN (3004410, 3005673, 40758583) AND 
        CAST(REPLACE(REPLACE(REPLACE(value_source_value, "<", ""), ">", ""), "%", "") 
             AS DECIMAL(4, 3)) >= 6.5

    UNION ALL

    # From COVID table (HbA1c >= 6.5)
    SELECT DISTINCT component_loinc_code
    FROM 1_covid_measurements_noname
    WHERE date_retrieved = "{date}" AND component_loinc_code IN (4548, 17856) AND
        CAST(REPLACE(REPLACE(REPLACE(ord_value, "<", ""), ">", ""), "%", "") 
             AS DECIMAL(4, 3)) >= 6.5
) AS dm_patients
```
In the future, we could consider adding [(fasting) glucose measurements also](https://my.clevelandclinic.org/health/diseases/7104-diabetes-mellitus-an-overview/diagnosis-and-tests).

## Obesity <a name="obesity"/>

[BMI >= 30](https://www.cdc.gov/obesity/adult/defining.html), descendants of [OMOP 4215968](https://athena.ohdsi.org/search-terms/terms/4215968), [BMI percentile >= 95%](https://www.cdc.gov/obesity/childhood/defining.html). Measurements 2019 or later.

```SQL
SELECT DISTINCT pat_mrn_id 
FROM (
    # From COVID table (BMI > 30)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_vitals_noname
    WHERE date_retrieved="{date}" AND bmi >= 30

    UNION ALL

    # From OMOP table (BMI > 30)
    SELECT DISTINCT pat_mrn_id
    FROM measurement
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id = 3038553 AND measurement_date >= "2019-01-01" AND 
        value_as_number >= 30

    UNION ALL

    # From OMOP table (diagnosis code descendant of 4215968)
    SELECT DISTINCT pat_mrn_id
    FROM observation 
    INNER JOIN concept_ancestor ON observation_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id = 4215968

    UNION ALL

    # From OMOP table (BMI percentile > 95%)
    SELECT DISTINCT pat_mrn_id
    FROM measurement
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id = 40762636 AND measurement_date >= "2019-01-01" AND 
        value_as_number >= 95 
) AS ob_patients
```

## Proteinuria <a name="proteinuria"/>

Descendants of [OMOP 75650](https://athena.ohdsi.org/search-terms/terms/75650) or protein urine tests with results: [>14 mg/dl for random/point-of-care urine test](https://medlineplus.gov/ency/article/003580.htm) or >150 mg/dl for 24 tests where the reference value is <= 150 mg/dl or [results listed as 1+, 2+, or 3+](https://pedclerk.uchicago.edu/page/urinalysis-what-does-it-all-mean) on a dipstick test

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    SELECT DISTINCT pat_mrn_id
    FROM condition_occurrence
    INNER JOIN concept_ancestor ON condition_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id = 75650

    UNION ALL

    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_measurements_noname
    WHERE date_retrieved = "{date}" AND (
        # Dipstick urine protein test
        (component_id = 22285 AND ord_value IN ("1+", "2+", "3+")) OR
        # Point-of-care protein urine test strip
        (component_id = 58040 AND ord_value IN ("30", "100", "300", ">300", ">=300", ">=500", ">=1000")) OR
        # Random urine protein test (> 14 mg/dl)
        (component_id = 28886 AND CAST(REPLACE(REPLACE(ord_value, "<", ""), ">", "") AS DECIMAL(10, 5)) > 14) OR
        # 24 hour urine protein (> 150 mg/24hr is the listed reference)
        (component_id = 28894 AND CAST(ord_value AS DECIMAL(10, 5)) > 150) OR
        # Protein/creatinine ratio (reference is <=0.2 mg/mg or <=200 mg/g)
        (component_loinc_code = 2890 AND component_name != "PROTEIN TOTAL, URINE {{EXT}}" AND 
         ord_value NOT IN ("NCAL", "NOTE", "Cannot Calculate") AND (
             (reference_unit = "mg/g creat" AND ord_num_value > 200) OR
             (reference_unit = "mg/mg creat" AND CAST(ord_value AS DECIMAL(5, 5)) > 0.2)
         )
        )
    )
) AS proteinuria_patients
```