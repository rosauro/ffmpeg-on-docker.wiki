# Ffmpeg on Docker

## Build Docker Image

`docker build -t ffmpeg .`

## Run ffmpeg command
`docker run -v ruta/absoluta/videos:/data ffmpeg convert.sh input.mp4 output.webm`

## Example of usage in Windows:

input: c:\tmp\input.mp4
output: c:\tmp\output.web
`docker run -v c:/tmp:/data ffmpeg mp4_to_webm.sh input.mp4 output.webm`