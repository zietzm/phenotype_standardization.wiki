<!-- This document is processed by GitHub actions to make the wiki. Edits to
the wiki should be made in this document. Because we use Python to process
this into the complete wiki, curly braces must be doubled.
 -->

### Table of Contents

[Usage](#usage)<br/>

[SARS-CoV-2 infection test result](#sars-cov-2-infection-test-result)<br/>
[COVID-19 diagnosis](#covid-19-diagnosis)<br/>

[Albuminuria ](#albuminuria)<br/>
[Asthma ](#asthma)<br/>
[Cardiovascular disorders](#cardiovascular-disorders)<br/>
[Chronic kidney disease ](#chronic-kidney-disease)<br/>
[Chronic obstructive lung diseases ](#chronic-obstructive-lung-diseases)<br/>
[Coronary artery disease ](#coronary-artery-disease)<br/>
[Diabetes mellitus ](#diabetes-mellitus)<br/>
[Diabetic nephropathy ](#diabetic-nephropathy)<br/>
[Diabetic neuropathy ](#diabetic-neuropathy)<br/>
[Diabetic retinopathy ](#diabetic-retinopathy)<br/>
[Diabetic vasculopathy ](#diabetic-vasculopathy)<br/>
[Elevated plasma creatinine ](#elevated-plasma-creatinine)<br/>
[Heart failure ](#heart-failure)<br/>
[Hypertension ](#hypertension)<br/>
[Myocardial infarction ](#myocardial-infarction)<br/>
[Obesity ](#obesity)<br/>
[Proteinuria](#proteinuria)<br/>
[Reduced eGFR ](#reduced-egfr)<br/>
[Respiratory disorders](#respiratory-disorders)<br/>


[C-reactive protein](#c-reactive-protein)<br/>
[HbA1c](#hba1c)<br/>
[IL-6 ](#il-6)<br/>


[Drug exposures](#drug-exposures)<br/>

## Usage

Queries contain a user-defined SQL variable for date, `@date`, which must be set for the COVID tables.

```SQL
SET @date = CAST("2020-06-02" AS DATE)
```

In R, for example,

```R
date = '2020-06-02'

DBI::dbSendQuery(con, stringr::str_glue('SET @date = CAST("{date}" AS DATE)'))
```

Once the variable has been set, it should work for the current connection.
I make queries with, for example, the following:

```R
sql_to_tibble <- function(sql_code, .con = con) {
    sql_code %>%
        dbplyr::sql %>%
        dbplyr::tbl(src = .con) %>%
        tibble::as_tibble
}
```

For example:

```R
obese_by_bmi <- '
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_vitals_noname
    WHERE bmi > 30 AND date_retrieved = @date
    ' %>%
    sql_to_tibble
```

---

## SARS-CoV-2 infection test result

RT-PCR tests for SARS-CoV-2 RNA

People receive multiple tests. The strategy here is to find the maximum test value for each person, then find the earliest date they received such a result.

```SQL
SELECT pat_mrn_id, MIN(result_date) AS cov_result_date, MAX(cov_pos) AS cov_pos
FROM (
    SELECT pat_mrn_id, result_date, CAST(ord_value LIKE "Detected%" AS DECIMAL(2, 0)) AS cov_pos
    FROM 1_covid_labs_noname
    WHERE date_retrieved = @date AND
        ord_value NOT IN ("Invalid", "Indeterminate", "Nasopharyngeal", "Not Given",
                          "Void", "See Comment", "Yes")
) AS all_test_patients
INNER JOIN (
    SELECT pat_mrn_id, MAX(CAST(ord_value LIKE "Detected%" AS DECIMAL(2, 0))) AS cov_pos
    FROM 1_covid_labs_noname
    WHERE date_retrieved = @date
    GROUP BY pat_mrn_id
) AS any_test_positive USING (pat_mrn_id, cov_pos)
GROUP BY pat_mrn_id
```

## COVID-19 diagnosis

Diagnosis codes for COVID-19

```SQL
SELECT pat_mrn_id, DATE(MIN(contact_date_string)) AS covid_diagnosis_date,
    CAST(1 AS DECIMAL(2, 0)) AS covid_diagnosed
FROM 1_covid_patients_noname
WHERE date_retrieved=@date AND covid_diagnosis = "Y"
GROUP BY pat_mrn_id
```

---

## Albuminuria 

(micro or macro)
\>= 2 elevated measurements of one of the following:
1. [LOINC 14956-7 (Microalbumin [Mass/time] in 24 hour Urine)](https://athena.ohdsi.org/search-terms/terms/3005577)
2. [LOINC 14957-5 (Microalbumin [Mass/volume] in Urine)](https://athena.ohdsi.org/search-terms/terms/3000034)
3. [LOINC 14958-3 (Microalbumin/Creatinine [Mass Ratio] in 24 hour Urine)](https://athena.ohdsi.org/search-terms/terms/3002827)

Reference ranges provided in the table.

```SQL
SELECT DISTINCT pat_mrn_id
FROM 1_covid_measurements_noname
WHERE date_retrieved = @date AND component_loinc_code IN (14956, 14957, 14958) AND
    ord_value REGEXP "^[<>=0-9\\.]+$" AND (
    (reference_unit IN ("mg/dL", "mg/24hr", "mcg/mg creat") AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 30) OR
    (reference_unit = "mg/L" AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 300)
)
GROUP BY pat_mrn_id
HAVING COUNT(DISTINCT result_date) >= 2

```
## Asthma 

Descendants of [SNOMED 195967001 (Asthma)](https://athena.ohdsi.org/search-terms/terms/317009), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 317009 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 317009 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 317009)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 317009
) AS asthma_patients

```
## Cardiovascular disorders

Broad category encompassing a large number of disorders.
Defined using diagnosis codes only.

Using descendants of [SNOMED 49601007 (Disorder of cardiovascular system)](https://athena.ohdsi.org/search-terms/terms/134057) with standard to non-standard mapping to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 134057 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 134057 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 134057)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 134057
) AS cv_disease_patients

```
## Chronic kidney disease 

Descendants of [SNOMED 709044004 (Chronic kidney disease)](https://athena.ohdsi.org/search-terms/terms/46271022), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM. Additionally we include decreased GFR and albuminuria (>= 2 above-normal measurements), defined above.

Source http://doi.org/10.1001/jama.2019.14745

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 46271022 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 46271022 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 46271022)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 46271022

    UNION ALL

    -- Albuminuria (>= 2 elevated measurements)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_measurements_noname
    WHERE date_retrieved = @date AND component_loinc_code IN (14956, 14957, 14958) AND
        ord_value REGEXP "^[<>=0-9\\.]+$" AND (
        (reference_unit IN ("mg/dL", "mg/24hr", "mcg/mg creat") AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 30) OR
        (reference_unit = "mg/L" AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 300)
    )
    GROUP BY pat_mrn_id
    HAVING COUNT(DISTINCT result_date) >= 2

    UNION ALL

    -- Reduced eGFR (< 60)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_measurements_noname
    WHERE date_retrieved = @date AND
        (component_loinc_code IN (48642, 48643, 88294, 50210) OR component_id = 10237) AND
        ord_num_value < 60
) AS chronic_kidney_disease_patients

```
## Chronic obstructive lung diseases 

Descendants of [SNOMED 13645005 (Chronic obstructive lung disease)](https://athena.ohdsi.org/search-terms/terms/255573), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 255573 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 255573 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 255573)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 255573
) AS chronic_obstructive_lung_disease_patients

```
## Coronary artery disease 

Descendants of [SNOMED 709044004 (Coronary arteriosclerosis)](https://athena.ohdsi.org/search-terms/terms/317576), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 317576 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 317576 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 317576)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 317576
) AS coronary_artery_disease_patients

```
## Diabetes mellitus 

Defined using descendants of [SNOMED 73211009 (Diabetes mellitus)](https://athena.ohdsi.org/search-terms/terms/201820), [ICD 10 CM E08-E13](https://www.icd10data.com/ICD10CM/Codes/E00-E89/E08-E13), or [HbA1c >= 6.5%](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3799221/).

HbA1c measured using any of the following:
1. [LOINC 4548-4 (Hemoglobin A1c/Hemoglobin.total in Blood)](https://athena.ohdsi.org/search-terms/terms/3004410) 
2. [LOINC 17856-6 (Hemoglobin A1c/Hemoglobin.total in Blood by HPLC)](https://athena.ohdsi.org/search-terms/terms/3005673) 
3. [LOINC 55454-3 (Deprecated Hemoglobin A1c in Blood)](https://athena.ohdsi.org/search-terms/terms/40758583) 

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From OMOP table (SNOMED)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id = 201820

    UNION ALL

    -- From COVID table (ICD10)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = @date AND (
        icd10_code LIKE "E08%" OR icd10_code LIKE "E09%" OR
        icd10_code LIKE "E10%" OR icd10_code LIKE "E11%" OR icd10_code LIKE "E13%"
    )

    UNION ALL

    -- From OMOP table (HbA1c >= 6.5)
    SELECT DISTINCT pat_mrn_id
    FROM measurement
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id IN (3004410, 3005673, 40758583) AND
        value_source_value REGEXP "^[<>%0-9\\.]+$" AND
        CAST(REPLACE(REPLACE(REPLACE(value_source_value, "<", ""), ">", ""), "%", "") AS DECIMAL(10, 5)) >= 6.5

    UNION ALL

    -- From COVID table (HbA1c >= 6.5)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_measurements_noname
    WHERE date_retrieved = @date AND component_loinc_code IN (4548, 17856) AND
        ord_value REGEXP "^[<>%0-9\\.]+$" AND
        CAST(REPLACE(REPLACE(REPLACE(ord_value, "<", ""), ">", ""), "%", "") AS DECIMAL(10, 5)) >= 6.5
) AS dm_patients

```
In the future, we could consider adding [(fasting) glucose measurements also](https://my.clevelandclinic.org/health/diseases/7104-diabetes-mellitus-an-overview/diagnosis-and-tests).
## Diabetic nephropathy 

Using the definitions above, define diabetic nephropathy as both albinuria and one of reduced eGFR or elevated plasma creatinine. Source https://doi.org/10.1038/nrendo.2013.184

Alternatively, diagnosis of descendants of [SNOMED CT 127013003 (Disorder of kidney due to diabetes mellitus)](https://athena.ohdsi.org/search-terms/terms/192279) or one of the following:

1. [ICD-10 CM E08.21 (Diabetes mellitus due to underlying condition with diabetic nephropathy)](https://athena.ohdsi.org/search-terms/terms/45533009)
2. [ICD-10 CM E09.21 (Drug or chemical induced diabetes mellitus with diabetic nephropathy)](https://athena.ohdsi.org/search-terms/terms/45552376)
3. [ICD-10 CM E10.21 (Type 1 diabetes mellitus with diabetic nephropathy)](https://athena.ohdsi.org/search-terms/terms/45552379)
4. [ICD-10 CM E11.21 (Type 2 diabetes mellitus with diabetic nephropathy)](https://athena.ohdsi.org/search-terms/terms/45591027)
5. [ICD-10 CM E13.21 (Other specified diabetes mellitus with diabetic nephropathy)](https://athena.ohdsi.org/search-terms/terms/45542741)

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- Albuminuria
    SELECT DISTINCT pat_mrn_id
    FROM (
        SELECT DISTINCT pat_mrn_id
        FROM 1_covid_measurements_noname
        WHERE date_retrieved = @date AND component_loinc_code IN (14957, 14956, 14958) AND
        ord_value REGEXP "^[<>=0-9\\.]+$" AND (
            (reference_unit IN ("mg/dL", "mg/24hr", "mcg/mg creat") AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 30) OR
            (reference_unit = "mg/L" AND CAST(REPLACE(REPLACE(REPLACE(ord_value, ">", ""), "<", ""), "=", "") AS DECIMAL(10, 5)) > 300)
        )
        GROUP BY pat_mrn_id
        HAVING COUNT(DISTINCT result_date) >= 2
    ) AS albuminuria_patients
    INNER JOIN (
        -- Increased plasma creatinine
        SELECT DISTINCT pat_mrn_id
        FROM 1_covid_measurements_noname
        INNER JOIN 1_covid_persons_noname USING (pat_mrn_id)
        WHERE date_retrieved = @date AND component_loinc_code = 2160 AND
            ord_value REGEXP "^[0-9\\.]+$" AND (
            (sex_desc = "Male" AND CAST(ord_value AS DECIMAL(10, 5)) > 1.3) OR
            (sex_desc = "Female" AND CAST(ord_value AS DECIMAL(10, 5)) > 1.2)
        )
        GROUP BY pat_mrn_id
        HAVING COUNT(DISTINCT result_date) >= 2

        UNION ALL

        -- Reduced eGFR
        SELECT DISTINCT pat_mrn_id
        FROM 1_covid_measurements_noname
        WHERE date_retrieved = @date AND ord_value REGEXP "^[0-9\\.]+$" AND
            (component_loinc_code IN (48642, 48643, 88294, 50210) OR component_id = 10237) AND
            ord_num_value < 60
    ) AS plasma_creatinine_egfr_patients USING (pat_mrn_id)

    UNION ALL

    -- Diagnosis codes of nephropathy
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = @date AND
        REPLACE(icd10_code, ",", "") IN ("E08.21", "E09.21", "E10.21", "E11.21", "E13.21")

    UNION ALL

    -- From OMOP table (descendants of 192279)
    SELECT DISTINCT pat_mrn_id
    FROM condition_occurrence
    INNER JOIN concept_ancestor ON condition_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 192279
) as diabetic_nephropathy_patients

```
## Diabetic neuropathy 

Using a single diagnosis of any descendant of [SNOMED CT 422088007 (Disorder of nervous system due to diabetes mellitus)](https://athena.ohdsi.org/search-terms/terms/443730) or ICD-10 CM terms containing "neuropathy" within the ICD-10 CM diabetes mellitus range ([E08, E09, E10, E11, E13](https://www.icd10data.com/ICD10CM/Codes/E00-E89/E08-E13)). 

Note: there are a lot of ICD-10 CM codes describing diabetic neuropathy (22 used in the COVID table alone as of June 10), so I chose not to list them explicitly.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = @date AND icd10_desc LIKE "%neuropathy%" AND
        (icd10_code LIKE "E08%" OR icd10_code LIKE "E09%" OR icd10_code LIKE "E10%" OR
         icd10_code LIKE "E11%" OR icd10_code LIKE "E13%")

    UNION ALL

    SELECT DISTINCT pat_mrn_id
    FROM condition_occurrence
    INNER JOIN concept_ancestor ON condition_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 443730
) AS diabetic_neuropathy_patients

```
## Diabetic retinopathy 

Using a single diagnosis of any descendant of [SNOMED CT 4855003 (Retinopathy due to diabetes mellitus)](https://athena.ohdsi.org/search-terms/terms/4174977) or ICD-10 CM terms containing "retinopathy" but not "without retinopathy" within the ICD-10 CM diabetes mellitus range ([E08, E09, E10, E11, E13](https://www.icd10data.com/ICD10CM/Codes/E00-E89/E08-E13)). 

Note: there are a lot of ICD-10 CM codes describing diabetic retinopathy (93 used in the COVID table alone as of June 10), so I chose not to list them explicitly.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = @date AND icd10_desc LIKE "%retinopathy%" AND
        icd10_desc NOT LIKE "%without retinopathy%" AND (
            icd10_code LIKE "E08%" OR icd10_code LIKE "E09%" OR
            icd10_code LIKE "E10%" OR icd10_code LIKE "E11%" OR
            icd10_code LIKE "E13%"
        )

    UNION ALL

    SELECT DISTINCT pat_mrn_id
    FROM condition_occurrence
    INNER JOIN concept_ancestor ON condition_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 4174977
) AS diabetic_retinopathy_patients

```
## Diabetic vasculopathy 

Using a single diagnosis of any descendant of [SNOMED CT 421895002 (Peripheral vascular disorder due to diabetes mellitus)](https://athena.ohdsi.org/search-terms/terms/321822) or ICD-10 CM terms containing "peripheral angiopathy" or "circulatory complications" within the ICD-10 CM diabetes mellitus range ([E08, E09, E10, E11, E13](https://www.icd10data.com/ICD10CM/Codes/E00-E89/E08-E13)). This corresponds to suffixes 51, 52, and 59 in the diabetes mellitus range of ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_patients_noname
    WHERE date_retrieved = @date AND
        REPLACE(icd10_code, ",", "") REGEXP "^E(08|09|10|11|13).(51|52|59)$"

    UNION ALL

    SELECT DISTINCT pat_mrn_id
    FROM condition_occurrence
    INNER JOIN concept_ancestor ON condition_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 321822
) AS diabetic_vasculopathy_patients

```
## Elevated plasma creatinine 

\>= 2 elevated (wrt adult and sex reference) measurements of 

* [LOINC 2160-0 (Creatinine [Mass/volume] in Serum or Plasma)](https://athena.ohdsi.org/search-terms/terms/3016723)

Abnormal for males >= 1.3 mg/dL, females >= 1.2 mg/dL (conservatively since reference for age < 60 females is 0.6 - 1.1 mg/dL)

Source for reference ranges https://labtestsonline.org/tests/creatinine

```SQL
SELECT DISTINCT pat_mrn_id
FROM 1_covid_measurements_noname
INNER JOIN 1_covid_persons_noname USING (pat_mrn_id)
WHERE date_retrieved = @date AND component_loinc_code = 2160 AND
    ord_value REGEXP "^[0-9\\.]+$" AND (
    (sex_desc = "Male" AND CAST(ord_value AS DECIMAL(10, 5)) > 1.3) OR
    (sex_desc = "Female" AND CAST(ord_value AS DECIMAL(10, 5)) > 1.2)
)
GROUP BY pat_mrn_id
HAVING COUNT(DISTINCT result_date) >= 2

```
## Heart failure 

Descendants of [SNOMED 84114007 (Heart failure)](https://athena.ohdsi.org/search-terms/terms/316139), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 316139 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 316139 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 316139)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 316139
) AS heart_failure_patients

```
## Hypertension 

Defined using diagnosis codes only (per suggestion by J.Z.)

Using descendants of [SNOMED 38341003 (Hypertensive disorder)](https://athena.ohdsi.org/search-terms/terms/316866) with standard to non-standard mapping to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 316866 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 316866 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 316866)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 316866
) AS hypertensive_patients

```
## Myocardial infarction 

Descendants of [SNOMED 22298006 (Myocardial infarction)](https://athena.ohdsi.org/search-terms/terms/4329847), from OMOP table directly and from the COVID table mapped using standard-to-non-standard map from SNOMED CT to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 4329847 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 4329847 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 4329847)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 4329847
) AS myocardial_infarction_patients

```
## Obesity 

[BMI >= 30](https://www.cdc.gov/obesity/adult/defining.html), descendants of [SNOMED 414915002 (Obese)](https://athena.ohdsi.org/search-terms/terms/4215968), [BMI percentile >= 95%](https://www.cdc.gov/obesity/childhood/defining.html). Measurements 2019 or later.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (BMI > 30)
    SELECT DISTINCT pat_mrn_id
    FROM 1_covid_vitals_noname
    WHERE date_retrieved=@date AND bmi >= 30

    UNION ALL

    -- From OMOP table (BMI > 30)
    SELECT DISTINCT pat_mrn_id
    FROM measurement
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id = 3038553 AND measurement_date >= "2019-01-01" AND
        value_as_number >= 30

    UNION ALL

    -- From OMOP table (diagnosis code descendant of 4215968)
    SELECT DISTINCT pat_mrn_id
    FROM observation
    INNER JOIN concept_ancestor ON observation_concept_id = descendant_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id = 4215968

    UNION ALL

    -- From OMOP table (BMI percentile > 95%)
    SELECT DISTINCT pat_mrn_id
    FROM measurement
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE measurement_concept_id = 40762636 AND measurement_date >= "2019-01-01" AND
        value_as_number >= 95
) AS ob_patients

```
## Proteinuria

Descendants of [SNOMED 29738008 (Proteinuria)](https://athena.ohdsi.org/search-terms/terms/75650) or protein urine tests with results: [>14 mg/dl for random/point-of-care urine test](https://medlineplus.gov/ency/article/003580.htm) or >150 mg/dl for 24 tests where the reference value is <= 150 mg/dl or [results listed as 1+, 2+, or 3+](https://pedclerk.uchicago.edu/page/urinalysis-what-does-it-all-mean) on a dipstick test

Note: the `component_id` is not a one-to-one map with `component_loinc_code`, so we defined using `component_id` and [LOINC 2890-2 (Protein/Creatinine [Mass Ratio] in Urine)](https://athena.ohdsi.org/search-terms/terms/3001582)

| component_id|component_name              |
|------------:|:---------------------------|
|        22285|URINE PROTEIN POC {NYP}     |
|        58040|URINE PROTEIN {NYP}         |
|        28886|URINE PROTEIN RANDOM {NYP}  |
|        28894|URINE PROTEIN 24 HOUR {NYP} |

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
    WHERE date_retrieved = @date AND (
        -- Dipstick urine protein test
        (component_id = 22285 AND ord_value IN ("1+", "2+", "3+")) OR
        -- Point-of-care protein urine test strip
        (component_id = 58040 AND ord_value IN ("30", "100", "300", ">300", ">=300", ">=500", ">=1000")) OR
        -- Random urine protein test (> 14 mg/dl)
        (component_id = 28886 AND ord_value REGEXP "^[<>0-9\\.]+$" AND CAST(REPLACE(REPLACE(ord_value, "<", ""), ">", "") AS DECIMAL(10, 5)) > 14) OR
        -- 24 hour urine protein (> 150 mg/24hr is the listed reference)
        (component_id = 28894 AND ord_value REGEXP "^[0-9\\.]+$" AND CAST(ord_value AS DECIMAL(10, 5)) > 150) OR
        -- Protein/creatinine ratio (reference is <=0.2 mg/mg or <=200 mg/g)
        (component_loinc_code = 2890 AND component_name != "PROTEIN TOTAL, URINE {{EXT}}" AND
         ord_value NOT IN ("NCAL", "NOTE", "Cannot Calculate") AND (
             (reference_unit = "mg/g creat" AND ord_num_value > 200) OR
             (reference_unit = "mg/mg creat" AND ord_value REGEXP "^[0-9\\.]+$" AND CAST(ord_value AS DECIMAL(10, 5)) > 0.2)
         )
        )
    )
) AS proteinuria_patients

```
## Reduced eGFR 

One abnormally high estimate of one of the following:
1. [LOINC 48642-3 (Glomerular filtration rate/1.73 sq M.predicted among non-blacks [Volume Rate/Area] in Serum, Plasma or Blood by Creatinine-based formula (MDRD))](https://athena.ohdsi.org/search-terms/terms/3049187)
2. [LOINC 48643-1 (Glomerular filtration rate/1.73 sq M.predicted among blacks [Volume Rate/Area] in Serum, Plasma or Blood by Creatinine-based formula (MDRD))](https://athena.ohdsi.org/search-terms/terms/3053283)
3. [LOINC 88294-4 (Glomerular filtration rate/1.73 sq M.predicted among non-blacks [Volume Rate/Area] in Serum, Plasma or Blood by Creatinine-based formula (CKD-EPI))](https://athena.ohdsi.org/search-terms/terms/36303797)
4. [LOINC 50210-4 (Glomerular filtration rate/1.73 sq M.predicted [Volume Rate/Area] in Serum, Plasma or Blood by Cystatin-based formula)](https://athena.ohdsi.org/search-terms/terms/3029859)

All GFR estimates used below have >= 60 as the reference range.

```SQL
SELECT DISTINCT pat_mrn_id, reduced_egfr AS risk_factor, @date AS date_retrieved
FROM 1_covid_measurements_noname
WHERE date_retrieved = @date AND ord_value REGEXP "^[0-9\\.]+$" AND
    (component_loinc_code IN (48642, 48643, 88294, 50210) OR component_id = 10237) AND
    ord_num_value < 60

```
## Respiratory disorders

Broad category encompassing a large number of disorders.
Defined using diagnosis codes only.

Using descendants of [SNOMED 50043002 (Disorder of respiratory system)](https://athena.ohdsi.org/search-terms/terms/320136) with standard to non-standard mapping to ICD-10 CM.

```SQL
SELECT DISTINCT pat_mrn_id
FROM (
    -- From COVID table (descendants of OMOP 320136 mapped to ICD-10 CM)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN concept_relationship ON descendant_concept_id = concept_id_1
    INNER JOIN concept ON concept_id_2 = concept_id
    INNER JOIN 1_covid_patients_noname ON concept_code = REPLACE(icd10_code, ",", "")
    WHERE ancestor_concept_id = 320136 AND
        relationship_id IN ("Included in map from", "Mapped from") AND
        vocabulary_id = "ICD10CM" AND date_retrieved = @date

    UNION ALL

    -- From OMOP table (descendants of OMOP 320136)
    SELECT DISTINCT pat_mrn_id
    FROM concept_ancestor
    INNER JOIN condition_occurrence ON descendant_concept_id = condition_concept_id
    INNER JOIN 1_covid_patient2person using (person_id)
    WHERE ancestor_concept_id = 320136
) AS respiratory_disease_patients

```


---

## C-reactive protein

This finds each person's first C-reactive protein measurement since March 01, 2020 using either of the following measurements:

1. [LOINC 1988-5 (C reactive protein [Mass/volume] in Serum or Plasma)](https://athena.ohdsi.org/search-terms/terms/3020460)
2. [LOINC 30522-7 (C reactive protein [Mass/volume] in Serum or Plasma by High sensitivity method)](https://athena.ohdsi.org/search-terms/terms/3010156)

Since the measurements use both mg/dL and mg/L, this returns all values converted to **mg/L**.

```SQL
SELECT
    pat_mrn_id,
    CASE
        WHEN reference_unit = "mg/L" THEN CAST(REPLACE(REPLACE(ord_value, ">", ""), "<", "") AS DECIMAL(10, 5))
        WHEN reference_unit = "mg/dL" THEN 10 * CAST(REPLACE(REPLACE(ord_value, ">", ""), "<", "") AS DECIMAL(10, 5))
    END AS measurement_value
FROM 1_covid_measurements_noname
INNER JOIN (
    -- Only one measurement from the earliest time for that person (ensuring correct component again,
    --  since multiple measurements may come back at the same time)
    SELECT pat_mrn_id, MIN(order_proc_id) AS order_proc_id
    FROM 1_covid_measurements_noname
    INNER JOIN (
        -- Only measurements at the earliest time recorded (still possibly multiple)
        SELECT pat_mrn_id, MIN(result_time) AS result_time
        FROM 1_covid_measurements_noname
        WHERE date_retrieved = @date AND component_loinc_code IN (1988, 30522) AND
            result_date > "2020-03-01" AND ord_value REGEXP "^[<>0-9\\.]+$" AND
            reference_unit IN ("mg/L", "mg/dL")
        GROUP BY pat_mrn_id
    ) AS first_measurements USING (pat_mrn_id, result_time)
    WHERE date_retrieved = @date AND component_loinc_code IN (1988, 30522) AND
        ord_value REGEXP "^[<>0-9\\.]+$" AND reference_unit IN ("mg/L", "mg/dL")
    GROUP BY pat_mrn_id
) AS distinct_first_time_measurements USING (pat_mrn_id, order_proc_id)
WHERE date_retrieved = @date AND component_loinc_code IN (1988, 30522) AND
    ord_value REGEXP "^[<>0-9\\.]+$" AND reference_unit IN ("mg/L", "mg/dL")

```
## HbA1c

This finds each person's first HbA1c since February 01, 2020 (first date available in the tables from Epic) using either of the following measurements:

1. [LOINC 4548-4 (Hemoglobin A1c/Hemoglobin.total in Blood)](https://athena.ohdsi.org/search-terms/terms/3004410)
2. [LOINC 17856-6 (Hemoglobin A1c/Hemoglobin.total in Blood by HPLC)](https://athena.ohdsi.org/search-terms/terms/3005673)

This differs from the use of HbA1c in the definition for diabetes mellitus in that it looks exclusively at the first measurement in Epic (COVID) tables, rather than a single diabetic-range measurement in either OMOP or Epic (COVID) tables.

```SQL
SELECT
    pat_mrn_id,
    CAST(REPLACE(REPLACE(REPLACE(ord_value, "<", ""), ">", ""), "%", "") AS DECIMAL(10, 5)) AS measurement_value
FROM 1_covid_measurements_noname
INNER JOIN (
    -- Only one measurement from the earliest time for that person (ensuring correct component again,
    --  since multiple measurements may come back at the same time)
    SELECT pat_mrn_id, MIN(order_proc_id) AS order_proc_id
    FROM 1_covid_measurements_noname
    INNER JOIN (
        SELECT pat_mrn_id, MIN(result_time) AS result_time
        FROM 1_covid_measurements_noname
        WHERE date_retrieved = @date AND component_loinc_code IN (4548, 17856) AND
            ord_value REGEXP "^[<>%0-9\\.]+$"
        GROUP BY pat_mrn_id
    ) AS first_measurements USING (pat_mrn_id, result_time)
    WHERE date_retrieved = @date AND component_loinc_code IN (4548, 17856) AND
        ord_value REGEXP "^[<>%0-9\\.]+$"
    GROUP BY pat_mrn_id
) AS distinct_first_time_measurements USING (pat_mrn_id, order_proc_id)
WHERE date_retrieved = @date AND component_loinc_code IN (4548, 17856) AND
    ord_value REGEXP "^[<>%0-9\\.]+$"

```
## IL-6 

This finds each person's first IL-6 measurement since March 01, 2020 using [LOINC 26881-3 (Interleukin 6 [Mass/volume] in Serum or Plasma)](https://athena.ohdsi.org/search-terms/terms/3023091). 

There are a couple different tests in our data that use this code. The overwhelming majority are two tests with the same reference values (<=5), so I restrict to these.

```SQL
SELECT
    pat_mrn_id,
    CAST(REPLACE(REPLACE(ord_value, ">", ""), "<", "") AS DECIMAL(10, 5)) AS measurement_value
FROM 1_covid_measurements_noname
INNER JOIN (
    -- Only one measurement from the earliest time for that person (ensuring correct component again,
    --  since multiple measurements may come back at the same time)
    SELECT pat_mrn_id, MIN(order_proc_id) AS order_proc_id
    FROM 1_covid_measurements_noname
    INNER JOIN (
        SELECT pat_mrn_id, MIN(result_time) AS result_time
        FROM 1_covid_measurements_noname
        WHERE date_retrieved = @date AND component_loinc_code = 26881 AND
            ref_normal_vals IN ("<=5", "<=5.0") AND result_date > "2020-03-01" AND
            ord_value REGEXP "^[<>0-9\\.]+$"
        GROUP BY pat_mrn_id
    ) AS first_measurements USING (pat_mrn_id, result_time)
    WHERE date_retrieved = @date AND component_loinc_code = 26881 AND
        ref_normal_vals IN ("<=5", "<=5.0") AND ord_value REGEXP "^[<>0-9\\.]+$"
    GROUP BY pat_mrn_id
) AS distinct_first_time_measurements USING (pat_mrn_id, order_proc_id)
WHERE date_retrieved = @date AND component_loinc_code = 26881 AND
    ord_value REGEXP "^[<>0-9\\.]+$"

```


---

## Drug exposures

Reasonably fast query for drugs using descendants from ATC.

Showing an example for exposures to [ACEi](https://athena.ohdsi.org/search-terms/terms/21601784) or [ARB](https://athena.ohdsi.org/search-terms/terms/21601823). I use the following definitions:

| Name | ATC code | OMOP concept_id | Link |
| --- | --- | --- | ----- |
| ACE inhibitors, plain | C09AA | 21601784 | https://athena.ohdsi.org/search-terms/terms/21601784 |
| Angiotensin II receptor blockers (ARBs), plain | C09CA | 21601823 | https://athena.ohdsi.org/search-terms/terms/21601823 |
| CALCIUM CHANNEL BLOCKERS | C08 | 21601744 | https://athena.ohdsi.org/search-terms/terms/21601744 |
| BETA BLOCKING AGENTS | C07 | 21601664 | https://athena.ohdsi.org/search-terms/terms/21601664 |
| digoxin; systemic | C01AA05 | 21600234 | https://athena.ohdsi.org/search-terms/terms/21600234 |
| cetirizine; oral | R06AE07 | 21603497 | https://athena.ohdsi.org/search-terms/terms/21603497 |
| diphenhydramine; oral, rectal | R06AA02 | 21603448 | https://athena.ohdsi.org/search-terms/terms/21603448 |
| INSULINS AND ANALOGUES | A10A | 21600713 | https://athena.ohdsi.org/search-terms/terms/21600713 |

```SQL
SELECT DISTINCT pat_mrn_id, ancestor_concept_id AS drug_class_concept_id,
    descendant_concept_id AS drug_concept_id
FROM (
    # From OMOP table
    SELECT DISTINCT pat_mrn_id, ancestor_concept_id, descendant_concept_id
    FROM concept_ancestor
    INNER JOIN drug_era ON descendant_concept_id = drug_concept_id
    INNER JOIN 1_covid_patient2person USING (person_id)
    WHERE ancestor_concept_id in (21601784, 21601823) AND (
        YEAR(drug_era_start_datetime) >= 2019 OR YEAR(drug_era_end_datetime) >= 2019
    )

    UNION ALL

    # From COVID table
    SELECT DISTINCT pat_mrn_id, ancestor_concept_id, descendant_concept_id
    FROM concept_ancestor
    INNER JOIN concept ON descendant_concept_id = concept_id
    INNER JOIN 1_covid_med_id2rxnorm ON concept_code = rxnorm
    INNER JOIN 1_covid_meds_noname USING (med_id)
    WHERE date_retrieved = @date AND ancestor_concept_id IN (21601784, 21601823) AND
        vocabulary_id = "RxNorm"
) AS drug_exposures
```
