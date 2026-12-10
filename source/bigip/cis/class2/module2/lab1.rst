Lab 2.1 - Install & Configure CIS in ClusterIP Mode
===================================================

In the previous moudule we learned about Nodeport Mode. Here we'll learn
about ClusterIP Mode.

.. seealso::
   For more information see `BIG-IP Deployment Options <https://clouddocs.f5.com/containers/latest/userguide/config-options.html>`_

BIG-IP Setup
------------
With ClusterIP we're utilizing VXLAN to communicate with the application pods.
To do so we'll need to configure BIG-IP first.

#. Go back to the TMUI session you opened in a previous task. If you need to open a new
   session go back to the **Deployment** tab of your UDF lab session at https://udf.f5.com 
   and connect to **BIG-IP1** using the **TMUI** access method (*username*: **admin** and *password*: **F5site02@**)

   .. image:: ../images/udf-access-bigip-tmui.png

#. First we need to setup a partition that will be used by F5 Container Ingress
   Service.

   .. note:: This step was performed in the previous module. Verify the
      "ocp" partion exists and if not follow the instructions below.

   - Browse to: :menuselection:`System --> Users --> Partition List`

     .. attention:: Be sure to be in the ``Common`` partition before creating the
        following objects.

     .. image:: ../images/f5-check-partition.png

   - Create a new partition called "**ocp**" (use default settings)

   - Click **Finished**

     .. image:: ../images/udf-ocp-partition.png

   # Via the CLI:
 
   .. code-block:: bash
 
      ssh admin@10.1.1.4 tmsh create auth partition ocp

#. Install AS3 via the management console

   .. attention:: This has been done to save time. If needed see
      `Module1 / Lab 1.1 / Install AS3 Steps <../module1/lab1.html>`_

#. Create a vxlan tunnel profile.
 
   - Browse to: :menuselection:`Network --> Tunnels --> Profiles --> VXLAN`
   - Create a new profile called "**ocp-vxlan**"
   - Set Port = **4789**
   - Set the Flooding Type = **Multipoint**
   - Click **Finished**
 
   .. image:: ../images/create-okd-vxlan-profile.png
 
   # Via the CLI:
 
   .. code-block:: bash
 
      ssh admin@10.1.1.4 tmsh create net tunnels vxlan ocp-vxlan { app-service none port 4789 flooding-type multipoint }
 
#. Create a vxlan tunnel.
 
   - Browse to: :menuselection:`Network --> Tunnels --> Tunnel List`
   - Create a new tunnel called "**ocp-tunnel**"
   - Set the Profile to the one previously created called "**ocp-vxlan**"
   - set the Key = **4097**
   - Set the Local Address to **10.1.1.4**
   - Click **Finished**
 
   .. image:: ../images/create-okd-vxlan-tunnel.png
 
   # Via the CLI:
 
   .. code-block:: bash
 
      ssh admin@10.1.1.4 tmsh create net tunnels tunnel ocp-tunnel { app-service none key 4097 local-address 10.1.1.4 profile ocp-vxlan }

#. Create the vxlan tunnel self-ip
 
   .. tip:: For your SELF-IP subnet, remember it is a /12 and not a /24.
 
      Why? The Self-IP has to know all other /23 subnets are local to this
      namespace, which includes Master1, Node1, Node2, etc. Each of which have
      their own /23.
 
      Many students accidently use /24, doing so would limit the self-ip to
      only communicate with that subnet. When trying to ping services on other
      /24 subnets from the BIG-IP for instance, communication will fail as your
      self-ip doesn't have the proper subnet mask to know the other subnets are
      local.
 
   - Browse to: :menuselection:`Network --> Self IPs`
   - Create a new Self-IP called "**ocp-vxlan-selfip**"
   - Set the IP Address to "**10.142.0.1**".
   - Set the Netmask to "**255.255.254.0**"
   - Set the VLAN / Tunnel to "**ocp-tunnel**" (Created earlier)
   - Set Port Lockdown to "**Allow All**"
   - Click **Finished**
               
   .. image:: ../images/create-okd-vxlan-selfip.png
 
   # Via the CLI:
 
   .. code-block:: bash
 
      ssh admin@10.1.1.4 tmsh create net self ocp-vxlan-selfip { app-service none address 10.142.0.1/12 vlan ocp-tunnel allow-service all }
 
#. Create route to OCP network
 
   - Browse to: :menuselection:`Network --> Routes`
   - Create a new route called "**ocp_route**"
   - Set the Destination to "**10.128.0.0**"
   - Set the Netmask to "**255.252.0.0**"
   - Set the Resource to "Use VLAN / Tunnel"
   - Set the VLAN / Tunnel to "**ocp-tunnel**" (*Created earlier*)
   - Click **Finished**
 
   # Via the CLI:
 
   .. code-block:: bash
 
       ssh admin@10.1.1.4 tmsh create net route ocp_route network 10.128.0.0/12 interface ocp-tunnel

CIS Deployment
--------------

.. note::
   - For your convenience the file can be found in
     /home/ubuntu/agilitydocs/docs/class2/openshift (downloaded earlier in the
     clone git repo step).
   - Or you can cut and paste the file below and create your own file.
   - If you have issues with your yaml and syntax (**indentation MATTERS**),
     you can try to use an online parser to help you :
     `Yaml parser <http://codebeautify.org/yaml-validator>`_

#. Go back to the Web Shell session you opened in a previous task. If you need to open a new
   session go back to the **Deployment** tab of your UDF lab session at https://udf.f5.com 
   to connect to **ocp-provisioner** using the **Web Shell** access method, then su to cloud-user:

   .. image:: ../images/udf-access-ocp-provisioner.png

   .. code-block:: bash

      su - cloud-user

#. Just like the previous module where we deployed CIS in NodePort mode we need
   to create a "**secret**", "**serviceaccount**", and "**clusterrolebinding**".

   .. important:: This step can be skipped if previously done in
      module1(NodePort). Some classes may choose to skip module1.

   .. code-block:: bash

      oc create secret generic bigip-login -n kube-system --from-literal=username=admin --from-literal=password=F5site02@
      oc create serviceaccount k8s-bigip-ctlr -n kube-system
      oc create clusterrolebinding k8s-bigip-ctlr-clusteradmin --clusterrole=cluster-admin --serviceaccount=kube-system:k8s-bigip-ctlr

      cat <<EOF | tee f5-ingressclass.yaml | kubectl create -f -
      apiVersion: networking.k8s.io/v1
      kind: IngressClass
      metadata:
        annotations:
          ingressclass.kubernetes.io/is-default-class: "false"
        name: f5
      spec:
        controller: f5.com/cntr-ingress-svcs
      EOF

#. Add OVN-Kubernetes advanced networking CNI specific annotations to all
   namespace that CIS is monitoring and configuring on BIG-IP. In our lab we're
   using namespace **default**
 
   .. code-block:: bash
      
      kubectl annotate namespace default k8s.ovn.org/hybrid-overlay-external-gw: 10.142.0.1
      kubectl annotate namespace default k8s.ovn.org/hybrid-overlay-vtep: 10.1.1.4
 
      apiVersion: v1
      kind: Namespace
      metadata:
        name: default
        annotations:
          k8s.ovn.org/hybrid-overlay-external-gw: 10.142.0.1 #self ip of Vxlan tunnel
          k8s.ovn.org/hybrid-overlay-vtep: 10.1.1.4 #BIG-IP interface address rotatable to the OpenShift nodes
 
#. Now that we have added a HostSubnet for bigip we can launch the CIS
   deployment. It will start the f5-k8s-controller container on one of the
   worker nodes.

   .. attention:: This may take around 30s to get to a running state.

   .. code-block:: bash

      cd ~/agilitydocs/docs/class2/openshift

      cat clusterip-deployment.yaml

   You'll see a config file similar to this:

   .. literalinclude:: ../openshift/clusterip-deployment.yaml
      :language: yaml
      :caption: clusterip-deployment.yaml
      :linenos:
      :emphasize-lines: 2,7,17,20,35-46

#. Create the CIS deployment with the following command

   .. code-block:: bash

      oc create -f clusterip-deployment.yaml

#. Verify the deployment "deployed"

   .. code-block:: bash

      oc get deployment k8s-bigip-ctlr-deployment --namespace kube-system

   .. image:: ../images/f5-container-connector-launch-deployment-controller.png

#. To locate on which node CIS is running, you can use the following command:

   .. code-block:: bash

      oc get pods -o wide -n kube-system

   We can see that our container, in this example, is running on okd-node1
   below.

   .. image:: ../images/F5-CTRL-RUNNING.png

Troubleshooting
---------------

Check the container/pod logs via ``oc`` command. You also have the option of
checking the Docker container as described in the previos module.

#. Using the full name of your pod as showed in the previous image run the
   following command:

   .. code-block:: bash

      # For example:
      oc logs k8s-bigip-ctlr-79b8f9cbd8-smsqs -n kube-system

   .. image:: ../images/f5-container-connector-check-logs-kubectl2.png

   .. attention:: You will see **ERROR** in this log output. These errors can
      be ignored. The lab will work as expected.
