# AI Agent Auto-Fallback System

Hệ thống AI agent tự động fallback giữa các model: **Gemini** → **Antigravity (agy)** → **Qwen**. Khi một model thất bại hoặc không khả dụng, hệ thống sẽ tự động chuyển sang model tiếp theo.

## 📋 Mục lục

- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cài đặt](#cài-đặt)
  - [1. Cài đặt Node.js và npm](#1-cài-đặt-nodejs-và-npm)
  - [2. Cài đặt Google Gemini CLI](#2-cài-đặt-google-gemini-cli)
  - [3. Cài đặt Antigravity (agy)](#3-cài-đặt-antigravity-agy)
  - [4. Cài đặt Qwen CLI](#4-cài-đặt-qwen-cli)
  - [5. Cài đặt ripgrep (tùy chọn nhưng khuyến nghị)](#5-cài-đặt-ripgrep-tùy-chọn-nhưng-khuyến-nghị)
- [Cấu hình](#cấu-hình)
  - [1. Cấu hình biến môi trường](#1-cấu-hình-biến-môi-trường)
  - [2. Cài đặt script vào hệ thống](#2-cài-đặt-script-vào-hệ-thống)
- [Sử dụng](#sử-dụng)
  - [Cú pháp cơ bản](#cú-pháp-cơ-bản)
  - [Ví dụ](#ví-dụ)
- [Xử lý sự cố](#xử-lý-sự-cố)
- [Cấu trúc fallback](#cấu-trúc-fallback)

---

## Yêu cầu hệ thống

- **Hệ điều hành**: Linux/macOS (Windows cần WSL)
- **Node.js**: v18 trở lên
- **npm**: v9 trở lên
- **Python**: v3.8+ (cho Antigravity)
- **pip**: Python package manager
- **Git**: Để clone repositories

---

## Cài đặt

### 1. Cài đặt Node.js và npm

**Trên Ubuntu/Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Trên macOS:**
```bash
brew install node
```

**Kiểm tra cài đặt:**
```bash
node --version
npm --version
```

### 2. Cài đặt Google Gemini CLI

```bash
# Cài đặt gemini CLI toàn cục
npm install -g @google/gemini-cli

# Kiểm tra cài đặt
gemini --version
```

**Cấu hình API Key cho Gemini:**
```bash
# Tạo file .gemini/config hoặc thiết lập biến môi trường
export GEMINI_API_KEY="your-gemini-api-key"

# Hoặc thêm vào ~/.bashrc hoặc ~/.zshrc
echo 'export GEMINI_API_KEY="your-gemini-api-key"' >> ~/.bashrc
source ~/.bashrc
```

👉 Lấy API Key tại: [Google AI Studio](https://aistudio.google.com/app/apikey)

### 3. Cài đặt Antigravity (agy)

```bash
# Clone repository
git clone https://github.com/antigravity-developers/antigravity.git
cd antigravity

# Cài đặt bằng pip
pip install -e .

# Hoặc cài đặt trực tiếp
pip install antigravity

# Kiểm tra cài đặt
agy --version
```

**Cấu hình API Key cho Antigravity:**
```bash
export ANTY_API_KEY="your-antigravity-api-key"

# Thêm vào ~/.bashrc hoặc ~/.zshrc
echo 'export ANTY_API_KEY="your-antigravity-api-key"' >> ~/.bashrc
source ~/.bashrc
```

### 4. Cài đặt Qwen CLI

```bash
# Cài đặt qwen CLI toàn cục
npm install -g @anthropic/qwen-cli

# Hoặc nếu có package khác
npm install -g qwen-cli

# Kiểm tra cài đặt
qwen --version
```

**Cấu hình API Key cho Qwen:**
```bash
export QWEN_API_KEY="your-qwen-api-key"

# Thêm vào ~/.bashrc hoặc ~/.zshrc
echo 'export QWEN_API_KEY="your-qwen-api-key"' >> ~/.bashrc
source ~/.bashrc
```

### 5. Cài đặt ripgrep (tùy chọn nhưng khuyến nghị)

Ripgrep (`rg`) giúp tìm kiếm file nhanh hơn trong quá trình AI phân tích code.

**Trên Ubuntu/Debian:**
```bash
sudo apt-get install -y ripgrep
```

**Trên macOS:**
```bash
brew install ripgrep
```

**Kiểm tra cài đặt:**
```bash
rg --version
```

---

## Cấu hình

### 1. Cấu hình biến môi trường

Tạo file cấu hình với tất cả API keys:

```bash
# Tạo hoặc chỉnh sửa file ~/.bashrc (hoặc ~/.zshrc nếu dùng zsh)
nano ~/.bashrc
```

Thêm các dòng sau:
```bash
# AI Agent Configuration
export GEMINI_API_KEY="your-gemini-api-key"
export ANTY_API_KEY="your-antigravity-api-key"
export QWEN_API_KEY="your-qwen-api-key"

# Optional: Custom paths if not in default locations
# export GEMINI_BIN="$HOME/.npm-global/bin/gemini"
# export AGY_BIN="$HOME/.local/bin/agy"
# export QWEN_BIN="$HOME/.npm-global/bin/qwen"
```

Áp dụng thay đổi:
```bash
source ~/.bashrc
```

### 2. Cài đặt script vào hệ thống

```bash
# Di chuyển script đến thư mục binary
sudo cp ai-agent /usr/local/bin/ai-agent

# Cấp quyền thực thi
sudo chmod +x /usr/local/bin/ai-agent

# Kiểm tra cài đặt
ai-agent --help
```

**Hoặc** nếu muốn giữ script trong project và tạo symlink:
```bash
# Tạo symlink
ln -s $(pwd)/ai-agent /usr/local/bin/ai-agent

# Cấp quyền thực thi cho script gốc
chmod +x ai-agent
```

---

## Sử dụng

### Cú pháp cơ bản

```bash
ai-agent -p "Your prompt here"
```

**Các tùy chọn:**
- `-p`, `--prompt`: Prompt cho AI agent
- Các flag khác sẽ được chuyển thẳng đến AI backend

### Ví dụ

**1. Chạy với prompt đơn giản:**
```bash
ai-agent -p "Viết một hàm Python để tính giai thừa"
```

**2. Chạy với prompt dài:**
```bash
ai-agent -p "Phân tích code trong thư mục hiện tại và đề xuất cải thiện hiệu suất"
```

**3. Chạy với các flag bổ sung:**
```bash
ai-agent -p "Tạo file README.md" --some-other-flag
```

**4. Kiểm tra xem AI nào đang được sử dụng:**
```bash
# Hệ thống sẽ hiển thị log như:
# --- AI Fallback Execution (gemini > agy > qwen) ---
# [1/3] Trying gemini...
```

---

## Xử lý sự cố

### Lỗi: "All AI backends failed or not found"

**Nguyên nhân:** Không có AI backend nào được cài đặt hoặc cấu hình đúng.

**Giải pháp:**
1. Kiểm tra xem các binary có tồn tại không:
   ```bash
   which gemini
   which agy
   which qwen
   ```

2. Kiểm tra biến môi trường:
   ```bash
   echo $GEMINI_API_KEY
   echo $ANTY_API_KEY
   echo $QWEN_API_KEY
   ```

3. Đảm bảo các binary có quyền thực thi:
   ```bash
   chmod +x $(which gemini)
   chmod +x $(which agy)
   chmod +x $(which qwen)
   ```

### Lỗi: Permission denied

**Giải pháp:**
```bash
sudo chmod +x /usr/local/bin/ai-agent
```

### Lỗi: Command not found

**Giải pháp:**
- Đảm bảo `/usr/local/bin` nằm trong PATH
- Hoặc sử dụng đường dẫn đầy đủ: `/usr/local/bin/ai-agent -p "prompt"`

### Kiểm tra log chi tiết

Script sẽ output log ra stderr để debug:
```bash
ai-agent -p "test prompt" 2>&1 | tee debug.log
```

---

## Cấu trúc fallback

Hệ thống hoạt động theo thứ tự ưu tiên:

```
┌─────────────┐
│   Gemini    │ ← Thử đầu tiên
└──────┬──────┘
       │ Failed
       ▼
┌─────────────┐
│ Antigravity │ ← Thử thứ hai
│    (agy)    │
└──────┬──────┘
       │ Failed
       ▼
┌─────────────┐
│    Qwen     │ ← Thử cuối cùng
└──────┬──────┘
       │ Failed
       ▼
   ❌ Error
```

**Lưu ý:**
- Nếu Gemini thành công, các backend còn lại không được gọi
- Nếu Gemini thất bại (lỗi hoặc timeout), hệ thống tự động chuyển sang Antigravity
- Nếu cả Gemini và Antigravity đều thất bại, hệ thống thử Qwen
- Nếu tất cả đều thất bại, script trả về exit code 1

---

## Bảo trì

### Cập nhật các AI CLI tools

```bash
# Cập nhật Gemini
npm update -g @google/gemini-cli

# Cập nhật Antigravity
pip install --upgrade antigravity

# Cập nhật Qwen
npm update -g @anthropic/qwen-cli
```

### Xem version của script

```bash
# Xem thông tin script
head -n 5 /usr/local/bin/ai-agent
```

---

## License

Script này được phân phối dưới giấy phép MIT.

---

## Hỗ trợ

Nếu gặp vấn đề, vui lòng:
1. Kiểm tra log output từ script
2. Đảm bảo tất cả API keys đã được cấu hình đúng
3. Kiểm tra kết nối internet
4. Verify các binary có thể chạy độc lập

---

**Tác giả:** Gemini CLI  
**Mô tả:** Wrapper script cho Gemini, Antigravity (agy), và Qwen với logic fallback tự động.
