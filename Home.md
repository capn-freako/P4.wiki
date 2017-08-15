# Welcome to the P4 wiki!

**Current release: _v0.3_**

The GitHub repository associated with this wiki contains code for modeling P4-programmable switches, at the architectural level. Currently, the only thing here is a purely behavioral P4 interpreter. This interpreter can be used to test abstract P4 scripts, by watching what happens to data packets moving through the model.

## Quick start instructions:

1. If you haven't already, install [Stack](https://haskell-lang.org/get-started).
2. Fork/clone this repository.
3. From within the top level of the resultant folder, execute:  
    `stack test`
4. To add your own tests, add to the example code in `test/Examples.hs`, adding additional entries to the list in *main*, to exercise your new code. (Feel free to comment out those you've lost interest in.)

## Example output:

````
Davids-Air-2:P4 dbanas$ stack build :switch-examples
p4-switch-0.1.0.0: unregistering (local file changes: src/Language/P4/Interp.hs)
p4-switch-0.1.0.0: build (lib + test)
Preprocessing library p4-switch-0.1.0.0...
[1 of 1] Compiling Language.P4.Interp ( src/Language/P4/Interp.hs, .stack-work/dist/x86_64-osx/Cabal-1.24.2.0/build/Language/P4/Interp.o )
Preprocessing test suite 'switch-examples' for p4-switch-0.1.0.0...
[1 of 1] Compiling Main             ( test/Examples.hs, .stack-work/dist/x86_64-osx/Cabal-1.24.2.0/build/switch-examples/switch-examples-tmp/Main.o ) [Language.P4.Interp changed]
Linking .stack-work/dist/x86_64-osx/Cabal-1.24.2.0/build/switch-examples/switch-examples ...
p4-switch-0.1.0.0: copy/register
Installing library in
/Users/dbanas/Documents/Projects/P4/.stack-work/install/x86_64-osx/lts-9.0/8.0.2/lib/x86_64-osx-ghc-8.0.2/p4-switch-0.1.0.0-7GOgRetSd7nBppl3ZWFMVW
Registering p4-switch-0.1.0.0...
p4-switch-0.1.0.0: test (suite: switch-examples)
             
Progress: 1/2
Testing simple...
Output packets (2):
Packet:
	In port:		1
	Out port:		0
	VLAN ID:		0
	Dropped:		False
	Source MAC Addr:	82
	Destination MAC Addr:	83
	Ethernet type:		IP
	Payload size:		10

Packet:
	In port:		1
	Out port:		0
	VLAN ID:		0
	Dropped:		True
	Source MAC Addr:	82
	Destination MAC Addr:	83
	Ethernet type:		NMB
	Payload size:		10

Final switch state:
Packets lost:		0
Packets dropped:	1

             
Completed 2 action(s).
````

## For developers only

To generate the documentation for the source code, to help you fix/improve it, from the top-level directory:  
`stack haddock`

**Warning: This may take quite a while, if you've never generated the documentation for the standard libraries.**

You'll find the resultant HTML documentation root at:  
`.stackwork/install/<platform>/<resolver>/<GHC ver.>/doc/index.html`
