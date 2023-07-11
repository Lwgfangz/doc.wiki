这是一个更轻量级的 arxiv-sanity 从头开始的重写版本。定期从 arxiv API 轮询新的论文。然后允许用户标记感兴趣的论文，并根据论文摘要的 tfidf 特征的 SVMs 为每个标签推荐新的论文。允许用户在一个漂亮的 web UI 中搜索、排名、排序、切片和切块这些结果。最后，arxiv-sanity-lite 可以根据你的标签向你发送每日新论文推荐的电子邮件。策划你的标签，跟踪你领域的最新论文，不要错过！

我在 [arxiv-sanity-lite.com](https://arxiv-sanity-lite.com) 上运行这个代码的实时版本。

![[11007331f91dde608e89775c9e29d9a7.png](https://github.com/Lwgfangz/doc/blob/main/screenshot.jpg)](en-resource://database/72862:0)
https://github.com/Lwgfangz/doc/blob/main/screenshot.jpg

#### 运行

要在本地运行这个，我通常运行以下脚本以更新任何新的论文到数据库。我通常通过定期的 cron 任务来安排这个：

```bash
#!/bin/bash

python3 arxiv_daemon.py --num 2000

if [ $? -eq 0 ]; then
    echo "新论文检测到！运行 compute.py"
    python3 compute.py
else
    echo "没有新的论文被添加，跳过特征计算"
fi
```

你可以看到，更新数据库首先是通过 arxiv api 使用 `arxiv_daemon.py` 下载新的论文，然后运行 `compute.py` 来计算论文的 tfidf 特征。最后，要在本地运行 flask 服务器，我们会运行类似以下的东西：

```bash
export FLASK_APP=serve.py; flask run
```

所有的数据库将被存储在 `data` 目录内。最后，如果你想在互联网上运行你自己的实例，我推荐在 [Linode](https://www.linode.com) 上运行上述的，例如，我目前在最小的 "Nanode 1 GB" 实例上运行这个代码，索引大约 30K 的论文，每月花费 5 美元。

（可选）最后，如果你想向用户发送关于新论文的定期电子邮件，可以看 `send_emails.py` 脚本。你还需要 `pip install sendgrid`。我在每日的 cron 任务中运行这个脚本。

#### 要求

通过要求安装：

```bash
pip install -r requirements.txt
```

#### 待办事项

- 通过在 css 等中的媒体查询，使网站对移动设备友好
- metas 表不应该是一个 sqlitedict，而应该是一个适当的 sqlite 表，以提高效率
- 构建一个反向索引以支持更快的搜索，现在我们通过整个数据库进行迭代

#### 许可

MIT
