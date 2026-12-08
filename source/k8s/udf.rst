UDF Deployment (f5)
===================

.. note::  This installation will utilize Fedora. The newest template is v38.
   Fedora requires multiple upgrades; v38 --> v40 --> v42 --> v44.

.. list-table::
   :header-rows: 1

   * - **Hostname**
     - **Template**
     - **Capacity**
     - **IP-ADDR**
   * - master-1
     - Fedora 38
     - 4 vCPU, 16GB RAM, 120GB vHD 
     - 10.1.1.4
   * - master-2
     - Fedora 38
     - 4 vCPU, 16GB RAM, 120GB vHD 
     - 10.1.1.5
   * - master-3
     - Fedora 38
     - 4 vCPU, 16GB RAM, 120GB vHD 
     - 10.1.1.6
   * - wokrer-1
     - Fedora 38
     - 8 vCPU, 16GB RAM, 120GB vHD 
     - 10.1.1.7
   * - wokrer-2
     - Fedora 38
     - 8 vCPU, 16GB RAM, 120GB vHD 
     - 10.1.1.8

Prep the Environment
--------------------

.. important:: The following commands need to be run on all the nodes you plan
   using to create the cluster.

#. SSH to each node

   - master-1
   - master-2
   - master-3
   - worker-1
   - worker-2

#. Set the hostname

   .. code-block:: bash

      sudo hostnamectl set-hostname <new-host-name>

#. Upgrade Fedora
    
   .. important:: These steps will need to be done multiple times as we need to
      upgrade to at least v44. Fedora can only jump two versions at a time.
    
   a. Upgrade current install
    
      .. code-block:: bash
    
         sudo dnf upgrade --refresh -y
    
   #. Install dnf-plugin-system-upgrade
    
      .. code-block:: bash
    
         sudo dnf install dnf-plugin-system-upgrade -y
    
   #. Download release
    
      .. code-block:: bash
    
         sudo dnf system-upgrade download --releasever=40 -y

   #. Apply upgrade with reboot
    
      .. code-block:: bash
    
         sudo dnf system-upgrade reboot -y
    
   #. Confirm release update and cleanup
    
      .. code-block:: bash
    
         sudo dnf autoremove -y
         cat /etc/redhat-release

#. Update the local hosts file

   .. code-block:: bash

      cat << EOF | sudo tee -a /etc/hosts

      10.1.1.4    master-1
      10.1.1.5    master-2
      10.1.1.6    master-3
      10.1.1.7    worker-1
      10.1.1.8    worker-2
      EOF

#. Install required packages

   .. code-block:: bash

      sudo dnf install vim fastfetch helm iptables iproute-tc -y

#. The linux swap file needs to be disabled. Running a swap file is
   incompatible with Kubernetes.

   .. code-block:: bash

      sudo swapoff -a
      sudo dnf remove zram-generator-defaults -y

#. Configure IPv4 forwarding and bridge filters

   .. code-block:: bash

      sudo cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
      overlay
      br_netfilter
      EOF

      sudo modprobe overlay
      sudo modprobe br_netfilter

      lsmod | grep br_netfilter
      lsmod | grep overlay

#. Add required sysctl parameters

   .. code-block:: bash

      sudo cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
      net.bridge.bridge-nf-call-iptables  = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward                 = 1
      EOF
      
      sudo sysctl --system

      sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward

#. Install and enable cri-o

   .. important:: Be sure the cri-o version matches the target k8s version

   .. code-block:: bash

      sudo dnf install cri-o1.37 containernetworking-plugins -y
      sudo systemctl enable --now crio

#. Install the kubernetes packages

   .. code-block:: bash

      sudo dnf install kubernetes1.37 kubernetes1.37-kubeadm kubernetes1.37-client -y

#. Enable kubelet

   .. note:: Kubelet will be in a crash loop until the cluster initializes

   .. code-block:: bash

      sudo systemctl enable --now kubelet

Setup the Control-Plane
-----------------------

The control-plane is the system where the "control plane" components run,
including etcd (the cluster database) and the API server (which the kubectl CLI
communicates with). All of these components run in pods started by kubelet.

.. important:: The following commands need to be run on all the
   **control-plane** nodes, unless otherwise specified.

#. SSH to **master-1** node

#. Initialize kubernetes.

   .. note::
      - Control plane endpoint should be a VIP to allow for failure. I'll add
        this later.

      - 10.244.0.0/16 is the default network used by flannel. We'll setup
        flannel in a later step.

      - Be patient this step takes a few minutes. The initialization is
        successful if you see "Your Kubernetes control-plane has initialized
        successfully!".

   .. code-block:: bash                                                               
                                                                                      
      sudo kubeadm init --control-plane-endpoint=10.1.1.4 --pod-network-cidr=10.244.0.0/16 --upload-certs   

   .. image:: images/cluster-setup-guide-kubeadm-init-master.png

   .. important::
      - Be sure to save the highlighted output from this command to notepad.
        You'll need this information to add your additional control-plane nodes
        and configure user administration.

      - The "kubeadm join" command is run on the nodes to register themselves
        with the control-plane. Keep the secret safe since anyone with this
        token can add an authenticated node to your cluster. This is used for
        mutual auth between the control-plane and the nodes.

#. Configure kubernetes administration.

   .. code-block:: bash

      mkdir -p $HOME/.kube
      sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
      sudo chown $(id -u):$(id -g) $HOME/.kube/config

#. Verify kubernetes is up and running. You can monitor the services are
   running by using the following command. 

   .. code-block:: bash

      kubectl get pods --all-namespaces

   You'll need to run this several times until you see several containers
   "Running"  It should look like the following:

   .. image:: images/cluster-setup-guide-kubeadmin-init-check.png

   .. note:: corends won't start until the network pod is up and running.

#. Install flannel

   .. code-block:: bash

      kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

   .. note:: You must install a *pod* network add-on so that your *pods* can
      communicate with each other. **It is necessary to do this before you try
      to deploy any applications to your cluster**, and before "coredns" will
      start up.

#. If everything installs and starts as expected you should have "coredns" and
   all services status "Running". To check the status of core services, you
   can run the following command:

   .. code-block:: bash

      kubectl get pods --all-namespaces

   The output should show all services as running.

   .. image:: images/cluster-setup-guide-kubeadmin-init-check-cluster-get-pods.png

#. Additional kubernetes status checks.

   .. code-block:: bash

      kubectl get cs

   .. image:: images/cluster-setup-guide-kubeadmin-init-check-cluster.png

   .. code-block:: bash

      kubectl cluster-info

   .. image:: images/cluster-setup-guide-kubeadmin-init-check-cluster-info.png

#. Add the other control-plane nodes. The command should be similar to this,
   each cluster is different. Use the output from initializing the cluster. SSH
   to **master-1** and **master-2**
    
   .. code-block:: bash 
      
      sudo kubeadm join 10.1.1.4:6443 --token 6ckx89.bosqdz3elr1eu4io \
        --discovery-token-ca-cert-hash sha256:a6d2b7b74d978909d098e695ddda0b0aa13162f706090ee140af455b2a5d2243 \
        --control-plane --certificate-key 4d5256961f3ccc5815e23c1c4dc4af3acb571479c2c3c3fad27e341836bba67

#. Make all the control-plane nodes schedulable.

   .. note:: This step is unnecessary if adding **worker** nodes.

   .. code-block:: bash

      kubectl taint nodes --all node-role.kubernetes.io/control-plane-

.. tip:: If you made a mistake and need to re-initialize the cluster run the
   following commands:
 
   .. code-block:: bash
 
      # This resets the control-plane to default settings
      # You may need to run this command on the "nodes" if a fully functioning
      # cluster is configured
 
      sudo kubeadm reset --force
      sudo rm -rf /etc/cni/net.d
 
      rm -rf ~/.kube/*

Setup the Worker
----------------

Once the control-plane is up and running, we need to join our **worker** nodes
to the cluster.

#. On **master-1** find the join command

   .. code-block:: bash

      kubeadm token create --print-join-command

#. SSH to each **worker** node
         
   - worker-1
   - worker-2

#. On the worker node run the join command. Use the output from previous
   command.

   .. code-block:: bash

      sudo kubeadm join 10.1.1.4:6443 --token 12rmdx.z0cbklfaoixhhdfj --discovery-token-ca-cert-hash sha256:c624989e418d92b8040a1609e493c009df5721f4392e90ac6b066c304cebe673

   The output should be similar to this:

   .. image:: images/cluster-setup-guide-node-setup-join-master.png

#. SSH to **master-1**

   a. To verify the nodes have joined the cluster, run the following command
   
      .. code-block:: bash
   
         kubectl get nodes
   
      You should see your cluster (ie *control-plane* + *nodes*)
   
      .. image:: images/cluster-setup-guide-node-setup-check-nodes.png
   
   #. Verify all the services are started as expected.
   
      .. code-block:: bash
   
         kubectl get pods --all-namespaces
   
      .. image:: images/cluster-setup-guide-node-setup-check-services.png
   
   #. Label the new worker nodes
   
      .. code-block:: bash
   
         kubectl label node worker-1 node-role.kubernetes.io/worker=""
