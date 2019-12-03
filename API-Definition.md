## Core GRPC API definition
<a name="top"></a>

## Table of Contents

- [rpc/gen/core.proto](#rpc/gen/core.proto)
    - [AddNodeOptions](#pb.AddNodeOptions)
    - [AddNodeOptions.LabelsEntry](#pb.AddNodeOptions.LabelsEntry)
    - [AddNodeOptions.NumaEntry](#pb.AddNodeOptions.NumaEntry)
    - [AddNodeOptions.NumaMemoryEntry](#pb.AddNodeOptions.NumaMemoryEntry)
    - [AddPodOptions](#pb.AddPodOptions)
    - [AttachContainerMessage](#pb.AttachContainerMessage)
    - [Build](#pb.Build)
    - [Build.ArgsEntry](#pb.Build.ArgsEntry)
    - [Build.ArtifactsEntry](#pb.Build.ArtifactsEntry)
    - [Build.CacheEntry](#pb.Build.CacheEntry)
    - [Build.EnvsEntry](#pb.Build.EnvsEntry)
    - [Build.LabelsEntry](#pb.Build.LabelsEntry)
    - [BuildImageMessage](#pb.BuildImageMessage)
    - [BuildImageOptions](#pb.BuildImageOptions)
    - [Builds](#pb.Builds)
    - [Builds.BuildsEntry](#pb.Builds.BuildsEntry)
    - [CacheImageMessage](#pb.CacheImageMessage)
    - [CacheImageOptions](#pb.CacheImageOptions)
    - [Container](#pb.Container)
    - [Container.CpuEntry](#pb.Container.CpuEntry)
    - [Container.LabelsEntry](#pb.Container.LabelsEntry)
    - [Container.PublishEntry](#pb.Container.PublishEntry)
    - [ContainerID](#pb.ContainerID)
    - [ContainerIDs](#pb.ContainerIDs)
    - [ContainerStatus](#pb.ContainerStatus)
    - [ContainerStatus.NetworksEntry](#pb.ContainerStatus.NetworksEntry)
    - [ContainerStatusStreamMessage](#pb.ContainerStatusStreamMessage)
    - [ContainerStatusStreamOptions](#pb.ContainerStatusStreamOptions)
    - [ContainerStatusStreamOptions.LabelsEntry](#pb.ContainerStatusStreamOptions.LabelsEntry)
    - [Containers](#pb.Containers)
    - [ContainersStatus](#pb.ContainersStatus)
    - [ControlContainerMessage](#pb.ControlContainerMessage)
    - [ControlContainerOptions](#pb.ControlContainerOptions)
    - [CopyMessage](#pb.CopyMessage)
    - [CopyOptions](#pb.CopyOptions)
    - [CopyOptions.TargetsEntry](#pb.CopyOptions.TargetsEntry)
    - [CopyPaths](#pb.CopyPaths)
    - [CreateContainerMessage](#pb.CreateContainerMessage)
    - [CreateContainerMessage.CpuEntry](#pb.CreateContainerMessage.CpuEntry)
    - [CreateContainerMessage.PublishEntry](#pb.CreateContainerMessage.PublishEntry)
    - [DeployOptions](#pb.DeployOptions)
    - [DeployOptions.DataEntry](#pb.DeployOptions.DataEntry)
    - [DeployOptions.LabelsEntry](#pb.DeployOptions.LabelsEntry)
    - [DeployOptions.NetworksEntry](#pb.DeployOptions.NetworksEntry)
    - [DeployOptions.NodelabelsEntry](#pb.DeployOptions.NodelabelsEntry)
    - [DissociateContainerMessage](#pb.DissociateContainerMessage)
    - [DissociateContainerOptions](#pb.DissociateContainerOptions)
    - [Empty](#pb.Empty)
    - [EntrypointOptions](#pb.EntrypointOptions)
    - [EntrypointOptions.SysctlsEntry](#pb.EntrypointOptions.SysctlsEntry)
    - [ErrorDetail](#pb.ErrorDetail)
    - [ExecuteContainerOptions](#pb.ExecuteContainerOptions)
    - [GetNodeOptions](#pb.GetNodeOptions)
    - [GetPodOptions](#pb.GetPodOptions)
    - [HealthCheckOptions](#pb.HealthCheckOptions)
    - [HookOptions](#pb.HookOptions)
    - [ListContainersOptions](#pb.ListContainersOptions)
    - [ListContainersOptions.LabelsEntry](#pb.ListContainersOptions.LabelsEntry)
    - [ListNetworkOptions](#pb.ListNetworkOptions)
    - [ListNodesOptions](#pb.ListNodesOptions)
    - [LogOptions](#pb.LogOptions)
    - [LogOptions.ConfigEntry](#pb.LogOptions.ConfigEntry)
    - [LogStreamMessage](#pb.LogStreamMessage)
    - [Network](#pb.Network)
    - [Networks](#pb.Networks)
    - [Node](#pb.Node)
    - [Node.CpuEntry](#pb.Node.CpuEntry)
    - [Node.InitCpuEntry](#pb.Node.InitCpuEntry)
    - [Node.LabelsEntry](#pb.Node.LabelsEntry)
    - [Node.NumaEntry](#pb.Node.NumaEntry)
    - [Node.NumaMemoryEntry](#pb.Node.NumaMemoryEntry)
    - [NodeAvailable](#pb.NodeAvailable)
    - [NodeResource](#pb.NodeResource)
    - [Nodes](#pb.Nodes)
    - [Pod](#pb.Pod)
    - [PodResource](#pb.PodResource)
    - [PodResource.CpuPercentsEntry](#pb.PodResource.CpuPercentsEntry)
    - [PodResource.DetailsEntry](#pb.PodResource.DetailsEntry)
    - [PodResource.MemoryPercentsEntry](#pb.PodResource.MemoryPercentsEntry)
    - [PodResource.StoragePercentsEntry](#pb.PodResource.StoragePercentsEntry)
    - [PodResource.VerificationsEntry](#pb.PodResource.VerificationsEntry)
    - [Pods](#pb.Pods)
    - [ReallocOptions](#pb.ReallocOptions)
    - [ReallocResourceMessage](#pb.ReallocResourceMessage)
    - [RemoveContainerMessage](#pb.RemoveContainerMessage)
    - [RemoveContainerOptions](#pb.RemoveContainerOptions)
    - [RemoveImageMessage](#pb.RemoveImageMessage)
    - [RemoveImageOptions](#pb.RemoveImageOptions)
    - [RemoveNodeOptions](#pb.RemoveNodeOptions)
    - [RemovePodOptions](#pb.RemovePodOptions)
    - [ReplaceContainerMessage](#pb.ReplaceContainerMessage)
    - [ReplaceOptions](#pb.ReplaceOptions)
    - [ReplaceOptions.CopyEntry](#pb.ReplaceOptions.CopyEntry)
    - [ReplaceOptions.FilterLabelsEntry](#pb.ReplaceOptions.FilterLabelsEntry)
    - [RunAndWaitOptions](#pb.RunAndWaitOptions)
    - [SendMessage](#pb.SendMessage)
    - [SendOptions](#pb.SendOptions)
    - [SendOptions.DataEntry](#pb.SendOptions.DataEntry)
    - [SetContainersStatusOptions](#pb.SetContainersStatusOptions)
    - [SetNodeOptions](#pb.SetNodeOptions)
    - [SetNodeOptions.DeltaCpuEntry](#pb.SetNodeOptions.DeltaCpuEntry)
    - [SetNodeOptions.DeltaNumaMemoryEntry](#pb.SetNodeOptions.DeltaNumaMemoryEntry)
    - [SetNodeOptions.LabelsEntry](#pb.SetNodeOptions.LabelsEntry)
    - [SetNodeOptions.NumaEntry](#pb.SetNodeOptions.NumaEntry)
  
  
  
    - [CoreRPC](#pb.CoreRPC)
  

- [Scalar Value Types](#scalar-value-types)



<a name="rpc/gen/core.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## rpc/gen/core.proto



<a name="pb.AddNodeOptions"></a>

### AddNodeOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nodename | [string](#string) |  |  |
| endpoint | [string](#string) |  |  |
| podname | [string](#string) |  |  |
| ca | [string](#string) |  |  |
| cert | [string](#string) |  |  |
| key | [string](#string) |  |  |
| cpu | [int32](#int32) |  |  |
| share | [int32](#int32) |  |  |
| memory | [int64](#int64) |  |  |
| labels | [AddNodeOptions.LabelsEntry](#pb.AddNodeOptions.LabelsEntry) | repeated |  |
| numa | [AddNodeOptions.NumaEntry](#pb.AddNodeOptions.NumaEntry) | repeated |  |
| numa_memory | [AddNodeOptions.NumaMemoryEntry](#pb.AddNodeOptions.NumaMemoryEntry) | repeated |  |
| storage | [int64](#int64) |  |  |






<a name="pb.AddNodeOptions.LabelsEntry"></a>

### AddNodeOptions.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.AddNodeOptions.NumaEntry"></a>

### AddNodeOptions.NumaEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.AddNodeOptions.NumaMemoryEntry"></a>

### AddNodeOptions.NumaMemoryEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="pb.AddPodOptions"></a>

### AddPodOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| desc | [string](#string) |  |  |






<a name="pb.AttachContainerMessage"></a>

### AttachContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| container_id | [string](#string) |  |  |
| data | [bytes](#bytes) |  |  |






<a name="pb.Build"></a>

### Build



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| base | [string](#string) |  |  |
| repo | [string](#string) |  |  |
| version | [string](#string) |  |  |
| dir | [string](#string) |  |  |
| submodule | [bool](#bool) |  |  |
| commands | [string](#string) | repeated |  |
| envs | [Build.EnvsEntry](#pb.Build.EnvsEntry) | repeated |  |
| args | [Build.ArgsEntry](#pb.Build.ArgsEntry) | repeated |  |
| labels | [Build.LabelsEntry](#pb.Build.LabelsEntry) | repeated |  |
| artifacts | [Build.ArtifactsEntry](#pb.Build.ArtifactsEntry) | repeated |  |
| cache | [Build.CacheEntry](#pb.Build.CacheEntry) | repeated |  |
| stop_signal | [string](#string) |  |  |






<a name="pb.Build.ArgsEntry"></a>

### Build.ArgsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Build.ArtifactsEntry"></a>

### Build.ArtifactsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Build.CacheEntry"></a>

### Build.CacheEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Build.EnvsEntry"></a>

### Build.EnvsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Build.LabelsEntry"></a>

### Build.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.BuildImageMessage"></a>

### BuildImageMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| status | [string](#string) |  |  |
| progress | [string](#string) |  |  |
| error | [string](#string) |  |  |
| stream | [string](#string) |  |  |
| error_detail | [ErrorDetail](#pb.ErrorDetail) |  |  |






<a name="pb.BuildImageOptions"></a>

### BuildImageOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| user | [string](#string) |  |  |
| uid | [int32](#int32) |  |  |
| tags | [string](#string) | repeated |  |
| builds | [Builds](#pb.Builds) |  |  |
| tar | [bytes](#bytes) |  |  |






<a name="pb.Builds"></a>

### Builds



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| stages | [string](#string) | repeated |  |
| builds | [Builds.BuildsEntry](#pb.Builds.BuildsEntry) | repeated |  |






<a name="pb.Builds.BuildsEntry"></a>

### Builds.BuildsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [Build](#pb.Build) |  |  |






<a name="pb.CacheImageMessage"></a>

### CacheImageMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| image | [string](#string) |  |  |
| success | [bool](#bool) |  |  |
| nodename | [string](#string) |  |  |
| message | [string](#string) |  |  |






<a name="pb.CacheImageOptions"></a>

### CacheImageOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| images | [string](#string) | repeated |  |
| step | [int32](#int32) |  |  |






<a name="pb.Container"></a>

### Container



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| name | [string](#string) |  |  |
| cpu | [Container.CpuEntry](#pb.Container.CpuEntry) | repeated |  |
| quota | [double](#double) |  |  |
| memory | [int64](#int64) |  |  |
| privileged | [bool](#bool) |  |  |
| labels | [Container.LabelsEntry](#pb.Container.LabelsEntry) | repeated |  |
| publish | [Container.PublishEntry](#pb.Container.PublishEntry) | repeated |  |
| image | [string](#string) |  |  |
| storage | [int64](#int64) |  |  |
| status | [ContainerStatus](#pb.ContainerStatus) |  |  |






<a name="pb.Container.CpuEntry"></a>

### Container.CpuEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="pb.Container.LabelsEntry"></a>

### Container.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Container.PublishEntry"></a>

### Container.PublishEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.ContainerID"></a>

### ContainerID



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |






<a name="pb.ContainerIDs"></a>

### ContainerIDs



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |






<a name="pb.ContainerStatus"></a>

### ContainerStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| running | [bool](#bool) |  |  |
| healthy | [bool](#bool) |  |  |
| networks | [ContainerStatus.NetworksEntry](#pb.ContainerStatus.NetworksEntry) | repeated |  |
| extension | [bytes](#bytes) |  |  |
| ttl | [int64](#int64) |  |  |






<a name="pb.ContainerStatus.NetworksEntry"></a>

### ContainerStatus.NetworksEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.ContainerStatusStreamMessage"></a>

### ContainerStatusStreamMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| container | [Container](#pb.Container) |  |  |
| status | [ContainerStatus](#pb.ContainerStatus) |  |  |
| error | [string](#string) |  |  |
| delete | [bool](#bool) |  |  |






<a name="pb.ContainerStatusStreamOptions"></a>

### ContainerStatusStreamOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| appname | [string](#string) |  |  |
| entrypoint | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| labels | [ContainerStatusStreamOptions.LabelsEntry](#pb.ContainerStatusStreamOptions.LabelsEntry) | repeated |  |






<a name="pb.ContainerStatusStreamOptions.LabelsEntry"></a>

### ContainerStatusStreamOptions.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Containers"></a>

### Containers



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| containers | [Container](#pb.Container) | repeated |  |






<a name="pb.ContainersStatus"></a>

### ContainersStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [ContainerStatus](#pb.ContainerStatus) | repeated |  |






<a name="pb.ControlContainerMessage"></a>

### ControlContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| error | [string](#string) |  |  |
| hook | [bytes](#bytes) |  |  |






<a name="pb.ControlContainerOptions"></a>

### ControlContainerOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |
| type | [string](#string) |  |  |
| force | [bool](#bool) |  |  |






<a name="pb.CopyMessage"></a>

### CopyMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| status | [string](#string) |  |  |
| name | [string](#string) |  |  |
| path | [string](#string) |  |  |
| error | [string](#string) |  |  |
| data | [bytes](#bytes) |  |  |






<a name="pb.CopyOptions"></a>

### CopyOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| targets | [CopyOptions.TargetsEntry](#pb.CopyOptions.TargetsEntry) | repeated |  |






<a name="pb.CopyOptions.TargetsEntry"></a>

### CopyOptions.TargetsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [CopyPaths](#pb.CopyPaths) |  |  |






<a name="pb.CopyPaths"></a>

### CopyPaths



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| paths | [string](#string) | repeated |  |






<a name="pb.CreateContainerMessage"></a>

### CreateContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| id | [string](#string) |  |  |
| name | [string](#string) |  |  |
| error | [string](#string) |  |  |
| success | [bool](#bool) |  |  |
| cpu | [CreateContainerMessage.CpuEntry](#pb.CreateContainerMessage.CpuEntry) | repeated |  |
| quota | [double](#double) |  |  |
| memory | [int64](#int64) |  |  |
| publish | [CreateContainerMessage.PublishEntry](#pb.CreateContainerMessage.PublishEntry) | repeated |  |
| hook | [bytes](#bytes) |  |  |
| storage | [int64](#int64) |  |  |






<a name="pb.CreateContainerMessage.CpuEntry"></a>

### CreateContainerMessage.CpuEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="pb.CreateContainerMessage.PublishEntry"></a>

### CreateContainerMessage.PublishEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.DeployOptions"></a>

### DeployOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| entrypoint | [EntrypointOptions](#pb.EntrypointOptions) |  |  |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| image | [string](#string) |  |  |
| extra_args | [string](#string) |  |  |
| cpu_quota | [double](#double) |  |  |
| memory | [int64](#int64) |  |  |
| count | [int32](#int32) |  |  |
| env | [string](#string) | repeated |  |
| dns | [string](#string) | repeated |  |
| extra_hosts | [string](#string) | repeated |  |
| volumes | [string](#string) | repeated |  |
| networks | [DeployOptions.NetworksEntry](#pb.DeployOptions.NetworksEntry) | repeated |  |
| networkmode | [string](#string) |  |  |
| user | [string](#string) |  |  |
| debug | [bool](#bool) |  |  |
| openStdin | [bool](#bool) |  |  |
| labels | [DeployOptions.LabelsEntry](#pb.DeployOptions.LabelsEntry) | repeated |  |
| nodelabels | [DeployOptions.NodelabelsEntry](#pb.DeployOptions.NodelabelsEntry) | repeated |  |
| deploy_method | [string](#string) |  |  |
| data | [DeployOptions.DataEntry](#pb.DeployOptions.DataEntry) | repeated |  |
| soft_limit | [bool](#bool) |  |  |
| nodes_limit | [int32](#int32) |  |  |
| cpu_bind | [bool](#bool) |  |  |
| ignore_hook | [bool](#bool) |  |  |
| after_create | [string](#string) | repeated |  |
| raw_args | [bytes](#bytes) |  |  |
| storage | [int64](#int64) |  |  |






<a name="pb.DeployOptions.DataEntry"></a>

### DeployOptions.DataEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [bytes](#bytes) |  |  |






<a name="pb.DeployOptions.LabelsEntry"></a>

### DeployOptions.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.DeployOptions.NetworksEntry"></a>

### DeployOptions.NetworksEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.DeployOptions.NodelabelsEntry"></a>

### DeployOptions.NodelabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.DissociateContainerMessage"></a>

### DissociateContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| error | [string](#string) |  |  |






<a name="pb.DissociateContainerOptions"></a>

### DissociateContainerOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |






<a name="pb.Empty"></a>

### Empty







<a name="pb.EntrypointOptions"></a>

### EntrypointOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| command | [string](#string) |  |  |
| privileged | [bool](#bool) |  |  |
| dir | [string](#string) |  |  |
| log | [LogOptions](#pb.LogOptions) |  |  |
| publish | [string](#string) | repeated |  |
| healthcheck | [HealthCheckOptions](#pb.HealthCheckOptions) |  |  |
| hook | [HookOptions](#pb.HookOptions) |  |  |
| restart_policy | [string](#string) |  |  |
| sysctls | [EntrypointOptions.SysctlsEntry](#pb.EntrypointOptions.SysctlsEntry) | repeated |  |






<a name="pb.EntrypointOptions.SysctlsEntry"></a>

### EntrypointOptions.SysctlsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.ErrorDetail"></a>

### ErrorDetail



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code | [int64](#int64) |  |  |
| message | [string](#string) |  |  |






<a name="pb.ExecuteContainerOptions"></a>

### ExecuteContainerOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| container_id | [string](#string) |  |  |
| commands | [string](#string) | repeated |  |
| envs | [string](#string) | repeated |  |
| workdir | [string](#string) |  |  |
| open_stdin | [bool](#bool) |  |  |
| repl_cmd | [bytes](#bytes) |  |  |






<a name="pb.GetNodeOptions"></a>

### GetNodeOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |






<a name="pb.GetPodOptions"></a>

### GetPodOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="pb.HealthCheckOptions"></a>

### HealthCheckOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tcp_ports | [string](#string) | repeated |  |
| http_port | [string](#string) |  |  |
| url | [string](#string) |  |  |
| code | [int32](#int32) |  |  |






<a name="pb.HookOptions"></a>

### HookOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| after_start | [string](#string) | repeated |  |
| before_stop | [string](#string) | repeated |  |
| force | [bool](#bool) |  |  |






<a name="pb.ListContainersOptions"></a>

### ListContainersOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| appname | [string](#string) |  |  |
| entrypoint | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| labels | [ListContainersOptions.LabelsEntry](#pb.ListContainersOptions.LabelsEntry) | repeated |  |
| limit | [int64](#int64) |  |  |






<a name="pb.ListContainersOptions.LabelsEntry"></a>

### ListContainersOptions.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.ListNetworkOptions"></a>

### ListNetworkOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| driver | [string](#string) |  |  |






<a name="pb.ListNodesOptions"></a>

### ListNodesOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| all | [bool](#bool) |  |  |






<a name="pb.LogOptions"></a>

### LogOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [string](#string) |  |  |
| config | [LogOptions.ConfigEntry](#pb.LogOptions.ConfigEntry) | repeated |  |






<a name="pb.LogOptions.ConfigEntry"></a>

### LogOptions.ConfigEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.LogStreamMessage"></a>

### LogStreamMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| error | [string](#string) |  |  |
| data | [bytes](#bytes) |  |  |






<a name="pb.Network"></a>

### Network



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| subnets | [string](#string) | repeated |  |






<a name="pb.Networks"></a>

### Networks



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| networks | [Network](#pb.Network) | repeated |  |






<a name="pb.Node"></a>

### Node



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| endpoint | [string](#string) |  |  |
| podname | [string](#string) |  |  |
| cpu | [Node.CpuEntry](#pb.Node.CpuEntry) | repeated |  |
| cpu_used | [double](#double) |  |  |
| memory | [int64](#int64) |  |  |
| memory_used | [int64](#int64) |  |  |
| available | [bool](#bool) |  |  |
| labels | [Node.LabelsEntry](#pb.Node.LabelsEntry) | repeated |  |
| init_memory | [int64](#int64) |  |  |
| init_cpu | [Node.InitCpuEntry](#pb.Node.InitCpuEntry) | repeated |  |
| info | [string](#string) |  |  |
| numa | [Node.NumaEntry](#pb.Node.NumaEntry) | repeated |  |
| numa_memory | [Node.NumaMemoryEntry](#pb.Node.NumaMemoryEntry) | repeated |  |
| storage | [int64](#int64) |  |  |
| storage_used | [int64](#int64) |  |  |
| init_storage | [int64](#int64) |  |  |






<a name="pb.Node.CpuEntry"></a>

### Node.CpuEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="pb.Node.InitCpuEntry"></a>

### Node.InitCpuEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="pb.Node.LabelsEntry"></a>

### Node.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Node.NumaEntry"></a>

### Node.NumaEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.Node.NumaMemoryEntry"></a>

### Node.NumaMemoryEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="pb.NodeAvailable"></a>

### NodeAvailable



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nodename | [string](#string) |  |  |
| podname | [string](#string) |  |  |






<a name="pb.NodeResource"></a>

### NodeResource



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| cpu_percent | [double](#double) |  |  |
| memory_percent | [double](#double) |  |  |
| verification | [bool](#bool) |  |  |
| details | [string](#string) | repeated |  |
| storage_percent | [double](#double) |  |  |






<a name="pb.Nodes"></a>

### Nodes



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nodes | [Node](#pb.Node) | repeated |  |






<a name="pb.Pod"></a>

### Pod
对的, protobuf 就是这样...


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| desc | [string](#string) |  |  |






<a name="pb.PodResource"></a>

### PodResource



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| cpu_percents | [PodResource.CpuPercentsEntry](#pb.PodResource.CpuPercentsEntry) | repeated |  |
| memory_percents | [PodResource.MemoryPercentsEntry](#pb.PodResource.MemoryPercentsEntry) | repeated |  |
| verifications | [PodResource.VerificationsEntry](#pb.PodResource.VerificationsEntry) | repeated |  |
| details | [PodResource.DetailsEntry](#pb.PodResource.DetailsEntry) | repeated |  |
| storage_percents | [PodResource.StoragePercentsEntry](#pb.PodResource.StoragePercentsEntry) | repeated |  |






<a name="pb.PodResource.CpuPercentsEntry"></a>

### PodResource.CpuPercentsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [double](#double) |  |  |






<a name="pb.PodResource.DetailsEntry"></a>

### PodResource.DetailsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.PodResource.MemoryPercentsEntry"></a>

### PodResource.MemoryPercentsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [double](#double) |  |  |






<a name="pb.PodResource.StoragePercentsEntry"></a>

### PodResource.StoragePercentsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [double](#double) |  |  |






<a name="pb.PodResource.VerificationsEntry"></a>

### PodResource.VerificationsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [bool](#bool) |  |  |






<a name="pb.Pods"></a>

### Pods



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pods | [Pod](#pb.Pod) | repeated |  |






<a name="pb.ReallocOptions"></a>

### ReallocOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |
| cpu | [double](#double) |  |  |
| memory | [int64](#int64) |  |  |






<a name="pb.ReallocResourceMessage"></a>

### ReallocResourceMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| success | [bool](#bool) |  |  |






<a name="pb.RemoveContainerMessage"></a>

### RemoveContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| success | [bool](#bool) |  |  |
| hook | [string](#string) |  |  |






<a name="pb.RemoveContainerOptions"></a>

### RemoveContainerOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |
| force | [bool](#bool) |  |  |
| step | [int32](#int32) |  |  |






<a name="pb.RemoveImageMessage"></a>

### RemoveImageMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| image | [string](#string) |  |  |
| success | [bool](#bool) |  |  |
| messages | [string](#string) | repeated |  |






<a name="pb.RemoveImageOptions"></a>

### RemoveImageOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| podname | [string](#string) |  |  |
| nodename | [string](#string) |  |  |
| images | [string](#string) | repeated |  |
| step | [int32](#int32) |  |  |
| prune | [bool](#bool) |  |  |






<a name="pb.RemoveNodeOptions"></a>

### RemoveNodeOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nodename | [string](#string) |  |  |
| podname | [string](#string) |  |  |






<a name="pb.RemovePodOptions"></a>

### RemovePodOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="pb.ReplaceContainerMessage"></a>

### ReplaceContainerMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| create | [CreateContainerMessage](#pb.CreateContainerMessage) |  |  |
| remove | [RemoveContainerMessage](#pb.RemoveContainerMessage) |  |  |
| error | [string](#string) |  |  |






<a name="pb.ReplaceOptions"></a>

### ReplaceOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| deployOpt | [DeployOptions](#pb.DeployOptions) |  |  |
| networkinherit | [bool](#bool) |  |  |
| filter_labels | [ReplaceOptions.FilterLabelsEntry](#pb.ReplaceOptions.FilterLabelsEntry) | repeated |  |
| copy | [ReplaceOptions.CopyEntry](#pb.ReplaceOptions.CopyEntry) | repeated |  |
| ids | [string](#string) | repeated |  |






<a name="pb.ReplaceOptions.CopyEntry"></a>

### ReplaceOptions.CopyEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.ReplaceOptions.FilterLabelsEntry"></a>

### ReplaceOptions.FilterLabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.RunAndWaitOptions"></a>

### RunAndWaitOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| deploy_options | [DeployOptions](#pb.DeployOptions) |  |  |
| cmd | [bytes](#bytes) |  |  |
| async | [bool](#bool) |  |  |
| async_timeout | [int32](#int32) |  |  |






<a name="pb.SendMessage"></a>

### SendMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| path | [string](#string) |  |  |
| error | [string](#string) |  |  |






<a name="pb.SendOptions"></a>

### SendOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ids | [string](#string) | repeated |  |
| data | [SendOptions.DataEntry](#pb.SendOptions.DataEntry) | repeated |  |






<a name="pb.SendOptions.DataEntry"></a>

### SendOptions.DataEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [bytes](#bytes) |  |  |






<a name="pb.SetContainersStatusOptions"></a>

### SetContainersStatusOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| status | [ContainerStatus](#pb.ContainerStatus) | repeated |  |






<a name="pb.SetNodeOptions"></a>

### SetNodeOptions



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| nodename | [string](#string) |  |  |
| podname | [string](#string) |  |  |
| status | [int32](#int32) |  |  |
| delta_cpu | [SetNodeOptions.DeltaCpuEntry](#pb.SetNodeOptions.DeltaCpuEntry) | repeated |  |
| delta_memory | [int64](#int64) |  |  |
| delta_storage | [int64](#int64) |  |  |
| delta_numa_memory | [SetNodeOptions.DeltaNumaMemoryEntry](#pb.SetNodeOptions.DeltaNumaMemoryEntry) | repeated |  |
| numa | [SetNodeOptions.NumaEntry](#pb.SetNodeOptions.NumaEntry) | repeated |  |
| labels | [SetNodeOptions.LabelsEntry](#pb.SetNodeOptions.LabelsEntry) | repeated |  |






<a name="pb.SetNodeOptions.DeltaCpuEntry"></a>

### SetNodeOptions.DeltaCpuEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int32](#int32) |  |  |






<a name="pb.SetNodeOptions.DeltaNumaMemoryEntry"></a>

### SetNodeOptions.DeltaNumaMemoryEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="pb.SetNodeOptions.LabelsEntry"></a>

### SetNodeOptions.LabelsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="pb.SetNodeOptions.NumaEntry"></a>

### SetNodeOptions.NumaEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 


<a name="pb.CoreRPC"></a>

### CoreRPC


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| ListNetworks | [ListNetworkOptions](#pb.ListNetworkOptions) | [Networks](#pb.Networks) |  |
| ListPods | [Empty](#pb.Empty) | [Pods](#pb.Pods) |  |
| AddPod | [AddPodOptions](#pb.AddPodOptions) | [Pod](#pb.Pod) |  |
| RemovePod | [RemovePodOptions](#pb.RemovePodOptions) | [Empty](#pb.Empty) |  |
| GetPod | [GetPodOptions](#pb.GetPodOptions) | [Pod](#pb.Pod) |  |
| GetPodResource | [GetPodOptions](#pb.GetPodOptions) | [PodResource](#pb.PodResource) |  |
| ListPodNodes | [ListNodesOptions](#pb.ListNodesOptions) | [Nodes](#pb.Nodes) |  |
| AddNode | [AddNodeOptions](#pb.AddNodeOptions) | [Node](#pb.Node) |  |
| RemoveNode | [RemoveNodeOptions](#pb.RemoveNodeOptions) | [Empty](#pb.Empty) |  |
| SetNode | [SetNodeOptions](#pb.SetNodeOptions) | [Node](#pb.Node) |  |
| GetNode | [GetNodeOptions](#pb.GetNodeOptions) | [Node](#pb.Node) |  |
| GetNodeResource | [GetNodeOptions](#pb.GetNodeOptions) | [NodeResource](#pb.NodeResource) |  |
| GetNodeByName | [GetNodeOptions](#pb.GetNodeOptions) | [Node](#pb.Node) |  |
| GetContainer | [ContainerID](#pb.ContainerID) | [Container](#pb.Container) |  |
| GetContainers | [ContainerIDs](#pb.ContainerIDs) | [Containers](#pb.Containers) |  |
| ListContainers | [ListContainersOptions](#pb.ListContainersOptions) | [Container](#pb.Container) stream |  |
| ListNodeContainers | [GetNodeOptions](#pb.GetNodeOptions) | [Containers](#pb.Containers) |  |
| GetContainersStatus | [ContainerIDs](#pb.ContainerIDs) | [ContainersStatus](#pb.ContainersStatus) |  |
| SetContainersStatus | [SetContainersStatusOptions](#pb.SetContainersStatusOptions) | [ContainersStatus](#pb.ContainersStatus) |  |
| ContainerStatusStream | [ContainerStatusStreamOptions](#pb.ContainerStatusStreamOptions) | [ContainerStatusStreamMessage](#pb.ContainerStatusStreamMessage) stream |  |
| Copy | [CopyOptions](#pb.CopyOptions) | [CopyMessage](#pb.CopyMessage) stream |  |
| Send | [SendOptions](#pb.SendOptions) | [SendMessage](#pb.SendMessage) stream |  |
| BuildImage | [BuildImageOptions](#pb.BuildImageOptions) | [BuildImageMessage](#pb.BuildImageMessage) stream |  |
| CacheImage | [CacheImageOptions](#pb.CacheImageOptions) | [CacheImageMessage](#pb.CacheImageMessage) stream |  |
| RemoveImage | [RemoveImageOptions](#pb.RemoveImageOptions) | [RemoveImageMessage](#pb.RemoveImageMessage) stream |  |
| CreateContainer | [DeployOptions](#pb.DeployOptions) | [CreateContainerMessage](#pb.CreateContainerMessage) stream |  |
| ReplaceContainer | [ReplaceOptions](#pb.ReplaceOptions) | [ReplaceContainerMessage](#pb.ReplaceContainerMessage) stream |  |
| RemoveContainer | [RemoveContainerOptions](#pb.RemoveContainerOptions) | [RemoveContainerMessage](#pb.RemoveContainerMessage) stream |  |
| DissociateContainer | [DissociateContainerOptions](#pb.DissociateContainerOptions) | [DissociateContainerMessage](#pb.DissociateContainerMessage) stream |  |
| ControlContainer | [ControlContainerOptions](#pb.ControlContainerOptions) | [ControlContainerMessage](#pb.ControlContainerMessage) stream |  |
| ReallocResource | [ReallocOptions](#pb.ReallocOptions) | [ReallocResourceMessage](#pb.ReallocResourceMessage) stream |  |
| LogStream | [ContainerID](#pb.ContainerID) | [LogStreamMessage](#pb.LogStreamMessage) stream |  |
| RunAndWait | [RunAndWaitOptions](#pb.RunAndWaitOptions) stream | [AttachContainerMessage](#pb.AttachContainerMessage) stream |  |
| ExecuteContainer | [ExecuteContainerOptions](#pb.ExecuteContainerOptions) stream | [AttachContainerMessage](#pb.AttachContainerMessage) stream |  |

 



## Scalar Value Types

| .proto Type | Notes | C++ Type | Java Type | Python Type |
| ----------- | ----- | -------- | --------- | ----------- |
| <a name="double" /> double |  | double | double | float |
| <a name="float" /> float |  | float | float | float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long |
| <a name="bool" /> bool |  | bool | boolean | boolean |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str |
