# JMP Kaplan–Meier Tools

Two JSL scripts for **JMP** that add supplementary tables to Kaplan–Meier survival analyses.

The scripts are designed to be run on an already open **Survival** platform report in JMP.

## Scripts

### `JMPscript Nb_risk.jsl`

Adds a **Number at Risk** table to the Kaplan–Meier survival report.

When the script is launched, a dialog allows the user to define:

- Minimum time
- Maximum time
- Time interval
- Whether the last available value should be interpolated

The resulting table reports the number of subjects at risk for each group at the selected time points.

The script currently expects:

```text
Survival time column: Survival (months)
Grouping column: Cluster
```

The Number at Risk implementation was based on the discussion available on the JMP Community:

https://community.jmp.com/t5/Discussions/Risk-Table-of-KM-plot-on-JMP/m-p/777716

---

### `JMPscript OS_95CI.jsl`

Adds an **Overall Survival table with 95% Confidence Intervals** to the Kaplan–Meier survival report.

The script extracts the Kaplan–Meier survival estimate and standard error from the active JMP Survival platform and reports the survival percentage together with its 95% confidence interval.

The current script calculates Overall Survival at:

```text
60 months
```

and expects:

```text
Survival time column: Suivi_M
Grouping column: sH/sHNW
```

The output is displayed in the following format:

```text
Survival % (95% CI lower bound - 95% CI upper bound)
```

For example:

```text
85.32% (78.14-92.50)
```

## Requirements

These scripts were created using:

- **JMP Pro 18.2.0**
- JSL (JMP Scripting Language)

They are intended to be executed while a **Kaplan–Meier Survival platform** is open.

## Usage

1. Open your dataset in JMP.
2. Run a Kaplan–Meier analysis using **Analyze → Reliability and Survival → Survival**.
3. Keep the resulting Survival report open.
4. Open the desired `.jsl` script in JMP.
5. Run the script.
6. The additional table will be appended to the active Survival report.

For the Number at Risk script, specify the desired time range and interval in the dialog that appears when the script is executed.

## Important

The column names and time points used by these scripts are currently defined directly in the JSL code. The scripts are provided in their original form and are tailored to the datasets for which they were developed.

## Author

**Lorenzo Gherzi**

Created: May 17, 2025
