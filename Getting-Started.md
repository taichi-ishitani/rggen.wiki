# Getting Started

This document will describe how to generate source code and hot to use the generated source code with your design.

* [Writing A Configuration File](#Writing A Configuration File)
* [Writing A Register Map Spreadsheet Document](#Writing A Register Map Spreadsheet Document)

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

You can write the register map document for your design by using spreadsheet document and give RgGen your register map document directory. Supported spreadsheet formats are XLSX, XLS, ODS and CSV. To know the default format of register map format, see [[this page|Default Register Map Format]].