# Installation

In order to work with ROS 2 Lyrical Luth seamlessly, you need to setup Ubuntu 26.04.
We currently provide a setup script that does the necessary things for you.

## Steps

1. Install [Ubuntu 26.04 Resolute Raccon](https://releases.ubuntu.com/resolute/) [(Install Guide)](https://documentation.ubuntu.com/desktop/en/latest/tutorial/install-ubuntu-desktop/)
2. Download all of the contents of the setup folder from our cloud through this [link](https://nc-1803184566360930581.nextcloud-ionos.com/index.php/s/Y9oRg33PXdXDwff)
3. Make the script executable via: `sudo chmod +x ./setup.sh`
4. Execute the script via: `./setup.sh`
5. You will be prompted to setup the alternative for plymouth, please select the path containing `auxspace`
6. Clone the rover workspace via: `git clone https://github.com/AUXSPACEeV/rover.git`

> [!WARNING]  
> Do not run the script with `sudo`.

You're all done!
