# The GNU ARM Eclipse OpenOCD

## Contents
1. [Overview](#overview)
1. [Compatibility](#compatibility)
1. [Benefits](#benefits)
1. [Download](#download)
1. [Install](#install)
1. [Updates](#updates)
1. [Build details](#build-details)

## Overview

The **GNU ARM Eclipse OpenOCD** is a new distribution of [OpenOCD](http://openocd.sourceforge.net), customised for a better/more convenient integration with the **GNU ARM OpenOCD Debugging** plug-in.

## Compatibility

Although it was designed with the GNU ARM Eclipse plug-ins in mind, it can easily be used with any other debugging environment, being fully compatible with the original distribution.

Even more, the Windows version supports the same targets as the version distributed by Freddie Chopin. Similarly, the OS X and GNU/Linux versions support almost the same targets.

## Benefits

For Windows and OS X users, the main advantage of using **GNU ARM Eclipse OpenOCD** is the convenient install/uninstall/upgrade procedure.

  * the Windows version is distributed as a setup wizard that handles all install details, including adding the proper keys to the windows registry, that can help the plug-in to automatically discover the OpenOCD location;
  * the OS X version is distributed as a standard .pkg install package.
  ![The OpenOCD Windows setup wizard.](images/2015/openocd-setup-wizard.png)

Although most GNU/Linux distributions already provide different versions, we also provide a Debian x64 version of OpenOCD, which, compared to the standard distribution, has the advantage that is a standalone package, that includes all required libraries and can be installed at any location.

## Download

All **GNU ARM Eclipse OpenOCD** versions are available from the GitHub [OpenOCD Releases](https://github.com/gnuarmeclipse/openocd/releases) page.

![The OpenOCD Download section.](images/2015/github-gae-openocd-releases.png)

## Install

The details of installing the **GNU ARM Eclipse OpenOCD** on various platforms are presented in a dedicated [OpenOCD install](Install) page.

Please note that the OpenOCD debugging **plug-ins are not included** in these packages, and need to be installed as usual.

## Updates

The current stable version of the **GNU ARM Eclipse OpenOCD** packages is 0.9.0. Future versions are planned to follow shortly after new original releases. Development versions based on the current repository content may be available from time to time.

## Build details

For those interested on the procedure used to build these packages, there are dedicated pages for each platform on the <a href="http://gnuarmeclipse.livius.net/wiki/Main_Page#OpenOCD" target="_blank">project wiki</a>. The <a href="http://gnuarmeclipse.livius.net/wiki/The_OpenOCD_build_procedures" target="_blank">build process</a> is also explained in detail in a <a href="http://gnuarmeclipse.livius.net/wiki/The_OpenOCD_build_procedures" target="_blank">separate page</a>. However, the ultimate source for details are the build scripts themselves, all available from the <a href="https://sourceforge.net/p/gnuarmeclipse/openocd/ci/gnuarmeclipse/tree/gnuarmeclipse/" target="_blank">subproject repository</a>.