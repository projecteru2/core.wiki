Before version 19.07.01, Eru does not guarantee backward compatibility. After that, Eru will ensure backward compatibility as much as possible, and incompatible APIs change will be specially marked here.

You can [visit](https://github.com/projecteru2/core/blob/master/VERSION) here to check version.

### Compare 19.07.05 - 19.07.01

### [RemoveNode](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L13)

* Return ```Empty``` now.

### Compare 19.07.01 - old versions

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