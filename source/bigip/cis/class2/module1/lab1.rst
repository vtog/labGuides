Lab 1.1 - Install & Configure CIS in NodePort Mode
==================================================

The BIG-IP Controller for OpenShift installs as a
`Deployment object <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>`_

.. seealso:: The official CIS documentation is here:
   `Install the BIG-IP Controller: Openshift <https://clouddocs.f5.com/containers/latest/userguide/openshift/#cis-installation>`_

In this lab we'll use NodePort mode to deploy an application to the BIG-IP.

.. seealso::
   For more information see `BIG-IP Deployment Options <https://clouddocs.f5.com/containers/latest/userguide/config-options.html>`_

BIG-IP Setup
------------

#. Browse to the **Deployment** tab of your UDF lab session at https://udf.f5.com 
   and connect to **bigip** using the **TMUI** access method.

   .. image:: ../images/udf-access-bigip-tmui.png

#. Login with username: **admin** and password: **F5site02@**.

   .. image:: ../images/udf-bigip-loginscreen.png

   .. attention::

      - Be sure to be in the ``Common`` partition before creating the following
        objects.

      .. image:: ../images/f5-check-partition.png

#. Just like the previous Kubernetes class we need to setup a partition that
   will be used by F5 Container Ingress Service.

   - Browse to: :menuselection:`System --> Users --> Partition List`
   - Create a new partition called "**ocp**" (use default settings)
   - Click **Finished**

   .. image:: ../images/udf-ocp-partition.png

   # Via the CLI:         
                          
   .. code-block:: bash   
                          
      ssh admin@10.1.1.4 tmsh create auth partition ocp

#. Verify AS3 is installed.

   .. attention:: This has been done to save time but is documented here for
      reference.

   .. seealso:: For more info click here:
      `Application Services 3 Extension Documentation <https://clouddocs.f5.com/products/extensions/f5-appsvcs-extension/latest/>`_

   - Browse to: :menuselection:`iApps --> Package Management LX`. and confirm
     "**f5-appsvcs**" is in the last as shown below.

     .. image:: ../images/confirm-as3-installed.png

#. If AS3 is NOT installed follow these steps:

   - Click here to: `Download latest AS3 <https://github.com/F5Networks/f5-appsvcs-extension/releases>`_

   - Go back to: :menuselection:`iApps --> Package Management LX`

     - Click **Import**
     - Browse and select the downloaded AS3 RPM
     - Click **Upload**

Explore the OpenShift Cluster
-----------------------------

#. Go to the **Deployment** tab of your UDF lab session at https://udf.f5.com 
   to connect to **ocp-provisioner** using the **Web Shell** access method, then su to cloud-user:

   .. image:: ../images/udf-access-ocp-provisioner.png

   .. code-block:: bash

      su - cloud-user

#. "git" the demo files

   .. note:: These files should already be there and upon login updated. If not
      use the following command to clone the repo.

   .. code-block:: bash

      git clone -b develop https://github.com/f5devcentral/f5-agility-labs-containers.git ~/agilitydocs

      cd ~/agilitydocs/docs/class2/openshift

#. Check the OpenShift status

   The **oc status** command shows a high level overview of the project
   currently in use, with its components and their relationships, as shown in
   the following example:

   .. code-block:: bash

      oc status

   .. image:: ../images/oc-status.png

#. Check the OpenShift cluster nodes

   You can manage nodes in your instance using the CLI. The CLI interacts with
   node objects that are representations of actual node hosts. The master uses
   the information from node objects to validate nodes with health checks.

   To list all nodes that are known to the master:

   .. code-block:: bash

      oc get nodes

   .. image:: ../images/oc-get-nodes.png

   .. attention::
      If the node STATUS shows **NotReady** or **SchedulingDisabled** contact
      the lab proctor. The node is not passing the health checks performed from
      the master, therefor pods cannot be scheduled for placement on the node.

#. To get more detailed information about a specific node, including the reason
   for the current condition use the oc describe node command. This does
   provide alot of very useful information and can assist with throubleshooting
   issues.

   .. code-block:: bash

      oc describe node master-1

   .. image:: ../images/oc-describe-node.png

#. Check to see what projects you have access to:

   .. code-block:: bash

      oc get projects

   .. image:: ../images/oc-get-projects.png

   .. note:: You will be using the "default" project in this class.

CIS Deployment
--------------

.. seealso:: For a more thorough explanation of all the settings and options see
   `F5 BIG-IP Container Ingress Services - Openshift <https://clouddocs.f5.com/containers/latest/userguide/openshift/>`_

#. Download the CA/BIGIP certificate and create the configmap
   
   .. important:: The "\-\-insecure=false" parameter can be set to "true" to
      skip this step.

   .. code-block:: bash

      echo | openssl s_client -showcerts -servername bigip1 -connect 10.1.1.4:8443 2>/dev/null | openssl x509 -outform PEM > server_cert.pem

      oc create configmap trusted-certs --from-file=./server_cert.pem -n kube-system

#. Create the service account for bigip controller

   .. code-block:: bash
      :emphasize-lines: 3,5
     
      cat <<EOF | tee bigip-ctlr-serviceaccount.yaml | oc create -f -
      apiVersion: v1
      kind: ServiceAccount
      metadata:
        name: bigip-ctlr
        namespace: kube-system
      EOF

#. Create the clusterole for bigip controller
                                               
   .. code-block:: bash                        
      :emphasize-lines: 3,5                                

      cat <<EOF | tee bigip-ctlr-clusterrole.yaml | oc create -f -

      kind: ClusterRole
      apiVersion: rbac.authorization.k8s.io/v1
      metadata:
        name: bigip-ctlr-clusterrole
      rules:
        - apiGroups: ["", "extensions", "networking.k8s.io", "route.openshift.io"]
          resources: ["endpoints", "nodes", "services", "namespaces", "ingresses", "pods", "ingressclasses", "policies", "routes"]
          verbs: ["get", "list", "watch"]
        - apiGroups: ["discovery.k8s.io"]
          resources: ["endpointslices"]
          verbs: ["get", "list", "watch"]
        - apiGroups: ["", "extensions", "networking.k8s.io", "route.openshift.io"]
          resources: ["configmaps", "events", "ingresses/status", "services/status", "routes/status"]
          verbs: ["get", "list", "watch", "update", "create", "patch"]
        - apiGroups: ["cis.f5.com"]
          resources: ["virtualservers","virtualservers/status", "tlsprofiles", "transportservers", "transportservers/status", "ingresslinks", "ingresslinks/status", "externaldnses", "policies"]
          verbs: ["get", "list", "watch", "update", "patch"]
        - apiGroups: ["fic.f5.com"]
          resources: ["ipams", "ipams/status"]
          verbs: ["get", "list", "watch", "update", "create", "patch", "delete"]
        - apiGroups: ["apiextensions.k8s.io"]
          resources: ["customresourcedefinitions"]
          verbs: ["get", "list", "watch", "update", "create", "patch"]
        - apiGroups: ["", "extensions"]
          resources: ["secrets"]
          verbs: ["get", "list", "watch"]
        - apiGroups: ["config.openshift.io/v1"]
          resources: ["network"]
          verbs: ["list"]
      EOF

#. Create the clusterrolebinding for bigip controller

   .. code-block:: bash
      :emphasize-lines: 3,5,10,14
      
      cat <<EOF | tee bigip-ctlr-clusterrolebinding.yaml | oc create -f -
      apiVersion: rbac.authorization.k8s.io/v1
      kind: ClusterRoleBinding
      metadata:
        name: bigip-ctlr-clusterrole-binding
        namespace: kube-system
      roleRef:
        apiGroup: rbac.authorization.k8s.io
        kind: ClusterRole
        name: bigip-ctlr-clusterrole
      subjects:
        - apiGroup: ""
          kind: ServiceAccount
          name: bigip-ctlr
          namespace: kube-system
      EOF

#. Install the CRD's for CIS controller

   .. code-block:: bash

      oc create -f https://raw.githubusercontent.com/F5Networks/k8s-bigip-ctlr/refs/heads/master/docs/config_examples/customResourceDefinitions/customresourcedefinitions.yml

#. Create bigip login secret
 
   .. code-block:: bash
 
      oc create secret generic f5-bigip-ctlr-login -n kube-system --from-literal=username=admin --from-literal=password=F5site02@ --from-literal=url=https://10.1.1.4:8443
 
   You should see something similar to this:
 
   .. image:: ../images/f5-container-connector-bigip-secret.png

#. Create the configmap for nextGen routes. In this sample were identifying
   two namespaces, "default" and "cafe".

   .. seealso:: For a more thorough explanation of all the settings and options see
      `F5 BIG-IP Container Ingress Services - NextGenRoute <https://clouddocs.f5.com/containers/latest/userguide/next-gen-routes/>`_

   .. code-block:: bash
 
      cat <<EOF | tee extended-spec-config-configmap.yaml | oc create -f -
      apiVersion: v1
      kind: ConfigMap
      metadata:
        name: extended-spec-config
        namespace: kube-system
        labels:
          f5nr: "true"
      data:
        extendedSpec: |
          baseRouteSpec:
           tlsCipher:
               tlsVersion: 1.2
               ciphers: DEFAULT
               cipherGroup: /Common/f5-default
           defaultTLS:
             clientSSL: /Common/clientssl
             serverSSL: /Common/serverssl
             reference: bigip
          extendedRouteSpec:
          - namespace: default
            vserverAddr: 10.1.1.4
            vserverName: nextgenroutes
            allowOverride: true
          - namespace: cafe
            vserverAddr: 10.1.1.4
            allowOverride: true
      EOF

#. At this point we have two deployment mode options, Nodeport or ClusterIP.
   This class will feature both modes. For more information see
   `BIG-IP Deployment Options <https://clouddocs.f5.com/containers/latest/userguide/config-options.html>`_

   Lets start with **Nodeport mode**

   .. note::
      - For your convenience the file can be found in
        /home/ubuntu/agilitydocs/docs/class2/openshift (downloaded earlier in
        the clone git repo step).
      - Or you can cut and paste the file below and create your own file.
      - If you have issues with your yaml and syntax (**indentation MATTERS**),
        you can try to use an online parser to help you :
        `Yaml parser <http://codebeautify.org/yaml-validator>`_

   .. literalinclude:: ../openshift/nodeport-deployment-new.yaml
      :language: yaml
      :caption: nodeport-deployment.yaml
      :linenos:
      :emphasize-lines: 2,4,29,69,71,82,88-92

#. Once you have your yaml file setup, you can try to launch your deployment.
   It will start our f5-k8s-controller container on one of our nodes.

   .. note:: This may take around 30sec to be in a running state.

   .. code-block:: bash

      oc create -f nodeport-deployment.yaml

#. Verify the deployment "deployed"

   .. code-block:: bash

      oc get deployment f5-server --namespace kube-system

   .. image:: ../images/f5-container-connector-launch-node-deployment-controller.png

#. To locate on which node the CIS service is running, you can use the
   following command:

   .. code-block:: bash

      oc get pods -o wide -n kube-system

   We can see that our container is running on okd-node1 below.

   .. image:: ../images/f5-container-connector-locate-node-controller-container.png

Troubleshooting
---------------

If you need to troubleshoot your container, you have two different ways to
check the logs of your container, oc command or docker command.

.. attention:: Depending on your deployment, CIS can be running on either
   master-1 or master-2. 

#. Using ``oc`` command: you need to use the full name of your pod as shown in
   the previous image.

   .. code-block:: bash

      # For example:
      oc logs k8s-bigip-ctlr-844dfdc864-669hb -n kube-system

   .. image:: ../images/f5-container-connector-check-logs-kubectl.png

