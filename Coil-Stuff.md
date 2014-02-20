<br>10:22:35 PM One: ping Twooo
<br>10:22:46 PM Twooo: pong
<br>10:22:48 PM One: Yay!
<br>10:23:02 PM One: I'm trying to figure out what kind of coil I need for that watch thing I was talking about.
<br>10:23:37 PM One: I'm looking at a Bluetooth audio chip. It says "Integrated amplifier for driving 16 Ω speakers"
<br>10:23:53 PM One: The chip I'm looking at is a little bigger than a quarter, and I'll probably need to design a PCB for it to sit on that'll be a little bigger.
<br>10:24:06 PM One: So, something around the diameter of a quarter should work, right? One inch.
<br>10:24:15 PM One: I haven't got a clue how to know if it will be able to make a field that reaches the wrist magnet, though.
<br>10:24:29 PM Twooo: in the name of science.. please PLEASE stop using imperials..
<br>10:24:34 PM Twooo: it makes my head hurt.
<br>10:24:49 PM Twooo: other than that.. i'd say you have to wind your own coil
<br>10:25:01 PM Twooo: coils the size of a watch are not exactly common.
<br>10:25:32 PM One: My apologies, I forget that I'm brainwashed.
<br>10:26:22 PM Twooo: since we talk about brainwashed stuff..
<br>10:26:46 PM Twooo: you want to get some magnetic wire (which is super misleading since it's non maganetic wire, aka copper, with a thin insulation layer)
<br>10:26:56 PM Twooo: and simply wind a coil to fit your needs
<br>10:27:08 PM Twooo: the thinner the wire, the higher the resistance per meter wire..
<br>10:27:51 PM One: So, I'll calculate that part somehow. What about making sure it reaches the subdermal magnet?
<br>10:27:52 PM Twooo: with the diameter of your coil and, the material thickness, etc, you can calculate the number of turns you want and need for a certain current.
<br>10:28:04 PM Twooo: there is no making sure.
<br>10:28:16 PM Twooo: calculating magnetic fields is really nasty math
<br>10:28:43 PM Twooo: calculating the entire system, including the forces applied by the magnet would not that much worse than the original magnetic field part
<br>10:28:57 PM Twooo: but we lack a model for sensitivity of the skin. so in the end. not possible to calculate.
<br>10:29:10 PM One: Gotcha. So, trial and error?
<br>10:29:30 PM Twooo: things you can do: glue your targeted magnet onto your skin, add like a 2 to 5mm spacer on it, then put the coil on it. and power it up.
<br>10:30:07 PM Twooo: btw.. that math is so nasty, even the companies producing inductive charging products don't calculate it. they follow simple test procedures to trial and error to the correct results
<br>10:30:27 PM One: Oh, wow. That's fun.
<br>10:30:38 PM One: So, if it doesn't work…
<br>10:30:59 PM One: How do you increase the field given?
<br>10:31:55 PM Twooo: more current through the coil, or more windings on the coil
<br>10:32:28 PM One: Would thinner wire help with that, too?
<br>10:32:53 PM Twooo: a thinner wire has a higher resistance. so it limits the current for a given voltage, but allows you more windings
<br>10:33:06 PM Twooo: while thicker wire allows for more current at lower voltage, but you get less windings
<br>10:33:12 PM Twooo: as you can see... it depends on the rest of the system
<br>10:33:26 PM One: Understood.
<br>10:33:31 PM One: Hmm.
<br>10:33:32 PM Twooo: btw. you may not even want to use the output of the bluetooth chip
<br>10:33:41 PM One: ?
<br>10:33:45 PM Twooo: but maybe use it to drive an H bridge. to power the coil
<br>10:34:07 PM Twooo: you don't really need a 16bit analog audio signal on your coils.
<br>10:35:06 PM One: I don't understand. I need to understand H bridges first.
<br>10:35:31 PM Twooo: it's just 4 transistors.. where 2 are conducting at a time.
<br>10:35:45 PM Twooo: so you basically either put no voltage on your coil. or the supply voltage, or the reverse supply voltage
<br>10:36:11 PM One: How do you control it?
<br>10:36:39 PM One: I don't see how it helps, I think.
<br>10:37:28 PM Twooo: you can use discrete transistors, to get higher currents than what the bluetooth chip can deliver
<br>10:38:06 PM Twooo: but.. for now you could try with the output of the BT chip.
<br>10:38:12 PM One: So, it's an amplifier, then?
<br>10:38:28 PM Twooo: it's not exactly amplifying things
<br>10:38:38 PM Twooo: it's usualy used to controll motors. not coils
<br>10:38:47 PM Twooo: it's more like a power switch
<br>10:38:59 PM Twooo: in case your BT chip can't output enough current.. the H bridge can help