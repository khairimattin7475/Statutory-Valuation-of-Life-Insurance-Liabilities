# Statutory Valuation of Life Insurance Liabilities - EXCEL

## Project Overview

This project develops an Excel-based actuarial valuation of life
insurance liabilities using policyholder data, the DGI 1996 mortality
table, and an annual interest rate of 4%.

The workbook covers three life insurance product categories: - Whole
Life - Endowment - Term Insurance

For each product category, the workbook calculates actuarial values and
policy reserves at a specified duration since policy inception. It also
provides an overall policyholder listing and a mortality/commutation
table used as the valuation basis.

## Project Objectives

-   Organise policyholder records according to life insurance product
    and policy code.
-   Apply the DGI 1996 mortality table at 4% interest per annum as the
    mortality and interest basis.
-   Calculate the actuarial present value of insurance benefits and the
    corresponding net premium.
-   Calculate policy reserves at time (t) for whole life, endowment, and
    term insurance policies.
-   Summarise reserve results for the different insurance product
    categories.

## Workbook Structure

The Excel workbook contains five worksheets:

  -----------------------------------------------------------------------
  Worksheet                           Description
  ----------------------------------- -----------------------------------
  `POLICYHOLDER`                      Master listing of policyholder
                                      records, policy details, policy
                                      codes, and counts by insurance
                                      type.

  `DGI1996`                           DGI 1996 mortality table and
                                      actuarial commutation functions,
                                      using a 4% annual interest rate.

  `WHOLE LIFE`                        Actuarial valuation and reserve
                                      calculations for whole life
                                      policies.

  `ENDOWMENT`                         Actuarial valuation and reserve
                                      calculations for endowment
                                      policies.

  `TERM`                              Actuarial valuation and reserve
                                      calculations for term insurance
                                      policies.
  -----------------------------------------------------------------------

## Insurance Products and Policy Types

Each of the three product categories includes the following policy
types:

  -----------------------------------------------------------------------
  Policy type                         Description
  ----------------------------------- -----------------------------------
  Non-participating                   Policies classified as
                                      non-participating.

  Participating -- SRB                Participating policies with Simple
                                      Reversionary Bonus (SRB).

  Participating -- CRB                Participating policies with
                                      Compound Reversionary Bonus (CRB).
  -----------------------------------------------------------------------

The policy codes used in the workbook are:

  -------------------------------------------------------------------------
  Product           Non-participating   Participating     Participating
                                        (SRB)             (CRB)
  ----------------- ------------------- ----------------- -----------------
  Whole Life        `WLNP`              `WLPS`            `WLPC`

  Endowment         `ENP`               `EPS`             `EPC`

  Term Insurance    `TNP`               `TPS`             `TPC`
  -------------------------------------------------------------------------

## Valuation Basis and Data

### Mortality and interest assumptions

-   **Mortality table:** DGI 1996
-   **Annual effective interest rate:** 4%
-   **Ultimate age ((`\omega`{=tex})):** 100, as specified in the
    mortality table worksheet

### Policy information

The policy records include fields such as: - Gender - Age at issue -
Policy code - Policy term, where applicable - Sum assured - Premium
term - Type and percentage of bonus, where applicable - Time since
inception, (t)

The workbook contains separate valuation worksheets for the three
insurance product categories. Individual policyholder names and records
are maintained in the Excel workbook and are not reproduced in this
README.

## Actuarial Method and Calculations

The `DGI1996` worksheet provides mortality rates and commutation
functions, including (D_x), (N_x), (S_x), (C_x), (M_x), and (R_x).

The product valuation worksheets contain calculations for:

-   **Actuarial present value of benefits (APV):** The present value of
    the insurance benefits under the relevant product.
-   **Annuity values:** Annuity factors used in the premium and reserve
    calculations.
-   **Net premium:** Net premium per RM1 sum assured.
-   **Future valuation values:** Values such as the benefit and annuity
    factors at the following policy duration.
-   **Policy reserve at time (t):** The reserve calculated at the
    specified time since policy inception.
-   **Average reserve:** The average reserve measure presented in each
    product worksheet.

The whole life worksheet includes whole-life benefit and annuity
notation, while the endowment and term worksheets include term-based
benefit and annuity calculations. The worksheets also contain fields
labelled `FPT` and `Zilmer` for the corresponding valuation
calculations.

## Tools Used

-   **Microsoft Excel** -- Policy data organisation, actuarial formulas,
    mortality/commutation calculations, and reserve valuation.

## Repository Structure

``` text
.
├── README.md
└── Statutory Valuation of Life Insurance Liabilities.xlsx
```

## How to Use

1.  Clone or download this repository.
2.  Open `Statutory Valuation of Life Insurance Liabilities.xlsx` in
    Microsoft Excel or a compatible spreadsheet application.
3.  Review the `POLICYHOLDER` worksheet for the policy records and
    policy classifications.
4.  Review `DGI1996` for the mortality table and interest assumption.
5.  Open `WHOLE LIFE`, `ENDOWMENT`, or `TERM` to examine the actuarial
    valuation and reserve calculations for each product.

## Important Notes

-   The valuation results depend on the mortality table, interest rate,
    policy information, and formulas contained in the workbook.
-   This repository documents an Excel-based actuarial project. The
    presence of a statutory valuation title does not, by itself,
    establish that the workbook satisfies any particular regulator's
    reporting requirements.
-   The workbook contains policyholder-level information. Before
    publishing it publicly, ensure that you have permission to share the
    data and remove or anonymise personal or confidential information
    where necessary.
-   This project is for academic and learning purposes and should not be
    treated as professional actuarial, insurance, or financial advice.
