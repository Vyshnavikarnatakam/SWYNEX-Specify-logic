# VLSI Design Internship — Task 01: Specify Logic

## Objective
Specify the logic for the fictional digital-controller practice case by documenting the truth table, assumptions, validation cases, and reproducible workflow.

## Supplied inputs
- `practice-data.csv`: 16 synthetic records and six fields.
- `data-dictionary.csv`: field descriptions.
- `validation-template.csv`: supplied validation-template structure.

The original files are preserved unchanged in this folder.

## Field meanings
- `case_id`: synthetic identifier; preserve as text.
- `reset`: fictional practice reset value.
- `enable`: fictional practice enable value.
- `input_a`, `input_b`: fictional binary inputs.
- `expected_output`: expected binary output in the supplied records.

## Logic derived from the 16 supplied records
The output is 1 only when reset=0, enable=1, input_a=1, and input_b=1.

`Y = NOT(reset) AND enable AND input_a AND input_b`

This expression reproduces all 16 supplied rows. It is a specification inferred from the supplied examples, not a statement of requirements for a real controller.

## Clock/reset assumptions and limitations
1. The data dictionary describes reset as a fictional practice value; the rows support treating `reset=1` as output-inhibiting and `reset=0` as the non-reset condition.
2. The supplied files contain no clock signal, clock period, or clock-edge field. Therefore, synchronous/asynchronous behavior and clock-edge timing cannot be established from these inputs.
3. The truth table specifies combinational input/output behavior only.
4. The supplied dataset uses binary values. This implementation rejects missing or non-binary values rather than silently converting them.
5. No units are specified in the data dictionary.
6. Validation results are from the included Python reference implementation, not an HDL simulator or physical hardware.

## Validation
See `validation-results.csv` and `test_log.txt`:
- Normal valid input: output should be 1.
- Missing `input_b`: input is rejected with a clear validation error.
- Invalid `reset=2`: input is rejected because the field must be binary.

The observed results were produced by executing `logic_spec.py`. Evidence is the included test log. Do not interpret these software checks as hardware verification.

## Reproduction steps
1. Keep the original CSV files unchanged.
2. Use Python 3 to run: `python logic_spec.py`
3. Compare the printed results with `validation-results.csv` and `test_log.txt`.
4. Review `truth_table.csv` for the complete 16-row truth table.

## Files
- `practice-data.csv` — original supplied input.
- `data-dictionary.csv` — original field dictionary.
- `validation-template.csv` — original blank template.
- `truth_table.csv` — truth table based on supplied records.
- `logic_spec.py` — reference logic and input checks.
- `validation-results.csv` — completed validation record.
- `test_log.txt` — execution evidence.
- `Task01_Report.pdf` — formatted summary report.

## Scope
This is a fictional practice exercise. Only the supplied synthetic practice data and clearly documented test examples are used. No real accounts, production systems, credentials, or personal records are accessed.
