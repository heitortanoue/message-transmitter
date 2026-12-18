# Message Transmission Project 📨

## Description
This project simulates message transmission between a transmitter and a receiver across different communication layers.

## Project Structure

### 1. main.py
The entry point of the program. Here, we define the constants used throughout the program and call `aplicacaoTransmissora` to start the transmission.

### 2. transmissor.py
Defines the functions and layers responsible for transmitting the message. The message is captured, converted into bits, passes through error control, and is finally sent over a communication medium.

### 3. meiodecomunicacao.py
Simulates the communication medium. Bits may be corrupted here according to a defined probability. Afterward, the bits are passed to the receiver's physical layer.

### 4. receptor.py
The receiver is responsible for receiving the message, checking for possible errors using the configured error control, and then decoding the received bits back into the original message.

### 5. utils.py
Defines helper functions and constants used throughout the program. This module also contains functions to compute and verify transmission errors.

## Installing Dependencies

The project includes a `requirements.txt` file listing all libraries needed to run the project. To install these dependencies, follow the steps below:

1. Make sure Python is installed on your machine. If not, you can download it [here](https://www.python.org/downloads/).

2. Creating a virtual environment for the project is recommended to avoid version conflicts across projects. To create and activate a virtual environment:

   - On Windows:
     ```bash
     python -m venv env_name
     env_name\Scripts\activate
     ```

   - On macOS/Linux:
     ```bash
     python3 -m venv env_name
     source env_name/bin/activate
     ```

3. With the virtual environment activated (or skipping this step if preferred), navigate to the project folder and install the libraries listed in `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

You now have all dependencies installed and can run the project.

## How to Use

1. Configure the constants in `utils.py` as needed.
2. Run `main.py`.
3. Enter the message you want to transmit.
4. Follow the transmission and reception process through the console output.

## Authors

- Beatriz Cardoso de Oliveira
- Heitor Tanoue de Mello - 12547260
