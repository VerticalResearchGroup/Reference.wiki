The below are a reference to a variety of useful SystemVerilog features and the expected behavior that results.

# Packed Ordering
Datatypes of the packed type can be flattened out into an array of bits and concatenated in various fashions. The following demonstrate the various ways in which the ordering works.
## Packed Structs
    typedef struct packed {
      logic [7:0] upper_byte;  // [23:16]
      logic [7:0] middle_byte; // [15:8]
      logic [7:0] lower_byte;  // [7:0]
    } packed_t;
## Packed Left-Handed Concatenation
    logic [7:0] upper_byte;
    logic [7:0] lower_byte;
    logic [15:0] packed_vector;
    assign {upper_byte, lower_byte} = packed_vector;