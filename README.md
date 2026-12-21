# 抗变速与变调的音频水印

在课程平台上传一段音乐，嵌入二进制水印，再查看变速、变调、噪声或连续裁剪如何影响读取。支持试听、下载、再次提取和逐位错误可视化。

## 小组与来源

- 课程组号、成员姓名待补充。A（geyinuo）负责核心算法，B（ljx123152）负责实验验证与工具，联调期间共同核对算法。
- 方法 ID 为 `qim_desync`，本地方法版本 0.2.1。[本组前端仓库](https://github.com/geyinuo/algorithm_research_frontend) 使用 `feature/qim-watermark`，[本组算法仓库](https://github.com/geyinuo/audio-watermarking-desync) 使用 `tooling`。[配套后端 bbb5703](https://github.com/geyinuo/audio-watermarking-desync/commit/bbb5703abb75e9479235eb34a81be118dd0bbad6) 提供默认提取与实验方案对照。详见[网页演示](https://github.com/geyinuo/audio-watermarking-desync/blob/bbb5703abb75e9479235eb34a81be118dd0bbad6/docs/web_demo.md)和[八曲验证](https://github.com/geyinuo/audio-watermarking-desync/blob/bbb5703abb75e9479235eb34a81be118dd0bbad6/docs/combined.md)。
- Donghan Li、Zhe Chen、Fuliang Yin，2025 年，[Audio Watermarking Scheme Based on Improved QIM and Residual-Guided Scaling Factor Against Desynchronization Attacks](https://doi.org/10.1109/TASLPRO.2025.3622940)。根据论文实现音频分帧、DCT 频带范数、量化写入、残差搜索、最小距离提取和逆置乱。
- 基于 [课程算法平台 bc0f399](https://github.com/lym-lab/algorithm_research_frontend/tree/bc0f399)，保留原有组件、方法和第三方代码归属。新增 [方法配置](public/methods/qim_desync.json)、[目录条目](public/methods/index.json)、[配对样例](public/samples/qim_desync/) 和 [配置测试](tests/qim.test.js)。第三方依赖遵循各自许可证。样例旋律由本组程序生成，无需外部录音或权重。

## 一分钟看效果

水印位数、嵌入强度和置乱开关收在“其他参数”中，单独提取时位数直接显示。选择一个样例页签，再点“用样例试一试”载入音频和对应参数，最后点“开始处理”。仅切换页签只会切换预览。建议验收时选择白噪声对照。

| 六秒旋律，180 位 | 默认提取 | 实验对照 |
|---|---:|---|
| 正常提取 | 0 位错误 | 可下载 WAV 重新提取 |
| 白噪声 15 dB | 97 位错误 | 补偿后 0 位错误 |
| 单段裁剪 10% | 88 位错误 | 已知原长度，对齐并补零计分后 10 位错误，19 位缺失 |
| 加速 10% | 30 位错误 | 28 位错误 |
| 升调 10% | 55 位错误 | 15 位错误 |
| 组合测试 | 53 位错误 | 48 位错误 |

以上是本机样例实测，仅代表这一段合成旋律。结果卡按全部位数计分，色条每页最多展示 96 位，可翻页查看，灰色表示缺失。没有参考水印时不计算误码率。展开“查看完整水印”可复制比特，也可下载逐位对照 CSV。点“用含水印 WAV 再次提取”会载入未加攻击的输出和参考串，点“开始处理”重新读取。多段裁剪和 8 位导出实验仅供离线研究，未纳入网页默认流程。

## 课程平台改动与部署

水印工作区在原有结果列表上方读取本次返回的 report.json，展示逐位对照。该组件仅对 qim_desync 启用。算法接口与其他方法保持不变。提交课程 PR 时请注明这一展示改动。

如使用已打包的云端试运行版，按压缩包内 README.md 部署，服务器无需另行编译网页。当前只完成本地验证。离线实验及范围见[第二轮实验记录](https://github.com/geyinuo/audio-watermarking-desync/blob/bbb5703abb75e9479235eb34a81be118dd0bbad6/docs/partner_20261220/round2.md)。

## 在本地运行

验证环境为 Windows、Node.js 24、pnpm 11、Python 3.12，使用 CPU。算法端使用 NumPy、SciPy、SoundFile、librosa、Flask 和 Waitress，完整依赖在算法仓库 requirements-web.txt。假定两个仓库同级，以下命令在前端仓库 PowerShell 执行。需使用含 webapp 接口的算法版本。

```powershell
pnpm install --frozen-lockfile
pnpm test
pnpm run build
$dist = (Resolve-Path ./dist).Path
Set-Location ../audio-watermarking-desync
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-web.txt
.\.venv\Scripts\python.exe -m webapp --frontend $dist
```

打开 [本组水印工作区](http://127.0.0.1:8765/#/methods/qim_desync)，点击“用样例试一试”再点“开始处理”。也可单独执行 `python -m webapp` 并在前端仓库运行 `pnpm run dev`，使用默认接口 http://127.0.0.1:8765/process。首次变速或变调需加载依赖。取消等待不会中止已经开始的计算。按 Ctrl+C 退出服务。

## 输入和参数

audio 接收一个 WAV、MP3 或 FLAC 文件，0.5–200 秒、8–96 kHz、单或双声道、最大 25 MiB。统一转为 44.1 kHz 单声道。导出为 PCM16 WAV，峰值过高时衰减并记录增益。

|参数|默认|说明|
|---|---|---|
|mode|embed|嵌入并验证，或选 extract 单独提取|
|watermark|空|0 和 1 组成的字符串。留空时嵌入采用固定种子 42 生成水印，单独提取不做匹配判断|
|bps|30|自动确定水印位数时每秒 30 或 40 位|
|bit_count|0|0 表示取文本长度或按速率计算。最高 8000 位，每位至少 128 个采样点|
|strength|0.23|量化强度 0.10–0.60。提取必须保持相同设置|
|scramble|开启|置乱与异或。提取时保持相同设置|
|attack|none|嵌入后可选加速 10%、升调 10%、15 dB 白噪声、随机连续删除 10% 或组合测试（MP3 转 AAC 后加速并加噪）。切换单独提取后自动关闭测试|

## 样例与验证

[原始六秒旋律](public/samples/qim_desync/input.wav) → [实际输出 WAV](public/samples/qim_desync/watermarked.wav) · [提取图](public/samples/qim_desync/bits.png) · [完整报告](public/samples/qim_desync/report.json)

默认参数写入 180 位，从输出 WAV 读回 180 位，误码率 0%。图中每格一位，红色表示读错。测试处理会额外输出处理后的 WAV。下载含水印音频，清空本页再上传，切换单独提取。可将第一次报告的 reference 作为参考水印，或留空再比较 extracted。若时长改变，需填写原位数 n_bits。未给参考值时，单凭读出的比特无法证明水印存在。

实际使用 Chrome 完成样例、下载重传、真实 MP3 及变调测试。前端 Node 契约测试和 Vite 构建通过。真实音乐 10 秒片段升调 10% 后出现 34/300 位错误，实验尚未达到论文全部结果。文件结果由服务保存在内存中，最长 15 分钟。超过 64 组或 128 MiB 时可能提前回收，重启即清除。链接持有者可访问结果。当前提供本机运行，华为云部署待验证。

## 附加文档

[平台使用说明](docs/使用说明.md) · [算法接入规范](docs/算法接入规范.md) · [接入自查清单](docs/接入自查清单.md) · [提交指南](docs/算法提交指南.md) · [贡献指南](CONTRIBUTING.md)
