# NetPractice

Solutions to the ten levels of NetPractice, a 42 project about IPv4 addressing. Each level shows a small network that does not work, and the goal is to fix the addresses, masks and routes until all hosts can communicate.

Score: **100/100**

## Files

`level1.json` to `level10.json` contain the configuration of each solved level:

- `ifs`: IP address and mask of each network interface
- `routes`: destination and gateway of each route

Only the values that were filled in are stored. Values fixed by the exercise are missing, so the files are easier to read next to the training interface.

## Levels

| Level | Main topic |
|---|---|
| [1](level1.json) | Two hosts connected directly must be in the same network |
| [2](level2.json) | Choosing addresses in small subnets |
| [3](level3.json) | Several hosts on one switch |
| [4](level4.json) | Hosts and a router on the same subnet |
| [5](level5.json) | Default routes through a router |
| [6](level6.json) | Access to the Internet, and the route back |
| [7](level7.json) | Two routers, with an address range split between networks |
| [8](level8.json) | Splitting a `/26` into `/28` subnets |
| [9](level9.json) | Several networks, two routers and specific routes |
| [10](level10.json) | One `/24` divided into subnets of different sizes |

## Method

1. **Find the network of each link.** Interfaces on the same link need the same mask and the same network address.
2. **Pick valid host addresses.** The first address of a subnet identifies the network and the last one is for broadcast, so neither can be given to a host.
3. **Keep subnets separate.** The ranges on a router's different interfaces must not overlap.
4. **Add routes in both directions.** A host needs a gateway in its own subnet, and the reply needs a route back.

| Prefix | Mask | Usable addresses |
|---|---|---|
| `/24` | `255.255.255.0` | 254 |
| `/25` | `255.255.255.128` | 126 |
| `/26` | `255.255.255.192` | 62 |
| `/27` | `255.255.255.224` | 30 |
| `/28` | `255.255.255.240` | 14 |
| `/30` | `255.255.255.252` | 2 |

### Example: level 8

A single route to `131.86.148.0/26` covers three smaller networks:

| Subnet | Range | Used for |
|---|---|---|
| `131.86.148.16/28` | `.16` to `.31` | Host D and router R2 |
| `131.86.148.32/28` | `.32` to `.47` | Host C and router R2 |
| `131.86.148.48/28` | `.48` to `.63` | Link between routers R1 and R2 |
