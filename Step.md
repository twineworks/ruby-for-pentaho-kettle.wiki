# Processing rows
When a step is placed in a transformation, it passes each incoming row to the ruby script as a ruby hash indexed by field name. It is available as the global variable `$row`.

![processing](images/screenshot_processing_trans.png)

The script is expected to evaluate to one of the following:   

| Result | Effect                                   |
| ------ | ---------------------------------------- |
| nil    | No output row is produced.               |
| hash   | A single output row is produced. The hash represents fields to be placed in the output row, and should contain keys for all fields specified in the step's `Output Fields` configuration. |
| array  | The array represents a sequence of rows to produce. Hash elements generate output rows. Nil elements are skipped. |

The `Output Fields` tab defines which fields from a row hash are passed into the row stream. 

## Example: adding and modifying fields 

The following script converts the existing field `text` to upper case, and adds some new fields to the row stream. Please note how the output fields configuration matches the keys of the resulting hash. 

![add/modify files](images/screenshot_add_modifiy_fields.png)

## Example: a counter

The following script implements a simple counter and places is in output field `counter`.

```ruby
# initialize counter variable
my_counter ||= 0

# increment counter variable
my_counter += 1

# set field counter to the value of counter variable
$row["counter"] = my_counter

# evaluate to a row hash
$row
```

## Example: duplicating rows

The following script duplicates any incoming rows. 

```ruby
# evaluate to an array of row hashes
[$row, $row]
```

## Example: remembering previous rows

```ruby
# initialize previous row variable
prev_row ||= nil

# if there's a previous row put its "testfield" value into "prev_value"
$row["prev_value"] = prev_row["testfield"] unless prev_row == nil

# remember this row as the previous row now
prev_row = $row

# evaluate to the row hash
$row
```

# Generating rows

If a ruby step is placed at the beginning of a transformation path, in other words when it does not have any input steps connected to it, it executes the contained script once. The `$row` variable is `nil` in this case.

![generate rows](images/screenshot_generating_trans.png)

The step can generate rows by evaluating to an array or writing to the output stream manually.



# Writing to the kettle log

The step makes the kettle step object avaiable as `$step`. You can use the following methods to interact with the kettle log:

| log level | check if log level set | write log message at level |
| --------- | ---------------------- | -------------------------- |
| basic     | `$step.is_basic`       | `$step.log_basic`          |
| error     | `$step.is_error`       | `$step.log_error`          |
| debug     | `$step.is_debug`       | `$step.log_debug`          |
| minimal   | `$step.is_minimal`     | `$step.log_minimal`        |
| detailed  | `$step.is_detailed`    | `$step.log_detailed`       |
| row level | `$step.is_row_level`   | `$step.log_rowlevel`       |

See [calling Java](https://github.com/jruby/jruby/wiki/CallingJavaFromJRuby) and the [kettle step API](https://github.com/pentaho/pentaho-kettle/blob/7.1/engine/src/org/pentaho/di/trans/step/BaseStep.java#L2779) for background on how you can call into other kettle APIs.

## Example: basic logging

The following script logs a message for every processed row:

```ruby
# write to basic log
$step.log_basic "I'm looking at a #{$row['animal']} here. Who let that in?"

# evaluate to the row to pass it on
$row
```

# Accessing kettle variables 

The `Global Variables` tab allows defining additional global variables placed in scope of the script. The configured values are strings, and they interpolate kettle variables, so it is a convenient way to gain access to commonly needed runtime information like `${Internal.Transformation.Filename.Directory}`.

## Example: using global variables

The following example creates global ruby variables populated with kettle variable values. Please note that the variable definitions include a leading `$` in the variable name.![generate rows](images/screenshot_kettle_variables.png)