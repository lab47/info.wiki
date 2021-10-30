# vcr.pub

vcr.pub is an OCI registry provided by lab47.

### Features

* Fully compliant OCI registry, works with containerd, podman, docker, etc.
* Credit based pricing
* _SOON:_ Server-side image signing using [cosign](https://docs.sigstore.dev)


### Credit based

vcr.pub charges for access to the registry using a pre-paided credit system, similar to [tarsnap](https://www.tarsnap.com).

Here is how the credits are deducted:

* $0.05 USD per gigabyte transferred, regardless of direction.
* $0.05 USD per gigabyte stored per month.

All actions deduct credit which means that your account will track a balance with 12 or more significant digits. For example, if you had $10 in credit and pushed a 10MB image, your account would then have a balance of $9.99947571200.