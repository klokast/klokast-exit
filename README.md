# Klokast exit node

This is a [Klokast](https://github.com/klokast/klokast-box) connector. It
installs `<box>-exit`, a disposable Tailscale exit node on a box. A granted
Tailnet member can send web traffic through the box, so that web sites see the
public IPv4 address of the box.

The VM has no login, SSH server, proxy, stored data or package manager. Only
HTTP, HTTPS and QUIC (UDP 443) pass, and only to public addresses. A client
cannot reach the home network, the router or other Tailnet machines through it.
There is no IPv6 exit.

## Install

You need a free address in the zone `dmz` of the box, declared in the Klokast
Instance as `apps.exit-node.app-vms.exit.<box>.vm-ipv4-address`. Then:

```sh
kk connector add exit-node \
  --repository https://github.com/klokast/klokast-exit \
  --commit COMMIT --key KEY --box BOX
```

`COMMIT` is the full commit ID of a release. `KEY` is the public key of the
maintainer. A development deployment can omit the key. See the
[connector documentation](https://github.com/klokast/klokast-box/blob/main/doc/connectors.md).

## Use

Select **Exit Node → `<box>-exit`** in the Tailscale menu, or:

```sh
tailscale set --exit-node=BOX-exit
curl -4 https://ifconfig.me
tailscale set --exit-node=
```

Keep **Use Tailscale DNS settings** enabled. Name queries then go to the exit
node, which resolves them through the router of the box.

## Files

| File | Purpose |
| --- | --- |
| `platform-resources.yml` | The manifest: the VM, its network flows and its image recipe |
| `vm/exit.nft` | The packet filter and the address translation |
| `vm/exit-start` | Loads the filter, checks it, then enables forwarding |
| `vm/exit-node.openrc` | The service; it starts before the VM has a network |
