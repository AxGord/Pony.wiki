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

There is also an opinion that _required_ modifier should not take place at all. As written in the tutorial, 

>You should be very careful about marking fields as required. If at some point you wish to stop writing or sending a required field, it will be problematic to change the field to an optional field – old readers will >consider messages without this field to be incomplete and may reject or drop them unintentionally.

The fields of the message is of int32 type. There are [fifteen scalar types](https://developers.google.com/protocol-buffers/docs/proto#scalar) at all: double, float, int32, int64, uint32, uint64, sint32, sint64, fixed32, fixed64, sfixed32, sfixed64, bool, string, bytes. 

**Note, that number after field definition are not initial value but a unique numbered tag. To set an initial value one should type**
    
    required int32 int1 = 1 [default = 10];

Let us consider the example that shows how to use Protocol Buffer. The first of all, you should download [protoc](https://code.google.com/p/protobuf/downloads/detail?name=protoc-2.5.0-win32.zip) and [protoc-gen-haxe](https://github.com/Atry/protoc-gen-haxe). Then we create a _.proto_ file in the following way:

	package example;

	message SomeMessage
	{
		required int32 int1 = 1;
		required int32 int2 = 2;
	}

Save it called _Sample.proto_. 

Next step is converting our _.proto_ file to _.bin_. To do it I created a file named CreateProto.cmd and typed in it
    
    protoc Sample.proto --descriptor_set_out=example.proto.bin

Then I added this to pre-build section (I use FlashDevelop IDE, so the path looks like this: Project - Properties - Build - PreBuild Command Line). 
So the last step is running it with macro

    --macro com.dongxiguo.protobuf.commandLine.Importer.importDescroptorFileSet('example.proto.bin')

(In FlashDevelop the path is Project - Propeties - Compiler Options - Additional Compiler Options). If all is done right, you will see the file named _example.proto.bin_. In fact, we also have three files called _SomeMessage_Builder.cs_, _SomeMessage_Merger.cs_, _SomeMessage_Writer.cs_ (I have .cs files because i set the platform to be C#). These files contain classes that allow to serialize and deserialize a data. 

The time has come to see how Protocol Buffer can be used in net interaction. First we are not going to use a Protobuf class for better understanding. So, let us have two _.proto_ files,

	package example;

	message SomeMessage
	{
		required int32 int1 = 1;
		required int32 int2 = 2;
	}

and

	package example1;

	message SomeMessage1
	{
		required int32 int1 = 1;
		required int32 int2 = 2;
	}

In main function we create a server and a client, 

		var server:SocketServer = new SocketServer(6001);
		var client:SocketClient = new SocketClient(6001);

The using of Protocol is based on _SomeMessage_Builder_ class, that represents the structure depicted in _SomeMessage_. Let us create instances of both classes. First import them,

    import example.SomeMessage_Builder;
    import example1.SomeMessage1_Builder;

and create,

	var protoServer = new SomeMessage_Builder();
	var protoClient = new SomeMessage1_Builder();

Next we set values in the following way:

	protoClient.int1 = 12334;
	protoClient.int2 = 345;

To serialize the message we use method _writeTo_,

	var b_out:BytesOutput = new BytesOutput();
	protoClient.writeTo(b_out);

Then we just send it as usual:

	client.send(b_out);

To receive the data and deserialize the message we use _mergeFrom_ method in onData callback,

    server.onData << function(b_in:BytesInput)
	{
		var inp:LimitableBytesInput = new LimitableBytesInput(b_in.readAll());
		protoServer.mergeFrom(inp);
		trace(protoServer.int1);
		trace(protoServer.int2);
	}

The output:

    Main.hx:58: 12334
    Main.hx:59: 345

