# Persistence Layer

All library state is stored locally using Room. The entry point is `MeshNetworkDb` (`mesh/src/main/java/no/nordicsemi/android/mesh/MeshNetworkDb.java`), which defines the schema and provides DAO access. This document explains how it works and how you can extend or replace it.

## Database schema

`@Database` entities:

| Entity | Table | Purpose |
|--------|-------|---------|
| `MeshNetwork` | `mesh_network` | Holds global properties (UUID, name, IV Index, network exclusions). |
| `NetworkKey` | `net_keys` | Stores NetKeys per network. |
| `ApplicationKey` | `app_keys` | Stores AppKeys per network. |
| `Provisioner` | `provisioner` | Tracks provisioner ranges, TTL, last-selected flag. |
| `ProvisionedMeshNode` | `nodes` | Each node with elements, bindings, features, sequence numbers. |
| `Group` | `groups` | Multicast destinations with label UUIDs. |
| `Scene` | `scenes` | Scene numbers and names. |

All classes live in `mesh/src/main/java/no/nordicsemi/android/mesh` or `mesh/src/main/java/no/nordicsemi/android/mesh/data` and are annotated with `@Entity`. Complex fields such as element maps, key lists, or sensor data use the type converters defined in `MeshTypeConverters`.

## DAOs

Located under `mesh/src/main/java/no/nordicsemi/android/mesh/data/`:

- `MeshNetworkDao` – load/insert/update/delete networks.
- `NetworkKeyDao`, `NetworkKeysDao` – manage NetKey rows and aggregated views.
- `ApplicationKeyDao`, `ApplicationKeysDao` – same for AppKeys.
- `ProvisionerDao`, `ProvisionersDao` – individual provisioners vs list queries.
- `ProvisionedMeshNodeDao`, `ProvisionedMeshNodesDao` – nodes and their related element/model data.
- `GroupDao`, `GroupsDao`, `SceneDao`, `ScenesDao` – multicast entities.

Each DAO is intentionally split into a single-entity and collection version so that `MeshNetworkDb` can perform batched inserts/updates.

## Lifecycle

1. **Initialization** – `MeshManagerApi` calls `MeshNetworkDb.getDatabase(context)` once. The singleton attaches migrations 1–12 and registers an `ExecutorService` with four threads.
2. **Loading** – `MeshNetworkDb.loadNetwork(...)` runs on a background thread. It fetches the last selected network and populates its collections via the DAOs. When done it triggers `LoadNetworkCallbacks.onNetworkLoadedFromDb(meshNetwork)`.
3. **Inserting** – `insertNetwork(...)` inserts the network entity plus all related lists in a single async task. Called when creating a new network or importing JSON.
4. **Updating** – `update(meshNetworkDao, meshNetwork)` writes deltas such as new timestamps, IV Index, and exclusions whenever the in-memory model marks itself dirty (`MeshNetwork.notifyNetworkUpdated()`).
5. **Deleting** – `delete(meshNetworkDao, network)` cascades down thanks to Room's foreign keys.

## Import/export

The JSON import/export helpers operate on the in-memory `MeshNetwork` and then call `insertNetwork()`/`replaceMeshNetwork()`. Because everything funnels through the Room entities, you automatically get schema validation and foreign-key guarantees.

## Customization tips

- **Observing changes** – Register a `MeshNetworkCallbacks` instance to know when to refresh UI. For deeper insights you can monitor the Room tables directly by exposing the DAOs through your own wrapper.
- **Alternative storage** – If you need to sync the network to a server, export JSON (`MeshManagerApi.exportMeshNetwork()`) and upload it. On restore call `importMeshNetwork(String)` or `importMeshNetwork(Uri)`.
- **Migrations** – When updating the schema (e.g., adding new entities), follow the pattern in `MeshNetworkDb`: define a `Migration` object and register it in `Room.databaseBuilder(...)`.
- **Threading** – All DAO calls happen on the `databaseWriteExecutor`, so they never block the main thread. If you add your own DAO operations, reuse this executor to stay consistent.

## Testing

For unit or instrumentation tests you can instantiate the database in memory (see Room docs) and supply it to a forked `MeshManagerApi`. Since entities and DAOs are all package-private, most teams either:

1. Leverage the public import/export APIs with JSON fixtures, or
2. Use Robolectric/Android instrumentation tests that exercise the library end-to-end.

Understanding how persistence works will help you reason about when UI state changes, why nodes disappear or reappear after restarts, and how to back up or migrate networks safely.
