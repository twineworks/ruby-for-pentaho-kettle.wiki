## Basic row processing
Each processed row is passed to the ruby script as a ruby hash indexed by
field name. It is available as the global variable `$row`.

The script is expected to evaluate to one of the following:   

| Result        | Effect           |
| ------------- |------------------|
| nil           | No output row is produced.                                                                                                                                                |
| hash          | One output row is produced. The hash represents fields to be placed in the output row, and should contain keys for all fields specified in `Output Fields` configuration. |
| array         | The array represents a sequence of rows to produce. A hash element generates an output row. A nil element does not produce an output row.                                 |

![add/modify files](images/screenshot_add_modifiy_fields.png)
