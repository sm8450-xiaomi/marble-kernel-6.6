# marble-kernel-6.6

Manifest local da LineageOS 24.0 com kernel 6.6 para o POCO F5 (marble),
apontando para os repositórios da organização sm8450-xiaomi
(base: cupid-development).

Este repositório também é a plataforma de build do kernel: o `BUILD.bazel`
(Kleaf) junta o kernel `waipio_perf`, os módulos externos e os headers UAPI.
O manifest o coloca em `kernel/platform/kernel-6.6/vendor/xiaomi/sm8450-build`,
o caminho que o `TARGET_KERNEL_SOURCE` do sm8450-common espera.

## Ambiente (Arch Linux)

```bash
git clone https://github.com/akhilnarang/scripts
cd scripts
bash setup/arch-manjaro.sh
```

### ccache

```bash
sudo pacman -S --needed ccache
mkdir -p ~/.cache/ccache
ccache -M 50G
ccache -o compression=true
```

Variáveis (no `~/.bashrc` ou `~/.zshrc`, conforme o seu shell):

```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
```

Só no fish (no bash/zsh, `set -x` liga o modo de depuração):

```fish
set -Ux USE_CCACHE 1
set -Ux CCACHE_EXEC /usr/bin/ccache
```

### Swap

Com 32 GB de RAM, algumas etapas (metalava, R8, link) podem estourar a memória.
Confira com `free -h`; se já houver swap ou zram de uns 32 GB (o CachyOS
configura zram por padrão), não precisa fazer nada. Caso contrário:

```bash
# ext4
sudo fallocate -l 32G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab

# btrfs
sudo btrfs filesystem mkswapfile --size 32G /swapfile
sudo swapon /swapfile
echo '/swapfile none swap defaults 0 0' | sudo tee -a /etc/fstab
```

## Árvore

```bash
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --no-clone-bundle
git clone https://github.com/sm8450-xiaomi/marble-kernel-6.6 .repo/local_manifests
repo sync -c -j8 --force-sync --no-tags
```

Os repositórios são privados: antes do sync, rode `gh auth login` e `gh auth setup-git`.

Antes do sync, instale e ative o Git LFS, senão o `--git-lfs` não baixa os
binários:

```bash
sudo pacman -S --needed git-lfs
git lfs install
```

Não declare os mesmos projetos em outros manifests locais. Dependências extras
(como `hardware/xiaomi`) são baixadas pelo `breakfast` via `lineage.dependencies`.
O MIUI Camera é opcional e não faz parte deste manifest.

## Build

```bash
source build/envsetup.sh
breakfast marble
m bacon
```

O `breakfast` sozinho só configura; as imagens saem do `m bacon`. A flag
Bazel `target_product` do audio-kernel, no `BoardConfigCommon.mk`, precisa
corresponder ao aparelho (lá ela usa `$(PRODUCT_DEVICE)`).

Entre builds, use `m installclean` em vez de apagar o `out/`: mantém o que não
mudou e evita recompilar tudo. `ccache -s` mostra a taxa de acerto do cache.

## Validação do device tree

Compila e verifica todas as combinações base/overlay suportadas:

```bash
python3 kernel/platform/kernel-6.6/vendor/xiaomi/sm8450-devicetrees/tools/validate-waipio.py --out out/sm8450-dt-validation
```

Confere os bindings usados pelos drivers. Não substitui teste no aparelho
nem a validação completa com dt-schema.
