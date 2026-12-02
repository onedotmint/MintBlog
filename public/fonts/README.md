# MintBlog font sources and licenses

- **Satoshi** 500/700 and **Switzer** 400/500/600 are served by [Fontshare](https://www.fontshare.com/) under the [ITF Free Font License](https://www.fontshare.com/licenses/itf-ffl). No Fontshare binaries are in this repository.
- **HarmonyOS Sans SC** uses Huawei's unchanged Regular WOFF2 subsets from the [official stylesheet](https://developer.huawei.com/config/commonResource/font/font.css?v=20250326). Copyright 2021 Huawei Device Co., Ltd. See the [HarmonyOS Sans Fonts License Agreement](./harmonyos-sans-license.txt).
- **Maple Mono** uses the unchanged Regular WOFF2 from [release v7.9](https://github.com/subframe7536/maple-font/releases/tag/v7.9). See the [SIL Open Font License](./maple-mono-license.txt).
- **MintBlog XiHei** is a renamed WOFF2 subset of [LXGW Neo XiHei v1.309](https://github.com/lxgw/LxgwNeoXiHei/releases/tag/v1.309), derived from IPAex Gothic. The subset covers common glyphs and current site text; missing glyphs use the body font. See the [IPA Font License 1.0](./ipa-font-license.md).

## Replace the XiHei subset with the original IPA font

Download **IPAex Gothic** from the [IPA font distribution site](https://moji.or.jp/ipafont/ipaex00401/) and extract `ipaexg.ttf` to `src/assets/fonts/`. In `src/styles/fonts.css`, change the XiHei `@font-face` family to `'IPAex Gothic'`, point its `src` at `../assets/fonts/ipaexg.ttf` with `format('truetype')`, and replace `'MintBlog XiHei'` in `--font-heading` with `'IPAex Gothic'`. Rebuild the site.
