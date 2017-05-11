# Getting Started

This document will describe how to generate source code and hot to use the generated source code with your design.

* [[Writing A Configuration File|Getting Started#writing a Configuration file]]
* [[Writing A Register Map Spreadsheet Document|Getting Started#writing a register map spreadsheet document]]
* [[Generating Source Code|Getting Started#generating source code]]
* [[Using Generated Source Code With Your Design|Getting Started#using generated source code with your design]]
* [[Trying RgGen!|Getting Started#trying rggen]]

## Writing A Configuration File

A configuration file is to describe attributes of your design, e.g. data but width, address width, bus protocol. Supported file formats are YAML and JSON. RgGen allows you to describe attributes of your design by using Hash notation like below:

* YAML
```yaml
data_width: 32
address_width: 16
host_if: apb
```

* JSON
```json
{
  "data_width": 32,
  "address_width": 16,
  "host_if": "axi4lite"
}
```

Attributes has their default values. Therefore, you only have to describe attributes whose values are different from their default values. To know default configurable attributes, see [[this page|Default Configurable Attributes]].

## Writing A Register Map Spreadsheet Document

You can write the register map document for your design by using spreadsheet document and give RgGen your register map document directly. Supported spreadsheet formats are XLSX, XLS, ODS and CSV. To know the default format of register map format, see [[this page|Default Register Map Format]].

## Generating Source Code

To generate source code from your register map spreadsheet document, use this command:

```
$ rggen your_register_map.xls
```

If you have a configuration file, you need to give your configuration file by using `-c/--configuration` option like below:

```
$ rggen --configuration your_configuration.yaml your_register_map.xls
```

By default, RgGen will generate SystemVerilog RTL, UVM RAL model and C header file. Below table shows naming rule and output directory.

| Kind              | Naming Rule                  | Output Directory |
|:------------------|:-----------------------------|:-----------------|
| SystemVerilog RTL | `your_block_name`.sv         | rtl              |
| UVM RAL Model     | `your_block_name`_ral_pkg.sv | ral              |
| C Header File     | `your_block_name`.h          | c_header         |

By default, RgGen will generate source code under the current directory. You can use `-o/--output` option to change the output directory like below:

```
$ rggen --output your_output_directory your_register_map.xls
```

In this case, RgGen will generate source code under `your_output_directory/rtl` and `your_output_directory/ral`.

## Using Generated Source Code With Your Design

RgGen has building blocks for the generated source code. You can get the building blocks from below path or GitHub repositories:

| Kind              | Path                 | GitHub Repository                                                |
|:------------------|:---------------------|------------------------------------------------------------------|
| SystemVerilog RTL | $RGGEN_HOME/rtl      | https://github.com/taichi-ishitani/rggen-building-block-rtl      |
| UVM RAL Model     | $RGGEN_HOME/ral      | https://github.com/taichi-ishitani/rggen-building-block-ral      |
| C Header File     | $RGGEN_HOME/c_header | https://github.com/taichi-ishitani/rggen-building-block-c_header |

Therefore, you need to add the building blocks to your simulation, synthesis or compile command like below:

```
$ RGGEN_HOME=`rggen --show-home`
$ simulator \
  -f $RGGEN_HOME/rtl/compile.f \
  rtl/your_block.sv \
  your_design.v \
  -f $RGGEN_HOME/ral/compile.f \
  ral/your_block_ral_pkg.sv \
  your_test_bench.sv
$ gcc -I $RGGEN_HOME/c -I c_header your_code.c
```

## Trying RgGen!

RgGen has [a sample configuration file][sample configuration file] and [a sample register map][sample register map]. You can try RgGen by using these file like below:

```
$ RGGEN_HOME=`rggen --show-home`
$ rggen -c $RGGEN_HOME/sample/sample.yaml $RGGEN_HOME/sample/sample.xls
```

You will get two sample RTL ([1][sample rtl 1], [2][sample rtl 2]), two sample UVM RAL models ([1][sample ral model 1], [2][sample ral model 2]) and two sample C header files ([1][sample c header file 1], [2][sample c header file 2]).

[sample configuration file]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample.yaml
[sample register map]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample.xls
[sample rtl 1]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_0.sv
[sample rtl 2]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_1.sv
[sample ral model 1]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_0_ral_pkg.sv
[sample ral model 2]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_1_ral_pkg.sv
[sample c header file 1]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_0.h
[sample c header file 2]:https://github.com/taichi-ishitani/rggen/blob/master/sample/sample_1.h
