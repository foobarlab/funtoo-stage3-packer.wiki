## Funtoo Linux on Virtualbox with Packer/Vagrant

Three different Virtualbox images boostrap each next box like:

[Funtoo-Stage3](https://github.com/foobarlab/funtoo-stage3-packer) -> [Funtoo-Base](https://github.com/foobarlab/funtoo-base-packer)
 -> [Development](https://github.com/foobarlab/development-packer)

### [Funtoo-Stage3](https://github.com/foobarlab/funtoo-stage3-packer) 

This box is an initial Funtoo install from stage3.tar.gz with additional software to be able to basically run in Virtualbox. It is using the default kernel from the stage3 file.

### [Funtoo-Base](https://github.com/foobarlab/funtoo-base-packer)

This box contains some more software like a basic graphical user interface (X11 and Fluxbox) which can be enabled on demand (disabled by default). Additional software like basic system services and commandline tools. For further automation Ansible is included. The box has a custom kernel to provide optimal performance and functionality in Virtualbox.

### [Development](https://github.com/foobarlab/development-packer)

This box is providing a versatile full-stack development environment for many popular programming languages. Several services can be enabled, like webservers, databases, messaging, streaming and many more network services. Administration of the environment is possible by web browser in addition to SSH, Ansible or Vagrant. A basic 3d-accelerated GUI is enabled by default and allows graphical tools to be used. The box is prepared for Docker integration, running emulated environments and interaction with external hardware and software.

