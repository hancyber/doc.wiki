## Kernel Parameters ( *about network / and so on...* ) 
###### based on *ubuntu 18.04*
-------------------------------------------------------

* ### command

    ```console
    $ sysctl -w net.ipv4.tcp_window_scaling="1"
    $ sysctl -w net.core.rmem_default="253952"
    $ sysctl -w net.core.wmem_default="253952"
    $ sysctl -w net.core.rmem_max="16777216"
    $ sysctl -w net.core.wmem_max="16777216"
    $ sysctl -w net.ipv4.tcp_rmem="253952 253952 16777216"
    $ sysctl -w net.ipv4.tcp_wmem="253952 253952 16777216"
    $ sysctl -w net.core.netdev_max_backlog="30000"
    $ sysctl -w net.core.somaxconn="1024"
    $ sysctl -w net.ipv4.tcp_max_syn_backlog="1024"
    $ sysctl -w net.ipv4.ip_local_port_range="1024 65535"
    $ sysctl -w net.ipv4.tcp_max_tw_buckets="1800000"
    $ sysctl -w net.ipv4.tcp_timestamps="1"
    $ sysctl -w net.ipv4.tcp_tw_reuse="1"
    $ sysctl -w vm.max_map_count="262144"
    $ sysctl -w vm.swappiness="0"
    $ ulimit -SHn 65535
    ```

* ### edit file

    \- /etc/sysctl.conf ( application *"sysctl -p"* )
    ```vim
    net.ipv4.tcp_window_scaling=1
    net.core.rmem_default=253952
    net.core.wmem_default=253952
    net.core.rmem_max=16777216
    net.core.wmem_max=16777216
    net.ipv4.tcp_rmem=253952 253952 16777216
    net.ipv4.tcp_wmem=253952 253952 16777216
    net.core.netdev_max_backlog=30000
    net.core.somaxconn=1024
    net.ipv4.tcp_max_syn_backlog=1024
    net.ipv4.ip_local_port_range=1024 65535
    net.ipv4.tcp_max_tw_buckets=1800000
    net.ipv4.tcp_timestamps=1
    net.ipv4.tcp_tw_reuse=1
    vm.max_map_count=262144    #for elasticsearch
    vm.swappiness=0
    ```

    \- /etc/security/limits.conf
    ```vim
    * soft     nproc          65535    
    * hard     nproc          65535   
    * soft     nofile         65535   
    * hard     nofile         65535
    root soft     nproc          65535    
    root hard     nproc          65535   
    root soft     nofile         65535   
    root hard     nofile         65535
    ```

    \- /etc/systemd/system.conf ( alternative *"/etc/security/limits.conf"* )
    ```vim
    DefaultLimitNOFILE=65536
    ```