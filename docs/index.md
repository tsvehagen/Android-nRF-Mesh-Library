# Android nRF Mesh Library Documentation

Welcome to the documentation for the Android nRF Mesh Library. This site describes the high-level architecture of the project, how to embed the library in your own apps, and how the public API maps onto Bluetooth Mesh concepts such as provisioning, configuration, publish/subscribe, and model control.

## Why this library exists

The `mesh` module under `mesh/src/main/java/no/nordicsemi/android/mesh` provides all protocol-level functionality required to act as a Bluetooth Mesh provisioner, proxy client, and configuration client. It hides transport segmentation, encryption, key refreshes, and persistence behind the `MeshManagerApi` facade ([MeshManagerApi.java](https://github.com/NordicSemiconductor/Android-nRF-Mesh-Library/blob/main/mesh/src/main/java/no/nordicsemi/android/mesh/MeshManagerApi.java)).

The repository also includes a sample `app/` module that exercises the public API using the Nordic Android BLE Library. Use it as a reference for wiring the manager into your own BLE stack.

## What you will find here

- **Architecture overview** with diagrams of how the provisioning, transport, storage, and model layers interact.
- **How-to guides** that walk through getting started, provisioning devices, and exchanging model messages.
- **API reference** pages that describe key public classes (`MeshManagerApi`, `MeshNetwork`, `ProvisionedMeshNode`, the transport/model layer, etc.) and the data they expose.
- **Persistence notes** that explain how the built-in Room database stores keys, nodes, groups, scenes, and how to customize that behavior.

## Supported Bluetooth Mesh features

The library implements the full Bluetooth Mesh Profile 1.0.1 specification and related device/model/property specifications. Highlights include:

- Provisioning (PB-ADV and PB-GATT) with static, input, and output OOB methods.
- Secure Network beacon parsing, IV Update handling, and Key Refresh phases.
- Proxy filter management and GATT segmentation/reassembly.
- Configuration client opcodes for key, app bind, publication, subscription, relay, proxy, heartbeat, scene, and scheduler management.
- SIG Generic, Lighting, Sensor, Time, Scene, Scheduler, Firmware Update, BLOB Transfer, Mesh Private Beacon, and Vendor models under `mesh/src/main/java/no/nordicsemi/android/mesh/models`.

## How to build this documentation locally

```bash
pip install mkdocs mkdocs-material  # optional theme
mkdocs serve                         # starts http://127.0.0.1:8000
mkdocs build                         # outputs static site into site/
```

> The repo does not add MkDocs as a dependency automatically. Install it once in your development environment to preview or publish the docs.

## Conventions used in the docs

- Java/Kotlin package names reference source paths inside the repository.
- Code listings prefer Kotlin-like pseudocode even when the implementation is Java, because the API is identical in either language.
- Bluetooth Mesh terms (Provisioner, Element, Model, NetKey, AppKey, IV Index, etc.) follow the definitions from the official specifications.

Continue with the [Architecture](architecture.md) section to understand how the moving parts fit together.
