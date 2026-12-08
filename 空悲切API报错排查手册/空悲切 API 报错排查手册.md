<a id="home"></a>
# 空悲切 API 报错排查手册
遇到报错时，复制报错里的一段英文（例如 Invalid image data），在本文里搜索，找到对应条目后按步骤操作。也可以先按状态码进入，再选具体问题。

客户端没显示具体报错的，去平台控制台的“使用日志”里查看完整报错。

按步骤做完仍不能用，联系管理员时提供：发生时间、模型名、使用的软件和版本、完整报错（遮住密钥）。不要发送完整 API Key、Cookie 或私人聊天内容。

## 按状态码查找
| 状态码 | 条目数 | 跳转 |
|---:|---:|:---|
| [200](#status-200) | 7 | [查看本码](#status-200) |
| [308](#status-308) | 2 | [查看本码](#status-308) |
| [400](#status-400) | 38 | [查看本码](#status-400) |
| [401](#status-401) | 15 | [查看本码](#status-401) |
| [402](#status-402) | 7 | [查看本码](#status-402) |
| [403](#status-403) | 20 | [查看本码](#status-403) |
| [404](#status-404) | 16 | [查看本码](#status-404) |
| [405](#status-405) | 1 | [查看本码](#status-405) |
| [408](#status-408) | 7 | [查看本码](#status-408) |
| [413](#status-413) | 4 | [查看本码](#status-413) |
| [418](#status-418) | 1 | [查看本码](#status-418) |
| [421](#status-421) | 1 | [查看本码](#status-421) |
| [422](#status-422) | 9 | [查看本码](#status-422) |
| [424](#status-424) | 3 | [查看本码](#status-424) |
| [429](#status-429) | 19 | [查看本码](#status-429) |
| [451](#status-451) | 3 | [查看本码](#status-451) |
| [499](#status-499) | 2 | [查看本码](#status-499) |
| [500](#status-500) | 31 | [查看本码](#status-500) |
| [501](#status-501) | 2 | [查看本码](#status-501) |
| [502](#status-502) | 14 | [查看本码](#status-502) |
| [503](#status-503) | 15 | [查看本码](#status-503) |
| [504](#status-504) | 8 | [查看本码](#status-504) |
| [520](#status-520) | 5 | [查看本码](#status-520) |
| [521](#status-521) | 4 | [查看本码](#status-521) |
| [522](#status-522) | 6 | [查看本码](#status-522) |
| [523](#status-523) | 2 | [查看本码](#status-523) |
| [524](#status-524) | 6 | [查看本码](#status-524) |
| [525](#status-525) | 2 | [查看本码](#status-525) |
| [526](#status-526) | 1 | [查看本码](#status-526) |
| [530](#status-530) | 1 | [查看本码](#status-530) |
| [550](#status-550) | 1 | [查看本码](#status-550) |
| [551](#status-551) | 1 | [查看本码](#status-551) |
| [552](#status-552) | 1 | [查看本码](#status-552) |
| [554](#status-554) | 1 | [查看本码](#status-554) |
| [555](#status-555) | 1 | [查看本码](#status-555) |
<a id="status-200"></a>
## 200 OK
　[返回首页](#home)
本节 7 个具体条目。
#### 本节条目索引
- [E200-01 — 图片格式不受支持（如 MPO）](#E200-01)
- [E200-02 — 图片数据损坏或读不出来](#E200-02)
- [E200-03 — 模型服务暂时用不了（Upstream service is temporarily unavailable）](#E200-03)
- [E200-04 — 平台连接模型时断线（connection termination）](#E200-04)
- [E200-05 — 服务器处理时出错（The server had an error）](#E200-05)
- [E200-06 — 使用额度到上限（usage limit has been reached）](#E200-06)
- [E200-07 — 内容被安全系统拦截（rejected by the safety system）](#E200-07)
<a id="E200-01"></a>
### E200-01 图片格式不受支持（如 MPO）
**按顺序做**
1. 用手机相册或电脑看图软件打开这张图，选择“另存为”或“导出”，保存成 JPG 或 PNG。MPO 是部分手机、相机拍出的多图合一格式，只改后缀名没有用。
2. 在客户端里删掉原来的图片附件，重新上传导出后的文件。
3. 先只发这一张图测试，成功后再加其他图片。
**还不能用：换一张普通截图（截图一般是标准 PNG）测试。截图也失败，就把原图格式和上传方式（拖入、粘贴还是链接）发给管理员。**
**典型报错（用于搜索）**
status_code=200, Unsupported image format: mpo.
<a id="E200-02"></a>
### E200-02 图片数据损坏或读不出来
**按顺序做**
1. 在本地双击打开这张图。打不开说明文件已损坏，重新下载或重新截图。
2. 能打开的，用看图软件“另存为”PNG 或 JPG 后重新上传；不要直接从网页复制粘贴图片。
3. 用的是图片链接的，先把图片下载到本地，再以文件方式上传。
**还不能用：发一张普通截图测试：截图能成功就继续换原图；截图也失败，把图片格式、大小和上传方式发给管理员。**
**典型报错（用于搜索）**
status_code=200, Invalid image data.
<a id="E200-03"></a>
### E200-03 模型服务暂时用不了（Upstream service is temporarily unavailable）
**按顺序做**
1. 关闭客户端的自动重试，不要连续点“重新生成”。
2. 在模型列表里换一个同分组的其他模型发一句话，能用就先用它继续聊。
3. 过一会儿再切回原模型，发一句短消息测试。
**还不能用：如果所有模型都报这句，先看群公告有没有维护通知；没有通知就把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=200, Upstream service is temporarily unavailable. Please retry later.
<a id="E200-04"></a>
### E200-04 平台连接模型时断线（connection termination）
**按顺序做**
1. 这是平台连接模型时线路断开，不用改自己的密钥或地址，直接重新发送一次。
2. 连续两次都这样，换同分组其他模型继续使用。
3. 生图、超长回复这类任务重发前，先在控制台使用日志看上一次有没有扣费，避免重复扣费。
**还不能用：把报错原文、时间和模型名发给管理员，说明“连续出现 connection termination”。**
**典型报错（用于搜索）**
status_code=200, upstream connect error or disconnect/reset before headers. reset reason: connection termination
<a id="E200-05"></a>
### E200-05 服务器处理时出错（The server had an error）
**按顺序做**
1. 原样重新发送一次。
2. 仍报错，就去掉最后一条消息里的附件或超长内容，发一句短消息测试。
3. 短消息能成功，说明是这次内容太大或太复杂，把长内容拆成几段分开发。
**还不能用：短消息也失败，换同分组其他模型；同时把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=200, The server had an error while processing your request. Sorry about that!
<a id="E200-06"></a>
### E200-06 使用额度到上限（usage limit has been reached）
**按顺序做**
1. 打开控制台，查看自己的余额和套餐剩余额度。
2. 如果自己的额度用完了：充值，或等套餐额度重置后再用。
3. 如果自己的额度还有：说明是这个模型的使用上限到了，换同分组其他模型继续使用。
**还不能用：额度正常、换模型也报这句，把余额页面截图和报错时间发给管理员。**
**典型报错（用于搜索）**
status_code=200, The usage limit has been reached
<a id="E200-07"></a>
### E200-07 内容被安全系统拦截（rejected by the safety system）
**按顺序做**
1. 看报错里 safety_violations 后面的类型（例如 sexual 是色情，violence 是暴力），删掉或改写这次消息里对应的内容。
2. 前面的聊天记录和预设也会一起被检查。开一个新对话，只发修改后的内容测试。
3. 改完再发，不要原样反复重发同一段内容。
**还不能用：确认内容正常、属于误判时，把报错里的类型和时间发给管理员申请核查。**
**典型报错（用于搜索）**
status_code=200, Your request was rejected by the safety system. If you believe this is an error, contact us at ***.***.com and include the request ID <追踪或账户ID>. safety_violations=[sexual].
status_code=200, Your request was rejected by the safety system. If you believe this is an error, contact us at ***.***.com and include the request ID <追踪或账户ID>.
status_code=200, Your request was rejected by the safety system. If you believe this is an error, contact us at ***.***.com and include the request ID <追踪或账户ID>. safety_violations=[sexual, violence].
<a id="status-308"></a>
## 308 Permanent Redirect
　[返回首页](#home)
本节 2 个具体条目。
#### 本节条目索引
- [E308-01 — 接口地址需要更换（status code 308）](#E308-01)
- [E308-02 — 接口地址需要更换（只返回 308）](#E308-02)
<a id="E308-01"></a>
### E308-01 接口地址需要更换（status code 308）
**按顺序做**
1. 打开客户端的 API 设置，把接口地址（Base URL）改成平台文档里写的当前地址，逐字核对，不要多加或少加 /v1。
2. 地址如果以 http:// 开头，而文档给的是 https://，改成 https://。
3. 保存后新建一个对话，发一句“你好”测试。
**还不能用：把你填写的接口地址（不要带密钥）发给管理员确认。**
**典型报错（用于搜索）**
status_code=308, bad response status code 308
<a id="E308-02"></a>
### E308-02 接口地址需要更换（只返回 308）
**按顺序做**
1. 对照平台最新公告确认地址，旧域名、备用域名可能已经停用。
2. 直接从文档复制地址粘贴，结尾不要带多余的斜杠或路径。
3. 用的是浏览器插件或手机 App 的，先更新到最新版本再试。
**还不能用：截图 API 设置页（遮住密钥）发给管理员。**
**典型报错（用于搜索）**
status_code=308
<a id="status-400"></a>
## 400 Bad Request
　[返回首页](#home)
本节 39 个具体条目。
#### 本节条目索引
- [E400-01 — 助手预填充或以 AI 消息结尾](#E400-01)
- [E400-02 — 向量/记忆功能调用了聊天模型](#E400-02)
- [E400-03 — 生图请求无法生成图片](#E400-03)
- [E400-04 — 请求里有不被接受的参数（invalid argument）](#E400-04)
- [E400-05 — 内容被模型方风控拦截（敏感信息 / DataInspectionFailed）](#E400-05)
- [E400-06 — contents 格式不对（must be an array of objects）](#E400-06)
- [E400-07 — 模型方拒绝了请求（没有写原因）](#E400-07)
- [E400-08 — 模型名不对（Invalid model ID）](#E400-08)
- [E400-09 — 输入内容超过模型能读的长度（input token count exceeds）](#E400-09)
- [E400-10 — 请求格式错误（只显示“请求错误(400)”）](#E400-10)
- [E400-11 — 联网搜索工具的位置参数为空（user_location）](#E400-11)
- [E400-12 — 最大回复长度设得太大（max_tokens）](#E400-12)
- [E400-13 — 工具调用格式不对（Invalid tool use format）](#E400-13)
- [E400-14 — 上下文太长（Context window is full / prompt is too long）](#E400-14)
- [E400-15 — 模型方请求失败（Console Go）](#E400-15)
- [E400-16 — 工具缺少参数说明（input_schema: Field required）](#E400-16)
- [E400-17 — 工具调用和结果没有配对](#E400-17)
- [E400-18 — 模型不接受 top_p 参数](#E400-18)
- [E400-19 — AI 消息末尾有多余空格或换行](#E400-19)
- [E400-20 — 图片链接打开不是图片](#E400-20)
- [E400-21 — 停止词设置不对（stop 必须是字符串）](#E400-21)
- [E400-22 — 最大回复长度是 0](#E400-22)
- [E400-23 — 缺少对话内容（messages: Field required）](#E400-23)
- [E400-24 — 请求结构不对（Improperly formed request）](#E400-24)
- [E400-25 — 消息内容是空的（text content blocks must contain non-whitespace text）](#E400-25)
- [E400-26 — 数据只传了一半（unexpected end of JSON input）](#E400-26)
- [E400-27 — 思考模式要求回传思考内容（reasoning_content）](#E400-27)
- [E400-28 — 缺少对话内容（contents is not specified）](#E400-28)
- [E400-29 — 模型不接受温度参数（temperature is deprecated）](#E400-29)
- [E400-30 — NAI 生图提示词不能有中文](#E400-30)
- [E400-31 — 消息里某段缺少文字（text: Field required）](#E400-31)
- [E400-32 — 内容被判定有网络安全风险](#E400-32)
- [E400-33 — 图片处理失败（Unable to process input image）](#E400-33)
- [E400-34 — 系统负载过高（excessive system load）](#E400-34)
- [E400-35 — 工具调用顺序不对（function call turn）](#E400-35)
- [E400-36 — 无法识别 Gemini 思考配置（thinking configuration）](#E400-36)
- [E400-37 — 温度和 top_p 不能同时设置](#E400-37)
- [E400-38 — Gemini 缺少思考签名（工具调用记录出错）](#E400-38)
<a id="E400-01"></a>
### E400-01 助手预填充或以 AI 消息结尾
**按顺序做**
1. 在酒馆（或酒馆变体）里关闭“续写预填充”，位置可参考下方配图。
2. 在预设最底部添加一条角色为“用户”的消息，保证发出去的最后一条是用户消息。
3. 新开一个对话测试。
**还不能用：检查预设最后一条的角色确实是“用户”而不是“AI 助手”。仍报错，把客户端名称、版本和预设截图发给管理员。**
酒馆关闭续写预填充、在预设底部添加用户消息的参考截图（不同版本界面可能略有不同）：
![手册配图](./图片/image1.png)
![手册配图](./图片/image2.png)
![手册配图](./图片/image3.png)
![手册配图](./图片/image4.png)
**典型报错（用于搜索）**
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"This model does not support assistant message prefill. The conversation must end with a user message."},"request_id":"<request_id>"} (request id: <request_id>)
status_code=400, assistant-prefill final message is not supported; last message must be user
status_code=400, This model does not support assistant message prefill. The conversation must end with a user message. (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
status_code=400, Requests ending with a model turn are not supported.
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"This model does not support assistant message prefill. The conversation must end with a user message."},"request_id":"<request_id>"}
<a id="E400-02"></a>
### E400-02 向量/记忆功能调用了聊天模型
**按顺序做**
1. 这是客户端的向量存储、记忆或知识库功能在调用一个只能聊天的模型。打开这类功能的设置，看它用的是哪个模型。
2. 把那里的模型换成平台提供的嵌入（embedding）模型；平台没有提供，就先关掉这个功能。
3. 改好后正常聊天测试。
**还不能用：把客户端名称和向量功能里选的模型名发给管理员，问平台是否提供嵌入模型。**
**典型报错（用于搜索）**
status_code=400, invalid request type, expected ****.GeminiChatRequest, got ****.GeminiBatchEmbeddingRequest
<a id="E400-03"></a>
### E400-03 生图请求无法生成图片
**按顺序做**
1. 把提示词改成直接描述画面：主体、场景、风格，例如“一只橘猫坐在窗台上，水彩风格”。
2. 删掉可能违反安全规则的内容，例如暴力、色情描写。
3. 确认选的是生图模型；用纯聊天模型发生图请求也可能被拒。
**还不能用：用一句简单无争议的提示词测试：能出图就继续调整原提示词；也不能出图，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=400, 您的请求无法用于生成图像。该请求可能因安全政策被拦截，或不适合进行图像生成。
status_code=400, Your request could not be used to generate an image. It may be blocked by safety policies or not suitable for image generation.
<a id="E400-04"></a>
### E400-04 请求里有不被接受的参数（invalid argument）
**按顺序做**
1. 用 Gemini 模型时，把客户端的接口格式改成 Gemini（也可能显示为 Google）。
2. 生成参数恢复默认：关掉 Top K、存在惩罚、频率惩罚等不常用参数，最大回复长度调小一些。
3. 新开对话、不带附件发一句“你好”；成功后再逐项加回设置，找出出错的那一项。
**还不能用：把模型名、接口格式和改过的参数截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, Request contains an invalid argument. (request id: <request_id>)
status_code=400, Request contains an invalid argument.
<a id="E400-05"></a>
### E400-05 内容被模型方风控拦截（敏感信息 / DataInspectionFailed）
**按顺序做**
1. 删改消息和聊天记录里的敏感内容。报错写明“百炼风控比较严”，这类模型对内容要求更严格。
2. 开新对话，只发修改后的内容测试，避免旧记录再次触发。
3. 正常内容也频繁被拦时，换同分组的其他模型。
**还不能用：确认属于误判时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, The request failed because the input may contain sensitive information. Request id: <request_id>
status_code=400, 上游原始错误信息:Error from provider (Alibaba): <400> ***.***.DataInspectionFailed: Input text data may contain inappropriate content. 翻译后的报错信息:百炼风控比较严,输入不能含有违规内容
<a id="E400-06"></a>
### E400-06 contents 格式不对（must be an array of objects）
**按顺序做**
1. 检查客户端接口格式：用 Gemini 模型就选 Gemini/Google 格式；已经是这个格式的，换成 OpenAI 兼容格式试一次。
2. 把客户端更新到最新版本。
3. 自己写代码调用的：contents 要写成列表，例如 [{"role":"user","parts":[{"text":"你好"}]}]，不能直接写一段文字。
**还不能用：把客户端名称、版本和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=400, contents must be an array of objects
<a id="E400-07"></a>
### E400-07 模型方拒绝了请求（没有写原因）
**按顺序做**
1. 新开对话，不带附件、不用预设，发一句“你好”。
2. 能成功：把预设、附件、工具一项一项加回去，加上哪项就报错，就先关掉那一项。
3. 不能成功：换同分组的其他模型试一次。
**还不能用：把模型名、时间和完整报错发给管理员。**
**典型报错（用于搜索）**
status_code=400, upstream rejected the request
<a id="E400-08"></a>
### E400-08 模型名不对（Invalid model ID）
**按顺序做**
1. 打开平台模型列表，复制模型名粘贴到客户端，不要手打。
2. 检查模型名前后有没有空格；带方括号前缀的（例如 [cli]）要和列表里完全一致。
3. 在客户端重新获取模型列表，从下拉框里选。
**还不能用：把你填写的模型名和令牌所在分组发给管理员。**
**典型报错（用于搜索）**
status_code=400, 400 Bad Request {"message":"Invalid model ID. Please select a different model to continue.","reason":"INVALID_MODEL_ID"} (request id: <request_id>)
<a id="E400-09"></a>
### E400-09 输入内容超过模型能读的长度（input token count exceeds）
**按顺序做**
1. 开新对话，把之前的剧情或内容总结成一段话发过去，不要带完整聊天记录。
2. 删掉用不到的世界书、超长预设和大文件附件。
3. 在客户端把“上下文长度”调小。
**还不能用：短对话也报这句，把模型名和客户端上下文设置截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, The input token count exceeds the maximum number of tokens allowed 1048576.
<a id="E400-10"></a>
### E400-10 请求格式错误（只显示“请求错误(400)”）
**按顺序做**
1. 打开控制台的使用日志，找到这条记录，看有没有更详细的英文报错；有的话复制到本文搜索。
2. 没有详细信息：新开对话，不带预设和附件，发一句“你好”。
3. 能成功就逐项加回预设、附件、插件，找到出错的那项关掉。
**还不能用：换同分组其他模型试；仍失败，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, 请求错误(400) (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E400-11"></a>
### E400-11 联网搜索工具的位置参数为空（user_location）
**按顺序做**
1. 在客户端关闭“联网搜索 / Web Search”工具后重试。
2. 需要联网搜索的：在工具设置里的位置（user_location）至少填一项，例如国家或城市；或者把这一项整个删掉，不要留成空的。
3. 更新客户端到最新版本。
**还不能用：把客户端名称、版本和工具设置截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, tools.8.web_search_20250305.user_location: At least one field must be specified.
<a id="E400-12"></a>
### E400-12 最大回复长度设得太大（max_tokens）
**按顺序做**
1. 把客户端的“最大回复长度 / max_tokens”改小，不要超过报错里写的数值（这里是 131072）。
2. 普通聊天不需要设到上限，改成常用值即可。
3. 保存后重新发送。
**还不能用：改小后仍报这句，把设置截图和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, '$.***.cbm.max_tokens' value must be less or equal than 131072;
<a id="E400-13"></a>
### E400-13 工具调用格式不对（Invalid tool use format）
**按顺序做**
1. 新开对话再试，旧对话里可能残留了格式不对的工具调用记录。
2. 关闭客户端的工具、插件或函数调用功能后测试。
3. 能用之后再逐个打开工具，找出出错的那个并保持关闭。
**还不能用：把客户端名称、版本和启用的工具列表发给管理员。**
**典型报错（用于搜索）**
status_code=400, 400 Bad Request {"message":"Invalid tool use format.","reason":"REQUEST_BODY_INVALID"} (request id: <request_id>)
<a id="E400-14"></a>
### E400-14 上下文太长（Context window is full / prompt is too long）
**按顺序做**
1. 开新对话，把前面的内容总结成一段，代替完整记录。原教程：删除前面几层，总结后更换窗口。
2. 精简预设、系统提示词和世界书，关闭用不到的工具；图片太多也会超，清理上下文里的图片。
3. 在客户端把上下文长度上限调小。
**还不能用：换一个上下文更长的模型；仍不行，把模型名和对话大概长度发给管理员。**
**典型报错（用于搜索）**
status_code=400, 上游原始错误信息:Context window is full. Reduce conversation history, system prompt, or tools. 翻译后的报错信息:上下文满了,要减少上下文
status_code=400, Context window is full. Reduce conversation history, system prompt, or tools. (request id: <request_id>)
status_code=400, prompt is too long (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E400-15"></a>
### E400-15 模型方请求失败（Console Go）
**按顺序做**
1. 重新发送一次。
2. 仍失败，换同分组的其他模型继续使用。
3. 新开对话发一句短消息，看看是不是这次内容导致的。
**还不能用：多次失败，把时间、模型名发给管理员，说明是“Console Go”报错。**
**典型报错（用于搜索）**
status_code=400, Error from provider (Console Go): Upstream request failed
<a id="E400-16"></a>
### E400-16 工具缺少参数说明（input_schema: Field required）
**按顺序做**
1. 关闭客户端里的自定义工具或 MCP 工具后重试。
2. 自己写的工具：每个工具都要填 input_schema（参数说明）；没有参数也要写成 {"type":"object","properties":{}}。
3. 更新客户端或插件版本。
**还不能用：把出错的工具名称和客户端版本发给管理员。**
**典型报错（用于搜索）**
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"***.***.custom.input_schema: Field required"},"request_id":"<request_id>"} (request id: <request_id>)
<a id="E400-17"></a>
### E400-17 工具调用和结果没有配对
**按顺序做**
1. 按报错提示新开对话，旧对话里有不完整的工具调用记录。
2. 需要保留旧对话的：删除最近几条带工具调用的消息，再发送。
3. 工具运行时不要中途点停止，否则容易留下只有“调用”没有“结果”的记录。
**还不能用：新对话也报这句，先关闭工具功能测试，并把客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=400, Tool use/result messages are not paired correctly. Start a new chat or retry without stale tool history. (request id: <request_id>)
<a id="E400-18"></a>
### E400-18 模型不接受 top_p 参数
**按顺序做**
1. 在客户端生成参数里关闭 Top P，或删除 top_p。
2. 找不到关闭开关的，换一个不带 Top P 的预设，或把客户端更新到最新版本。
3. 保存后重新发送。
**还不能用：把客户端参数页截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, `top_p` is deprecated and not supported by this model. Remove `top_p` from your request. (request id: <request_id>)
<a id="E400-19"></a>
### E400-19 AI 消息末尾有多余空格或换行
**按顺序做**
1. 关闭续写或预填充功能（同 E400-01）；需要保留的，删掉预填充内容末尾的空格和空行。
2. 酒馆用户：检查预设最后一条 AI 消息末尾是否有空行，删掉。
3. 新开对话测试。
**还不能用：把客户端版本和预设截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"messages: final assistant content cannot end with trailing whitespace"},"request_id":"<request_id>"} (request id: <request_id>)
<a id="E400-20"></a>
### E400-20 图片链接打开不是图片
**按顺序做**
1. 你给的是图片链接，但下载下来不是图片，可能是网页、登录页或已失效链接。在浏览器里打开链接，确认能直接看到图片。
2. 改成先把图片下载到本地，再以文件方式上传。
3. 图片格式用 JPG、PNG 或 WebP。
**还不能用：换一张图片测试；仍失败，向管理员说明图片来源（不要发带登录信息的链接）。**
**典型报错（用于搜索）**
status_code=400, Downloaded response does not contain a valid JPG, PNG, WebP, or ICO image.
<a id="E400-21"></a>
### E400-21 停止词设置不对（stop 必须是字符串）
**按顺序做**
1. 在客户端找到“停止序列 / Stop Sequences / 自定义停止词”，删掉里面的空项。
2. 用不到的话就全部清空，或关闭这个功能。
3. 保存后重新发送。
**还不能用：把停止序列设置截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, stop 必须是字符串或非空字符串数组
<a id="E400-22"></a>
### E400-22 最大回复长度是 0
**按顺序做**
1. 把客户端的“最大回复长度 / max_tokens”改成大于 0 的数，例如 4096(这个max_token最大一般都支持65536,但是传入时设置30000左右即可,一般不会触发报错,也不会导致输出截断)。
2. 检查是不是设成了 0 或留空了。
3. 保存后重新发送。
**还不能用：已经改了仍报 0，更新客户端，并把设置截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, Validation: Max completion tokens must be greater than 0, got 0
<a id="E400-23"></a>
### E400-23 缺少对话内容（messages: Field required）
**按顺序做**
1. 检查接口格式：Claude 模型选 Claude/Anthropic 格式，OpenAI 兼容模型选 OpenAI 格式,Gemini模型选择Gemini格式。格式选错会缺少 messages 字段。
2. 新开对话，确认至少有一条你输入的消息再发送。
3. 更新客户端到最新版本。
**还不能用：把接口格式和客户端版本发给管理员。**
**典型报错（用于搜索）**
status_code=400, messages: Field required
<a id="E400-24"></a>
### E400-24 请求结构不对（Improperly formed request）
**按顺序做**
1. 新开对话，不带预设、附件、工具，发一句“你好”。
2. 能成功就逐项加回预设、附件、工具，找到报错的那一项。
3. 换接口格式试一次：Claude 模型优先用 Claude/Anthropic 格式。
**还不能用：把客户端名称、接口格式和出错时开着的功能发给管理员。**
**典型报错（用于搜索）**
status_code=400, 400 Bad Request {"message":"Improperly formed request.","reason":"REQUEST_BODY_INVALID"} (request id: <request_id>)
<a id="E400-25"></a>
### E400-25 消息内容是空的（text content blocks must contain non-whitespace text）
**按顺序做**
1. 不要发空消息，或只有空格、换行的消息。
2. 检查预设里有没有空条目（只有标题没有内容），删除或填上内容。
3. 删掉聊天记录里空白的消息再发。
**还不能用：新开对话也报这句，把预设导出发给管理员。**
**典型报错（用于搜索）**
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"messages: text content blocks must contain non-whitespace text"},"request_id":"<request_id>"} (request id: <request_id>)
<a id="E400-26"></a>
### E400-26 数据只传了一半（unexpected end of JSON input）
**按顺序做**
1. 重新发送一次，数据可能在传输中断开了。
2. 网络不稳的，换稳定网络，或换掉代理软件里不稳定的节点。
3. 附件很大的，先压缩或分批发送。
**还不能用：短消息也报这句，把时间和客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=400, unexpected end of JSON input
<a id="E400-27"></a>
### E400-27 思考模式要求回传思考内容（reasoning_content）
**按顺序做**
1. 新开对话再试，旧对话里的思考内容没有被带回去。
2. 在客户端打开“保留 / 回传思考内容（reasoning）”的选项；没有这个选项，就换该模型不带 thinking 的版本。
3. 更新客户端到最新版本。
**还不能用：把客户端名称、版本和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, The `reasoning_content` in the thinking mode must be passed back to the API.
status_code=400, Error: Current provider response failed: The `reasoning_content` in the thinking mode must be passed back to the API.
<a id="E400-28"></a>
### E400-28 缺少对话内容（contents is not specified）
**按顺序做**
1. 接口格式选了 Gemini/Google或Claude，但客户端没按这个格式发内容。先更新客户端，或切换成 OpenAI 兼容格式试一次。
2. 确保对话里至少有一条你发的消息。
3. 新开对话测试。
**还不能用：把客户端名称、版本和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=400, * ***.contents: contents is not specified
<a id="E400-29"></a>
### E400-29 模型不接受温度参数（temperature is deprecated）
**按顺序做**
1. 在客户端生成参数里关闭“温度 / Temperature”,部分客户端会使用温度计的小图标样式作为展示，或删除 temperature。
2. 找不到关闭开关的，换一个不带温度设置的预设，或更新客户端。
3. 保存后重新发送。
**还不能用：把客户端参数页截图发给管理员。**
**典型报错（用于搜索）**
status_code=400, `temperature` is deprecated for this model. (request id: <request_id>)
status_code=400, `temperature` is deprecated for this model.
<a id="E400-30"></a>
### E400-30 NAI 生图提示词不能有中文
**按顺序做**
1. 把生图提示词全部改成英文，逗号、括号也用半角符号。
2. 可以先用翻译软件把中文描述翻成英文标签，例如 1girl, long hair, smile。
3. 检查负面提示词和角色名里有没有中文或全角符号。
4. 检查是否有内置提示词或切换nai-5系列的生图模型,该报错只在4.5或4系列存在.
**还不能用：把提示词（不含隐私）发给管理员。**
**典型报错（用于搜索）**
status_code=400, 字段 'prompt' 不能包含中文、全角字符或其他 CJK 字符，请改用英文提示词。请查看文档了解 NAI payload 请求格式。
<a id="E400-31"></a>
### E400-31 消息里某段缺少文字（text: Field required）
**按顺序做**
1. 删掉最后一条消息，重新输入。
2. 发图片时同时写上一句文字。
3. 更新客户端；仍有问题就换接口格式试一次。
**还不能用：把客户端名称、版本和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=400, {"type":"error","error":{"type":"invalid_request_error","message":"***.***.***.***.***.text: Field required"},"request_id":"<request_id>"}
<a id="E400-32"></a>
### E400-32 内容被判定有网络安全风险
**按顺序做**
1. 如果是正常的学习、防护或排查自己系统的需求，写清楚用途和背景后重新提问，删掉针对具体目标的攻击内容。
2. 开新对话测试，避免旧内容重复触发。
3. 正规安全工作需要授权的，按报错提示的方式申请。
**还不能用：确认属于误判时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, This content was flagged for possible cybersecurity risk. If this seems wrong, try rephrasing your request. To get authorized for security work, join the Trusted Access for Cyber program: https://***.com/***
<a id="E400-33"></a>
### E400-33 图片处理失败（Unable to process input image）
**按顺序做**
1. 把图片重新导出为 PNG 或 JPG，缩小尺寸后再上传。
2. 换一张普通截图测试能否识别。
3. 去掉图片只发文字，确认文字部分正常。
**还不能用：截图也失败，把模型名和图片格式发给管理员。**
**典型报错（用于搜索）**
status_code=400, Unable to process input image. Please retry or report in https://***.google/***/***
<a id="E400-34"></a>
### E400-34 系统负载过高（excessive system load）
**按顺序做**
1. 等一会儿再发，期间关闭自动重试。
2. 换同分组其他模型继续使用。
3. 暂停多开窗口和批量任务，减少同时发出的请求。
**还不能用：长时间一直这样，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=400, excessive system load
<a id="E400-35"></a>
### E400-35 工具调用顺序不对（function call turn）
**按顺序做**
1. 切换到 Gemini 格式，并清理上一轮对话后重试。
2. 删除最近一轮带工具调用的消息，或直接新开对话。
3. 暂时关闭工具或插件。
**还不能用：把客户端名称和启用的工具列表发给管理员。**
**典型报错（用于搜索）**
Please ensure that function call turn comes immediately after a user turn or after a function response turn.
<a id="E400-36"></a>
### E400-36 无法识别 Gemini 思考配置（thinking configuration）
**按顺序做**
1. 原教程：切换到 Gemini 格式后重试。
2. 核对模型名和平台列表完全一致，特别是带 -thinking 后缀的版本。
3. 关闭客户端里的“思考预算 / 推理强度”设置再试。
**还不能用：把模型名和接口格式发给管理员。**
**典型报错（用于搜索）**
does not have a known Gemini thinking configuration
<a id="E400-37"></a>
### E400-37 温度和 top_p 不能同时设置
**按顺序做**
1. 在客户端关闭 Top P 或温度其中一个，两个只能留一个。
2. 新模型大多不支持 Top P 和存在惩罚等参数，建议只留温度，其他都关掉。
3. 保存后重新发送。
**还不能用：把客户端参数页截图发给管理员。**
**典型报错（用于搜索）**
Chat Completion API temperature and top_p cannot both be specified for this model. Please use only one.
<a id="E400-38"></a>
### E400-38 Gemini 缺少思考签名（工具调用记录出错）
**按顺序做**
1. 删掉对话里有问题的工具调用记录（调用工具和工具返回结果的那几条），再重新发送。不用去翻是从哪里开始换的模型，重点是工具调用记录。记录太多删不干净，就新开一个对话。
2. 把客户端模型设置里的「接口格式」或「API 格式」改成「Gemini」并保存，不要用「OpenAI 兼容」。OpenAI 兼容格式不会带回思考签名，用它调工具还会再报这个错。
3. 之后这个对话一直用同一个 Gemini 模型，不要中途换模型。想换模型就新开对话。只聊天、不用工具的对话不会出这个错。
**还不能用：在新对话里用 Gemini 格式、全程不换模型仍然报错，把客户端名称、接口格式设置截图和完整报错发给管理员。**
**典型报错（用于搜索）**
Gemini 工具调用失败：当前对话缺少思考签名
Function call is missing a thought_signature in functionCall parts
<a id="status-401"></a>
## 401 Unauthorized
　[返回首页](#home)
本节 15 个具体条目。
#### 本节条目索引
- [E401-01 — 令牌无效（Invalid token / Invalid API key）](#E401-01)
- [E401-02 — 余额不足（Insufficient balance，401）](#E401-02)
- [E401-03 — 平台数据库出错（数据库查询出错）](#E401-03)
- [E401-04 — 身份验证失败（只显示 401）](#E401-04)
- [E401-05 — 没有可用的模型账号（All available accounts exhausted，401）](#E401-05)
- [E401-06 — 模型方拒绝了访问（Request blocked by upstream provider）](#E401-06)
- [E401-07 — 平台连接模型的登录凭据失效（OAuth / invalid credentials）](#E401-07)
- [E401-08 — 服务暂时不可用（Service temporarily unavailable，401）](#E401-08)
- [E401-09 — 身份验证失败（只显示 openai_error）](#E401-09)
- [E401-10 — 身份验证未通过（Authentication failed）](#E401-10)
- [E401-11 — API Key 已停用（API key disabled）](#E401-11)
- [E401-12 — 平台连接模型时认证失败（Upstream authentication failed）](#E401-12)
- [E401-13 — 模型不支持当前接口格式（not supported for format openai）](#E401-13)
- [E401-14 — 找不到对应用户（User not found）](#E401-14)
- [E401-15 — 登录授权已失效（OAuth revoked / token invalidated）](#E401-15)
<a id="E401-01"></a>
### E401-01 令牌无效（Invalid token / Invalid API key）
**按顺序做**
1. 去控制台令牌页面，复制一个状态为“启用”的令牌，粘贴到客户端的 API Key 一栏。
2. 检查粘贴时有没有多出空格、换行，或漏掉开头的字符。
3. 确认接口地址是本平台的地址。用别家的密钥连本平台，或用本平台的密钥连别家，都会报这个错。
**还不能用：在控制台新建一个令牌再试；仍失败，把令牌名称（不是令牌本身）和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, Invalid token (request id: <request_id>)
status_code=401, Authentication Fails, Your api key: <密钥已脱敏> is invalid
status_code=401, Incorrect API key provided. For details, see: https://***.com/***/***/***
<a id="E401-02"></a>
### E401-02 余额不足（Insufficient balance，401）
**按顺序做**
1. 打开控制台查看余额。
2. 自己余额不足：充值后再试。
3. 自己余额充足：说明是平台连接这个模型的账号余额不足，换同分组其他模型继续使用。
**还不能用：把余额截图、时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=401, Insufficient balance. Manage your billing here: https://***.ai/***/***/***
status_code=401, Insufficient balance. Manage your billing here: https://***.***.ai/***/***/***
<a id="E401-03"></a>
### E401-03 平台数据库出错（数据库查询出错）
**按顺序做**
1. 这是平台内部数据库的问题，不是你的令牌填错了，不用反复换令牌。
2. 等几分钟再发一次。
3. 看群公告有没有维护通知。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, 无效的令牌，数据库查询出错，请联系管理员 (request id: <request_id>)
<a id="E401-04"></a>
### E401-04 身份验证失败（只显示 401）
**按顺序做**
1. 在控制台检查令牌：是否启用、是否过期、令牌额度是否用完；重新复制粘贴一次。
2. 换同分组其他模型试：其他模型正常，说明是这个模型的线路问题，不是你的令牌。
3. 其他模型也失败，新建一个令牌替换。
**还不能用：把令牌名称、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, bad response status code 401 (request id: <request_id>) (request id: <request_id>)
status_code=401, bad response status code 401 (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E401-05"></a>
### E401-05 没有可用的模型账号（All available accounts exhausted，401）
**按顺序做**
1. 平台连接这个模型的账号暂时都用不了，和你的令牌无关。换同分组其他模型继续使用。
2. 关闭自动重试，过一段时间再用原模型。
3. 留意群公告里的恢复通知。
**还不能用：长时间没恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, All available accounts exhausted
<a id="E401-06"></a>
### E401-06 模型方拒绝了访问（Request blocked by upstream provider）
**按顺序做**
1. 换同分组其他模型继续使用。
2. 开新对话发一句普通消息，看看是不是特定内容被拦。
3. 普通消息也失败，等管理员处理后再用这个模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, Request blocked by upstream provider.
<a id="E401-07"></a>
### E401-07 平台连接模型的登录凭据失效（OAuth / invalid credentials）
**按顺序做**
1. 这里的 OAuth 是平台连接模型用的登录凭据，不是你的 API Key，不用改自己的设置。换同分组其他模型继续使用。
2. 关闭自动重试，避免一直失败。
3. 等管理员更新凭据后再用原模型。
**还不能用：把模型名、时间和报错原文发给管理员。**
**典型报错（用于搜索）**
status_code=401, Oauth token is not valid
status_code=401, Request had invalid authentication credentials. Expected OAuth 2 access token, login cookie or other valid authentication credential. See https://***.com/***/***/***/***
status_code=401, Invalid or expired credentials (auth_kind=bearer, x_xai_token_auth=xai-grok-cli, upstream=PermissionDenied, reason=no auth context)
<a id="E401-08"></a>
### E401-08 服务暂时不可用（Service temporarily unavailable，401）
**按顺序做**
1. 这条带 401，先在控制台确认令牌是启用状态、没有过期。
2. 令牌正常就换同分组其他模型。
3. 稍后再用原模型发一句短消息测试。
**还不能用：把时间、模型名和令牌名称发给管理员。**
**典型报错（用于搜索）**
status_code=401, Service temporarily unavailable. Please try again later or contact the administrator.
<a id="E401-09"></a>
### E401-09 身份验证失败（只显示 openai_error）
**按顺序做**
1. 从控制台重新复制令牌到客户端，确认没有多余空格。
2. 检查接口地址是本平台的，接口格式和模型对得上。
3. 换同分组其他模型测试：其他模型正常，就是这个模型线路的问题，等管理员处理。
**还不能用：在控制台使用日志里找到这条记录，截图发给管理员。**
**典型报错（用于搜索）**
status_code=401, openai_error
<a id="E401-10"></a>
### E401-10 身份验证未通过（Authentication failed）
**按顺序做**
1. 重新复制令牌，确认粘贴完整。
2. 在控制台确认令牌是启用状态，并且令牌允许使用当前模型（令牌可以设置只能用部分模型）。
3. 新建一个令牌替换测试。
**还不能用：把令牌名称、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, Authentication failed (request id: <request_id>)
status_code=401, 身份验证失败。
<a id="E401-11"></a>
### E401-11 API Key 已停用（API key disabled）
**按顺序做**
1. 去控制台令牌页面，看这个令牌是不是被停用了；停用了就重新启用，或新建一个。
2. 令牌过期或令牌额度用完也会自动停用，检查有效期和额度设置。
3. 控制台显示令牌一切正常的，就是平台连接模型的密钥被停用了，换同分组其他模型。
**还不能用：令牌不是你停用的、又无法启用，把令牌名称发给管理员。**
**典型报错（用于搜索）**
status_code=401, API key is disabled
status_code=401, API key disabled (request id: <request_id>)
<a id="E401-12"></a>
### E401-12 平台连接模型时认证失败（Upstream authentication failed）
**按顺序做**
1. 这是平台连接模型的账号认证失败，你的令牌没有问题。换同分组其他模型继续使用。
2. 关闭自动重试。
3. 报错写了“请联系管理员”，按下一项把信息发给管理员。
**还不能用：把模型名、时间和报错原文发给管理员。**
**典型报错（用于搜索）**
status_code=401, Upstream authentication failed. (request id: <request_id>) (request id: <request_id>)
status_code=401, Upstream authentication failed. (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
status_code=401, Upstream authentication failed. Please contact the administrator.
<a id="E401-13"></a>
### E401-13 模型不支持当前接口格式（not supported for format openai）
**按顺序做**
1. 把客户端接口格式从 OpenAI 换成该模型支持的其他格式，例如 Claude/Anthropic 或Gemini/Google格式。
2. 不确定支持什么格式，先看平台文档里的模型说明(通常模型名字就对标着格式,除了Gemini和Claude外的模型通常都使用OpenAI格式)。
3. 或者换一个支持 OpenAI 格式的模型。
**还不能用：把模型名和你试过的格式发给管理员。**
**典型报错（用于搜索）**
    ``text
    status_code=401, Model claude-opus-4-6  is not supported for format openai
    ``
    ``text
    status_code=401, Model gemini-3.8-flash  is not supported for format openai
    ``
<a id="E401-14"></a>
### E401-14 找不到对应用户（User not found）
**按顺序做**
1. 登录控制台重新复制令牌。账号换过或注销过，旧令牌会失效。
2. 确认接口地址是本平台的。
3. 新建一个令牌替换；令牌确认正常的，换同分组其他模型试试。
**还不能用：把你的账号用户名（不是密码）和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, User not found.
<a id="E401-15"></a>
### E401-15 登录授权已失效（OAuth revoked / token invalidated）
**按顺序做**
1. 平台连接模型的登录已经失效，和你的令牌无关。换同分组其他模型。
2. 如果你是在客户端里自己登录账号使用的，按提示重新登录。
3. 等管理员重新授权后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=401, OAuth access token has been revoked. (request id: <request_id>)
status_code=401, Your authentication token has been invalidated. Please try signing in again.
<a id="status-402"></a>
## 402 Payment Required
　[返回首页](#home)
本节 7 个具体条目。
#### 本节条目索引
- [E402-01 — 余额不足（Insufficient Balance，402）](#E402-01)
- [E402-02 — 这次请求费用超过可用额度（fewer max_tokens）](#E402-02)
- [E402-03 — 套餐 5 小时额度用完](#E402-03)
- [E402-04 — 需要付费（只显示 402）](#E402-04)
- [E402-05 — 没有生效的套餐](#E402-05)
- [E402-06 — 服务暂时不可用（Service temporarily unavailable，402）](#E402-06)
- [E402-07 — 需要付费（只显示 openai_error）](#E402-07)
<a id="E402-01"></a>
### E402-01 余额不足（Insufficient Balance，402）
**按顺序做**
1. 打开控制台，查看余额和套餐剩余额度。
2. 自己余额不足：充值后再试。
3. 自己余额充足：说明平台连接这个模型的账号没钱了，换同分组其他模型。
**还不能用：把余额截图、时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=402, Insufficient Balance
status_code=402, Grok Build usage balance exhausted
status_code=402, {"detail":{"error":"余额不足，请充值后重试"}}
status_code=402, 余额不足，请充值后重试 (request id: <request_id>)
<a id="E402-02"></a>
### E402-02 这次请求费用超过可用额度（fewer max_tokens）
**按顺序做**
1. 把客户端的“最大回复长度 / max_tokens”调小到报错里 can only afford 后面的数字以下。例如报错写 46417，就设成 40000。
2. 同时缩短上下文，降低这次请求的预估费用。
3. 仍不行就换同分组其他模型。
**还不能用：把报错原文发给管理员，这类问题需要平台补充模型方的额度。**
**典型报错（用于搜索）**
status_code=402, This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 46417. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit ({"provider_name":null,"previous_errors":[{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 51059. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 51059. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 51059. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 51059. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 51059. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"}]})
status_code=402, This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 30635. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit ({"provider_name":null,"previous_errors":[{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 30635. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 30635. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 30635. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"},{"code":402,"message":"This request requires more credits, or fewer max_tokens. You requested up to 65536 tokens, but can only afford 30635. To increase, visit https://***.ai/***/***/***/*** and adjust the key's monthly limit"}]})
<a id="E402-03"></a>
### E402-03 套餐 5 小时额度用完
**按顺序做**
1. 先看控制台：你买的是有时间窗口限额的套餐，就等窗口重置后再用。
2. 自己的套餐正常的，是平台连接的模型套餐到了上限，换同分组其他模型。(通常是平台账号的套餐窗口额度使用完了,可以先行打开监控查看具体情况,如果模型状态良好可以稍等几分钟后重试)
3. 关闭自动重试，避免一直失败。
监控地址:https://model-status.kbq.de5.net/
监控cf地址:https://kbq-model-status.sharkielab.com/
**还不能用：把套餐页截图和时间发给管理员。**
**典型报错（用于搜索）**
status_code=402, 5-hour rate limit exceeded for your plan ($20.00/5h). Top up balance to continue. (request id: <request_id>) (request id: <request_id>)
<a id="E402-04"></a>
### E402-04 需要付费（只显示 402）
**按顺序做**
1. 在控制台查看余额，以及套餐是否到期。
2. 自己的余额和套餐都正常，换同分组其他模型。
3. 稍后再用原模型发一句短消息测试。
**还不能用：把余额截图、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=402, bad response status code 402 (request id: <request_id>) (request id: <request_id>)
<a id="E402-05"></a>
### E402-05 没有生效的套餐
**按顺序做**
1. 检查是否使用的是本站的URL和key(秘钥)
2. 确认选择的模型是否是本站模型,还是选择了官方渠道的模型.
3. 确认使用的是本站的模型和URL后联系管理员补充该模型的额度
**典型报错（用于搜索）**
status_code=402, 当前账户暂无生效套餐，请前往钱包页面激活订阅 (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E402-06"></a>
### E402-06 服务暂时不可用（Service temporarily unavailable，402）
**按顺序做**
1. 这条带 402，先查控制台余额是否正常。
2. 余额正常就换同分组其他模型。
3. 原模型稍后再试。
**还不能用：把余额截图、时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=402, Service temporarily unavailable. Please try again later or contact the administrator.
<a id="E402-07"></a>
### E402-07 需要付费（只显示 openai_error）
**按顺序做**
1. 在控制台查看余额。
2. 打开控制台使用日志，找到这条记录看详细说明。
3. 余额正常就换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=402, openai_error
<a id="status-403"></a>
## 403 Forbidden
　[返回首页](#home)
本节 20 个具体条目。
#### 本节条目索引
- [E403-01 — 账户额度不足（余额不足 / 用户额度不足）](#E403-01)
- [E403-02 — 平台连接的 Google 项目未开通服务](#E403-02)
- [E403-03 — 请求违反使用政策被拦截](#E403-03)
- [E403-04 — 平台连接账号权限不足（Permission denied on resource project）](#E403-04)
- [E403-05 — 没有权限使用这个分组（无权访问 xx 分组）](#E403-05)
- [E403-06 — 访问被拒绝（只显示 403）](#E403-06)
- [E403-07 — 令牌所属分组已停用或删除](#E403-07)
- [E403-08 — 访问被拒绝（status 403）](#E403-08)
- [E403-09 — 分组只允许 Claude Code 使用](#E403-09)
- [E403-10 — 访问被拒绝（只显示 openai_error）](#E403-10)
- [E403-11 — 模型已被禁用（is banned）](#E403-11)
- [E403-12 — 平台连接账号缺少订阅资格（Gemini Code Assist）](#E403-12)
- [E403-13 — 没有可用的模型账号（All available accounts exhausted，403）](#E403-13)
- [E403-14 — 模型方拒绝平台访问（chat endpoint denied）](#E403-14)
- [E403-15 — 服务暂时不可用（Service temporarily unavailable，403）](#E403-15)
- [E403-16 — 平台连接账号被模型方停用（violation of Terms of Service）](#E403-16)
- [E403-17 — 余额不够预扣这次费用（预扣费额度失败）](#E403-17)
- [E403-18 — 平台连接账号的额度全部用完（所有账号配额已耗尽）](#E403-18)
- [E403-19 — 会话被网络安全策略屏蔽](#E403-19)
- [E403-20 — 当前分组不能生图](#E403-20)
<a id="E403-01"></a>
### E403-01 账户额度不足（余额不足 / 用户额度不足）
**按顺序做**
1. 这是你自己的账户余额不足（报错里显示了你的剩余额度），去控制台充值。
2. 也检查令牌额度：令牌设了额度上限的，用完也会报这个，在令牌页调高或改为不限额度。
3. 充值后重新发送。
**还不能用：充值后仍报这句，把充值记录和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, 余额不足，请及时充值 (request id: <request_id>)
status_code=403, 用户额度不足, 剩余额度: ¥-0.002384 (request id: <request_id>)
<a id="E403-02"></a>
### E403-02 平台连接的 Google 项目未开通服务
**按顺序做**
1. 这是平台连接 Google 账号的配置问题，你不需要改设置。换同分组其他模型。
2. 关闭自动重试，原样重发不会好。
3. 等管理员开通后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, Gemini for Google Cloud API has not been used in project auto before or it is disabled. Enable it by visiting https://***.com/***/***/***/***?project=*** then retry. If you enabled this API recently, wait a few minutes for the action to propagate to our systems and retry.
<a id="E403-03"></a>
### E403-03 请求违反使用政策被拦截
**按顺序做**
1. 删改消息中违反使用政策的内容。
2. 新开对话测试，聊天记录和预设也会被一起审核。
3. 正常内容被拦时，不要原样反复重发，记下时间。
**还不能用：属于误判的，把时间和模型名发给管理员申诉。**
**典型报错（用于搜索）**
status_code=403, This request was rejected because it violates our usage policies.
status_code=403, 请求违反使用政策，已被拦截。 (request id: <request_id>) (request id: <request_id>)
status_code=403, 内容审计命中风险规则，请调整输入后重试
status_code=403, Content policy violation: {"code":"permission-denied","error":"Content violates usage guidelines. Failed check: SAFETY_CHECK_TYPE_CSAM"}
status_code=403, Content violates usage guidelines. Failed check: SAFETY_CHECK_TYPE_CSAM
<a id="E403-04"></a>
### E403-04 平台连接账号权限不足（Permission denied on resource project）
**按顺序做**
1. 这是平台连接模型的项目权限问题，和你的令牌无关。换同分组其他模型继续使用。
2. 不用新建或更换自己的令牌。
3. 等管理员修复权限后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, Permission denied on resource project <项目ID>.
<a id="E403-05"></a>
### E403-05 没有权限使用这个分组（无权访问 xx 分组）
**按顺序做**
1. 去控制台令牌页面编辑这个令牌，把分组改成你有权限的分组，例如 default/auto。
2. 或者在客户端换用一个属于可用分组的令牌。
3. 确保你选择的分组是还存在的且属于你的账号权限分组。
**还不能用：把令牌名称和分组名发给管理员。**
**典型报错（用于搜索）**
status_code=403, 无权访问 notion渠道claude 分组 (request id: <request_id>)
status_code=403, API Key 所属专属分组不再允许当前用户使用
status_code=403, 无权访问 vip1 分组 (request id: <request_id>)
status_code=403, 无权访问 GPT狂欢分组 分组 (request id: <request_id>)
<a id="E403-06"></a>
### E403-06 访问被拒绝（只显示 403）
**按顺序做**
1. 在控制台模型列表里确认这个模型在你令牌的分组里。
2. 新开对话发一句普通消息，排除内容被拦。
3. 换同分组其他模型测试。
**还不能用：把模型名、分组和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, bad response status code 403
<a id="E403-07"></a>
### E403-07 令牌所属分组已停用或删除
**按顺序做**
1. 去控制台新建一个令牌，选择现在可用的分组。
2. 把新令牌粘贴到客户端，替换旧令牌。
3. 停用或删除旧令牌，避免以后误用。
**还不能用：想继续用原分组，问管理员它是否还会开放。**
**典型报错（用于搜索）**
status_code=403, API Key 所属分组已停用
status_code=403, API Key 所属分组已删除
<a id="E403-08"></a>
### E403-08 访问被拒绝（status 403）
**按顺序做**
1. 核对接口地址：地址填错到别的网站也可能返回 403，按文档原样填写。
2. 新开对话发一句普通消息，排除内容问题。
3. 换同分组其他模型测试。
**还不能用：把接口地址（不带密钥）、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, status 403
<a id="E403-09"></a>
### E403-09 分组只允许 Claude Code 使用
**按顺序做**
1. 这个分组只允许 Claude Code 命令行工具使用。你用的是酒馆等其他客户端的话，换一个不限制客户端的分组。
2. 在控制台新建令牌，选其他分组，再填到客户端里。
3. 一定要用这个分组的，改用 Claude Code 连接。
**还不能用：不清楚哪些分组可用，问管理员。**
**典型报错（用于搜索）**
status_code=403, This group is restricted to Claude Code clients (request id: <request_id>) (request id: <request_id>)
status_code=403, 本服务已开启仅允许 Claude Code CLI 访问，禁止除 Claude Code CLI 外的第三方客户端访问。 (request id: <request_id>) (request id: <request_id>)
<a id="E403-10"></a>
### E403-10 访问被拒绝（只显示 openai_error）
**按顺序做**
1. 打开控制台使用日志，找到这条记录看详细原因。
2. 核对令牌分组里有没有这个模型。
3. 换同分组其他模型测试。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=403, openai_error
<a id="E403-11"></a>
### E403-11 模型已被禁用（is banned）
**按顺序做**
1. 这个模型已禁用，从控制台模型列表里重新选一个可用模型。
2. 客户端里保存的旧模型名也要换掉，避免下次再选到。
3. 不要反复重试这个模型。
**还不能用：想知道是否会恢复，问管理员。**
**典型报错（用于搜索）**
status_code=403, Model deepseek/deepseek-v4-pro-20260423 is banned ({"provider_name":null,"previous_errors":[{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"},{"code":403,"message":"Model deepseek/deepseek-v4-pro-20260423 is banned"}]})
<a id="E403-12"></a>
### E403-12 平台连接账号缺少订阅资格（Gemini Code Assist）
**按顺序做**
1. 这是平台连接账号的订阅问题，和你无关。换同分组其他模型。
2. 关闭自动重试。
3. 等管理员处理后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, You must be a named user on your organization's Gemini Code Assist Standard edition subscription to use this service. Please contact your administrator to request an entitlement to Gemini Code Assist Standard edition.
<a id="E403-13"></a>
### E403-13 没有可用的模型账号（All available accounts exhausted，403）
**按顺序做**
1. 平台连接这个模型的账号全部暂时不可用，和你的设置无关。换同分组其他模型。
2. 暂停对这个模型的请求，过一段时间再试。
3. 关注群公告的恢复通知。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, All available accounts exhausted
<a id="E403-14"></a>
### E403-14 模型方拒绝平台访问（chat endpoint denied）
**按顺序做**
1. 这是模型方拒绝了平台的连接，换同分组其他模型继续使用。
2. 不用修改自己的令牌。
3. 等管理员处理后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, Access to the chat endpoint is denied. Please ensure you're using the correct credentials. If you believe this is a mistake, please log into ***.***.x.ai and update the permissions, or contact support.
<a id="E403-15"></a>
### E403-15 服务暂时不可用（Service temporarily unavailable，403）
**按顺序做**
1. 先在控制台确认这个模型在你的分组里、令牌没有被限制。
2. 换同分组其他模型继续使用。
3. 稍后再用原模型发一句短消息测试。
**还不能用：把模型名、分组和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, Service temporarily unavailable. Please try again later or contact the administrator.
<a id="E403-16"></a>
### E403-16 平台连接账号被模型方停用（violation of Terms of Service）
**按顺序做**
1. 平台连接这个模型的账号被模型方停用了，和你的令牌无关。换同分组其他模型。
2. 不要反复重试这个模型。
3. 等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, This service has been disabled in this account for violation of Terms of Service. Please submit an appeal to continue using this product.
<a id="E403-17"></a>
### E403-17 余额不够预扣这次费用（预扣费额度失败）
**按顺序做**
1. 你的剩余额度低于这次请求要先冻结的费用。充值，让余额高于报错里写的“需要预扣费额度”。
2. 或者把最大回复长度 max_tokens 调小、缩短上下文，降低预扣费用。
3. 检查令牌是否设了很低的额度上限。
**还不能用：充值后仍报，把报错原文和余额截图发给管理员。**
**典型报错（用于搜索）**
status_code=403, 预扣费额度失败, 用户剩余额度: ＄0.070320, 需要预扣费额度: ＄0.075000 (request id: <request_id>)
status_code=403, 预扣费额度失败, 用户剩余额度: ＄0.066816, 需要预扣费额度: ＄0.075000 (request id: <request_id>)
<a id="E403-18"></a>
### E403-18 平台连接账号的额度全部用完（所有账号配额已耗尽）
**按顺序做**
1. 这是平台连接模型的账号额度用完了，不是你的余额。换同分组其他模型。
2. 按提示稍后再试，期间关闭自动重试。
3. 留意群公告的恢复通知。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=403, 所有账号配额已耗尽，请稍后再试 (request id: <request_id>) (request id: <request_id>)
<a id="E403-19"></a>
### E403-19 会话被网络安全策略屏蔽
**按顺序做**
1. 按提示开启一个新会话，旧会话不要继续用。
2. 新会话里删掉触发拦截的内容后再发。
3. 正常内容被拦时，不要在原会话里反复重发。
**还不能用：属于误判的，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=403, 该会话已被网络安全策略屏蔽，请开启新会话 / This session is blocked by cyber-security policy, please start a new session
<a id="E403-20"></a>
### E403-20 当前分组不能生图
**按顺序做**
1. 这个分组没有开通生图。在控制台新建令牌，选一个支持生图的分组。
2. 或者在模型列表里找本分组可用的生图模型。
3. 把新令牌或新模型填到客户端后重试。
**还不能用：不清楚哪个分组能生图，问管理员。**
**典型报错（用于搜索）**
status_code=403, Image generation is not enabled for this group
<a id="status-404"></a>
## 404 Not Found
　[返回首页](#home)
本节 16 个具体条目。
#### 本节条目索引
- [E404-01 — 当前分组没有能运行这个模型的账号](#E404-01)
- [E404-02 — 平台没有提供这个功能（语音 / 生图接口）](#E404-02)
- [E404-03 — 找不到接口（只显示 openai_error）](#E404-03)
- [E404-04 — 模型不存在或已下线（Requested entity was not found）](#E404-04)
- [E404-05 — 找不到请求的目标（只显示 404）](#E404-05)
- [E404-06 — 平台线路的数据政策限制（guardrail restrictions）](#E404-06)
- [E404-07 — 接口地址不对（Not Found）](#E404-07)
- [E404-08 — 模型不存在（model not found / 模型不存在）](#E404-08)
- [E404-09 — 找不到请求目标（返回 null）](#E404-09)
- [E404-10 — 请求的功能不存在（not found）](#E404-10)
- [E404-11 — 引用的上次回复记录不存在（Item with id not found）](#E404-11)
- [E404-12 — 模型不支持图片或音频输入](#E404-12)
- [E404-13 — 平台线路不能提供这个模型（No allowed providers）](#E404-13)
- [E404-14 — 模型方返回 404（Upstream error: 404）](#E404-14)
- [E404-15 — 接口地址错误（404 page not found）](#E404-15)
- [E404-16 — 平台部署的服务不存在（Function id not found）](#E404-16)
<a id="E404-01"></a>
### E404-01 当前分组没有能运行这个模型的账号
**按顺序做**
1. 在控制台模型列表里看你令牌的分组实际有哪些模型，换一个列表里有的。
2. 检查模型名前缀（例如 [kiro量低缓]）是否属于你令牌的分组；前缀对应的分组和令牌分组不一致就会报这个。
3. 换成该前缀对应分组的令牌。
**还不能用：把模型名和令牌分组发给管理员。**
**典型报错（用于搜索）**
status_code=404, Model "claude-haiku-4-5-20251001" is not supported by any configured account in this group
status_code=404, Model "[kiro量低缓]claude-opus-4-6" is not supported by any configured account in this group
status_code=404, Model "deepseek-v4-flash" is not supported by any configured account in this group (request id: <request_id>)
<a id="E404-02"></a>
### E404-02 平台没有提供这个功能（语音 / 生图接口）
**按顺序做**
1. 报错里的 /v1/audio/speech 是语音合成，/v1/images/generations 是生图接口。平台没开这个功能，先在客户端关掉语音（TTS）或生图功能。
2. 需要生图的，查看平台文档；有的模型是在聊天接口里直接生图（参考 E501-02）。
3. 需要语音的，改用其他提供语音功能的服务。
**还不能用：问管理员平台是否计划提供这个功能。**
**典型报错（用于搜索）**
status_code=404, path "/v1/audio/speech" not found
status_code=404, path "/v1/images/generations" not found (request id: <request_id>)
<a id="E404-03"></a>
### E404-03 找不到接口（只显示 openai_error）
**按顺序做**
1. 核对接口地址：一般填到 /v1 为止，客户端会自动补后面的路径；不要写成 /v1/v1。即增加或减少/v1查看是否能够正常连接.
2. 从模型列表复制模型名，确认没有写错。
3. 在控制台使用日志里看这条记录的详情。
**还不能用：把接口地址（不带密钥）和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=404, openai_error
<a id="E404-04"></a>
### E404-04 模型不存在或已下线（Requested entity was not found）
**按顺序做**
1. 从平台模型列表重新选择模型，旧模型可能已经下线。
2. 换同分组其他 Gemini 模型试一次。
3. 在客户端刷新模型列表，删掉不存在的旧模型名。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, Requested entity was not found.
<a id="E404-05"></a>
### E404-05 找不到请求的目标（只显示 404）
**按顺序做**
1. 按文档原样复制接口地址，替换客户端里的地址。
2. 从模型列表复制模型名。
3. 新开对话测试；仍失败换同分组其他模型。
**还不能用：把接口地址（不带密钥）和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=404, bad response status code 404
<a id="E404-06"></a>
### E404-06 平台线路的数据政策限制（guardrail restrictions）
**按顺序做**
1. 这是平台连接模型的线路设置问题，你不用改设置。换同分组其他模型。
2. 关闭自动重试。
3. 等管理员调整后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, No endpoints available matching your guardrail restrictions and data policy. Configure: https://***.ai/***/***
<a id="E404-07"></a>
### E404-07 接口地址不对（Not Found）
**按顺序做**
1. 接口地址多写或少写了 /v1，对照文档修改。
2. 客户端选的接口类型要和地址对应，例如选 OpenAI 格式就不要填 Claude 专用地址。
3. 保存后新开对话发一句“你好”测试。
**还不能用：把接口地址（不带密钥）和客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=404, Not Found
<a id="E404-08"></a>
### E404-08 模型不存在（model not found / 模型不存在）
**按顺序做**
1. 模型名写错或已下线，从模型列表复制正确的模型名。
2. 在客户端刷新模型列表后重新选择。
3. 原模型没了就换一个相近的模型。
**还不能用：把你填写的模型名发给管理员。**
**典型报错（用于搜索）**
status_code=404, The model "gpt-5.4-mini" was not found.
status_code=404, 模型不存在
status_code=404, model 'accounts/euromodels/models/claude-sonnet-5' not found (request id: <request_id>)
<a id="E404-09"></a>
### E404-09 找不到请求目标（返回 null）
**按顺序做**
1. 原样重新发送一次。
2. 在控制台使用日志里找这条记录看详情。
3. 换同分组其他模型测试。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=404, null
<a id="E404-10"></a>
### E404-10 请求的功能不存在（not found）
**按顺序做**
1. 检查是否用了平台不支持的功能，例如 Responses 接口、文件上传、语音。先关掉这些功能再试。
2. 核对接口地址和模型名。
3. 换同分组其他模型测试。
**还不能用：把用到的功能、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, not found
<a id="E404-11"></a>
### E404-11 引用的上次回复记录不存在（Item with id not found）
**按顺序做**
1. 新开对话。客户端引用了上次回复的编号，但服务器没有保存它。
2. 客户端有“接续上次回复 / previous_response_id”或“store”选项的，关闭接续，或按报错提示把 store 打开。
3. 更新客户端到最新版本。
**还不能用：把客户端名称和版本发给管理员。**
**典型报错（用于搜索）**
status_code=404, Item with id '<响应条目ID>' not found. Items are not persisted when `store` is set to false. Try again with `store` set to true, or remove this item from your input.
<a id="E404-12"></a>
### E404-12 模型不支持图片或音频输入
**按顺序做**
1. 这个模型不能看图或听音频，删掉附件只发文字。
2. 需要识图或识音频，换一个支持图片或音频的模型。
3. 聊天记录里的旧图片也会一起发送，开新对话或删掉带图消息。
**还不能用：不清楚哪个模型支持，问管理员。**
通常只有DeepSeek V3.2/V4 和GLM系列模型不支持识图
**典型报错（用于搜索）**
status_code=404, No endpoints found that support input audio
status_code=404, No endpoints found that support image input
<a id="E404-13"></a>
### E404-13 平台线路不能提供这个模型（No allowed providers）
**按顺序做**
1. 这是平台线路设置问题，和你无关。换同分组其他模型。
2. 关闭自动重试。
3. 等管理员调整后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, No allowed providers are available for the selected model. ({"available_providers":["anthropic"],"requested_providers":["amazon-bedrock"]})
<a id="E404-14"></a>
### E404-14 模型方返回 404（Upstream error: 404）
**按顺序做**
1. 从模型列表重新复制模型名，确认没有写错。
2. 换同分组其他模型测试：其他模型正常，就是这个模型的线路问题。
3. 原模型等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, Upstream error: 404
<a id="E404-15"></a>
### E404-15 接口地址错误（404 page not found）
**按顺序做**
1. 这个页面不存在，通常是接口地址填错了。按文档原样复制地址替换。
2. 不要把控制台网页地址当成接口地址。
3. 保存后发一句“你好”测试。
**还不能用：把接口地址（不带密钥）发给管理员。**
**典型报错（用于搜索）**
status_code=404, 404 page not found
<a id="E404-16"></a>
### E404-16 平台部署的服务不存在（Function id not found）
**按顺序做**
1. 这是平台连接模型的部署问题，和你无关。换同分组其他模型。
2. 关闭自动重试。
3. 等管理员修复后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=404, Function id '<追踪或账户ID>' version 'null': Specified function in account '<账户ID>' is not found
<a id="status-405"></a>
## 405 Method Not Allowed
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E405-01 — 请求方式不被允许（Method Not Allowed）](#E405-01)
<a id="E405-01"></a>
### E405-01 请求方式不被允许（Method Not Allowed）
**按顺序做**
1. 核对接口地址，结尾不要多写具体路径，例如 /chat/completions。客户端会自动补上。
2. 更新客户端到最新版本。
3. 换同分组其他模型测试：其他模型正常，就是这个模型的线路问题。
**还不能用：把接口地址（不带密钥）和客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=405, Upstream error: 405
status_code=405, Method Not Allowed
<a id="status-408"></a>
## 408 Request Timeout
　[返回首页](#home)
本节 7 个具体条目。
#### 本节条目索引
- [E408-01 — 回复写到一半断了（stream disconnected）](#E408-01)
- [E408-02 — 上传太慢超时（Request body upload timed out）](#E408-02)
- [E408-03 — 请求超时（只显示 408）](#E408-03)
- [E408-04 — 请求超时（只显示 openai_error）](#E408-04)
- [E408-05 — 处理时间超过平台上限（exceeded the configured timeout）](#E408-05)
- [E408-06 — 模型方超时（Upstream error: 408）](#E408-06)
- [E408-07 — 模型方超时（Provider API error 408）](#E408-07)
<a id="E408-01"></a>
### E408-01 回复写到一半断了（stream disconnected）
**按顺序做**
1. 先复制保存已经输出的内容。
2. 点“继续”或重新生成一次；生图、工具任务先在使用日志里看有没有扣费。
3. 经常断的，换稳定网络，或在客户端关闭“流式输出”试试。
4. (推荐)更换防断流URL进行请求,原样重发即可拿回未生成完的回复(不会额外扣费).注意,必须是原样重发,如果修改了任何一个请求体都会导致失效.香港中转-大陆优化线路-2(防断流, 断点续传+1h缓存, 使用浏览器打开查看用法)
https://hk-cache.xn--0xv303ar5c.com
cf 防断流, 断点续传+1h缓存, 使用浏览器打开查看用法
https://relay-cache.sharkielab.com
**还不能用：连续断开，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=408, stream error: stream disconnected before completion: stream closed before ***.completed
status_code=408, xai stream error: stream disconnected before ***.completed
<a id="E408-02"></a>
### E408-02 上传太慢超时（Request body upload timed out）
**按顺序做**
1. 附件太大或网速太慢，先压缩图片或文件，再重新上传。
2. 换稳定网络，或换掉代理软件里不稳定的节点。
3. 缩短聊天记录，减少一次要上传的数据量。
**还不能用：小附件也超时，把时间和网络环境发给管理员。**
**典型报错（用于搜索）**
status_code=408, Request body upload timed out because data arrived too slowly.
<a id="E408-03"></a>
### E408-03 请求超时（只显示 408）
**按顺序做**
1. 缩短这次的输入，并把最大回复长度调小一些，再重新发送。
2. 在使用日志里看上一次是否已经扣费，避免重复扣费。
3. 仍超时就换同分组其他模型。
**还不能用：短消息也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=408, bad response status code 408 (request id: <request_id>) (request id: <request_id>)
<a id="E408-04"></a>
### E408-04 请求超时（只显示 openai_error）
**按顺序做**
1. 在客户端把请求超时时间调长（有这个设置的话）。
2. 缩短上下文后重发一次。
3. 换同分组其他模型测试。
**还不能用：把时间、模型名和使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=408, openai_error
<a id="E408-05"></a>
### E408-05 处理时间超过平台上限（exceeded the configured timeout）
**按顺序做**
1. 这次任务处理太久超过了平台的时间上限。把任务拆小，例如长文分段发送。
2. 调小最大回复长度，关闭不必要的思考模式。
3. 换一个响应更快的模型。
**还不能用：短任务也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=408, request exceeded the configured timeout
<a id="E408-06"></a>
### E408-06 模型方超时（Upstream error: 408）
**按顺序做**
1. 模型方处理超时，原样重发一次。
2. 缩短输入后再试。
3. 换同分组其他模型。
**还不能用：多次超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=408, Upstream error: 408
<a id="E408-07"></a>
### E408-07 模型方超时（Provider API error 408）
**按顺序做**
1. 稍等片刻再发一次。
2. 缩短上下文，调小最大回复长度。
3. 换同分组其他模型。
**还不能用：多次超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=408, Provider API error: Provider API error: bad response status code 408 (request id: <request_id>)
<a id="status-413"></a>
## 413 Content Too Large
　[返回首页](#home)
本节 4 个具体条目。
#### 本节条目索引
- [E413-01 — 发送的数据太大（openai_error，413）](#E413-01)
- [E413-02 — 请求体过大（Request body exceeds the byte limit）](#E413-02)
- [E413-03 — 发送的数据太大（只显示 413）](#E413-03)
- [E413-04 — 模型方说数据太大（Upstream error: 413）](#E413-04)
<a id="E413-01"></a>
### E413-01 发送的数据太大（openai_error，413）
**按顺序做**
1. 删掉大图片和大文件附件，或压缩后再发。以及减少上下文历史消息内的图片.
2. 开新对话，把旧内容总结成一段再发。
3. 检查预设和世界书是不是特别大。
**还不能用：短消息也报，把客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=413, openai_error
<a id="E413-02"></a>
### E413-02 请求体过大（Request body exceeds the byte limit）
**按顺序做**
1. 报错里的 10485760 字节约等于 10MB。删掉或压缩图片，让整次请求小于这个大小。
2. 多张图片分几次发送。
3. 缩短聊天记录和预设。
**还不能用：压缩后仍超，把附件数量和大小发给管理员。**
**典型报错（用于搜索）**
status_code=413, 请求体过大，请减少输入内容
status_code=413, Error from provider (Console Go): Request body exceeds the 10485760 byte limit
status_code=413, Request body exceeds the 10485760 byte limit
status_code=413, Request payload is too large
status_code=413, Request body too large, limit is 16MB
<a id="E413-03"></a>
### E413-03 发送的数据太大（只显示 413）
**按顺序做**
1. 压缩或删除附件。
2. 缩短聊天记录。
3. 分几次发送。
**还不能用：处理后仍报，把客户端名称和时间发给管理员。**
**典型报错（用于搜索）**
status_code=413, bad response status code 413
<a id="E413-04"></a>
### E413-04 模型方说数据太大（Upstream error: 413）
**按顺序做**
1. 压缩图片，减少附件数量。
2. 缩短上下文后重发。
3. 换一个支持更大输入的模型。
**还不能用：处理后仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=413, Upstream error: 413
<a id="status-418"></a>
## 418 I'm a Teapot
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E418-01 — 模型方拒绝了请求（只显示 418）](#E418-01)
<a id="E418-01"></a>
### E418-01 模型方拒绝了请求（只显示 418）
**按顺序做**
1. 换同分组其他模型继续使用。
2. 新开对话发一句普通消息测试。
3. 不要反复重试原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=418, bad response status code 418
<a id="status-421"></a>
## 421 Misdirected Request
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E421-01 — 请求被送到了错误的服务器（Misdirected Request）](#E421-01)
<a id="E421-01"></a>
### E421-01 请求被送到了错误的服务器（Misdirected Request）
**按顺序做**
1. 原样重新发送一次。
2. 关闭代理软件或换一个节点后再试。更换一个URL尝试重新请求.
3. 换同分组其他模型。
**还不能用：持续出现，把时间、模型名和是否使用代理告诉管理员。**
**典型报错（用于搜索）**
status_code=421, Misdirected Request  (request id: <request_id>)
<a id="status-422"></a>
## 422 Unprocessable Content
　[返回首页](#home)
本节 9 个具体条目。
#### 本节条目索引
- [E422-01 — 请求格式和接口要求不一致（Input should be a valid string）](#E422-01)
- [E422-02 — 请求内容未被接受（openai_error，422）](#E422-02)
- [E422-03 — 输入包含敏感内容（new_sensitive）](#E422-03)
- [E422-04 — 请求内容未被接受（只显示 422）](#E422-04)
- [E422-05 — 提示词不能为空（prompt: String should have at least 1 character）](#E422-05)
- [E422-06 — 请求内容无法处理（Unprocessable Entity）](#E422-06)
- [E422-07 — 模型方无法处理请求（Upstream error: 422）](#E422-07)
- [E422-08 — 当前设置下没有能用的线路（no channel candidates remain）](#E422-08)
- [E422-09 — 模型不存在（模型【xx】不存在）](#E422-09)
<a id="E422-01"></a>
### E422-01 请求格式和接口要求不一致（Input should be a valid string）
**按顺序做**
1. 切换接口格式：Claude 模型用 Claude/Anthropic 格式,Gemini模型用Gemini/Google格式，其他模型用 OpenAI 格式。
2. 更新客户端到最新版本。
3. 新开对话、不带附件测试。
**还不能用：把客户端名称、版本和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=422, Invalid request body: str: Input should be a valid string; list[ContentItem]: Input should be a valid list; str: Input should be a valid string (and 13 more errors)
status_code=422, {"error":"Failed to deserialize the JSON body into the target type: data did not match any variant of untagged enum ModelInput"}
<a id="E422-02"></a>
### E422-02 请求内容未被接受（openai_error，422）
**按顺序做**
1. 新开对话、不带附件和预设，发一句“你好”。
2. 能成功就逐项加回设置，找到出错的那一项。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=422, openai_error
<a id="E422-03"></a>
### E422-03 输入包含敏感内容（new_sensitive）
**按顺序做**
1. 删改消息里的敏感词语。
2. 新开对话再发，旧聊天记录也会被检查。
3. 正常内容也被拦时，换同分组其他模型。
**还不能用：属于误判的，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=422, input new_sensitive (1026)
<a id="E422-04"></a>
### E422-04 请求内容未被接受（只显示 422）
**按顺序做**
1. 把生成参数恢复默认，关掉不常用的参数。
2. 新开对话测试。
3. 换同分组其他模型。
**还不能用：把参数截图和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=422, bad response status code 422 (request id: <request_id>)
status_code=422, bad response status code 422 (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
status_code=422, bad response status code 422 (request id: <request_id>) (request id: <request_id>)
<a id="E422-05"></a>
### E422-05 提示词不能为空（prompt: String should have at least 1 character）
**按顺序做**
1. 生图或补全请求的提示词是空的，填写内容后再发。
2. 检查客户端是不是没把输入框里的内容带过去，更新客户端试试。
3. 删掉只有空格的提示词。
**还不能用：填写了内容仍报，把客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=422, prompt: String should have at least 1 character
<a id="E422-06"></a>
### E422-06 请求内容无法处理（Unprocessable Entity）
**按顺序做**
1. 切换接口格式后再试。
2. 删掉附件和工具。
3. 更新客户端到最新版本。
**还不能用：把客户端名称和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=422, Unprocessable Entity
<a id="E422-07"></a>
### E422-07 模型方无法处理请求（Upstream error: 422）
**按顺序做**
1. 新开对话，发一句普通消息测试。
2. 把参数恢复默认。
3. 换同分组其他模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=422, Upstream error: 422
<a id="E422-08"></a>
### E422-08 当前设置下没有能用的线路（no channel candidates remain）
**按顺序做**
1. 把客户端的“流式输出”关掉或打开换一种试，有的线路只支持其中一种。
2. 换同分组其他模型。
3. 接口格式改成其他支持的格式试一次。
**还不能用：把模型名、流式设置和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=422, model not found: glm-5.2 (no channel candidates remain; applied filters: api_key.dynamic_binding(resolved=5), api_key.dynamic_pool_then_lb, api_format=openai/chat_completions, client_ip_blacklist, load_balanced; candidate trace: selected_channel_ids 5->5 (allowed_channel_ids=[<渠道ID列表>]), api_format 5->5 (request_api_format=openai/chat_completions), stream_policy 5->5 (request_stream=false), ip_blacklist 5->5 (client_ip present))
status_code=422, model not found: glm-5.2 (no channel candidates remain; applied filters: api_key.dynamic_binding(resolved=5), api_key.dynamic_pool_then_lb, api_format=openai/chat_completions, stream=true, client_ip_blacklist, load_balanced; candidate trace: selected_channel_ids 5->5 (allowed_channel_ids=[<渠道ID列表>]), api_format 5->5 (request_api_format=openai/chat_completions), stream_policy 5->5 (request_stream=true), ip_blacklist 5->5 (client_ip present))
<a id="E422-09"></a>
### E422-09 模型不存在（模型【xx】不存在）
**按顺序做**
1. 从模型列表复制正确的模型名。
2. 生图模型确认是在你分组里提供的。
3. 换一个可用的模型。
**还不能用：把模型名发给管理员。**
**典型报错（用于搜索）**
status_code=422, 模型【gpt-image-1.5】不存在（traceid: <追踪ID>）
<a id="status-424"></a>
## 424 Failed Dependency
　[返回首页](#home)
本节 3 个具体条目。
#### 本节条目索引
- [E424-01 — 生图结果异常（NaN detected）](#E424-01)
- [E424-02 — 采样器不支持流式预览（Sampler does not support streaming）](#E424-02)
- [E424-03 — 生图服务认证失败](#E424-03)
<a id="E424-01"></a>
### E424-01 生图结果异常（NaN detected）
**按顺序做**
1. 把生图参数恢复默认：采样步数、引导强度（CFG）、采样器都改回默认值。
2. 换一个常用采样器，例如 k_euler。
3. 重新生成一次；先在使用日志里确认上次有没有扣费。
**还不能用：默认参数仍失败，把参数截图发给管理员。**
**典型报错（用于搜索）**
status_code=424, NovelAI 流式生成失败（code=None）：NaN detected in generation output
<a id="E424-02"></a>
### E424-02 采样器不支持流式预览（Sampler does not support streaming）
**按顺序做**
1. 在生图设置里换一个采样器，例如 k_euler 或 k_euler_ancestral。
2. 或者关闭“流式预览 / 中间结果预览”。
3. 重新生成。
**还不能用：把采样器和客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=424, NovelAI 流式生成失败（code=None）：Sampler does not support streaming of intermediates: k_dpm_2_ancestral
<a id="E424-03"></a>
### E424-03 生图服务认证失败
**按顺序做**
1. 这是平台连接生图服务的凭据问题，和你的令牌无关。换其他生图模型。
2. 关闭自动重试。
3. 等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=424, 图像服务拒绝了身份验证，请检查凭据或联系管理员处理。
<a id="status-429"></a>
## 429 Too Many Requests
　[返回首页](#home)
本节 19 个具体条目。
#### 本节条目索引
- [E429-01 — 模型服务没有空余算力（No capacity available）](#E429-01)
- [E429-02 — 没有可用的模型账号（All available accounts exhausted，429）](#E429-02)
- [E429-03 — 排队的请求太多（Too many pending requests）](#E429-03)
- [E429-04 — 模型使用量到上限（usage limit / quota will reset after）](#E429-04)
- [E429-05 — 请求太频繁（rate limit exceeded）](#E429-05)
- [E429-06 — 同时处理的请求已满（Concurrency limit exceeded for account）](#E429-06)
- [E429-07 — 被限流（只显示 openai_error，429）](#E429-07)
- [E429-08 — 模型线路在冷却中（cooling down）](#E429-08)
- [E429-09 — 请求太频繁，重试次数已用完](#E429-09)
- [E429-10 — 一分钟内请求次数到上限（包括失败次数）](#E429-10)
- [E429-11 — 生图额度不足（no available image quota）](#E429-11)
- [E429-12 — 模型今天的额度用完（exceeded today's quota）](#E429-12)
- [E429-13 — 没有可用的模型凭据（No available token / OAuth credentials）](#E429-13)
- [E429-14 — 每秒请求次数超限（Requests per Second）](#E429-14)
- [E429-15 — 每周额度用完（Weekly usage limit reached）](#E429-15)
- [E429-16 — 系统繁忙](#E429-16)
- [E429-17 — 输入长度超过模型上限（input token count exceeds，429）](#E429-17)
- [E429-18 — 服务暂时不可用（Service temporarily unavailable，429）](#E429-18)
- [E429-19 — 你同时发出的请求太多（Concurrency limit exceeded for user）](#E429-19)
<a id="E429-01"></a>
### E429-01 模型服务没有空余算力（No capacity available）
**按顺序做**
1. 模型方的服务器正忙，换同分组其他模型继续使用。
2. 稍等一会儿再试原模型，期间关闭自动重试。
3. 这是模型方算力不足，充值或换令牌都没用。
**还不能用：长时间一直这样，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, No capacity available for model gemini-3.1-pro-preview on the server
status_code=429, No capacity available for model gemini-3-pro-preview on the server
status_code=429, No capacity available for model gemini-2.5-pro on the server
status_code=429, No capacity available for model gemini-3.1-flash-lite on the server
<a id="E429-02"></a>
### E429-02 没有可用的模型账号（All available accounts exhausted，429）
**按顺序做**
1. 平台连接这个模型的账号都在限流中，换同分组其他模型。
2. 停止连续发送，等一段时间再用。
3. 关注群公告。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, All available accounts exhausted
<a id="E429-03"></a>
### E429-03 排队的请求太多（Too many pending requests）
**按顺序做**
1. 停止连续发送，等前面的请求处理完。
2. 关闭多开窗口和批量任务。
3. 稍后再发。
**还不能用：单个请求也一直报，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, Too many pending requests, please retry later
status_code=429, Too many pending requests, please retry later (request id: <request_id>) (request id: <request_id>)
<a id="E429-04"></a>
### E429-04 模型使用量到上限（usage limit / quota will reset after）
**按顺序做**
1. 报错里写了 reset after 几秒，按提示等几秒后再发。
2. 没写重置时间的，先看控制台的余额和套餐额度：自己的用完了就等重置或充值。
3. 自己额度正常的，换同分组其他模型。
**还不能用：反复出现，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, The usage limit has been reached
status_code=429, You have exhausted your capacity on this model. Your quota will reset after 0s.
status_code=429, You have exhausted your capacity on this model. Your quota will reset after 1s.
status_code=429, Resource has been exhausted (e.g. check quota).
status_code=429, You have exhausted your capacity on this model. Your quota will reset after 2s.
<a id="E429-05"></a>
### E429-05 请求太频繁（rate limit exceeded）
**按顺序做**
1. 关闭客户端的自动重试，不要连续点重新生成。
2. 降低发送速度，关闭同时运行的多个窗口。
3. 稍后再发；或换同分组其他模型。
**还不能用：发得很慢也报，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=429, Upstream rate limit exceeded, please retry later
status_code=429, 您的速率达到上限，请稍后再试。 (request id: <request_id>)
status_code=429, Error from provider (Console Go): Provider rate limit exceeded
<a id="E429-06"></a>
### E429-06 同时处理的请求已满（Concurrency limit exceeded for account）
**按顺序做**
1. 平台连接这个模型的账号同时处理的请求满了，等前面的完成后再发。
2. 关闭多开窗口，一次只发一个请求。
3. 换同分组其他模型。
**还不能用：只发一个请求也报，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=429, Concurrency limit exceeded for account, please retry later
status_code=429, timeout waiting for account concurrency slot
<a id="E429-07"></a>
### E429-07 被限流（只显示 openai_error，429）
**按顺序做**
1. 停止连续发送，等一会儿再试。
2. 查看控制台余额和使用日志。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=429, openai_error
<a id="E429-08"></a>
### E429-08 模型线路在冷却中（cooling down）
**按顺序做**
1. 平台连接这个模型的所有账号都在冷却恢复，换同分组其他模型。
2. 稍等一会儿再试原模型，不要连续重试。
3. 关注群公告。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, All credentials for model gpt-5.6-sol are cooling down
status_code=429, All credentials for model [cli]gemini-3-pro-preview(high) are cooling down
<a id="E429-09"></a>
### E429-09 请求太频繁，重试次数已用完
**按顺序做**
1. 关闭客户端的自动重试，避免一直失败。
2. 等一段时间再发。
3. 换同分组其他模型。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, 请求过于频繁(429)，已重试耗尽 (request id: <request_id>) (request id: <request_id>)
status_code=429, 请求过于频繁(429)，已重试耗尽 (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E429-10"></a>
### E429-10 一分钟内请求次数到上限（包括失败次数）
**按顺序做**
1. 按报错写的次数降低频率，例如“1分钟内最多5次”，就每分钟最多发 5 次。
2. 失败的请求也会计数。先修好其他报错，再关闭自动重试，别让失败重试占满次数。
3. 等一分钟后再发。
**还不能用：大概率是平台账号达到了限额,耐心等待请求限额恢复正常即可.**
**典型报错（用于搜索）**
status_code=429, 您已达到总请求数限制：1分钟内最多请求50次，包括失败次数，请检查您的请求是否正确 (request id: <request_id>)
status_code=429, 您已达到总请求数限制：1分钟内最多请求180次，包括失败次数，请检查您的请求是否正确 (request id: <request_id>) (request id: <request_id>)
status_code=429, 您已达到总请求数限制：1分钟内最多请求5次，包括失败次数，请检查您的请求是否正确 (request id: <request_id>) (request id: <request_id>)
<a id="E429-11"></a>
### E429-11 生图额度不足（no available image quota）
**按顺序做**
1. 查看控制台的生图额度或套餐。
2. 自己的额度用完了，等重置或购买。
3. 自己的额度正常，换其他生图模型。
**还不能用：把额度截图发给管理员。**
**典型报错（用于搜索）**
status_code=429, no available image quota
<a id="E429-12"></a>
### E429-12 模型今天的额度用完（exceeded today's quota）
**按顺序做**
1. 这个模型今天的额度用完了，换同分组其他模型。
2. 明天再用原模型。
3. 重复重试不会恢复额度。
**还不能用：急需使用，问管理员是否有其他线路或者是否会补充额度/账号。**
**典型报错（用于搜索）**
status_code=429, You have exceeded today's quota for model deepseek-ai/DeepSeek-V4-Pro,  please try again tomorrow, or consider using other models
<a id="E429-13"></a>
### E429-13 没有可用的模型凭据（No available token / OAuth credentials）
**按顺序做**
1. 平台连接这个模型的凭据暂时用光了，和你的令牌无关。换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, No available GrokCli OAuth credentials for this model
status_code=429, No available token for this model. Please try again later. (request id: <request_id>)
status_code=429, No available token for this model. Please try again later. (request id: <request_id>) (request id: <request_id>)
status_code=429, no token available
<a id="E429-14"></a>
### E429-14 每秒请求次数超限（Requests per Second）
**按顺序做**
1. 降低发送速度，关闭批量任务和多开窗口。
2. 等几秒后再发。
3. 换同分组其他模型。
**还不能用：单次发送也报，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=429, Too many requests for team <追踪或账户ID> and model grok-4.3. Your team's rate limit is — Requests per Second (actual/limit): 10/10. Your rate limit tier is determined based on your historical API spend. To learn how to increase your rate limit tier, please visit https://***.***.x.ai/***/***/***
<a id="E429-15"></a>
### E429-15 每周额度用完（Weekly usage limit reached）
**按顺序做**
1. 平台连接这个模型的周额度用完了，等报错里写的重置时间（例如 Resets in 1 day）。
2. 换同分组其他模型继续使用。
3. 关闭自动重试。
**还不能用：急需使用，问管理员是否有其他线路。**
**典型报错（用于搜索）**
status_code=429, Weekly usage limit reached. Resets in 1 day. To continue using this model now, enable usage from your available balance: https://***.***.ai/***/***/***
status_code=429, Weekly usage limit reached. Resets in 2 days. To continue using this model now, enable usage from your available balance: https://***.***.ai/***/***/***
status_code=429, Weekly call limit exceeded for your plan
<a id="E429-16"></a>
### E429-16 系统繁忙
**按顺序做**
1. 等一会儿再发。
2. 换同分组其他模型。
3. 关闭自动重试。
**还不能用：持续繁忙，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=429, 系统繁忙,请稍后重试
<a id="E429-17"></a>
### E429-17 输入长度超过模型上限（input token count exceeds，429）
**按顺序做**
1. 开新对话，把前面的内容总结后再发。
2. 删掉大附件、世界书和超长预设,以及上下文内可能存在的大量图片。
3. 换一个上下文更长的模型。
**还不能用：短对话也报，把模型名发给管理员。**
**典型报错（用于搜索）**
status_code=429, The input token count exceeds the maximum number of tokens allowed 1048576.
<a id="E429-18"></a>
### E429-18 服务暂时不可用（Service temporarily unavailable，429）
**按顺序做**
1. 停止连续发送，等一会儿再试。
2. 换同分组其他模型。
3. 关闭自动重试。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=429, Service temporarily unavailable. Please try again later. (request id: <request_id>) (request id: <request_id>)
<a id="E429-19"></a>
### E429-19 你同时发出的请求太多（Concurrency limit exceeded for user）
**按顺序做**
1. 这是你自己的同时请求数到上限了。关闭多开窗口和批量任务，一次只发一个请求。
2. 等前面的请求完成后再发。
3. 检查是不是有后台程序、插件也在用同一个令牌。
**还不能用：只发一个也报，把时间和令牌名称发给管理员。**
**典型报错（用于搜索）**
status_code=429, Concurrency limit exceeded for user, please retry later
<a id="status-451"></a>
## 451 Unavailable For Legal Reasons
　[返回首页](#home)
本节 3 个具体条目。
#### 本节条目索引
- [E451-01 — 生成的图片未通过安全检查](#E451-01)
- [E451-02 — 模型方拒绝请求（请检查参数或权限）](#E451-02)
- [E451-03 — 参考图片未通过安全检查](#E451-03)
<a id="E451-01"></a>
### E451-01 生成的图片未通过安全检查
**按顺序做**
1. 按提示修改提示词，去掉可能违规的描述。
2. 换一个随机种子（seed）重新生成。
3. 先在使用日志里确认上次是否已扣费，再重发。
**还不能用：正常内容也被拦，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=451, The generated images appear to be unsafe. Try modifying the prompts or the seeds.
<a id="E451-02"></a>
### E451-02 模型方拒绝请求（请检查参数或权限）
**按顺序做**
1. 新开对话，把参数恢复默认后发一句普通消息。
2. 换同分组其他模型。
3. 删改可能违规的内容。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=451, The upstream rejected the request. Please check the request parameters or account permissions.
<a id="E451-03"></a>
### E451-03 参考图片未通过安全检查
**按顺序做**
1. 换一张参考图片，或删掉参考图只用文字生图。
2. 参考图不要包含违规内容。
3. 重新生成。
**还不能用：正常图片也被拦，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=451, Reference image violates safety review rules
<a id="status-499"></a>
## 499 非标准 HTTP 状态码
　[返回首页](#home)
本节 2 个具体条目。
#### 本节条目索引
- [E499-01 — 操作已取消（The operation was cancelled）](#E499-01)
- [E499-02 — 请求中断（只显示 openai_error，499）](#E499-02)
<a id="E499-01"></a>
### E499-01 操作已取消（The operation was cancelled）
**按顺序做**
1. 这是请求在完成前被取消了，可能是你点了停止，或客户端超时自动断开。重新发送一次。
2. 客户端有“超时时间”设置的，把它调长。
3. 先在使用日志里确认上一次是否已扣费。
**还不能用：没点停止也经常出现，把客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=499, The operation was cancelled. (request id: <request_id>)
status_code=499, The operation was cancelled.
<a id="E499-02"></a>
### E499-02 请求中断（只显示 openai_error，499）
**按顺序做**
1. 重新发送一次。
2. 在客户端把超时时间调长。
3. 换稳定网络。
**还不能用：经常出现，把客户端名称和时间发给管理员。**
**典型报错（用于搜索）**
status_code=499, openai_error
<a id="status-500"></a>
## 500 Internal Server Error
　[返回首页](#home)
本节 31 个具体条目。
#### 本节条目索引
- [E500-01 — 平台程序出错（Panic detected）](#E500-01)
- [E500-02 — 平台连接模型失败（do request failed / connection error）](#E500-02)
- [E500-03 — 缺少对话内容（contents is required）](#E500-03)
- [E500-04 — 当前没有可用凭证](#E500-04)
- [E500-05 — 功能或模型未实现（not implemented / only imagen models are supported）](#E500-05)
- [E500-06 — 服务器错误（只显示 500）](#E500-06)
- [E500-07 — 同时处理的请求已满（Concurrency limit exceeded，500）](#E500-07)
- [E500-08 — 平台数据库出错（Database error）](#E500-08)
- [E500-09 — 缺少对话内容（field messages is required）](#E500-09)
- [E500-10 — 服务器错误（只显示 openai_error，500）](#E500-10)
- [E500-11 — 模型方禁止平台访问（Upstream access forbidden）](#E500-11)
- [E500-12 — 模型没有返回任何内容（empty_stream）](#E500-12)
- [E500-13 — 输入超过模型上下文长度（exceeds the context window，500）](#E500-13)
- [E500-14 — 重试次数已用完（Max retries reached）](#E500-14)
- [E500-15 — 检测到敏感词（sensitive_words_detected）](#E500-15)
- [E500-16 — 没有可用的模型账号（无可用账号 / 获取账号失败）](#E500-16)
- [E500-17 — 服务不可用（not available）](#E500-17)
- [E500-18 — 模型方所有密钥都在限流](#E500-18)
- [E500-19 — 请求失败（request failed）](#E500-19)
- [E500-20 — 所有备用线路都返回错误（all upstream candidates exhausted）](#E500-20)
- [E500-21 — 服务暂时不可用（Service temporarily unavailable，500）](#E500-21)
- [E500-22 — 请求太频繁（too many requests，500）](#E500-22)
- [E500-23 — 图片格式不支持（mime type is not supported，例如 GIF）](#E500-23)
- [E500-24 — 验证 API Key 失败（Failed to validate API key）](#E500-24)
- [E500-25 — 回复中途断开（unexpected EOF）](#E500-25)
- [E500-26 — 服务器内部错误（Internal server error）](#E500-26)
- [E500-27 — 上传的文件无法解析（failed to parse multipart form）](#E500-27)
- [E500-28 — 模型方请求失败（Upstream request failed，500）](#E500-28)
- [E500-29 — 余额不足（余额不足 / token balance exhausted，500）](#E500-29)
- [E500-30 — 模型服务没有空余算力（No capacity available，500）](#E500-30)
- [E500-31 — 模型负载较高](#E500-31)
<a id="E500-01"></a>
### E500-01 平台程序出错（Panic detected）
**按顺序做**
1. 这是平台程序出错了。重新发送一次。
2. 仍出错，新开对话、去掉附件再试。
3. 换同分组其他模型。
**还不能用：把时间、模型名和报错原文发给管理员。**
**典型报错（用于搜索）**
status_code=500, Panic detected, error: runtime error: slice bounds out of range [:4] with capacity 2. Please submit a issue here: https://***.com/***/***
status_code=500, Panic detected, error: runtime error: slice bounds out of range [:4] with capacity 1. Please submit a issue here: https://***.com/***/***
<a id="E500-02"></a>
### E500-02 平台连接模型失败（do request failed / connection error）
**按顺序做**
1. 原样重发一次。
2. 换同分组其他模型。
3. 先在使用日志里确认上次是否扣费。
**还不能用：连续失败，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, upstream error: do request failed (request id: <request_id>)
status_code=500, upstream error: do request failed
status_code=500, Inference connection error while making inference request
<a id="E500-03"></a>
### E500-03 缺少对话内容（contents is required）
**按顺序做**
1. 接口格式选了 Gemini/Google，但客户端没有按这个格式发内容。切换接口格式或更新客户端。
2. 确认对话里至少有一条你发的消息。
3. 新开对话测试。
**还不能用：把客户端名称、版本和接口格式发给管理员。**
**典型报错（用于搜索）**
status_code=500, contents is required (request id: <request_id>)
<a id="E500-04"></a>
### E500-04 当前没有可用凭证
**按顺序做**
1. 平台连接这个模型的凭证暂时用光了，和你的令牌无关。换同分组其他模型。
2. 稍后再试。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, 当前无可用凭证
<a id="E500-05"></a>
### E500-05 功能或模型未实现（not implemented / only imagen models are supported）
**按顺序做**
1. 报错说只支持 imagen 模型的，生图时换成 imagen 系列模型。
2. 关掉客户端里这个模型用不了的功能，例如生图、语音。
3. 换一个支持该功能的模型。
**还不能用：不清楚哪个模型支持，问管理员。**
**典型报错（用于搜索）**
status_code=500, not implemented
status_code=500, not implemented (request id: <request_id>)
status_code=500, not supported model for image generation, only imagen models are supported
<a id="E500-06"></a>
### E500-06 服务器错误（只显示 500）
**按顺序做**
1. 重新发送一次。
2. 新开对话，不带附件发一句短消息测试。
3. 换同分组其他模型。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, bad response status code 500
<a id="E500-07"></a>
### E500-07 同时处理的请求已满（Concurrency limit exceeded，500）
**按顺序做**
1. 平台连接账号的同时请求满了，等一会儿再发。
2. 一次只发一个请求。
3. 换同分组其他模型。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Concurrency limit exceeded for account, please retry later
<a id="E500-08"></a>
### E500-08 平台数据库出错（Database error）
**按顺序做**
1. 这是平台的数据库问题，等几分钟再试。
2. 看群公告有没有维护通知。
3. 不需要改自己的设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Database error, please contact the administrator (request id: <request_id>)
<a id="E500-09"></a>
### E500-09 缺少对话内容（field messages is required）
**按顺序做**
1. 切换接口格式：Claude 模型用 Claude/Anthropic 格式Gemini模型用Gemini/Google格式，其他用 OpenAI 格式。
2. 确认对话里有你发的消息。
3. 更新客户端。
**还不能用：把接口格式和客户端版本发给管理员。**
**典型报错（用于搜索）**
status_code=500, field messages is required (request id: <request_id>)
<a id="E500-10"></a>
### E500-10 服务器错误（只显示 openai_error，500）
**按顺序做**
1. 重新发送一次。
2. 打开控制台使用日志看详情。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=500, openai_error
<a id="E500-11"></a>
### E500-11 模型方禁止平台访问（Upstream access forbidden）
**按顺序做**
1. 模型方拒绝了平台的连接，和你的令牌无关。换同分组其他模型。
2. 不要反复重试。
3. 等管理员处理后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Upstream access forbidden, please contact administrator
<a id="E500-12"></a>
### E500-12 模型没有返回任何内容（empty_stream）
**按顺序做**
1. 检查请求上下文/世界书/历史消息是否有被审查内容,删除可能触发审查的内容后重新发送一次。
2. 关闭“流式输出”再试。
3. 换同分组其他模型。
**还不能用：多次空回复，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, empty_stream: upstream stream closed before first payload
<a id="E500-13"></a>
### E500-13 输入超过模型上下文长度（exceeds the context window，500）
**按顺序做**
1. 开新对话，把旧内容总结成一段再发。
2. 删掉大附件/图片、精简预设和世界书。
3. 换一个上下文更长的模型。
**还不能用：短对话也报，把模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, Your input exceeds the context window of this model. Please adjust your input and try again.
<a id="E500-14"></a>
### E500-14 重试次数已用完（Max retries reached）
**按顺序做**
1. 平台已经帮你重试过多次仍失败，换同分组其他模型。
2. 关闭客户端的自动重试，避免重复扣费。
3. 等一段时间再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Max retries reached: (request id: <request_id>) (request id: <request_id>)
status_code=500, Max retries reached: (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E500-15"></a>
### E500-15 检测到敏感词（sensitive_words_detected）
**按顺序做**
1. 删改消息里的敏感词。
2. 新开对话再发，旧聊天记录,世界书,预设,模型调用联网工具查询到的内容也会被检查。
3. 正常内容也被拦，换同分组其他模型。
**还不能用：属于误判的，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, sensitive_words_detected (request id: <request_id>)
<a id="E500-16"></a>
### E500-16 没有可用的模型账号（无可用账号 / 获取账号失败）
**按顺序做**
1. 平台连接这个模型的账号暂时用光了，换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, 获取token失败: 当前无可用账号（候选池为空，need_pro=true） (request id: <request_id>) (request id: <request_id>)
status_code=500, 获取账号失败，已达最大重试次数 (request id: <request_id>) (request id: <request_id>)
status_code=500, No available Gemini accounts: no available accounts
<a id="E500-17"></a>
### E500-17 服务不可用（not available）
**按顺序做**
1. 换同分组其他模型。
2. 稍后再试原模型。
3. 从模型列表确认模型名正确。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, not available (request id: <request_id>)
<a id="E500-18"></a>
### E500-18 模型方所有密钥都在限流
**按顺序做**
1. 平台连接这个模型的密钥全部被限流了，换同分组其他模型。
2. 停止连续发送，等一段时间再试。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, All glm-5.2 error: All API keys are rate limited and stop auto retry!
status_code=500, 上游 API 调用失败: 流式 API 请求失败 收到上游 429，当前请求已继续，将切换下一个凭据: {"message":"Too many requests, please wait before trying again.","reason":"USER_REQUEST_RATE_EXCEEDED"} (request id: <request_id>)
status_code=500, Max retries exceeded：Too many requests, please wait before trying again. (request id: <request_id>)
status_code=500, 上游 API 调用失败: 非流式 API 请求失败 收到上游 429，当前请求已继续，将切换下一个凭据: {"message":"Too many requests, please wait before trying again.","reason":"USER_REQUEST_RATE_EXCEEDED"} (request id: <request_id>)
<a id="E500-19"></a>
### E500-19 请求失败（request failed）
**按顺序做**
1. 原样重新发送一次。
2. 仍失败，去掉附件、关闭工具后再发。
3. 换同分组其他模型。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, request failed (request id: <request_id>)
<a id="E500-20"></a>
### E500-20 所有备用线路都返回错误（all upstream candidates exhausted）
**按顺序做**
1. 平台试过多条线路都失败了，换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, all upstream candidates exhausted: upstream returned retryable status Internal Server Error
<a id="E500-21"></a>
### E500-21 服务暂时不可用（Service temporarily unavailable，500）
**按顺序做**
1. 稍等片刻再发。
2. 换同分组其他模型。
3. 看群公告有没有维护通知。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Service temporarily unavailable. Please try again later or contact the administrator.
status_code=500, 上游服务暂时不可用，请稍后重试 (request id: <request_id>)
<a id="E500-22"></a>
### E500-22 请求太频繁（too many requests，500）
**按顺序做**
1. 停止连续发送，等一会儿。
2. 关闭多开窗口和自动重试。
3. 换同分组其他模型。
**还不能用：发得很慢也报，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, {"detail":"too many requests, try later"} (request id: <request_id>) (request id: <request_id>)
status_code=500, Upstream rate limit exceeded, please retry later
<a id="E500-23"></a>
### E500-23 图片格式不支持（mime type is not supported，例如 GIF）
**按顺序做**
1. 这个模型不支持 GIF。把 GIF 转成 PNG 或 JPG 再发。
2. 报错里 supported types 后面列出了支持的格式，按列表转换。
3. 删掉聊天记录里的 GIF 图片或表情包。
**还不能用：转换后仍报，把图片格式发给管理员。**
**典型报错（用于搜索）**
status_code=500, mime type is not supported by Gemini: 'image/gif', url: 'base64:data:image/gif;base64,<媒体数据>', supported types are: [audio/mp3 image/heif video/mov video/mpeg video/mpegps video/flv audio/mpeg image/png video/mp4 video/avi application/pdf audio/wav image/jpg image/webp image/heic text/plain video/wmv image/jpeg video/mpg]
status_code=500, mime type is not supported by Gemini: 'image/gif', url: 'base64:data:image/gif;base64,<媒体数据>', supported types are: [application/pdf audio/wav image/jpg image/webp image/heic text/plain video/wmv image/jpeg video/mpg audio/mp3 image/heif video/mov video/mpeg video/mpegps video/flv audio/mpeg image/png video/mp4 video/avi]
status_code=500, mime type is not supported by Gemini: 'image/gif', url: 'base64:data:image/gif;base64,<媒体数据>', supported types are: [audio/mpeg image/png video/mp4 video/avi application/pdf audio/wav image/jpg image/webp image/heic text/plain video/wmv image/jpeg video/mpg audio/mp3 image/heif video/mov video/mpeg video/mpegps video/flv]
status_code=500, mime type is not supported by Gemini: 'image/gif', url: 'base64:data:image/gif;base64,<媒体数据>', supported types are: [application/pdf audio/mp3 image/jpeg video/mpegps image/webp text/plain video/mov video/mp4 video/mpg video/wmv audio/mpeg audio/wav image/png image/jpg image/heic video/mpeg video/flv image/heif video/avi]
<a id="E500-24"></a>
### E500-24 验证 API Key 失败（Failed to validate API key）
**按顺序做**
1. 从控制台重新复制令牌，粘贴到客户端。
2. 确认令牌是启用状态。
3. 令牌正常的，换同分组其他模型测试。
**还不能用：把令牌名称和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, Failed to validate API key
<a id="E500-25"></a>
### E500-25 回复中途断开（unexpected EOF）
**按顺序做**
1. 保存已输出的内容。
2. 重新发送，或点“继续”。
3. 经常断开的，关闭流式输出或换同分组其他模型。
**还不能用：连续断开，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, upstream stream disconnected: unexpected EOF
<a id="E500-26"></a>
### E500-26 服务器内部错误（Internal server error）
**按顺序做**
1. 等几十秒后重新发送一次。
2. 新开对话发一句短消息：短消息成功，就把原来的长内容拆成几段发。
3. 短消息也失败，换同分组其他模型。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, Internal server error
<a id="E500-27"></a>
### E500-27 上传的文件无法解析（failed to parse multipart form）
**按顺序做**
1. 重新上传文件，确认上传完整。
2. 换一种上传方式，或更新客户端。
3. 把文件压缩变小后再试。
**还不能用：把文件类型和客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=500, failed to parse multipart form (request id: <request_id>)
<a id="E500-28"></a>
### E500-28 模型方请求失败（Upstream request failed，500）
**按顺序做**
1. 先在使用日志确认上次是否扣费，没扣费再重发一次。
2. 仍失败，换同分组其他模型。
3. 原模型稍后再试。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=500, Upstream request failed
<a id="E500-29"></a>
### E500-29 余额不足（余额不足 / token balance exhausted，500）
**按顺序做**
1. 在控制台查看自己的余额。
2. 自己余额不足：充值后再试。
3. 自己余额正常：是平台连接的模型账号余额不足，换同分组其他模型。
**还不能用：把余额截图、模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, 余额不足
status_code=500, {"detail":"token balance exhausted"} (request id: <request_id>) (request id: <request_id>)
<a id="E500-30"></a>
### E500-30 模型服务没有空余算力（No capacity available，500）
**按顺序做**
1. 模型方算力不足，换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, No capacity available for model gemini-3.1-pro-preview on the server
<a id="E500-31"></a>
### E500-31 模型负载较高
**按顺序做**
1. 按提示切换到其他模型。
2. 稍等一会儿再用原模型。
3. 关闭自动重试。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=500, 当前模型负载较高，请稍候重试，或者切换其他模型
<a id="status-501"></a>
## 501 Not Implemented
　[返回首页](#home)
本节 2 个具体条目。
#### 本节条目索引
- [E501-01 — 不支持图片编辑接口（/v1/images/edits）](#E501-01)
- [E501-02 — 不支持 OpenAI 生图接口（/v1/images/generations）](#E501-02)
<a id="E501-01"></a>
### E501-01 不支持图片编辑接口（/v1/images/edits）
**按顺序做**
1. 这个渠道不支持 OpenAI 格式的图片编辑，在客户端关闭“图片编辑 / 局部重绘”。
2. 按平台文档使用 NAI 的请求格式。
3. 需要改图的，换支持图片编辑的模型。
MCP接入教程：https://kbq-docs.sharkielab.com/models/novelai-mcp.html 接口详细文档：https://kbq-docs.sharkielab.com/models/novelai-image-generation.html 需要使用 Novel 的格式进行调用，nai模型支持 Novel 原生格式、openai chat 和 images 端点和 MCP 的方式调用。
**典型报错（用于搜索）**
status_code=501, 当前未实现 OpenAI 兼容的 /v1/images/edits 接口。请查看文档了解 NAI payload 请求格式。
<a id="E501-02"></a>
### E501-02 不支持 OpenAI 生图接口（/v1/images/generations）
**按顺序做**
1. 按提示改用聊天接口生图：在客户端用正常聊天的方式发生图提示词。
2. 关闭客户端里的“生图 / 图像生成”功能入口。
3. 对照平台文档的生图说明。
**还不能用：不会设置的，把客户端名称发给管理员。**
MCP接入教程：https://kbq-docs.sharkielab.com/models/novelai-mcp.html 接口详细文档：https://kbq-docs.sharkielab.com/models/novelai-image-generation.html 需要使用 Novel 的格式进行调用，模型支持 Novel 原生格式、openai chat 和 images 端点和 MCP 的方式调用。
**典型报错（用于搜索）**
status_code=501, OpenAI-compatible /v1/images/generations is not implemented; use /v1/chat/completions for text-to-image instead.
status_code=501, 当前未实现 OpenAI 兼容的 /v1/images/generations 接口，请改用 /v1/chat/completions 进行文生图。
<a id="status-502"></a>
## 502 Bad Gateway
　[返回首页](#home)
本节 14 个具体条目。
#### 本节条目索引
- [E502-01 — 网关错误（只显示 502）](#E502-01)
- [E502-02 — 模型服务暂时不可用（502）](#E502-02)
- [E502-03 — 源站返回了无效回应（Cloudflare）](#E502-03)
- [E502-04 — 模型方请求失败（Upstream request failed，502）](#E502-04)
- [E502-05 — 平台连接模型的凭据全部停用](#E502-05)
- [E502-06 — 模型方拒绝访问（Upstream access denied）](#E502-06)
- [E502-07 — 输入超过模型上下文长度（exceeds the context window，502）](#E502-07)
- [E502-08 — 模型线路在冷却中（model_cooldown）](#E502-08)
- [E502-09 — 网关错误（只显示 openai_error，502）](#E502-09)
- [E502-10 — 平台连接账号的授权刷新失败（invalid_grant）](#E502-10)
- [E502-11 — 模型返回了空回复](#E502-11)
- [E502-12 — 平台连接账号被暂停（User ID is temporarily suspended）](#E502-12)
- [E502-13 — 平台连接模型认证失败（Upstream authentication failed，502）](#E502-13)
- [E502-14 — 没有可用的模型账号（All available accounts exhausted，502）](#E502-14)
<a id="E502-01"></a>
### E502-01 网关错误（只显示 502）
**按顺序做**
1. 平台和模型之间的中转出错，过几秒重新发送一次。
2. 连续两次 502，换同分组其他模型。
3. 生图、长任务重发前，先在使用日志确认上次是否扣费。
**还不能用：连续失败，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=502, bad response status code 502
status_code=502, bad response status code 502 (request id: <request_id>)
<a id="E502-02"></a>
### E502-02 模型服务暂时不可用（502）
**按顺序做**
1. 关闭自动重试，等一两分钟再发。
2. 着急使用就换同分组其他模型。
3. 所有模型都这样，看群公告有没有维护通知。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, Upstream service temporarily unavailable (request id: <request_id>)
status_code=502, Upstream service temporarily unavailable
status_code=502, 服务暂时不可用，请稍后重试 (错误码: 502)
status_code=502, Upstream service is temporarily unavailable. Please retry later.
<a id="E502-03"></a>
### E502-03 源站返回了无效回应（Cloudflare）
**按顺序做**
1. 这是平台服务器暂时异常，稍后再试。
2. 不需要改自己的设置。
3. 看群公告有没有维护通知。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, The origin web server returned an invalid or incomplete response to Cloudflare. This typically indicates the origin is overloaded or misconfigured.
<a id="E502-04"></a>
### E502-04 模型方请求失败（Upstream request failed，502）
**按顺序做**
1. 重新发送一次。
2. 仍失败，新开对话发一句短消息，确认是不是这次内容的问题。
3. 短消息也失败，换同分组其他模型。
**还不能用：把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=502, Upstream request failed
status_code=502, Upstream request failed (request id: <request_id>)
<a id="E502-05"></a>
### E502-05 平台连接模型的凭据全部停用
**按顺序做**
1. 平台连接这个模型的凭据全部被停用了，换同分组其他模型。
2. 不要反复重试。
3. 等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, 上游 API 调用失败: 所有凭据均已禁用（0/21） (request id: <request_id>)
status_code=502, 上游 API 调用失败: 所有凭据均已禁用（0/7） (request id: <request_id>)
<a id="E502-06"></a>
### E502-06 模型方拒绝访问（Upstream access denied）
**按顺序做**
1. 模型方拒绝了平台的连接，换同分组其他模型。
2. 不需要改自己的令牌。
3. 等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, Upstream access forbidden, please contact administrator
status_code=502, Upstream access denied
<a id="E502-07"></a>
### E502-07 输入超过模型上下文长度（exceeds the context window，502）
**按顺序做**
1. 开新对话，把旧内容总结后再发。
2. 删掉大附件/图片、精简预设。
3. 换一个上下文更长的模型。
**还不能用：短对话也报，把模型名发给管理员。**
**典型报错（用于搜索）**
status_code=502, Your input exceeds the context window of this model. Please adjust your input and try again.
<a id="E502-08"></a>
### E502-08 模型线路在冷却中（model_cooldown）
**按顺序做**
1. 平台连接这个模型的所有凭据都在冷却恢复，换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, error: {"error":{"code":"model_cooldown","message":"All credentials for model [cli]gemini-3.1-pro-preview(high) are cooling down","model":"[cli]gemini-3.1-pro-preview(high)","reset_seconds":1,"reset_time":"1s"}}
status_code=502, error: {"error":{"code":"model_cooldown","message":"All credentials for model [ant]gemini-3.5-flash-high are cooling down via provider antigravity","model":"[ant]gemini-3.5-flash-high","provider":"antigravity","reset_seconds":1,"reset_time":"1s"}}
<a id="E502-09"></a>
### E502-09 网关错误（只显示 openai_error，502）
**按顺序做**
1. 重新发送一次。
2. 换同分组其他模型。
3. 打开控制台使用日志看详情。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=502, openai_error
<a id="E502-10"></a>
### E502-10 平台连接账号的授权刷新失败（invalid_grant）
**按顺序做**
1. 平台连接 Gemini 的登录授权过期了，和你的令牌无关。换同分组其他模型。
2. 不要反复重试。
3. 等管理员重新授权后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, gemini refresh: oauth refresh failed with status 400: {   "error": "invalid_grant",   "error_description": "Bad Request" }
<a id="E502-11"></a>
### E502-11 模型返回了空回复
**按顺序做**
1. 重新发送一次。
2. 关闭流式输出再试。
3. 换同分组其他模型。
**还不能用：多次空回复，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=502, 上游返回空响应
<a id="E502-12"></a>
### E502-12 平台连接账号被暂停（User ID is temporarily suspended）
**按顺序做**
1. 平台连接这个模型的账号被模型方暂停了，换同分组其他模型。
2. 不要反复重试。
3. 等管理员处理后再用。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, 上游 API 调用失败: 403 Forbidden {"message":"Your User ID is temporarily suspended. We detected unusual user activity and locked it as a security precaution. To restore access, please contact our support team to verify your identity: https://***.com/ (request id: <request_id>)
<a id="E502-13"></a>
### E502-13 平台连接模型认证失败（Upstream authentication failed，502）
**按顺序做**
1. 平台连接模型的认证失败，你的令牌没问题。换同分组其他模型。
2. 关闭自动重试。
3. 等管理员处理后再用原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, Upstream authentication failed, please contact administrator
<a id="E502-14"></a>
### E502-14 没有可用的模型账号（All available accounts exhausted，502）
**按顺序做**
1. 平台连接这个模型的账号暂时都用不了，换同分组其他模型。
2. 稍后再试原模型。
3. 关注群公告。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=502, All available accounts exhausted
<a id="status-503"></a>
## 503 Service Unavailable
　[返回首页](#home)
本节 15 个具体条目。
#### 本节条目索引
- [E503-01 — 模型算力已满（model capacity exhausted）](#E503-01)
- [E503-02 — 平台的模型账号池用完了（credential pool exhausted）](#E503-02)
- [E503-03 — 没有可用的模型账号（No available accounts）](#E503-03)
- [E503-04 — 当前分组下这个模型没有可用线路（No available channel / 无可用渠道）](#E503-04)
- [E503-05 — 服务暂时不可用（Service temporarily unavailable，503）](#E503-05)
- [E503-06 — 服务无法响应（只显示 openai_error，503）](#E503-06)
- [E503-07 — 这个模型没有可用的认证（auth_unavailable）](#E503-07)
- [E503-08 — 模型方限流，所有线路都试过了（Too Many Requests）](#E503-08)
- [E503-09 — 价格限制下没有能用这个模型的账号（channel pricing restriction）](#E503-09)
- [E503-10 — 账号池正在补充，排队已满](#E503-10)
- [E503-11 — 内容被 Gemini 拦截（PROHIBITED_CONTENT）](#E503-11)
- [E503-12 — 生图模型用错了接口（only supported on /v1/images/generations）](#E503-12)
- [E503-13 — 没有生成出图片（No images were successfully generated）](#E503-13)
- [E503-14 — 平台连接模型的额度用完（Upstream quota exhausted）](#E503-14)
- [E503-15 — 服务器 CPU 过载（system cpu overloaded）](#E503-15)
<a id="E503-01"></a>
### E503-01 模型算力已满（model capacity exhausted）
**按顺序做**
1. 这个模型现在太忙了，换同分组其他模型继续使用。
2. 过一会儿再用原模型，期间关闭自动重试，不要连续点重新生成。
3. 充值或换令牌都解决不了，只能等或换模型。
**还不能用：长时间一直这样，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, model capacity exhausted (request id: <request_id>)
status_code=503, model capacity exhausted
<a id="E503-02"></a>
### E503-02 平台的模型账号池用完了（credential pool exhausted）
**按顺序做**
1. 平台用来连接这个模型的账号暂时都在忙或被限流，换同分组其他模型。
2. 稍后再试原模型，不要连续重试。
3. 与你的令牌和余额无关，不需要修改设置。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, credential pool exhausted (request id: <request_id>)
status_code=503, credential pool exhausted
<a id="E503-03"></a>
### E503-03 没有可用的模型账号（No available accounts）
**按顺序做**
1. 平台连接这个模型的账号暂时都用不了，换同分组其他模型。
2. 稍后再试原模型。
3. 关闭自动重试。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, No available accounts: no available accounts
status_code=503, All available accounts exhausted
status_code=503, No available Gemini accounts: no available accounts
status_code=503, No available accounts: no available accounts (request id: <request_id>) (request id: <request_id>)
<a id="E503-04"></a>
### E503-04 当前分组下这个模型没有可用线路（No available channel / 无可用渠道）
**按顺序做**
1. 在控制台模型列表里确认这个模型在你令牌的分组里；不在就换成列表里有的模型。
2. 模型名带前缀（例如 [anti]、[cli]），要和令牌分组对应。
3. 在列表里但仍报，说明这个模型的线路暂时全挂了，换同分组其他模型，稍后再试。
**还不能用：把模型名和分组名发给管理员。**
**典型报错（用于搜索）**
status_code=503, No available channel for model [anti]claude-opus-4-6-thinking-c-thinking under group default (distributor) (request id: <request_id>)
status_code=503, 分组 kiro渠道claude 下模型 claude-opus-4-6 无可用渠道（distributor） (request id: <request_id>)
status_code=503, 分组 kiro渠道claude 下模型 claude-opus-4-8-thinking 无可用渠道（distributor） (request id: <request_id>)
<a id="E503-05"></a>
### E503-05 服务暂时不可用（Service temporarily unavailable，503）
**按顺序做**
1. 稍等一会儿再发。
2. 换同分组其他模型。
3. 看群公告有没有维护通知。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, Service temporarily unavailable
<a id="E503-06"></a>
### E503-06 服务无法响应（只显示 openai_error，503）
**按顺序做**
1. 稍后重发一次。
2. 换同分组其他模型。
3. 打开控制台使用日志看详情。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=503, openai_error
<a id="E503-07"></a>
### E503-07 这个模型没有可用的认证（auth_unavailable）
**按顺序做**
1. 平台连接这个模型的认证暂时没有了，换同分组其他模型。
2. 稍后再试原模型。
3. 不需要改自己的令牌。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, auth_unavailable: no auth available (providers=codex, model=gpt-5.6-sol)
status_code=503, auth_unavailable: no auth available (providers=gemini-cli, model=[cli]gemini-3.1-pro-preview(high))
status_code=503, auth_unavailable: no auth available (providers=codex, model=gpt-5.6-luna)
status_code=503, auth_unavailable: no auth available (providers=codex, model=gpt-5.6-terra)
status_code=503, auth_unavailable: no auth available (providers=gemini-cli, model=[cli]gemini-2.5-pro(high))
<a id="E503-08"></a>
### E503-08 模型方限流，所有线路都试过了（Too Many Requests）
**按顺序做**
1. 模型方正在限流，平台试过所有线路都被拒了。等一段时间再发。
2. 换同分组其他模型。
3. 关闭自动重试。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, all upstream candidates exhausted: upstream returned retryable status Too Many Requests
<a id="E503-09"></a>
### E503-09 价格限制下没有能用这个模型的账号（channel pricing restriction）
**按顺序做**
1. 这个分组的价格设置下没有能提供该模型的账号，换同分组其他模型。
2. 或者换一个提供该模型的其他分组。
3. 不要反复重试。
**还不能用：把模型名和分组名发给管理员。**
**典型报错（用于搜索）**
status_code=503, No available accounts: no available accounts supporting model: claude-opus-4-5-20251101 (channel pricing restriction)
<a id="E503-10"></a>
### E503-10 账号池正在补充，排队已满
**按顺序做**
1. 平台正在自动补充账号，按提示等几分钟后再试。
2. 等待期间不要连续发送，排队已满时重试也进不去。
3. 着急的话换同分组其他模型。
**还不能用：等了较长时间仍报，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, 凭据池暂时不可用，正在等待自动补池，预估四到五分钟内恢复，请耐心等待；当前补池等待队列已满（容量: 64），请稍后重试 (request id: <request_id>)
<a id="E503-11"></a>
### E503-11 内容被 Gemini 拦截（PROHIBITED_CONTENT）
**按顺序做**
1. 删改消息和聊天记录里违规的内容。原教程：清理上下文里的违规内容。
2. 新开对话再发。
3. 不要原样重发；正常内容被拦时换同分组其他模型。
**还不能用：属于误判的，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=503, ERROR: request blocked by Gemini API: PROHIBITED_CONTENT
<a id="E503-12"></a>
### E503-12 生图模型用错了接口（only supported on /v1/images/generations）
**按顺序做**
1. gpt-image 这类模型只能通过生图功能使用，不能在普通聊天里调用。在客户端用“生图”功能发请求。
2. 只想聊天的，换一个聊天模型。
3. 不知道怎么设置的，看客户端的生图设置说明。
**还不能用：把客户端名称发给管理员。**
**典型报错（用于搜索）**
status_code=503, model gpt-image-2 is only supported on /v1/images/generations and /v1/images/edits
<a id="E503-13"></a>
### E503-13 没有生成出图片（No images were successfully generated）
**按顺序做**
1. 修改提示词后重新生成。
2. 先在使用日志里确认上次是否扣费。
3. 换其他生图模型。
**还不能用：多次失败，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=503, No images were successfully generated: [No images found in response]
<a id="E503-14"></a>
### E503-14 平台连接模型的额度用完（Upstream quota exhausted）
**按顺序做**
1. 这是平台连接模型的额度用完了，不是你的余额。换同分组其他模型。
2. 稍后再试原模型。
3. 不需要充值。
**还不能用：长时间未恢复，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, Upstream quota exhausted
status_code=503, Upstream quota exhausted (request id: <request_id>) (request id: <request_id>)
<a id="E503-15"></a>
### E503-15 服务器 CPU 过载（system cpu overloaded）
**按顺序做**
1. 平台服务器太忙，稍等一会儿再发。
2. 关闭自动重试和批量任务。
3. 换同分组其他模型。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=503, system cpu overloaded (current: 100.0%, threshold: 90%)
<a id="status-504"></a>
## 504 Gateway Timeout
　[返回首页](#home)
本节 8 个具体条目。
#### 本节条目索引
- [E504-01 — 等待超时（只显示 504）](#E504-01)
- [E504-02 — 模型方回应太慢（No upstream response / Gateway Time-out）](#E504-02)
- [E504-03 — 等待超时（只显示 openai_error，504）](#E504-03)
- [E504-04 — 迟迟没有开始回复（stream first output timed out）](#E504-04)
- [E504-05 — 模型方超时（Provider API error 504）](#E504-05)
- [E504-06 — 模型方超时（bad response status code 504）](#E504-06)
- [E504-07 — 服务暂时不可用（Service temporarily unavailable，504）](#E504-07)
- [E504-08 — 生图超时](#E504-08)
<a id="E504-01"></a>
### E504-01 等待超时（只显示 504）
**按顺序做**
1. 缩短输入、调小最大回复长度后再发。
2. 先在使用日志确认上次是否扣费。
3. 换同分组其他模型。
**还不能用：短消息也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=504, bad response status code 504
status_code=504, bad response status code 504 (request id: <request_id>)
status_code=504, bad response status code 504 (request id: <request_id>) (request id: <request_id>)
status_code=504, bad response status code 504 (request id: <request_id>) (request id: <request_id>) (request id: <request_id>)
<a id="E504-02"></a>
### E504-02 模型方回应太慢（No upstream response / Gateway Time-out）
**按顺序做**
1. 这次任务处理太久，把任务拆小，例如长文分段发送。
2. 关闭不必要的思考模式，调小最大回复长度。
3. 换一个响应更快的模型。
**还不能用：短任务也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=504, No upstream response within 60 seconds. Please retry later. (request id: <request_id>)
status_code=504, The origin web server did not respond to Cloudflare within the allowed time. This typically means the origin is overloaded or a backend process is taking too long.
status_code=504, <html>  <head><title>504 Gateway Time-out</title></head>  <body>  <center><h1>504 Gateway Time-out</h1></center>  <hr><center>nginx/1.23.4</center>  </body>  </html>
status_code=504, The origin web server did not respond to Cloudflare within the allowed time. This typically means the origin is overloaded or a backend process is taking too long. (request id: <request_id>)
status_code=504, Upstream request timed out.
<a id="E504-03"></a>
### E504-03 等待超时（只显示 openai_error，504）
**按顺序做**
1. 缩短输入后重发。
2. 换同分组其他模型。
3. 打开使用日志看详情。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=504, openai_error
<a id="E504-04"></a>
### E504-04 迟迟没有开始回复（stream first output timed out）
**按顺序做**
1. 模型思考太久，一直没开始输出。关闭或调低思考强度后再试。
2. 缩短上下文。
3. 换同分组其他模型。
**还不能用：短消息也超时，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=504, stream first output timed out
status_code=504, stream first output timed out (request id: <request_id>)
status_code=504, Provider API error: stream first output timed out (request id: <request_id>)
status_code=504, Upstream stream did not produce a first event before timeout. (request id: <request_id>) (request id: <request_id>)
status_code=504, stream first output timed out (request id: <request_id>) (request id: <request_id>)
<a id="E504-05"></a>
### E504-05 模型方超时（Provider API error 504）
**按顺序做**
1. 稍等片刻再发。
2. 缩短上下文、调小最大回复长度。
3. 换同分组其他模型。
**还不能用：多次超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=504, Provider API error: Provider API error: bad response status code 504 (request id: <request_id>)
<a id="E504-06"></a>
### E504-06 模型方超时（bad response status code 504）
**按顺序做**
1. 重新发送一次。
2. 缩短输入。
3. 换同分组其他模型。
**还不能用：多次超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=504, Provider API error: bad response status code 504 (request id: <request_id>)
<a id="E504-07"></a>
### E504-07 服务暂时不可用（Service temporarily unavailable，504）
**按顺序做**
1. 稍等片刻再发。
2. 换同分组其他模型。
3. 看群公告。
**还不能用：长时间仍报，把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=504, Service temporarily unavailable. Please try again later or contact the administrator.
<a id="E504-08"></a>
### E504-08 生图超时
**按顺序做**
1. 先在使用日志里确认是否已经扣费；扣了费就等一会儿看图片会不会出来。
2. 调低生图尺寸或数量后重新生成。
3. 换其他生图模型。
**还不能用：多次超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=504, 图片生成超时，请稍后再试。
<a id="status-520"></a>
## 520 非标准 HTTP 状态码
　[返回首页](#home)
本节 5 个具体条目。
#### 本节条目索引
- [E520-01 — 服务暂时不可用（错误码 520）](#E520-01)
- [E520-02 — 源站返回了无法识别的回应（Cloudflare 520）](#E520-02)
- [E520-03 — 服务器未知错误（只显示 520）](#E520-03)
- [E520-04 — 服务器未知错误（openai_error，520）](#E520-04)
- [E520-05 — API Key 认证失败（认证失败，请检查您的 API Key）](#E520-05)
<a id="E520-01"></a>
### E520-01 服务暂时不可用（错误码 520）
**按顺序做**
1. 平台服务器暂时出错，稍等片刻再发。
2. 看群公告有没有维护通知。
3. 不需要改自己的设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=520, 服务暂时不可用，请稍后重试 (错误码: 520)
<a id="E520-02"></a>
### E520-02 源站返回了无法识别的回应（Cloudflare 520）
**按顺序做**
1. 平台服务器回应异常，稍后再试。
2. 重新发送一次。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=520, The origin web server sent a response that Cloudflare could not parse. This may indicate the origin returned an empty response, malformed HTTP headers, or an otherwise invalid response.
<a id="E520-03"></a>
### E520-03 服务器未知错误（只显示 520）
**按顺序做**
1. 重新发送一次。
2. 换同分组其他模型。
3. 稍后再试。
**还不能用：持续出现，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=520, bad response status code 520
status_code=520, bad response status code 520 (request id: <request_id>) (request id: <request_id>)
<a id="E520-04"></a>
### E520-04 服务器未知错误（openai_error，520）
**按顺序做**
1. 重新发送一次。
2. 打开使用日志看详情。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=520, openai_error
<a id="E520-05"></a>
### E520-05 API Key 认证失败（认证失败，请检查您的 API Key）
**按顺序做**
1. 从控制台重新复制令牌，粘贴到客户端，确认没有多余空格。
2. 确认令牌是启用状态。
3. 检查接口地址是本平台的地址。
**还不能用：新建令牌仍失败，把令牌名称和时间发给管理员。**
**典型报错（用于搜索）**
status_code=520, 认证失败，请检查您的 API Key
<a id="status-521"></a>
## 521 非标准 HTTP 状态码
　[返回首页](#home)
本节 4 个具体条目。
#### 本节条目索引
- [E521-01 — 服务暂时不可用（错误码 521）](#E521-01)
- [E521-02 — 服务器拒绝连接（只显示 521）](#E521-02)
- [E521-03 — 源站拒绝连接（Cloudflare 521）](#E521-03)
- [E521-04 — 请求太频繁（521）](#E521-04)
<a id="E521-01"></a>
### E521-01 服务暂时不可用（错误码 521）
**按顺序做**
1. 平台服务器暂时没开或在重启，稍后再试。
2. 看群公告有没有维护通知。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=521, 服务暂时不可用，请稍后重试 (错误码: 521)
<a id="E521-02"></a>
### E521-02 服务器拒绝连接（只显示 521）
**按顺序做**
1. 稍后再试。
2. 重新发送一次。
3. 换同分组其他模型。
**还不能用：持续出现，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=521, bad response status code 521
<a id="E521-03"></a>
### E521-03 源站拒绝连接（Cloudflare 521）
**按顺序做**
1. 平台服务器暂时关闭或拒绝连接，稍后再试。
2. 看群公告。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=521, Cloudflare attempted to connect to the origin web server, but the connection was refused. The origin is down, blocking Cloudflare IPs, or not accepting connections on the configured port.
<a id="E521-04"></a>
### E521-04 请求太频繁（521）
**按顺序做**
1. 停止连续发送，等一会儿再发。
2. 关闭自动重试和多开窗口。
3. 降低发送频率。
**还不能用：发得很慢也报，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=521, 请求过于频繁，请稍后再试
<a id="status-522"></a>
## 522 非标准 HTTP 状态码
　[返回首页](#home)
本节 6 个具体条目。
#### 本节条目索引
- [E522-01 — 连接服务器超时（Cloudflare 522）](#E522-01)
- [E522-02 — 连接超时（只显示 522）](#E522-02)
- [E522-03 — 请求超时（522）](#E522-03)
- [E522-04 — 请求太频繁（522）](#E522-04)
- [E522-05 — 连接超时（openai_error，522）](#E522-05)
- [E522-06 — 服务暂时不可用（错误码 522）](#E522-06)
<a id="E522-01"></a>
### E522-01 连接服务器超时（Cloudflare 522）
**按顺序做**
1. 平台服务器连不上，稍后再试。
2. 看群公告有没有维护通知。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=522, Cloudflare could not establish a TCP connection to the origin server. The TCP handshake timed out, which may indicate the origin is overloaded, firewalling Cloudflare, or unreachable at the network level.
<a id="E522-02"></a>
### E522-02 连接超时（只显示 522）
**按顺序做**
1. 稍后重新发送。
2. 换同分组其他模型。
3. 先在使用日志确认上次是否扣费。
**还不能用：持续出现，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=522, bad response status code 522
<a id="E522-03"></a>
### E522-03 请求超时（522）
**按顺序做**
1. 缩短输入后重发。
2. 稍后再试。
3. 换同分组其他模型。
**还不能用：持续出现，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=522, 请求超时，请稍后重试
<a id="E522-04"></a>
### E522-04 请求太频繁（522）
**按顺序做**
1. 停止连续发送，等一会儿。
2. 关闭自动重试。
3. 降低发送频率。
**还不能用：发得很慢也报，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=522, 请求过于频繁，请稍后再试
<a id="E522-05"></a>
### E522-05 连接超时（openai_error，522）
**按顺序做**
1. 稍后重新发送。
2. 打开使用日志看详情。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=522, openai_error
<a id="E522-06"></a>
### E522-06 服务暂时不可用（错误码 522）
**按顺序做**
1. 平台服务器连接超时，稍后再试。
2. 看群公告。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=522, 服务暂时不可用，请稍后重试 (错误码: 522)
<a id="status-523"></a>
## 523 非标准 HTTP 状态码
　[返回首页](#home)
本节 2 个具体条目。
#### 本节条目索引
- [E523-01 — 服务器无法访问（只显示 523）](#E523-01)
- [E523-02 — 服务暂时不可用（错误码 523）](#E523-02)
<a id="E523-01"></a>
### E523-01 服务器无法访问（只显示 523）
**按顺序做**
1. 平台服务器暂时连不上，稍后再试。
2. 看群公告有没有维护通知。
3. 不需要改设置。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=523, bad response status code 523
<a id="E523-02"></a>
### E523-02 服务暂时不可用（错误码 523）
**按顺序做**
1. 稍等片刻再发。
2. 看群公告。
3. 换同分组其他模型。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=523, 服务暂时不可用，请稍后重试 (错误码: 523)
<a id="status-524"></a>
## 524 非标准 HTTP 状态码
　[返回首页](#home)
本节 6 个具体条目。
#### 本节条目索引
- [E524-01 — 等待回应超时（只显示 524）](#E524-01)
- [E524-02 — 服务器 120 秒内没回完（Proxy Read Timeout）](#E524-02)
- [E524-03 — 请求超时（524）](#E524-03)
- [E524-04 — 等待超时（openai_error，524）](#E524-04)
- [E524-05 — 请求太频繁（524）](#E524-05)
- [E524-06 — 网络异常](#E524-06)
<a id="E524-01"></a>
### E524-01 等待回应超时（只显示 524）
**按顺序做**
1. 任务处理太久超过了等待时间。缩短输入、调小最大回复长度后再发。
2. 先在使用日志确认上次是否扣费。
3. 换响应更快的模型。
**还不能用：短消息也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=524, bad response status code 524
status_code=524, bad response status code 524 (request id: <request_id>)
status_code=524, bad response status code 524 (request id: <request_id>) (request id: <request_id>)
<a id="E524-02"></a>
### E524-02 服务器 120 秒内没回完（Proxy Read Timeout）
**按顺序做**
1. 回复太长或思考太久，超过了 120 秒。打开客户端的“流式输出”，让内容边生成边显示。
2. 调小最大回复长度，关闭或调低思考强度。
3. 把长任务拆成几段。
**还不能用：流式输出下也超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=524, The origin web server did not return a complete response within the 120-second Proxy Read Timeout window. The connection was established, but the origin took too long to respond.
status_code=524, The origin web server did not return a complete response within the 120-second Proxy Read Timeout window. The connection was established, but the origin took too long to respond. (request id: <request_id>)
status_code=524, The origin web server did not return a complete response within the 120-second Proxy Read Timeout window. The connection was established, but the origin took too long to respond. (request id: <request_id>) (request id: <request_id>)
<a id="E524-03"></a>
### E524-03 请求超时（524）
**按顺序做**
1. 缩短输入后重发。
2. 打开流式输出。
3. 换同分组其他模型。
**还不能用：持续超时，把时间和模型名发给管理员。**
**典型报错（用于搜索）**
status_code=524, 请求超时，请稍后重试
<a id="E524-04"></a>
### E524-04 等待超时（openai_error，524）
**按顺序做**
1. 打开流式输出，缩短输入。
2. 打开使用日志看详情。
3. 换同分组其他模型。
**还不能用：把使用日志截图发给管理员。**
**典型报错（用于搜索）**
status_code=524, openai_error
<a id="E524-05"></a>
### E524-05 请求太频繁（524）
**按顺序做**
1. 停止连续发送，等一会儿。
2. 关闭自动重试和多开窗口。
3. 降低发送频率。
**还不能用：发得很慢也报，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=524, 请求过于频繁，请稍后再试
<a id="E524-06"></a>
### E524-06 网络异常
**按顺序做**
1. 先检查自己的网络，关闭或更换代理节点后重发。
2. 换同分组其他模型。
3. 报错写明联系管理员时，按下面的方式提供信息。
**还不能用：把时间、模型名和是否使用代理发给管理员。**
**典型报错（用于搜索）**
status_code=524, 网络异常请联系管理员 (request id: <request_id>) (request id: <request_id>)
<a id="status-525"></a>
## 525 非标准 HTTP 状态码
　[返回首页](#home)
本节 2 个具体条目。
#### 本节条目索引
- [E525-01 — 安全连接失败（只显示 525）](#E525-01)
- [E525-02 — 安全连接握手失败（SSL/TLS handshake failed）](#E525-02)
<a id="E525-01"></a>
### E525-01 安全连接失败（只显示 525）
**按顺序做**
1. 平台服务器的安全证书出了问题，稍后再试。
2. 不需要改设置。
3. 看群公告。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=525, bad response status code 525
<a id="E525-02"></a>
### E525-02 安全连接握手失败（SSL/TLS handshake failed）
**按顺序做**
1. 平台服务器的 HTTPS 配置出了问题，稍后再试。
2. 切换不同的URL进行请求尝试。
3. 看群公告。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=525, The SSL/TLS handshake between Cloudflare and the origin server failed. The origin's SSL configuration is not compatible with Cloudflare, possibly due to missing shared cipher suites or an unsupported TLS version.
<a id="status-526"></a>
## 526 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E526-01 — 服务器证书无效（526）](#E526-01)
<a id="E526-01"></a>
### E526-01 服务器证书无效（526）
**按顺序做**
1. 平台服务器证书出了问题，稍后再试。
2. 不需要改设置。
3. 看群公告。
**还不能用：持续出现，把时间发给管理员。**
**典型报错（用于搜索）**
status_code=526, bad response status code 526
<a id="status-530"></a>
## 530 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E530-01 — 服务器无法访问（530）](#E530-01)
<a id="E530-01"></a>
### E530-01 服务器无法访问（530）
**按顺序做**
1. 平台服务器暂时无法访问，稍后再试。
2. 核对接口地址是不是已经停用的旧域名。
3. 看群公告。
**还不能用：持续出现，把接口地址（不带密钥）和时间发给管理员。**
**典型报错（用于搜索）**
status_code=530, bad response status code 530
<a id="status-550"></a>
## 550 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E550-01 — 模型方返回了 550 错误](#E550-01)
<a id="E550-01"></a>
### E550-01 模型方返回了 550 错误
**按顺序做**
1. 换同分组其他模型继续使用。
2. 稍后再试原模型。
3. 新开对话发一句普通消息测试。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=550, bad response status code 550
<a id="status-551"></a>
## 551 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E551-01 — 模型方返回了 551 错误](#E551-01)
<a id="E551-01"></a>
### E551-01 模型方返回了 551 错误
**按顺序做**
1. 原样重新发送一次。
2. 仍失败，换同分组其他模型。
3. 稍后再试原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=551, bad response status code 551
<a id="status-552"></a>
## 552 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E552-01 — 模型方返回了 552 错误](#E552-01)
<a id="E552-01"></a>
### E552-01 模型方返回了 552 错误
**按顺序做**
1. 新开对话，不带附件发一句短消息。
2. 短消息也失败，换同分组其他模型。
3. 稍后再试原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=552, bad response status code 552
<a id="status-554"></a>
## 554 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E554-01 — 模型方返回了 554 错误](#E554-01)
<a id="E554-01"></a>
### E554-01 模型方返回了 554 错误
**按顺序做**
1. 关闭自动重试，避免反复失败。
2. 换同分组其他模型。
3. 稍后再试原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=554, bad response status code 554
<a id="status-555"></a>
## 555 非标准 HTTP 状态码
　[返回首页](#home)
本节 1 个具体条目。
#### 本节条目索引
- [E555-01 — 模型方返回了 555 错误](#E555-01)
<a id="E555-01"></a>
### E555-01 模型方返回了 555 错误
**按顺序做**
1. 删掉最后一条消息里的附件后重发。
2. 仍失败，换同分组其他模型。
3. 稍后再试原模型。
**还不能用：把模型名和时间发给管理员。**
**典型报错（用于搜索）**
status_code=555, bad response status code 555