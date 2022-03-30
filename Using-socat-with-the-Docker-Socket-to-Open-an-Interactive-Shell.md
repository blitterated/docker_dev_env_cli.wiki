Here's a fun little excersize with `socat` and Docker API's local unix socket. We'll use both to query for some information about images and containers. And then finally we'll open a somewhat dirty bidirectional connection for an interactive shell.

## Setting up the container

Start a new Ubuntu container in daemon mode, and capture its id in a variable.

```sh
docker run -itd --rm ubuntu /bin/bash
```

Make sure to copy the ID of the container that docker run outputs. Here's the one I got.

```
b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd
```

## Connect to the Docker API socket

Connect to the Docker socket with the following `socat` command.

```sh
socat - UNIX-CONNECT:/var/run/docker.sock
```

You won't see any prompt or text. We told `socat` we'd be spoon feeding it input via the TTY's STDIN. We're going to copy and paste in some raw HTTP requests, and let `socat` send them to the Docker API socket.

## List available Docker images

This command is equivalent to `docker images`. Copy and paste it into the terminal. A blank newline will let `socat` know that you're done, and to sent it.

```
GET /v1.41/images/json HTTP/1.1
Host: localhost
Accept: */*
```

The output is binary, so you'll see some odd bits of characters besides the JSON output.

```
HTTP/1.1 200 OK
Api-Version: 1.41
Content-Type: application/json
Date: Wed, 30 Mar 2022 23:29:08 GMT
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.13 (linux)
Transfer-Encoding: chunked

5b0
[{"Containers":-1,"Created":1634344667,"Id":"sha256:ba6acccedd2923aee4c2acc6a23780b14ed4b8a5fa4e14e252a23b846df9b6c1","Labels":null,"ParentId":"","RepoDigests":["ubuntu@sha256:626ffe58f6e7566e00254b638eb7e0f3b11d4da9675088f4781a50ae288f3322"],"RepoTags":["ubuntu:latest"],"SharedSize":-1,"Size":72776513,"VirtualSize":72776513},{"Containers":-1,"Created":1516188999,"Id":"sha256:c81481184b1b001f225769d1482b360b4be18fe7dd53fa93cdbd45d568e905a7","Labels":null,"ParentId":"","RepoDigests":["justincormack/nsenter1@sha256:e876f694a4cb6ff9e6861197ea3680fe2e3c5ab773a1e37ca1f13171f7f5798e"],"RepoTags":["justincormack/nsenter1:latest"],"SharedSize":-1,"Size":100752,"VirtualSize":100752}]

0


```

## Inspect the running container

Next, let's look at the container that was created when we started. This is like running `docker inspect $CID` Copy and paste the text below into the terminal. Make sure to replace the Container ID in the the URL below if you're following along.

```
GET /containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/json HTTP/1.1
Host: localhost
Accept: */*
```

There is a lot of info about this container in the response.

```
HTTP/1.1 200 OK
Api-Version: 1.41
Content-Type: application/json
Date: Wed, 30 Mar 2022 23:36:32 GMT
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.13 (linux)
Transfer-Encoding: chunked

11a9
{"Id":"b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd","Created":"2022-03-30T23:24:27.9600433Z","Path":"/bin/bash","Args":[],"State":{"Status":"running","Running":true,"Paused":false,"Restarting":false,"OOMKilled":false,"Dead":false,"Pid":2764,"ExitCode":0,"Error":"","StartedAt":"2022-03-30T23:24:28.2793041Z","FinishedAt":"0001-01-01T00:00:00Z"},"Image":"sha256:ba6acccedd2923aee4c2acc6a23780b14ed4b8a5fa4e14e252a23b846df9b6c1","ResolvConfPath":"/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/resolv.conf","HostnamePath":"/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/hostname","HostsPath":"/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/hosts","LogPath":"/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd-json.log","Name":"/laughing_leakey","RestartCount":0,"Driver":"overlay2","Platform":"linux","MountLabel":"","ProcessLabel":"","AppArmorProfile":"","ExecIDs":null,"HostConfig":{"Binds":null,"ContainerIDFile":"","LogConfig":{"Type":"json-file","Config":{}},"NetworkMode":"default","PortBindings":{},"RestartPolicy":{"Name":"no","MaximumRetryCount":0},"AutoRemove":true,"VolumeDriver":"","VolumesFrom":null,"CapAdd":null,"CapDrop":null,"CgroupnsMode":"private","Dns":[],"DnsOptions":[],"DnsSearch":[],"ExtraHosts":null,"GroupAdd":null,"IpcMode":"private","Cgroup":"","Links":null,"OomScoreAdj":0,"PidMode":"","Privileged":false,"PublishAllPorts":false,"ReadonlyRootfs":false,"SecurityOpt":null,"UTSMode":"","UsernsMode":"","ShmSize":67108864,"Runtime":"runc","ConsoleSize":[0,0],"Isolation":"","CpuShares":0,"Memory":0,"NanoCpus":0,"CgroupParent":"","BlkioWeight":0,"BlkioWeightDevice":[],"BlkioDeviceReadBps":null,"BlkioDeviceWriteBps":null,"BlkioDeviceReadIOps":null,"BlkioDeviceWriteIOps":null,"CpuPeriod":0,"CpuQuota":0,"CpuRealtimePeriod":0,"CpuRealtimeRuntime":0,"CpusetCpus":"","CpusetMems":"","Devices":[],"DeviceCgroupRules":null,"DeviceRequests":null,"KernelMemory":0,"KernelMemoryTCP":0,"MemoryReservation":0,"MemorySwap":0,"MemorySwappiness":null,"OomKillDisable":null,"PidsLimit":null,"Ulimits":null,"CpuCount":0,"CpuPercent":0,"IOMaximumIOps":0,"IOMaximumBandwidth":0,"MaskedPaths":["/proc/asound","/proc/acpi","/proc/kcore","/proc/keys","/proc/latency_stats","/proc/timer_list","/proc/timer_stats","/proc/sched_debug","/proc/scsi","/sys/firmware"],"ReadonlyPaths":["/proc/bus","/proc/fs","/proc/irq","/proc/sys","/proc/sysrq-trigger"]},"GraphDriver":{"Data":{"LowerDir":"/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3-init/diff:/var/lib/docker/overlay2/a5354de38c066c3ef652551a1a80b4a526c16cb0abc3be5025ae06e13a432996/diff","MergedDir":"/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/merged","UpperDir":"/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/diff","WorkDir":"/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/work"},"Name":"overlay2"},"Mounts":[],"Config":{"Hostname":"b45a32737b11","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"Tty":true,"OpenStdin":true,"StdinOnce":false,"Env":["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"],"Cmd":["/bin/bash"],"Image":"ubuntu","Volumes":null,"WorkingDir":"","Entrypoint":null,"OnBuild":null,"Labels":{}},"NetworkSettings":{"Bridge":"","SandboxID":"ac5e32335a6b7fba241738b6af6e17c2ab2642b4ea84289023d06663afbc228c","HairpinMode":false,"LinkLocalIPv6Address":"","LinkLocalIPv6PrefixLen":0,"Ports":{},"SandboxKey":"/var/run/docker/netns/ac5e32335a6b","SecondaryIPAddresses":null,"SecondaryIPv6Addresses":null,"EndpointID":"38353a78b062e2d7cf3d9e8940646338164224f6c32ffcd741506c146f4e9a15","Gateway":"172.17.0.1","GlobalIPv6Address":"","GlobalIPv6PrefixLen":0,"IPAddress":"172.17.0.3","IPPrefixLen":16,"IPv6Gateway":"","MacAddress":"02:42:ac:11:00:03","Networks":{"bridge":{"IPAMConfig":null,"Links":null,"Aliases":null,"NetworkID":"30c1e7a2410a0125e9cd99a745d6425c3e5805534a5373b04aee14f56ad662a5","EndpointID":"38353a78b062e2d7cf3d9e8940646338164224f6c32ffcd741506c146f4e9a15","Gateway":"172.17.0.1","IPAddress":"172.17.0.3","IPPrefixLen":16,"IPv6Gateway":"","GlobalIPv6Address":"","GlobalIPv6PrefixLen":0,"MacAddress":"02:42:ac:11:00:03","DriverOpts":null}}}}

0

```

It's interesting to look at after it's been beautified.

```json
{
  "Id": "b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd",
  "Created": "2022-03-30T23:24:27.9600433Z",
  "Path": "/bin/bash",
  "Args": [],
  "State": {
    "Status": "running",
    "Running": true,
    "Paused": false,
    "Restarting": false,
    "OOMKilled": false,
    "Dead": false,
    "Pid": 2764,
    "ExitCode": 0,
    "Error": "",
    "StartedAt": "2022-03-30T23:24:28.2793041Z",
    "FinishedAt": "0001-01-01T00:00:00Z"
  },
  "Image": "sha256:ba6acccedd2923aee4c2acc6a23780b14ed4b8a5fa4e14e252a23b846df9b6c1",
  "ResolvConfPath": "/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/resolv.conf",
  "HostnamePath": "/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/hostname",
  "HostsPath": "/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/hosts",
  "LogPath": "/var/lib/docker/containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd-json.log",
  "Name": "/laughing_leakey",
  "RestartCount": 0,
  "Driver": "overlay2",
  "Platform": "linux",
  "MountLabel": "",
  "ProcessLabel": "",
  "AppArmorProfile": "",
  "ExecIDs": null,
  "HostConfig": {
    "Binds": null,
    "ContainerIDFile": "",
    "LogConfig": {
      "Type": "json-file",
      "Config": {}
    },
    "NetworkMode": "default",
    "PortBindings": {},
    "RestartPolicy": {
      "Name": "no",
      "MaximumRetryCount": 0
    },
    "AutoRemove": true,
    "VolumeDriver": "",
    "VolumesFrom": null,
    "CapAdd": null,
    "CapDrop": null,
    "CgroupnsMode": "private",
    "Dns": [],
    "DnsOptions": [],
    "DnsSearch": [],
    "ExtraHosts": null,
    "GroupAdd": null,
    "IpcMode": "private",
    "Cgroup": "",
    "Links": null,
    "OomScoreAdj": 0,
    "PidMode": "",
    "Privileged": false,
    "PublishAllPorts": false,
    "ReadonlyRootfs": false,
    "SecurityOpt": null,
    "UTSMode": "",
    "UsernsMode": "",
    "ShmSize": 67108864,
    "Runtime": "runc",
    "ConsoleSize": [
      0,
      0
    ],
    "Isolation": "",
    "CpuShares": 0,
    "Memory": 0,
    "NanoCpus": 0,
    "CgroupParent": "",
    "BlkioWeight": 0,
    "BlkioWeightDevice": [],
    "BlkioDeviceReadBps": null,
    "BlkioDeviceWriteBps": null,
    "BlkioDeviceReadIOps": null,
    "BlkioDeviceWriteIOps": null,
    "CpuPeriod": 0,
    "CpuQuota": 0,
    "CpuRealtimePeriod": 0,
    "CpuRealtimeRuntime": 0,
    "CpusetCpus": "",
    "CpusetMems": "",
    "Devices": [],
    "DeviceCgroupRules": null,
    "DeviceRequests": null,
    "KernelMemory": 0,
    "KernelMemoryTCP": 0,
    "MemoryReservation": 0,
    "MemorySwap": 0,
    "MemorySwappiness": null,
    "OomKillDisable": null,
    "PidsLimit": null,
    "Ulimits": null,
    "CpuCount": 0,
    "CpuPercent": 0,
    "IOMaximumIOps": 0,
    "IOMaximumBandwidth": 0,
    "MaskedPaths": [
      "/proc/asound",
      "/proc/acpi",
      "/proc/kcore",
      "/proc/keys",
      "/proc/latency_stats",
      "/proc/timer_list",
      "/proc/timer_stats",
      "/proc/sched_debug",
      "/proc/scsi",
      "/sys/firmware"
    ],
    "ReadonlyPaths": [
      "/proc/bus",
      "/proc/fs",
      "/proc/irq",
      "/proc/sys",
      "/proc/sysrq-trigger"
    ]
  },
  "GraphDriver": {
    "Data": {
      "LowerDir": "/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3-init/diff:/var/lib/docker/overlay2/a5354de38c066c3ef652551a1a80b4a526c16cb0abc3be5025ae06e13a432996/diff",
      "MergedDir": "/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/merged",
      "UpperDir": "/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/diff",
      "WorkDir": "/var/lib/docker/overlay2/b09e70a2a08e73cab96201d4b060fc35611a9bf9221aa7240045db531425abd3/work"
    },
    "Name": "overlay2"
  },
  "Mounts": [],
  "Config": {
    "Hostname": "b45a32737b11",
    "Domainname": "",
    "User": "",
    "AttachStdin": false,
    "AttachStdout": false,
    "AttachStderr": false,
    "Tty": true,
    "OpenStdin": true,
    "StdinOnce": false,
    "Env": [
      "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
    ],
    "Cmd": [
      "/bin/bash"
    ],
    "Image": "ubuntu",
    "Volumes": null,
    "WorkingDir": "",
    "Entrypoint": null,
    "OnBuild": null,
    "Labels": {}
  },
  "NetworkSettings": {
    "Bridge": "",
    "SandboxID": "ac5e32335a6b7fba241738b6af6e17c2ab2642b4ea84289023d06663afbc228c",
    "HairpinMode": false,
    "LinkLocalIPv6Address": "",
    "LinkLocalIPv6PrefixLen": 0,
    "Ports": {},
    "SandboxKey": "/var/run/docker/netns/ac5e32335a6b",
    "SecondaryIPAddresses": null,
    "SecondaryIPv6Addresses": null,
    "EndpointID": "38353a78b062e2d7cf3d9e8940646338164224f6c32ffcd741506c146f4e9a15",
    "Gateway": "172.17.0.1",
    "GlobalIPv6Address": "",
    "GlobalIPv6PrefixLen": 0,
    "IPAddress": "172.17.0.3",
    "IPPrefixLen": 16,
    "IPv6Gateway": "",
    "MacAddress": "02:42:ac:11:00:03",
    "Networks": {
      "bridge": {
        "IPAMConfig": null,
        "Links": null,
        "Aliases": null,
        "NetworkID": "30c1e7a2410a0125e9cd99a745d6425c3e5805534a5373b04aee14f56ad662a5",
        "EndpointID": "38353a78b062e2d7cf3d9e8940646338164224f6c32ffcd741506c146f4e9a15",
        "Gateway": "172.17.0.1",
        "IPAddress": "172.17.0.3",
        "IPPrefixLen": 16,
        "IPv6Gateway": "",
        "GlobalIPv6Address": "",
        "GlobalIPv6PrefixLen": 0,
        "MacAddress": "02:42:ac:11:00:03",
        "DriverOpts": null
      }
    }
  }
}
```

## Exec an interactive Bash session

This is equivalent to `docker exec $CID /bin/bash`. It's a two step process where by we create an Exec Instance, and then we run the instance. When we run the instance, the raw HTTP socket gets "upgraded" to a binary socket for reading and writing.

More info on Exec and the two step process [here](https://docs.docker.com/engine/api/v1.41/#tag/Exec)

### Step One: Create the Exec Instance

Copy and paste the following into the terminal. Remember to replace the Container ID. Note that this request is a POST, and that there is a little bit of JSON to help define the Exec Instance. Check the docs linked above for more.

```
POST /containers/b45a32737b113bfeed81fad50408e93f5cbe3950afc90d08a15d5e507d60eefd/exec HTTP/1.1
Host: localhost
Accept: */*
Content-Type: application/json
Content-Length: 157

{"AttachStdin":true,"AttachStdout":true,"AttachStderr":true,"Tty":true,"DetachKeys":"ctrl-p,ctrl-q","Cmd":["bash","-c","export PATH=/command:${PATH}; bash"]}
```

We should receive a response with the ID of the Exec Instance, which we'll need in the next step.

```
4a
{"Id":"f7de10536a0b0036a4f759786c07f7b8e870756ab7c706e969be0b8fd376ee51"}

0

```

### Step Two: Run the Exec Instance

Copy and paste the following. This time make sure to replace the Exec Instance ID in the URL below.

```
POST /exec/f7de10536a0b0036a4f759786c07f7b8e870756ab7c706e969be0b8fd376ee51/start HTTP/1.1
Host: localhost
Accept: */*
Content-Type: application/json
Content-Length: 31

{"Detach": false, "Tty": false}
```

The response should show you a prompt to an interactive Bash session in the container.

```
HTTP/1.1 200 OK
Api-Version: 1.41
Content-Type: application/vnd.docker.raw-stream
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.13 (linux)


^root@b45a32737b11:/#
root@b45a32737b11:/#
```

I'm not sure yet why some things are printed twice. Let's try running `ls` on `/root`. There will be one or two oddball characters in the output since where on a raw binary connection.

```
root@b45a32737b11:/# ls
ls
�bin   dev  home  lib32  libx32  mnt  proc  run   srv  tmp  var
boot  etc  lib   lib64  media   opt  root  sbin  sys  usr
root@b45a32737b11:/#
```

Exit out to close down the connection.

```
root@b45a32737b11:/# exit

exit
exit
λ (master) ~/src/docker-dev-env-cli/wiki:
```

Fun!

