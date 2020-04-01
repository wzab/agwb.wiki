
2020.04.01

Added possibility to create blocks with all outputs contained in a single record (for groups of registers controlling multiple blocks in parallel).

Such a block must be defined with attribute aggr_outs set to 1, as below:

    <block name="SYS1" aggr_outs="1">

The example of system with so defined block may be found in directory "test_ao".

2019.09.20

Added the attribute "force_vec" that allows to implement the particular instantiation of the 
blocks or registers as a vector (even if it has the length of 1).
That's useful for parametrized designs, where sometimes the parameter describing the number
of implemented registers or blocks may be sometimes equal 1, and sometimes be above 1.

Without that parameter, the implementation of user's code wrapping the generated WB interface
depends is different in both above cases.

Example of usage:

    <blackbox name="EXTHUGE" type="HTEST" addrbits="16" force_vec="0" />

    <subblock name="LINKS" type="SYS1" reps="NSEL_MAX" force_vec="1" />

