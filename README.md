# Swarm + Tailscale + GitHub Actions POC

This repository demonstrates a secure, automated CI/CD pipeline for deploying Docker Swarm stacks from GitHub Actions to a private host (e.g., a home server or private VPS) using **Tailscale** for secure networking.

## Architecture

1.  **GitHub Actions**: Triggers on push to `main`.
2.  **Tailscale Action**: The runner joins your private Tailnet using an OAuth client.
3.  **SSH over Tailscale**: The runner connects to your host's Tailscale IP address.
4.  **Docker Swarm**: The runner executes `docker stack deploy` to update the service.

## Prerequisites

### 1. Tailscale Setup
- **OAuth Client**: Generate an OAuth client in the Tailscale Admin Console with:
    - **Devices: Write** scope.
    - **Auth Keys: Write** scope (to generate ephemeral keys).
    - **Tags**: Assign a tag (e.g., `tag:ci`).
- **ACLs**: Update your Tailscale ACLs to allow the CI runner to communicate with your host:
    ```json
    "tagOwners": {
        "tag:ci": ["your-email@example.com"],
    },
    "acls": [
        { "action": "accept", "src": ["tag:ci"], "dst": ["your-host-tailscale-ip:22"] },
    ]
    ```

### 2. Host Setup
- **Docker Swarm**: Initialize swarm with the Tailscale IP:
    ```bash
    docker swarm init --advertise-addr <YOUR_TAILSCALE_IP>
    ```
- **SSH Server**: Ensure `sshd` is running and the user has the deployment public key in `~/.ssh/authorized_keys`.
- **Firewall (UFW)**: Allow SSH and your application ports:
    ```bash
    sudo ufw allow 22/tcp
    sudo ufw allow 8000/tcp
    sudo ufw allow in on tailscale0  # Recommended for Tailscale trust
    ```

## GitHub Configuration

Add the following **Secrets** to your GitHub repository (**Settings > Secrets and variables > Actions**):

| Secret Name | Description |
| :--- | :--- |
| `TS_OAUTH_CLIENT_ID` | Tailscale OAuth Client ID |
| `TS_OAUTH_SECRET` | Tailscale OAuth Secret |
| `DEPLOY_SSH_KEY` | Private SSH Key for the deployment user |
| `HOST_TAILSCALE_IP` | The Tailscale IP of your Swarm Manager (`100.x.y.z`) |
| `DEPLOY_USER` | The SSH username on the target host |

## Deployment

The stack is defined in `docker-compose.yml`. Any push to the `main` branch will trigger the `.github/workflows/deploy.yml` workflow, which:
1.  Connects to Tailscale.
2.  Sets up the SSH identity.
3.  Copies the `docker-compose.yml` to the host.
4.  Runs `docker stack deploy -c ~/docker-compose.yml poc-stack`.

## Verification

Once deployed, the service is accessible at:
`http://<YOUR_TAILSCALE_IP>:8000`
