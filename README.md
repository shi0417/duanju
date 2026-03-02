# DuanjuStudio - 短剧改编桌面应用

DuanjuStudio 是一个基于 Python + tkinter 的本地 Windows 桌面应用，用于将历史背景资料改编为短剧剧本和分镜，支持调用 AI 模型生成内容和国风漫画风格图片。

## 功能特性

- **历史背景导入**：支持导入/粘贴大文本（数十万字），自动分段处理
- **智能检索**：基于关键词的文本块搜索
- **三步生成流程**：
  1. 抽取历史骨架（时间线/人物/关键节点/失败原因）
  2. 识别爆点节点（削藩/起兵/内鬼等）
  3. 重构爽文模型蓝图（穿越/反向削藩/暗线盟友等）
- **剧本生成**：20集季纲、第1集成片剧本、分镜+绘图Prompt
- **图片生成**：调用 lconai API 生成国风漫画风格图片
- **角色库管理**：预设角色设定，支持自定义
- **数据库存储**：将生成的剧本保存到 MySQL 数据库

## 安装步骤

### 1. 环境要求

- Python 3.8+
- MySQL 5.7+ / 8.0+

### 2. 安装依赖

```bash
cd D:\project\duanju\duanjump4
pip install -r requirements.txt
```

### 3. 配置数据库

创建 MySQL 数据库：

```sql
CREATE DATABASE kongfuworld CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 4. 配置环境变量

编辑 `.env.local` 文件（项目根目录）：

```ini
# ========================================
# lconai API Key（通用 Key，用于所有功能）
# ========================================
# 从 lconai 平台获取的令牌
key=your_api_key_here

# ========================================
# 数据库配置
# ========================================
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=duanju

# ========================================
# LLM 对话 API 配置
# ========================================
# Base URL: https://s.lconai.com (香港节点)
#          https://n.lconai.com (美国节点)
LLM_BASE_URL=https://s.lconai.com

# 模型名称: gpt-4, gpt-3.5-turbo, claude-3-5-sonnet, gemini-pro 等
LLM_MODEL=gpt-4

# ========================================
# 图片生成 API 配置
# ========================================
# Base URL: 同 LLM，使用相同的节点
IMG_API_BASE_URL=https://s.lconai.com

# 图片模型: dall-e-3, flux, gpt-image, wan2.6-image, grok-image, z-image-turbo 等
IMG_MODEL=flux

# ========================================
# 视频生成 API 配置
# ========================================
# Base URL: https://v.lconai.com (视频站专用)
VIDEO_API_BASE_URL=https://v.lconai.com

# 视频模型: veo3, sora-2, doubao-video 等
VIDEO_MODEL=sora-2
```

**lconai API 文档**: https://lconai.apifox.cn/

**支持的功能**：
- LLM 对话：OpenAI 兼容格式，支持 gpt-4, claude-3-5-sonnet, gemini-pro 等模型
- 图片生成：OpenAI Image 格式，支持 dall-e-3, flux, wan2.6-image 等模型
- 视频生成：支持 veo3, sora-2, 豆包视频等模型
- Midjourney：完整的 MJ 功能
- 音乐生成：Suno 音乐生成

## 使用方法

### 启动应用

```bash
python main.py
```

### 基本操作流程

1. **导入历史背景资料**
   - 点击左侧「导入文本文件」按钮
   - 选择历史资料 txt 文件（如「明朝那些事儿」）
   - 系统自动分段处理，显示统计信息

2. **配置生成参数**
   - 选择改编模式（A/B/C）
   - 选择结局（反杀朱棣/双线博弈/失败但更大棋）
   - 调整节奏参数（每集时长、爽点次数、钩子强度）
   - 勾选结构要素（内鬼系统、战争阶段等）

3. **生成剧本**
   - 点击「生成蓝图」- 三步生成历史骨架、爆点、蓝图
   - 点击「生成20集季纲」- 展开详细季纲
   - 点击「生成第1集剧本」- 生成第1集成片剧本
   - 点击「生成分镜+Prompt」- 生成分镜和绘图提示词

4. **生成图片**（可选）
   - 点击「调用绘图API」- 生成国风漫画风格图片
   - 图片保存在 `output/images/` 目录

5. **查看输出**
   - 右侧 Tab 切换查看不同输出
   - 点击「打开输出目录」查看所有生成的文件

## 输出文件结构

```
output/
├── blueprint.md          # 蓝图（骨架+爆点+爽文模型）
├── season_outline.md     # 20集季纲
├── ep01_script.md        # 第1集成片剧本
├── storyboard_ep01.md    # 第1集分镜+绘图Prompt
└── images/               # 生成的图片
    ├── img_1234567890.png
    └── ...
```

## Mock 模式（测试用）

如果没有配置 LLM API，可以使用 Mock 模式测试功能：

1. 勾选参数区的「使用 Mock 模式」
2. 点击生成按钮，系统会返回模拟输出
3. 用于测试 UI 和流程

## 数据库使用

应用支持将生成的剧本保存到 MySQL 数据库：

- **projects 表**：项目信息
- **scripts 表**：剧本内容（blueprint/season_outline/episode_script/storyboard）
- **characters 表**：角色设定
- **generated_images 表**：生成的图片信息
- **source_materials 表**：历史素材

数据库功能在 GUI 中暂未完全集成，可以通过代码调用：

```python
from duanju_studio.db_manager import DBManager

db = DBManager()
db.connect()
db.create_tables()

# 创建项目
project_id = db.create_project("靖难之役", "朱棣反杀朱允炆")

# 保存剧本
script_id = db.save_script(
    project_id=project_id,
    title="20集季纲",
    script_type="season_outline",
    content=open("output/season_outline.md", encoding="utf-8").read()
)
```

## 故障排查

### 1. 数据库连接失败

- 检查 MySQL 服务是否启动
- 检查 `.env.local` 中的数据库配置是否正确
- 尝试手动连接数据库验证

### 2. LLM API 调用失败

- 检查 `.env.local` 中的 API Key 是否正确
- 检查网络连接
- 查看「日志」Tab 中的错误信息
- 尝试使用 Mock 模式测试

### 3. 图片生成失败

- 检查 API Key 是否配置
- 检查 lconai API 服务是否正常
- 查看 API 文档确认接口格式

### 4. 中文显示问题

如果界面中文显示为方框，可能是系统缺少中文字体。建议使用 Windows 系统自带的微软雅黑字体。

## 项目结构

```
duanjump4/
├── main.py                 # 应用入口
├── duanju_studio/
│   ├── __init__.py
│   ├── config.py           # 配置加载
│   ├── text_processor.py   # 文本分块与索引
│   ├── llm_adapter.py      # LLM 调用适配器
│   ├── image_generator.py  # 绘图 API 调用
│   ├── character_lib.py    # 角色库管理
│   ├── db_manager.py       # 数据库管理
│   ├── generator.py        # 生成逻辑
│   └── gui.py              # GUI 界面
├── output/                 # 输出目录
├── prompts/                # 提示词模板
├── .env.local              # 配置文件
├── requirements.txt
└── README.md
```

## 技术栈

- **GUI**: tkinter（Python 标准库）
- **HTTP 请求**: requests
- **数据库**: PyMySQL
- **图像处理**: Pillow（可选）

## 版本信息

- 版本: 1.0.0
- Python: 3.8+
- 平台: Windows

## 许可证

本项目仅供学习和研究使用。

## 联系方式

如有问题或建议，请通过 GitHub Issues 反馈。
