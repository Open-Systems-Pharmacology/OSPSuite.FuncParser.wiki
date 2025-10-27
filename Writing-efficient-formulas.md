When defining a complicated formula in MoBi or the PK-Sim database, the way in which the formula is written may be important.

For example, the formula `P1*V1*P2*P3/(P4*V2*P5*P6)` (which depends on **constant** parameters `P1, ... P6` and **time-dependent** variables `V1` and `V2`) – is internally transformed into a formula with **three multiplications and one division**.

However, the same formula written as `(P1*P2*P3/P4/P5/P6)*(V1/V2)` is transformed into a formula with only **one multiplication and one division**.

To check how the OSP Suite interprets a formula, you can use the attached R script **TestFuncParser.R**.

<!-- * Download and unzip [TestFuncParser_Matlab.zip](https://github.com/Open-Systems-Pharmacology/OSPSuite.FuncParser/files/12238859/TestFuncParser_Matlab.zip) -->
* Install the R packages **ospsuite** and **xml2**.
* Download and unzip [TestFuncParser.zip](https://github.com/user-attachments/files/23171062/TestFuncParser.zip)
* Usage example: **Example_Test_Jiso_Stomach.m**

And for the formula example above: 

* Using formula equation `P1*V1*P2*P3/(P4*V2*P5*P6)`:

```r
source("TestFuncParser.R")
variableNames <- c("V1", "V2")
parameterNames <- c("P1", "P2", "P3", "P4", "P5", "P6")
result <- TestFuncParser("P1*V1*P2*P3/(P4*V2*P5*P6)", variableNames, parameterNames)
cat(result$xml)
```
⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Rate StringToParse="P1*V1*P2*P3/(P4*V2*P5*P6)">
  <Product>
    <Variable>V1</Variable>
    <Div>
      <Numerator>
        <Constant>CONST</Constant>
      </Numerator>
      <Denominator>
        <SimpleProduct>
          <Variable>V2</Variable>
          <Constant>CONST</Constant>
        </SimpleProduct>
      </Denominator>
    </Div>
    <Constant>CONST</Constant>
  </Product>
</Rate>
```

* Using formula equation `(P1*P2*P3/P4/P5/P6)*(V1/V2)`:

```r
source("TestFuncParser.R")
variableNames <- c("V1", "V2")
parameterNames <- c("P1", "P2", "P3", "P4", "P5", "P6")
result <- TestFuncParser("(P1*P2*P3/P4/P5/P6)*(V1/V2)", variableNames, parameterNames)
cat(result$xml)
```
⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Rate StringToParse="(P1*P2*P3/P4/P5/P6)*(V1/V2)">
  <Product>
    <Constant>CONST</Constant>
    <Div>
      <Numerator>
        <Variable>V1</Variable>
      </Numerator>
      <Denominator>
        <Variable>V2</Variable>
      </Denominator>
    </Div>
  </Product>
</Rate>
```
