# GPU Compatibility

N+ GPU Drivers provides two different Turnip builds designed for different hardware configurations and gaming workloads.

## N+ Turnip V10 — Bandwidth

The main performance-oriented build, focused on Snapdragon processors and Adreno GPUs, with particular attention to gaming performance, frame pacing and stability.

## N+ Turnip V10 — Universal

An alternative build designed for broader compatibility across Adreno generations, offering a different optimization strategy while preserving shared improvements.

## Adreno GPU Support

| GPU Series | Bandwidth | Universal |
|---|---|---|
| Adreno 5xx | Unsupported | Unsupported |
| Adreno 6xx | Experimental | Experimental |
| Adreno 7xx | Experimental | Experimental |
| Adreno 8xx | Experimental | Experimental |
| Adreno 830v1 | Tested | Tested |

Support depends on the specific GPU model, Android version, kernel and application.

## Mali, Immortalis and Samsung Exynos

Devices equipped with Mali, Immortalis or Samsung Xclipse GPUs require separate Vulkan drivers.

- Mali and Immortalis: PanVK.
- Samsung Xclipse: RADV.

These architectures are part of our broader compatibility goals but are not natively supported by the current Turnip builds.

## Requirements

- Android 10 or newer.
- ARM64 architecture.
- Application supporting custom Vulkan driver installation.
- Compatible Adreno GPU.

## Community Testing

Since I do not have access to every GPU generation, community feedback is essential to expanding compatibility.

Please report your device model, GPU, Android version, selected driver and gaming experience.

Both successful tests and compatibility issues are welcome.

[Submit your feedback](https://github.com/sinxzinho97/N-Plus-GPU-Drivers/issues)

**Developed in Brazil. Improved together with the community. 🇧🇷**COMPATIBILITY.md
