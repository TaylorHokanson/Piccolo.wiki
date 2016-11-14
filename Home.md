## Build Log

### Circuit Board (etched from Eagle file)
All components on board must be as flat as possible. Pro Micro cannot be attached with male pin headers in standard manner. Instead, you must solder them in such a way that the Pro Micro lays flat on the PCB with no plastic from the headers in between. I also had to resolder my caps - if they stick up at all they can bind travel along the Y axis.

### Programming
The Pro Micro is easy to temporarily brick if you try to upload code to it incorrectly. It's easy to forget that there are multiple processor speeds for this board, and uploading the wrong one will bork the system and prevent future uploads. If this happens to you, see [these instructions](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/troubleshooting-and-faq).