# 挑码助手 · 授权与配置

## 结构
- `used.json` —— 授权登记表：`{items:[{k,a,at,exp}]}`，`k`=码哈希，`a`=已绑定设备指纹
- `lic/<k>.enc` —— 每枚授权码各自一份加密配置（同一份明文，不同密钥）

## App 里的流程
1. 首次输入授权码 → 取 `lic/<k>.enc` → 用码解密成功即证明码有效
2. 读 `used.json`：该码已绑定别的设备 → 拒绝；未登记 → 写入「码哈希 + 本机指纹」完成登记
3. 点「检查更新」→ 先读 `used.json` 比对码与指纹 → 通过才拉最新密文，替换本地配置

## 当前码（到期 2027-12-17）
- `TM-7K4M-9PQR-3XTV-H2WD`
- `TM-4Q8R-UFPZ-85D5-G8TM`
- `TM-CW4T-WG3S-YETH-QS2R`
- `TM-ZTD2-7MGA-EPKT-MTTY`
- `TM-5GY7-GURG-YE2V-VM8F`
- `TM-GDE4-RP5T-UYAE-ZRT4`
