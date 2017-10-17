With this tool you can test your decision against a list of input and expected output values.

## Prepare expected values

The decison must be a DMN decision, modeled with the Camunda Modeler. This could be either a single decision table or a decision requirement diagram. 

The expected values must be collected in an excel spread sheet. The first line is the header and must match the [Input Labels](https://docs.camunda.org/manual/latest/reference/dmn11/decision-table/input/#input-label) and the [Output Labels](https://docs.camunda.org/manual/latest/reference/dmn11/decision-table/output/#output-label). The output lables must start with "Expected: " to differentiate them from the input values.

![excel example](https://github.com/ingorichtsmeier/dmn-test-tool/blob/master/dmn-excel-tester/documentation/excel-example.png)

Each line under the header is one evaluation. An input cell can only have one value. If the hitpolicy is COLLECT, the values of the output cell are seperated by a ';' (semicolon).

![COLLECT example](https://github.com/ingorichtsmeier/dmn-test-tool/blob/master/dmn-excel-tester/documentation/expected-values-collect.png)

### Expected DRD values
Use the sheet-tabs to find the matching decision table of the diagram. 

![DRD expectations](https://github.com/ingorichtsmeier/dmn-test-tool/blob/master/dmn-excel-tester/documentation/drd-expected.png)

## Evaluate the expected values

The DMN evaluator has either a graphical user interface to support modeling or a command line interface to use it in test frameworks

### Graphical user interface

Open the GUI by double clicking the dmn-evaluator.jar. Upload the dmn table by selecting the file on your hard drive.
Upload the excel file with the expected values by selecting them on the hard drive.

Press 'Evaluate' and inspect the result of all evaluated rules.

![DMN Evaluator](https://github.com/ingorichtsmeier/dmn-test-tool/blob/master/dmn-excel-tester/documentation/dmn-evaluator.png)

### Prerequisites

- Java 8
