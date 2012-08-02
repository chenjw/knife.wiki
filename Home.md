## Summary

Knife is a java runtime diagnostic tool like [Btrace](http://kenai.com/projects/btrace/). And provides many features btrace not support.

Similarities with btrace:

1. Support runtime attach to the jvm.
2. Can trace a method invocation. And print out the arguments and result.
3. Can record the time-consuming of any invocation. And print it out.

Features btrace not support:

1. A command line interactive form. Without having to write the scripts.
2. Can find any object in the heap. 
3. Can view any fields in an object. And change the field values.
4. Can invoke and trace any method of an object.
5. Can find any reference to an object.

## Download

https://github.com/chenjw/knife/downloads

## How to start?
1. download knife-XXX.tar.gz
2. tar -zxvf knife-XXX.tar.gz
3. sh knife.sh

## attach to local jvm

![attach](http://m.p310.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012aff83dee0797.jpg)

Choose the jvm.

## find

This command is used to find loaded classes in jvm.

And can also find instances of a class in the heap by the class name.

`find <find-expretion>`

find-expretion : className or the object id.

![attach](http://m.p310.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012affac0374289.jpg)

`find com.chenjw.knife.server.test.impl.ApplyServiceImpl`

the same as

`find 15`

![attach](http://m.p310.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012aff916943541.jpg)

Find instances of class 'com.chenjw.knife.server.test.impl.ApplyServiceImpl' in the heap.

## cd

Mark an object as the target object. Some commands like 'invoke' and 'ls' will apply to the target object.

Anywhere an object appears with a mark '@num' (maybe the result of 'find', or the param of 'invoke'), it can be mark as the target object using the command 'cd'.

`cd <object-id>`

![attach](http://c.p312.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012b6854c961217.jpg)

Into the instance of class 'com.chenjw.knife.server.test.impl.ApplyServiceImpl'

## ls

This command is used to list the fields of the target object, or to list the methods of the target object.

Both static and no-static fields will be list. 

Both static and no-static methods will be list.  

`ls [-f] [-m] [<classname>]`

 classname                     set <classname> to find static fields or methods , if <classname> not set , will apply to target object.
 -f                            list fields of target object/class, including static , no-static fields, and the fields defined in superclass
 -m                            list methods of target object/class, including static , no-static methods, and the methods defined in superclass

`ls -f`

![attach](http://i.p311.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012b89e5079d859.jpg)

 
`ls -m`

![attach](http://i.p311.56.com/photo2video/upImg/d1/43/84/xl-95903708_5012b89d1afdd662.jpg)

List methods of target object.

## set

Change field value.

`set [-s] <fieldname> <new-value>`

![attach](http://f.p309.56.com/photo2video/upImg/d1/43/84/xl-95903708_501a1d4c87e96510.jpg)

Change the field value.

![attach](http://f.p309.56.com/photo2video/upImg/d1/43/84/xl-95903708_501a1d4d5a84e282.jpg)

Change the field value to an exist object.



## invoke

## trace
