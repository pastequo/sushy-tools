# Container image

Build the image from the repository root so the Dockerfile can install the
current checkout:

```shell
podman build \
  --file build/Dockerfile \
  --tag sushy-tools:secureboot-fix \
  .
```

The image uses `/root/sushy/conf.py` by default. Mount the existing emulator
configuration and libvirt access used by your current deployment when replacing
its image. Set `SUSHY_TOOLS_CONFIG` if the configuration is mounted elsewhere.

For example:

```shell
podman run --rm --network host \
  --env SUSHY_TOOLS_CONFIG=/root/sushy/conf.py \
  --volume /path/to/conf.py:/root/sushy/conf.py:ro \
  --volume /var/run/libvirt/libvirt-sock:/var/run/libvirt/libvirt-sock \
  sushy-tools:secureboot-fix
```
