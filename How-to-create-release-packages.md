Build docker image (and pcb2gcode):

`docker build --rm -t pcb:x86_64 -f Dockerfile .`

Start an instance with a shared directory:

`docker run --rm -ti -v $(pwd):/tmp/packages pcb:x86_64`  
`python package.py`  
`cp *.deb $PKG_DIR`  