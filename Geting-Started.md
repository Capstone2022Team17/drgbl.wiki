# Setup Project

FIXME!

1. Install Vivado
   - We have used 2019.2, 2021.2, and 2022.2, and they all compile the project fine.
2. You are going to want to install LiteX on your computer.
   - Follow the [LiteX QuickStart Guide](https://github.com/enjoy-digital/litex/wiki#quick-start-guide) to install LiteX and other repositories needed for the project to run.
3. You will need to download our forked versions of the [LiteX board Repository](https://github.com/Capstone2022Team17/litex-boards). 
   - This is so you can run the updated version of `xilinx_alveo_u280.py`, which has the updated code.
   - This will eventually change once we have a fully working project that can test the HBM Memory, and we will be adding our code to the main LiteX boards repository.
   - Follow these steps:
     - After installing Litex with the litex_setup.py script, then from the directory litex was installed in, run the following to add our repositories:
```
cd litex
git remote add drgbl git@github.com:Capstone2022Team17/litex.git
git pull drgbl main
cd ../litex-boards
git remote add drgbl git@github.com:Capstone2022Team17/litex-boards.git
git pull drgbl main
```
4. Before generating the bitstream, source Vivado:
```
source /tools/Xilinx/Vivado/2022.2/settings64.sh
```
5. Run the following command to build (and load) the bitstream:
```
python3 litex-boards/litex_boards/targets/xilinx_alveo_u280.py --csr-csv csr.csv --with-analyzer --uart-name crossover+uartbone --build --load
```
6. Once the bitstream is loaded, run the following command to start a server through the UART port:
```
litex_server --uart --uart-port /dev/ttyUSBX 
```
(where X is the ttyUSB port number)
7. Once the server is running, open a new terminal and navigate to the main directory where Litex was installed. To run with the gui, run the following command:
```
python3 litex/litex/tools/hbm_script.py gui
```

Optionally, to run this project without the gui, start the litex terminal with the following command:
```
litex_term /dev/ttyUSBX
```
Then the program will run with our hbm bandwidth commands in the bios.



