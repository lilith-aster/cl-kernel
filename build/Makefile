LLVM 		?= 1
LLVM_IAS	?= 1
export LLVM
export LLVM_IAS

SUBMAKEOPTS	?= -j $(shell expr $(shell nproc) + 4) --load-average $(shell expr $(shell nproc) + 1)

TEST_KCONFIG ?= ./scripts/config \
	--enable UNICODE \
	--enable PCI --enable DRM \
	--module DRM_VALKYRIE_LCD --module NVIDIA_GPU_UNLOCK \
	--enable MEMORY_HOTPLUG --enable MEMORY_HOTREMOVE --enable CGROUP_DMEM \
	--enable ZONE_DEVICE --enable DEVICE_PRIVATE \
	--module ZFS \
	--module AUFS_FS --enable AUFS_BRANCH_MAX_1023 \
	--enable AUFS_HNOTIFY --enable AUFS_HFSNOTIFY \
	--enable EXPORTFS --enable AUFS_EXPORT --enable AUFS_XATTR \
	--enable AUFS_RDU --enable AUFS_DIRREN --enable AUFS_SHWH \
	--module FUSE_FS --enable AUFS_BR_FUSE --module BLK_DEV_LOOP \
	--enable AUFS_FHSM --enable AUFS_BR_RAMFS --disable AUFS_DEBUG \
	--enable RUST --module BCACHEFS_FS --enable BCACHEFS_QUOTA \
	--module NVIDIA --module NVIDIA_MODESET --module NVIDIA_DRM --module NVIDIA_UVM --module NVIDIA_PEERMEM

# Match the Fedora COPR build for the integrated kernel.
TEST_REQUIRED_CONFIG ?= DEBUG_INFO_BTF DEBUG_INFO_BTF_MODULES LTO_CLANG_THIN
TEST_INTEGRATION_KCONFIG = ./scripts/config --enable BPF_SYSCALL \
	--disable DEBUG_INFO_NONE --enable DEBUG_INFO_DWARF5 --disable LTO_NONE \
	$(foreach symbol,$(TEST_REQUIRED_CONFIG),--enable $(symbol))

TEST_MODULES ?= aufs bcachefs gpu_unlock nvidia nvidia-drm nvidia-modeset nvidia-peermem nvidia-uvm valkyrie-lcd zfs

ROOT		:= $(realpath ..)

FOR_START	= rm -rf _$@ && git -C $(ROOT)/source/$@ worktree add --force --detach "$$PWD/_$@" HEAD
FOR_END		= mv _$@ $@
GIT_APPLY	= git -C _$@ apply --rej
MAKE_IN		= make -C _$@
CD_AND		= cd _$@ &&

KVER		= $(shell make -s -C $(ROOT)/source/kernel kernelversion)
KVER_SUB	= $(shell echo $(KVER) | cut -d. -f1,2)
AUFS_PATCH	= $(ROOT)/source/cachy/$(KVER_SUB)/misc/0001-aufs*.patch

.PHONY: default
default: source.tar from-upstream.patch
	rm -f source.tar.zst from-upstream.patch.zst
	zstd -T0 --long --ultra -22 --progress source.tar from-upstream.patch

base:
	rm -rf _$@ && git -C ../source/kernel worktree add --force --detach "$$PWD/_$@" HEAD
	$(MAKE_IN) defconfig
	$(CD_AND) $(TEST_KCONFIG)
	$(MAKE_IN) olddefconfig
	$(MAKE_IN) $(SUBMAKEOPTS)
	$(FOR_END)

nvidia:
	$(FOR_START)
	$(GIT_APPLY) $(ROOT)/files/nvidia/0001-Enable-in-tree-build.patch
	$(FOR_END)

gpu-unlock:
	$(FOR_START)
	$(GIT_APPLY) \
		$(ROOT)/files/gpu-unlock/0001-Add-kernel-builtin.patch
	$(FOR_END)

zfs: base
	$(FOR_START)
	$(CD_AND) sed -i 's/CDDL/GPL/' META # Do some evil thing
	$(CD_AND) sh autogen.sh
	$(CD_AND) ./configure --with-config=kernel --disable-nls --disable-rpath \
        --enable-linux-builtin --enable-linux-experimental --with-linux=../base
	$(CD_AND) find module include -type f -name '.gitignore' -exec rm {} \;
	$(FOR_END)
	
bcachefs:
	$(FOR_START)
	$(if $(wildcard $(ROOT)/files/bcachefs/000*.patch),$(GIT_APPLY) $(ROOT)/files/bcachefs/000*.patch)
	$(FOR_END)

xanmod: base
	$(FOR_START)
	$(CD_AND) rm -rf CONFIGS localversion
	$(CD_AND) GIT_ALTERNATE_OBJECT_DIRECTORIES="$$(git -C ../base rev-parse --path-format=absolute --git-path objects)" \
		git diff $$(git -C ../base rev-parse HEAD) >xanmod-all.diff
	$(FOR_END)

kernel: base xanmod bcachefs zfs nvidia gpu-unlock
	rm -rf _$@ && git -C $(ROOT)/source/kernel worktree add --force --detach "$$PWD/_$@" HEAD
	git -C _$@ apply ../xanmod/xanmod-all.diff
	git -C _$@ apply --exclude=include/linux/fs/super_types.h $(AUFS_PATCH)
	# Linux 7.3.8 inserts struct super_dev just after the AUFS hunk.
	git -C _$@ apply -C2 --include=include/linux/fs/super_types.h $(AUFS_PATCH)
	git -C _$@ apply $(ROOT)/files/cachy/0001-Fixup-aufs-m-missing-symbols.patch
	git -C _$@ apply $(ROOT)/files/kernel/0003-aufs-fix-error-path-initialization.patch
	b4 am -o . -n _kernel-mail 20261028174425.21704-1-ziaowang2007@gmail.com
	git -C _$@ apply ../_kernel-mail.mbx
	git -C _$@ apply $(ROOT)/files/kernel/0002-drm-valkyrie-lcd-fix-ratelimited-warning.patch
	git -C _$@ apply $(ROOT)/files/kernel/0004-drm-valkyrie-lcd-initialize-shadow-plane-state.patch
	rm -f _kernel-mail.mbx _kernel-mail.cover
	cd bcachefs && bash ./scripts/install-to-kernel.sh ../_$@
	cd zfs && ./copy-builtin ../_$@
	cd nvidia && ./copy-builtin ../_$@ ../base
	cd gpu-unlock/kernel && ./copy-builtin ../../_$@
	$(MAKE_IN) mrproper
	git -C _$@ clean -Xdf
	$(MAKE_IN) defconfig
	$(CD_AND) $(TEST_KCONFIG)
	$(CD_AND) $(TEST_INTEGRATION_KCONFIG)
	$(MAKE_IN) olddefconfig
	$(CD_AND) for symbol in $(TEST_REQUIRED_CONFIG); do \
		if ! grep -Fx "CONFIG_$$symbol=y" .config; then \
			echo "Required test option CONFIG_$$symbol was disabled by Kconfig" >&2; exit 1; \
		fi; \
	done
	$(MAKE_IN) $(SUBMAKEOPTS)
	$(CD_AND) for module in $(TEST_MODULES); do \
		if ! find . -name "$$module.ko" -print -quit | grep -q .; then \
			echo "Missing test module: $$module.ko" >&2; exit 1; \
		fi; \
	done
	$(MAKE_IN) mrproper
	git -C _$@ clean -Xdf
	git -C _$@ add .
	mv _$@ $@

source.tar: kernel
	tar --exclude=.git --transform "s/^kernel/linux-$$(make -s -C kernel kernelversion)/" -cf source.tar kernel

from-upstream.patch: kernel
	git -C kernel diff --binary --cached >from-upstream.patch

.PHONY: clean
clean:
	rm -rf _base base _bcachefs bcachefs _nvidia nvidia _gpu-unlock gpu-unlock _xanmod xanmod _zfs zfs _kernel kernel \
		_kernel-mail.mbx _kernel-mail.cover source.tar from-upstream.patch source.tar.zst from-upstream.patch.zst
