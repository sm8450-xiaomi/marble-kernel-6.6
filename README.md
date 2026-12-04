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
