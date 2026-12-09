# OpenCV – Working with Video

## 1. What Is a Video?

A **video is a sequence of images displayed rapidly one after another**.

![alt text](../images/batch-of-videos.png)

- Each individual image is called a **frame**.
- When frames are displayed rapidly, our eyes perceive continuous motion.
- This is similar to a flipbook, where multiple drawings create the illusion of movement.

### Useful Websites

- [Video to Images – EZGIF](https://ezgif.com/video-to-jpg/ezgif-8268ff7ce43427ed.mp4.html)
- [Images to Video – FreeToolsKit](https://freetoolskit.dev/image-tools/image-sequence-previewer/)

<br/>

## 2. Frames Per Second (FPS)

### Definition

**FPS (Frames Per Second)** represents the number of frames displayed or captured in one second.

### Example 1: 1 FPS

- One frame is displayed every second.
- A video containing 6 frames takes 6 seconds to play.
- The motion looks slow and discontinuous.

### Example 2: 6 FPS

- Six frames are displayed within one second.
- The motion appears smoother than at 1 FPS.

You can experiment with different frame rates using the [FreeToolsKit Image Sequence Previewer](https://freetoolskit.dev/image-tools/image-sequence-previewer/).

### Key Insight

- Higher FPS generally produces smoother motion.
- Lower FPS produces choppy or discontinuous motion.

### Standard FPS Values

| Frame Rate   | Common Use                   |
| ------------ | ---------------------------- |
| **24 FPS**   | Movies                       |
| **30 FPS**   | Television and online videos |
| **60 FPS**   | Gaming and sports            |
| **120+ FPS** | High-speed video capture     |

### Slow-Motion Concept

Slow motion can be created by recording a video at a high frame rate and playing it back at a lower frame rate.

For example:

- Capture: 1200 FPS
- Playback: 30 FPS
- Result: The recorded action appears significantly slower.

<br/>

## 3. Video Codec

### Definition

A **codec** is an algorithm or technology used to compress and decompress digital video.

The word _codec_ comes from **coder-decoder** (or compressor-decompressor).

### Why Do We Need Codecs?

Videos contain many frames, so uncompressed video files can consume a large amount of storage.

For example, a one-minute video with 1000 × 1000 pixel frames at 30 FPS can require several gigabytes of storage when stored without compression, depending on the pixel format.

A codec helps to:

- Reduce video file size.
- Make video storage more efficient.
- Reduce the amount of data required for transmission.
- Preserve visual quality as much as possible.

### How Does a Video Codec Work?

A codec generally involves two processes:

**1. Encoding**

- Takes raw or uncompressed video.
- Identifies redundant or unnecessary information.
- Compresses the video into a smaller data stream.
- Makes the video easier to store and transmit.

**2. Decoding**

- Reads the compressed video data.
- Reconstructs the video frames.
- Makes the frames available for playback.

### File Format vs. Codec

These two terms are related but have different meanings.

| File Format / Container                                | Codec                                          |
| ------------------------------------------------------ | ---------------------------------------------- |
| Defines how video, audio, and other data are packaged. | Defines how video data is encoded and decoded. |
| Examples: `.mp4`, `.avi`, `.mkv`                       | Examples: H.264, H.265, MPEG-4 Part 2          |

A video container can support different codecs.

### Common Codecs

| Codec            | Characteristics                                                                    |
| ---------------- | ---------------------------------------------------------------------------------- |
| **mp4v**         | MPEG-4 Part 2 video codec; supported by many video tools.                          |
| **H.264**        | Widely used codec offering efficient compression and broad compatibility.          |
| **H.265 (HEVC)** | Generally provides better compression efficiency than H.264 at comparable quality. |

### FourCC

**FourCC** stands for _Four Character Code_.

- It is a four-character identifier used to specify a video codec.
- OpenCV uses FourCC when creating a `VideoWriter` object.

<br/>

## 4. Reading Video in OpenCV

OpenCV provides the `VideoCapture` class to read video files and access their individual frames.

### Step 1: Import OpenCV

```python
import cv2 as cv
```

### Step 2: Load a Video

```python
video = cv.VideoCapture("../data/raw/videos/mountain.mp4")
```

- `VideoCapture()` creates a video capture object.
- The object is used to read frames from the specified video.
- Make sure the video path points to an existing file.

### Step 3: Read Frames

```python
ret, frame = video.read()
```

This method returns two values:

- `ret`: A Boolean value indicating whether a frame was successfully read.
- `frame`: The actual video frame, represented as a NumPy array.

If a frame is successfully read, `ret` is `True`. Otherwise, it is `False`.

<br/>

## 5. Displaying a Video

A video can be displayed by continuously reading and showing its frames.

```python
while True:
    ret, frame = video.read()

    if not ret:
        break

    cv.imshow("Video Frame", frame)
```

### Explanation

1. Read a frame using `video.read()`.
2. Check whether the frame was successfully retrieved.
3. If no frame is available, exit the loop.
4. Otherwise, display the frame using `cv.imshow()`.

The loop continues until the video ends or another exit condition is triggered.

<br/>

## 6. Controlling Video Playback

To control video playback and exit when the user presses a key, use `cv.waitKey()`.

```python
if cv.waitKey(1) & 0xFF == ord('q'):
    break
```

### Explanation

- `cv.waitKey(1)` waits for approximately 1 millisecond and checks for a keyboard event.
- `ord('q')` returns the character code of `q`.
- `& 0xFF` extracts the relevant lower 8 bits of the key code.
- Pressing `q` exits the video playback loop.

### Complete Video Display Example

```python
import cv2 as cv

video = cv.VideoCapture("../data/raw/videos/mountain.mp4")

while True:
    ret, frame = video.read()

    if not ret:
        break

    cv.imshow("Video Frame", frame)

    if cv.waitKey(1) & 0xFF == ord('q'):
        break

video.release()
cv.destroyAllWindows()
```

<br/>

## 7. Releasing Resources

After working with a video, always release the resources.

```python
video.release()
cv.destroyAllWindows()
```

### Explanation

- `video.release()` releases the video capture object.
- `cv.destroyAllWindows()` closes all OpenCV display windows.

**Why is cleanup important?**

- Releases resources associated with the video.
- Prevents unnecessary resource consumption.
- Helps avoid problems when running multiple video-processing operations.

<br/>

## 8. Writing or Saving a Video

OpenCV provides the `VideoWriter` class to create and save video files.

### Step 1: Define the Codec

```python
fourcc = cv.VideoWriter_fourcc(*'mp4v')
```

- `VideoWriter_fourcc()` specifies the codec.
- `mp4v` is the selected codec in this example.
- The `*` operator unpacks the string into individual characters.

### Step 2: Get the Frame Dimensions

```python
width = int(video.get(cv.CAP_PROP_FRAME_WIDTH))
height = int(video.get(cv.CAP_PROP_FRAME_HEIGHT))
```

These properties retrieve the width and height of the input video.

### Step 3: Create the VideoWriter Object

```python
fps = video.get(cv.CAP_PROP_FPS)

out = cv.VideoWriter(
    "../data/processed/output.mp4",
    fourcc,
    fps,
    (width, height)
)
```

The `VideoWriter` constructor accepts:

| Parameter         | Meaning                                 |
| ----------------- | --------------------------------------- |
| Output path       | Location where the video will be saved. |
| `fourcc`          | Codec used for encoding.                |
| `fps`             | Frame rate of the output video.         |
| `(width, height)` | Dimensions of the output frames.        |

**Important:** The frame dimensions must match the dimensions supplied when creating the writer. The output frame rate should also be selected appropriately.

### Step 4: Read and Write Frames

```python
while True:
    ret, frame = video.read()

    if not ret:
        break

    out.write(frame)
```

- Read each frame from the input video.
- Check whether the frame was successfully retrieved.
- Write the frame into the output video using `out.write()`.

### Step 5: Release Resources

```python
out.release()
video.release()
cv.destroyAllWindows()
```

Always release both the input and output video objects after processing.

<br/>

## 9. Important Notes and Common Errors

### Frame Processing Rule

Always check `ret` before accessing or modifying a frame.

**Correct approach:**

```python
ret, frame = video.read()

if not ret:
    break

frame = frame + 20
```

This prevents processing an invalid frame when the video ends or a frame cannot be read.

### Common Errors

| Problem                                          | Possible Cause                                                |
| ------------------------------------------------ | ------------------------------------------------------------- |
| Output video is not saved correctly.             | Incorrect FPS, codec, or unsupported output configuration.    |
| Output video appears corrupted.                  | Incorrect frame dimensions or incompatible encoding settings. |
| Video processing consumes unnecessary resources. | Video objects or display windows were not released.           |
| Frames cannot be read.                           | Incorrect file path, unsupported video, or end of file.       |

<br/>

## 10. Summary

1. A video is a sequence of images called frames.
2. FPS determines how many frames are displayed per second and affects motion smoothness.
3. A codec compresses and decompresses video data.
4. A file format or container packages video and other media data.
5. FourCC identifies the codec used by OpenCV's video writer.
6. `VideoCapture` is used to read videos.
7. `video.read()` retrieves individual frames.
8. `cv.imshow()` displays video frames.
9. `cv.waitKey()` handles keyboard input during playback.
10. `VideoWriter` is used to save video files.
11. Always check `ret` before processing a frame.
12. Always release video resources after completing the operation.

<br/>

## Quick Revision: Important OpenCV Methods

| Method / Property         | Purpose                               |
| ------------------------- | ------------------------------------- |
| `cv.VideoCapture()`       | Opens a video file or capture device. |
| `video.read()`            | Reads the next frame.                 |
| `cv.imshow()`             | Displays an image or video frame.     |
| `cv.waitKey()`            | Waits for keyboard input.             |
| `video.release()`         | Releases the video capture object.    |
| `cv.destroyAllWindows()`  | Closes OpenCV windows.                |
| `cv.VideoWriter_fourcc()` | Creates a FourCC codec identifier.    |
| `cv.VideoWriter()`        | Creates a video writer object.        |
| `video.get()`             | Retrieves video properties.           |
| `out.write()`             | Writes a frame to the output video.   |
| `out.release()`           | Releases the video writer object.     |

**End of Notes – OpenCV: Working with Video**
