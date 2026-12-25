# face-unlock-auth

Python 开源人脸解锁与多人联网认证 MVP。

## 特性
- 本地设备根密钥 K_device，不提供导入/导出接口
- 人脸 → 模糊提取器 → 解锁 K_device
- 在线：nonce 挑战 + Ed25519 验签，多人多设备
- 离线：刷脸解锁本地数据密钥
- 方程打乱：参数化仿射+置换，参数每设备随机派生，保护模板
- 不可恢复：强制删除本地密钥并吊销服务器公钥
- 失败限速：5 次失败冷却 300 秒

## 安全边界
- 开源代码/协议；不开源人脸、模板、密钥、helper 数据
- 自定义方程层是混淆/个性化层，不单独承担安全边界
- 核心：模糊提取器 + HKDF + AES-256-GCM + Ed25519 + TLS
- 纯 Python 无法防 root/内存转储，生产接 TPM/OS keyring
- 当前人脸与模糊提取器为 Mock/简化版，生产换真实活体 + BCH/Reed-Solomon

## 运行
```bash
pip install -r requirements.txt
uvicorn server.app:app --host 0.0.0.0 --port 8000
pytest -q