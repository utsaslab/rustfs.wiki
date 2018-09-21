## Doing these steps, hello_nvme_bdev_rust worked for me!

mkdir vagr
cd vagr
../home/dmoore/spdk/scripts/vagrant/create_vbox.sh -s 512 -n 1 -v ubuntu16

git submodule update --init
./configure --enable-debug
make

export SPDK_INSTALL_DIR=/home/vagrant/spdk_install
export DPDK_INSTALL_DIR=/home/vagrant/spdk_repo/spdk/build

curl https://sh.rustup.rs -sSf | sh
source $HOME/.cargo/env

sudo ./scripts/setup.sh
./scripts/gen_nvme.sh
vim ~/rustfs/examples/hello_nvme_bdev/bdev.conf
replacing last two lines with results from gen_nvme.sh
	[Nvme]
	  TransportID "trtype:PCIe traddr:0000:00:0e.0" Nvme0

sudo -E /home/vagrant/.cargo/bin/cargo run

tail of the output:
   Writing to the bdev <br/>
   bdev io write completed successfully <br/>
   Reading io <br/>
   string buffer size without nul terminator: 14 <br/>
   Read string from bdev: Hello World! <br/>

Seems to work!