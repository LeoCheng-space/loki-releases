# Loki

在自己電腦上執行的 AI 助理：可以聊天、用語音對話，也能在你同意後幫你開程式和網站。

這裡只放安裝檔。

## 需要什麼

- Ubuntu 24.04 以上，Intel 或 AMD 的 64 位元電腦
- 建議有 8 GB 顯示記憶體的顯示卡，沒有的話回答會比較慢

## 安裝

1. 安裝 [Ollama](https://ollama.com/download/linux)，再下載聊天模型（約 3.4 GB）：

   ```bash
   ollama pull qwen3.5:4b
   ```

2. 到[最新版本](https://github.com/LeoCheng-space/loki-releases/releases/latest)下載 `loki-assistant_版本_amd64.deb`，在下載的資料夾執行：

   ```bash
   sudo apt install ./loki-assistant_*_amd64.deb
   ```

3. 想用語音的話，下載語音模型（約 530 MB）：

   ```bash
   python3 /opt/loki/ui/download_voice.py
   ```

4. 從應用程式選單打開 Loki。

## 更新

安裝時會加入 Loki 的更新來源，之後和其他 Ubuntu 軟體一起更新：

```bash
sudo apt update && sudo apt install --only-upgrade loki-assistant
```

## 你的資料

記憶、對話和設定都放在你自己電腦的 `~/.local/share/loki`，更新或移除 Loki 都不會刪除。
聊天模型在你的電腦上執行。只有選用微軟的聲音時，Loki 唸出來的回答才會傳給微軟，第一次使用前會先問你。

## 移除

```bash
sudo apt purge loki-assistant
```
