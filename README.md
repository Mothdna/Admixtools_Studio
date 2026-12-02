# Admixtools Studio v1.7.66

单文件离线版群体遗传学工作台：EIGENSTRAT / PLINK 数据载入，f₂/f₃/f₄/D、qpAdm、PCA、ADMIXTURE，全部在本机内存计算，不上传任何数据。

## 部署到 GitHub Pages

1. 新建仓库，把本目录内容推到 `main`：
   ```bash
   git init
   git add index.html .nojekyll README.md
   git commit -m "Admixtools Studio v1.7.66"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，保存。
3. 等 1 分钟左右访问 `https://<你的用户名>.github.io/<仓库名>/`。

只放 `index.html` 也能跑，`.nojekyll` 用于跳过 Jekyll 处理，避免下划线开头的资源被忽略。

## v1.7.66 更新

- 移动端（竖屏 ≤600px）qpAdm 结果适配：
  - 饼图扇区标签改为饼图下方的两列图例，不再被画布裁切
  - 画布标题分级：窄屏只显示群体名，第二行合并 χ²/df · p · SNP 数
  - 结果表重排为「样本名 + 权重 / 95% CI / Z 三列」，数值不折行
  - 横竖屏切换自动重绘 canvas
- 修复：状态徽章中 `0<w<1` 未转义被当作 HTML 标签，导致文字残缺
- 算法层（f₂ 矩阵、全协方差 GLS、块 jackknife、秩约化）与 v1.7.65 完全一致

## 说明

- 数据格式：EIGENSTRAT（.geno/.snp/.ind）或 PLINK（.bed/.bim/.fam）
- 浏览器建议 Chrome / Edge 最新版；PB 级面板请用 16 GB 以上内存的机器
- 所有计算在浏览器本地完成，无后端、无遥测
