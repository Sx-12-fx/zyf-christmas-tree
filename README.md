# 🎄 3D 粒子圣诞树（网页版）

把 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree) 的 Python + Pygame 版本移植成单文件网页版：纯原生 JS + Canvas，零依赖，打开即用。

## 页面

| 页面 | 说明 |
| --- | --- |
| `index.html` | 「Merry Christmas · 妈妈」 |
| `zyf.html` | 「Merry Christmas · zyf」 |

## 操作

- 鼠标 / 手指拖动：旋转
- 滚轮 / 双指捏合：缩放
- 手机竖屏自动适配，文字排到顶部居中

## 和原版的对应关系

粒子生成算法与原 `tree.py` 保持一致：

| 参数 | 原版 | 说明 |
| --- | --- | --- |
| `N_TREE` | 50000 | 70% 螺旋灯带 + 30% 随机填充 |
| `N_GROUND` | 4000 | 6 圈地面光环（半径 4.6 / 6.0 / 7.4 / 8.8 / 10.2 / 11.4） |
| `N_STAR` | 1200 | 空中星点 |
| `N_HEART` | 1000 | 树顶 3D 爱心（隐式方程 `(x²+y²-1)³-x²y³≤0`） |
| `CAM_DIST` | 13 | 相机距离 |
| `CAM_HEIGHT` | 6.0 | 相机高度 |
| `PITCH` | -0.25 | 俯视角度 |
| `TREE_HEIGHT` | 12.0 | 树高 |
| `SPIN` | 0.0045 | 每帧自转 |

渲染差异：原版每帧对 5 万个点排序后逐个画圆；网页版改用 **Uint32 像素缓冲 + 深度缓冲（z-buffer）**，省掉排序，移动端也能跑满帧。

## 自定义

1. 署名：搜索 `const SIGN = '妈妈';` 改成任意文字
2. 粒子密度：`N_TREE` / `N_GROUND` / `N_STAR` / `N_HEART`
3. 转速：`SPIN`；俯视角度：`PITCH`
4. 树形：`genTree()` 里的 `base_r`、`branch_wave`、`loops`

## 部署

静态文件，任何静态托管都能用：

- **GitHub Pages**：仓库 → Settings → Pages → Source 选 `Deploy from a branch` → `main` / `/ (root)` → 保存，约 1 分钟生效。访问 `https://<用户名>.github.io/<仓库名>/`
- Netlify / Cloudflare Pages / EdgeOne：直接把整个目录拖进去

## License

原项目未附 License 文件，商业使用前请先联系原作者。本移植版沿用同样的算法，仅做渲染实现替换。
