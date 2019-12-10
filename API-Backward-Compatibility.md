Before version 19.07.01, Eru does not guarantee backward compatibility. After that, Eru will ensure backward compatibility as much as possible, and incompatible APIs change will be specially marked here.

You can [visit](https://github.com/projecteru2/core/blob/master/VERSION) here to check version.

### 19.11.09

no more `GetNodeByName` API, refactor all node APIs.

### 19.11.01

no more `ContainerDeployed` API, refactor all status APIs.

### 19.09.01

#### [RunAndWait](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L33)
#### [ExecuteContainer](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L39)

* Refactor

### 19.07.13

#### [Container](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L152)

* no more ```inspect```
* no more ```verification```
* ```storage``` become id 12

### 19.07.11

#### [ListContainers](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L23)

* ListContainers API now is a streaming API.

### 19.07.10

#### [SetNode](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L14)

* no more ```SetNodeAvailable```

### 19.07.08

#### [ReplaceOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L326)

* no more ```Force```

use [```DeployOptions.IgnoreHook```](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L322) instead

### 19.07.07

#### [Send](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L27)

* ```SendMessage``` rename ```Err``` to ```Error```

### 19.07.05

#### [RemoveNode](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L13)

* Return ```Empty``` now.

### 19.07.01

#### [Pod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L65)

* Pod without ```favor``` now.

#### [AddPodOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L180)

* No need to set ```favor``` when add a pod.

#### [DeployOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L282)

* ```softlimit``` rename to ```soft_limit```
* add ```cpu_bind```

#### [ReallocOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L174)

* ```mem``` rename to ```memory```

#### [PodResource](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L74)

* ```cpu``` rename to ```cpu_percents```
* ```mem``` rename to ```memory_percents```
* ```diff``` rename to ```verifications```
* ```detail``` rename to ```details```