> [Migrated to Discourse](https://discourse.jujucharms.com/t/provider-implementation-notes/2725)

This page describes the Azure provider.

Resource Groups
---------------

Azure has a concept of "resource groups", which are containers for IaaS resources: machines, networks, disks, etc. Each Juju model is represented by a resource group. Resource groups must be named uniquely within the subscription: we use the naming scheme "juju-\<model-name\>-<uuid\>". All of the resources for the model are fully contained within the resource group.

To destroy a model we must delete the model's resource group.

Networking
----------

Each model has its own virtual network called (by default) "juju-internal-network", and a single 10.0.0.0/16 subnet within that network called (by default) "juju-internal-subnet". Note that these networks are not routable between models; Juju agents will communicate with the servers using their public addresses.

Each model is also given its own network security group ("juju-internal-nsg"), which manages firewalls for the model. There are 100 network security groups in a subscription by default, so there is a default limit of 100 models. This limit can be raised by contacting Microsoft Azure support.

Each machine is created with a single NIC, attached to the internal subnet. Each NIC also has a public IP address assigned. You can use the `allocate-public-ip` constraint to avoid creation of a public IP address.

Storage
-------

The Azure storage provider has support for volumes. In the future we may extend the storage provider to support Azure File Storage, which would enable shared file systems.

The Azure volume source is dynamic, model-scoped, and manages persistent volumes. A volume attachment represents a "data disk".

Availability Sets
-----------------

Each application deployed to a model will create an "availability set" for that application. When a machine is created to host a unit of the application, the machine will join that availability set. Azure ensures that machines in an availability set are (a) not automatically rebooted at the same time (i.e. for infrastructure upgrades); and (b) allocated to redundant hardware, to avoid faults bringing down all application units simultaneously.

Availability sets are similar to "availability zones" in AWS and elsewhere, but dissimilar enough that they do not fit into Juju's abstraction of zones. In particular, charms cannot query what "zone" they are in on Azure.

Instances
---------

Instances naturally represent Virtual Machines in Azure, but there are additional resources for each instance. Each VM is given a single NIC with a static private IP address and a dynamic public IP address; later this will change with the introduction of extended networking support. Each VM may have zero or more network security rules associated with it.

Due to several restrictions, there are some peculiarities relating to the listing and deletion of instances that requires some explanation. To prevent leaking resources, the provider must continue to report instances until *all* of the associated resources are deleted: VM, NIC, public IP address, etc. The most obvious thing to do would be to delete the VM last, but this, unfortunately, is not possible. A VM must have at least one NIC attached; it is not possible to delete a NIC while it is attached to a VM. Thus the NICs must be deleted after the VM; at least one, and so it may as well be the case for all of them. When we delete an instance, we first delete the VM and then the remaining resources. We leave the NICs last, and tag NICs with the name (instance ID) of the machines they were created for, so that their presence indicates the presence of an instance in spite of there being no corresponding Virtual Machine.