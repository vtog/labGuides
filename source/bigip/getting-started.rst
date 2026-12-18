Getting Started
===============

LAB Passwords
-------------

I'm always doing the following TMSH commands to get started:

#. Disable password policy enforcement (It's a LAB)

   .. code-block:: bash

      tmsh modify auth password-policy policy-enforcement disabled

#. Set admin and root passwords

   .. code-block:: bash

      tmsh modify auth password admin

      tmsh modify auth password root

#. Allow admin SSH access

   .. code-block:: bash

     tmsh modify auth user admin shell bash

#. For UDF single NIC deployments the following might be helpful

   .. code-block:: bash

      tmsh modify sys db provision.1nicautoconfig value disable

      tmsh list sys db provision.1nicautoconfig

      tmsh save sys config

#. Delete partition that contains config items. When attempting to remove a
   partition you might receive an error due to orphaned objects.

   .. code-block:: bash

      tmsh delete sys folder /openshift/Shared

      tmsh delete sys folder /openshift

      tmsh save sys config
