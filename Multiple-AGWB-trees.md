# Implementation of multiple slightly different AGWB trees in a single design

The problem described in that page occurs when we need to implement a few control buses with slightly different configuration in the same design. 

We have faced that issue during development of the firmware for a huge Xilinx FPGA consisting of two SLRs (Super Logic Regions). The design had to be implemented in the common VHDL project, but used two separate Wishbone buses driven by two separate PCIe cores.
Certain blocks had to be implemented only in one SLR. Also the amount of various resources should depend on the SLR.

Similar situation may occur also in other scenarios where multiple interfaces may be used to control similar subsystems implemented in the same FPGA. Therefore it was necessary to develop a suitable version of AGWB.

The proposed solution is based on the following assumptions:

* Mutiple AGWB designs are similar in the sense, that the AGWB-related differences are only of the following kind:
    * certain blocks are implemented only in one design,
    * the length of certain vectors of blocks or registers may depend on the number of SLR,
* The AGWB-generated VHDL code must be placed in the user-generated logic. 
  We assume that the user should be able to reuse the same code for both SLRs.
  Therefore, the possible customizations should be handled with generics and "if generate".

The simplest and viable solution is to allocate the address space based on maximum requirements (all sub-blocks included, the maximum length of all vectors). Then the customization can be performed only in the user logic. The user may simply not connect certain WB-buses, and not connect certain control and status registers.

However, for reliable, testable, and maintainable design we need a few more requirements:

 * The generated design should not waste resources
   * The unconnected sub-block WB-buses won't increase resource consumption.
   * The unused status registers will be optimized out by the synthesis tools.
   * The unused control registers will consume resources. They are implemented R/W, so they are a form of storage.
     Even if they are not connected to the user logic, they will be still implemented.
 * The attempt to access a non-implemented resource should generate an error.
   * In case of sub-block buses it is sufficient to set the default value in the slave-to-master part of WB bus
     with asserted "ERR" signal. 
     If the user does not connect this sub-bus, any access to it will generate the bus error.
   * In case of vectors of blocks and registers, AGWB should provide the generics describing their length. 
     The default value of the generic will be the maximum length of the vector.
     When instantiating the generated block the user may set this generic to the lower (checked by an assertion) value
     describing the reduced length.

The above ensures correct generation of the parametrisable VHDL code. Another question is how to generate the address map that 
contains only the existing resources (not done yet).

_The simplest solution is that we define "VARIANTS" and all variant-dependent resources have the number of repetitions defined for each variant separately (e.g.: `reps="10,5"`). Because the `force_vec` attribute was removed, the availability of a single block or register
in different variants must be specified with another attribute: (e.g.: `used="0,1"` defines that the object is used only in the second variant)._

The generated VHDL code uses the following data describing possible variants, for object XOBJ:
* The g_XOBJ_size - the integer generic describing the size of the object in the current instance.
* The c_XOBJ_size - the integer constant, describing the maximum size of the object, used for allocation of the address space.
* The t_XOBJ_size - the constant array of integers, describing the size of the object of possible variants.

Please note, that the generated VHDL code may be customized without using the variants. For example, one may implement a vector of 5 blocks, where in the first 4 instances vector of registers "REGS" has a size of 5, and in the last one has the size of 4 registers.
Of course that requires settting the generics accordingly, using the for-generate and if-generate statements. Also the software must know the size of objects (or it may probe it, as an attempt to access an non-existing object returns the WB error.

The code:
```
                reps = sblk.get("reps")
                if reps is None:
                    reps = 1
                    force_vec = False
                else:
                    reps = ex.exprval(reps)
                    force_vec = True
```
must be replaced with another one, using either "reps" or "used" and should be wrapped in a method of class WbObject.
OK. The above was replaced with the [get_reps](https://github.com/wzab/agwb/blob/6f9d00852d643494a5b2c8277f42fca163d6eacd/src/wb_block.py#L217) function.
The current implementation requires also using the new [agwb_pkg.vhd](https://github.com/wzab/agwb/blob/507f809e19e3915e297fb9b6e32e2e07f3bacbbd/hdl/agwb_pkg.vhd) package.