**Introduction: ** Welcome to Project Hurt Locker. Your mission should you choose to accept it is to defuse this FPGA bomb(Note: not a real bomb). This is a fun activity with three modules to 'defuse' a bomb. The modules include a memory sequence game, a just dance with wasd and morse code puzzle. 

**Design**
![Block Diagram](https://i.imgur.com/PlI9gdk.png)
Our Top level design features a PLL, VGA controller, and a block that runs our FSM and the VGA output. Inside of the main block we created entities for our three modules as well as entities for keyboard input and text generator. Each module has its own FSM inside of it that only runs when the top level sends an enable.