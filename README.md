# face-unlock-auth

Python 开源人脸解锁与多人联网认证系统（MVP）。

- 本地设备根密钥 `K_device`，不提供导入/导出接口
- 人脸扫描 → 模糊提取器 → 解锁 `K_device`
- 在线认证：服务器下发 nonce + Ed25519 挑战响应验签
- 离线解锁：不连服务器，刷脸解封本地数据密钥
- 方程打乱层：参数化仿射变换 + 置换，每设备随机派生参数，用于模板保护
- 强制删除：删除本地密钥 + 服务器吊销公钥，无恢复码，不可恢复
- 失败限速：连续 5 次失败冷却 300 秒

> **重要说明**  
> 核心源码放在仓库根目录的 `source.zip` 中。GitHub 网页不会自动解压 zip，需要先把仓库下载到本地，再解压 `source.zip` 到 `requirements.txt` 同级目录后启动。

---

## 一、系统原理与加密链路

### 1. 注册阶段

```text
人脸扫描 + 活体检测
        ↓
特征提取 F
        ↓
模糊提取器 fuzzy_enroll(F)
        ↓
稳定因子 R + helper + R_hash
        ↓
HKDF(R, salt, "face-unlock-v1")
        ↓
K_unlock
        ↓
AES-256-GCM 封装设备根密钥 K_device
        ↓
得到 wrapped_K + wrap_nonce
```

同时：

- 生成 Ed25519 签名密钥对 `sk / pk`
- 用 `K_device` 通过 AES-GCM 加密保护 `sk`
- 用 `K_device` 派生方程层参数，对模板做仿射+置换，再用 AES-GCM 加密模板
- 仅将 `pk`、`user_id`、`device_id` 上传服务器
- 本地保存 `helper`、`R_hash`、`salt`、`wrapped_K`、`sk_wrapped`、`template_wrapped` 等，路径为 `~/.face_auth/device.json`

### 2. 在线认证阶段

```text
客户端请求 /challenge
        ↓
服务器生成随机 nonce，60 秒有效
        ↓
客户端刷脸 → 模糊提取器恢复 R
        ↓
HKDF → K_unlock → 解封 K_device
        ↓
用 K_device 解封 Ed25519 私钥 sk
        ↓
签名 msg = nonce | device_id | timestamp
        ↓
服务器 /verify 验签 + 检查 nonce 未使用 + 检查设备 active
        ↓
认证通过
```

### 3. 离线解锁阶段

```text
刷脸 → 模糊提取器恢复 R
        ↓
HKDF → K_unlock → 解封 K_device
        ↓
派生本地数据密钥 local_key
        ↓
不访问服务器，不检查吊销状态
```

离线解锁只用于本地数据解密，不用于远程身份授权；联网后应重新在线认证。

### 4. 强制删除阶段

```text
删除本地 ~/.face_auth/device.json
        ↓
调用服务器 /revoke
        ↓
服务器将该 device_id 状态改为 revoked
        ↓
不可恢复：无恢复码、无 PIN 备用、无管理员重置
```

---

## 二、完整目录结构与文件职责

解压 `source.zip` 后，项目根目录应与 `requirements.txt` 同级，结构如下：

```text
face-unlock-auth/
├─ core/
│  ├─ __init__.py
│  ├─ crypto.py          # HKDF / AES-GCM / Ed25519 封装
│  ├─ equation_layer.py  # 参数化仿射变换 + 置换层
│  ├─ face.py            # 人脸识别接口与 MockFaceRecognizer
│  ├─ fuzzy.py           # 简化模糊提取器（3 重重复码 + 中位数阈值量化）
│  └─ keystore.py        # ~/.face_auth/device.json 读写与删除
├─ client/
│  ├─ __init__.py
│  ├─ enroll.py          # 注册设备并上传公钥
│  ├─ auth_online.py     # 在线挑战响应认证
│  ├─ unlock_offline.py  # 离线解锁本地密钥
│  └─ wipe.py            # 强制删除并吊销公钥
├─ server/
│  ├─ __init__.py
│  └─ app.py             # FastAPI 服务端
├─ tests/
│  ├─ __init__.py
│  ├─ test_fuzzy.py      # 同一人脸可恢复、不同人脸拒绝
│  ├─ test_replay.py     # nonce 重放被拒绝
│  └─ test_wipe.py       # 强制删除本地记录
├─ docs/
│  ├─ protocol.md        # 协议说明
│  └─ threat-model.md    # 威胁模型
├─ .gitignore
├─ LICENSE
├─ README.md
├─ requirements.txt
└─ source.zip
```

### 核心文件说明

| 文件 | 作用 |
|---|---|
| `core/crypto.py` | HKDF-SHA256、AES-GCM 封装/解封、Ed25519 密钥生成与序列化 |
| `core/fuzzy.py` | 将特征向量量化为比特串；用重复码纠错；输出稳定因子 `R`、`helper`、`R_hash` |
| `core/equation_layer.py` | PBKDF2 派生参数；字节仿射变换；确定性置换与逆置换 |
| `core/face.py` | `FaceRecognizer` 抽象与 `MockFaceRecognizer` 测试实现 |
| `core/keystore.py` | 本地 `device.json` 的保存、读取、清空 |
| `client/enroll.py` | 生成 `K_device`、封装密钥、生成签名密钥、保护模板、POST `/enroll` |
| `client/auth_online.py` | 失败限速、解锁私钥、请求 nonce、签名并 POST `/verify` |
| `client/unlock_offline.py` | 失败限速、解锁 `K_device`、派生 `local-data-key` |
| `client/wipe.py` | 删除本地文件并 POST `/revoke` |
| `server/app.py` | `/enroll`、`/challenge`、`/verify`、`/revoke` 四个接口 |

---

## 三、获取源码与解压

### 方式 A：网页下载 ZIP

1. 打开 GitHub 仓库主页；
2. 点击绿色按钮 `Code` → `Download ZIP`；
3. 得到 `face-unlock-auth-main.zip`，解压；
4. 进入解压后的目录，确认能看到 `README.md`、`requirements.txt`、`source.zip`；
5. 将 `source.zip` 解压到当前目录；
6. 解压完成后，当前目录必须直接出现 `core/`、`client/`、`server/`、`tests/`、`docs/`。

### 方式 B：git 克隆

```bash
git clone https://github.com/DHVHDV/face-unlock-auth.git
cd face-unlock-auth
unzip source.zip
```

如果仓库用户名显示为小写，就使用实际地址：

```bash
git clone https://github.com/dhvhdy/face-unlock-auth.git
```

### 方式 C：Android / MT 管理器

1. 在 MT 管理器中进入项目目录，例如：
   ```text
   /emulated/0/57585858/
   ```
2. 确认里面有 `source.zip`；
3. 长按 `source.zip` → 解压；
4. 确认解压后 `core/`、`client/`、`server/`、`tests/`、`docs/` 与 `requirements.txt` 在同一层；
5. 如果已经在本地保留了解压后的文件夹，就不需要重复解压。

解压后自检命令（Linux / Termux / macOS）：

```bash
ls
```

应当看到：

```text
client  core  docs  server  tests  requirements.txt  README.md  source.zip
```

Windows PowerShell：

```powershell
dir
```

---

## 四、Python 环境要求

- Python 3.10 或更高版本
- pip
- 可选：虚拟环境 `venv`
- 运行测试：`pytest`
- 运行服务端：`fastapi` + `uvicorn`
- 客户端请求：`requests`
- 特征向量运算：`numpy`
- 密码学：`cryptography`

检查版本：

```bash
python --version
```

或：

```bash
python3 --version
```

预期输出类似：

```text
Python 3.10.x
```

### Android Termux 安装 Python

```bash
pkg update
pkg install python -y
python --version
```

如果使用 Termux，项目目录通常映射为：

```bash
cd /sdcard/57585858
```

或复制到 Termux 家目录再运行：

```bash
cp -r /sdcard/57585858 ~/face-unlock-auth
cd ~/face-unlock-auth
```

---

## 五、创建虚拟环境与安装依赖

进入项目根目录，确认能看到 `requirements.txt`：

```bash
python -m venv .venv
```

### 激活虚拟环境

**Windows PowerShell：**

```powershell
.\.venv\Scripts\Activate.ps1
```

如果提示执行策略限制，先执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Windows CMD：**

```cmd
.venv\Scripts\activate.bat
```

**macOS / Linux / Termux：**

```bash
source .venv/bin/activate
```

激活后命令行前面通常会出现 `(.venv)`。

### 安装依赖

```bash
pip install -r requirements.txt
```

网络较慢时使用清华镜像：

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

`requirements.txt` 内容：

```text
cryptography>=42.0
fastapi>=0.110
uvicorn>=0.29
requests>=2.31
numpy>=1.26
pytest>=8.0
```

---

## 六、运行自动化测试

在项目根目录执行：

```bash
pytest -q
```

预期输出：

```text
4 passed
```

测试项包括：

1. `test_fuzzy.py`
   - 同一人脸不同帧可以恢复稳定因子；
   - 不同人脸无法恢复。
2. `test_replay.py`
   - 同一 nonce 第二次提交 `/verify` 返回 `403`。
3. `test_wipe.py`
   - `wipe_device()` 后本地记录为 `None`。

如果测试失败，优先检查是否在项目根目录运行，以及 `source.zip` 是否已正确解压。

---

## 七、启动服务端

打开一个终端，进入项目根目录并激活虚拟环境：

```bash
uvicorn server.app:app --host 0.0.0.0 --port 8000
```

预期输出：

```text
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

这个终端保持运行，不要关闭。

### 验证服务端

浏览器打开：

```text
http://127.0.0.1:8000/docs
```

可以看到 FastAPI 自动生成的接口文档，包括：

- `POST /enroll`
- `POST /challenge`
- `POST /verify`
- `POST /revoke`

### 修改端口

如果 8000 被占用：

```bash
uvicorn server.app:app --host 0.0.0.0 --port 8001
```

客户端地址同步改为：

```python
SERVER = "http://127.0.0.1:8001"
```

### 局域网监听

`--host 0.0.0.0` 表示允许局域网其他设备访问。查看本机 IP：

**Windows：**

```cmd
ipconfig
```

**macOS / Linux：**

```bash
ifconfig
```

或：

```bash
ip addr
```

假设本机 IP 是 `192.168.1.10`，客户端使用：

```python
SERVER = "http://192.168.1.10:8000"
```

---

## 八、服务端接口说明

### 1. `POST /enroll`

请求：

```json
{
  "user_id": "alice",
  "device_id": "device-1",
  "pk": "Ed25519公钥十六进制"
}
```

响应：

```json
{"ok": true}
```

### 2. `POST /challenge`

请求：

```json
{
  "user_id": "alice",
  "device_id": "device-1"
}
```

响应：

```json
{"nonce": "随机十六进制字符串"}
```

`nonce` 有效期 60 秒，使用一次后立即失效。

### 3. `POST /verify`

请求：

```json
{
  "user_id": "alice",
  "device_id": "device-1",
  "nonce": "挑战随机数",
  "msg": "nonce|device-1|时间戳",
  "sig": "Ed25519签名十六进制"
}
```

响应成功：

```json
{"ok": true}
```

失败返回 `403`，可能原因：

- 设备不存在或已被吊销；
- nonce 无效、过期或已使用；
- 签名验证失败。

### 4. `POST /revoke`

请求：

```json
{
  "user_id": "alice",
  "device_id": "device-1"
}
```

响应：

```json
{"ok": true}
```

吊销后该设备状态变为 `revoked`，后续 `/challenge` 与 `/verify` 都会返回 `403`。

---

## 九、客户端完整演示

再开一个终端，进入同一个项目根目录并激活虚拟环境。

新建 `demo.py`：

```python
from core.face import MockFaceRecognizer
from client.enroll import enroll
from client.auth_online import auth_online
from client.unlock_offline import unlock_offline
from client.wipe import force_wipe

SERVER = "http://127.0.0.1:8000"

fr = MockFaceRecognizer()

alice_enroll = fr.extract_feature({"face": "alice", "frame": 1})
alice_scan = fr.extract_feature({"face": "alice", "frame": 2})
bob_scan = fr.extract_feature({"face": "bob", "frame": 1})

print("1. 注册 alice")
enroll(alice_enroll, "alice", "device-1", SERVER)

print("2. alice 在线认证")
print(auth_online(alice_scan, SERVER))

print("3. bob 用错误人脸在线认证（应失败）")
print(auth_online(bob_scan, SERVER))

print("4. alice 离线解锁")
print(unlock_offline(alice_scan))

print("5. bob 离线解锁（应失败）")
print(unlock_offline(bob_scan))

print("6. 强制删除并吊销服务器公钥")
force_wipe(SERVER, revoke=True)
```

运行：

```bash
python demo.py
```

预期结果：

```text
1. 注册 alice
2. alice 在线认证
{'ok': True}
3. bob 用错误人脸在线认证（应失败）
{'ok': False, 'error': 'face_mismatch'}
4. alice 离线解锁
(<本地数据密钥>, 'ok')
5. bob 离线解锁（应失败）
(None, 'face_mismatch')
6. 强制删除并吊销服务器公钥
```

说明：

- `alice_scan` 与 `alice_enroll` 属于同一个 `face`，特征差异极小，可通过模糊提取器；
- `bob_scan` 属于不同 `face`，恢复出的 `R` 校验失败，返回 `face_mismatch`；
- 最后 `force_wipe()` 删除 `~/.face_auth/device.json`，并调用 `/revoke`。

---

## 十、多人 / 多设备联网测试

本地设备记录默认保存在：

```text
~/.face_auth/device.json
```

同一系统用户只保存一份设备记录，后注册会覆盖前一个。

### 模拟多个设备

**Linux / macOS / Termux：**

```bash
HOME=/tmp/alice python demo.py
HOME=/tmp/bob python demo.py
```

或每次测试前清空：

```bash
rm -rf ~/.face_auth
```

**Windows PowerShell：**

```powershell
Remove-Item -Recurse -Force "$HOME\.face_auth"
```

### 多设备注册

服务端可以保存多个 `(user_id, device_id)`：

```python
enroll(face_a, "alice", "device-phone", SERVER)
enroll(face_a, "alice", "device-pad", SERVER)
enroll(face_b, "bob", "device-phone", SERVER)
```

认证时各自使用自己的 `~/.face_auth/device.json`。

---

## 十一、离线解锁流程

离线解锁不访问服务器，只使用本地记录：

```python
from core.face import MockFaceRecognizer
from client.unlock_offline import unlock_offline

fr = MockFaceRecognizer()
face = fr.extract_feature({"face": "alice", "frame": 2})

local_key, status = unlock_offline(face)
print(status)
print(local_key.hex() if local_key else None)
```

成功时 `status == "ok"`，返回派生出的 `local-data-key`。  
失败时返回 `None` 与失败原因。

注意：

- 离线时无法检查服务器吊销状态；
- 离线解锁只用于本地数据密钥；
- 联网后应重新执行在线认证；
- 连续失败 5 次触发 300 秒冷却。

---

## 十二、强制删除与吊销

```python
from client.wipe import force_wipe

force_wipe("http://127.0.0.1:8000", revoke=True)
```

执行内容：

1. 删除本地 `~/.face_auth/device.json`；
2. 请求服务器 `/revoke`；
3. 服务器将该设备状态改为 `revoked`；
4. 不生成恢复码；
5. 不保留备份；
6. 无法恢复，只能重新注册新设备。

也可以只删除本地记录：

```python
force_wipe(revoke=False)
```

但推荐始终传 `revoke=True`，避免服务器保留有效公钥。

---

## 十三、本地存储文件说明

默认路径：

```text
~/.face_auth/device.json
```

字段说明：

| 字段 | 说明 |
|---|---|
| `user_id` | 用户标识 |
| `device_id` | 设备标识 |
| `salt` | HKDF 盐 |
| `wrap_nonce` | 封装 `K_device` 的 AES-GCM nonce |
| `wrapped_K` | 被 `K_unlock` 封装的设备根密钥 |
| `helper` | 模糊提取器辅助数据 |
| `R_hash` | 稳定因子 `R` 的 SHA-256 校验 |
| `sk_nonce` | 封装签名私钥的 nonce |
| `sk_wrapped` | 被 `K_device` 加密的 Ed25519 私钥 |
| `eq_salt` | 方程层参数盐 |
| `template_nonce` | 模板加密 nonce |
| `template_wrapped` | 方程打乱后再 AES-GCM 加密的模板 |
| `pk` | Ed25519 公钥十六进制 |
| `fail_count` | 连续失败次数 |
| `lockout_until` | 冷却结束时间戳 |

该文件属于本地敏感状态，不要提交到仓库。`.gitignore` 已排除 `.face_auth/`。

---

## 十四、“方程打乱”层说明

实现位于 `core/equation_layer.py`：

1. 使用 PBKDF2-HMAC-SHA256 迭代 200000 次派生 64 字节参数；
2. `a = params[0] | 1`，保证为奇数，可逆；
3. `b = params[1]`；
4. `seed = params[2:34]`；
5. 对每个字节做仿射变换：

```text
y = (a * x + b) mod 256
```

6. 使用 `seed` 做确定性置换；
7. 解密时逆置换 + 逆仿射：

```text
x = a_inv * (y - b) mod 256
```

该层定位：

- 算法公开、可审计；
- 参数每设备随机派生，不写死；
- 用于模板保护/个性化混淆；
- 不单独承担安全边界；
- 核心安全仍由模糊提取器、HKDF、AES-256-GCM、Ed25519 承担。

---

## 十五、从 Mock 升级到生产

当前仓库是 MVP：

| 模块 | 当前实现 | 生产建议 |
|---|---|---|
| 人脸识别 | `MockFaceRecognizer` | InsightFace / ArcFace 等本地特征提取 |
| 活体检测 | `detect_liveness` 返回 True | 双目、红外、3D、动作活体、深度伪造检测 |
| 模糊提取器 | 中位数阈值 + 3 重重复码 | BCH / Reed-Solomon 正式模糊提取器 |
| 密钥保护 | 本地 JSON + AES-GCM | TPM / OS Keyring / Secure Enclave / HSM |
| 传输 | HTTP 本地演示 | HTTPS / TLS 1.3 |
| 服务端存储 | 内存字典 | 持久化数据库 + 审计日志 + 限速 |

替换 `MockFaceRecognizer` 时保持接口：

```python
class FaceRecognizer:
    def detect_liveness(self, image) -> bool: ...
    def extract_feature(self, image) -> Optional[List[float]]: ...
```

替换模糊提取器时保持：

```python
fuzzy_enroll(feature) -> (R, helper, R_hash)
fuzzy_recover(feature, helper, R_hash) -> Optional[R]
```

---

## 十六、安全边界与威胁模型

### 已防护

- 重放：nonce 一次性 + 60 秒窗口；
- 伪造认证：Ed25519 签名验证；
- 错误人脸：模糊提取器 `R_hash` 校验 + AES-GCM 解封失败；
- 暴力尝试：连续 5 次失败冷却 300 秒；
- 设备丢失：服务器 `/revoke` 吊销公钥；
- 模板泄露：方程层打乱 + AES-GCM 加密；
- 本地密钥导入导出：不提供导入导出接口。

### 限制与须知

- 纯 Python 无法防 root、调试器、内存转储；
- 人脸熵有限，本地离线暴力必须依赖硬件限速或 TPM；
- 照片/视频/面具攻击必须由真实活体检测承担；
- 自定义方程层不是标准加密原语，不单独承担安全边界；
- 无恢复：丢失人脸或设备损坏 = 永久失去该设备密钥；
- 离线解锁不检查服务器吊销，联网后必须重新在线认证。

---

## 十七、常见问题排查

### 1. `ModuleNotFoundError: No module named 'core'`

原因：不在项目根目录，或 `source.zip` 未解压到 `requirements.txt` 同级。

检查：

```bash
ls
```

必须有：

```text
core/
client/
server/
tests/
docs/
requirements.txt
```

### 2. `Connection refused`

原因：服务端未启动或地址端口错误。

启动：

```bash
uvicorn server.app:app --host 0.0.0.0 --port 8000
```

客户端：

```python
SERVER = "http://127.0.0.1:8000"
```

### 3. 认证返回 `face_mismatch`

原因：人脸不匹配，或连续失败 5 次进入冷却。

清理本地记录后重新注册：

```bash
rm -rf ~/.face_auth
```

Windows：

```powershell
Remove-Item -Recurse -Force "$HOME\.face_auth"
```

### 4. 返回 `locked`

原因：失败次数达到 5 次，冷却 300 秒。

等待冷却结束，或删除本地记录重新注册。

### 5. `nonce invalid or expired`

原因：nonce 已使用、超过 60 秒、或服务端重启导致内存 nonce 表清空。

重新调用 `/challenge` 获取新 nonce。

### 6. 端口被占用

换端口：

```bash
uvicorn server.app:app --host 0.0.0.0 --port 8001
```

同步修改客户端：

```python
SERVER = "http://127.0.0.1:8001"
```

### 7. Windows 找不到 `python`

安装 Python 时勾选 `Add Python to PATH`，或使用：

```powershell
py -m venv .venv
py demo.py
```

### 8. Windows PowerShell 禁止激活脚本

执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

然后重新激活：

```powershell
.\.venv\Scripts\Activate.ps1
```

---

## 十八、仓库文件清单

```text
.gitignore
LICENSE
README.md
requirements.txt
source.zip
```

`source.zip` 内包含：

```text
core/
client/
server/
tests/
docs/
.gitignore
```

`requirements.txt` 位于仓库根目录；解压 `source.zip` 到仓库根目录后即可直接运行。

---

## 十九、许可证

本项目采用仓库根目录 `LICENSE` 中声明的开源许可证。
