# CSharp
A library providing specific CSharp features. 
## Introduction 
When necessary to use CSharp platform, one faces the trouble when some specific CSharp keywords is lacking in Haxe. The library helps to use them. By now there is just one class Synchro providing thread synchronization. 
## Synchro
A static class providing synchronisation. It has two methods: lock and mutex. 
### Methods
Lock method implements a lock keyword. CSharp syntax is:

    lock(LockedObject)
    {
        /*Some code to synchronize.*/
    }

The method needs two arguments: an object (Dynamic) and a callback (Void -> Void), so syntax looks like this:

    lock(lockedObject, function() 
    {
        /*Some code.*/
    });

or

    lock(lockedObject, someFunc);
    ...
    function someFunc():Void
    {
        /*Some code.*/
    }

**Note, that lockedOblect can be only of reference type. If it is not, SynchronizationLockException will be thrown.**

### Examples

Let us create a simple example. We need to create an array of integers in main thread and push onto it numbers  in child threads. The first of all, create an array:

    static var arr:Array<Int> = new Array();

Then create fifty threads and start them:

    for (i in 0...50) 
    {
		var thr = new Thread(new ParameterizedThreadStart(threadFunction));
		thr.Start(i);
    }

The callback is:

    static function threadFunction(i:Dynamic):Void
    {
	    Synchro.lock(arr, function()arr.push(i));
    }

And do not forget to stop main thread and watch the output:

    Sys.getChar(false);
    trace(arr);
    Sys.getChar(false);

All the code:

    package ;
    import pony.cs.Synchro;
    import cs.system.threading.Thread;
    import cs.system.threading.ParameterizedThreadStart;

    class Main 
    {
	static var arr:Array<Int> = new Array();
	
	static function main()
	{
		for (i in 0...50) 
		{
			var thr = new Thread(new ParameterizedThreadStart(threadFunction));
			thr.Start(i);
		}
		Sys.getChar(false);
		trace(arr);
		Sys.getChar(false);
	}
	
	static function threadFunction(i:Dynamic):Void
	{
		Synchro.lock(arr, function()arr.push(i));
	}
    }

The output is:
    
    Main.hx:25: [1,7,5,3,15,11,4,8,2,6,13,14,10,12,9,0,16,17,18,19,20,21,22,23,24,25
    ,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49]

For example, if we don't have lock, i. e. 

    static function threadFunction(i:Dynamic):Void
    {
	arr.push(i);
    }

we will probably see something like this:

	Необработанное исключение: Необработанное исключение: Необработанное исключение:

	Необработанное исключение: System.IndexOutOfRangeException: Индекс находился вне
	 границ массива.
	  ...

It just will not work in the most cases. Although you may find a variant that will seem to be correct, it will be just because of your (you're) luckness (luckless :-)). 