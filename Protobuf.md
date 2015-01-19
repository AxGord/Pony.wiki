# Protobuf

A class wrapping Haxe implementation of Google's Protocol Buffers. It allows one to use this implementation with [net sockets](https://github.com/AxGord/Pony/wiki/Net).

##Introduction

Being better than XML in some parametres, Protocol Buffer seems to be a good way for those who want to use some kind of lingua franca for data. Although there are just three languages (C++, Python and Java) providing by developers of Protocol Buffers themselves, there are also a lot of third-party add-ons (you can see them [here](https://github.com/google/protobuf/wiki/Third-Party-Add-ons)). Here [this](https://github.com/Atry/protoc-gen-haxe) implementation is used. 

##About using Protocol Buffers

To use Protocol Buffers one needs to have two files, _.proto_ file and _.bin_ file. The _.proto_ file is a file representing data formatted as plain text, the _.bin_ file is a compiled binary file that directly used for serialization. The syntax of _.proto_ file is C-like, so you might not face any troubles creating it. Let us consider a simple example:

	package example;

	message SomeMessage
	{
		required int32 int1 = 1;
		required int32 int2 = 2;
	}

Here we defined a package named "example" (meaning of package is just the same as Haxe's one) and also define a message SomeMessage in it (message can be considered as a structure). The message has two integer fields called int1 and int2, they are annotated with _reqiured_ modifier. Corresponding to Google's tutorial, 
>* required: a value for the field must be provided, otherwise the message will be considered "uninitialized". If libprotobuf is compiled in debug mode, serializing an uninitialized message will cause an assertion failure. In optimized builds, the check is skipped and the message will be written anyway. However, parsing an uninitialized message will always fail (by returning false from the parse method). Other than this, a required field behaves exactly like an optional field.
* optional: the field may or may not be set. If an optional field value isn't set, a default value is used. For simple types, you can specify your own default value, as we've done for the phone number type in the example. Otherwise, a system default is used: zero for numeric types, the empty string for strings, false for bools. For embedded messages, the default value is always the "default instance" or "prototype" of the message, which has none of its fields set. Calling the accessor to get the value of an optional (or required) field which has not been explicitly set always returns that field's default value.
* repeated: the field may be repeated any number of times (including zero). The order of the repeated values >will be preserved in the protocol buffer. Think of repeated fields as dynamically sized arrays.

