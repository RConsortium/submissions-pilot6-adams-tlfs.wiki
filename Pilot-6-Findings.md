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
