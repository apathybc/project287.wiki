Modular Design:

This project was implemented using 5 Verilog (.v) files:

projectvga.v: This is our top level entity, it holds all of the major code for our project. It instantiates our vgadadapter module for getting input and displaying it to the screen. It also contains our code inside a FSM for our tic-tac-toe board, shapes, and the logic behind our entire game including the different modes, how to detect turns, and when to detect a winner.

vga_adapter.v: The adapter uses VGA mode signalling to initiate the 640x480 resolution mode on a computer monitor, with a refresh rate of approximately 60Hz. It is designed for easy use in an early digital logic design course to facilitate student projects on the Altera DE2 Educational board. This implementation of the VGA adapter can display images of varying colour depth at a resolution of 320x240 or 160x120 superpixels. (Taken from the description listed on the vga_adapter.v file)

vga_address_translator.v: This file converts a user specified coordinates into a memory address. (Taken from descrption on vga_address_translator.v file)

vga_controller.v: This file implements the VGA controller. It assumes a 25MHz clock is supplied as input. (Taken from descrption on vga_controller.v file)

vga_pll.v: This file allows for communication from the board to the VGA and operates its input and output clock.