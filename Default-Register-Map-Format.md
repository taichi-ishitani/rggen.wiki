# Default Register Map Format

By default, RgGen specifies the default register map format. Following is an example of register map.

|    |A   |B             |C            |D              |E                                |F       |G             |H         |I   |J           |K        |
|:---|:---|:-------------|:------------|:--------------|:--------------------------------|:-------|:-------------|:---------|:---|:-----------|:--------|
|1   |    |Block Name    |block_0      |               |                                 |        |              |          |    |            |         |
|2   |    |Byte Size     |256          |               |                                 |        |              |          |    |            |         |
|3   |    |              |             |               |                                 |        |              |          |    |            |         |
|4   |    |Offset Address|Register Name|Array Dimension|Shadow Index                     |External|Bit Assignment|Field Name|Type|Iitial Value|Reference|
|5   |    |0x00          |register_0   |               |                                 |        |[8]           |field_0_0 |rw  |0           |         |
|6   |    |              |             |               |                                 |        |[0]           |field_0_1 |rw  |0           |         |
|7   |    |0x04          |register_1   |               |                                 |        |[31:0]        |field_1_0 |ro  |            |         |
|8   |    |0x08          |register_2   |               |                                 |        |[31:16]       |field_2_0 |rw  |0           |         |
|9   |    |              |             |               |                                 |        |[15:0]        |field_2_1 |rw  |0           |         |
|10  |    |0x0c          |register_3   |               |                                 |        |[8]           |field_3_0 |w0s |0           |         |
|11  |    |              |             |               |                                 |        |[0]           |field_3_1 |w1s |0           |         |
|12  |    |0x10          |register_4   |               |                                 |        |[8]           |field_4_0 |w0c |0           |field_0_0|
|13  |    |              |             |               |                                 |        |[0]           |field_4_1 |w1c |0           |field_0_1|
|14  |    |0x20 - 0x2F   |register_5   |[4]            |                                 |        |[7:0]         |field_5_0 |rw  |0           |         |
|15  |    |0x30          |register_6   |[2, 4]         |field_0_0:1, field_2_0, field_2_1|        |[7:0]         |field_6_0 |rw  |0           |         |
|16  |    |0x40 - 0x5F   |register_7   |               |                                 |true    |              |          |    |            |         |

