# Installation

1. `git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui`
2. `cd stable-diffusion-webui`
3. rename copied files to `nai.*`, like:
4. `./webui.sh`



# FAQ:

Q: `RuntimeError: "LayerNormKernelImpl" not implemented for 'Half'`\
A: Edit `webui-user.sh`, uncomment and add to `COMMANDLINE_ARGS`, like:
`export COMMANDLINE_ARGS="--precision full --no-half"`

Q: `AssertionError: Torch is not able to use GPU; add --skip-torch-cuda-test to COMMANDLINE_ARGS variable to disable this check`\
A: `export COMMANDLINE_ARGS="--skip-torch-cuda-test"`

Q: Fail for 6Gb Nvidia videocard \
A: `export COMMANDLINE_ARGS="--medvram"`

Q: How to run as server \
A: `export COMMANDLINE_ARGS="--listen --enable-insecure-extension-access"`

Q: Huge memory leaks \
A: Install `tcmalloc`.  for ubuntu - `apt install libtcmalloc-minimal4`. See https://github.com/AUTOMATIC1111/stable-diffusion-webui/discussions/6722

https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings