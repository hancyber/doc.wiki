## Kubernetes ( *about "Creating a single master cluster with kubeadm"* ) 
###### based on *ubuntu 16.04*
###### https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/
-------------------------------------------------------

1. **Installing**

    > root user
    ```console
    $ apt update
    $ apt install -y apt-transport-https
    $ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
    $ cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
    > deb http://apt.kubernetes.io/ kubernetes-xenial main
    > EOF
    $ apt update
    $ apt install -y kubelet kubeadm kubectl
    ```

2. **Initializing master**

    > root user
    ```
    $ swapoff -a
    $ kubeadm init --apiserver-advertise-address <ip-address> --apiserver-cert-extra-sans <ip-address> --pod-network-cidr=10.244.0.0/16 --ignore-preflight-errors all
    ```

    > non-root user
    ```console
    $ mkdir -p $HOME/.kube
    $ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    $ sudo chown $(id -u):$(id -g) $HOME/.kube/config
    ```

3. **Installing a pod network add-on ( *Flannel* )**

    ```console
    $ sysctl net.bridge.bridge-nf-call-iptables
    $ net.bridge.bridge-nf-call-iptables = 1
    $ kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
    ```

3. **Joining nodes**

    > root user
    ```console
    $ kubeadm join <master-ip>:<master-port> --token <token> --discovery-token-ca-cert-hash sha256:<hash> --ignore-preflight-errors all
    ```

--------------------------------------------------------------------------------

* **master: 1-2-3**
* **node: 1-4**