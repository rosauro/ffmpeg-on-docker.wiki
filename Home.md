# Ffmpeg on Docker

## Build Docker Image

`docker build -t ffmpeg .`

## Run ffmpeg command
`docker run -v ruta/absoluta/videos:/data ffmpeg convert.sh input.mp4 output.webm`

## Ejemplo de uso para convertir mp4 en webm usando el script mp4_to_webm.sh:

`docker run -v c:/tmp:/data ffmpeg mp4_to_webm.sh input.mp4 output.webm`