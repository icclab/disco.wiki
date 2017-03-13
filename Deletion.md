After a cluster has served its purpose or before re-deployment, it has to be deleted - following command is doing exactly that:
```
curl -v -X DELETE http://<DISCO IP>:8888/disco/<UUID> \
-H 'Category: disco; scheme="http://schemas.cloudcomplab.ch/occi/sm#"; class="kind";' \
-H 'Content-type: text/occi' \
-H 'X-Tenant-Name: <tenantname>' \
-H 'X-Auth-Token: <token>'
```
Again, the UUID of the cluster is needed. If it is unknown, under [retrieval](Retrieval#find-lost-uuid) is the way how to get it.