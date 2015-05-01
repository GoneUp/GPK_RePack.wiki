2015.05.01 21:37:02:578 Exports[0] = { ClassName = 

GFxMovieInfo; Name = Crosshair; SerialOffset: 2579; 

SerialSize: 68507; }
FE FF FF FF //-1 --> -1*-1=1 1-1=0 classindex = 

importindex 0
00 00 00 00 
00 00 00 00 
07 00 00 00 00 00 00 00 name
00 00 00 00 00 00 00 00 

04 00 
0F 00 
9B 0B 01 00 size
13 0A 00 00 offset

00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 

00 00 00 00 00 00 00 00 00


2015.05.01 21:37:02:578 Exports[1] = { ClassName = 

Texture2D; Name = Crosshair_I16; SerialOffset: 71086; 

SerialSize: 929; }
FF FF FF FF //-2 --> -2*-1=2 2-1=1 classindex = 

importindex 1
00 00 00 00 
00 00 00 00 
08 00 00 00 00 00 00 00 name 
00 00 00 00 00 00 00 00 

04 00 
07 00 
A1 03 00 00 929 size
AE 15 01 00 soffset

00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 

00 00 00 00 00 00 00 00 00


Propertys:
IntProperty 
type 28
long 4 bytecount?
int value

NameProperty/ByteProperty
type 4
long 8
long nameindex

StrProperty 
type 45
long length 76
long stringlength 72
string, end with 0x00


BoolProperty 
type 1
long unk 0
int value bool

ArrayProperty 
type 0
long length

//long inner_length? (length -4)
data rawdata as bytes 