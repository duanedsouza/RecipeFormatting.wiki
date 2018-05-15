# Building Minikube
The instructions provided below specify the steps to build [Minikube](https://github.com/kubernetes/minikube) version v0.26.1 on Linux on IBM Z for following distributions:

*	RHEL (7.3, 7.4, 7.5)  
*	SLES (12 SP2 ,12 SP3)  
*	Ubuntu (16.04, 18.04)  


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Building Minikube
1. Install the build dependencies

    * RHEL (7.3, 7.4, 7.5) 
    ```shell
    sudo yum install tar wget gcc git make python golang
    ```

    * SLES (12 SP2, 12 SP3)
    ```shell
    sudo zypper install tar wget gcc git make python
    
    ```
    * Ubuntu (16.04, 18.04)
    ```shell
    sudo apt-get update
    sudo apt-get install tar wget gcc git make python golang-1.9
    export PATH=/usr/lib/go-1.9/bin:$PATH
    ```

2. Install Go (SLES) - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go/c2d7dd1793f42eb40be395be8b516a5c813f3911).
  
3. Build the Minikube
    * Get Minikube source code from github

        ```shell
        export GOPATH=/<source_root>/
        git clone https://github.com/kubernetes/minikube.git $GOPATH/src/k8s.io/minikube
        cd $GOPATH/src/k8s.io/minikube
        git checkout v0.26.1
        ```
    * Modify the `Makefile`
        ```diff
        @@ -98,14 +98,14 @@ out/minikube$(IS_EXE): out/minikube-$(GOOS)-$(GOARCH)$(IS_EXE)
        cp $< $@

         out/localkube.d:
        -       GOOS=linux GOARCH=amd64 $(MAKEDEPEND) out/localkube $(ORG) $(LOCALKUBEFILES) $^ > $@
        +       GOOS=linux GOARCH=s390x $(MAKEDEPEND) out/localkube $(ORG) $(LOCALKUBEFILES) $^ > $@

         -include out/localkube.d
         out/localkube:
         ifeq ($(LOCALKUBE_BUILD_IN_DOCKER),y)
                $(call DOCKER,$(BUILD_IMAGE),/usr/bin/make $@)
         else
        -       CGO_ENABLED=1 go build -ldflags=$(LOCALKUBE_LDFLAGS) -o $(BUILD_DIR)/localkube ./cmd/localkube
        +       CGO_ENABLED=1 GOARCH=s390x go build -ldflags=$(LOCALKUBE_LDFLAGS) -o $(BUILD_DIR)/localkube ./cmd/localkube
         endif

         out/minikube-windows-amd64.exe: out/minikube-windows-amd64
        @@ -125,6 +125,14 @@ endif
                GOOS=$* go build -tags "$(MINIKUBE_BUILD_TAGS)" -ldflags="$(MINIKUBE_LDFLAGS) $(K8S_VERSION_LDFLAGS)" -a -o $@ k8s.io/minikube/cmd/minikube
         endif

        +# Building Binaries for s390x
        +out/minikube-linux-s390x: pkg/minikube/assets/assets.go $(shell $(MINIKUBEFILES))
        +ifeq ($(MINIKUBE_BUILD_IN_DOCKER),y)
        +	$(call DOCKER,$(BUILD_IMAGE),/usr/bin/make $@)
        +else
        +	GOOS=linux GOARCH=s390x go build -tags "$(MINIKUBE_BUILD_TAGS)" -ldflags="$(MINIKUBE_LDFLAGS) $(K8S_VERSION_LDFLAGS)" -a -o $@ k8s.io/minikube/cmd/minikube
        +endif
        +
         .PHONY: e2e-%-amd64
         e2e-%-amd64: out/minikube-%-amd64
                GOOS=$* GOARCH=amd64 go test -c k8s.io/minikube/test/integration --tags="$(MINIKUBE_INTEGRATION_BUILD_TAGS)" -o out/$@
        @@ -207,7 +215,7 @@ $(GOPATH)/bin/go-bindata:
                GOBIN=$(GOPATH)/bin go get github.com/jteeuwen/go-bindata/...

         .PHONY: cross
        -cross: out/minikube-linux-amd64 out/minikube-darwin-amd64 out/minikube-windows-amd64.exe
        +cross: out/minikube-linux-amd64 out/minikube-darwin-amd64 out/minikube-windows-amd64.exe out/minikube-linux-s390x

         .PHONY: e2e-cross
         e2e-cross: e2e-linux-amd64 e2e-darwin-amd64 e2e-windows-amd64.exe
        @@ -335,7 +343,7 @@ out/storage-provisioner:

         .PHONY: storage-provisioner-image
         storage-provisioner-image: out/storage-provisioner
        -       docker build -t $(REGISTRY)/storage-provisioner:$(STORAGE_PROVISIONER_TAG) -f deploy/storage-provisioner/Dockerfile .
        +       docker build -t $(REGISTRY)/storage-provisioner-s390x:$(STORAGE_PROVISIONER_TAG) -f deploy/storage-provisioner/Dockerfile .

         .PHONY: push-storage-provisioner-image
         push-storage-provisioner-image: storage-provisioner-image

        ```
        
    * Modify `deploy/addons/addon-manager.yaml `
        ```diff
        @@ -25,7 +25,7 @@ spec:
           hostNetwork: true
           containers:
           - name: kube-addon-manager
        -    image: k8s.gcr.io/kube-addon-manager:v8.6
        +    image: k8s.gcr.io/kube-addon-manager-s390x:v8.6
             env:
             - name: KUBECONFIG
               value: /var/lib/localkube/kubeconfig
        ```
    * Modify `deploy/addons/dashboard/dashboard-dp.yaml`
        ```diff
        @@ -37,7 +37,7 @@ spec:
             spec:
               containers:
               - name: kubernetes-dashboard
        -        image: k8s.gcr.io/kubernetes-dashboard-amd64:v1.8.1
        +        image: k8s.gcr.io/kubernetes-dashboard-s390x:v1.8.1
                 imagePullPolicy: IfNotPresent
                 ports:
                 - containerPort: 9090
        ```
    * modify `deploy/addons/heapster/heapster-rc.yaml`
        ```diff
        @@ -34,7 +34,7 @@ spec:
             spec:
               containers:
               - name: heapster
        -        image: k8s.gcr.io/heapster-amd64:v1.5.0
        +        image: k8s.gcr.io/heapster-s390x:v1.5.0
                 imagePullPolicy: IfNotPresent
                 command:
                 - /heapster
        ```
    * Modify `deploy/addons/kube-dns/kube-dns-controller.yaml`
        ```diff
        @@ -44,7 +44,7 @@ spec:
           optional: true
               containers:
               - name: kubedns
        -        image: k8s.gcr.io/k8s-dns-kube-dns-amd64:1.14.5
        +        image: k8s.gcr.io/k8s-dns-kube-dns-s390x:1.14.5
                 imagePullPolicy: IfNotPresent
                 resources:
                   # TODO: Set memory limits when we've profiled the container for large
        @@ -96,7 +96,7 @@ spec:
                 - name: kube-dns-config
                   mountPath: /kube-dns-config
               - name: dnsmasq
        -        image: k8s.gcr.io/k8s-dns-dnsmasq-nanny-amd64:1.14.5
        +        image: k8s.gcr.io/k8s-dns-dnsmasq-nanny-s390x:1.14.5
                 imagePullPolicy: IfNotPresent
                 livenessProbe:
                   httpGet:
        @@ -135,7 +135,7 @@ spec:
                 - name: kube-dns-config
                   mountPath: /etc/k8s/dns/dnsmasq-nanny
               - name: sidecar
        -        image: k8s.gcr.io/k8s-dns-sidecar-amd64:1.14.5
        +        image: k8s.gcr.io/k8s-dns-sidecar-s390x:1.14.5
                 imagePullPolicy: IfNotPresent
                 livenessProbe:
                   httpGet:
        ```
    * Modify `deploy/addons/storage-provisioner/storage-provisioner.yaml`
        ```diff
        @@ -51,7 +51,7 @@ spec:
           hostNetwork: true
           containers:
           - name: storage-provisioner
        -    image: gcr.io/k8s-minikube/storage-provisioner:v1.8.1
        +    image: gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1
             command: ["/storage-provisioner"]
             imagePullPolicy: IfNotPresent
             volumeMounts:
        ```
    
    * Modify `pkg/minikube/constants/constants.go`
        ```diff
        @@ -131,7 +131,7 @@ func GetProfileFile(profile string) string {
         }

         var LocalkubeDownloadURLPrefix = "https://storage.googleapis.com/minikube/k8sReleases/"
        -var LocalkubeLinuxFilename = "localkube-linux-amd64"
        +var LocalkubeLinuxFilename = "localkube-linux-s390x"

         // DockerAPIVersion is the API version implemented by Docker running in the minikube VM.
         const DockerAPIVersion = "1.23"
        @@ -185,7 +185,7 @@ const (
         )

         func GetKubernetesReleaseURL(binaryName, version string) string {
        -       return fmt.Sprintf("https://storage.googleapis.com/kubernetes-release/release/%s/bin/linux/amd64/%s", version, binaryName)
        +       return fmt.Sprintf("https://storage.googleapis.com/kubernetes-release/release/%s/bin/linux/s390x/%s", version, binaryName)
         }

         func GetKubernetesReleaseURLSha1(binaryName, version string) string {
        @@ -198,49 +198,49 @@ const FileScheme = "file"

         var LocalkubeCachedImages = []string{
                // Dashboard
        -       "k8s.gcr.io/kubernetes-dashboard-amd64:v1.8.1",
        +       "k8s.gcr.io/kubernetes-dashboard-s390x:v1.8.1",

                // DNS
        -       "k8s.gcr.io/k8s-dns-kube-dns-amd64:1.14.5",
        -       "k8s.gcr.io/k8s-dns-dnsmasq-nanny-amd64:1.14.5",
        -       "k8s.gcr.io/k8s-dns-sidecar-amd64:1.14.5",
        +       "k8s.gcr.io/k8s-dns-kube-dns-s390x:1.14.5",
        +       "k8s.gcr.io/k8s-dns-dnsmasq-nanny-s390x:1.14.5",
        +       "k8s.gcr.io/k8s-dns-sidecar-s390x:1.14.5",

                // Addon Manager
        -       "k8s.gcr.io/kube-addon-manager:v6.5",
        +       "k8s.gcr.io/kube-addon-manager-s390x:v6.5",

                // Pause
        -       "k8s.gcr.io/pause-amd64:3.0",
        +       "k8s.gcr.io/pause-s390x:3.0",

                //Storage Provisioner
        -       "gcr.io/k8s-minikube/storage-provisioner:v1.8.0",
        +       "gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.0",
         }

         func GetKubeadmCachedImages(version string) []string {
                return []string{
                        // Dashboard
        -               "k8s.gcr.io/kubernetes-dashboard-amd64:v1.8.1",
        +               "k8s.gcr.io/kubernetes-dashboard-s390x:v1.8.1",

                        // Addon Manager
        -               "k8s.gcr.io/kube-addon-manager:v6.5",
        +               "k8s.gcr.io/kube-addon-manager-s390x:v6.5",

                        // Pause
        -               "k8s.gcr.io/pause-amd64:3.0",
        +               "k8s.gcr.io/pause-s390x:3.0",

                        // DNS
        -               "k8s.gcr.io/k8s-dns-kube-dns-amd64:1.14.4",
        -               "k8s.gcr.io/k8s-dns-dnsmasq-nanny-amd64:1.14.4",
        -               "k8s.gcr.io/k8s-dns-sidecar-amd64:1.14.4",
        +               "k8s.gcr.io/k8s-dns-kube-dns-s390x:1.14.4",
        +               "k8s.gcr.io/k8s-dns-dnsmasq-nanny-s390x:1.14.4",
        +               "k8s.gcr.io/k8s-dns-sidecar-s390x:1.14.4",

                        // etcd
        -               "k8s.gcr.io/etcd-amd64:3.0.17",
        +               "k8s.gcr.io/etcd-s390x:3.0.17",

        -               "k8s.gcr.io/kube-proxy-amd64:" + version,
        -               "k8s.gcr.io/kube-scheduler-amd64:" + version,
        -               "k8s.gcr.io/kube-controller-manager-amd64:" + version,
        -               "k8s.gcr.io/kube-apiserver-amd64:" + version,
        +               "k8s.gcr.io/kube-proxy-s390x:" + version,
        +               "k8s.gcr.io/kube-scheduler-s390x:" + version,
        +               "k8s.gcr.io/kube-controller-manager-s390x:" + version,
        +               "k8s.gcr.io/kube-apiserver-s390x:" + version,

                        //Storage Provisioner
        -               "gcr.io/k8s-minikube/storage-provisioner:v1.8.0",
        +               "gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.0",
                }
         }
        ```
    * Modify `deploy/storage-provisioner/Dockerfile`
        ```diff
        @@ -12,6 +12,6 @@
         # See the License for the specific language governing permissions and
         # limitations under the License.

        -FROM scratch
        +FROM s390x/ubuntu:16.04
         COPY out/storage-provisioner storage-provisioner
         CMD ["/storage-provisioner"]
        ```
    * Build the Minikube
        ```shell
        cd $GOPATH/src/k8s.io/minikube
        make out/minikube-linux-s390x
        ```

4. Execute test suite
   ```shell
   cd $GOPATH/src/k8s.io/minikube
   make test
   ```

5. Test Minikube service

    ```shell
    cd $GOPATH/src/k8s.io/minikube
    make storage-provisioner-image
    curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/s390x/kubectl && chmod +x kubectl
    mv kubectl /usr/local/bin
    export MINIKUBE_WANTUPDATENOTIFICATION=false
    export MINIKUBE_WANTREPORTERRORPROMPT=false
    export MINIKUBE_HOME=$HOME
    export CHANGE_MINIKUBE_NONE_USER=true
    mkdir $HOME/.kube || true
    touch $HOME/.kube/config

    export KUBECONFIG=$HOME/.kube/config
    sudo -E ./out/minikube-linux-s390x start --vm-driver=none
    ```

    _**Note:**_
    * _Above command will bring the single kubernetes cluster. The cluster can be viewed using the following command:_
    
    ```shell
    kubectl get pods --all-namespaces
    ```

    
### References:
https://github.com/kubernetes/minikube.git
