## Architecture

![](https://i.imgur.com/atXHai3.png)

## Overview with container

![](https://i.imgur.com/KWEUWzM.png)

## API

### `Start()`

```go=
func Start(ckptName string)
```
- usage
  - This method has to be called before calling `Store()` or `Load()`
  - `ckptName` should adhere the format `"safCkpt={YOUR_CKPT_NAME},safApp=safCkptService"`

### `Store()`

```go=
func Store(sectionId string, data []byte, size int, offset int)
```

- note
  - please note that: `Store()` is asynchronous operation. when `Store()` had been called, it will returns immediately.

### `Load()`

```go=
func Load(sectionId string, offset uint32, dataSize int) return readData []byte
```

### `GetSize()`

```go=
func GetSize(i interface{}) return sizeOfInterface int
```
- usage
  - GO-CPSV only allows users to store fixed-length data into Checkpoint, so you can call `GetSize()` to evaluate the size of data that you want to save.