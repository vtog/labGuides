UDF (f5)
========
UDF is F5's preferrred way of demoing and deploying courses for customer
education.

.. warning:: Once the cluster is up and running and you shutdown within the
   first **24 hours**, the CSR's will need to be approved. To do this see
   `OCP Cert Expiry and Resolution <./openshift-day2.html#ocp-cert-expiry-and-resolution>`_

Prerequisites
-------------

#. Create a new Deployment using the UDF hypervisor

#. Management is ``10.1.1.0/24 or fdbd:bdbd:bdbd:1::/64``

   .. note:: Created by default

#. Create the following VMs (in order):

   ================ ========= ============================ ============
   VM UDF Name      Template  Capacity                     Mgmt Address
   ================ ========= ============================ ============
   ocp-provisioner  RHEL 9.2  4 vCPU,  8GB RAM, 120GB vHD  10.1.1.4
   ocp-bootstrap    RHEL 9.2  4 vCPU, 16GB RAM, 120GB vHD  10.1.1.5
   master-1         RHEL 9.2  4 vCPU, 16GB RAM, 120GB vHD  10.1.1.6
   master-2         RHEL 9.2  4 vCPU, 16GB RAM, 120GB vHD  10.1.1.7
   master-3         RHEL 9.2  4 vCPU, 16GB RAM, 120GB vHD  10.1.1.8
   worker-1         RHEL 9.2  8 vCPU, 16GB RAM, 120GB vHD  10.1.1.9
   worker-1         RHEL 9.2  8 vCPU, 16GB RAM, 120GB vHD  10.1.1.10
   ================ ========= ============================ ============

#. For each cluster node add "core" user ssh access.

   a. Click the node and select the "Access Methods" tab. Click "Create"

      .. image:: ./images/coresshadd.png

   #. Fill in the following fields as shown and click save icon

      .. image:: ./images/coresshsave.png

   #. Repeat for each master and worker node

Provisioner Configuration
-------------------------

#. SSH to ocp-provisioner

#. Set the hostname

   .. code-block:: bash

      sudo hostnamectl set-hostname ocp-provisioner

#. Register Subscription to pull packages

   .. note:: You'll need an account on Red Hat to register the machine

   .. code-block:: bash

      sudo subscription-manager register

#. Update RHEL

   .. code-block:: bash

      sudo dnf update -y

      sudo reboot

      sudo dnf autoremove -y

#. Install required packages

   .. code-block:: bash

      sudo dnf install -y vim git tree wget unzip mkpasswd \
      dnsmasq bind-utils nginx nginx-mod-stream

#. Update /etc/hosts

   .. code-block:: bash

      cat << EOF | sudo tee /etc/hosts
      127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4

      # DNS for ocp-provisioner
      10.1.1.4    ocp-provisioner.ocp.f5-udf.com         ocp-provisioner
      10.1.1.4    provisioner-web.ocp.f5-udf.com         provisioner-web
      10.1.1.4    api-int.ocp.f5-udf.com                 api-int
      10.1.1.4    api.ocp.f5-udf.com                     api

      # DNS for ocp-bootstrap
      10.1.1.5    ocp-bootstrap.ocp.f5-udf.com           ocp-bootstrap

      # DNS for master nodes
      10.1.1.6    master-1.ocp.f5-udf.com                master-1
      10.1.1.7    master-2.ocp.f5-udf.com                master-2
      10.1.1.8    master-3.ocp.f5-udf.com                master-3

      # DNS for worker nodes
      10.1.1.9    worker-1.ocp.f5-udf.com                worker-1
      10.1.1.10   worker-2.ocp.f5-udf.com                worker-2
      10.1.1.11   worker-3.ocp.f5-udf.com                worker-3

      # Management Network
      10.1.1.13   bigip.f5-udf.com                       bigip
      EOF

#. Modify the DNS resolver config (/etc/resolv.conf)

   .. code-block:: bash

      sudo nmcli con mod "System eth0" ipv4.ignore-auto-dns yes
      sudo nmcli con mod "System eth0" ipv4.dns "10.1.1.4 8.8.8.8" ipv4.dns-search "ocp.f5-udf.com"
      sudo nmcli device reapply eth0

#. Configure NTP

   .. code-block:: bash

       sudo sed -i 's/#allow 192.168.0.0\/16/allow 10.1.0.0\/16/g' /etc/chrony.conf

#. Enable NTP

   .. code-block:: bash

      sudo systemctl restart chronyd
      sudo systemctl status chronyd

#. Configure DNSmasq

   .. code-block:: bash

      sudo sed -i 's/bind-interfaces/bind-dynamic/g' /etc/dnsmasq.conf
      echo "listen-address=10.1.1.4" | sudo tee -a /etc/dnsmasq.conf
      echo "conf-dir=/etc/dnsmasq.d/,*.conf" | sudo tee -a /etc/dnsmasq.conf
      echo "address=/apps.ocp.f5-udf.com/10.1.1.4" | sudo tee /etc/dnsmasq.d/apps-wildcard.conf

#. Enable DNSmasq

   .. code-block:: bash

      sudo systemctl enable --now dnsmasq
      sudo systemctl restart dnsmasq
      sudo systemctl status dnsmasq

#. Configure nginx

   .. important:: Depending on the number of nodes making up your cluster. The
      following reverse-proxy upstream server IP's should be adjusted
      accordingly. In this labs example we have a five node cluster, 3x masters
      and 2x workers.

   .. code-block:: bash

      sudo sed -i 's/^        listen       80;/        listen 8080;/g' /etc/nginx/nginx.conf

      cat << EOF | sudo tee -a /etc/nginx/nginx.conf
      stream {
          server {
             listen 6443;
              proxy_pass API-6443;
              proxy_bind 10.1.1.4;
          }
          upstream API-6443 {
              zone  tcp_lb_zone 64k;
              server 10.1.1.5:6443 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.6:6443 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.7:6443 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.8:6443 weight=1 max_fails=1 fail_timeout=10s;
          }
          server {
              listen 22623;
              proxy_pass Config-22623;
              proxy_bind 10.1.1.4;
          }
          upstream Config-22623 {
              zone  tcp_lb_zone 64k;
              server 10.1.1.5:22623 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.6:22623 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.7:22623 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.8:22623 weight=1 max_fails=1 fail_timeout=10s;
          }
          server {
              listen 443;
              proxy_pass HTTPS-443;
              proxy_bind 10.1.1.4;
          }
          upstream HTTPS-443 {
              zone  tcp_lb_zone 64k;
              server 10.1.1.9:443 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.10:443 weight=1 max_fails=1 fail_timeout=10s;
          }
          server {
              listen 80;
              proxy_pass HTTP-80;
              proxy_bind 10.1.1.4;
          }
          upstream HTTP-80 {
              zone  tcp_lb_zone 64k;
              server 10.1.1.9:80 weight=1 max_fails=1 fail_timeout=10s;
              server 10.1.1.10:80 weight=1 max_fails=1 fail_timeout=10s;
          }
      }
      EOF

#. Configure selinux for nginx/ocp ports

   .. code-block:: bash

      sudo setsebool -P httpd_can_network_connect on
      sudo semanage port -a -t http_port_t -p tcp 6443
      sudo semanage port -a -t http_port_t -p tcp 22623
      sudo semanage port -l | grep http_port_t

#. Enable nginx

   .. code-block:: bash

      sudo systemctl enable --now nginx
      sudo systemctl restart nginx
      sudo systemctl status nginx

#. Download the version specific bootstrap files for OpenShift. The files can
   be found here: `mirror.openshift.com <https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/>`_

   .. important:: Each OCP version may have more then one option. The version
      you plan to deploy will dictate which version to download. For example
      4.15; If 4.15.22 or lower, select 4.15.0. If 4.15.23 and higher, select
      4.15.23.

      .. image:: ./images/mirror-openshift-415.png

#. Download bootstrap files for Openshift

   .. code-block:: bash

      mkdir -p ~/.local/bin
      export OCP_RELEASE=4.22.22
      export RHCOS_VERSION=4.22
      export RHCOS_RELEASE=$RHCOS_VERSION.21

      wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/$OCP_RELEASE/openshift-install-linux-$OCP_RELEASE.tar.gz
      wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/$OCP_RELEASE/openshift-client-linux-$OCP_RELEASE.tar.gz

      wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/$RHCOS_VERSION/$RHCOS_RELEASE/rhcos-live-kernel.x86_64
      wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/$RHCOS_VERSION/$RHCOS_RELEASE/rhcos-live-initramfs.x86_64.img
      wget https://mirror.openshift.com/pub/openshift-v4/dependencies/rhcos/$RHCOS_VERSION/$RHCOS_RELEASE/rhcos-live-rootfs.x86_64.img

      tar -xvzf ./openshift-client-linux-$OCP_RELEASE.tar.gz -C ~/.local/bin
      rm ~/.local/bin/README.md
      tar -xvzf ./openshift-install-linux-$OCP_RELEASE.tar.gz
      rm ./README.md

#. Copy Release images to nginx host

   .. code-block:: bash

      sudo mkdir /usr/share/nginx/html/install
      sudo cp ./rhcos-live* /usr/share/nginx/html/install

#. Create the OCP install-config.yaml

   .. warning:: If you change the "name" from "ocp" be sure to update all the
      dns records.

   .. important:: Be sure to add your "pullSecret" and "sshKey".

   .. code-block:: bash
      :emphasize-lines: 8,13,15,21,28,30

      cat << EOF > ./install-config.yaml
      apiVersion: v1
      baseDomain: f5-udf.com
      compute:
      - name: worker
        architecture: amd64
        hyperthreading: Enabled
        replicas: 2
      controlPlane:
        name: master
        architecture: amd64
        hyperthreading: Enabled
        replicas: 3
      metadata:
        name: ocp
      networking:
        clusterNetwork:
        - cidr: 10.128.0.0/14
          hostPrefix: 23
        machineNetwork:
        - cidr: 10.1.1.0/24
        networkType: OVNKubernetes
        serviceNetwork:
        - 172.30.0.0/16
      platform:
        none: {}
      ## Get your pull-secret and add it below
      pullSecret: ''
      ## The default SSH key that will be used for "core" user
      sshKey: ''
      EOF

#. Download your pull-secret from Red Hat https://console.redhat.com/openshift/install/pull-secret

#. Find UDF Public key

   .. code-block:: bash

      cat ~/.ssh/authorized_keys

#. Create a working directory and copy install config

   .. important:: Don't move the file as it will be removed when process is
      complete.

   .. code-block:: bash

      mkdir ~/workdir
      cp ./install-config.yaml ./workdir/

#. Create install manifests

   .. code-block:: bash

      ./openshift-install create manifests --dir=./workdir

#. **(OPTIONAL)** Set the "core" user passwd

   a. Use mkpasswd to generate the encrypted passwd. I’m setting the passwd to
      “core”. Copy output.

      .. note:: If needed, install mkpasswd

         .. code-block:: bash

            sudo dnf install mkpasswd

      .. code-block:: bash

         corepasswd=$(mkpasswd core)

   #. Create the following butane files

      .. code-block:: bash
         :emphasize-lines: 6,7,11,19,20,24

         cat << EOF > ./98-master-core-pass.bu
         variant: openshift
         version: 4.22.0
         metadata:
           labels:
             machineconfiguration.openshift.io/role: master
           name: 98-master-core-pass
         passwd:
           users:
             - name: core
               password_hash: $corepasswd
         EOF

         cat << EOF > ./98-worker-core-pass.bu
         variant: openshift
         version: 4.22.0
         metadata:
           labels:
             machineconfiguration.openshift.io/role: worker
           name: 98-worker-core-pass
         passwd:
           users:
             - name: core
               password_hash: $corepasswd
         EOF

   #. Create machine config yaml

      .. note:: If needed, install butane

         .. code-block:: bash

            curl -L -k https://mirror.openshift.com/pub/openshift-v4/amd64/clients/butane/latest/butane \
              -o ~/.local/bin/butane

            chmod +x ~/.local/bin/butane

      .. code-blocK:: bash

         butane 98-master-core-pass.bu -o 98-master-core-pass.yaml
         butane 98-worker-core-pass.bu -o 98-worker-core-pass.yaml

   #. Copy the “yaml” output to your install “working” dir / sub dir
      “openshift”. By default agent install consumes the machine config in this
      sub dir.

      .. code-block:: bash

         cp 98-master-core-pass.yaml ./workdir/openshift
         cp 98-worker-core-pass.yaml ./workdir/openshift

#. Create install ignition config files

   .. code-block:: bash

      ./openshift-install create ignition-configs --dir=./workdir

#. Copy ignition files to nginx host, modify permissions to allow read

   .. code-block:: bash

      sudo cp ./workdir/*.ign /usr/share/nginx/html/install
      sudo chmod 644 /usr/share/nginx/html/install/*

#. Export kubeconfig

   .. code-block:: bash

      mkdir ~/.kube
      cp ./workdir/auth/kubeconfig ~/.kube/config

#. Monitor bootstrap events

   .. code-block:: bash

      ./openshift-install --dir=./workdir wait-for bootstrap-complete --log-level debug

   .. important:: Watch for the API to start. After the API is UP continue
      with the master node build. Don't wait for bootstrap complete message
      The API can take up to 10 minutes to start.

   .. image:: ./images/apibootstrapup.png

Bootstrap Configuration
-----------------------

#. SSH to **ocp-bootstrap**, pull images from provisioner, update grub, and
   reboot

#. Pull images from provisioner

   .. code-block:: bash
      :caption: ocp-bootstrap

      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.5::10.1.1.1:255.255.255.0:ocp-bootstrap.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/bootstrap.ign \
      coreos.inst.copy_network" --initrd=/boot/initramfs-rhcos.img --make-default --title=rhcos

      sudo reboot

Master Configuration
--------------------

.. warning:: Before building master nodes confirm API is UP. This can take up
   to 10 minutes.

   .. code-block:: bash

      # SSH to ocp-provisioner and run following command to confirm API is up

      ./openshift-install --dir=./workdir wait-for bootstrap-complete --log-level debug

   .. image:: ./images/apibootstrapup.png

#. SSH to each **master**, pull images from provisioner, update grub, and
   reboot

   .. code-block:: bash
      :caption: master-1

      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.6::10.1.1.1:255.255.255.0:master-1.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/master.ign" --make-default --title=rhcos

      sudo reboot

   .. code-block:: bash
      :caption: master-2
       
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.7::10.1.1.1:255.255.255.0:master-2.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/master.ign" --make-default --title=rhcos

      sudo reboot

   .. code-block:: bash
      :caption: master-3

      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.8::10.1.1.1:255.255.255.0:master-3.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/master.ign" --make-default --title=rhcos

      sudo reboot

Worker Configuration
--------------------

#. SSH to each **worker**, pull images from provisioner, update grub, and
   reboot

   .. code-block:: bash
      :caption: worker-1

      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.9::10.1.1.1:255.255.255.0:worker-1.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/worker.ign" --make-default --title=rhcos

      sudo reboot

   .. code-block:: bash
      :caption: worker-2

      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-kernel.x86_64
      curl -O -L -J http://10.1.1.4:8080/install/rhcos-live-initramfs.x86_64.img
      sudo mv rhcos-live-kernel.x86_64 /boot/vmlinuz-rhcos
      sudo mv rhcos-live-initramfs.x86_64.img /boot/initramfs-rhcos.img

      sudo grubby --add-kernel=/boot/vmlinuz-rhcos --args="ip=$IFACE:off \
      ip=10.1.1.10::10.1.1.1:255.255.255.0:worker-2.ocp.f5-udf.com:$INTIFACE:none \
      nameserver=10.1.1.4 rd.neednet=1 coreos.inst.install_dev=/dev/vda \
      coreos.live.rootfs_url=http://10.1.1.4:8080/install/rhcos-live-rootfs.x86_64.img \
      coreos.inst.ignition_url=http://10.1.1.4:8080/install/worker.ign" --make-default --title=rhcos

      sudo reboot

Environment Clean Up
--------------------

#. SSH to ocp-provisioner

#. A new cluster can take up to 30 minutes to fully deploy. To view progress
   watch cluster operators.

   .. code-block:: bash

      watch oc get co

#. Shutdown and delete **ocp-bootstrap** virtual machine. The VM is no longer
   needed.

#. Remove bootstrap IP from nginx proxy

   .. code-block:: bash

      sudo sed -i '/10.1.1.5/d' /etc/nginx/nginx.conf
      sudo systemctl restart nginx
