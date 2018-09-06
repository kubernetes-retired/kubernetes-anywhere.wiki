Welcome to the kubernetes-anywhere wiki!

If you need a proxy, the deployment is a little bit harder and need pre planning the cluster infrastructure.

Deployment Network: 10.10.10.0/24 

`vCenter IP: 10.10.100.6`<br>
`NodeIPs: 10.10.10.102, 10.10.10.103, 10.10.10.104, 10.10.10.105, 10.10.10.106`<br>
`Internet Proxy: 10.10.80.98`<br>

All IPs you want to use, need to configure in different locations!

First at all, you have to manipulate the PhotonOS Template:
Start the VM, login with root/kubernetes
Edit /etc/sysconfig/proxy<br>
`USE_PROXY=yes`<br>
`HTTP_PROXY="http://10.XXX.XXX.XXX:8080/"`<br>
`HTTPS_PROXY="http://10.XXX.XXX.XXX:8080/"`<br>
`NO_PROXY="127.0.0.1, localhost, 10.89.200.6,10.10.10.102, 10.10.10.103, 10.10.10.104, 10.10.10.105, 10.10.10.106" `<br>
<br>

Dont forget to delete the machine-id!
`echo -n > /etc/machine-id`
Next Step: run the docker "deployment image" with env variables for proxy:<br><br>

`docker pull cnastorage/kubernetes-anywhere:latest`<br>
`docker run -it -v /tmp:/tmp --rm --env="PS1=[container]:\w> " \`<br>
`--env="NO_PROXY=localhost,127.0.0.1,10.10.100.6,10.10.10.102,10.10.10.103,10.10.10.104,10.10.10.105,10.10.10.106" \`<br>
`--env "HTTPS_PROXY=http://10.10.80.98:8080/" \`<br>
`--env "HTTP_PROXY=http://10.10.80.98:8080/" \`<br>
`--net=host cnastorage/kubernetes-anywhere:latest /bin/bash`<br>
<br>
Now in container shell, make config with your settings:<br>
<br>
`[container]:/opt/kubernetes-anywhere> make config`<br>
<br>
Use following Options for kubernetes v1.11.1 : <br>
`# Phase 2: Node Bootstrapping`<br>
`#`<br>
`.phase2.kubernetes_version="v1.11.1"`<br>
`.phase2.provider="ignition"`<br>
`.phase2.installer_container="docker.io/cnastorage/k8s-ignition:v1.8-dev-release"`<br>
`.phase2.docker_registry="gcr.io/google-containers"`<br>
<br>
now we have to say the nodes, that docker must need a proxy:<br>
edit file: kubernetes-anywhere/phase1/vsphere/configure-vm.sh near line 60 (after echo "${nodes_dns_mappings}" >> /etc/hosts) <br>
<br>
add these lines : <br>
`echo 'HTTP_PROXY=\"http:///10.10.80.98:8080/\"' >> /etc/default/docker   <br> `
`echo 'HTTPS_PROXY=\"http:///10.10.80.98:8080/\"' >> /etc/default/docker`<br>
`echo 'NO_PROXY="localhost,127.0.0.1,10.10.100.6,10.10.10.102,10.10.10.103,10.10.10.104,10.10.10.105,10.10.10.106"' >> /etc/default/docker`<br>
<br>
save the file...<br>
<br>
then:<br>
`make deploy`<br>
<br>
at my site the cluster created successfully. <br>
<br>
<br>
dont forget to copy phase1/vsphere/<your_defined_clustername>/kubeconfig.json before closing the deployment container<br>
<br>
Now you have to use a seperate machine with kubectl <br>
`kubectl proxy --address='10.10.10.100' --port=8001 --accept-hosts='.*'`<br>
since any one version, the access to WebUI is following: <br>
`http://10.10.10.100:8011/api/v1/namespaces/kube-system/services/kubernetes-dashboard/proxy/#/workload?namespace=default`<br>



