## Welcome to the livepeer_ai_sumseg wiki!

The project is a CLI (command line tool) which utilizes Livepeer SDK and LivePeer AI SDK to upload, playback, get captions, subtitles, summarize a video, get segments from a video along with time lines.

**Note**: 
1. Currently, the tool uses AWS for transcription as Livepeer's audio-to-text AI API does not generate subtitles or summaries. AWS provides both text and subtitle generation, while Hugging Face AI APIs are used for text summarization. Once Livepeer supports subtitle and summary generation, the tool can transition to using Livepeer's AI API.

2. Currently the tool is tested on Linux machine running Manjaro.

### Commands Example

1. Upload an asset from local machine

$bin/lpaisumseg assetupload < Video Path >
```
$bin/lpaisumseg assetupload /tmp/football.mp4
Uploading football.mp4 to livepeer
Asset ID: c4c16611-b523-48b0-b0c1-5e0c17cf0847
Asset Playback: c4c190c2oj4ic1lv
2024/10/18 22:10:24 Asset uploaded successfully.
2024/10/18 22:10:24 IPFS link will be available once processing is complete.
2024/10/18 22:10:24 Storage status is not available yet. Retrying...
2024/10/18 22:10:35 Storage status is not available yet. Retrying...
2024/10/18 22:10:45 Storage status is not available yet. Retrying...
2024/10/18 22:10:56 Storage status is not available yet. Retrying...
024/10/18 22:12:41 Storage status: ready
2024/10/18 22:12:41 Store to IPFS completed!
Asset URL link: https://vod-cdn.lp-playback.studio/raw/jxf4iblf6wlsyor6526t4tcmtmqa/catalyst-vod-com/hls/c4c190c2oj4ic1lv/video/download.mp4
2024/10/18 22:12:42 IPFS Asset URL Link: https://ipfs.io/ipfs/bafybeiggsvwyupqplykjbup7pttyam5sysyquksnqdyuadhrysazv2v7uq
```

2. Get captions (transcribe) from a video. The caption.txt is available in the bin directory.

$bin/lpaisumseg caption < Video URL >


```
bin/lpaisumseg caption https://ipfs.io/ipfs/bafybeiggsvwyupqplykjbup7pttyam5sysyquksnqdyuadhrysazv2v7uq
Content-Length: 1571517 bytes
File uploaded successfully to S3: 
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS

Captions written to bin/caption.txt

```

3. Get subtitles from a video. The subtitles.srt is available in the bin directory.

$bin/lpaisumseg subtitles < Video URL >


```
bin/lpaisumseg caption https://ipfs.io/ipfs/bafybeiggsvwyupqplykjbup7pttyam5sysyquksnqdyuadhrysazv2v7uq
Content-Length: 1571517 bytes
File uploaded successfully to S3: 
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS

Subtitles written to bin/subtitle.txt
```

4. Get summary of a video. The summary.txt is available in the bin directory.

$bin/lpaisumseg summary < Video URL >


```
bin/lpaisumseg caption https://ipfs.io/ipfs/bafybeiggsvwyupqplykjbup7pttyam5sysyquksnqdyuadhrysazv2v7uq
Content-Length: 1571517 bytes
File uploaded successfully to S3: 
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS
Current status : IN_PROGRESS

Summary written to bin/summary.txt
```

4. Text to image using a prompt.

$bin/lpaisumseg texttoimage "prompt"

```
bin/lpaisumseg texttoimage "A man driving the red car with sunset and a dog listening to music"

 Response: https://obj-store.livepeer.cloud/livepeer-cloud-ai-images/b01d1801/e5d80662.png

```

5. Image to video.

$bin/lpaisumseg imagetovideo < Image URL >

```
bin/lpaisumseg imagetovideo https://obj-store.livepeer.cloud/livepeer-cloud-ai-images/3b25ee68/00b17534.png

Response: https://obj-store.livepeer.cloud/livepeer-cloud-ai-images/889498cd/139e5520.mp4

```

