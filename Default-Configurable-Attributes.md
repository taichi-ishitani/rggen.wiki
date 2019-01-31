# Default Configurable Attributes

By default, RgGen supports following configurable attributes:

|Attribute Name (Hash Key) |Allowed Values                |Default Value|
|:-------------------------|:-----------------------------|:------------|
| data_width               | grater than 8 and power of 2 | 32          |
| address_width            | positive integral number     | 32          |
| host_if                  | apb/axi4lite                 | apb         |
| array_port_format        | unpacked/vectored            | unpacked    |
| unfold_sv_interface_port | yes/no                       | no          |

### data_width

Specify width of write/read data bus.

### address_width

Specify width of address.

### host_if

Specify configuration bus protocol.

* apb: AMBA APB
* axi4lite: AMBA AXI4 Lite

### array_port_format

Specify format of array ports.
If format is **unpacked** then array ports will be declared as unpacked array.
If format is **vectored** then array ports will be declared as one-dimensional vector.

```systemverilog
input logic [1:0] i_foo[3][4] // unpacked
input logic [23:0] i_foo // vectored
```

### unfold_sv_interface_port

If set **yes** then SV interface ports will be unfolded to each signals like below:

```systemverilog
// rggen_apb_if.slave apb_if
input logic i_psel,
input logic i_penable,
input logic [15:0] i_paddr,
input logic [2:0] i_pprot,
input logic i_pwrite,
input logic [31:0] i_pwdata,
input logic [3:0] i_pstrb,
output logic o_pready,
output logic [31:0] o_prdata,
output logic o_pslverr,
```