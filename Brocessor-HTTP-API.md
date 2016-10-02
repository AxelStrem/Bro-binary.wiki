# General requests

For general requests use **"target"** : _"global"_ or omit **"target"** entry altogether.

## Starting/pausing playback

> {  
>    "target"  : "global",  
>    "command" : "play"  
> }  

## Refreshing buffers
Fixes all possible issues.

> {  
>    "target"  : "global",  
>    "command" : "refresh"  
> }  

## Loading patch

**"command"** : either _"open"_ or _"load"_; A **"path"** to .bro file should be specified.

> {  
>    "target"  : "global",  
>    "command" : "load",  
>    "path" : "D:/pathces/pad.bro"  
> }  

## Changing BPM

**"value"** is expected to be a positive integer that could fit into 30 bits. 

> {  
>    "target"  : "global",  
>    "command" : "bpm",  
>    "value" : "240"  
> }  

## Cycling through ASIO drivers

Use this _N_ times in case the default ASIO driver (and _N-1_ following drivers) suck balls.  

> {  
>    "target"  : "global",  
>    "command" : "asio_switch"  
> }  

#Device-specific requests

For device handling use **"target"** : _device_type_.
Supported device types:

* Synth
* Transform
* Mixer
* Filter
* Handle
* Delay

Set **"index"** to specify the target device. Indices are 0-based, default **"index"** is 0.
If no specified device is present, request is silently ignored.

For every control you want to set, add an entry to **"state"** array:
> {  
>    "control" : _"control_name"_,  
>    "value"   : _"value"_  
> }  

##Synth
* **"freq"** - synth frequency. Expects _frequency_ value. 
* **"amp"**  - synth amplitude. Expects _amplitude_ value.
* **"function"** - waveform function. Expects _expression_.

> {  
>    "target" : "synth",  
>    "index"  : "3",  
>    "state" : [  
>                 {   
>                      "control" : "amp",  
>                      "value"   : "0.5"  
>                 },  
>                 {   
>                      "control" : "freq",  
>                      "value"   : "0.15"  
>                 },  
>                 {   
>                      "control" : "function",  
>                      "value"   : "sin(x^2)"  
>                 }  
>              ]  
> }   
 
##Transform
* **"amp_in"** - input amplitude ( _amplitude_ value ). 
* **"amp_out"**  - output amplitude ( _amplitude_ value ).
* **"function"** - transform function ( _expression_ ).

##Filter
* **"function"** - filter frequency response function ( _expression_ ).

##Mixer
Instead of **"control"**, specify **"in"** and **"out"** (integers) to pick a volume knob:
> {  
>    "target" : "mixer",  
>    "index"  : "2",  
>    "state" : [  
>                 {   
>                      "in"    : "1",  
>                      "out"   : "0",  
>                      "value" : "0.5"  
>                 },  
>                 {   
>                      "in"    : "2",  
>                      "out"   : "2",  
>                      "value" : "-2.0"  
>                 },  
>              ]  
> }   
  
Both **"in"** and **"out"** can be omitted and will default to 0.



