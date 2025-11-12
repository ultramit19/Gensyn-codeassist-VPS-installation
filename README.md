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

## Why Are We Setting Up This ?
We do this for convenience for those who do not have a computer that is suitable for running Code Assist but want to rent a server and run Code Assist.
Also to test Gensyn's newly designed system and contribute to its development :brain: :robot: :computer:

# Requirements for installation:
* **Rent your server from VPS providers like Netcup, Contabo, Serverica (according to your budget)**

<img src="https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/6e8bc4810fdd87f9c685ba80e833f5f850a86a24/photo_2025-11-12_14-46-24.jpg?raw=true" alt="SSH Key Ekranı" width="400">



 ![Image Alt](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/6e8bc4810fdd87f9c685ba80e833f5f850a86a24/photo_2025-11-12_14-46-24.jpg)
 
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
 
* If you're still having trouble, this video might also help:
  https://www.youtube.com/watch?v=hPMNkekr8oU
---
 # 2)   Adding SSH Key to VPS
 
 * I'm using Netcup as an example, but the settings are almost the same for most providers. If you're connecting via Putty, I'll leave a screenshot.

| NETCUP  |
|:--------:|
| ![Contabo](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/0df0f377dee3dc122895d03e6251939ca4bc60aa/scp_media_install_ssh-key.png) | ![Netcup](https://github.com/ultramit19/Gensyn-codeassist-VPS-installation/blob/0df0f377dee3dc122895d03e6251939ca4bc60aa/PuTTY-settings.webp) |

 


 

 
