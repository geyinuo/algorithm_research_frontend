# 第 N048 组　抗变速与变调的音频水印

我们复现了 Li、Chen 和 Yin 的 [Audio Watermarking Scheme Based on Improved QIM and Residual-Guided Scaling Factor Against Desynchronization Attacks](https://doi.org/10.1109/TASLPRO.2025.3622940)（2025）。作者没有公开源码，我们根据论文公式用 Python 实现了水印的嵌入和提取。算法在 CPU 上运行，无需训练或下载模型权重。

用仓库里的 6 秒旋律做了一次测试。每秒写入 30 位，保存为 WAV 再读回，180 位全部正确。把同一段音乐升调 10% 后，默认方法读错 55 位，加入定位与比特平衡校正后读错 15 位。下面给出了复测步骤和这次用到的音频。

| 小组成员 | 主要工作 |
|---|---|
| [@geyinuo](https://github.com/geyinuo) | 实现核心算法，排查变速、变调误差，改进提取方法，负责华为云部署 |
| [@ljx123152](https://github.com/ljx123152) | 编写批量实验和评价工具，验证噪声补偿与剪辑对齐，接入课程前端并制作结果视图 |

- [前端提交分支](https://github.com/geyinuo/algorithm_research_frontend/tree/feature/qim-watermark) 为 `feature/qim-watermark`，方法 ID 为 `qim_desync`，页面版本为 0.2.1。
- [算法仓库](https://github.com/geyinuo/audio-watermarking-desync/tree/tooling) 使用 `tooling` 分支。[网页配套后端](https://github.com/geyinuo/audio-watermarking-desync/tree/bbb5703abb75e9479235eb34a81be118dd0bbad6) 和 [后续离线实验](https://github.com/geyinuo/audio-watermarking-desync/tree/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/reproduction_20261221) 分别保留了演示版本和实验记录。

## 本地运行

我们用 Windows、Node.js 24、pnpm 11 和 Python 3.12 测试。前端与算法代码分放在两个仓库，克隆时请指定分支。以下命令在同一个 PowerShell 窗口执行，已有这两个分支的同学可直接从前端目录开始。

算法仓库目前需要 GitHub 读取权限。请先确认可以打开上面的算法仓库链接，再在空目录下执行以下命令。

```powershell
git clone -b feature/qim-watermark https://github.com/geyinuo/algorithm_research_frontend.git
git clone -b tooling https://github.com/geyinuo/audio-watermarking-desync.git
Set-Location algorithm_research_frontend
```

在前端目录编译页面，随后启动 Python 服务。以下路径假设两个仓库同级，若存放位置不同，请把第二个仓库的路径改为实际位置。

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

浏览器打开 [音频水印页面](http://127.0.0.1:8765/#/methods/qim_desync)。页面和算法接口由同一进程提供，处理请求发往 `POST /process`。首次变速或变调需要加载依赖，结束后在终端按 Ctrl+C。主要依赖见 [requirements-web.txt](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/requirements-web.txt)。

## 复测一段音乐

1. 选“正常提取”，点“用样例试一试”，再点“开始处理”。只切换页签会改变预览，载入样例时才会填入音频和参数。
2. 在结果区试听含水印音频。点“用含水印 WAV 再次提取”，再点“开始处理”，可检查保存后的文件能否读回原水印。
3. 切换到“升调 10%”，重新点“用样例试一试”和“开始处理”。对照两组读错的位数，也可以下载逐位结果 CSV。

样例由本组生成。正常提取使用 [原始旋律](public/samples/qim_desync/input.wav)，嵌入强度为 0.23，开启置乱。可查看 [含水印 WAV](public/samples/qim_desync/watermarked.wav)、[提取图](public/samples/qim_desync/bits.png) 和 [完整报告](public/samples/qim_desync/report.json)。

| 本地样例（每次 180 位） | 默认读错位数 | 校正后读错位数 |
|---|---:|---:|
| 正常提取 | 0 | — |
| [升调 10%](public/samples/qim_desync/pitch.wav) | 55 | 15 |
| [加速 10%](public/samples/qim_desync/tempo.wav) | 30 | 28 |
| [白噪声 15 dB](public/samples/qim_desync/noise.wav) | 97 | 0 |
| [连续裁剪 10%](public/samples/qim_desync/crop.wav) | 88 | 10 |
| [转码、加速、加噪](public/samples/qim_desync/cascade.wav) | 53 | 48 |

这些数字只对应这段旋律。裁剪样例使用原始长度重新对齐，19 位缺失，按补零后的全长结果计分。灰色表示缺失，不能把补零碰巧对上的位算作找回的内容。色条每页最多显示 96 位，误码率按全部位数计算。

## 换用自己的音频

上传一个 WAV、MP3 或 FLAC 文件，时长 0.5–200 秒，大小不超过 25 MiB，采样率 8–96 kHz，支持单声道和双声道。程序统一转为 44.1 kHz 单声道，输出 PCM16 WAV。峰值过高时会衰减并在报告中记录增益。

|参数|默认|说明|
|---|---|---|
|mode|embed|嵌入并验证，或选 extract 单独提取|
|watermark|空|0 和 1 组成的字符串。留空时嵌入采用固定种子 42 生成水印，单独提取不做匹配判断|
|bps|30|自动确定水印位数时每秒 30 或 40 位|
|bit_count|0|0 表示取文本长度或按速率计算。最高 8000 位，每位至少 128 个采样点|
|strength|0.23|量化强度 0.10–0.60。提取必须保持相同设置|
|scramble|开启|置乱与异或。提取时保持相同设置|
|attack|none|嵌入后可选加速 10%、升调 10%、15 dB 白噪声、随机连续删除 10% 或组合测试（MP3 转 AAC 后加速并加噪）。切换单独提取后自动关闭测试|

单独提取时请沿用嵌入参数。变速或裁剪后要填入原始水印位数。提供原水印才能计算误码率，单凭读出一串比特无法证明文件含有水印。

结果包括含水印音频、提取图和 JSON 报告，做干扰测试时会另给处理后的 WAV。文件暂存在服务内存中，最长保留 15 分钟，超过 64 组或 128 MiB 时可能提前清理。重启服务会清空结果。持有结果链接的人可以访问文件，取消页面等待不会停止已开始的计算。

## 复现结果与限制

我们在 DCT 域计算频带范数，用低频特征决定量化步长，在中频写入水印。提取时先搜索残差较小的频率倍数，再逐位判决并逆置乱。原论文没有给出完整曲目和攻击参数，我们用 FMA 曲目做了对照。

[多时长实验](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/reproduction_20261221/README.md)中，40 bps 下变速误码率从 25.27% 降至 9.92%，变调从 10.72% 降至 8.24%。这批实验使用 MATLAB 生成干扰，提取时已知干扰类型和嵌入参数。我们还没在同一配置下同时达到论文的音质和抗干扰水平。网页样例与这批离线实验的曲目、处理方式不同，不能直接比较。

其他实验见 [噪声与两段剪辑](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/partner_20261220/round2.md)、[八首音乐的组合转码测试](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/combined.md) 和 [接收端复验](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/receiver_tasks_20261220/README.md)。网页只提供单段裁剪，未接入全部离线方案。

## 平台接入与部署

基于[课程前端 bc0f399](https://github.com/lym-lab/algorithm_research_frontend/tree/bc0f399) 添加了[方法配置](public/methods/qim_desync.json)、[索引](public/methods/index.json)、[样例](public/samples/qim_desync/)和[测试](tests/qim.test.js)。[水印结果组件](src/components/QimSummary.jsx)读取本次返回的 `report.json`，仅在本方法下显示。原平台代码及第三方依赖沿用各自的许可和署名。

前端测试和构建已通过。本地用 Chrome 验证了样例、下载后重新上传和真实 MP3 输入。华为云演示页面显示的版本为 0.1.0，本文的六组样例在本地 0.2.1 上验证。云端当前版本及接口可用性尚未复核。部署步骤见[服务部署说明](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/cloud.md)和[网页运行说明](https://github.com/geyinuo/audio-watermarking-desync/blob/27cf2d506e83f5e696a5ed17278cba4964e949e7/docs/web_demo.md)。

## 课程平台文档

[平台使用说明](docs/使用说明.md) · [算法接入规范](docs/算法接入规范.md) · [接入自查清单](docs/接入自查清单.md) · [提交指南](docs/算法提交指南.md) · [贡献指南](CONTRIBUTING.md)
