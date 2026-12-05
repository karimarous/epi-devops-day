# Session 04 — Create a small Linux VM

This walkthrough uses Azure and Ubuntu Server 24.04 LTS. Use the Azure subscription assigned for the workshop and check the estimated cost before creating the VM.

## 1. Create the VM

1. In the Azure portal, open **Virtual machines** and select **Create → Azure virtual machine**.
2. We're going to use a resource group named `epi-devops-day` that already exist and to create a Virtal Machine named `vm-epi-devops-day`.
3. Choose **Ubuntu Server 24.04 LTS**, x64, and a small size such as **Standard_B2s** (2 vCPUs, 4 GiB). If that size is unavailable, choose a comparable x64 size in your region. Use a Standard SSD OS disk.
4. Choose **SSH public key** authentication and set the username to `azureuser`. Generate a key pair and save the downloaded private key as `workshop-vm.pem` in the outer `epi-devops-day` workshop folder from Session 01, alongside the two clones. Keep the key outside both Git repositories.
5. In **Networking**, assign a public IP address. Leave public inbound ports closed during creation. Select **Review + create**, then **Create**. [Azure Linux VM quickstart](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal)

## 2. Allow access from your computer

On the VM's **Networking → Network settings** page, add two inbound TCP rules. Use your computer's current public IP as the source for both rules (`YOUR_PUBLIC_IP/32`).

| Port | Purpose |
| --- | --- |
| 22 | SSH setup and troubleshooting |
| 8080 | Verify the deployed website in Session 05 |

Copy the VM's public IP from **Overview**. From the outer `epi-devops-day` folder on your computer, run the following command and replace `VM_PUBLIC_IP` with that address.

```bash
ssh -i ./workshop-vm.pem azureuser@VM_PUBLIC_IP
```

If OpenSSH reports that the key permissions are too open on macOS or Linux, run `chmod 400 ./workshop-vm.pem` on your computer and retry.

## 3. Install Docker and Compose

Run these commands **on the VM**.

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 curl
sudo systemctl enable --now docker
sudo usermod -aG docker azureuser
exit
```

Reconnect over SSH so the group change takes effect. Use this account only on the dedicated workshop VM, since membership in the `docker` group grants root-level privileges. [Docker Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/) · [Ubuntu Compose package](https://packages.ubuntu.com/noble-updates/docker-compose-v2)

```bash
docker compose version
docker ps
docker run --rm hello-world
```

When both commands succeed, keep the VM running and continue to [Session 05](../session5/Readme.md).
