## ADQSCIBC

The R-generated ADQSCIBC matches the original ADQSCIBC from the CDISC
pilot data, besides the following mismatches: there is an issue with the
original CDISC pilot dataset in which 35 LOCF-imputed records were not
derived correctly. An example of this issue can be seen in the subject
below (from the `QS` dataset where `QSTESTCD = CIBC`):

    qs %>%
      filter(USUBJID == "01-705-1310",
             QSTESTCD == "CIBIC") %>%
      select(USUBJID, QSSEQ, QSDTC, QSTESTCD, QSSTRESN)

    ##       USUBJID QSSEQ      QSDTC QSTESTCD           QSSTRESN
    ## 1 01-705-1310  6001 2013-12-26    CIBIC   4.00000000000000
    ## 2 01-705-1310  6002 2014-01-23    CIBIC   3.00000000000000

In the CDISC `ADQSCIBC` dataset, the Week 16 and Week 24 results are
imputed using values from the record with `QSSEQ = 6002`. However, this
record has `ANL01FL` set to `NA`. However, this record has ANL01FL set
to NA. According to the SAP, the last observation carried forward should
be based specifically on the targeted assessments.

    adcibc_cdisc %>%
      filter(USUBJID == "01-705-1310") %>%
      select(USUBJID, AVISIT, AVISITN, ADT, AWTARGET, AWTDIFF, AWRANGE, DTYPE, ANL01FL, AVAL, QSSEQ) %>%
      arrange(AVISITN, ADT)

    ##       USUBJID  AVISIT AVISITN        ADT AWTARGET AWTDIFF AWRANGE DTYPE ANL01FL
    ## 1 01-705-1310  Week 8       8 2013-12-26       56       1    2-84             Y
    ## 2 01-705-1310  Week 8       8 2014-01-23       56      27    2-84              
    ## 3 01-705-1310 Week 16      16 2014-01-23      112      29  85-140  LOCF       Y
    ## 4 01-705-1310 Week 24      24 2014-01-23      168      85    >140  LOCF       Y
    ##   AVAL QSSEQ
    ## 1    4  6001
    ## 2    3  6002
    ## 3    4  6002
    ## 4    4  6002

In the R-generated dataset, the records are imputed correctly using
`QSSEQ = 6001`.

    adcibc %>%
      filter(USUBJID == "01-705-1310") %>%
      select(USUBJID, AVISIT, AVISITN, ADT, AWTARGET, AWTDIFF, AWRANGE, DTYPE, ANL01FL, AVAL, QSSEQ) %>%
      arrange(AVISITN, ADT)

    ##       USUBJID  AVISIT AVISITN        ADT AWTARGET AWTDIFF AWRANGE DTYPE ANL01FL
    ## 1 01-705-1310  Week 8       8 2013-12-26       56       1    2-84  <NA>       Y
    ## 2 01-705-1310  Week 8       8 2014-01-23       56      27    2-84  <NA>    <NA>
    ## 3 01-705-1310 Week 16      16 2013-12-26      112      57  85-140  LOCF       Y
    ## 4 01-705-1310 Week 24      24 2013-12-26      168     113    >140  LOCF       Y
    ##   AVAL QSSEQ
    ## 1    4  6001
    ## 2    3  6002
    ## 3    4  6001
    ## 4    4  6001

## ADVS

The R-generated ADVS matches the original ADVS from the CDISC
pilot data, besides the following mismatch for `End of Treatment` timepoint.
Per SAP, the last visit on or before
Week 24 visit should be used for the `End of Treatment` derivations.

In the CDISC `ADVS` dataset, 2 issues were observed in this derivation:

- Visits beyond Week 24 are considered (such as Week 26).
- Subjects with their last on-treatment visit from Week 2 were not considered.

An example of the first issue can be seen in the subject
below (from the `VS` dataset where `VSTESTCD = SYSBP` and `VSTPT = AFTER LYING DOWN FOR 5 MINUTES`):

    vs |> 
      filter(USUBJID == "01-701-1097",
      VSTESTCD == "SYSBP" & VSTPT == "AFTER LYING DOWN FOR 5 MINUTES") %>% 
      select(USUBJID, VSDY, VSDTC, VSTESTCD, VSSTRESN, VISIT, VISITNUM)


    ##        USUBJID VSDY      VSDTC VSTESTCD VSSTRESN               VISIT VISITNUM
    ## 1  01-701-1097   -9 2013-12-23    SYSBP      138         SCREENING 1      1.0
    ## 2  01-701-1097   -2 2013-12-30    SYSBP      131         SCREENING 2      2.0
    ## 3  01-701-1097    1 2014-01-01    SYSBP      128            BASELINE      3.0
    ## 4  01-701-1097   14 2014-01-14    SYSBP      121 AMBUL ECG PLACEMENT      3.5
    ## 5  01-701-1097   15 2014-01-15    SYSBP      124              WEEK 2      4.0
    ## 6  01-701-1097   29 2014-01-29    SYSBP      137              WEEK 4      5.0
    ## 7  01-701-1097   35 2014-02-04    SYSBP      132   AMBUL ECG REMOVAL      6.0
    ## 8  01-701-1097   42 2014-02-11    SYSBP      122              WEEK 6      7.0
    ## 9  01-701-1097   57 2014-02-26    SYSBP      136              WEEK 8      8.0
    ## 10 01-701-1097   85 2014-03-26    SYSBP      121             WEEK 12      9.0
    ## 11 01-701-1097  113 2014-04-23    SYSBP      132             WEEK 16     10.0
    ## 12 01-701-1097  141 2014-05-21    SYSBP      121             WEEK 20     11.0
    ## 13 01-701-1097  169 2014-06-18    SYSBP      137             WEEK 24     12.0
    ## 14 01-701-1097  190 2014-07-09    SYSBP      123             WEEK 26     13.0  

For this subject, th original CDISC `ADVS` dataset has identified the Week 26 assessment as the `End of Treatmment` visit.
In the updated `ADVS` dataset, the Week 24 assessment is used instead.

An example of the second issue can be seen in the subject
below (from the `VS` dataset where `VSTESTCD = SYSBP` and `VSTPT = AFTER LYING DOWN FOR 5 MINUTES`): 

    vs |> 
      filter(USUBJID == "01-701-1097",
      VSTESTCD == "SYSBP" & VSTPT == "AFTER LYING DOWN FOR 5 MINUTES") %>% 
      select(USUBJID, VSDY, VSDTC, VSTESTCD, VSSTRESN, VISIT, VISITNUM)
      
    ##       USUBJID VSDY      VSDTC VSTESTCD VSSTRESN       VISIT VISITNUM
    ## 1 01-701-1360   -7 2013-07-24    SYSBP      185 SCREENING 1        1
    ## 2 01-701-1360   -2 2013-07-29    SYSBP      178 SCREENING 2        2
    ## 3 01-701-1360    1 2013-07-31    SYSBP      188    BASELINE        3
    ## 4 01-701-1360   15 2013-08-14    SYSBP      164      WEEK 2        4
    ## 5 01-701-1360  196 2014-02-11    SYSBP      145   RETRIEVAL      201
    
In the original CDISC `ADVS` dataset, this subject does not have an `End of Treatment` visit for this parameter/position.
According to the SAP, retrieval visits are considered for selecting assessments for the week 24 visit window
(at least for `ADAS-COG` and `NPI-X.` endpoints).
In that case, the last result should be from the retrieval visit. However, these visits are excluded in the `ADVS` program.
For current subject, in the updated `ADVS` dataset, the Week 2 assessment is considered as the assessment for `End of Treatment`.

To correct the above findings, the `ADVS` dataset program line `filter_add` has been updated from

    advs_eot <- advs_avisit %>%
      derive_extreme_records(
        dataset_add = advs_avisit,
        by_vars = exprs(STUDYID, USUBJID, PARAMCD, ATPT),
        order = exprs(ADT, AVISITN, ATPTN, AVAL),
        mode = "last",
        filter_add = (AVISITN > 2),
        set_values_to = exprs(
          AVISIT = "End of Treatment",
          AVISITN = 99
        )
      )
  
to   

    advs_eot <- advs_avisit %>%
      derive_extreme_records(
        dataset_add = advs_avisit,
        by_vars = exprs(STUDYID, USUBJID, PARAMCD, ATPT),
        order = exprs(ADT, AVISITN, ATPTN, AVAL),
        mode = "last",
        filter_add = (AVISITN >= 2 & AVISITN <= 24),
        set_values_to = exprs(
          AVISIT = "End of Treatment",
          AVISITN = 99
        )
      )  

After correction, the CSR outputs Tables 14-7.01, 14-7.02 and 14-7.03
could be reproduced with the updated `ADVS` dataset.