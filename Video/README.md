# 视频点播接口检查

[CheckAPIs.py](CheckAPIs.py) 检查 LibreTV 和 EchoTV 清单中的苹果 CMS 点播接口。

## 运行

需要 Python 3.8 或更新版本。在 `Video` 目录运行以下命令。

```powershell
python -X utf8 .\CheckAPIs.py
```

脚本先读取 [LibreTV.txt](LibreTV.txt) 中的 `名称,接口`，再读取 [EchoTV.json](EchoTV.json) 的 `sources` 数组中的 `name` 和 `url`。同一个 URL 只检查一次，并保留先出现的名称。

## 可用判定

脚本发送带 `ac=list&pg=1` 的 GET 请求，保留原 URL 的其他查询参数。响应须符合以下任一条件。[苹果 CMS 接口说明](https://www.maccms.plus/api/collect.html)

- JSON 的 `code` 为数字 `1` 或字符串 `"1"`，且 `list` 中至少有一条记录包含整数或非空字符串 `vod_id`，以及非空字符串 `vod_name`。
- XML 的 `rss/list/video` 下至少有一个条目同时包含非空的 `id` 和 `name`。

请求超时、HTTP 报错、返回普通网页或视频列表为空时，该地址不会写入结果。检查范围限于点播列表接口。

## 结果

每次检查完成后，脚本覆盖 [CheckResults.txt](CheckResults.txt)。结果为 UTF-8 编码，无表头，每行记录原始的 `名称,接口`。未通过的原因会显示在终端。
