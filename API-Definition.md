## Core GRPC API definition

### Pod APIs

#### [AddPod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L7)

* Input: [AddPodOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L185)
* Output: [Pod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L66)

#### [ListPods](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L6)

* Input: None
* Output: [Pods](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L71)

#### [RemovePod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L8)

* Input: [RemovePodOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L190)
* Output: None

#### [GetPod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L9)

* Input: [GetPodOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L194)
* Output: [Pod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L66)

#### [GetPodResource](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L10)

* Input: [GetPodOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L194)
* Output: [PodResource](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L75)

### Node APIs

#### [AddNode](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L12)

* Input: [AddNodeOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L198)
* Output: [Node](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L105)

#### [RemoveNode](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L13)

* Input: [RemoveNodeOptions](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L213)
* Output: [Pod](https://github.com/projecteru2/core/blob/master/rpc/gen/core.proto#L66)