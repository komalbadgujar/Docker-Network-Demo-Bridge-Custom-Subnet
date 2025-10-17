# 🐳 Docker Network Demo — Bridge & Custom Subnet
## 📘 Overview

This project demonstrates how Docker networking works using network drivers, focusing on the Bridge driver and a custom subnet network.
By the end, you’ll understand how containers communicate within and across networks, how to inspect their IPs, and how to connect containers to multiple networks.

## 🌐 Docker Network Drivers

Docker provides different network drivers that define how containers communicate with each other and with the outside world.

## 🧱 What is a Bridge Network?

The Bridge network is the default network driver used by Docker.
When you run a container without specifying any network, it automatically connects to the default bridge network.

### 🔹 Key Points:

Bridge network is private to the host — containers on the same host can communicate using IP addresses.

Containers can reach the internet through NAT (Network Address Translation).

You can create your own bridge networks with custom subnets and names for better control.

Containers on the same user-defined bridge can communicate using container names instead of IP addresses.

## ⚙️ Steps to Reproduce

## Step.1️⃣ Check existing Docker networks

```bash
docker network ls
```
You’ll see:
```bash
NETWORK ID     NAME      DRIVER    SCOPE
xxxxxxxxxxxx   bridge    bridge    local
xxxxxxxxxxxx   host      host      local
xxxxxxxxxxxx   none      null      local
```

## Step.2️⃣ Create a custom bridge network with subnet
```bash
docker network create --subnet 10.0.0.0/16 --driver bridge net-1
```

✅ Explanation:

- --driver bridge → uses bridge driver

- --subnet 10.0.0.0/16 → assigns IP range

- net-1 → your network name

- Inspect the network:

- docker network inspect net-1

## Step.3️⃣ Run two containers
```bash
# Container 1 in default bridge
docker run -d --name c1 nginx

# Container 2 in custom network (net-1)
docker run -d --network net-1 --name c2 nginx
```
## Step.4️⃣ Access container shell and install ping
```bash
docker exec -it c1 /bin/bash
apt update
apt install iputils-ping -y
ping localhost
exit
```
## Step.5️⃣ Connect c2 to default bridge network
```bash
docker network connect bridge c2
```

Now c2 belongs to two networks:

- Default bridge

- Custom net-1

## Step.6️⃣ Inspect container networks
```bash
docker inspect c1
docker inspect c2
```

➡️ You’ll see that c2 now has two IP addresses — one from each network.

## Step.7️⃣ Test container connectivity

Find the IP of c2 (for example 172.17.0.3) and ping it from c1:
```bash
docker exec -it c1 ping 172.17.0.3
```

If successful → containers are communicating over the bridge network 🎯


## 🧰 Tools Used

- Docker Engine

- Nginx Container

- iputils-ping for network testing

## 🚀 Outcome

By the end of this project, you’ll understand:

- How Docker network drivers work

- The purpose of the Bridge driver

- How to create and manage custom bridge networks

- How to connect containers to multiple networks

- How to inspect IP assignments and test connectivity