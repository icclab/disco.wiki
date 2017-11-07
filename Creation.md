When DISCO Backend is up and running, a new cluster can be deployed with a HTTP POST request:

```
curl -v -X POST http://127.0.0.1:8888/disco/ \
-H 'Category: disco; scheme="http://schemas.cloudcomplab.ch/occi/sm#"; class="kind";' \
-H 'Content-type: text/occi' \
-H 'X-Tenant-Name: $OS_TENANT_NAME' \
-H "X-Auth-Token: $TOKEN" \
-H 'X-OCCI-Attribute: '\
  'icclab.disco.components.heat.networkname="<name of the network to be created for the cluster>",'\
  'icclab.disco.components.heat.externalnetworkname="<name of the external network>",'\
  'icclab.disco.components.heat.masterimage="<ID of master image>",'\
  'icclab.disco.components.heat.slaveimage="<ID of slave image>",'\
  'icclab.disco.components.heat.masterflavor="<ID of master's flavor>",'\
  'icclab.disco.components.heat.slaveflavor="<ID of slave's flavor>",'\
  'icclab.disco.components.heat.slavecount="<amount of slaves to be deployed>",'\
  'icclab.disco.deployer.username="$OS_USERNAME",'\
  'icclab.disco.deployer.password="$OS_PASSWORD",'\
  'icclab.disco.deployer.region="$OS_REGION_NAME",'\
  'icclab.disco.dependencies.inject="<components to deploy as a Python dictionary>"'
```

This is the most basic command to deploy a new distributed computing cluster with DISCO backend. The parameters are split in two parts: one part is the data for Hurtle, the other part for the DISCO backend.

## Hurtle
The first header, `Category`, specifies which service should be started. This is `disco` in the current case.

The header `Content-type` specifies how the data for DISCO is encoded. `text/occi` is the most human-readable way to go.

Headers `X-Tenant-Name` and `X-Auth-Token` are OpenStack specific: they specify which tenant Hurtle (and consequently also DISCO) should connect to; the token itself is linked to the accessing user.

Header `X-OCCI-Attribute` takes the parameters for DISCO finally. They are explained in the next section.

## DISCO Backend
The parameters given in header `X-OCCI-Attribute` are automatically forwarded to DISCO backend. The following settings are required for a successful deployment:

* `icclab.disco.hurtle.username` – OpenStack username for cluster deployment
* `icclab.disco.hurtle.region` – Needs to contain the OpenStack region for the deployment
* `icclab.disco.hurtle.password` – The OpenStack password of the given user
* `icclab.disco.components.heat.masterimage` – OpenStack ID of the image which the master node should be built on. Currently, this has to be an Ubuntu Trusty 14.04 image. (see below)
* `icclab.disco.components.heat.slaveimage` – OpenStack ID of the image which the slave node should be built on. Currently, this has to be an Ubuntu Trusty 14.04 image. (see below)
* `icclab.disco.components.heat.masterflavor` – OpenStack ID of the master node's flavor (see below)
* `icclab.disco.components.heat.slaveflavor` – OpenStack ID of the slave node's flavor; keep in mind that the processing will have to be done on these nodes (including the master node) so choose an appropriate flavor. (see below)
* `icclab.disco.components.heat.slavecount` – Indicates the number of slave nodes deployed, additionally to the master node.
* `icclab.disco.components.heat.networkname` – Name of the private network which DISCO is to create
* `icclab.disco.components.heat.externalnetworkname` – Name of the external network within OpenStack that DISCO can connect to
* `icclab.disco.dependencies.inject` – Names of the components to inject into the cluster (see below)

The image IDs can be retrieved either over [Horizon](https://wiki.openstack.org/wiki/Horizon) or over the command line via `openstack image list`.

For the flavors, just replace image with flavor: `openstack flavor list`.

`icclab.disco.dependencies.inject` is certainly the most important parameter to set for DISCO. Here, you can define which distributed computing frameworks should be deployed on the new cluster. This is done in the form of a Python dictionary, i.e. with curly braces: `icclab.disco.dependencies.inject="{\"hadoop\":\"\",\"spark\":\"\"}"`

The component names are those set in the component "repository". Dependency handling is automated within DISCO - if a component requires another component to be installed, DISCO will automatically take care of that.