# `tagleft` 站点域名、密钥与加解密方式参考文档

## 文档说明与数据来源

本文档严格基于目录 `C:\Users\Administrator\Desktop\文档md\` 下的以下 **5 个文件** 整理而成，汇总了 `tagleft` 表中**全部站点**及对应**前端域名**、播放防盗链签名密钥、图片/封面完整加解密算法，以及采集后台 API 的通信加解密规则：

1. **`tagleft.json`** — 站点主配置表（域名、图片加密类型与表内密钥）
2. **`video_signer.py`** — 视频播放 M3U8 URL 防盗链签名工具（复刻 JS `buildVideoUrl`）
3. **`91_update_data_cj.py`**（内部头部注释为 `@file: 91tv_cj`）— 采集脚本（各站点封面图下载方法分派、路径编码规则、采集后台 API 加解密）
4. **`m3u8_duration_tool.py`** — M3U8 视频时长解析工具（请求头、多级播放列表处理）
5. **`image_downloaders.py`**（`UniversalImageDownloader`）— 图片下载与解密器（`des`、`base`、`base_txt`、`none`、`auto` 及动画预览处理）

### 三层加解密/签名机制区分（切勿混淆）

| 层级 | 作用对象 | 使用算法 | 主要来源 |
| :--- | :--- | :--- | :--- |
| **第 1 层：播放防盗链签名** | M3U8 视频播放 URL | `MD5(key + pathname + wsTime)` 生成 `wsSecret` 与 `wsTime` 查询参数 | `video_signer.py` |
| **第 2 层：图片/封面加解密** | 缩略图/封面图资源 | 外层 Base64 + `DES-CBC` + 内层 Base64 / `.txt` Base64 / 伪 Base64 / 无加密（直链） | `tagleft.json`、`91_update_data_cj.py`、`image_downloaders.py` |
| **第 3 层：采集后台 API 通信** | 采集端与后端接口的请求/响应体 | `AES-256-CBC`（PKCS7 填充）+ `MD5` 参数签名（`encode_sign`） | `91_update_data_cj.py` |

---

## 一、`tagleft` 全部站点总览表

| id (`cat_id`) | title | 前端域名 | key | comefrom | `play_host` | `image_host` | `preview_host` | `panorama_host` | 播放签名密钥 (`_KEY_MAP`) | `encrypt_type` | `asc_key` | `base_lv` | `updated_at` |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | 7X | — | `7x` | `0` | `https://tvm3u8.9a42d92871589bb0.pw/` | `https://images.sjtyks.com` | `https://img.rrt77.com` | `https://img.rrt77.com` | 无 | `aes/des` | `pnhXgN0U` | `GY4gEvBD` | `14/8/2022 04:20:09` |
| **2** | 猫咪av站 | `https://cqqc.v5pv7ginxs2q.cc/` | `maomi` | `100` | `https://cf-worker-r2.mtzionhub.com` | `https://wzzqlm.erbaiwulaoge.com` | `null` | `null` | `D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M` | `base`（脚本实走 `base_txt`） | `jeH3O1VX` | `nHnsU4cX` | `23/12/2026 15:43:51` |
| **3** | 91porn | — | `91porn` | `0` | `https://v1ttm1n2.com:8443/v` | `https://8x2um.xyz:8443` | `null` | `null` | 无 | `none` | `null` | `null` | `7/11/2024 10:29:33` |
| **10** | 9UU站 | `https://udtxn56.cc/` | `9uu` | `102` | `https://mmbppbs.nndybj.com` | `https://uim.9uu22.com` | `https://9uu8888.com` | `null` | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko` | `none` | `null` | `null` | `13/3/2026 11:39:31` |
| **—** | bilibili | `https://www.adpb42.xyz/` | `bilibili` | — | 同 9UU 或按实际配置 | 同 9UU 或按实际配置 | `null` | `null` | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko`（同 9UU） | `none`（同 9UU） | `null` | `null` | — |
| **—** | ins | `https://pvxnf33.com/` | `ins` | — | 待补充 | 待补充 | 待补充 | `null` | 待补充 | 待补充 | — | — | — |
| **11** | 91TV | — | `91tv` | `103` | `https://vt.cheqiao.cc` | `https://tvtvimage.bhstz.com` | `https://tvtvimage.bhstz.com` | `https://enctvmage.bhstz.com` | `E9MpC7D5AqWvjmXL3hGkQ2XjZNohAQ` | `aes/des` | `pnhXgN0U` | `GY4gEvBD` | `26/2/2026 08:57:01` |
| **12** | 麻豆TV | `https://xcme8az.xyz/new` | `madoutv` | `105` | `https://m3md.n6uem8.xyz` | `https://imgsmd.n123dx.xyz` | `https://imgmd.n123dx.xyz` | `https://vvbacksixiuw.n123dx.xyz` | 无 | `base` | `pnhXgN0U` | `GY4gEvBD` | `9/10/2023 21:14:59` |
| **13** | 7aiTV | `https://www.y2j6w.cc/index/home.html` | `7aitv` | `106` | `https://mai.bhstz.com` | `https://aiaiimage.bhstz.com` | `https://aiaiimage.bhstz.com` | `https://aiimg.rrt77.com` | 无 | `aes/des` | `pnhXgN0U` | `GY4gEvBD` | `14/4/2026 19:57:05` |
| **14** | 直播 | — | `null` | `0` | `null` | `""` | `null` | `null` | 无 | `null` | `null` | `null` | `3/12/2022 18:45:45` |
| **15** | 全网精选 | `https://allpian.com/` | `91porntube` | `150` | `null` | `null` | `null` | `null` | 无 | `none` | `"none"` | `"none"` | `19/8/2026 01:05:14` |
| **16** | allav | — | `allav` | `107` | `https://ut.lnh7.com` | `https://maqvbyt4jm.k6r0ty3u.com` | `https://maqvbyt4jm.k6r0ty3u.com` | `https://maqvbyt4jm.k6r0ty3u.com` | 无 | `none` | `"none"` | `"none"` | `31/1/2026 04:23:50` |

---

## 二、各站点详细信息卡片

#### 1. 猫咪av站（`id=2` / `key="maomi"`）
- **前端域名**：`https://cqqc.v5pv7ginxs2q.cc/`
- **基本标识**：`cat_id=2` | `key="maomi"` | `comefrom=100` | `order=11` | `created_at="14/5/2020 00:00:00"` | `updated_at="23/12/2026 15:43:51"`
- **域名配置**：
  - `play_host`: `https://cf-worker-r2.mtzionhub.com`
  - `image_host`: `https://wzzqlm.erbaiwulaoge.com`
  - `preview_host`: `null`
  - `panorama_host`: `null`
- **播放防盗链**：需要 MD5 签名（`wsSecret` + `wsTime`），密钥为：
  - `D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M`
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="base"`、`asc_key="jeH3O1VX"`、`base_lv="nHnsU4cX"`
  - `91_update_data_cj.py` 实际分派：`method="base_txt"`（对应 `image_downloaders.py` 的 `_handle_base_txt`，`.txt` Base64 提取），且传入的 `asc_key`/`base_lv` 均为 `None`

#### 2. 9UU站（`id=10` / `key="9uu"`）
- **前端域名**：`https://udtxn56.cc/`
- **基本标识**：`cat_id=10` | `key="9uu"` | `comefrom=102` | `order=15` | `created_at="30/4/2021 01:42:33"` | `updated_at="13/3/2026 11:39:31"`
- **域名配置**：
  - `play_host`: `https://mmbppbs.nndybj.com`
  - `image_host`: `https://uim.9uu22.com`
  - `preview_host`: `https://9uu8888.com`
  - `panorama_host`: `null`
- **播放防盗链**：需要 MD5 签名（`wsSecret` + `wsTime`），密钥为：
  - `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko`
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="none"`、`asc_key=null`、`base_lv=null`
  - `91_update_data_cj.py` 实际分派：`method="none"`（直链无加密，对应 `_get_image_bytes`）

#### 3. bilibili（`key="bilibili"`，密钥方式同 9UU）
- **前端域名**：`https://www.adpb42.xyz/`
- **播放防盗链**：与 `9UU站` 相同，需要 MD5 签名（`wsSecret` + `wsTime`），密钥为：
  - `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko`
- **图片加解密**：与 `9UU站` 相同，`encrypt_type="none"`（直链无加密，对应 `_get_image_bytes`）

#### 4. ins（`key="ins"`）
- **前端域名**：`https://pvxnf33.com/`
- **域名配置 / 播放防盗链 / 图片加解密**：待补充（原 `tagleft.json` 与脚本中暂无对应配置）

#### 5. 91TV（`id=11` / `key="91tv"`）
- **基本标识**：`cat_id=11` | `key="91tv"` | `comefrom=103` | `order=20` | `created_at="4/6/2021 11:50:19"` | `updated_at="26/2/2026 08:57:01"`
- **域名配置**：
  - `play_host`: `https://vt.cheqiao.cc`
  - `image_host`: `https://tvtvimage.bhstz.com`
  - `preview_host`: `https://tvtvimage.bhstz.com`
  - `panorama_host`: `https://enctvmage.bhstz.com`
- **播放防盗链**：需要 MD5 签名（`wsSecret` + `wsTime`），密钥为：
  - `E9MpC7D5AqWvjmXL3hGkQ2XjZNohAQ`
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="aes/des"`、`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`
  - `91_update_data_cj.py` 实际分派：`method="des"`（对应 `_handle_des`，外层 Base64 → DES-CBC → 内层 Base64），密钥 `asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`

#### 6. 麻豆TV（`id=12` / `key="madoutv"`）
- **前端域名**：`https://xcme8az.xyz/new`
- **基本标识**：`cat_id=12` | `key="madoutv"` | `comefrom=105` | `order=10` | `created_at="15/12/2021 03:57:45"` | `updated_at="9/10/2023 21:14:59"`
- **域名配置**：
  - `play_host`: `https://m3md.n6uem8.xyz`
  - `image_host`: `https://imgsmd.n123dx.xyz`
  - `preview_host`: `https://imgmd.n123dx.xyz`
  - `panorama_host`: `https://vvbacksixiuw.n123dx.xyz`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="base"`、`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`
  - `91_update_data_cj.py` 实际分派：`method="base"`（对应 `_handle_base`，伪 Base64，失败回退直链下载），且传入的 `asc_key`/`base_lv` 均为 `None`

#### 7. 7aiTV（`id=13` / `key="7aitv"`）
- **前端域名**：`https://www.y2j6w.cc/index/home.html`
- **基本标识**：`cat_id=13` | `key="7aitv"` | `comefrom=106` | `order=8` | `created_at="15/12/2021 05:56:16"` | `updated_at="14/4/2026 19:57:05"`
- **域名配置**：
  - `play_host`: `https://mai.bhstz.com`
  - `image_host`: `https://aiaiimage.bhstz.com`
  - `preview_host`: `https://aiaiimage.bhstz.com`
  - `panorama_host`: `https://aiimg.rrt77.com`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="aes/des"`、`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`
  - `91_update_data_cj.py` 实际分派：`method="des"`（对应 `_handle_des`），密钥 `asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`

#### 8. 全网精选（`id=15` / `key="91porntube"`）
- **前端域名**：`https://allpian.com/`
- **基本标识**：`cat_id=15` | `key="91porntube"` | `comefrom=150` | `order=9` | `created_at="20/5/2025 01:57:23"` | `updated_at="19/8/2026 01:05:14"`
- **域名配置**：
  - `play_host`: `null`
  - `image_host`: `null`
  - `preview_host`: `null`
  - `panorama_host`: `null`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="none"`、`asc_key="none"`、`base_lv="none"`
  - `91_update_data_cj.py` 实际分派：`method="none"`（直链无加密）

#### 9. allav（`id=16` / `key="allav"`）
- **基本标识**：`cat_id=16` | `key="allav"` | `comefrom=107` | `order=1` | `created_at="31/1/2026 04:23:47"` | `updated_at="31/1/2026 04:23:50"`
- **域名配置**：
  - `play_host`: `https://ut.lnh7.com`
  - `image_host`: `https://maqvbyt4jm.k6r0ty3u.com`
  - `preview_host`: `https://maqvbyt4jm.k6r0ty3u.com`
  - `panorama_host`: `https://maqvbyt4jm.k6r0ty3u.com`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="none"`、`asc_key="none"`、`base_lv="none"`
  - **注意**：`91_update_data_cj.py` 的 `get_content_data()` 中**未单独编写 `elif cat_id == 16:` 分支**，实际会落入 `else` 默认按 DES 处理（`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`），详见第六节。

#### 10. 7X（`id=1` / `key="7x"`）
- **基本标识**：`cat_id=1` | `key="7x"` | `comefrom=0` | `order=6` | `created_at="14/5/2020 00:00:00"` | `updated_at="14/8/2022 04:20:09"`
- **域名配置**：
  - `play_host`: `https://tvm3u8.9a42d92871589bb0.pw/`（注意尾部有 `/`）
  - `image_host`: `https://images.sjtyks.com`
  - `preview_host`: `https://img.rrt77.com`
  - `panorama_host`: `https://img.rrt77.com`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="aes/des"`、`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`
  - `91_update_data_cj.py` 无专门分支，若触发则落入 `else` 默认使用 `des`（相同密钥 `pnhXgN0U` / `GY4gEvBD`）

#### 11. 91porn（`id=3` / `key="91porn"`）
- **基本标识**：`cat_id=3` | `key="91porn"` | `comefrom=0` | `order=13` | `created_at="26/4/2021 22:53:23"` | `updated_at="7/11/2024 10:29:33"`
- **域名配置**：
  - `play_host`: `https://v1ttm1n2.com:8443/v`（含端口 `8443` 与路径前缀 `/v`）
  - `image_host`: `https://8x2um.xyz:8443`
  - `preview_host`: `null`
  - `panorama_host`: `null`
- **播放防盗链**：`video_signer.py` 中无对应密钥，直接返回原始 URL
- **图片加解密**：
  - `tagleft.json` 记录：`encrypt_type="none"`、`asc_key=null`、`base_lv=null`
  - **注意**：`91_update_data_cj.py` 无专门分支，若触发会落入 `else` 默认使用 `des`

#### 12. 直播（`id=14` / `key=null`）
- **基本标识**：`cat_id=14` | `key=null` | `comefrom=0` | `order=12` | `created_at="18/12/2021 17:44:58"` | `updated_at="3/12/2022 18:45:45"`
- **域名配置**：`play_host=null`、`image_host=""`、`preview_host=null`、`panorama_host=null`
- **播放防盗链**：无
- **图片加解密**：`encrypt_type=null`、`asc_key=null`、`base_lv=null`

---

## 三、视频播放 URL 防盗链签名算法详解（`video_signer.py`）

`video_signer.py` 复刻了前端 JS 的 `buildVideoUrl` 函数，用于给指定站点的 M3U8 播放地址添加 `wsSecret` 和 `wsTime` 防盗链签名参数。

### 1. 适用站点与密钥映射（`_KEY_MAP`）

| `cat_id` | 对应站点 | 签名密钥 (`key`) |
| :---: | :--- | :--- |
| `2` | 猫咪av站 (`maomi`) | `D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M` |
| `10` | 9UU站 (`9uu`) | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko` |
| `—` | bilibili (`bilibili`) | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko`（与 9UU 一致） |
| `11` | 91TV (`91tv`) | `E9MpC7D5AqWvjmXL3hGkQ2XjZNohAQ` |
| 其他 | 麻豆TV、7aiTV、7X、91porn、直播、全网精选、allav 等 | **无需签名**，直接返回原始 `video_url` |

### 2. 签名步骤

1. **校验 `cat_id`**：若 `cat_id` 不在 `{2, 10, 11}` 中（`bilibili` 同 `10`），直接返回原始 `video_url`。
2. **计算过期时间戳 `wsTime`**：
   - `wsTime = int(time.time()) + 6000`（默认当前 Unix 秒级时间戳 + `6000` 秒，即 **100 分钟** 后过期）。
3. **解析 URL**：
   - 必须是包含协议和域名的完整 URL（如 `https://...`）。
   - `origin = f"{parsed.scheme}://{parsed.netloc}"`
   - `pathname = parsed.path`（若存在 `parsed.query`，则先拼接 `"?" + parsed.query`）
   - 将 `pathname` 中的双斜杠 `//` 替换为单斜杠 `/`：`pathname = pathname.replace("//", "/")`
4. **拼接签名原文并计算 MD5**：
   - `sign_str = key + pathname + str(wsTime)`
   - `wsSecret = md5(sign_str.encode("utf-8")).hexdigest()`（**小写 32 位十六进制 MD5**）
5. **拼接最终播放 URL**：
   - `final_url = f"{origin}{pathname}?wsSecret={wsSecret}&wsTime={wsTime}"`

### 3. 计算示例（猫咪av站 `cat_id=2`）

假设：
- `cat_id = 2`
- `key = "D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M"`
- 原始 URL：`https://weqwewq.com/mu/95a5403d3240966ca95f640182__276261/hls/1/index.m3u8`
- 假设当前时间戳为 `1700000000`，则 `wsTime = 1700000000 + 6000 = 1700006000`

计算过程：
- `origin` = `https://weqwewq.com`
- `pathname` = `/mu/95a5403d3240966ca95f640182__276261/hls/1/index.m3u8`
- `sign_str` = `D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M/mu/95a5403d3240966ca95f640182__276261/hls/1/index.m3u81700006000`
- `wsSecret` = `md5(sign_str)` = `51c787959588edc7f86534df36bc7bac`
- **最终 URL**：
  ```text
  https://weqwewq.com/mu/95a5403d3240966ca95f640182__276261/hls/1/index.m3u8?wsSecret=51c787959588edc7f86534df36bc7bac&wsTime=1700006000
  ```

### 4. 核心代码实现

**Python 版（源自 `video_signer.py`）：**
```python
import hashlib, time
from urllib.parse import urlparse

KEY_MAP = {
    2:  "D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M",
    10: "8WzKl7udJPBSUIvZHJS0dKBNtX3Hko",
    11: "E9MpC7D5AqWvjmXL3hGkQ2XjZNohAQ",
}

def sign_video_url(cat_id: int, video_url: str, expire_offset: int = 6000) -> str:
    if cat_id not in KEY_MAP:
        return video_url
    key = KEY_MAP[cat_id]
    ws_time = int(time.time()) + expire_offset
    parsed = urlparse(video_url)
    origin = f"{parsed.scheme}://{parsed.netloc}"
    pathname = parsed.path + (f"?{parsed.query}" if parsed.query else "")
    pathname = pathname.replace("//", "/")
    ws_secret = hashlib.md5(f"{key}{pathname}{ws_time}".encode("utf-8")).hexdigest()
    return f"{origin}{pathname}?wsSecret={ws_secret}&wsTime={ws_time}"
```

**等价 JavaScript 伪代码：**
```javascript
function buildVideoUrl(catId, videoUrl, expireOffset = 6000) {
  const keyMap = {
    2:  "D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M",
    10: "8WzKl7udJPBSUIvZHJS0dKBNtX3Hko",
    11: "E9MpC7D5AqWvjmXL3hGkQ2XjZNohAQ",
  };
  if (!keyMap[catId]) return videoUrl;
  const wsTime = Math.floor(Date.now() / 1000) + expireOffset;
  const u = new URL(videoUrl);
  const origin = `${u.protocol}//${u.host}`;
  const pathname = `${u.pathname}${u.search}`.replaceAll("//", "/");
  const wsSecret = md5(`${keyMap[catId]}${pathname}${wsTime}`); // 小写 32 位
  return `${origin}${pathname}?wsSecret=${wsSecret}&wsTime=${wsTime}`;
}
```

### 5. M3U8 请求与多级播放列表说明（`m3u8_duration_tool.py`）

请求带签名的 M3U8 链接时，`m3u8_duration_tool.py` 使用的配置要点：
- **请求头**：
  - `User-Agent`: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36`
  - `Referer`: `https://www.maomiying.com/`
  - `Origin`: `https://www.maomiying.com`
  - `Accept`: `*/*`
  - `Connection`: `keep-alive`
- **连接选项**：`verify=False`（忽略 SSL 证书校验）、`allow_redirects=True`、清空 `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` 并设 `NO_PROXY='*'`（直连）。
- **多级 M3U8 处理**：若内容包含 `#EXT-X-STREAM-INF`，按正则 `RESOLUTION=\d+x(\d+)` 选取**最高纵向分辨率（height 最大）**的子播放列表 URL（通过 `urljoin` 拼接相对路径）再次请求。
- **时长计算**：提取所有 `#EXTINF:([\d.]+),` 数值求和并向上取整（`math.ceil`）。

---

## 四、图片 / 封面加解密方式与路径编码规则（`tagleft.json` + `91_update_data_cj.py` + `image_downloaders.py`）

### 1. 加密策略与站点映射表

`image_downloaders.py` 提供统一入口 `UniversalImageDownloader.download_image(..., encrypt_type=...)`，支持以下 5 种模式：

| `encrypt_type` | `image_downloaders.py` 内部处理函数 | 对应站点 (`cat_id`) | `asc_key`（8 字节） | `base_lv`（8 字节 IV） | 处理说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `des` | `_handle_des(image_url, asc_key, base_lv)` | `11`（91TV）、`13`（7aiTV），以及 `else` 默认回退（含表内 `1` 7X） | `pnhXgN0U` | `GY4gEvBD` | **两层编码**：外层 Base64 → `DES-CBC` 解密 → 内层 Base64 / Data URL |
| `base_txt` | `_handle_base_txt(image_url)` | `2`（猫咪av站） | 脚本传 `None`（表内存 `jeH3O1VX`） | 脚本传 `None`（表内存 `nHnsU4cX`） | `.txt` Base64 提取；提取失败直接返回 `None`（不回退直链） |
| `base` | `_handle_base(image_url)` | `12`（麻豆TV） | 脚本传 `None`（表内存 `pnhXgN0U`） | 脚本传 `None`（表内存 `GY4gEvBD`） | 伪 Base64 提取；未找到 Base64 时**自动回退直链下载** |
| `none` | `_get_image_bytes(image_url)` | `10`（9UU站）、`bilibili`、`15`（全网精选）；表内 `3`（91porn）、`16`（allav）也为 `none` | `None` | `None` | 直链图片，无加密（支持 `data:image/` 前缀直接解码） |
| `auto` | 按参数自动选择 | 通用自动模式 | 可选 | 可选 | 若同时有 `asc_key` 和 `base_lv` 则走 `_handle_des`；否则先试 Base64 文本提取，失败再回退 `_get_image_bytes` |

### 2. 通用请求与文本拉取配置（`image_downloaders.py`）

- **默认请求头**：
  - `User-Agent`: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36`
  - `Referer`: `https://91videos.com/`
  - `Accept`: `text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8`
  - `Accept-Language`: `zh-CN,zh;q=0.9`
  - `Connection`: `keep-alive`
- **连接与超时**：`aiohttp.TCPConnector(ssl=False)`（关闭 SSL 校验），单次请求超时 `30s`，会话总超时 `60s`。
- **文本拉取容错（`_get_text_detailed`）**：
  - HTTP `200` 时直接返回响应文本。
  - **非 `200` 状态码时**：如果文本长度 `> 500` 且包含 `+`、`/`，或末尾 20 个字符内包含 `=`，仍视为疑似 Base64 文本并返回（兼容异常状态码下仍返回加密数据的 CDN/源站）。

### 3. 通用 Base64 提取规则（`_extract_base64_url`）

`base_txt`、`base`、`des`（解密后）以及 `auto` 均共用此提取逻辑：

1. 先 `text.strip()`。
2. 优先正则匹配完整 Data URL（忽略大小写）：
   ```regex
   data:image/[a-zA-Z]+;base64,[A-Za-z0-9+/=]+
   ```
3. 若未匹配到，则提取所有长度 ≥ 50 的连续 Base64 字符候选串：
   ```regex
   [A-Za-z0-9+/=]{50,}
   ```
   - 选取**最长**的一段。
   - 若长度不是 4 的倍数，末尾补齐 `=`。
   - 使用 `base64.b64decode(longest, validate=True)` 校验合法性，通过后包装为 `data:image/jpeg;base64,<longest>` 返回。
4. 最终通过 `base64.b64decode(base64_url.split(",", 1)[1])` 得到图片原始二进制字节。

### 4. 五种方式字节级解密流程详解

#### 方式 1：`des` 解密（`_handle_des`）— 适用 `91tv`、`7aitv`、`7x`

注意：实际加密是 **“内层图片 Base64/DataURL → DES-CBC 加密 → 外层 Base64 文本”** 的双层结构。

1. 通过 `_get_text_detailed(image_url)` 拉取响应文本。
2. 去除所有空白字符：`data = ''.join(text.split())`，若长度不是 4 的倍数，末尾补齐 `=`。
3. **外层 Base64 解码**：`ciphertext = base64.b64decode(data)`。
4. **8 字节块对齐**：`block_size = 8`，若 `len(ciphertext) % 8 != 0`，在末尾补 `b'\x00'` 至 8 的整数倍。
5. **Key 与 IV 规范化**（截取前 8 字节，不足右侧补 `\x00`）：
   - `key = asc_key.encode('utf-8')[:8].ljust(8, b'\x00')`（如 `b'pnhXgN0U'`）
   - `iv  = base_lv.encode('utf-8')[:8].ljust(8, b'\x00')`（如 `b'GY4gEvBD'`）
6. **DES-CBC 解密**：`cipher = DES.new(key, DES.MODE_CBC, iv=iv)`，`raw = cipher.decrypt(ciphertext)`。
7. **去填充**：
   - 优先使用 **PKCS7** 去填充：`pt = unpad(raw, 8)`
   - 若抛出异常，自动回退 **ZeroPadding** 去填充：`pt = raw.rstrip(b'\x00')`
8. **内层 Base64 提取与解码**：
   - `decrypted = pt.decode('utf-8', errors='ignore')`
   - 调用 `_extract_base64_url(decrypted)` 提取 Data URL 或最长 Base64 段。
   - `image_bytes = base64.b64decode(base64_url.split(",", 1)[1])` 得到最终图片二进制。

**Python 解密参考代码（复刻 `_handle_des`）：**
```python
import base64
from Crypto.Cipher import DES
from Crypto.Util.Padding import unpad

def decrypt_des_image_text(text: str, asc_key: str, base_lv: str) -> bytes:
    data = ''.join(text.split())
    missing = len(data) % 4
    if missing:
        data += '=' * (4 - missing)
    ciphertext = base64.b64decode(data)

    block_size = 8
    miss = block_size - (len(ciphertext) % block_size)
    if miss != block_size:
        ciphertext += b'\x00' * miss

    key = asc_key.encode('utf-8')[:8].ljust(8, b'\x00')
    iv = base_lv.encode('utf-8')[:8].ljust(8, b'\x00')
    cipher = DES.new(key, DES.MODE_CBC, iv=iv)

    raw = cipher.decrypt(ciphertext)
    try:
        pt = unpad(raw, block_size)
    except Exception:
        pt = raw.rstrip(b'\x00')

    decrypted = pt.decode('utf-8', errors='ignore')
    # 随后按 _extract_base64_url 提取 data:image/...;base64,... 或最长 Base64 串再 b64decode
    return decrypted.encode('utf-8')
```

#### 方式 2：`base_txt`（`_handle_base_txt`）— 适用 `maomi` (`cat_id=2`)
1. 通过 `_get_text_detailed(image_url)` 拉取响应文本。
2. 调用 `_extract_base64_url(text)` 提取 Data URL 或最长 Base64 串。
3. 执行 `base64.b64decode(base64_url.split(",", 1)[1])` 还原图片字节。
4. 若未提取到或解码失败，记录失败日志并返回 `None`（**不会**回退直链下载）。

#### 方式 3：`base`（`_handle_base`）— 适用 `madoutv` (`cat_id=12`)
1. 通过 `_get_text_detailed(image_url)` 拉取响应文本。
2. 调用 `_extract_base64_url(text)` 提取并解码。
3. 若未找到有效 Base64 数据，日志告警并**自动回退**调用 `_get_image_bytes(image_url)` 直接下载原始图片二进制。

#### 方式 4：`none`（`_get_image_bytes`）— 适用 `9uu`、`bilibili`、`91porntube`、`91porn`、`allav`
1. 若 URL 以 `data:image/` 开头，直接取 `,` 后半段做 `base64.b64decode`。
2. 否则发起 HTTP GET（超时 `30s`），仅 HTTP `200` 时返回原始字节。
3. 通过 `_retry()` 支持自动重试（默认 `enabled=True`，`max_attempts=3`，退避延迟 `retry_delay * attempt`，默认 `retry_delay=2s`）。

#### 方式 5：`auto`（自动识别）
1. 若同时传入了非空 `asc_key` 与 `base_lv` → 直接走 `_handle_des`。
2. 否则先调用 `_get_text_detailed` 并用 `_extract_base64_url` 尝试提取 Base64。
3. 若仍未拿到有效数据 → 回退 `_get_image_bytes` 直接下载。

#### 补充：动画预览图（`download_animated_preview`）
- 直接调用 `_get_image_bytes(image_url)` 下载原始二进制（**不做解密**）。
- 若帧数 `<= 1` 回退保存为静态缩略图；若为多帧动画，按配置抽帧（默认上限 `100` 帧）、统一宽高比（默认 `16:9`、最大宽度 `480`）并压缩为动态 WebP（默认上限 `500KB`）。

### 5. 图片保存路径与文件名编码规则（`91_update_data_cj.py`）

采集脚本按第一个下划线 `_` 拆分 `identifier`（例如 `"maomi_12345"` → `parts = ["maomi", "12345"]`）：

- **保存目录**：
  ```text
  vdstorage/static/{base64_encode(key)}/{parts[1]}/images/thumb
  ```
- **保存文件名**：
  ```text
  {base64_encode(identifier)}
  ```
- **编码/解码方式（URL 安全的 Base64，无 `=` 填充）**：
  - **编码 (`base64_encode`)**：UTF-8 字节 → `urlsafe_b64encode`（`+` → `-`，`/` → `_`）→ `.rstrip('=')` 去掉末尾所有 `=`。
  - **解码 (`base64_decode`)**：补齐 `=` 使长度为 4 的倍数 → `urlsafe_b64decode` → UTF-8 解码。

---

## 五、附：采集后台 API 域名与请求/响应加解密（`91_update_data_cj.py`）

采集脚本与后端 API 通信使用独立的 **AES-256-CBC + MD5 签名** 机制（与视频播放签名、图片加密均无关）。

### 1. API 域名列表

- **当前启用域名（`base_url`）**：
  - `https://wl.xianlh.top`
- **历史注释域名**：
  - `https://yz.lisseworks.cc`
  - `https://yzs.lisseworks.cc`
  - `https://yes.zjqfart.cn`
  - `https://tyesv.zjqfart.cn`
  - `https://tyesv.dltlgjp.com`
  - `https://tvv.zjqfart.cn`
- **涉及接口路径**：
  - 登录：`/user/login`
  - 标签列表：`/video/tags`
  - 每日推荐：`/index/videobydailyrec`
  - 资源列表：`/Resources/sp`
  - 视频缓存列表：`/video/listcache`

### 2. 核心密钥与参数

| 参数名 | 值 | 长度/用途 |
| :--- | :--- | :--- |
| `sign_pwd` | `m}q%ea6:LDcmS?aK)CeF287bPvd99@E,9Up^` | 参数签名拼接密钥（MD5） |
| `aes_pwd` | `Vq234zBeSdGgYXzVTEfnnjjdmaTkk7A4` | **32 字节**，AES-256-CBC 密钥 |
| `aes_iv`（固定前缀） | `-p9B[~PnPs` | **10 字节**，IV 前缀 |
| `suffix`（请求固定值） | `cw2bgl` | **6 字节**，放在请求头 `suffix` 中，拼接后完整 IV = `-p9B[~PnPscw2bgl`（**16 字节**） |
| 响应 `res_dic['suffix']` | 动态返回 | 响应解密时使用 `aes_iv + res_dic['suffix']` 作为 16 字节 IV |

### 3. 请求参数签名与加密流程（`handlerData` + `encrypt_aes`）

1. 若 `isLogin == False`，向参数字典加入 `token`。
2. 加入当前秒级时间戳：`data_dic['timestamp'] = int(time.time())`（注：`imei` 字段在代码中已被注释）。
3. 将参数字典的 key 按**忽略大小写的字母序**排序：`sorted` key 为 `(x.lower(), x)`。
4. 使用 `urllib.parse.urlencode` 序列化为 `k1=v1&k2=v2...` 形式。
5. 末尾拼接密钥：`enum_str = enum_str + '&' + sign_pwd`。
6. 计算小写 32 位 MD5 作为签名：`data_dic['encode_sign'] = md5(enum_str)`。
7. 转为 JSON 字符串：`json.dumps(data_dic, ensure_ascii=False)`。
8. UTF-8 编码后进行 **PKCS7 填充**（块大小 `AES.block_size = 16` 字节）。
9. 使用 **AES-256-CBC** 加密（`key = aes_pwd`，`IV = aes_iv + suffix`）。
10. 对密文进行标准 **Base64 编码**并去除 `\n`。
11. 以 `application/x-www-form-urlencoded` 表单字段 `post-data` 发送，同时在 HTTP Header 中携带 `suffix: cw2bgl`。

### 4. 响应解密流程（`decrypt_aes`）

1. 解析外层 JSON 响应 `res_dic`，读取 `data = res_dic['data']` 和 `suffix = res_dic['suffix']`。
2. 对 `data` 进行标准 **Base64 解码**。
3. 使用 **AES-256-CBC** 解密（`key = aes_pwd`，`IV = aes_iv + res_dic['suffix']`）。
4. 将解密结果按 UTF-8 解码为字符串。
5. 执行 **PKCS7 去填充**（块大小 16 字节）。
6. `json.loads` 解析为业务 JSON 字典。

---

## 六、代码核对发现的注意事项与潜在坑点

1. **`91_update_data_cj.py` 与 `image_downloaders.py` 的接口签名不匹配**：
   - `91_update_data_cj.py` 在 `get_content_data()` 中调用了 `dl.download_des_image`、`dl.download_base_image`、`dl.download_base_txt_image`、`dl.download_none_image` 这 4 个专用包装方法并期望返回路径字符串；
   - 但当前目录下的 `image_downloaders.py` **并未定义**这 4 个方法，只提供了统一入口 `dl.download_image(..., encrypt_type=...)`，且返回字典 `{"thumbnail": "...", "cover_webp": "..."}`。两者直接联调会触发 `AttributeError`。
2. **`cat_id=16`（`allav`）与 `cat_id=3`（`91porn`）的分支缺失**：
   - `tagleft.json` 中两者 `encrypt_type` 均为 `"none"`，但 `91_update_data_cj.py` 的 `get_content_data()` 没有编写 `elif cat_id == 16:` 或 `elif cat_id == 3:` 分支，代码会直接落入 `else:` 默认按 **DES** 解密（密钥 `pnhXgN0U` / `GY4gEvBD`）。如果采集到这两个站点的直链封面，可能导致解密/下载失败。
3. **`tagleft.json` 与 `91_update_data_cj.py` 对 `maomi` / `madoutv` 的密钥字段差异**：
   - `maomi`（`cat_id=2`）表内记录 `encrypt_type="base"`、`asc_key="jeH3O1VX"`、`base_lv="nHnsU4cX"`，但脚本实际走 `base_txt` 并传入 `None`。
   - `madoutv`（`cat_id=12`）表内记录 `encrypt_type="base"`、`asc_key="pnhXgN0U"`、`base_lv="GY4gEvBD"`，但脚本实际走 `base` 并传入 `None`。
4. **`video_signer.py` 存在查询参数双 `?` 的潜在问题**：
   - 在 `sign()` 中，如果原始 `video_url` 本身已携带 query 参数，`pathname` 会先变为 `path + "?" + query`，随后拼接 `final_url` 时又直接追加 `?wsSecret=...&wsTime=...`，会产生两个 `?`。若遇到带参数的原始 URL，需改为判断后使用 `&` 拼接。
5. **`91_update_data_cj.py` 中 `packs7unpadding` 的小瑕疵**：
   - `decrypt_aes` 先将明文字节 `.decode('utf8')`，而 `packs7unpadding` 又对字符串调用 `data.encode('utf-8')` 后再做 `unpad`。遇到标准 PKCS7 填充字节（如 `0x01`–`0x10`）时仍可正常工作，但严格规范上应在 UTF-8 解码前先对原始 `bytes` 做 `unpad`。
