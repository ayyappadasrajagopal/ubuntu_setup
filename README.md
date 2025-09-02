# ubuntu_setup

🔹 Method 1: Install from Microsoft Repository (Recommended)

This ensures you always get the latest updates.

Update packages

sudo apt update
sudo apt install software-properties-common apt-transport-https wget -y

Import Microsoft GPG key
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add 

Enable VS Code repository
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/code stable main"

Install VS Code

sudo apt update
sudo apt install code -y


🔹 Method 2: Install via .deb package (Quick)

Download .deb file from official site:
👉 https://code.visualstudio.com/Download

Install it:
sudo apt install ./code_*_amd64.deb

Method 3: Install via Snap (Easiest)
sudo snap install --classic code


🔹 Launch VS Code

From terminal:
code
