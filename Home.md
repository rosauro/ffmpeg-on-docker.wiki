# Ffmpeg on Docker

## Build Docker Image

`docker build -t ffmpeg .`

## Run ffmpeg command
`docker run -v ruta/absoluta/videos:/data ffmpeg convert.sh input.mp4 output.webm`

## Example of usage in Windows:

_input_ : c:\tmp\input.mp4<br>
_output_: c:\tmp\output.web<br>

`docker run -v c:/tmp:/data ffmpeg mp4_to_webm.sh input.mp4 output.webm`