# Elastic Transcoder and MediaConvert

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

> **Status: Amazon Elastic Transcoder is gone.** AWS shut it down on **13 November 2025**, and the current AWS CLI no longer has the command. The replacement is **AWS Elemental MediaConvert**. This page explains the old words for interviews and shows the job in MediaConvert.

## What transcoding is

A phone records one big video file. A slow phone on mobile data, a laptop and a TV need different sizes and formats. **Transcoding** means converting one source into such outputs.

| Word | Meaning |
|---|---|
| **Container** | The file format around the streams: MP4, MOV, TS |
| **Codec** | How picture and sound are compressed: H.264, H.265 (HEVC), AV1; AAC for sound |
| **Bitrate** | Data per second. More = better picture, bigger file |
| **Adaptive bitrate (HLS, DASH)** | The video is cut into small pieces in several qualities; the player changes quality with the network speed |

```
upload.mov ──► S3 (input) ──► transcoding job ──► S3 (output): 1080p.mp4, 720p.mp4, HLS, thumbnails ──► CloudFront ──► viewer
```

## The old service in short

| Elastic Transcoder | Meaning | MediaConvert |
|---|---|---|
| **Pipeline** | A queue that joined input bucket, output bucket and role | **Queue**; buckets are named in each job |
| **Job** | The work for one file | **Job** |
| **Preset** | A ready set of output settings | **Output preset**; also **job templates** for the full job |
| **Notifications** | SNS messages per pipeline | **EventBridge** events |

MediaConvert can do more: HEVC and AV1, HDR, captions, DRM, picture overlays, joining several inputs.

Related services: **MediaLive** is for live streams, MediaConvert is for files. **MediaStore** was shut down in November 2025 too; S3 took its place.

## Hands-on: one MP4 with MediaConvert

**Billable**: per minute of output video, depending on codec, size and quality, plus S3. Use a clip of a few seconds.

**1. A bucket and a small role**

MediaConvert needs a role to read the input and write the output. Only two folders of one bucket:

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333                       # your account id
BUCKET=notes-video-$ACCOUNT
ROLE=notes-mediaconvert-role

aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "mediaconvert.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > access.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::$BUCKET/in/*" },
    { "Effect": "Allow", "Action": "s3:PutObject", "Resource": "arn:aws:s3:::$BUCKET/out/*" }
  ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name $ROLE --policy-name video-bucket --policy-document file://access.json
```

**2. The job**

```bash
cat > job.json <<EOF
{
  "Role": "arn:aws:iam::$ACCOUNT:role/$ROLE",
  "Settings": {
    "Inputs": [
      {
        "FileInput": "s3://$BUCKET/in/clip.mov",
        "AudioSelectors": { "Audio Selector 1": { "DefaultSelection": "DEFAULT" } },
        "VideoSelector": {},
        "TimecodeSource": "ZEROBASED"
      }
    ],
    "OutputGroups": [
      {
        "Name": "MP4",
        "OutputGroupSettings": {
          "Type": "FILE_GROUP_SETTINGS",
          "FileGroupSettings": { "Destination": "s3://$BUCKET/out/" }
        },
        "Outputs": [
          {
            "NameModifier": "-720p",
            "ContainerSettings": { "Container": "MP4" },
            "VideoDescription": {
              "Width": 1280,
              "Height": 720,
              "CodecSettings": {
                "Codec": "H_264",
                "H264Settings": { "RateControlMode": "QVBR", "MaxBitrate": 3000000 }
              }
            },
            "AudioDescriptions": [
              {
                "AudioSourceName": "Audio Selector 1",
                "CodecSettings": {
                  "Codec": "AAC",
                  "AacSettings": { "Bitrate": 96000, "CodingMode": "CODING_MODE_2_0", "SampleRate": 48000 }
                }
              }
            ]
          }
        ]
      }
    ]
  }
}
EOF
```

Upload a short video of your own as `clip.mov`, then start the job:

```bash
# no-run  (needs your video file)
aws s3 cp clip.mov s3://$BUCKET/in/clip.mov
```

```bash
JOB=$(aws mediaconvert create-job --cli-input-json file://job.json --query Job.Id --output text)
```

- **QVBR** keeps the quality constant and uses only as many bits as needed; `MaxBitrate` is the limit.
- More sizes = more objects in `Outputs`. For adaptive streaming use an output group of type `HLS_GROUP_SETTINGS`.
- Nobody writes this JSON from zero. Build the job once in the console, then copy it with **Show job JSON** or save it as a job template.

**3. Watch it**

```bash
aws mediaconvert get-job --id "$JOB" --query 'Job.{status:Status,percent:JobPercentComplete,error:ErrorMessage}'
aws s3 ls s3://$BUCKET/out/
```

The status goes `SUBMITTED` → `PROGRESSING` → `COMPLETE` or `ERROR`. The result is `out/clip-720p.mp4`.

Don't poll in a real app. MediaConvert sends an event to EventBridge when the status changes:

```json
{
  "source": ["aws.mediaconvert"],
  "detail-type": ["MediaConvert Job State Change"],
  "detail": { "status": ["COMPLETE", "ERROR"] }
}
```

A common design: S3 upload → Lambda creates the job → EventBridge rule → Lambda marks the video as ready in the database.

## Or use FFmpeg?

| | MediaConvert | FFmpeg on ECS or Batch |
|---|---|---|
| Servers | None | You build and run the container |
| Price | Per output minute | Compute time; can be cheaper with much volume |
| Licences and special codecs | Included | Your job |

## Clean up

```bash
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws iam delete-role-policy --role-name $ROLE --policy-name video-bucket
aws iam delete-role --role-name $ROLE
rm -f trust.json access.json job.json
```

Finished jobs stay in the list for a time and cost nothing.

---
← [Amazon SWF](05-swf.md) | [Section overview](README.md) · [Quick view](notes.md) | [API Gateway](07-api-gateway.md) →
