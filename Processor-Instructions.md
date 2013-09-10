The html5 spec does not allow [processor instructions](https://en.wikipedia.org/wiki/Processing_Instruction). We do. This is a server side library and we believe they are useful.

## The Basics
Take the document:
```
<!DOCTYPE html>
<html>
  <?foo bar?>
</html>
```
The `<?foo bar?>` is a processor instruction. Processor instructions start with a `<?`, are followed with a node name (`foo` in this case), and close with a `?>`.

When this is parsed using `\HTML5::loadHTML()` the processor instruction node will be one of [`\DOMProcessingInstruction`](php.net/manual/en/class.domprocessinginstruction.php) with a `nodeName` property of `foo` and a `data` property of `bar`.

## With a InstructionProcessor
Processing instructions can be useful when we act on them. For example, manipulating the DOM.

TODO: Insert example