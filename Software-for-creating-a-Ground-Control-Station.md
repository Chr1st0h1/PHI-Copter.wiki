# Installing Bambu Studio on Ubuntu Using Flatpak

Flatpak is a system for software deployment and package management that allows you to install applications across different Linux distributions. Below are the steps to install Bambu Studio on Ubuntu using Flatpak.

## Prerequisites

1. **Install Flatpak**:
   If Flatpak is not already installed on your system, you can install it using the following commands:

   ```bash
   sudo apt update
   sudo apt install flatpak

Add the Flathub Repository: Flathub is a repository that hosts a wide range of applications. Add the Flathub repository to your system with the following command:

   ```bash
   flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo


2. **Install Bambu Studio**:
Install Bambu Studio: Use the following command to install Bambu Studio from Flathub:
flatpak install flathub com.bambulab.BambuStudio

3.  **Launch Bambu Studio**: 
After the installation is complete, you can launch Bambu Studio from your application menu or by running the following command in a terminal:

   ```bash
   flatpak run com.bambulab.BambuStudio

4. **Uninstall Bambu Studio**:
If you need to uninstall Bambu Studio, you can do so using the following command:

   ``b̀ash
flatpak remove com.bambulab.BambuStudio


