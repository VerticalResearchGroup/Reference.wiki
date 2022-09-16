# IO Characteristics
## IDELAY
### 7 Series
T_IDELAYRESOLUTION = 1/(32 x 2 x F_REF)

| Reference Frequency (MHz) | IDELAY Resolution (ps) |
|---------------------------|------------------------|
| 200                       | 78.125                 |
| 300                       | 52.03                  |
| 400                       | 39.0625                |

Reference: [DS187](https://www.xilinx.com/content/dam/xilinx/support/documentation/data_sheets/ds187-XC7Z010-XC7Z020-Data-Sheet.pdf)

# GT Transceivers
## Transceiver Reference Clocks
In instances where one needs a clock signal but the only ones available are coming in on the GT transceiver clocks, they must be routed through some GT specific BUFGs before being used. The chain is demonstrated below as follows.

```
IBUFDS_GTE4 ibfuds_gte4_inst(
  .I(GT_CLK_P),
  .IB(GT_CLK_N),
  .CEB('0),
  .O(),
  .ODIV2(gt_clk_copy)
);

BUFG_GT gt_clk_bufg(
  .I(gt_clk_copy),
  .CE('1),
  .CE_MASK('1),
  .CLR('0),
  .CLRMASK('1),
  .DIV('0),
  .O(gt_ref_clk)
);
```

The usage of the signal coming out of ODIV2 is intentional. The O output from the IBUF is only usable by the transceiver itself.

## Transceiver Reference Clock BUFG Placement
The Vivado placer sometimes can place the BUFG_GT of the transceiver reference clock in an inappropriate location relative to where the transceiver is. This can cause a variety of violations/failures in subsequent implementation stages. The solution to this is to set a manual constraint for the placement of the BUFG so that it is close to, but NOT NECESSARILY in the same region, as the GT transceiver itself. This is because, according to UG572, certain UltraScale+ devices cannot route clocks buffered in the X0 columns where the GT transceivers are located to regions further to the "right" of the chip. As such, assuming we are attempting to set a location constraint for a GT transceiver's reference clock where the transceiver is located in region X0Y3, we would want to set the constraint to someplace like location X1Y4, like so.

    set_property USER_CLOCK_ROOT X1Y4 [get_nets -of [get_pins path/to/bufg_gt.bufg_gt_userclk_inst/O]]
    set_property USER_CLOCK_ROOT X1Y4 [get_nets -of [get_pins path/to/bufg_gt.bufg_gt_userclk2_inst/O]]

Note the presence of the clk2. To determine what the full path to the BUFG_GT is, one generally needs to wait for the error to first pop up and point to the relevant BUFG_GT instance.

The errors that have been documented as resulting from this problem are as follows.
* Timing Total Pulse Width Violation
* Place 30-754

References
* [Vivado Timing Closure Techniques, Total Pulse Width Violation (TPWS) Part 1](https://support.xilinx.com/s/article/1033206?language=en_US)
* [UG572](https://docs.xilinx.com/v/u/en-US/ug572-ultrascale-clocking) Chapter 2: Clocking Resources - BUFG_GT and BUFG_GT_SYNC