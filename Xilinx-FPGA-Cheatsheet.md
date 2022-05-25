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

# Clocking
## Transceiver Clocking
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