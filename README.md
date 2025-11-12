 ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/e6dab8a75648f557766127b0e9cfa060ad2afbf8/2025-11-12%2020_13_23-Window.png)

# Gensyn-codeassist-VPS-installation
Codeassist Installation on VPS is explained step by step.
# System requirements:
:bulb:

|  Component      | Minimum System Requirements       |
| --------------- | --------------------------------- |
| **CPU**         | Min. 8 or more vCPU               |
| **RAM**         | Min. 8 recommended 16 or more GB  |
| **Disk**        | Recommended 60 to 70 GB SSD       |

---

## Why Are We joining Codeassist ?

* By joining this test, you’ll help improve CodeAssist, a privacy-first AI coding assistant that runs locally and adapts to your personal coding style.

:sparkles: Your benefits:

* Early access to next-gen decentralized coding AI

* Personalized code suggestions and faster workflows

* Keep your code private — nothing sent to the cloud

🚀 Your contribution:

* Provide real-world feedback to improve accuracy, stability, and UX :brain: :robot: :computer:

---

# BEFORE WE START


# Requirements for installation:
* **Rent your server from VPS providers like Netcup, Contabo, Serverica (according to your budget)**

<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/6e8bc4810fdd87f9c685ba80e833f5f850a86a24/photo_2025-11-12_14-46-24.jpg?raw=true" alt="SSH Key Ekranı" width="400">

 
* **In this guide, I'm using Netcup, a high-quality and fast VPS provider. You can choose whichever you prefer. I'm also providing a Netcup discount coupon for those interested**

 ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/ae7293496050a379db0fc53f38a1209f65254d44/2025-11-12%2014_34_48-Window.png)
 
* **I myself use the VPS 4000 for codeassist. But you can also try other models (depending on your budget)**

 ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/ae7293496050a379db0fc53f38a1209f65254d44/2025-11-12%2014_35_35-Window.png)
* COUPONS: (Note: the coupons I left are only valid for the VPS 4000 discount) :rotating_light:
* `4103nc174776235424 --- 4103nc174776235423 --- 4103nc174776235422 --- 4103nc174776235421 --- 4103nc174776235420 --- 4103nc174776235419 --- 4103nc174776235418 --- 4103nc174776235417 --- 4103nc174776235416 --- 4103nc174776235415 --- 4103nc174776235414 --- 4103nc174776235413 --- 4103nc174776235412 --- 4103nc174776235411 --- 4103nc174776235410 --- 4103nc17477623549 --- 4103nc17477623548 --- 4103nc17477623547 --- 4103nc17477623546 --- 4103nc17477623545 --- 4103nc17477623544 --- 4103nc17477623543 --- 4103nc17477623542 --- 4103nc17477623541 --- 4103nc17477623540`
---
# 1) Installing SSH-KEY on your computer
* To connect to Code Assist, we need public sshkey. First, open `cmd` (Command Prompt) on Windows. For Mac, open `Terminal`
* Enter the following command:
```sh-keygen```
- Just press Enter to proceed to all three questions.
- It will create your SSH key file and provide the key path on your computer. Copy it.

![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/5438af096b90474f131ba238c2ab2c5e939b3761/photo_2025-11-12_15-08-27.jpg)

- Copy the path it gives and enter it into the terminal by adding `cat` at the beginning as follows.
```cat ~/.ssh/id_rsa.pub```

 ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/5438af096b90474f131ba238c2ab2c5e939b3761/2025-11-12%2015_10_08-Window.png)
 
 `This is your Ssh-key` You need to add this to the ssh-key section in the settings tab on the site where you purchased the server.
 
* If you still have problems creating ssh-key, this video will help:
  https://www.youtube.com/watch?v=hPMNkekr8oU
  
---

 # 2)   Adding SSH Key to VPS
 
 * I'm using Netcup as an example, but the settings are almost the same for most providers.
 
`As I mentioned above, many VPS providers have an add ssh-key or add key tab in the settings tab.`

<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/0df0f377dee3dc122895d03e6251939ca4bc60aa/scp_media_install_ssh-key.png?raw=true" alt="Netcup add shhkey" width="400">

---

# 3) Create New HF TOKEN FOR Codeassist
* After adding ssh-key to your server, it is necessary to create a new access token for hugging face. Create for codeassist. Save it and You'll use this.

![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/b840fd3500f99adbe2c5e40ce4cdd23c5cecf789/2025-11-09_22_12_47-Window.png)

---

 # 4) CONNECT TO YOUR VPS
 * Open ur terminal (cmd,powershell,mac terminal,putty or etc)
 * After you connect then, Install the codes below step by step:
 * CONNECT YOUR VPS: ssh -L 8000:localhost:8000 -L 8008:localhost:8008 -L 3000:localhost:3000 -L 8001:localhost:8001 root@`vps ip address`
 paste this into your vps terminal

  `Paste these codes one by one`
  
 ```bash
 git clone https://github.com/gensyn-ai/codeassist.git
 ```

 ```bash
 cd codeassist
 ```
 
 ```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl && sudo install -m 0755 -d /etc/apt/keyrings && sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc && sudo chmod a+r /etc/apt/keyrings/docker.asc && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null && sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin && sudo systemctl enable --now docker
 ```
 
 ```bash
 curl -LsSf https://astral.sh/uv/install.sh | sh
 ```
 
 ```bash
 source ~/.bashrc
 ```
 
 ```bash
 which docker
 ```
 
* if you see `usr/bin/docker` then

 ```bash
 uv run run.py
 ```
 
 `it will ask you your hf token adress  (which you created on the hugging face site) copy it only once '' it will be invisible after copying ''`
* press `enter`
* You'll see terminal like this:

  ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/d32a0fed08f7a54014532e1cd2a766c6aaf437f5/2025-11-09_22_22_18-Window.png)

---

# 4) Now connect to code Assist page
* type `http://localhost:3000/`  this into your browser (chorme,opera etc...) `Dont use vpn`
* You'll see page like this :

<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/d9d153ee93dd5ba68bda2289452dff19a513a798/2025-11-12%2019_58_29-Window.png?raw=true" alt="SSH Key Ekranı" width="400">

* Find the solution Solve the problems and submit.
  
<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/d7765ffe41e8d3bcd2147d04dd0bfbcc1d838549/2025-11-09_23_04_09-Window.png?raw=true" alt="SSH Key Ekranı" width="400">

*  You can solve as many problems as you want; there's no limit. When you want to exit, return to the terminal to save the model and stop it with `Ctrl+C`. Wait a bit (sometimes it can take 5 minutes or more). You may see a connection waiting error. Ignore it and wait.

* Check your Participation at https://dashboard.gensyn.ai
* Give some time and finally you'll got your first Points! :sunglasses:  Good luck :computer:

<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/c1fe3ec3f6625d0a8effa26951813e1d3b272a37/2025-11-12%2020_04_00-Window.png?raw=true" alt="SSH Key Ekranı" width="400">

---

:mega: :mega: :mega: :mega:
# 5) WHEN YOU WANT TO CONNECT AGAIN TO YOUR VPS: :mega:
OPEN YOUR TERMINAL 

* ssh -L 8000:localhost:8000 -L 8008:localhost:8008 -L 3000:localhost:3000 -L 8001:localhost:8001 root@`vps ip address`
```bash
cd codeassist
```
```bash
uv run run.py
```
`http://localhost:3000/` Paste this into your  web browser
