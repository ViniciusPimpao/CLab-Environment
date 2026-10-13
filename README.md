# CLab-Environment
Automated Ubuntu and Python environment setup for complex networks and statistical physics research on Ubuntu 24.04.

## System Update, Drivers, and Necessary Package Installation

__1. Update the package list and install the latest versions__

```
sudo apt update && sudo apt upgrade
```

__2. Install the drivers for your machine__

```
sudo ubuntu-drivers autoinstall
```

__3. Install development essential tools to compile, run and debbug C/C++ programs, and other basic packages__

```
sudo apt install build-essential libgsl-dev libomp-dev libgslcblas0 pkg-config cmake cmake-qt-gui ninja-build valgrind htop git 
```

## Configure Git and GitHub

__1. Configure Git credentials__

```
git config --global user.name "your_name"
git config --global user.email your_email@example.com
```

To save your git credentials permanently, use the SSH key protocol.

__2. Create a new SSH key__

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Press Enter for the three questions asked to accept the default save location and create the key without an extra passphrase.

__3. Activate the SSH agent and add the key__

Start the `ssh-agent` to manage your keys in the background using the command

```
eval "$(ssh-agent -s)"
```

Now add your newly created private key to the agent

```
ssh-add ~/.ssh/id_ed25519
```

__4. Copy the public key__

Use the `cat` command to read the file

```
cat ~/.ssh/id_ed25519.pub
```

and copy the text printed.

__5. Add the key to GitHub__

Log in to your GitHub account, click in your profile picture, and access `Setting` > `SSH and GPG keys`. Add a new SSH key, identifying your machine in the title, and paste the copied key.

__6. Test the connection__

```
ssh -T git@github.com
```

If the configuration worked, you will see the message: `Hi your_user! You've successfully authenticated, but GitHub does not provide shell access.`

## Install and Configure Basic Productivity Apps
### Code Editor: Visual Studio Code (VSCode)

__1. Download the most recent `.deb` file, directly from Microsoft's servers__

```
wget -qO vscode.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"
```

__2. Install the downloaded package using `apt`__

```
sudo apt install ./vscode.deb
```

__3. Clean up the installation file__

```
rm vscode.deb
```

__4. Install basic extensions__

Programming language support:

- C/C++ (Microsoft)
- CMake (twxs)
- CMake Tools (Microsoft)
- Python (Microsoft)
- Black Formatter (Microsoft)
- Jupyter (Microsoft)

Local LaTeX compilation:

- LaTeX (Mathematic Inc)
- LaTeX Workshop (James Yu)

Recommended theme and aesthetics:

- Min Theme (Miguel Solorio)
- Symbols (Miguel Solorio)
- Rainbow CSV (mechatroner)

__5. Customize according to your preference (optional)__

This step is totally personal and not at all required to run programs. Therefore, it can be skipped if you want to get straight to the environment setup. 

In my case, I prefer to change the VSCode appearance font to JetBrains Mono. Install it in the terminal using the command

```
sudo apt install fonts-jetbrains-mono
```

For the terminal, I use JetBrainsMono Nerd Font with code ligatures, install it from the internet as shown below

```
mkdir -p ~/.local/share/fonts/JetBrainsMonoNerd
wget -qO /tmp/JetBrainsMono.zip "https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip"
unzip -q /tmp/JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMonoNerd/
rm /tmp/JetBrainsMono.zip
```

Then, open VSCode, go to the Command Palette (`Ctrl` + `Shift` + `P`) and customize it however you like. Personally, I configure the code editor as follows

```
{
    "workbench.iconTheme": "symbols",
    "workbench.colorTheme": "Min Light",
    "workbench.preferredLightColorTheme": "Min Light",
    "window.autoDetectColorScheme": true,
    "editor.fontFamily": "JetBrains Mono",
    "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font Mono",
    "symbols.hidesExplorerArrows": false,
    "editor.fontSize": 14,
    "editor.lineHeight": 1.8,
    "editor.wordWrap": "on",
    "workbench.list.smoothScrolling": true,
    "workbench.activityBar.compact": true,
    "workbench.preferredDarkColorTheme": "Min Dark",
    "breadcrumbs.enabled": false,
    "editor.cursorBlinking": "smooth",
    "editor.formatOnSave": true
    "workbench.startupEditor": "newUntitledFile",
    "editor.renderLineHighlight": "gutter",
    "workbench.editor.labelFormat": "short",
    "explorer.compactFolders": false,
    "editor.semanticHighlighting.enabled": false,
    "workbench.activityBar.location": "top",
    "window.menuBarVisibility": "compact",
    "window.commandCenter": false,
    "workbench.layoutControl.enabled": false,
}
```

### Browser: Helium

__1. Dowload Helium's security key__

```
curl -fsSL https://raw.githubusercontent.com/imputnet/helium-linux/main/pubkey.asc | sudo gpg --dearmor -o /usr/share/keyrings/helium.gpg
```

__2. Add the repository__ 

```
echo "deb [signed-by=/usr/share/keyrings/helium.gpg] https://pkg.helium.computer/deb stable main" | sudo tee /etc/apt/sources.list.d/helium.list
```

__3. Update the list and install the browser__

```
sudo apt update && sudo apt install helium-bin
```

### Reference Manager: Zotero

__1. Add the repository and install the `apt` version__

```
wget -qO- https://raw.githubusercontent.com/retorquere/zotero-pkg/master/install.sh | sudo bash
sudo apt update && sudo apt install zotero
```

__2. Install Better BibTex and Zotmoov plugins__

To better control the files and references in LaTeX, install these two plugins with the commands below

```
curl -s https://api.github.com/repos/retorquere/zotero-better-bibtex/releases/latest | grep "browser_download_url.*\.xpi" | cut -d '"' -f 4 | wget -i - -P ~/Downloads
curl -s https://api.github.com/repos/wileyyugioh/zotmoov/releases/latest | grep "browser_download_url.*\.xpi" | cut -d '"' -f 4 | wget -i - -P ~/Downloads
```

Then, open Zotero, and in the top menu go to `Tools` > `Plugins`, select the gear symbol, click in `Install Plugin From File` and select both plugins files from the `Downloads` folder, one at a time. After that, restart Zotero, and clean up the installers

```
rm ~/Downloads/zotero-better-bibtex-*.xpi ~/Downloads/zotmoov-*.xpi
```

__3. Configure files and references management__

In this architecture, we use Google Drive to store files synced in the cloud (see: [Google Drive Setup (Rclone)](#google-drive-setup-rclone)), such as heavy PDF files of books and papers, that will be attached to Zotero. Hence, to coordinate access to those files on different computers, go to `Edit` > `Settings` > `Advanced` > `Files and Folders` > `Linked Attachment Base Directory` and chose the Google Drive storage relative path `/home/user/GoogleDrive`, replacing it with your Ubuntu's user.

Then, to customize the citation keys for the references, go to `Edit` > `Settings` > `Better BibTeX` > `Citation keys`. You can chose it as you wish. For example I configure it to be the last name of the author, follow by the year and finally the first significant word of the document, given by the simple command

```
auth.lower + year + veryshorttitle.lower
```

Furthermore, to organize the citation exportation, I like to organize the ordem of the document metadata to be first the author, followed by the name of the work, the name of the publisher/journal, and so on, and also remove others that I consider irrelevant. You can costumize it however you want. To do that, go to `Edit` > `Settings` > `Better BibTeX` > `Export` > `postscript`, and paste

```
if (Translator.BetterBibTeX || Translator.BetterBibLaTeX) {
  this.remove('abstract');
  this.remove('shorttitle');
  this.remove('shortjournal');
  this.remove('extra');

  var order = ['author', 'title',  'journaltitle', 'date', 'volume', 'number', 'pages', 'doi'];
  
  this.fields.sort(function(a, b) {
    var oa = order.indexOf(a.name);
    var ob = order.indexOf(b.name);
    if (oa < 0) return 1;  
    if (ob < 0) return -1; 
    return oa - ob;
  });
}
```

Lastly, to move modified Zotero files to Google Drive and organize them, configure the path in `Edit` > `Settings` > `ZotMoov` > `Directory to Move/Copy Files To`, such as `/home/user/GoogleDrive`. With that, click on the document that you want to move to Drive directory with the right button, and select `ZotMooov: Move Selected to Directory`. You can also use the option `ZotMoov: Move Selected to Custom Directory` and select an specific folder in the tree.

__4. Organize the database files (optional)__

Zotero automatically creates a folder in the `home` directory, called `Zotero`, containing the files and citations database. However, I prefer to hide these data files, keeping the folder clear. To do that, firstly create a new folder in the hidden directory also created automatically by the app, that includes the Zotero's motor

```
mkdir -p ~/.zotero/zotero/data
```

Then, in Zotero, open in the top menu `Edit` > `Settings` > `Advanced` > `Files and Folders` > `Data Directory Location`, and chose the path of the new folder created `/home/user/.zotero/zotero/data`. With that, move the content of the older folder to the new one and delete it

```
mv ~/Zotero/* ~/.zotero/zotero/data/
rm -rf ~/Zotero
```

### Figure Editor: Inkscape

```
sudo add-apt-repository ppa:inkscape.dev/stable
sudo apt update
sudo apt install inkscape
```

### Music Player: Spotify

```
sudo snap install spotify
```

### Keep the Screen on: Caffeine

__1. Install Caffeine via `apt`__

```
sudo apt update && sudo apt install caffeine
```

__2. Configure automatic startup__

First, ensure that the autostart directory exists

```
mkdir -p ~/.config/autostart
```

Then, copy and paste the entire block below into the terminal and press Enter

```
[Desktop Entry]
Type=Application
Exec=caffeine-indicator
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name=Caffeine
Comment=Keeps the screen on
EOF
```

## Google Drive Setup (Rclone)

__1. Install Rclone and fuse mounting utility__

```
sudo apt install rclone fuse3
```

__2. Configure Rclone with Google Drive__


Start the Rclone configuration wizard

```
rclone config
```

and follow these responses in the interactive prompt

1. Press `n` (New remote) and give it the name `gdrive`;
2. Type the number corresponding to Google Drive;
3. Press `Enter` in `client_id` and `client_secret` to keep them empty as default;
4. Choose option `1` (Full access all files) for the access scope;
5. Press `Enter` in `service_account_file` and advance with `n` in `Advanced config`;
6. In `Use auto config?` type `y`. Then, your default browser will open automatically for you to log in to your Google account and grant permission;
7. Go back to the terminal, and press `n` for `Shared Drive`, unless your goal is to set up a shared team drive;
8. Press `y` to confirm the summary and `q` to quit the configurator.

__3. Create the mount directory__

```
mkdir -p ~/GoogleDrive
```

__4. Create the automatic startup service__

If it doesn't exist yet, create the folder for the user services files

```
mkdir -p ~/.config/systemd/user/
```

Create and open the service file in nano text editor

```
nano ~/.config/systemd/user/rclone.gdrive.service
```

Paste the content below into the file

```
[Unit]
Description=Montagem do Google Drive via Rclone (Alta Performance)
AssertPathIsDirectory=%h/GoogleDrive
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/rclone mount gdrive: %h/GoogleDrive \
    --vfs-cache-mode full \
    --vfs-cache-max-size 10G \
    --dir-cache-time 72h \
    --vfs-cache-max-age 24h \
    --poll-interval 10s \
    --log-level INFO
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

After updating the file, apply the changes in the terminal with the commands

```
systemctl --user daemon-reload
systemctl --user enable rclone.gdrive.service
systemctl --user start rclone.gdrive.service
```

## Python Environment

__1. Install Python and related tools__

```
sudo apt install python3 python3-wheel python3-pip python3-venv python3-dev python3-setuptools
```

__2. Install `graph-tool` via `apt`__

Make sure to install `graph-tool` with the `apt` package manager to avoid failures due to missing C++ dependencies on the system with `pip` installation, since this module is almost entirely written in C++

```
sudo apt install python3-graph-tool
```

Find the path where the package has been installed

```
python3 -c "import graph_tool; print(graph_tool.__path__)"
```

Take note of this path printed by the terminal, it will be used in step 4.

By default, the standard path where Ubuntu keeps packages installed via `apt` is `/usr/lib/python3/dist-packages`, but it may vary depending on the system and Python versions.

__3. Create and activate a virtual environment__

```
python3 -m venv clab
source clab/bin/activate
```

__4. Make this environment load automatically__

Open `~/.bashrc` file

```
nano ~/.bashrc
```

Add the following line at the end of the file

```
source ~/clab/bin/activate
```

Now, to make graph-tool and other system modules available in the isolated environment, create a `.pth` bridge file

```
nano ~/clab/lib/python3.12/site-packages/dist-packages.pth
```

containing the path printed in step 2.

__5. Install basic modules with `pip`__

```
pip install --upgrade numpy scipy matplotlib ipython jupyter pandas sympy statsmodels nose openpyxl scikit-learn xgboost catboost scikit-image networkx igraph beautifulsoup4 scrapy selenium
```

## Local LaTeX Compilation

Install the complete version of TeX Live, including all packages, libraries, and fonts in the LaTeX ecosystem

```
sudo apt install texlive-full
```

With that, you are ready to compile LaTeX files (.tex) in VS Code. Just ensure that you have installed the LaTeX and LaTeX Workshop extensions.
