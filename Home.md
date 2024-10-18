## Welcome to the livepeer_ai_sumseg wiki!

The project is a CLI (command line tool) which utilizes Livepeer SDK and LivePeer AI SDK to upload, playback, get captions, subtitles, summarize a video, get segments from a video along with time lines.

**Note**: 
1. Currently, the tool uses AWS for transcription as Livepeer's audio-to-text AI API does not generate subtitles or summaries. AWS provides both text and subtitle generation, while Hugging Face AI APIs are used for text summarization. Once Livepeer supports subtitle and summary generation, the tool can transition to using Livepeer's AI API.

2. Currently the tool is tested on Linux machine running Manjaro.

### Commands Example

1. Upload an asset from local machine
```

