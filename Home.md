## Architecture

![](https://i.imgur.com/atXHai3.png)

## Overview with container

![](https://i.imgur.com/gh7hzVO.png)

### how to build OpenSAF Environment?

`GO-CPSV` provides the `Dockerfile`, which contains all tool-chain for running OpenSAF.  

build the docker image:
```shell
$ docker build .
```

get the image id:

```shell
$ docker image ls
```

build the container, which name is `SC-1`：

```
NODE=SC-1 && docker run -t --name \$NODE -h \$NODE -v /home/ianchen0119/sharedfs:/etc/opensaf/sharedfs -i <img>
```

After the container be launched sucessfully, we can interact with the container by using shell.

Moreover, you need to initiate the OpenSAF service in each times you re-start the container:
```sh=
root@SC-1:/home/opensaf# /etc/init.d/opensafd start
Starting OpenSAF Services (Using TCP): * 
```

## API

### `SetStorageProvider()`

```go=
func SetStorageProvider(collName string, db string)
```
- usage:
  - This method will start the storage service that you specified.
  - For example: `SetStorageProvider("ckpt", "cpsv")` is equal to `Start("ckpt")`

### [cpsv only] `Start()`

```go=
func Start(ckptName string, ops ...func(*CkptOps))
```
- usage
  - This method has to be called before calling `Store()` or `Load()`
  - `ckptName` should adhere the format `"safCkpt={YOUR_CKPT_NAME},safApp=safCkptService"`
- functional operations:
  - `SetSectionNum(int)`
  - `SetSectionSize(int)`

### [cpsv only] `Destroy()`

```go=
func Destroy()
```

- usage
  - Before the application exits, the `Destroy()` function should be called to stop the dispatcher goroutine (graceful shutdown).
- This API belongs blocking I/O (Blocking the main goroutine until the dispatcher gets stopped).

### `Store()`

```go=
func Store(sectionId string, data []byte, size int, offset int)
```

- notice
  - please note that: `Store()` is asynchronous operation. when `Store()` has been called, it will returns immediately.

### `Load()`

```go=
func Load(sectionId string, offset uint32, dataSize int) return (readData []byte, err error)
```

### `NonFixedStore()`

```go=
func NonFixedStore(sectionId string, data []byte, size int)
```
- usage
  - `NonFixedStore()` can be used to store the non-fixed-length data into checkpoint, e.g. json, protobuf.
  - After `NonFixedStore()` be invoked, you should calling `NonFixedLoad()` for obtaining the data.

### `NonFixedLoad()`

```go=
func NonFixedLoad(sectionId string) return (readData []byte, err error)
```

### `GetSize()`

```go=
func GetSize(i interface{}) return sizeOfInterface int
```
- usage
  - GO-CPSV allows users to store fixed-length data into Checkpoint, so you can call `GetSize()` to evaluate the size of data that you want to save.