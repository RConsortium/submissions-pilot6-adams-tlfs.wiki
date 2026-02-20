## ADQSCIBC

The R-generated ADQSCIBC matches the original ADQSCIBC from CDISC pilot
data, besides the following mismatches: there is an issue with the
original CDISC pilot dataset in which 10 LOCF-imputed values in `AVAL`
were not calculated correctly. An example of this issue can be seen in
the subject below (from the `QS` dataset where `QSTESTCD = CIBC`):

    qs %>%
      filter(USUBJID == "01-705-1310",
             QSTESTCD == "CIBIC") %>%
      select(USUBJID, QSSEQ, QSDTC, QSTESTCD, QSSTRESN)

    ##       USUBJID QSSEQ      QSDTC QSTESTCD           QSSTRESN
    ## 1 01-705-1310  6001 2013-12-26    CIBIC   4.00000000000000
    ## 2 01-705-1310  6002 2014-01-23    CIBIC   3.00000000000000

In the CDISC `ADQSCIBC` dataset, the Week 16 and Week 24 results are
imputed using values from the record with `QSSEQ = 6002`. For this
record, `QS.QSSTRESN = 3`; however, in the CDISC `ADQSCIBC` dataset, the
corresponding `AVAL` is recorded as 4.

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

In the R-generated dataset, `AVAL` is set to 3, as expected:

    adcibc %>%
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
    ## 3    3  6002
    ## 4    3  6002
