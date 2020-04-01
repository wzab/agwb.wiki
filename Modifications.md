
2020.04.01

Added possibility to create blocks with all outputs contained in a single record (for groups of registers controlling multiple blocks in parallel).

Such a block must be defined with attribute aggr_outs set to 1, as below:

    <block name="SYS1" aggr_outs="1">

The example of system with so defined block may be found in directory "test_ao".
