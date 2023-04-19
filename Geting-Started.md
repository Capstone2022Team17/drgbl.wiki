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



