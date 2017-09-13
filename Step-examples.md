# Step examples
The following examples demonstrate basic functionality scripting techniques to use with the ruby scripting step.

## Adding and modifying fields

The following script converts the existing field `text` to upper case, and adds some new fields to the row stream. Please note how the output fields configuration matches the keys of the resulting hash.

![add/modify files](images/screenshot_add_modifiy_fields.png)

## A counter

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

## Duplicating rows

The following script duplicates any incoming rows.

```ruby
# evaluate to an array of row hashes
[$row, $row]
```

## Remembering previous rows
The following script places a field from the previous row into the current row.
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

## Logging

The following script logs a message for every processed row:

```ruby
# write to basic log
$step.log_basic "I'm looking at a #{$row['animal']} here. Who let that in?"

# evaluate to the row to pass it on
$row
```