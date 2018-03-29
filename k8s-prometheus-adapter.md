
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
   sudo apt-get install -y git make golang golang-1.9 tar curl wget mercurial
   sudo rm -v /usr/bin/go
   sudo ln -s /usr/lib/go-1.9/bin/go /usr/bin/go
   ```

#### Install Go 1.9.2 (For SLES only) - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

#### Install glide as root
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

    * 

* Create k8s-prometheus-adapter docker image for s390x

	* Make changes to `$GOPATH/src/github.com/directxman12/k8s-prometheus-adapter/Makefile`
	
	```
	diff --git a/Makefile b/Makefile
	index c0039a6..17dd8ff 100644
	--- a/Makefile
	+++ b/Makefile
	@@ -35,7 +35,7 @@ docker-build: vendor
			cp deploy/Dockerfile $(TEMP_DIR)
			cd $(TEMP_DIR) && sed -i "s|BASEIMAGE|$(BASEIMAGE)|g" Dockerfile

	-       docker run -it -v $(TEMP_DIR):/build -v $(shell pwd):/go/src/github.com/directxman12/k8s-prometheus-adapter -e GOARCH=$(ARCH) golang:1.8 /bin/bash -c "\
	+       docker run -it -v $(TEMP_DIR):/build -v $(shell pwd):/go/src/github.com/directxman12/k8s-prometheus-adapter -e GOARCH=$(ARCH) s390x/golang:1.9 /bin/bash -c "\
					CGO_ENABLED=0 go build -a -tags netgo -o /build/adapter github.com/directxman12/k8s-prometheus-adapter/cmd/adapter"

			docker build -t $(REGISTRY)/$(IMAGE)-$(ARCH):$(VERSION) $(TEMP_DIR)
	```

	* Build k8s-prometheus-adapter docker image for s390x
	
	```bash
	cd $GOPATH/src/github.com/directxman12/k8s-prometheus-adapter
	make docker-build ARCH=s390x
	```
	_**Note:** `make docker-build ARCH=s390x` will create `directxman12/k8s-prometheus-adapter-s390x:latest` which should be tagged `directxman12/k8s-prometheus-adapter:latest`._
 
* Install k8s-prometheus-adapter

	
## References: 
https://github.com/DirectXMan12/k8s-prometheus-adapter
https://github.com/DirectXMan12/k8s-prometheus-adapter/tree/master/deploy
https://github.com/DirectXMan12/k8s-prometheus-adapter/blob/master/docs/walkthrough.md
