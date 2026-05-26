# EKS-Terraform
# For Ubuntu, use these commands to install the latest version of the AWS CLI:
sudo apt update
sudo apt install -y unzip curl
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify installation:
-> aws --version

If your VM currently has no internet access, the curl step will fail until you fix the networking issue (Internet Gateway/NAT/public IP).

After installation, configure credentials:
-> aws configure


# For Ubuntu, install Terraform using the official HashiCorp Terraform site repository:
-> sudo apt update && sudo apt install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update
sudo apt install -y terraform

# Verify installation:
-> terraform version
