The **mb997d** is a STM32 development kit from [STMicroelectronics](https://www.st.com/content/st_com/en.html)

This **mb997d** is an internal label for the [STM32F4-Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html)
product.<br>
The product is released to allow customers feature evaluation of the embedded micro-controller: [STM32F407VG](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html)

The **mb997d_code** project is an attempt to allow developers design programs without the traditional eclipse based ide<br>
but instead use the editor and terminal of choice.<br>
The programming language used is C.<br>

<img width="920" height="475" alt="image" src="https://github.com/user-attachments/assets/26eec9b9-223b-4e09-ab46-dd4595d4cf57" />

Simple format separates:<br>
- customer app (your code)<br>
- external ext dependencies (HAL for STM32F407VG)<br>
- script (build app and ext and handle board downloading and debug)<br>
- run.py (cross-platform handling them all)<br>

<img width="708" height="319" alt="image" src="https://github.com/user-attachments/assets/2b7a0e6c-f58b-482f-9e11-82f2bb28a196" />
<br>

Customer app separates:
- bsp (specific related mcu pinout, memory sections, linker and enabled options)<br>
- src (helper sources for modular implementation -- reduces complexity)<br>
- main.c (main entry that makes use of the **src** helpers)<br>
- xmake.lua (compiles the app but its the **script/xmake.lua** which centralizes the all other xmake.lua)

Explore the other pages to learn more.