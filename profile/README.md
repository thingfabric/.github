<img src="https://raw.githubusercontent.com/thingfabric/.github/main/profile/logo.svg" alt="ThingFabric logo" width="96" align="right">

# ThingFabric

**Matter in pure Go** — an embeddable library for the device and the controller
side, and the applications built on it. The stack implements the Matter
specification and follows [matter.js](https://github.com/matter-js/matter.js)
as its reference implementation: not a translation of its TypeScript, but its
behaviour, with parity held by tests.

| Repository | Import path | What it is |
| --- | --- | --- |
| [**go-fabric**](https://github.com/thingfabric/go-fabric) | `thingfabric.dev/go-fabric` | The library. Device side: TLV codec, Interaction Model, PASE/CASE, MRP over UDP and TCP, DNS-SD, the cluster servers and the endpoint assembler a bridge needs. Controller side: a full commissioner (BLE, Wi-Fi, Thread network steps) and controller. |
| [go-fabric-ui](https://github.com/thingfabric/go-fabric-ui) | `thingfabric.dev/go-fabric-ui` | One web interface for the daemons built on go-fabric: a Go module with the embedded bundle and a Svelte package ([`@thingfabric/fabric-ui`](https://www.npmjs.com/package/@thingfabric/fabric-ui)). |
| [go-fabric-server](https://github.com/thingfabric/go-fabric-server) | `thingfabric.dev/go-fabric-server` | Controller server and bridge on go-fabric, over a WebSocket/JSON API compatible with Home Assistant's Matter integration. |
| [go-ha2fabric](https://github.com/thingfabric/go-ha2fabric) | `thingfabric.dev/go-ha2fabric` | Home Assistant entities as a bridge for Matter controllers. |

Related, outside this organisation: [go-hamapping](https://github.com/SukramJ/go-hamapping),
the Home Assistant component to Matter cluster mapping that go-ha2fabric
applies.

```sh
go get thingfabric.dev/go-fabric
```

📖 Documentation: **[docs.thingfabric.dev](https://docs.thingfabric.dev/)** ·
🌐 [thingfabric.dev](https://thingfabric.dev/) ·
All repositories are licensed under Apache-2.0.

### Maintainer

ThingFabric is maintained by [@SukramJ](https://github.com/SukramJ), who also
maintains the Homematic integration for Home Assistant:

- [homematicip_local](https://github.com/SukramJ/homematicip_local) — the
  Home Assistant integration for Homematic(IP) via OpenCCU
- [aiohomematic](https://github.com/SukramJ/aiohomematic) — the async Python
  library behind it
- [openccu-loom](https://github.com/SukramJ/openccu-loom) — a Go daemon that
  bridges Homematic to MQTT, REST and, through go-fabric, to Matter

### Not certified

These are independent open-source projects. They are **not certified by the
Connectivity Standards Alliance** and are not projects of the Alliance. Using
them does not make a device, product or service Matter certified or compliant.
"Matter" is a trademark of the Connectivity Standards Alliance.
