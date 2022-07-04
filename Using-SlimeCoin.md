SlimeCoin is a customizable cryptocurrency addon for Slimefun!

This guide will teach you how to build and manage your own miners.

## The Miner
The Miner is the core component of mining crypto. This piece can be considered the "motherboard" of the system, where all of the parts are attached so that you can start earning crypto.

## Components
There are three internal components that make the miner run:
### Power Supply
The power supply is the component that provides power to the cooler and GPU. The power value listed under a power supply must be greater than or equal to the added power requirements of the cooler and GPU.
### Cooler
The cooler maintains the systems temperature by taking care of the heat produced by the GPU. The cooling power of a cooler must be greater than or equal to the amount of heat a GPU produces. If this requirement is not met, the system will simply shut itself down.
### GPU
The GPU is the hungriest component of the system. You must be able to maintain its temperature and meet its power requirements for the system to run.
### Rectifier
The rectifier is an electrical component that is placed as a separate block underneath the miner. When alone, the rectifier acts as a simple capacitor, but the miner also pulls energy from this block for power. Therefore, the miner does not use any direct connection to an energy network. The power capacity of the rectifier should be at least double the energy requirement of the miner when all components are inserted.