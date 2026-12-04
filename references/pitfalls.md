# 踩坑账本

**本文件的唯一用途：把「非显然的坑」沉淀成下次能直接照抄的结论。**
SKILL.md 只留指针，细节全在这里；按 `class_type` 归类，同一节点的问题追加在同节下。

## 记账规则（硬约束，见 SKILL.md §5）

写什么 —— 只有满足任一条才记：

1. 报错信息看不出根因，需要试错才知道改哪里；
2. 同类节点的字段名/类型不一致（如 `image` vs `images`）；
3. 第一次提交失败、改了某处才过（说明直觉判断不可靠）。

不写什么 —— 不记：参数忘填、拼写手误、`--out` 目录不存在这类一看就懂的失误；不重复记已有条目。

什么时候写 —— **修复并复跑成功后、回复结论之前**。没写进本文件，不算这次测试完成。

条目格式（六项，缺一不可）：

```
- **YYYY-MM-DD** 一句话结论
  - 症状：服务端原文（code / exception_message / 缺哪个字段）
  - 根因：为什么会这样
  - 修法：具体改哪一处，改成什么
  - 证据：失败 taskId → 通过 taskId
```

---

## ImageInvert

- **2026-11-13** 输入字段是 `image`（单数），不是 `images`。
  - 症状：`prompt_outputs_failed_validation` / `Required input is missing: image`，崩在节点 2。
  - 根因：ComfyUI 同类节点命名不统一——`ImageInvert` / `ImageScale` 用 `image`，`SaveImage` 用 `images`。
  - 修法：`"inputs": { "image": ["1", 0] }`。
  - 证据：失败 taskId `2120955973115011074` → 通过 taskId `2120956018933587970`（256×256 黑底反色成白）。

## 提示词（非节点类）

- **2026-11-14** H3 不给说话人 ID / 台词不进 `<d>`，人物嘴就不动。
  - 症状：成片里人物嘴一直半张、形状不变，像卡住；对面镜头口型正常。
  - 根因：提示词只写了 `mouth open`（静态姿势），没写谁说、说什么、怎么动；H3 不会自己从音轨反推表演。
  - 修法：发声源挂 `(S1)/(S2)` + 台词进 `<d>[English] ...</d>` + 逐字唇形动作（`articulates` / `jaw drops` / `lips part and close`）+ 持续区间 `from the first frame to the last`。细则与错法/对法对照见 `verified/H3-双人换人-极短镜头-一采/record.md` §9.1。
  - 证据：同一条片 `norman01_onepass_00002`（无 ID、无 `<d>`）诺曼嘴不动 → 补写后 `00001` 嘴部逐字开合。

- **2026-11-14** 服饰细节词叠太多，H3 会渲染成发光特效。
  - 症状：帽子上出现绿色荧光竖条、肩胸出现橙色火焰，整条镜头持续存在；同一张参考图的上一版成片是干净的。
  - 根因：一句话里叠了 `gold ×5` + `ribs` + `ornaments` + `dragon` + `embroidery`，触发仙侠特效先验；与参考图、种子无关。
  - 修法：服装不做逐件枚举，只写「整身外观取自 `<Picture N>`」，最多补一句 `matte textile under the room light`。细则见 `verified/H3-双人换人-极短镜头-一采/record.md` §9.2。
  - 证据：旧词版 `norman01_onepass_00002` Shot 2 全哑光 → 新词版 `00001` 同帧发光。

- **2026-11-14** 极小局部改色（袖口、纽扣、领带）H3 基本不响应，别指望一句「cuff becomes red」。
  - 症状：两轮提示词都写死「白袖口改成红袖口」，成片左下角那只手仍是西服袖 + 白袖口，前后帧一致不漂；其余八人换装全部正常。
  - 根因：H3 视频编辑模式优先保留源片像素，色块面积小于约 30×40 px 时几乎不动；且提示词里同时写「保留这条西服袖」会进一步把它锁死。
  - 修法：要么把**整件服装**当参考图进去重画（`ref_images` 有空位就补一张服装模板图，提示词改「这条前臂穿 <Picture N> 的大袖」），要么接受后期逐帧上色。只改颜色不改形制 = 必然失败。
  - 证据：03 `norman03_onepass_9p` v1、v2 两版白袖口原样保留；后期 masks 上色才变红。

- **2026-11-14** 一条片里写死切点时间，H3 不遵守；短于 0.5s 的镜头会被自行拉长。
  - 症状：提示词写 `[Shot 2] At 00:03.417`（对应源片第 82 / 90 帧），成片实际在第 46 帧（≈1.875s）就切了，第二镜从 8 帧（0.33s）被拉到约 1.8s；老板验收仍通过，但时间轴对不上原片。
  - 根因：H3 对多镜头拼接的**切点时间只有语义级弱约束**，时间戳不是帧级控制；镜头过短时模型直接把它吸收成正常时长。
  - 修法：要卡死切点只能拆成两条独立任务分别生成再后期拼（或用 17k+5 网格重新分段）；接受切点漂移就别让下游依赖原片时间轴，并在 `record.md` 已知限制里写明实测切点。
  - 证据：`norman04_onepass_5p_00001` 帧间差最大 45.58 落在第 46 帧；源片切点在第 82 帧（`04_up864x736_90f.mp4`）。

- **2026-11-15** 微小表情「单调放大」H3 基本不响应；反面禁令会把动作直接掐死。
  - 症状：第 2 镜要求「眼睛慢慢睁大」，连写两版（第二版已写 `medium, clearly more open than the source`）成片眼皮全程不动，和原片一样平。
  - 根因：① 编辑模式优先保留源片像素，源片本来就是睁着的，从一个静止状态单调再睁没有「变化量」可参照；② 提示词里同时写了 `never a popped or staring eye` / `the lids never flicker, twitch, close or reopen` / `nothing is amplified`，净指令变成「别动眼」。
  - 修法：改成「先收缩再放开」——先在 0.6s 内把眼皮垂到原片开口一半，再 1.2s 睁到明显大于原片（上下露眼白）；**删掉针对该动作的反面禁令**，只保留「不眨眼 / 不复读」。
  - 证据：`norman06` v1 / v2（单调睁大）眼皮零变化；v3（先垂 0.6s）实测被做成 n≈41/49/53/57/61/65/69 反复半闭，读起来是**眨眼**，且眼神向下、观感「困 / 沮丧」。
  - 追加（同日，v4）：情绪类表情不要写「先收缩再放开」——收缩段会被模型演成半闭+抖动；要写**一次单向到位（0.9s 内）再保持到静帧**，并把「抬眉 / 抬眼神 / 下颌微降 / 头微退」一起给，单靠眼皮一个通道推不动情绪。

## LoRA / 采样（LoraLoaderModelOnly · BasicScheduler）

- **2026-11-16** 4 步 turbo 在跨三镜的 328 帧长序列上会把冷色放大成浅蓝自发光；关 LoRA、改 20 步即恢复。
  - 症状：整片换人成片里，浅蓝长袍、楼梯踏板、扶手、镜2 的浓烟全部裹上青色光焰/泛光，整段持续；同提示词、同参考图的单镜 4 步成片没有这个现象。
  - 根因：`minimax_h3_turbo_4step_ckpt500` 是蒸馏档，只保证少步数下动作与构图不塌，材质与色彩的服从性弱；13.667s 跨三镜的长序列里，冷蓝服装 + 逆光天空被少步收敛路径放大成自发光。参考图本身是哑光棉布，已排除参考图致因；也不能只归因于「浅蓝」词义（单镜同词正常）。
  - 修法：先动采样档、不动提示词——LoRA 节点 `mode=4`（bypass）或不接该支路，`BasicScheduler` steps 4 → 20；beta / denoise 1 / euler / seed / 尺寸全部不变。成片蓝光消失。
  - 证据：4 步 turbo 成片 `joker02_all_328f_turbo4_00001_p80_ubvtl_1794826029.mp4` 全屏蓝光 → 同片关 LoRA + 20 步重跑干净（taskId `2122286469078024194`，Standard，24:15）。
  - 追加（2026-11-17）：**345 帧单文件**同样适用——`小丑03` full clip，LoRA bypass + 20 步一采直出，浅蓝长袍干净、无自发光（入库包 `verified/H3-单人换人-楼梯舞全片-20步一采`）。结论：长序列（≥300 帧）默认就别开 turbo，20 步是基线而不是救援档。

## UI 工作流手写节点（非 API 类）

- **2026-11-15** 手写 UI 节点时，`inputs` 与 `widgets_values` 的顺序必须照节点**真实定义**，不能按 API 格式的字段顺序推。
  - 症状：姿势提取工作流在平台一跑就报错，参数全串位（`resolution` 拿到了模型名 `dw-ll_ucoco_384.onnx`，`bbox_detector` 拿到了 `disable`）。
  - 根因：UI 格式里 `widgets_values` 是**按位置**映射到前端节点的 widget 定义顺序；API 格式的 `inputs` 是字典，键顺序不可靠。DWPreprocessor 的真实顺序是 `image → detect_hand → detect_body → detect_face → resolution → bbox_detector → pose_estimator → scale_stick_for_xinsr_cn`，而 API 里回显的是 body 在前。
  - 修法：以平台**重新序列化后**的 UI JSON 为准改顺序；自检方式 = 逐项比对两个文件的 `inputs` 名称顺序与 `widgets_values` 值串。
  - 证据：本地 `pose_extract_skeleton.ui.json`（错序）→ 平台导出 `ForAITesting (2).json`（已跑通 `skeleton_joker02_00001_p81.mp4`，864×736 / 328 帧 / 24fps）→ 按它重建后「顺序一致: True / 值一致: True」。

- **2026-11-20** 从 `verified/` 包派生新图后，**必须先把 `widgets_values` 全部归一化成数组**——旧包写的是裸标量，平台按 `[0]` 取值会静默截断，导入不报错、跑起来才崩。
  - 症状：导入后节点值悄悄变成垃圾——`VAELoader` 的 `minimax_h3_video_vae_fp16.safetensors` 变 `m`、`PrimitiveStringMultiline` 的整段提示词变 `s`、`KSamplerSelect` 的 `euler` 变 `e`、`PrimitiveFloat` 的 1536/768 变 `0`、`SplitSigmas` 的 999 变 `0`；Ref2VA 的宽高是连进来的，所以画面上表现为「宽高是 0」。**没有任何报错**，只有打开节点才看得见。
  - 根因：新前端按 `widgets_values[i]` 逐位取值。源包（`ai-drama-swap-course-yashu/assets/p0-delivery/07_S3a_…/02_换人_Ref2VA_20步.ui.json` 等旧模板）把单控件存成裸字符串/裸数字，`values[0]` 对字符串返回首字符、对数字返回 `undefined`→回填默认 0。规则本身在 `SKILL.md` §4.5①，坑在于**你信任的那个「已验证」包本身就是错的**，照抄等价于踩坑。
  - 修法：派生后先跑归一化，再对照平台回传的 UI json 核一遍。判据：所有非对象型 `widgets_values` 必须是数组，且长度 = 该节点控件数。一行自检：
    ```bash
    node -e "const j=require('./x.ui.json');for(const n of j.nodes){const w=n.widgets_values;if(w==null||typeof w==='object'&&!Array.isArray(w))continue;if(!Array.isArray(w))console.log('BAD',n.id,n.type,JSON.stringify(w))}"
    ```
    有输出就说明这节点会被截断，全部改成 `["值"]` / `[数字]` / `[布尔]`；`VHS_LoadVideo` / `VHS_VideoCombine` 这类平台自己写成对象的保持对象。改完重新导入，逐个看红块的值对不对。
  - 证据：本次换台词图（`h3-换台词-双女声/H3_换台词_双女声_Ref2VA_20步.ui.json`）派生自 07_S3a，导入后平台导出的 `空白工作流 (12).json` 里 `#5=["m"]`、`#6=["m"]`、`#7=["s"]`、`#8=[0]`、`#10=[0]`、`#15=[0]`、`#17=["e"]`；按平台那份为底座回填成数组后自检通过（25 节点 / 26 连线）。用户原话：「这是一个非常大的坑」。

- **2026-11-20** 同一批旧模板还带**死链**：`SamplerCustomAdvanced.guider` 与 `VAEDecode.samples` 的 `link` 是 `null`，但上游 `BasicGuider` / 采样器输出的 `links` 也是空数组——两边都不指向对方，图上却看不出来。
  - 症状：导入后点运行，弹 `Workflow not submitted / The following nodes have errors. Nothing was run or charged` → `Node #20 视频解码 (VAEDecode) is missing a required input: samples`；补完这条会接着报 `guider`。
  - 根因：旧包是从网页导出后手改的，采样器与解码器之间的两条边在编辑时被删掉没补回，且 `links` 与节点的 `outputs[].links` 双向都空，任何只看单侧的检查都发现不了。
  - 修法：派生后逐节点核对「必填槽（非 `shape:7` 可选槽、且不是纯控件）」是否都有 link；重点永远是 `SamplerCustomAdvanced`（noise / guider / sampler / sigmas / latent_image 五个全必填）与 `VAEDecode`（samples / vae）。补：`BasicGuider.0 → Sampler.1`、`Sampler.0 → VAEDecode.0`，并同步两端 `links` 数组。
  - 证据：同一次导入报错 #20 缺 samples；补两条边后自检 `problems=0`。

- **2026-11-20** 宽高不要「PrimitiveFloat → ComfyMathExpression → INT」，直接 `PrimitiveInt` 接 `width` / `height`。
  - 症状：`出片宽 1344.0` 浮点节点 + `宽 → INT` 表达式节点，两个控件占满一屏；表达式只写 `a`，等于白绕一圈。
  - 根因：旧模板是从「秒数 → 17k+5 帧」那条数学链复制来的写法，宽高是常数，不需要浮点也不需要用表达式转类型。
  - 修法：两个 `PrimitiveInt`（`[1344,"fixed"]` / `[768,"fixed"]`）直接接 `MiniMaxH3ReferenceToVideo.width/.height`；这两个节点收进同一个「出片尺寸」组。
  - 证据：换台词图从 31 节点降到 29 节点，`ComfyMathExpression` 只剩真正要算步数的那一处。

## 平台接口（非节点类）

- **2026-11-13** 查标题/使用量走站点公开接口，别用 OpenAPI，也别去开浏览器。
  - 症状：`getJsonApiFormat` 只回 `data.prompt`（纯图，无标题）；`/api/openapi/getWorkflowInfo`、`/api/openapi/workflow/list` 等一律 `{"code":403,"msg":"TOKEN_MISSION"}`（要登录 token，不认 apiKey）。
  - 根因：标题与热度属于站点业务接口，不在 OpenAPI 里；但它们**不登录也能读**，只是路径不在 `/api/openapi` 下。
  - 修法：`POST /api/portal/workflow/detail` body `{workflowId}` → `name` / `desc` / `nodeCount` / `owner` / `statisticsInfo{useCount,likeCount,collectCount}`；`POST /api/search/workflow` body `{search:"三采",current:1,size:50}` 做关键词搜索。
  - 证据：库里 H3 多采工作流按 useCount 从 6528 排到个位数，均由此接口取得；对照浏览器读到的标题一致。

- **2026-11-13** `/api/search/workflow` 的坑：关键词字段叫 `search`，分页叫 `current`/`size`。
  - 症状：传 `keyword` / `searchKey` / `name` / `query` 时 `total` 恒为 91799（全库），像「搜不到」；传 `pageNum`/`pageSize` 翻页不动。
  - 根因：参数名不对就被静默忽略，不报错。
  - 修法：`{ "search": "三采", "current": 2, "size": 50 }`；判断是否真过滤，看 `data.total` 有没有变化。
  - 证据：`search:"三采"` → total 125；`keyword:"三采"` → total 91799。

- **2026-11-13** 工作流页会跳到账号内副本 ID，标题不变。
  - 症状：开 `https://www.runninghub.cn/workflow/2114707872927014914`，地址栏变成 `2120973036517158914`。
  - 根因：站点给分享工作流建了本账号副本用于在线运行。
  - 修法：只核标题时无视 ID 变化；提交任务仍用原始 ID（`getJsonApiFormat` 对原 ID 正常取图）。
  - 证据：三条工作流均复现，标题与 `/api/portal/workflow/detail` 返回的 `name` 一致。

- **2026-11-13** `MiniMaxH3ImageToVideo` 的条件**绑死在创建时的分辨率**上，跨分辨率采样必崩。
  - 症状：`SamplerCustomAdvanced` 报 `shape mismatch: value tensor of shape [810, 96] cannot be broadcast to indexing result of shape [1760, 96]`，栈顶在 `comfy/ldm/minimax/model.py:606 _embed_and_pack` 的 `all_video_rows[~img_update] = cond_video_rows`。
  - 根因：`first_frame` / `last_frame` 的图像行在 ImageToVideo 执行时按 `width/height` 烘死；把这份 conditioning 接到放大 1.5× 后的潜空间上采样，行数对不上。用 `MiniMaxH3ReferenceToVideo` 的二采不受影响（它不往潜空间里塞逐帧行），所以「二采能跑、三采崩」。
  - 修法：每一段采样都用自己的潜空间**重挂一遍** `MiniMaxH3AddGuide`（首帧 `frame_idx=0`、末帧 `-1`），`latent` 接该段的 latent、`image` 缩到该段分辨率；`positive` 从**不带帧**的 `MiniMaxH3ImageToVideo` 起链。一采可直接用带帧的 ImageToVideo。
  - 证据：三采 v1 网页运行报错于节点 #29（第二段采样）；v2 改为分段重挂后结构自检通过（46 节点 / 78 连线）。

- **2026-11-13** `MiniMaxH3AddGuide` 在源工作流里常常是**死接线**。
  - 症状：照抄 `2114707872927014914` 的 AddGuide 支路，以为首尾帧是它锚的。
  - 根因：该支路接到 `MiniMaxH3AddGuide → BasicGuider → SamplerCustomAdvanced`，而那个采样器的噪声是 `DisableNoise`（0 步），整条链永远不执行；首尾帧实际由 `MiniMaxH3ImageToVideo` 的 `first_frame`/`last_frame` 完成。
  - 修法：抄源工作流时先查每个采样器的 `noise` 是不是 `DisableNoise`，是就把上游整条支路当装饰，不要当作证据。
  - 证据：`wf_2114707872927014914.json` L214/L221/L324/L429/L433，采样器 106 的 noise 为 `DisableNoise`。

- **2026-11-13** `ComfyMathExpression` 的 `values.a` / `values.b` 是**必填**，纯常量表达式过不了校验。
  - 症状：`prompt_outputs_failed_validation` / `Required input is missing` / 回溯 `["a"]`，崩在 `ComfyMathExpression`。
  - 根因：节点校验要求 a 槽有值，与 expression 有没有引用 a 无关；`"832"` 这种纯常量也会被判缺参。
  - 修法：常数别写死在表达式里 —— 前面挂 `PrimitiveFloat`（值＝目标数）接到 `values.a`，expression 写 `"a"`，取第 2 个输出槽（INT）。`PrimitiveInt` 在本机图里没出现过，别赌它已装。
  - 证据：失败 taskId=2121261448310247425 → 通过 taskId=2121261669257793538。

## MiniMaxH3ReferenceToVideo（音视频联合 latent / 音频解码 / 音色参考）

- **2026-11-20** H3 的 `LATENT` 是**音视频联合**的，但默认工作流不接音频解码，所以看起来"必须传音频"。补 `VAEDecodeAudio` 后可以不传任何音频文件、由模型自己出声。
  - 症状：想"只给视频 + 文字台词"，删掉 `40 LoadAudio` / `41 AudioDrive` 后成片无声。
  - 误判：先断言"这个实现不生成音频"——**错**，被用户纠正。`12` 确实不吐 AUDIO，但 `object_info` 里 `VAEDecodeAudio`（required `samples`+`vae`，返回 `AUDIO`）一直存在，只是默认工作流没用。
  - 根因：默认链路里声音是 `41.original_audio` 把输入音频**原样透传**到 `22.audio`，从不经过模型；`20 VAEDecode` 用视频 VAE 只解画面。
  - 修法：`12.LATENT → 19.latent_image`；`19.output → 20 VAEDecode`（视频 VAE）与 `60 VAEDecodeAudio`（**音频 VAE**）并行，`60.AUDIO → 22.audio`。槽索引按 `inputs[].name` 现查，别硬编码。
  - 证据：`h3-video-only` 实测通过，只传一个视频即念出 prompt 里的中文台词，但**音色随机**。

- **2026-11-20** 要沿用原片人物音色，必须 `VHS_LoadVideo.audio → 12.ref_video_audios.ref_video_audio_0`，且 `12.audio_vae` 必须接着。
  - 官方原话：`audio_vae` — "Audio VAE. **Without it reference audio only conditions the text encoder.**" → 断开 audio_vae，音色参考只剩文本层作用。
  - `ref_video_audios`（视频自带声）比 `ref_audios`（独立声音样本）更贴"沿用画面里这个人的嗓音"。
  - 副作用：原片整句台词成为强音频条件，模型可能**复读原台词**。提示词三处写死：`<Audio 1>` 只描述 timbre/pitch/accent 不描述内容；`high_level_description` 明写 "the sentence heard in `<Video 1>` is not repeated"；`overall_soundscape` 结尾 "No other speech is present"。
  - 证据：`h3-video-only-timbre` 实测通过，用户确认"已经使用了视频中人物的音色"。

- **判据**：台词必须逐字准确 → 只能给音频（TTS）；只要"像在念"且要省素材 → 走音频解码 + `ref_video_audios`。详见 `references/H3-音视频联合latent与音频解码.md`。

- **2026-11-20** `MiniMaxH3ReferenceToVideo` 的**满槽形态是 26 槽**（9 个图片槽），换 7–8 个人时就用这个形态，别按「只有 2–4 张图」的旧认知规划。
  - 槽位全表（顺序固定，图片槽在最前）：
    | 槽 | 名称 | 类型 |
    |---|---|---|
    | 0–2 | `clip` / `vae` / `audio_vae` | CLIP / VAE / VAE |
    | 3–11 | `ref_images.ref_image_0` … `ref_image_8` | IMAGE ×9 |
    | 12–14 | `ref_videos.ref_video_0` … `_2` | IMAGE ×3 |
    | 15–17 | `ref_video_audios.ref_video_audio_0` … `_2` | AUDIO ×3 |
    | 18–20 | `ref_audios.ref_audio_0` … `_2` | AUDIO ×3 |
    | 21–25 | `prompt` / `width` / `height` / `length` / `ref_image_size` | STRING / INT / INT / INT / COMBO |
  - **槽数不是常量**：可选槽按需展开，同一节点实测三种形态——旧模板 16 槽、平台导入空图后 18 槽、接了 4 张参考图的成品图 26 槽。**判断依据永远是 `nodes[].inputs` 的实际内容，不是记忆里的数字**；连线按 `inputs[].name` 对齐，平台加载时会按名字重映射。
  - 用法：多角色替换时，`<Picture N>` 编号 = `ref_image_{N-1}` 的顺序，提示词里每个 `<Subject N>` 绑定对应槽，不要靠位置猜。人物超过 9 个才需要拆成多条任务。
  - 来源：老板提供的参考图工作流 `MiniMax H3 短剧生产工作流：参考图 + 提示词模板，高效落地.json`（本地 `D:\download\chrome\`，UI 格式，顶层 id `5652e48d-70b4-416f-b9da-c01460a60fe6`，29 节点 / 35 连线，该节点是 `#245`，接了 4 张 `LoadImage`）。

## VRGDG_MiniMaxH3AudioDrive

- **2026-11-20** 换台词时，**音频的说话区间必须压在 `ref_video` 自己的说话区间上**，否则台词说完后人物会继续无声张嘴。
  - 症状：5.17s 单人镜头，新音频 1.21–3.03s 说完、之后全静音；成片 3.0–3.9s 嘴仍在开合（4.1s 才闭上），用户描述为「说完还在动嘴、没有声音」。
  - 根因：原片人物（骨架）在 2.64–4.15s 一直在说话。AudioDrive 只覆盖到 3.03s，但 `ref_video` 的表演骨架在 3.03–4.15s 仍带说话动作，H3 保留骨架动作 → 无声空说。**不是提示词没写「闭嘴」，是两条时间轴没对齐**；同提示词下「overall body timing stay exactly as they are in <Video 1>」这句还会放大骨架的影响，应删掉。
  - 修法：① 用 `silencedetect` 分别量原片与新音频的说话区间，把新音频的前导静音平移到与骨架重合（本例 1.20s → 2.42s），台词文本与音色不动；② 收口段按 `references/画外音与闭嘴控制.md` §2.3 写正向「嘴形锁死」描述，`<d>` 的开口/收口时间锚点同步改成新时间。
  - 取证命令：`ffmpeg -hide_banner -i x.mp4 -af "silencedetect=noise=-40dB:d=0.3" -f null -`；原片可从 `https://www.runninghub.cn/view?filename=openapi%2F<hash>.mp4&type=input` 直接下载。
  - 证据：失败 taskId=2123474966556135426（1.21–3.03s 音频）→ 通过 taskId=2123480921339551745（2.43–4.25s 音频，4.29s 后嘴唇完全闭合）。

## 遮罩 / 潜空间（SetLatentNoiseMask · LTXVConcatAVLatent · VAEEncodeAudio）

- **2026-11-20** H3 二采/三采放大时，**必须先用 `LTXVSeparateAVLatent` 把音频潜空间拆出来**，只放大 `video_latent`，再用 `LTXVConcatAVLatent` 原样拼回；直接在采样器与 `VAEDecode` 之间插 `MinimaxH3LatentUpscaler3D` 会把音频一起缩放。
  - 症状：成片有声但变调 / 变速 / 发闷，像被重采样过。
  - 正解（实测自 `verified/H3-two-pass-ref2va`、`verified/H3-three-pass-fl2va`）：`SamplerCustomAdvanced.denoised_output → LTXVSeparateAVLatent`；`video_latent → MinimaxH3LatentUpscaler3D`；`audio_latent` **直连** `LTXVConcatAVLatent`；合流后进下一采 `latent_image`。分离取 `denoised_output` 而不是 `output`。
  - 最后一采不再拆：`VAEDecode`（视频 VAE）与 `VAEDecodeAudio`（音频 VAE）并行吃 `SamplerCustomAdvanced.output`。
  - 完整结构见 `references/H3-音视频联合latent与音频解码.md` §3.4。

- **2026-11-15** H3 的 `LATENT` 输出是 **AV 合成潜空间**，`SetLatentNoiseMask` 不能直接盖；要自建：`VAEEncode(源片帧)` → `SetLatentNoiseMask` → `LTXVConcatAVLatent(video_latent, audio_latent)` → 采样器 `latent_image`。
  - 症状：把这套当「可选优化」会一直以为 H3 只能吃自己的潜空间；实际 `corpus/wf_2090037412381683713.json` 就是自建 AV 潜空间的写法，H3 节点的潜空间那一槽根本没接。
  - 根因：AV 潜空间是视频/音频两段沿通道拼接，`SetLatentNoiseMask` 只认单段视频潜空间；音频段要用 32×32 全 0 `SolidMask` 冻结（`VAEEncodeAudio` → `SetLatentNoiseMask`）。
  - 修法：视频段 mask = 目标区域（864×736 整幅），音频段 mask = `SolidMask(value=0, 32, 32)`；`SamplerCustomAdvanced` 与 `KSampler` 都能吃带 `noise_mask` 的 AV 潜空间，不必降级成 `KSampler`。

- **2026-11-15** `SetLatentNoiseMask` 的**单帧 mask 会广播到全部帧**，且 mask 经过 `LTXVConcatAVLatent` **不会丢**。
  - 验证：39 帧 @864×736，矩形遮罩（240×196）+ `denoise 1`，遮罩外区域与源片 PSNR **32.9 dB**（只剩 VAE 往返损耗），矩形内 16.2 dB；同图去掉遮罩只换潜空间起点跑 `denoise 0.6`，遮罩外只有 20.9 dB。→ 前者整片被保护，后者整片被重绘。
  - 用法：`denoise 1` 时遮罩内是**从噪声重画**（动作无结构，靠提示词）；`denoise 0.6` 时遮罩内保留源片结构（动作、人物大小跟着原片走）。要「构图锁死 + 动作保真」用「遮罩 + 0.6」。
  - 已知副作用：静态矩形给多大，模型就把人画多大（框 240×196 时，源片 5% 的小人会被画成 12%）。人物尺寸不受 `denoise` 控制，只受遮罩轮廓控制 —— 要精确控尺寸必须逐帧剪影。
  - 证据：taskId=2121936755493130242（遮罩 + dn1）／2121937005268127746（无遮罩 + dn0.6）／2121937754895114241（遮罩 + dn0.6）。

## 工作流包复用 / 交付自检（check.mjs 是包内私有，不是通用校验器）

- **2026-11-19** 拿 `verified/QwenImage2.1-通用文生图-全精度` 改三视图时，`check.mjs` 直接报 4 个「提示词缺关键词」+ 画幅偏 9:16 —— 这些判据是**写死在该包里的**，换用途必然误报。
  - 症状：`[check] 失败：提示词缺关键词「挺立」「罗纹针织」「街角」「霓虹」`；`提醒：画幅比 2.250 偏离 9:16`。图本身结构无误（`build` 已 ok，实测 4 张正常出图）。
  - 根因：包内 `check.mjs` 第 5 节的关键词表与第 8 节的 9:16 目标比例是随包人设/画幅硬编码的。
  - 修法：复用包时把关键词改成新契约词（如 `三格 / 无头人台 / 背面全身 / 纯白背景`）、目标比例改成新画幅比（三栏 3:4 → 2.25），其余结构类判据（连线回指、控件数、红橙块、反广告）原样保留，别另写校验器。
  - 证据：`build` ok（nodes=9 links=8 red=3 orange=1）→ 改 check 后 `[check] ✓ 通过`；实跑 taskId=2123114410976432129 四张全落盘 1728×768。

## H3-Image 三视图 / 多参考图直连（MiniMaxH3ImageConditioning）

- **2026-11-26** 提示词里给中文文案**带上句号，模型会把句号一起画在包装上**。
  - 症状：左栏要求 `保质期：永久`，成图变成 `保质期：永久。`，多出一个句号。
  - 根因：条件节点 prompt 是逐字生效的排版文本，标点会被当成要印刷的内容。
  - 修法：写文案时**不带任何标点**，并在句末补 `with no punctuation after them`；改完同种子复跑即消。
  - 证据：taskId=2125711260749365249（多了句号）→ 2125711744268718081（干净）。

- **2026-11-26** 单张参考图时，**右栏背面会丢印刷细节**，且模型会把包装画成「纯白盒」。
  - 症状：只给正视图 + 一句 `white carton with blue band`，出图下半截全白，狗图/蓝腰线/规格行都没有。
  - 根因：单图参考下模型没有背面与侧面信息，会按「最简包装」补全；文本编码器更吃**逐项列出的印刷清单**，不吃概括词。
  - 修法：prompt 里逐项写死「白纸身 + 蓝色横带(白字) + 红字小标 + 狗照片 + 第二行蓝字 + 底部宽蓝带(白字) + 侧面营养表」，并显式加 `The carton is NOT blank and NOT plain white`；有干净的三视图/产品渲染图时优先用它当 `image_0`，别用视频截图。
  - **背面还要单独按「大众包装刻板印象」列清单**：营养表（带表格线）、条形码、二维码块、配料表/厂家地址等密集小字、底部蓝带。只写 `plain back panel` 模型会走「高端简约风」画成纯白；同时在 prompt 里允许 `Dense small packaging print is expected on the back and side panels`，别写 `no extra text`。
  - 证据：taskId=2125711744268718081（下半截白）→ 2125713387735449601（蓝带/狗图/规格全部回来）→ 2125715312958734337（背面改成密集印刷，双营养表 + 条码 + 红字头）。

- **2026-11-26** 中文标签词会被**近义改写**：`保质期` 被写成 `保质日期`。
  - 症状：左栏日期行第二行成了 `保质日期：2008.09.16`，数字全对、词错一个字。
  - 根因：图片模型的字形先验强于逐字复制，短词容易漂。
  - 修法：出现这类漂移时把词拆开强调（`保 质 期`）或在 prompt 里重复两次；只求「观众看懂梗」时也可接受。
  - 证据：taskId=2125713814048702466（`保质日期`）；未复跑。

## 音频 TTS / rhx 产物下载（SaveAudio · extOf）

- **2026-12-04** `rhx.mjs run` 拉 `SaveAudio` 产物时，`.flac` / `.mp3` / `.wav` 不在 `extOf()` 白名单里，会被默认存成 `.png`（内容其实是音频）。
  - 症状：`✓ 1 个产物 → .../tts_test_1.png（193.8 KB）`；文件头 `fLaC`，`ffprobe` 读 `duration=7.253333`。
  - 根因：`extOf()` 只匹配 `png|jpe?g|webp|mp4|webm|gif|zip`，未命中就回退 `png`；下载本身没问题。
  - 修法：白名单补 `flac|mp3|wav|m4a|ogg|aac`；已落盘的旧文件按文件头改名即可，不用重跑。
  - 证据：taskId=2128824136183795714（错存 `.png`）→ 修脚本后 taskId=2128824492842246145（正确 `.flac`，209.1 KB）。

## 命名对照（遇到新节点先查这里，再决定要不要试）

| 节点 | 输入字段 | 备注 |
|---|---|---|
| `ImageInvert` | `image` | 单数 |
| `ImageScale` | `image` | 单数 |
| `SaveImage` | `images` | 复数，且是 `[来源节点, 0]` |
| `LoadImage` | `image` | 只吃 `fileName`（`openapi/xxx.png`），不吃 URL |
| `LoadAudio` | `audio` | 只吃平台 `fileName`（哈希文件名），不吃 URL |
| `SaveAudio` | `audio` | 单数；`filename_prefix` 是控件 |
