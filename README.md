# 站点前端域名与加解密参考

本文档整理了各站点对应的**前端域名**、**播放防盗链签名密钥**与**图片/封面加解密方式**，方便快速对接与查阅。

> [!IMPORTANT]
> **仅供学习与技术研究使用，不得用于任何违法用途或商业用途。**
>
> 转发、转载或引用本文档内容时，请注明来源：
> <https://github.com/maypeggy/practise>

---

## 一、站点总览对照表

| 站点名称 | 前端域名 | `cat_id` | 播放域名 (`play_host`) | 图片域名 (`image_host`) | 播放防盗链密钥 (`wsSecret`) | 图片加解密方式 | 图片 `asc_key` | 图片 `base_lv` |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **猫咪av站** | https://cqqc.v5pv7ginxs2q.cc/ | `2` | `https://cf-worker-r2.mtzionhub.com` | `https://wzzqlm.erbaiwulaoge.com` | `D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M` | `base_txt`（`.txt` Base64 提取） | `None`（表内：`jeH3O1VX`） | `None`（表内：`nHnsU4cX`） |
| **ins** | https://pvxnf33.com/ | — | 待补充 | 待补充 | 待补充 | 待补充 | — | — |
| **bilibili** | https://www.adpb42.xyz/ | — | 同 9UU 或按实际配置 | 同 9UU 或按实际配置 | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko`（同 9UU） | `none`（直链无加密，同 9UU） | `None` | `None` |
| **9UU站** | https://udtxn56.cc/ | `10` | `https://mmbppbs.nndybj.com` | `https://uim.9uu22.com` | `8WzKl7udJPBSUIvZHJS0dKBNtX3Hko` | `none`（直链无加密） | `None` | `None` |
| **7aiTV** | https://www.y2j6w.cc/index/home.html | `13` | `https://mai.bhstz.com` | `https://aiaiimage.bhstz.com` | 无需签名 | `des`（Base64 → DES-CBC → Base64） | `pnhXgN0U` | `GY4gEvBD` |
| **全网精选** | https://allpian.com/ | `15` | — | — | 无需签名 | `none`（直链无加密） | `None` | `None` |
| **麻豆TV** | https://xcme8az.xyz/new | `12` | `https://m3md.n6uem8.xyz` | `https://imgsmd.n123dx.xyz` | 无需签名 | `base`（伪 Base64，失败回退直链） | `None`（表内：`pnhXgN0U`） | `None`（表内：`GY4gEvBD`） |

---

## 二、视频播放 URL 防盗链签名（`wsSecret`）

适用站点：**猫咪av站**、**9UU站**、**bilibili**（与 9UU 相同）。  
其他站点（7aiTV、全网精选、麻豆TV）无需签名，直接使用原始 URL。

### 签名公式
1. 计算过期时间戳（默认当前秒级时间戳 + `6000` 秒）：
   ```text
   wsTime = int(time.time()) + 6000
   ```
2. 提取 URL 的 `origin`（协议 + 域名）与 `pathname`（路径，双斜杠 `//` 替换为 `/`）。
3. 拼接并计算 **小写 32 位 MD5**：
   ```text
   wsSecret = md5(key + pathname + str(wsTime))
   ```
4. 拼接最终播放地址：
   ```text
   {origin}{pathname}?wsSecret={wsSecret}&wsTime={wsTime}
   ```

### Python 示例
```python
import hashlib, time
from urllib.parse import urlparse

KEY_MAP = {
    "maomi":    "D7hGKHnWThaECaQ3ji4XyAF3MfYKJ53M",
    "9uu":      "8WzKl7udJPBSUIvZHJS0dKBNtX3Hko",
    "bilibili": "8WzKl7udJPBSUIvZHJS0dKBNtX3Hko",  # 与 9uu 一致
}

def sign_video_url(site_key: str, video_url: str, expire_offset: int = 6000) -> str:
    key = KEY_MAP.get(site_key)
    if not key:
        return video_url
    ws_time = int(time.time()) + expire_offset
    parsed = urlparse(video_url)
    origin = f"{parsed.scheme}://{parsed.netloc}"
    pathname = parsed.path.replace("//", "/")
    ws_secret = hashlib.md5(f"{key}{pathname}{ws_time}".encode("utf-8")).hexdigest()
    return f"{origin}{pathname}?wsSecret={ws_secret}&wsTime={ws_time}"
```

---

## 三、图片 / 封面加解密方式说明

| 方式 | 适用站点 | 处理逻辑 |
| :--- | :--- | :--- |
| **`none`** | 9UU站、bilibili、全网精选 | 直链图片，无加密，直接请求二进制字节。 |
| **`base_txt`** | 猫咪av站 | 拉取文本后正则提取 `data:image/...;base64,...` 或最长 Base64 字符串，解码得到图片字节；失败返回空（不回退直链）。 |
| **`base`** | 麻豆TV | 先按 `base_txt` 方式尝试提取 Base64 并解码；若未提取到，自动回退直链下载原始图片。 |
| **`des`** | 7aiTV | 1. 响应文本去空白并补齐 `=`，做外层 Base64 解码<br>2. 补齐至 8 字节倍数，使用 **DES-CBC** 解密（`key = pnhXgN0U`，`iv = GY4gEvBD`）<br>3. PKCS7 去填充（失败回退 ZeroPadding）<br>4. 从解密文本中提取 Base64 / Data URL 并解码得到最终图片字节。 |

### DES 图片解密 Python 示例
```python
import base64
from Crypto.Cipher import DES
from Crypto.Util.Padding import unpad

def decrypt_des_image_text(text: str, asc_key: str = "pnhXgN0U", base_lv: str = "GY4gEvBD") -> str:
    data = ''.join(text.split())
    if len(data) % 4:
        data += '=' * (4 - len(data) % 4)
    ciphertext = base64.b64decode(data)

    block_size = 8
    miss = block_size - (len(ciphertext) % block_size)
    if miss != block_size:
        ciphertext += b'\x00' * miss

    key = asc_key.encode('utf-8')[:8].ljust(8, b'\x00')
    iv = base_lv.encode('utf-8')[:8].ljust(8, b'\x00')
    raw = DES.new(key, DES.MODE_CBC, iv=iv).decrypt(ciphertext)

    try:
        pt = unpad(raw, block_size)
    except Exception:
        pt = raw.rstrip(b'\x00')
    return pt.decode('utf-8', errors='ignore')  # 再从中提取 data:image/...;base64,... 或 Base64 段解码
```
