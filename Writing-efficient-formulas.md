When defining a complicated formula in MoBi or in the PK-Sim database, it may be important how the formula equation is formulated.

An example: the equation `P1*V1*P2*P3/(P4*V2*P5*P6)` - depending on **constant** parameters `P1, ... P6` and (**time-dependent**) variables `V1, V2` - is internally transformed into a formula with **3 multiplications and 1 division**.

The same equation written in the form `(P1*P2*P3/P4/P5/P6)*(V1/V2)` will be transformed internally into a formula with only **1 multiplication and 1 division**.

To check how OSP Suite interprets a formula internally, you can use the attached Matlab script **TestFuncParser.m**. 

* Download and unzip [TestFuncParser_Matlab.zip](https://github.com/Open-Systems-Pharmacology/OSPSuite.FuncParser/files/12238859/TestFuncParser_Matlab.zip)
* Adjust the path to the FuncParser in **FuncParserOptions.m** (e.g. set to the path of your PK-Sim installation or MoBi installation).
* Usage example: **Example_Test_Jiso_Stomach.m**

And for the formula example above: 

```
variableNames = {'V1','V2'};
parameterNames = {'P1', 'P2', 'P3','P4', 'P5', 'P6'};
```

```
TestFuncParser('P1*V1*P2*P3/(P4*V2*P5*P6)', variableNames, parameterNames)

ans =

    '<Rate StringToParse="P1*V1*P2*P3/(P4*V2*P5*P6)">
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
     </Rate>'
```

```
TestFuncParser('(P1*P2*P3/P4/P5/P6)*(V1/V2)', variableNames, parameterNames)

ans =

    '<Rate StringToParse="(P1*P2*P3/P4/P5/P6)*(V1/V2)">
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
     </Rate>'
```