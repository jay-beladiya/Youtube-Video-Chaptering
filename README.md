# YouTube Video Chaptering

> **Status: archived.** This project is kept for reference and is not
> actively maintained.

Automatically generating chapters for a YouTube video from its transcript:
fetch the transcript, model the topics of consecutive segments, place a
chapter break where the dominant topic changes, and name each chapter from
its most distinctive terms.

## How it works (`main.ipynb`)

1. Fetch a video's transcript with `youtube-transcript-api` and save the
   timed segments to CSV (one example output is committed:
   `71op1DQ2gyo_transcript.csv`).
2. Explore segment lengths and word counts.
3. Fit NMF topic modelling (10 topics) over the transcript segments.
4. Mark a chapter break wherever the dominant topic changes; merge breaks
   that land less than 60 seconds apart.
5. Name each chapter from the top TF-IDF terms of its text.

## Setup

```bash
pip install -r requirements.txt
export YOUTUBE_API_KEY=...   # your own Google API key, from Google Cloud Console
jupyter notebook main.ipynb
```

The notebook reads the API key from the `YOUTUBE_API_KEY` environment
variable. Never hard-code API keys in notebooks or commit them to git.

## Limitations

Chapter titles from raw TF-IDF terms are rough ("data model learn"-style
labels); topic-change boundaries are a heuristic, not an evaluated
segmentation — chapter quality was never scored against human chapters, and
only one video was run end-to-end. A modern version would use
sentence-embedding similarity for segmentation and a language model for
titles.
