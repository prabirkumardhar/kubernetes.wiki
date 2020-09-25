Please follow the below steps to install the kubernetes cluster in a two node VM.

The below commands need to run in all nodes.

# Run the yum update -y command
yum update -y

# Modify the /ect/hosts in first server. Add alll nod entries and copy it to other servers
scp /etc/hosts root@<host2>:/etc

# Swap off;check swap off;comment swap in fstab;verify the comment command
swapoff -a;
free -g;sudo sed -i 's/\(^.*swap.*$\)/#\ \1/' /etc/fstab;cat /etc/fstab

# Letting iptables see bridged traffic.
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

# Creating kubernetes repo
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF

# Selinux check status
getenforce
# Selinux disable and then reboot the system
sed -i 's/=enforcing/=disabled/g' /etc/selinux/config
reboot

# Yum packages need to install
yum install -y yum-utils device-mapper-persistent-data lvm2

# Docker repo add
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum update -y && yum install -y containerd.io docker-ce docker-ce-cli

# Create docker overlay configuration
mkdir /etc/docker
cat > /etc/docker/daemon.json <<EOF
{
"exec-opts": [
       "native.cgroupdriver=systemd"
   ],
   "log-driver": "json-file",
   "log-opts": {
       "max-size": "100m"
   },
   "storage-driver": "overlay2",
   "storage-opts": [
       "overlay2.override_kernel_check=true"
   ]
}
EOF

# Enable docker
mkdir -p /etc/systemd/system/docker.service.d;systemctl daemon-reload;systemctl restart docker;systemctl enable docker;systemctl status docker

yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
systemctl enable --now kubelet;systemctl status kubelet




