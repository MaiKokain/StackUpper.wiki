# Info
- [StackUpper ANTLR4 grammar file](https://github.com/MaiKokain/StackUpper/blob/main/src/main/antlr/StackUpper.g4)

> [!IMPORTANT]
> The file must either end with `.su` or `.stackupper` and must be located in `config/stackupper/`.
> 
> Windows user make sure your files are not ending in `<name>.<su|stackupper>.txt`, it has to be exactly `<name>.<su|stackupper>`. You can check this by enabling file name extensions in explorer. 
> 
> Guide: https://support.microsoft.com/en-us/windows/common-file-name-extensions-in-windows-da4a4430-8e76-89c5-59f7-1cdbbc75cb01

> [!NOTE]
> Items can be stacked up to `Integer.MAX_VALUE` or $$2^{31}-1$$ or `2147483647`, but it is not recommended to do so.

> [!NOTE]
> StackUpper also has additional commands for debugging, it is not recommended to enable it as the commands permission are zero.
> however, if you want to enable it launch Minecraft with the system property `stackupper.debug` to `true`.


> [!NOTE]
> In cases where the returned number from `assignOperation` are negative or zero, it would be set as one.

> [!NOTE]
> For regex statement, it supports/is using java regex matching.

> [!NOTE]
> For regex the symbol `*` is directly converted to `.*`

### Example
Oak Logs stack size are set to 50

`id="minecraft:oak_log"->50`

Any item that ends with `_leaves`, stack size are multiplied by 5

`id ~= "minecraft:*_leaves" *= 5`

Any items with the tag `meat` (beef, pork, etc) are added by 64

`tag="meat" += 64`

# The script

## Supported matching type (case-insensitive)
- ID
  - regexless `ID = "" assignOperation NUMBER`
  - regex `ID ~= "" assignOperation NUMBER`
- Tag
  - regexless `TAG = "" assignOperation NUMBER`
  - regex `TAG ~= "" assignOperation NUMBER`
- Size
  - `SIZE comparisonOperator NUMBER(1) assignOperation NUMBER(2)`

> [!NOTE]
> Terms for operation functions
> `input` in assignOperation and comparisonOperator is the number you set in the script. 
> `maxstacksize` is the max stack of the item.

## Assignment Operation
> [!NOTE]
> The `EQUAL` is not actually equal but more like `set to`

- EQUAL `->`
  - symbol: `->`
  - returns the number to itemstack without any math operations.
- MULTI `*=`
  - symbol: `*=`
  - `MULTI(input, maxstacksize) -> input * maxstacksize`
- PLUS `+=`
  - symbol: `+=`
  - `PLUS(input, maxstacksize) -> input + maxstacksize`
- MINUS `-=`
  - symbol: `-=`
  - `MINUS(input, maxstacksize) -> input - maxstacksize || maxstacksize - input`
  - The minus has a special case where it would always be the highest number substracted by the lowest
- DIVIDE `/=`
  - symbol: `/=`
  - `DIVIDE(input, maxstacksize) -> input / maxstacksize`
  - Zeros are not allow and it will cause an ArithmeticException
- POWER `^=`
  - symbol: `^=`
  - `POWER(input, maxstacksize) -> maxstacksize 
> `input` in assignOperation and comparisonOperator^ input`

## Comparison Operator
- EQUAL `=`
  - symbol: `=`
  - `EQUAL(input, maxstacksize) -> input == maxstacksize`
- NOT_EQUAL `!=`
  - symbol: `!=`
  - `NOT_EQUAL(input, maxstacksize) -> input != maxstacksize`
- GREATER `>`
  - symbol: `>`
  - `GREATER(input, maxstacksize) -> input > maxstacksize`
- GREATER_EQUAL `>=`
  - symbol: `>=`
  - `GREATER_EQUAL(input, maxstacksize) -> input >= maxstacksize`
- LESSER `<`
  - symbol: `<`
  - `LESSER(input, maxstacksize) -> input < maxstacksize`
- LESSER_EQUAL `<=`
  - symbol: `<=`
  - `LESSER_EQUAL(input, maxstacksize) -> input <= maxstacksize`