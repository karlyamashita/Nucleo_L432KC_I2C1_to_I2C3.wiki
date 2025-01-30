Welcome to the Nucleo_L432KC_I2C1_to_I2C3 wiki!

**Note:** While this project is using internal pullups on the I2C bus, it is vital that you use **external pullup resistors** on the actual product(s).

This is a simple project to receive a simple UART command with 6 bytes. The FW will parse the UART data and have the Master I2C send the 6 bytes in interrupt mode. The Slave is set to receive the 6 bytes in interrupt mode. In the Slave callback, a flag is set to indicate a new packet has been received. In polling we can check for this flag. We can then take the data that the I2C Slave received and send it over the UART VCP port as a reply to the original UART command.

### Hardware used
* NUCLEO-L4332KC
* 2 header jumper wires.

### Software used
* STM32CubeIDE
* Docklight

### Prepping the NUCLEO_L432KC
* We need to connect the I2C1/I2C3 SCL and SDA to each other. 
* Connect PA9 to PA7 (I2C1) and PA10 to PB4 (I2C3).

![Nucleo-L432KC](https://github.com/user-attachments/assets/c640bec5-9687-476c-802a-8c222ef4b93c)


### Starting a new project
* Start STM32CubeIDE and create a new Board Project






