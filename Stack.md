Memory and stack management

	000: Current stack ptr -+
	--- Stack frame 1       |
	001: "___retPos"        |
	002: "___pStackPtr"     |
	003: Stack var "a"      |
	004: Stack var "b"      |
	005: Stack var "c"      |
	--- Stack frame 2  <----+
	006: "___retPos"
	007: "___pStackPtr"
	008: Stack var "a"
	009: Stack var "b"
	00a: Stack var "c"
 
In order to "set" or "get" var "b" (009) of Stack frame 2 we need to take a
look at the Stack Ptr. What we need to do is 'sPtr' + 'offset'. The offsets
are fully deterministic and are handled by the compiler.In case of var "b"
of "stack frame 2" the offset would be 96 (3*32). The first 2 offsets;
`__retPos` & `__pStackPtr` are reserved.

The ASM code for setting var "b" would look like:
 
	PUSH 42 ; push the value
	PUSH 0  ; push stack ptr loc
	MLOAD   ; load stack ptr
	PUSH 96 ; push offset (2)
	ADD     ; get loc of var "b"
	MSTORE  ; store 42 in address

Popping a stack would be as simple as looking at offset 2 (`__pStackPtr`) and
setting the stack ptr (0) to that value:

	PUSH 0  ; set pos
	MLOAD   ; load stack ptr
	PUSH 64 ; push prev stack ptr offset
	ADD
	MLOAD   ; load the prev stack ptr
	PUSH 0  ; set offset stack ptr
	MSTORE  ; set previous stack ptr
