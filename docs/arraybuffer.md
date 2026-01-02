# ArrayBuffer in wgpu4k

## Overview

`ArrayBuffer` is a fundamental data structure in wgpu4k that provides a platform-agnostic way to work with binary data across different platforms. It serves as a bridge between Kotlin code and GPU operations, enabling efficient data transfer and manipulation.

## Platform-Specific Implementations

### Web Platform (JavaScript/WebAssembly)

On web platforms, `ArrayBuffer` is mapped directly to the JavaScript `ArrayBuffer` type:

```kotlin
// Web implementation
val arrayBuffer: ArrayBuffer = ArrayBuffer.of(byteArrayOf(1, 2, 3, 4))
```

### Native Platforms

On native platforms (JVM, Android, iOS, Linux, Windows, macOS), `ArrayBuffer` is implemented using platform-specific mechanisms:

- **JVM/Android**: Uses `java.nio.ByteBuffer`
- **Native (Kotlin/Native)**: Uses raw pointers via C interop
- **iOS/macOS**: Uses Core Foundation buffers

## Core Functionality

### Creating ArrayBuffers

```kotlin
// From byte array
val byteArray = byteArrayOf(1, 2, 3, 4)
val buffer = ArrayBuffer.of(byteArray)

// From other primitive arrays
val floatArray = floatArrayOf(1.0f, 2.0f, 3.0f)
val buffer = ArrayBuffer.of(floatArray)

// Allocate empty buffer
val buffer = ArrayBuffer.allocate(1024) // 1KB buffer
```

### Reading Data

```kotlin
val value: Byte = buffer.getByte(offset)
val value: Int = buffer.getInt(offset)
val value: Float = buffer.getFloat(offset)
// Similar methods for other primitive types
```

### Writing Data

```kotlin
buffer.setByte(offset, value)
buffer.setInt(offset, value)
buffer.setFloat(offset, value)
// Similar methods for other primitive types
```

### Bulk Operations

```kotlin
// Read entire buffer as typed array
val byteArray: ByteArray = buffer.toByteArray()
val floatArray: FloatArray = buffer.toFloatArray()

// Write entire array
buffer.setBytes(offset, byteArray)
buffer.setFloats(offset, floatArray)
```

## Integration with WebGPU

### Buffer Mapping

`ArrayBuffer` is used extensively in WebGPU operations for data transfer:

```kotlin
// Map a GPU buffer to access its contents
val gpuBuffer: GPUBuffer = device.createBuffer(
    GPUBufferDescriptor(
        size = 1024,
        usage = GPUBufferUsage.MAP_READ or GPUBufferUsage.COPY_DST
    )
)

gpuBuffer.mapAsync(GPUMapMode.READ).onSuccess {
    val arrayBuffer: ArrayBuffer = gpuBuffer.getMappedRange()
    // Work with the data
    val data = arrayBuffer.toByteArray()
    
    // Don't forget to unmap when done
    gpuBuffer.unmap()
}
```

### Queue Operations

```kotlin
// Write data to GPU buffer
val data = ArrayBuffer.of(floatArrayOf(1.0f, 2.0f, 3.0f))
queue.writeBuffer(
    buffer = gpuBuffer,
    bufferOffset = 0,
    data = data,
    dataOffset = 0,
    size = data.size
)

// Write texture data
queue.writeTexture(
    destination = textureCopyInfo,
    data = textureDataBuffer,
    dataLayout = bufferLayout,
    size = textureSize
)
```

## Performance Considerations

### Memory Management

- `ArrayBuffer` instances should be reused when possible to minimize memory allocations
- Large buffers should be allocated once and reused
- Be mindful of buffer lifetimes to avoid memory leaks

### Data Transfer

- Minimize the frequency of GPU buffer mapping/unmapping operations
- Transfer data in bulk rather than individual elements
- Use appropriate buffer sizes to avoid frequent reallocations

## Cross-Platform Compatibility

### Type Safety

wgpu4k ensures type safety across platforms:

```kotlin
// This code works the same on all platforms
val buffer = ArrayBuffer.of(intArrayOf(1, 2, 3))
val value: Int = buffer.getInt(4) // Type-safe access
```

### Platform-Specific Optimizations

While the API remains consistent, each platform implementation may use optimized data structures:

- **Web**: Uses JavaScript ArrayBuffer directly
- **JVM**: Uses DirectByteBuffer for better performance
- **Native**: Uses platform-native memory management

## Best Practices

### Buffer Reuse

```kotlin
// Create a buffer pool for reuse
val bufferPool = mutableListOf<ArrayBuffer>()

fun getBuffer(size: ULong): ArrayBuffer {
    return bufferPool.find { it.size >= size } ?: ArrayBuffer.allocate(size)
}

fun releaseBuffer(buffer: ArrayBuffer) {
    bufferPool.add(buffer)
}
```

### Error Handling

```kotlin
try {
    val buffer = ArrayBuffer.of(data)
    // Use buffer
} catch (e: IllegalArgumentException) {
    // Handle invalid data
} catch (e: OutOfMemoryError) {
    // Handle memory allocation failure
}
```

### Memory Alignment

Be aware of memory alignment requirements for different data types:

```kotlin
// Align data properly for GPU access
val alignedSize = (dataSize + 3) and 0xFFFFFFFCu // 4-byte alignment
val buffer = ArrayBuffer.allocate(alignedSize)
```

## Examples from the Codebase

### Basic Usage in Scenes

From the wgpu4k scenes:

```kotlin
// Creating transformation matrix buffer
val transformationMatrix = ArrayBuffer.of(transformationMatrixData)

// Using in render pipeline
queue.writeBuffer(
    buffer = uniformBuffer,
    bufferOffset = 0,
    data = transformationMatrix,
    dataOffset = 0,
    size = transformationMatrix.size
)
```

### Asset Loading

From the AssetManager:

```kotlin
// Convert ArrayBuffer to ByteArray for asset processing
private fun arrayBufferToByteArray(arrayBuffer: ArrayBuffer): ByteArray {
    return arrayBuffer.toByteArray()
}
```

## Reference Documentation

For complete API reference, see:

- [`ArrayBuffer` interface](https://wgpu4k.github.io/wgpu4k-native/api/wgpu4k-native/io.ygdrasil.webgpu/-array-buffer/index.html)
- [WebGPU Specification on Buffer Mapping](https://www.w3.org/TR/webgpu/#buffer-mapping)

## See Also

- [Buffer Management Guide](buffer-management.md)
- [Data Transfer Optimization](performance.md)
- [Cross-Platform Development](cross-platform.md)