# OLED Watch

An analog watch face on an SSD1306 OLED, driven by an STM32L476 (Bonus Lab 2). The microcontroller's real-time clock keeps the time, and the program redraws the dial, the 12, 3, 6 and 9 markers, and the hour, minute and second hands from it.

## Wiring

Connect the OLED's SDA to SDA, SCL to SCL, VCC to 3.3 V and GND to GND.

`bonus_lab_2.c` uses the course's I2C and SSD1306 driver files, which are not in this repo.
