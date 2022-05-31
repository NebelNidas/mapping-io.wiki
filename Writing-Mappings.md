## Prerequisites
For the sake of this tutorial, let's pretend you have made the following renames in your project:
```
class_1              → GoldBlock
├── field_1          → hardness
├── method_1         → getBlockType
├── method_2         → addTag
│   ├── argument_1   → tag
│   ├── argument_2   → overwriteExistingTags
│   ├── variable_1   → counter
```




## Providing the structure and data
To export your mappings to a file, you first have to create a new `MemoryMappingTree` instance:
```java
MemoryMappingTree tree = new MemoryMappingTree();
```
All our following operations will be done using this object.



### Header data
Before we can tell the tree which renames we've made, we have to provide some basic metadata. This is usually what ends up in the mapping files' first row, like [here](https://raw.githubusercontent.com/FabricMC/intermediary/master/mappings/1.18.tiny) for the `Tiny` format:
```
v1	official	intermediary
```
Some sections, like the `v1` one here, are part of the individual formats' specifications and are being taken care of by their respective `Writer`s. Other parts, like `official` and `intermediary` have to be specified by us. They represent the names of our mapping in- and outputs.
If you're renaming an obfuscated JAR file, it is recommended to go with `official` for the original source names and `named` for your new names, but it doesn't really matter. Passing this information to our tree can be done this way:
```java
tree.visitHeader();
tree.visitNamespaces("official", Arrays.asList("named"));
```



### Mapping data
Right now, our tree's content is empty, so let's start by adding our first mapping. We always have to start with the classes, as they are the highest up in the hierarchy. Note that, since we've previously written header data, we first have to tell the tree that we're adding actual mapping content now:
```java
tree.visitContent();
tree.visitClass("somepackage/class_1");
```
This adds our class to the tree's internal state and lets it know that we're intending to perform some actions on this class, like providing a new name and/or adding a comment etc.<br>
Since we do in fact have a new name for it, we can tell our tree to assign that to the current (last visited) class:
```java
tree.visitDstName(MappedElementKind.CLASS, 0, "GoldBlock");
```
The `0` represents the namespace index we want to add this name to, which is always zero in our case as we have only added one namespace for custom names: "named" (see [Header Data](#header-data)).

Congratulations! You've successfully processed your first mapping with `mapping-io`.


#### Fields and methods
From here on, it's basically the same concept: Visit the corresponding parent class first (which we've already done above), then its fields and methods:
```java
// Fields
tree.visitField("field_1", fieldDescriptorOf("field_1")));
tree.visitDstName(MappedElementKind.FIELD, 0, "hardness");

// Methods
tree.visitMethod("method_1", methodDescriptorOf("method_1"));
tree.visitDstName(MappedElementKind.METHOD, 0, "getBlockType");
tree.visitMethod("method_1", methodDescriptorOf("method_2"));
tree.visitDstName(MappedElementKind.METHOD, 0, "addTag");
```
You may be confused by the `fieldDescriptorOf(Field)` and `methodDescriptorOf(Method)` parts. These are needed to ensure your `"official" <-> "named"` mappings really are unambiguous and uniquely assignable. See [this PowerPoint](https://courses.cs.ut.ee/MTAT.05.085/2014_spring/uploads/Main/Bytecode%20with%20ASM.pdf) for more information. You'll need to see how you can generate them in your current project; usually it involves the ASM library.


#### Method arguments and variables
Here's where things get tricky: Up until now, using the original source names and sometimes a field/method descriptor were enough to identify a mappable element. Method args and vars on the other hand aren't guaranteed to even have names, so we can't rely on that factor. As a solution, the method arg position, the local variable index and/or the op code of the variable are used.

##### Method args
```java
// Make sure you've visited the method you want
//   to add these args to first!

tree.visitMethodArg(argPosition, lvIndex, srcName);
// `argPosition` starts at 0
// `lvIndex` starts at 0 for static methods, 1 otherwise.
//     For each arg, it gets incremented by 1,
//     or by 2 if it's a primitive `long` or `double`
// `srcName` is optional, at least for the Tiny v2 format

tree.visitMethodArg(0, 0, "argument_1");
tree.visitDstName(MappedElementKind.METHOD_ARG, 0, "tag");
tree.visitMethodArg(1, 1, "argument_2");
tree.visitDstName(MappedElementKind.METHOD_ARG, 0, "overwriteExistingTags");
```

##### Method vars
```java
// Make sure you've visited the method you want
//   to add these vars to first!

tree.visitMethodVar(lvtRowIndex, lvIndex, startOpIdx, srcName)
// TODO: Add description

tree.visitMethodVar(lvtRowIndex, lvIndex, startOpIdx, "argument_1");
tree.visitDstName(MappedElementKind.METHOD_VAR, 0, "counter");
```


#### Comments
No matter which element you've currently visited, you can always assign a comment to it via this method:
```java
tree.visitField("field_1", fieldDescriptorOf("field_1")));
tree.visitComment(MappedElementKind.FIELD, "Negative values will crash the game");
```




## Exporting to a file
After all our renames have been passed to the tree object, we can finally write everything to a file! For this, create a new `MappingWriter` instance:
```java
tree.visitEnd()
MappingWriter writer = MappingWriter.create(outputFilePath, MappingFormat.TINY_2);
```
You can choose whatever mapping format you like, but note that not all formats support all features. Generally it's best to go with Tiny v2, as it supports everything.

Let's make our tree aware of this writer:
```java
tree.accept(writer);
```
This automatically writes all of our mappings to the above specified output path.

The only thing that's left now is to close the writer:
```java
writer.close();
```

Congratulations! You've successfully exported your first set of mappings! :D 🏅 