Add a new face to ```images/```

Generate the readme
```bash
$ ./generate-readme
```

Rendering and resizing GIFs
```bash
ffmpeg -y -i iseeyou.mp4 -filter:v scale=800:-1 iseeyou.gif
```