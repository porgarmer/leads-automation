How to setup and run the Leads Automation System
The first step is to install WSL or Windows Subsystem for Linux. But to install WSL we need to first check if virtualization is enabled on the PC. To do that, we need to go to Task Manager, then to the performance tab, and then click on CPU. We need look for the “Virtualization” in the bottom right. 

 ![alt text](image-4.png)

If it says enabled, you can skip to the bottom where the steps to install WSL is. If it’s not, we need to enable it. 
To enable virtualization, we must activate it in your computer's BIOS/UEFI settings, typically under CPU configuration (labeled Intel VT-x, AMD-V, or SVM mode). Afterward, enable the "Virtual Machine Platform" in Windows Features. Access BIOS by restarting and pressing F2, F10, or Delete. [1, 2, 3, 4, 5]
Steps to Enable Virtualization
1.	Check Status: Open Task Manager (Ctrl + Shift + Esc), go to Performance > CPU to see if "Virtualization" is listed as Enabled.
2.	Enter BIOS/UEFI:
o	Restart your computer.
o	Immediately start pressing the BIOS key (usually F2, F10, F12, or Delete).
o	Alternative (Windows): Go to Settings > Update & Security > Recovery > Restart now > Troubleshoot > Advanced Options > UEFI Firmware Settings.
3.	Enable Virtualization in BIOS:
o	Look for a menu named "Advanced," "CPU Configuration," or "Processor".
o	Find "Intel Virtualization Technology," "Intel VT-x," "AMD-V," or "SVM Mode".
o	Change the setting to Enabled.
4.	Save and Exit: Press F10 to save changes and restart the computer.
5.	Enable in Windows:
o	Type "Windows features" into the search bar.
o	Select Turn Windows features on or off.
o	Locate Virtual Machine Platform (and optionally Hyper-V), check the box, and click OK. [1, 2, 3, 4, 5, 6, 7]
Key Terms by Manufacturer
•	Intel: Intel Virtualization Technology, VT-x
•	AMD: SVM Mode, AMD-V
•	Common BIOS Keys: F2 or Delete (ASUS, ASRock), F10 (HP), F2 or F12 (Dell), F1 or F2 (Lenovo)

Enable Windows Features
•	Press Windows Key or click on the Start button, type Turn Windows features on or off, and press Enter.
•	Scroll down and check the box for Virtual Machine Platform and Windows Subsystem for Linux.
•	Click OK, wait for Windows to apply the changes, and restart your PC. [1, 2]

We can now install WSL. 
To install the Windows Subsystem for Linux (WSL), open PowerShell or Windows Command Prompt in administrator mode (right-click, "Run as administrator") and run the WSL --install command. This single command enables required features and installs Ubuntu by default, requiring a system restart afterward. [1, 2] You can also find PowerShell or the Command Prompt by typing it in windows search and right click “Run as administrator"


Steps to Install WSL:
1.	Open Terminal as Admin: Right-click Start, select "Windows Terminal (Admin)", "PowerShell (Admin)", or "Command Prompt (Admin)".  You can also find PowerShell or the Command Prompt by typing it in windows search, right click and choose “Run as administrator”.
2.	Run Install Command: Type wsl --install and press Enter.
3.	Restart Computer: Restart your machine to finalize the installation.
4.	Set Up Linux: After restarting, a console window will open to complete the installation and prompt you to create a username and password for your Linux distribution. [1, 2, 3, 4, 5, 6]
Notes:
•	Default Distribution: The command installs Ubuntu by default.
•	List Distributions: To install a different Linux distribution, use WSL --list --online to see available options, and WSL --install -d <DistroName> to install a specific one.
•	Launching WSL after install: To launch WSL after install, just open a command prompt and “wsl” and press Enter.

The next step is to install the docker engine. Below are the commands we need run in order to install docker. Just paste each command one by one after each command is done executing.

Start WSL by opening Command Prompt or Powershell and typing “wsl” pressing Enter.  Then run these commands one by one,
Ubuntu/Debian

1. sudo apt update 
2. sudo apt install -y ca-certificates curl gnupg lsb-release
3. sudo install -m 0755 -d /etc/apt/keyrings
4. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg 
5. sudo chmod a+r /etc/apt/keyrings/docker.gpg
6. echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /7. etc/apt/sources.list.d/docker.list > /dev/null
8. sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
9. sudo systemctl enable --now docker
10. sudo usermod -aG docker $USER  
11. exit
12. wsl
13. docker run hello-world


If everything worked perfectly, something like this should show up:

 ![alt text](image-5.png)

After this clone the repository. For easy access, we’ll just clone the repo in the Desktop.
1.	Open File Explorer, and click Desktop on the left side. In the URL bar, type cmd and press Enter to open the command prompt. 
![alt text](image-6.png)
2.	Once cmd, is open, type in this command: git clone https://github.com/porgarmer/leads-automation.git
a.	If you don’t have git installed, you can download it here https://git-scm.com/install/windows and click this Git for Windows/x64 Setup. After downloading, click on the downloaded file and just follow the instructions from there.
3.	Open the cloned repo in Visual Studio code. You can download VS Code here https://code.visualstudio.com/download and clicking on the System Install x64 under windows. To open the folder in VS Code, click on “File” on the top left menu, choose “Open Folder”. Locate the repo, in this case it’s in Desktop. Click on the folder and select “Select Folder”. Now the project is opened in VS Code.
4.	Open a terminal by clicking Terminal, then New Terminal in the top left menu. Or if there are three dots after Run, click that to find the Terminal option.
5.	Run this command “python -m venv venv”.
a.	 If you don’t have python installed, you can download it here https://www.python.org/downloads/. Scroll down a bit, and choose “Download” on the latest version that says “bugfix” in the maintenance status. After going into the download page of the person, scroll down until the Files section, and click on the “Windows installer (64-bit)”. Click on the downloaded .exe file, after 
![alt text](image-7.png)
the window opens, click the checkbox for “Add python.exe to PATH”. Then click 
![alt text](image-8.png)
Install Now. Wait for the install to finish. Restart VS Code if you already have it open. To check if python successfully installed, run “python –version”. If the version of you install appears, then the install was successful. 
6.	After creating the virtual environment, run this command:  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
7.	Run “venv/Scripts/Activate”. If a green “(venv)” appears on the terminal, that means the virtual environment successfully activated.
8.	Next, run “pip install -r requirements.txt”, then wait for every package to be done installing.
9.	Now create a .env file. To do that, go inside the repo folder, right click any blank space. In the context menu, hover on “New”, and choose “Text Document”. Remove the file name, and change the extension from .txt to .env. 
10.	Go back in VS Code, and paste these values: 
AGE_ADDRESS_FILL_LIMIT=600
ENRICHMENT_LIMIT=800
VERIPAGES_LIMIT=800
EXPORT_LIMIT=800

SPIDER_LIMIT=2000
DB_URL=mysql+mysqlconnector://kevin:Core%402002@192.168.68.200:3306/leads
11.	If these database credentials don’t work, please go talk to sir Kevin.

Now, we need to open another terminal, run WSL and install the Redis docker image. To open a new terminal, click on the plus sign on the bottom right side, here:

![alt text](image-9.png)

Type “wsl” and press Enter. We need to start docker using “docker start”. But having to type that every time is a hassle. We want docker to start automatically every time we start WSL. In order do that, type “sudo nano /etc/wsl.conf”. Use the arrow keys to navigate and set systemd=true. After that, press “CRTL+O”, press Enter, then press “CTRL+X”. Logout of WSL by typing exit and pressing Enter.
Type “wsl” again, then press Enter. Check if docker is already running. Type “docker ps -a”, if a list of containers appear, that means docker is already running. If an error saying “daemon not running”, then redo the steps of setting systemd=true. 

Now that we have docker running, type “docker compose up -d” to setup redis. Type “docker ps -a” to check the current running containers. Look for a container named “redis-crawler” and check the status. If it’s Up to – seconds, then that means the container is running. Redis will already start automatically every time docker runs, and docker already runs automatically every time WSL starts. Now we just need to start WSL automatically when the PC starts. 

Open Task Scheduler by clicking the Start menu and searching for “Task Scheduler”. In the Actions Tab at the right side, click “Create Task”. 

![alt text](image-10.png)
 
Name the task “Wake WSL” or whatever name you want. Then at the bottom, click on “Run whether is use is logged on or not”, then in the “Configure for”, choose “Windows 10” in the dropdown. 

![alt text](image-11.png)

Go to the Triggers tab, and click on New. Click the “Begin the task” dropdown, and choose “At startup”. Click ok. Next in the Actions tab, click on new again. In the “Program/script”, type in “wsl.exe”. In the arguments, type “-d Ubuntu -e dbus-launch true”. The in Start in, type “C:\Windows\System32\”. 

![alt text](image-12.png)

In the Conditions tab, under Power, uncheck “Start task only if the computer is on AC power”. After that, click OK. Restart the pc. After restarting, open the Terminal or CMD, then type “wsl -l -v” and press Enter. Check if Ubuntu is running. If it is, then the task successfully ran WSL automatically. If the status is stopped, try deleting the task by right clicking on it and clicking Delete. Then re-do the steps for creating the task, restart your pc again, and type “wsl -l -v” in the Terminal or CMD to check.
 
Now the setup is done. For a first time run, we’ll have to run the goodreads scraper first, then run the master_pipeline script. To run the scraper, type “scrapy crawl goodreads”, and the scraper will start crawling GoodReads and scraping books and authors. Have the scraper run for about 4 hours first or until it finishes scraping. After the scraper is done, run the master_pipeline script that will run in order the script that fills the author’s age and address, the Veripages script, and the exporter script. The command would be “python -m master_pipeline.master_pipeline”. The Veripages script will take the longest, it will take about 6 hours. How long the scraper and the Veripages script will take to finish depends on the limit you set. For less hassle, just copy the limits that I set. 

The system will take about 10 hours in order to finish, but work hours are only 8. So for a first time run, run first the Goodreads scraper only. In the next day, you can now run both the scraper, and the master_pipeline scripts simultaneously. Just open two terminals, and type in the commands to run the scraper and the master_pipeline. 

If the Veripages script is still not done filling in author info and it’s almost time to time out. Just close the chrome window, and wait for the script to fully stop. You’ll know when the script has stop when the current working directory appears again.

When the Veripages script has fully stopped, we can now manually export the leads that the Veripages script has generated with the command “python -m exporter.exporter”. You can find the exported leads in the “exports” folder. 
