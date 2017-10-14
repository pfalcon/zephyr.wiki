For non-interactive apps, it makes to enable CONFIG_NET_SHELL, then shell can be used in parallel with the main app functioning:

~~~
shell> select net  
net> help
...
net> iface
...
net> mem
Fragment length 128 bytes
Network buffer pools:
Address		Count	Name
0x0041b2f4	4	RX
0x0041b310	2	TX
0x0041b38c	16	RX DATA
0x0041b3ac	16	TX DATA
~~~
