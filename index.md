# Directory Index

## Files

- **[CHANGELOG.md](./CHANGELOG.md)** - Links to version-specific changelogs
- **[commitlint.config.ts](./commitlint.config.ts)** - Conventional commits linting configuration
- **[go.mod](./go.mod)** - Go module definition and dependencies
- **[go.sum](./go.sum)** - Go module dependency checksums
- **[Makefile](./Makefile)** - Build, test, and code generation targets
- **[README.md](./README.md)** - Project overview, features, and usage guide
- **[VERSION](./VERSION)** - Current project version (1.1.0-dev)

## Subdirectories

### api/

OpenAPI-generated Slurm REST API client code, organized by API version.

- **[api/.template/api.go.tpl](./api/.template/api.go.tpl)** - Template for API package generation
- **[api/.template/oapi-codegen-config.yaml.tpl](./api/.template/oapi-codegen-config.yaml.tpl)** - Template for oapi-codegen configuration
- **[api/v0041/api.go](./api/v0041/api.go)** - Go generate directive for v0041 API
- **[api/v0041/oapi-codegen-config.yaml](./api/v0041/oapi-codegen-config.yaml)** - oapi-codegen config for v0041
- **[api/v0041/slurm-openapi.gen.json](./api/v0041/slurm-openapi.gen.json)** - OpenAPI spec for Slurm v0.0.41
- **[api/v0041/slurm.gen.go](./api/v0041/slurm.gen.go)** - Generated Go client for v0041
- **[api/v0042/api.go](./api/v0042/api.go)** - Go generate directive for v0042 API
- **[api/v0042/oapi-codegen-config.yaml](./api/v0042/oapi-codegen-config.yaml)** - oapi-codegen config for v0042
- **[api/v0042/slurm-openapi.gen.json](./api/v0042/slurm-openapi.gen.json)** - OpenAPI spec for Slurm v0.0.42
- **[api/v0042/slurm.gen.go](./api/v0042/slurm.gen.go)** - Generated Go client for v0042
- **[api/v0043/api.go](./api/v0043/api.go)** - Go generate directive for v0043 API
- **[api/v0043/oapi-codegen-config.yaml](./api/v0043/oapi-codegen-config.yaml)** - oapi-codegen config for v0043
- **[api/v0043/slurm-openapi.gen.json](./api/v0043/slurm-openapi.gen.json)** - OpenAPI spec for Slurm v0.0.43
- **[api/v0043/slurm.gen.go](./api/v0043/slurm.gen.go)** - Generated Go client for v0043
- **[api/v0044/api.go](./api/v0044/api.go)** - Go generate directive for v0044 API
- **[api/v0044/oapi-codegen-config.yaml](./api/v0044/oapi-codegen-config.yaml)** - oapi-codegen config for v0044
- **[api/v0044/slurm-openapi.gen.json](./api/v0044/slurm-openapi.gen.json)** - OpenAPI spec for Slurm v0.0.44
- **[api/v0044/slurm.gen.go](./api/v0044/slurm.gen.go)** - Generated Go client for v0044

### CHANGELOG/

Version-specific changelogs documenting notable changes.

- **[CHANGELOG-0.1.md](./CHANGELOG/CHANGELOG-0.1.md)** - Changelog for v0.1.x releases
- **[CHANGELOG-0.2.md](./CHANGELOG/CHANGELOG-0.2.md)** - Changelog for v0.2.x releases
- **[CHANGELOG-0.3.md](./CHANGELOG/CHANGELOG-0.3.md)** - Changelog for v0.3.x releases
- **[CHANGELOG-0.4.md](./CHANGELOG/CHANGELOG-0.4.md)** - Changelog for v0.4.x releases
- **[CHANGELOG-1.0.md](./CHANGELOG/CHANGELOG-1.0.md)** - Changelog for v1.0.x releases

### docs/

Project documentation and design references.

- **[slurm-client.md](./docs/slurm-client.md)** - Client library design and sequence diagrams
- **[slurm.md](./docs/slurm.md)** - Slurm architecture overview

### hack/

Development and build helper files.

- **[boilerplate.go.txt](./hack/boilerplate.go.txt)** - SPDX license header boilerplate for Go files
- **[etc/slurm/slurm.conf](./hack/etc/slurm/slurm.conf)** - Sample Slurm config for OpenAPI spec generation

### LICENSES/

Project license files.

- **[Apache-2.0.txt](./LICENSES/Apache-2.0.txt)** - Apache License 2.0 full text

### pkg/

Core library packages for the Slurm client.

#### pkg/client/

- **[client.go](./pkg/client/client.go)** - Multi-version Slurm REST API client
- **[informer.go](./pkg/client/informer.go)** - Cache-based informer for watching Slurm objects
- **[options.go](./pkg/client/options.go)** - Client configuration options and defaults

#### pkg/client/api/v0041/

- **[controllerPing.go](./pkg/client/api/v0041/controllerPing.go)** - Controller ping operations for v0041
- **[jobInfo.go](./pkg/client/api/v0041/jobInfo.go)** - Job info CRUD operations for v0041
- **[node.go](./pkg/client/api/v0041/node.go)** - Node CRUD operations for v0041
- **[partitionInfo.go](./pkg/client/api/v0041/partitionInfo.go)** - Partition info operations for v0041
- **[reconfigure.go](./pkg/client/api/v0041/reconfigure.go)** - Reconfigure operations for v0041
- **[stats.go](./pkg/client/api/v0041/stats.go)** - Statistics operations for v0041
- **[v0041.go](./pkg/client/api/v0041/v0041.go)** - Client interface definition for v0041

#### pkg/client/api/v0041/fake/

- **[client.go](./pkg/client/api/v0041/fake/client.go)** - Fake client for v0041 testing

#### pkg/client/api/v0041/interceptor/

- **[interceptor.go](./pkg/client/api/v0041/interceptor/interceptor.go)** - Request interceptor for v0041

#### pkg/client/api/v0042/

- **[controllerPing.go](./pkg/client/api/v0042/controllerPing.go)** - Controller ping operations for v0042
- **[jobInfo.go](./pkg/client/api/v0042/jobInfo.go)** - Job info CRUD operations for v0042
- **[node.go](./pkg/client/api/v0042/node.go)** - Node CRUD operations for v0042
- **[partitionInfo.go](./pkg/client/api/v0042/partitionInfo.go)** - Partition info operations for v0042
- **[reconfigure.go](./pkg/client/api/v0042/reconfigure.go)** - Reconfigure operations for v0042
- **[stats.go](./pkg/client/api/v0042/stats.go)** - Statistics operations for v0042
- **[v0042.go](./pkg/client/api/v0042/v0042.go)** - Client interface definition for v0042

#### pkg/client/api/v0042/fake/

- **[client.go](./pkg/client/api/v0042/fake/client.go)** - Fake client for v0042 testing

#### pkg/client/api/v0042/interceptor/

- **[interceptor.go](./pkg/client/api/v0042/interceptor/interceptor.go)** - Request interceptor for v0042

#### pkg/client/api/v0043/

- **[controllerPing.go](./pkg/client/api/v0043/controllerPing.go)** - Controller ping operations for v0043
- **[jobInfo.go](./pkg/client/api/v0043/jobInfo.go)** - Job info CRUD operations for v0043
- **[node.go](./pkg/client/api/v0043/node.go)** - Node CRUD operations for v0043
- **[partitionInfo.go](./pkg/client/api/v0043/partitionInfo.go)** - Partition info operations for v0043
- **[reconfigure.go](./pkg/client/api/v0043/reconfigure.go)** - Reconfigure operations for v0043
- **[stats.go](./pkg/client/api/v0043/stats.go)** - Statistics operations for v0043
- **[v0043.go](./pkg/client/api/v0043/v0043.go)** - Client interface definition for v0043

#### pkg/client/api/v0043/fake/

- **[client.go](./pkg/client/api/v0043/fake/client.go)** - Fake client for v0043 testing

#### pkg/client/api/v0043/interceptor/

- **[interceptor.go](./pkg/client/api/v0043/interceptor/interceptor.go)** - Request interceptor for v0043

#### pkg/client/api/v0044/

- **[controllerPing.go](./pkg/client/api/v0044/controllerPing.go)** - Controller ping operations for v0044
- **[jobInfo.go](./pkg/client/api/v0044/jobInfo.go)** - Job info CRUD operations for v0044
- **[node.go](./pkg/client/api/v0044/node.go)** - Node CRUD operations for v0044
- **[nodeResourceLayout.go](./pkg/client/api/v0044/nodeResourceLayout.go)** - Node resource layout operations for v0044
- **[partitionInfo.go](./pkg/client/api/v0044/partitionInfo.go)** - Partition info operations for v0044
- **[reconfigure.go](./pkg/client/api/v0044/reconfigure.go)** - Reconfigure operations for v0044
- **[reservation.go](./pkg/client/api/v0044/reservation.go)** - Reservation operations for v0044
- **[stats.go](./pkg/client/api/v0044/stats.go)** - Statistics operations for v0044
- **[v0044.go](./pkg/client/api/v0044/v0044.go)** - Client interface definition for v0044

#### pkg/client/api/v0044/fake/

- **[client.go](./pkg/client/api/v0044/fake/client.go)** - Fake client for v0044 testing

#### pkg/client/api/v0044/interceptor/

- **[interceptor.go](./pkg/client/api/v0044/interceptor/interceptor.go)** - Request interceptor for v0044

#### pkg/object/

- **[object.go](./pkg/object/object.go)** - Core object interface with key, type, and deep copy

#### pkg/types/

Versioned type wrappers implementing the Object interface for Slurm resources (nodes, jobs, partitions, stats, controller ping, reconfigure, reservations, node resource layouts).

#### pkg/utils/

- **[utils.go](./pkg/utils/utils.go)** - JSON remarshal and regex utility functions
