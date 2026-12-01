<h1>Dell Laptop repair</h1>


<h2>Description</h2>
This repository describes the trial and error process used when updating and repairing the laptop I would use as my home media server
<br />


<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Diskpart</b>
- <b>Bash<b>

<h2>Environments Used </h2>

- <b>Windows 10</b>
- <b>Windows 11</b>
- <b>Linux Mint
- <b>Ubuntu Server
<h2>Program walk-through:</h2>

- This was my first step in starting my home media server.
- I found my wifes old laptop that she believed was broken, acquired a new charger and attempted to boot the ceturies old laptop.
- I was immediately greeted with an error for Battery health and ordered a new one.
- disassembly of this model dell latitude made the battery replacement simple with a total of 10 Philips head screws and a surprisingly easy snap on back case.
- I attempted to boot to windows 10 and update, expectedly this dell ran incredibly slow, I had hoped updates and defragging the HDD would solve this...
- They did not.
- Sluggish performance persisted and I received notifications Windows 10 was EOL so I attempted to upgrade to windows 11.
- With a short brake and a little research I was able to enable secureboot and install Windows 11... This also didn't speed up an older laptop with an hdd and somewhat limited ram.
- I decided to move away from windows and try something much more lightweight, settling on Linux mint for attempt number 3...
- Linux does indeed perform well with older hardware.
- With an expectedly slow bootup our repaired dell now operated at a functional pace, and I would proceed to use this laptop for the next several months during my study and practice of Linux for my CompTIA certifications.
- During this time my wife dropped and broke her current laptop and the cost to purchase a new chassis would be about as much as the used laptop I found to replace it.
- I harvested the usable ram and installed it into my Linux machine which would now sport a oddly sized 26gb of ram.
- The 1tb NVME would be donated to my gaming PC due to the lack of m.2 ports in the laptop.
- However, my nephews crashed power supply would provide me with a 250gb sata that would be a direct fit to replace the hard drive. 
- This is what I would flash Ubuntu server onto to begin my home media server.

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
