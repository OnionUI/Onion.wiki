
![development](https://user-images.githubusercontent.com/7110113/184558441-dc2783c1-0447-489d-9bde-b99d63b6d4b7.png)

***
## <sup><img align="left" src="https://user-images.githubusercontent.com/7110113/184558641-185a695f-5e13-496e-a076-e6f5850afc55.png" width="54"></sup> Dev environment

The build environment is based on [Shaun Inman's docker image](https://github.com/shauninman/union-miyoomini-toolchain).

We recommend to use a Linux VM with Docker installed. For example you can use [VMware Workstation Player](https://www.vmware.com/fr/products/workstation-player.html) or [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

You can find pre-installed Linux images on [linuxvmimages.com](https://www.linuxvmimages.com/)


***
## <sup><img align="left" src="https://user-images.githubusercontent.com/7110113/184558671-f3b1f71c-8aee-4969-8a77-d1ec34eb48f4.png" width="54"></sup> How to build

Docker must be installed and running. 

The following command lines will install the required Docker image to get the preconfigured Toolchain for compilation (credits: [Shaun Inman](https://github.com/shauninman/union-miyoomini-toolchain)), compile all the sources and make a release.

Open a Terminal and type : 

`git clone --branch dev-latest https://github.com/OnionUI/Onion.git`

`cd Onion/`

`make git-submodules`

`sudo make clean with-toolchain` (optionally add `CMD=dev` to enable debug logging) 

Done !


## Toolchain access

You can also use the command `make toolchain` to get access to the toolchain docker image, here to can run any commands, like `make dev`.


## First install

Then you have to copy the files from `dist/full` or `dist/core` to your SD card, you can overwrite existing files, no need to clean some folders anymore.

The `dist/full` is the `core`, plus an updated version of RA, console icons, themes, and the ScummVM BIOS files.

## Updating the core

When you've installed *new Onion*, you can just copy the files from the `build/.tmp_update` folder for testing subsequent builds.

***
## <sup><img align="left" src="https://user-images.githubusercontent.com/98862735/185721213-ea30e20a-b326-4387-bf38-60d46592f7e0.png" width="54"></sup> How to get involved

The Onion Dev Team are an open and friendly bunch that welcomes contributors and collaborators.

If you are a developer wishing to support the project by getting involved, or if you have a specific feature you would like to implement yourself, please feel free to reach out.

The best way to do this is to contact a member of the [Core Team](https://github.com/OnionUI/Onion/wiki/5.-Acknowledgments) by joining the _Retro Game Handhelds_ [Discord Server](https://discord.gg/Jd2azKX).
There you will find a _Miyoo Mini_ [specific channel](https://discord.com/channels/529983248114122762/891336865540620338/) which also includes an _Onion - Dev Thread_ for development activities.

***

## Branch Structure

![image](https://user-images.githubusercontent.com/44569252/188330824-ece33290-e1a2-477c-93ba-40bb340101b5.png)

The development process is split into 3 branches, `main`, `dev-latest`, and `dev-next`.
- The `main` branch is for public releases.
- The `dev-latest` branch is for bugfixes (meant for the next subminor release - v4.x.*).
- The `dev-next` branch is for new features (meant for the next minor release - v4.*.0).

When contributing a bugfix create a fork from `dev-latest` and make a PR merging with this branch.
When contributing a new feature create a fork from `dev-next` and make a PR merging with this branch.