# Opaku's Train Kit · 改良版（2D 网页动态铁路模拟器）/ 改良版（2D Web 鉄道シミュレーター）

 [简体中文](#简体中文) | [日本語](#日本語)

---
<a name="简体中文"></a>
## 🚂 简体中文介绍

本项目是基于日本经典 2D 像素风网页动态铁路模拟套件 **《Opaku's Train Kit》**（原作者：Mr. Opaku / 園部宗庵）进行**全站 UTF-8 编码升级、简体中文汉化及功能重构**的改良版本。

### ✨ 核心改进与开发路线
1. **全站 UTF-8 标准化与现代浏览器优化：**
   * 将全套程序与说明文档统一升级为 **UTF-8** 编码，并完成全站简体中文界面与注释本地化，彻底解决旧版 Shift-JIS 编码在现代系统下的乱码问题。
   * 清理了过时的 Netscape 4 及早期 IE 浏览器专有兼容代码，确保在 Chrome、Edge、Firefox、Safari 等现代浏览器中流畅稳定运行。
2. **官网「开发预定情报」计划重构路线：**
   * 未来将逐步对[原作者官网](https://opaku.la.coocan.jp/zigzag/railway/)「开发室 - 开发预定情报（開発室 - 開発予定情報）」中记载的未完成构想进行代码重构与实装。
3. **60fps 高帧率渲染与亚像素平滑驱动：**
   - 将原版 10fps（100ms 整数像素跳动）的运行循环升级为 **60fps 现代高刷渲染**，结合 CSS3 `translate3d` 亚像素定位与 `will-change` 硬件加速，彻底消除列车低速行驶与进站制动时的画面卡顿与抖动感，并修正高帧率下的车门定时精度。
4. **本地单机（`file://`）深度适配与浏览器兼容规范：**
   - 补全现代标准 CSS 尺寸单位与本地文件安全读取机制，解决现代浏览器在本地离线运行时的布局偏移与路径兼容问题。
   - **最低浏览器版本要求**：Chrome 60+ / Microsoft Edge (Chromium) 79+ / Firefox 62+ / Safari 14.1+ / Opera 47+（不再兼容 IE 全系列及 Netscape 4 等旧内核浏览器）。

### 🙏 版权声明与致谢
* **原版程序与基础车辆/场景像素素材：** Copyright © 1999–2027 **Mr. Opaku（園部宗庵）—— 已获おぱく堂官方许可（おぱく堂許可済）**
  [访问原作者官网](https://opaku.la.coocan.jp/zigzag/railway/)
* **第三方扩展车辆素材致谢：**
  * **[あとりえ　とき　--Atelier Toki--（ゆめじ）](https://at-toki.chips.jp/)** — 提供扩展素材
  * **TrainKit@HK（Ming）** — 提供扩展素材
  * **[WTraffic / Screensaver and Vehicle Picture Collection](https://pc2.pxtr.de/D/index.htm?page=/D/intro.htm)** — 提供欧洲及多国机车车辆像素画素材
  * *以上第三方扩展车辆素材之版权均归各原作者所有。*
* **开源协议：** 本仓库修改与扩展代码采用 **GNU General Public License v3.0 (GPL-3.0)** 协议发布，二次分发或修改时请保留原作者版权信息。
该程序目前需要依托原作者的图像素材运行，请前往原作者官网下载
* **下载：** **[📥 点击此处前往 Releases 页面下载](https://github.com/BH2WOJ/TrainKit_CN_neo/releases)**
---
<a name="日本語"></a>
## 🚂 日本語紹介

本プロジェクトは、日本のクラシックな 2D ドット絵 Web 鉄道シミュレーションキット **「Opaku's Train Kit」**（原作者：Mr. Opaku / 園部宗庵 氏）をベースに、**全体の UTF-8 化、簡体字中国語ローカライズ、および機能再構築（リファクタリング）**を行った改良版です。

### ✨ 主な改善点と今後のロードマップ
1. **全体の UTF-8 標準化とモダンブラウザ最適化：**
   * すべてのプログラムおよびマニュアルの文字コードを **UTF-8** に統一し、簡体字中国語への翻訳・ローカライズを実施。従来の Shift-JIS による文字化け問題を解消しました。
   * 古い Netscape 4 や初期の Internet Explorer 向けの独自互換コードを整理し、Chrome・Edge・Firefox・Safari などの最新ブラウザで軽快かつ安定して動作するよう最適化しています。
2. **公式サイト「開発予定情報」の再構築ロードマップ：**
   * 今後、[原作者公式サイト](https://opaku.la.coocan.jp/zigzag/railway/)の「開発室 - 開発予定情報」に記載されていた未実装の構想を順次コード再構築・実装していく予定です。
3. **60fps 高フレームレート描画とサブピクセル平滑駆動：**
   - オリジナル版の 10fps（100ms 単位の整数ピクセル移動）から **60fps のモダンな高リフレッシュレート描画**へと刷新しました。CSS3 の `translate3d` によるサブピクセル補間と `will-change` ハードウェアアクセラレーションを導入し、低速走行や駅停車時のカクつきを解消するとともに、高フレームレート環境下でのドア開閉タイミング精度を補正しています。
4. **ローカル環境（`file://`）最適化と対応ブラウザ基準：**
   - 標準 CSS 単位の補完およびローカルファイル読み込み処理を現代仕様に刷新し、オフライン環境でもレイアウト崩れなく安定動作します。
   - **推奨・最低動作環境**：Chrome 60+ / Microsoft Edge (Chromium) 79+ / Firefox 62+ / Safari 14.1+ / Opera 47+（※Internet Explorer 全バージョンおよび Netscape 4 等の旧世代ブラウザは非対応）。

### 🙏 著作権表示・謝辞
* **オリジナルプログラムおよび基本車両・背景ドット絵素材：** Copyright © 1999–2027 **Mr. Opaku（園部宗庵）—— おぱく堂許可済**
  [原作者公式サイトへ](https://opaku.la.coocan.jp/zigzag/railway/)
* **サードパーティ拡張車両素材への謝辞：**
  * **[あとりえ　とき　--Atelier Toki--（ゆめじ）](https://at-toki.chips.jp/)** — 拡張車両素材のご提供
  * **TrainKit@HK（Ming）** — 拡張車両素材のご提供
  * **[WTraffic / Screensaver and Vehicle Picture Collection](https://pc2.pxtr.de/D/index.htm?page=/D/intro.htm)** — 欧州および各国の機関車・車両ドット絵素材のご提供
  * *※上記サードパーティ製拡張素材の著作権は、すべて各原作者様に帰属します。*
* **ライセンス：** 本リポジトリの改変・拡張コードは **GNU General Public License v3.0 (GPL-3.0)** のもとで公開されています。再配布や改変を行う際は、原作者の著作権表示を保持してください。
* **ダウンロード：** **[📥 こちらをクリックして Releases ページからダウンロード](https://github.com/BH2WOJ/TrainKit_CN_neo/releases)**


