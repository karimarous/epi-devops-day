# Lab 05 — Deploy the app with GitHub Actions

Use the VM from [Lab 04](../Lab04/Readme.md), your personal GitHub repository from [Lab 01](../Lab01/Readme.md), and `docker-compose.yaml` from [Lab 03](../Lab03/Readme.md). We're going to use GitHub shared runner to builds and publishes the image to Docker Hub. Then deploy the app inside the VM with Docker Compose.

## 1. Set up SSH access for GitHub Actions

In GitHub, go to **Settings → Secrets and variables → Actions → New repository secret** and add the credentials below. [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) · [Docker Hub access tokens](https://docs.docker.com/security/access-tokens/)

| Secret | Value |
| --- | --- |
| `VM_HOST` | The VM's public IP address. |
| `VM_SSH_PRIVATE_KEY` | The full contents of `vm-epi-devops-day_key.pem` (the downloaded file) , including the first and last lines. |
| `VM_SSH_FINGERPRINT` | The `SHA256:…` fingerprint from the command above. |
| `DOCKERHUB_USERNAME` | Your Docker Hub username. |
| `DOCKERHUB_TOKEN` | Your Docker Hub personal access token with Read & Write permissions. |

### Note:
1. to get the value of `VM_SSH_FINGERPRINT`, Connect from your computer using the Lab 04 SSH command. On the VM, print its SSH host key fingerprint so the workflow can verify the server's identity.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub -E sha256
```

2. To get the value of `DOCKERHUB_TOKEN` go to [Docker Personal Access Token](https://app.docker.com/settings/personal-acccess-tokens), click `Generate new token` and fill the following sections:
- In `Acess token description` put `epi-devops-day-project`
- in `Repository pemissions` choose `Repo Read & Write`
## 2. Add the deployment files

Create `.github/workflows/deploy.yaml` in the same repository. For a manual run, enter an image tag such as `v1.0.0`. The workflow tests the image, pushes it to Docker Hub, then edits the `image:` line in `docker-compose.yaml` to point to that published tag. SCP copies the Compose file to the VM, where the SSH step pulls and starts the image. [Workflow inputs](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onworkflow_dispatchinputs) · [Docker login action](https://github.com/docker/login-action)

```yaml
name: Build and deploy

on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: "Docker image tag (for example v1.0.0)"
        required: true
        type: string

permissions:
  contents: read

concurrency:
  group: workshop-deployment
  cancel-in-progress: false

env:
  IMAGE_TAG: ${{ inputs.image_tag }}
  IMAGE_NAME: ${{ secrets.DOCKERHUB_USERNAME }}/epi-devops-day-app

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - name: Log in to Docker Hub
        uses: docker/login-action@v4
        with:
          registry: docker.io
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v4
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4
      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          push: true
          tags: ${{ env.IMAGE_NAME }}:${{ env.IMAGE_TAG }}
      - name: Write the selected tag into the Compose file
        run: |
          sed -i -E "s|^([[:space:]]*image:).*|\1 \"$IMAGE_NAME:$IMAGE_TAG\"|" docker-compose.yaml
          test "$(docker compose -f docker-compose.yaml config --images)" = "$IMAGE_NAME:$IMAGE_TAG"
      - name: Copy Compose file to the VM
        uses: appleboy/scp-action@v1
        with:
          host: ${{ secrets.VM_HOST }}
          username: azureuser
          key: ${{ secrets.VM_SSH_PRIVATE_KEY }}
          fingerprint: ${{ secrets.VM_SSH_FINGERPRINT }}
          source: "docker-compose.yaml"
          target: /home/azureuser/epi-devops-day-project
          overwrite: true
      - name: Deploy on the VM over SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VM_HOST }}
          username: azureuser
          key: ${{ secrets.VM_SSH_PRIVATE_KEY }}
          fingerprint: ${{ secrets.VM_SSH_FINGERPRINT }}
          script: |
            set -eu
            cd "/home/azureuser/epi-devops-day-project"
            docker compose up -d 
            docker compose ps

```

## 3. Push and verify the deployment

Commit the workflow, Compose file, and image build files from your personal app clone.

```bash
git add .
git commit -m "Deploy workshop app with GitHub Actions"
git push
```

In GitHub, open **Actions → Build and deploy → Run workflow**. Select the default branch, enter a tag such as `v1.0.0`, and select **Run workflow** again. The same tag is used to build, test, and deploy the image. When the run passes, open `http://VM_PUBLIC_IP:8080/` from the computer you allowed in Lab 04 and check that the app homepage renders.

If the workflow passes but the site is unreachable from your computer, check the inbound rule for port 8080 and your current public IP.

## 4. Clean up after the workshop

Remove the temporary SSH rule and delete the workshop's GitHub Actions secrets when deployment is no longer needed. Revoke the Docker Hub token if you created it for this workshop. When you're finished with Azure, delete your VM and its associated resources. Keep the existing workshop resource group, which may contain resources used by others.
