# marble-kernel-6.6

Manifest local da LineageOS 24.0 com kernel 6.6 para o POCO F5 (marble),
apontando para os repositórios da organização sm8450-xiaomi
(base: cupid-development).

## Ambiente (Arch Linux)

```bash
git clone https://github.com/akhilnarang/scripts
cd scripts
bash setup/arch-manjaro.sh
```

### ccache

```bash
sudo pacman -S --needed ccache
ccache -M 50G
ccache -o compression=true
```

Variáveis (bash, no `~/.bashrc`):

```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
```

No fish:

```fish
set -Ux USE_CCACHE 1
set -Ux CCACHE_EXEC /usr/bin/ccache
```

### Swap

Com 32 GB de RAM, algumas etapas (metalava, R8, link) podem estourar a memória.
Um swapfile de 32 GB evita que o build seja morto pelo OOM:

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

## Build

```bash
source build/envsetup.sh
breakfast marble
m bacon
```

Entre builds, use `m installclean` em vez de apagar o `out/`: mantém o que não
mudou e evita recompilar tudo. `ccache -s` mostra a taxa de acerto do cache.
