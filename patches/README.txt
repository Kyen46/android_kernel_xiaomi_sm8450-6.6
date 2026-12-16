Mayfly source patch bundle
Created: 2026-12-17

Patch order / targets
- 01-kernel-local-commit.patch: kernel/xiaomi/sm8450, local commit based on eff4b40407a1b6f1b1ab84554cbb540bcb495175
- 02-kernel-working-tree.patch: apply after 01 to kernel/xiaomi/sm8450
- 03-mayfly-vendor.patch: vendor/xiaomi/mayfly at 9a1d5d4b9d03366c927b258e3644125c4096728d
- 04-boot-diagnostic-sources.patch: adds the editable stage10 diagnostic source and v27-v29 pack scripts under out/mayfly-bootdiag/stage10-image

Kernel Git state
- HEAD before bundle: 56a61efcb0fd7615dda462762142a3266ec53a74
- configured upstream: 490755fcc6ccddb2fe73e66d3d76af0eda226372
- KernelSU checkout: https://github.com/SukiSU-Ultra/SukiSU-Ultra at df84920b20a925fd1135530f6e403361ad494d7b; it is a separate, clean nested Git checkout and is not copied into the patches. The kernel patch adds the drivers/kernelsu symlink. Preserve/fetch that exact checkout for a complete rebuild.

Excluded on purpose
- Generated images, object files, logs, 5.2 GB diagnostic build directory contents beyond the editable sources listed above.
- vendor/xiaomi/mayfly/*.bak backup files.
- kernel/xiaomi/sm8450-modules/techpack/audio/include is an empty untracked directory.

No remote push was performed.
