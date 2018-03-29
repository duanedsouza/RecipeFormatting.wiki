
# Building k8s-prometheus-adapter

The instructions provided below specify the steps to build [k8s-prometheus-adapter](https://github.com/DirectXMan12/k8s-prometheus-adapter) version 0.2.0 on Linux on IBM Z for the following distributions::

* RHEL (7.3, 7.4)
* SLES (12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

### Prerequisites
* Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Step 1: Install the Dependencies

* RHEL (7.3, 7.4)
   ```
   sudo yum install -y tar wget gcc git make curl golang mercurial       
   ```
* SLES (12 SP2, 12 SP3)
   ```
   sudo zypper install -y tar wget gcc git make curl mercurial python-devel
   ```
* Ubuntu (16.04, 17.10, 18.04)
   ```    
   sudo apt-get update
   sudo apt-get install -y git make 
   ```

* Install Go (For SLES/UBUNTU) - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
 
* Install glide as root
   ```
   wget https://github.com/Masterminds/glide/releases/download/v0.13.1/glide-v0.13.1-linux-s390x.tar.gz
   sudo tar -vxz -f glide-v0.13.1-linux-s390x.tar.gz -C /usr/local/bin --strip=1
   export PATH=$PATH:/usr/local/bin
   ```

## Step 2: Build and install k8s-prometheus-adapter

* Setup Environment variable and source folder to build the package
   ```
   export GOPATH=/<source_root>/
   ```
* Download k8s-prometheus-adapter source code
   ```
   mkdir -p $GOPATH/src/github.com/directxman12
   cd $GOPATH/src/github.com/directxman12
   git clone https://github.com/directxman12/k8s-prometheus-adapter.git
   cd k8s-prometheus-adapter
   git checkout v0.2.0
   ```
* Build k8s-prometheus-adapter
   ```
   cd $GOPATH/src/github.com/directxman12/k8s-prometheus-adapter
   make build ARCH=s390x 
   export PATH=$GOPATH/src/github.com/directxman12/k8s-prometheus-adapter/bin:$PATH
   ```		


## Step 3: Testing and verifying(Optional)
      
* Run test cases
   ```
   cd $GOPATH/src/github.com/directxman12/k8s-prometheus-adapter
   make test
   make verify
   ```

## Step 4: Deploy k8s-prometheus-adapter to Kubernetes

Use the catalog chart to deploy the k8s-prometheus-adapter into your cluster.
		
* Prerequisites 

     * Helm -- Instructions for install Helm can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm). Ensure that Step 4: Tiller Installation (In-Cluster Installation) is followed to install Helm inside kubernetes cluster .

* Create k8s-prometheus-adapter docker image for s390x

     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/Makefile`
     ```diff
     @@ -323,7 +326,6 @@ define build-and-tag # (service, image, mutable_image, prefix)
     # -i.bak is required for cross-platform compat: https://stackoverflow.com/questions/5694228/sed-in-place-flag-that-works-both-on-mac-
     sed -i.bak "s|BASEIMAGE|$(BASEIMAGE)|g" $(tmp_build_path)/Dockerfile
     rm $(tmp_build_path)/Dockerfile.bak
     -docker run --rm --privileged multiarch/qemu-user-static:register --reset
     docker build -t $(2) $(tmp_build_path)
     docker tag $(2) $(3)
     rm -rf $(tmp_build_path)
     ```
        
     * Build k8s-prometheus-adapter docker image for s390x
     ```bash
     cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
     make images ARCH=s390x
     ```
     _**Note:** `make images ARCH=s390x` will create `service-catalog-s390x:canary` and `user-broker-s390x:canary` docker images._
 
* Install k8s-prometheus-adapter

     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/charts/catalog/templates/apiserver-deployment.yaml`
	 
     ```diff
     @@ -92,7 +92,7 @@ spec:
     timeoutSeconds: 2
     {{- if and (eq .Values.apiserver.storage.type "etcd") .Values.apiserver.storage.etcd.useEmbedded }}
      -name: etcd
     -image: quay.io/coreos/etcd:latest
     +image: gcr.io/google_containers/etcd-s390x:3.0.17
     imagePullPolicy: Always
     resources:
     requests:
     ```
    
     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/charts/catalog/values.yaml`

     ```diff
     @@ -1,9 +1,11 @@
     # Default values for Service Catalog
     # service-catalog image to use
     -image: quay.io/kubernetes-service-catalog/service-catalog:v0.1.5
     +image: service-catalog-s390x:canary
     # imagePullPolicy for the service-catalog; valid values are "IfNotPresent",
     # "Never", and "Always"
     -imagePullPolicy: Always
     +imagePullPolicy: Never
     # determines whether the API server should be registered with the kube-aggregator
     useAggregator: true
     ## If true, create & use RBAC resources

     ```
     * Install service-catalog using Helm
     ```
     cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
     helm install charts/catalog \
     --name catalog --namespace catalog
     ```

     _**Note:** The helm chart will launch service-catalog controller-manager and an etcd server in the same pod as the service-catalog API server._
	
## References: 
https://github.com/DirectXMan12/k8s-prometheus-adapter
https://github.com/DirectXMan12/k8s-prometheus-adapter/tree/master/deploy
https://github.com/DirectXMan12/k8s-prometheus-adapter/blob/master/docs/walkthrough.md
