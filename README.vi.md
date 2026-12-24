<div align="center">

<a href="https://usemagpie.ai"><img src="site/public/img/icon-256.png" width="112" alt="magpie"></a>

# magpie

### Gom mọi gói đăng ký về một chỗ, dùng với bất kỳ agent nào.

> Nhánh này bổ sung giao diện tiếng Việt cho Magpie. Các nút tải xuống bên dưới dẫn đến bản phát hành chính thức của dự án gốc. Xem [đề xuất tích hợp tiếng Việt](https://github.com/yetone/magpie/issues/10614).

**Dùng Claude Code với ChatGPT Pro. Dùng Codex với Claude Max. Dùng Claude Desktop với GLM Coding Plan.**<br>
Chỉ cần thêm mỗi gói đăng ký bạn trả tiền một lần là mọi agent đều dùng được tất cả các gói đó.<br>
Bạn có thể dùng mỗi gói đăng ký với các agent khác ngoài agent mà bạn mua gói đó để dùng. Khi một gói hết lượt, gói tiếp theo sẽ tự động tiếp quản.

[![Release](https://img.shields.io/github/v/release/yetone/magpie-releases?label=release&color=111111)](https://github.com/yetone/magpie-releases/releases/latest) [![Stars](https://img.shields.io/github/stars/yetone/magpie?style=flat&color=111111)](https://github.com/yetone/magpie/stargazers) [![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/vGSnD3ZKQF) [![License](https://img.shields.io/badge/license-MIT-111111)](LICENSE)<br>
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white) ![Windows](https://img.shields.io/badge/Windows-0078D4?logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Termux](https://img.shields.io/badge/Termux-000000?logo=android&logoColor=white)

Cảm ơn [Kimi](https://usemagpie.ai/go/kimi/readme) đã hỗ trợ magpie và cộng đồng mã nguồn mở.

<sub>Nhà tài trợ</sub>

<a href="https://usemagpie.ai/go/wandapi/readme"><picture><source media="(prefers-color-scheme: dark)" srcset="site/public/img/sponsor-wandapi-dark.svg"><img src="site/public/img/sponsor-wandapi.svg" width="200" height="50" alt="WandAPI"></picture></a>&emsp;&emsp;<a href="https://usemagpie.ai/go/aigocode/readme"><picture><source media="(prefers-color-scheme: dark)" srcset="site/public/img/sponsor-aigocode-readme-dark.png"><img src="site/public/img/sponsor-aigocode-readme.png" width="200" height="50" alt="AIGoCode"></picture></a><br>
<a href="https://usemagpie.ai/go/modelgo/readme"><picture><source media="(prefers-color-scheme: dark)" srcset="site/public/img/sponsor-modelgo-dark.svg"><img src="site/public/img/sponsor-modelgo.svg" width="200" height="50" alt="ModelGo"></picture></a>&emsp;&emsp;<a href="https://usemagpie.ai/go/packyapi/readme"><picture><source media="(prefers-color-scheme: dark)" srcset="site/public/img/sponsor-packyapi-dark.svg"><img src="site/public/img/sponsor-packyapi.svg" width="200" height="50" alt="PackyCode"></picture></a>

**[Trang web](https://usemagpie.ai)** &nbsp;·&nbsp; **[Tải xuống](https://usemagpie.ai/#get)** &nbsp;·&nbsp; **[Tài liệu](https://usemagpie.ai/docs/start)** &nbsp;·&nbsp; **[Tài liệu tham khảo](docs/reference.md)** &nbsp;·&nbsp; **[Tiện ích mở rộng](https://github.com/magpie-community/plugins)** &nbsp;·&nbsp; **[Discord](https://discord.gg/vGSnD3ZKQF)** &nbsp;·&nbsp; [English](README.md) · [简体中文](README.zh-CN.md) · **Tiếng Việt**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/agents-dark.png">
  <img src="site/public/img/agents-light.png" width="900" alt="magpie's Agents page: Claude Code on Kimi K3, Codex on DeepSeek V4 Pro, Gemini CLI on GLM-5.3, each picked from one list">
</picture>

</div>

<br>

## magpie có phù hợp với bạn không?

Mỗi agent lưu model trong tệp riêng, theo định dạng riêng, với các khóa và URL cơ sở riêng. Gói đăng ký bạn trả tiền chỉ dùng được trong đúng một agent. magpie gom tất cả vào một ứng dụng và một cổng kết nối cục bộ:

- **Gom tất cả các gói bạn trả tiền**: gói Claude, ChatGPT, Copilot, Gemini hoặc Grok mà bạn đã đăng nhập, các gói lập trình bán dưới dạng khóa (GLM, Kimi Code, Volcengine, Bailian, StepFun), các khóa tính phí theo mức sử dụng và các model cục bộ. Mọi agent đều có thể dùng tất cả các lựa chọn này.
- **Chọn bất kỳ model nào cho bất kỳ agent nào** từ một danh sách duy nhất. magpie chỉ sửa mục cần thiết trong cấu hình riêng của agent.
- **Tiếp tục hoạt động khi hết hạn mức**: tài khoản tiếp theo của nhà cung cấp sẽ tiếp quản, còn nhóm định tuyến sẽ chuyển sang model hoặc nhà cung cấp khác, nên agent không thấy lỗi. Nếu chỉ có một tài khoản và không có nhóm định tuyến, sẽ không có lựa chọn để chuyển sang và agent sẽ nhận được lỗi.
- **Giữ thông tin bí mật của bạn ngoài máy chủ của nhà cung cấp**: khi bạn bật tính năng che dữ liệu nhạy cảm trong **Settings → Privacy & Security** (mặc định tắt), các khóa, mật khẩu và địa chỉ email trong lời nhắc sẽ được che ngay trên máy tính của bạn trước khi yêu cầu được gửi đi, rồi được khôi phục trong câu trả lời.

magpie dành cho bạn nếu bạn dùng nhiều agent, nhiều nhà cung cấp hoặc nhiều tài khoản. Nếu bạn chỉ dùng một agent với gói đăng ký của chính nhà cung cấp đó và thấy như vậy là đủ, bạn không cần đến magpie.

Chạy trên macOS, Windows và Linux (ứng dụng trên thanh menu, giao diện cửa sổ, TUI, giao diện web và CLI), trong Docker và trên Termux.

## Bắt đầu nhanh

**1 · Cài đặt.** Tải ứng dụng từ **[usemagpie.ai](https://usemagpie.ai)** hoặc chạy lệnh sau:

```sh
curl -fsSL https://usemagpie.ai/install.sh | sh
```

<sub>Các bản dựng cho Mac đều được ký và công chứng, mỗi tệp phát hành đều kèm chứng thực bản dựng của GitHub Actions (`gh attestation verify <file> -R yetone/magpie-releases`), và mọi bản dựng đều tự cập nhật. Trên Linux, tập lệnh cài ứng dụng đồ họa. Nếu máy có giao diện đồ họa nhưng thiếu WebKitGTK 4.1, tập lệnh sẽ cài WebKitGTK 4.1 trước bằng trình quản lý gói của bạn (sudo sẽ hỏi mật khẩu). Nếu không có môi trường đồ họa hoặc không có terminal để hỏi mật khẩu, tập lệnh sẽ cài bản dành cho terminal và cho biết cần cài thêm gói nào. Dùng `--gui` hoặc `--tui` để chọn phiên bản. Nếu ở sau tường lửa, dùng `--proxy` hoặc `--mirror`. Với Nix, dùng `nix profile install github:yetone/magpie-releases` (`#magpie-cli` cho bản dành cho terminal, hỗ trợ Linux và máy Mac dùng chip Apple silicon, được cập nhật theo mỗi bản phát hành). Bạn cũng có thể dùng `go install github.com/yetone/magpie@latest` hoặc [image Docker](https://usemagpie.ai/docs/docker). Để gỡ magpie, chạy `curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall`. Lệnh này khôi phục các agent về trạng thái ban đầu rồi gỡ những gì tập lệnh đã cài (nếu magpie đã bị xóa, lệnh sẽ tải lại magpie để khôi phục các agent). Cài đặt của bạn trong `~/.config/magpie` được giữ lại trừ khi bạn thêm `--purge`.</sub>

**2 · Thêm nhà cung cấp.** Mở magpie và vào **Providers → Add provider**. Chọn một cấu hình có sẵn và dán khóa vào, hoặc đăng nhập bằng tài khoản có gói đăng ký.

**3 · Chọn model** cho từng agent trên trang **Agents**. Khi bạn bắt đầu một phiên mới, agent sẽ dùng model mới.

Bạn cũng có thể làm tất cả ngay trong terminal:

```sh
magpie provider add deepseek sk-…              # a preset needs only the key
magpie claude deepseek/deepseek-v4-pro          # Claude Code on DeepSeek
magpie codex moonshot/kimi-k2.5                 # Codex on Kimi
magpie group add "Opus anywhere" models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
magpie claude group/opus-anywhere               # fails over between subscriptions
magpie save work && magpie use work             # profiles
magpie quota                                    # what's left on every plan
magpie settings set theme dark                  # every Settings switch, from the terminal
magpie tool generate_image "a magpie, watercolour" -o hero.png   # magpie's image, vision and search tools, called directly
magpie tui                                      # the whole thing, in a terminal
```

magpie tìm các gói đăng ký mà agent của bạn đang dùng bằng cách đọc thông tin đăng nhập của các agent (các tệp của Claude Code và Codex, cùng với Keychain). Để magpie không đọc thông tin này, hãy tắt Settings → Privacy & Security → *Subscription accounts* hoặc chạy `magpie accounts discovery off` (`on` để bật lại). `MAGPIE_NO_ACCOUNTS=1` tắt tính năng này cho một lần chạy mà không thay đổi cài đặt đã lưu. Các nhà cung cấp dùng khóa API vẫn hoạt động dù tính năng này bật hay tắt. `MAGPIE_NO_KEYCHAIN=1` chỉ ngăn magpie truy cập kho thông tin xác thực của hệ thống trong một lần chạy (Keychain trên macOS, Secret Service trên Linux, Credential Manager trên Windows). Trong lần chạy đó, magpie không đọc, ghi hay xóa mục nào trong kho và vẫn đọc thông tin đăng nhập lưu trong tệp, chẳng hạn như `auth.json` của Codex, như thường lệ.

## Các agent được hỗ trợ

<table>
<tr><td>

Claude Code · Claude Desktop · Claude Science · cc-haha · Codex · Gemini CLI · Antigravity CLI · Dim · OpenCode · OpenChamber · MiMo Code · DevEco Code · Pi · oh-my-pi · StepCode · MothX · PenguinHarness · Aside · OmO · Prime Agent · mu · Feynman · Goose · Cursor CLI · Cursor Private Inference · Zed · VS Code Chat · VS Code Insiders · VSCodium Chat · Zoo Code · JetBrains Air · Air (JetBrains IDEs) · Copilot (JetBrains) · Copilot CLI · GitHub Copilot · Crush · DeepSeek Harness · Reasonix Studio · Command Code · fx · Devin · Hermes Agent · Mister Morph · Kimi Code · jcode · Mistral Vibe · Bub · Qwen Code · Muse Code · Empryo · oi · nanobot · miniQ · Paimon · MiniMax Code · Droid · Cline · Qoder · Qoder CN · Grok Build CLI · Kigi · Grok App · ZCode · WorkBuddy · WorkBuddy AI · CodeBuddy · Pencil · Paseo · OpenPencil · OpenBot · Craft Agents · Tuanjie Cowork · NewMax · PopAgent · LiveAgent · Raycast · Tinycast · Wox · Juggler · NextAI Translator · DeepTutor · Kiro Crew · OpenMausBot · PI-Desktop · T3 Code · OpenHanako · AtomCode · Open Code Review · Snow CLI · Alma · Shelley · Cindy · Lody · AionUi · Cherry Studio · Ante · AstrBot · QwenPaw · OpenClaw · Avibe · Kun · Nowledge Mem

</td></tr>
</table>

magpie chỉ hiển thị những agent đã được cài đặt trên máy bạn. Bạn có thể xem hướng dẫn thiết lập cho một số agent trong [tài liệu tham khảo](docs/reference.md#notes-on-some-agents). Bất kỳ công cụ nào khác cho phép đặt URL cơ sở cũng có thể dùng cổng API này:

```sh
export OPENAI_BASE_URL=http://127.0.0.1:3425/v1     OPENAI_API_KEY=magpie
export ANTHROPIC_BASE_URL=http://127.0.0.1:3425     ANTHROPIC_API_KEY=magpie
export GOOGLE_GEMINI_BASE_URL=http://127.0.0.1:3425 GEMINI_API_KEY=magpie
```

## Cách các thành phần phối hợp

Cổng API tại `127.0.0.1:3425` hỗ trợ OpenAI Chat, OpenAI Responses, Anthropic Messages và Gemini, đồng thời chuyển đổi giữa các giao thức này, kể cả khi truyền dữ liệu theo luồng, gọi công cụ và suy luận.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/architecture-dark.svg">
  <img src="site/public/img/architecture.svg" alt="How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them through routing groups and plugins to your API keys, subscriptions and local models.">
</picture>


## Các tính năng

### Model nào cũng được, agent nào cũng được

Nhấp vào một giá trị để mở danh sách có ô tìm kiếm, chứa tất cả model của mọi nhà cung cấp bạn đã thêm, theo dạng `provider/model`. Cấu hình của agent được ghi lại bằng thao tác nguyên tử, giữ nguyên các chú thích, thứ tự và định dạng. **Hồ sơ** lưu thiết lập của tất cả agent dưới một tên chung ("Budget", "Focus") và cho phép khôi phục toàn bộ thiết lập đó chỉ bằng một thao tác. Mỗi agent cũng có thể có danh sách model rút gọn riêng, và hồ sơ cũng lưu danh sách đó.

<table>
<tr>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/panel-dark.png">
  <img src="site/public/img/panel-light.png" alt="The menu bar panel">
</picture>
</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/picker-dark.png">
  <img src="site/public/img/picker-light.png" alt="The model picker">
</picture>
</td>
</tr>
</table>

### Che dữ liệu nhạy cảm

Agent đưa những gì đọc được vào prompt: tệp `.env`, tệp cấu hình hay nhật ký có chứa token. Khi bạn bật tính năng che dữ liệu nhạy cảm, magpie thay các giá trị đó bằng chuỗi giữ chỗ ngay trên máy bạn trước khi gửi yêu cầu, rồi khôi phục giá trị gốc trong phản hồi. Agent và các tệp của bạn vẫn giữ giá trị thật, còn nhà cung cấp không bao giờ thấy chúng.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/masking-dark.png">
  <img src="site/public/img/masking-light.png" width="900" alt="Insights › Masking: 5,812 values kept from vendors in 7 days, flowing from Claude Code and Codex through magpie to OpenAI, Kimi and DeepSeek, and each request's masked values">
</picture>

| | |
| :-- | :-- |
| **Hai cách phát hiện** | Dùng quy tắc để nhận diện những giá trị có thể xác định chắc chắn (khóa API, khóa riêng, token, địa chỉ email, số thẻ và số giấy tờ tùy thân có tổng kiểm tra hợp lệ). Nếu muốn, bạn có thể dùng thêm một model chạy ngay trên máy để tìm tên, địa chỉ và mật khẩu mà quy tắc không phát hiện được (tải xuống 1,6 GB, chạy trên CPU) |
| **Khôi phục ở mọi nơi** | Mỗi giá trị được thay bằng một chuỗi giữ chỗ như `{{API_KEY_k3v9x2mq}}`. Mọi chuỗi giữ chỗ trong phản hồi đều được thay lại bằng giá trị gốc, kể cả trong văn bản truyền theo luồng và các đối số gọi công cụ, để lệnh do agent chạy nhận được khóa thật |
| **Mọi thứ vẫn hoạt động** | Mỗi giá trị luôn dùng cùng một chuỗi giữ chỗ, nên cuộc trò chuyện, bộ nhớ đệm prompt và chữ ký suy luận vẫn hợp lệ. Sau khi được che lần đầu, giá trị đó sẽ tiếp tục được che ở mọi nơi nó xuất hiện |
| **Không bao giờ ghi xuống đĩa** | Các giá trị chỉ được giữ trong bộ nhớ. Nhật ký lưu loại, độ dài và vài ký tự đầu của mỗi giá trị. Nếu tính năng che dữ liệu nhạy cảm đang bật nhưng không chạy được, yêu cầu sẽ bị chặn (503) và không bao giờ được gửi nguyên văn |
| **Bạn có thể kiểm tra** | **Insights › Masking** liệt kê mọi yêu cầu đã được chỉnh sửa và hiển thị cạnh nhau dữ liệu gốc cùng dữ liệu thay thế mà nhà cung cấp nhận được. Mục **Try it** trong Settings cho bạn xem trước văn bản sau khi xử lý |
| **Quy tắc của bạn** | Bật hoặc tắt riêng cho dữ liệu bí mật và dữ liệu cá nhân, chọn các loại cụ thể hơn (hộ chiếu, IBAN, MAC, IP công khai…), thêm từ và mẫu của riêng bạn, rồi chọn cách xử lý khi phát hiện một giá trị: che (**Mask**), chỉ cảnh báo (**Warn**) hoặc chặn (**Block**) |

Điểm đánh đổi là model chỉ thấy `{{API_KEY_…}}` thay cho khóa thật, nên không thể xử lý tác vụ cần đến chính giá trị đó (ví dụ: vì sao token này bị từ chối?). Hãy thêm những giá trị như vậy vào mục **Never mask**. Đôi khi quy tắc có thể nhận diện sai, và bạn có thể xem các trường hợp đó trên trang Masking. Tính năng này mặc định tắt và bạn có thể bật trong **Settings → Privacy & Security**. Các địa chỉ email dùng tên miền dành riêng cho ví dụ (`example.com`, `.test`, `.invalid`) được giữ nguyên.

### Nhà cung cấp

Chọn một cấu hình có sẵn rồi dán khóa vào. Danh sách model do nhà cung cấp cung cấp, còn tên và mức độ suy luận được bổ sung từ [models.dev](https://models.dev). Vì vậy, model ra mắt sáng nay sẽ xuất hiện trong danh sách chọn ngay lần làm mới tiếp theo.

> **Các cấu hình có sẵn bao gồm** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime và Mantle) · DeepSeek · Kimi · Zhipu GLM · MiniMax · StepFun · LongCat · Qwen · Baidu Qianfan · Tencent Cloud · Huawei Cloud MaaS · Volcengine Ark · Mistral · Voyage AI · Groq · Nous Portal · Meta Model API · xAI · OpenRouter · Vercel AI Gateway · GMI Cloud · Nebius Token Factory · Synthetic · ai& · Together · Fireworks · Fireworks Nexus · SiliconFlow · NVIDIA NIM · ModelScope · Ollama · LM Studio … và bất kỳ URL nào tương thích với OpenAI hoặc Anthropic.

Tính năng **Nhập** đưa các nhà cung cấp từ CC Switch, Claude Code, Codex và Alma vào magpie. Liên kết **[Thêm vào magpie](https://usemagpie.ai/docs/import)** cho phép trang web của nhà cung cấp chuyển cấu hình sang magpie chỉ bằng một cú nhấp. Mỗi khóa và mỗi tài khoản đều có thể dùng proxy riêng.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/add-dark.png">
  <img src="site/public/img/add-light.png" width="900" alt="Add provider: subscriptions to sign in to, vendors, relays and local servers">
</picture>

### Gói đăng ký

Khi bạn đăng nhập vào một agent, magpie có thể dùng các model thuộc gói đăng ký của agent đó và cung cấp chúng cho mọi agent khác dưới dạng một nhà cung cấp. Nếu bạn thêm nhiều tài khoản cho cùng một gói đăng ký, magpie sẽ tự chuyển sang tài khoản khác khi tài khoản đang dùng gặp sự cố.

- **Claude**: chạy trực tiếp tệp thực thi `claude` trên máy và kết nối các công cụ của agent qua MCP
- **Codex / ChatGPT**: dùng các model trong gói đăng ký ChatGPT của bạn từ mọi agent khác
- **GitHub Copilot**, **Gemini (Code Assist)**, **Antigravity** (qua agy CLI của bạn), **Grok (SuperGrok)** và các dịch vụ khác
- **Mọi plugin xác thực của OpenCode hoặc gói pi** trên npm

Tính năng **Khởi động hằng ngày** bắt đầu khung 5 giờ của từng tài khoản Claude và ChatGPT vào thời điểm bạn chọn, hoặc ngay khi khung trước đó được đặt lại.

### Nhóm định tuyến

Một **nhóm định tuyến** gộp nhiều model thành một lựa chọn duy nhất cho agent, chẳng hạn như `group/daily-coding`. Cổng kết nối phân bổ yêu cầu qua các khóa và tài khoản của tất cả thành viên trong nhóm:

| Chế độ | Cách hoạt động |
| :-- | :-- |
| **`smart`** | Trong số các gói đăng ký còn hạn mức, dùng gói sắp được cấp lại hạn mức nhất để giảm phần hạn mức bỏ phí khi đặt lại |
| **`order`** | Dùng model đầu tiên cho đến khi model đó không thể trả lời, rồi chuyển sang model tiếp theo |
| **`rotate`** | Chuyển sang thành viên tiếp theo sau mỗi lượt; khi Stays ở chế độ Tự động, một cuộc trò chuyện DeepSeek API sẽ ở lại chừng nào DeepSeek vẫn còn bộ nhớ đệm của nó |
| **`usage`** | Ưu tiên thành viên được sử dụng ít nhất |
| **`pace`** | Dùng tài khoản có hạn mức tuần còn lại tính trên mỗi giờ cho đến lúc đặt lại cao nhất |

Cuộc trò chuyện **tiếp tục dùng tài khoản đã trả lời** chừng nào bộ nhớ đệm lời nhắc của nhà cung cấp còn hữu ích. Các nhóm có thể chứa nhóm khác. Với **[Định tuyến theo mục đích](https://usemagpie.ai/docs/intent)**, một model nhỏ do bạn chọn sẽ đọc từng lượt mới để chuyển các bài kiểm thử đến model mạnh và các câu hỏi nhanh đến model có chi phí thấp. Màn hình Định tuyến hiển thị từng quyết định theo thời gian thực.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/routing-dark.png">
  <img width="760" src="site/public/img/routing-light.png" alt="The Routing view: four agents through magpie to seven providers, live">
</picture>

<table>
<tr>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/intent-trace-dark.png">
  <img src="site/public/img/intent-trace-light.png" alt="An intent-routed turn, explained step by step">
</picture>
</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/nested-routing-dark.png">
  <img src="site/public/img/nested-routing-light.png" alt="A routing group inside a routing group">
</picture>
</td>
</tr>
</table>

### Plugin

```sh
magpie plugin add opencode-gemini-auth   # an OpenCode plugin from npm
magpie plugin login google-plugin        # its own sign-in flow, in magpie
```

Plugin chạy trên [Bun](https://bun.sh). Bun sẽ được tải xuống khi có plugin cần đến lần đầu tiên. Plugin đảm nhiệm việc đăng nhập, liệt kê các model của mình và gửi từng yêu cầu. Agent sử dụng các model đó như với bất kỳ nhà cung cấp nào khác. Bạn có thể khám phá **[magpie-community/plugins](https://github.com/magpie-community/plugins)** hoặc [tự viết plugin](https://usemagpie.ai/docs/plugins).

> **Đã viết plugin? Hãy giữ nó trong kho của riêng bạn.** Bạn không cần gửi nó vào magpie-community/plugins. Gắn chủ đề `magpie-plugin` cho kho GitHub của bạn, và trang Plugins của magpie sẽ liệt kê nó trong vài phút, dưới tên bạn.

Plugin cũng có thể đóng vai trò **middleware của gateway**, dùng JavaScript để xem mọi dữ liệu mà các agent gửi đi và nhận về. `onRequest` có thể sửa hoặc từ chối yêu cầu, `onEvent` xem từng sự kiện được truyền về, còn `onResponse` xem toàn bộ phản hồi. Nếu một hook phát sinh ngoại lệ hoặc chạy quá lâu, yêu cầu sẽ được giữ nguyên.

```js
// alias.middleware.js — magpie plugin add ./alias.middleware.js
export function onRequest(body, ctx) {
  if (body.model === "fast") return { ...body, model: "deepseek/deepseek-chat" };
}
```

<details>
<summary><b>Middleware có sẵn</b>, phần lớn cung cấp các tính năng mà <a href="https://github.com/QuantumNous/new-api">New API</a> áp dụng cho các kênh của mình và dùng cùng định dạng JSON</summary>

<br>

| Gói | Chức năng |
| :-- | :-- |
| `param-override` | `param_override` của New API cho phép đặt giá trị, xóa, di chuyển hoặc sửa các trường trong yêu cầu theo điều kiện, hoặc từ chối yêu cầu |
| `model-map` | `model_mapping` của New API dùng tên khác cho model khi gửi yêu cầu và giữ tên được yêu cầu trong phản hồi |
| `system-prompt` | Áp dụng lời nhắc hệ thống của bạn cho mọi yêu cầu hoặc chỉ cho yêu cầu của một số agent hoặc model |
| `word-guard` | Bộ lọc từ nhạy cảm của New API có thể từ chối nội dung có từ nhạy cảm hoặc che các từ đó trong nội dung người dùng gửi và trong phản hồi |
| `think-tags` | Xóa `<think>…</think>` khỏi phản hồi hoặc chèn `reasoning_content` vào phản hồi |

```sh
magpie plugin add @magpie-community/middleware-model-map
magpie plugin options model-map '{"mapping": {"fast": "deepseek/deepseek-chat"}}'
```

Bạn có thể tìm các middleware này trong Plugins › Discover › Gateway middleware. Xem [Middleware của gateway](https://usemagpie.ai/docs/plugins#middleware).

</details>

### Mức sử dụng và chi phí

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/public/img/usage-dark.png">
  <img src="site/public/img/usage-light.png" width="900" alt="The Usage page: balances, tokens, cache hit rate and cost">
</picture>

| | |
| :-- | :-- |
| **Token và chi phí** | Theo dõi token, lượt đọc và ghi bộ nhớ đệm, quá trình suy luận và lượt gọi, cùng chi phí tính theo giá niêm yết bằng đô la hoặc nhân dân tệ. Bạn có thể đặt giá riêng cho bất kỳ model nào |
| **Hạn mức** | Xem số dư và chu kỳ hạn mức của từng khóa, gói đăng ký và tài khoản (`magpie quota`), đồng thời nhận lời nhắc trước khi chu kỳ mới bắt đầu nếu hạn mức còn lại vẫn nhiều |
| **Phiên** | Xem mọi cuộc trò chuyện với agent cùng chi phí và tiêu đề, rồi mở lại trong terminal chỉ bằng một cú nhấp |
| **Ngữ cảnh** | Xem mỗi yêu cầu dùng bao nhiêu dung lượng cửa sổ ngữ cảnh, bao nhiêu đến từ bộ nhớ đệm và nội dung nào chiếm dung lượng |
| **Hóa đơn** | Xem hóa đơn theo tài khoản và theo khóa của nhà cung cấp, đồng thời xuất dữ liệu qua OTLP sang hệ thống quan sát của bạn |

### Chia sẻ

| | |
| :-- | :-- |
| **Mạng nội bộ** | Bật *Share on local network* và cấp cho mỗi máy khách một khóa cổng kết nối có tên riêng, với hạn mức token và chi phí riêng theo ngày, tuần hoặc tháng |
| **[magpie từ xa](https://usemagpie.ai/docs/remote)** | Máy tính xách tay dùng các nhà cung cấp, tài khoản và nhóm của magpie trên máy tính để bàn, đồng thời vẫn kết nối các agent của riêng mình |
| **[Docker](https://usemagpie.ai/docs/docker)** | Chạy `ghcr.io/yetone/magpie` trên máy chủ hoặc NAS và quản lý qua giao diện web |
| **Đồng bộ** | Sao lưu vào tệp hoặc đồng bộ giữa các máy qua WebDAV (Nutstore, Nextcloud…), S3 hoặc bản sao lưu được mã hóa trong kho GitHub |

### Tính năng khác

- **Thư viện**: soạn bộ chỉ dẫn và khai báo máy chủ MCP, skill và agent con một lần. magpie ghi chúng vào các tệp của từng agent theo định dạng tương ứng và chỉ xóa những gì chính nó đã ghi.
- **Tìm kiếm web cho mọi model**: model không có khả năng tìm kiếm có thể dùng tính năng tìm kiếm của magpie thông qua một nhà cung cấp hỗ trợ tìm kiếm hoặc qua các API tìm kiếm (Tavily, Brave, Exa, Firecrawl, You.com, DeepSeek, Ollama, Doubao Search trên Volcengine, Yuanbao Search trên Tencent Cloud, TinyFish, Jina, Context.dev, Keenable, SearXNG). magpie gọi các dịch vụ theo thứ tự bạn sắp xếp bằng cách kéo thả. Bạn có thể tắt từng dịch vụ mà vẫn giữ khóa. Mỗi API có thể lưu nhiều khóa. Các lượt tìm kiếm luân phiên dùng các khóa này (hoặc dùng lần lượt theo thứ tự với `pick=order`). Khóa bị từ chối gần đây được thử sau cùng. Với Tavily, bạn có thể xem từng khóa đã dùng bao nhiêu trong hạn mức của mình ở Settings và trong `magpie search`. Mọi agent đều có thể kết nối với cùng dịch vụ tìm kiếm này dưới dạng máy chủ MCP, với công cụ `web_search` và công cụ `web_fetch` để đọc trang theo URL.
- **Hình ảnh và video**: mọi agent đều có thể dùng công cụ hình ảnh qua MCP với model bạn chọn. Để tạo video, bạn có thể dùng gói đăng ký Grok hoặc khóa API MiniMax (MiniMax H3).
- **Cập nhật agent**: trang Agents hiển thị phiên bản của từng CLI, cập nhật theo cách CLI đó đã được cài đặt và cung cấp lệnh cài đặt cho những CLI bạn chưa có.
- **WSL**: trên Windows, magpie cũng kết nối các agent trong các bản phân phối WSL và đếm số phiên của chúng.
- **Giữ máy luôn thức**, giao diện sáng và tối, và giao diện theo chủ đề bạn dùng trên [Omarchy](https://omarchy.org).

## Tài liệu

| | |
| :-- | :-- |
| **[Bắt đầu](https://usemagpie.ai/docs/start)** | Hướng dẫn làm quen từng bước |
| **[Tài liệu tham khảo](docs/reference.md)** | Tất cả agent, tùy chọn nhà cung cấp, điểm cuối của cổng kết nối, lệnh CLI và tệp |
| **[Plugin](https://usemagpie.ai/docs/plugins)** | Sử dụng plugin và tự viết plugin |
| **[Định tuyến theo ý định](https://usemagpie.ai/docs/intent)** | Định tuyến từng lượt theo nội dung yêu cầu |
| **[Liên kết nhập cấu hình](https://usemagpie.ai/docs/import)** | Nút "Thêm vào magpie" dành cho trang web của nhà cung cấp |
| **[magpie từ xa](https://usemagpie.ai/docs/remote)** | Dùng nhà cung cấp và nhóm của một phiên bản magpie từ các máy tính khác của bạn |
| **[Docker](https://usemagpie.ai/docs/docker)** | Chạy magpie trên máy chủ hoặc NAS |

## Quyền riêng tư

Lời nhắc, câu trả lời, khóa và tài khoản của bạn chỉ được gửi đến các nhà cung cấp bạn sử dụng. Khi bật [che dữ liệu nhạy cảm](#che-dữ-liệu-nhạy-cảm), thông tin bí mật trong đó cũng không được gửi đến các nhà cung cấp này. Nếu bạn đồng ý khi magpie hỏi, các mô tả trong kho và mô tả của những kỹ năng bạn đã cài (được hỏi riêng, và hỏi lại trước khi chúng được gửi đến nhà cung cấp khác) sẽ được dịch bằng một model của bạn: chỉ phần mô tả được gửi đến nhà cung cấp của model đó, và tùy chọn Tắt trong **Settings → Models → Advanced → Translation** sẽ dừng cả hai việc. magpie tự đọc những trang mà `web_fetch` truy xuất, trừ khi bạn chọn API tìm kiếm của một plugin trong **Settings → Models → Web search → Read pages with**. Khi đó, URL của trang được gửi đến bên cung cấp API đó (chỉ gửi URL ở địa chỉ công khai, không bao giờ gửi URL trên máy này hoặc trong mạng của bạn). Mỗi ngày một lần, bản magpie đã phát hành báo cho chúng tôi rằng nó đang được sử dụng. Dữ liệu gửi đi gồm một mã định danh ngẫu nhiên, phiên bản magpie và thông tin hệ thống, cùng các agent, nhà cung cấp và model đang được dùng với magpie, ghi theo mã định danh của magpie (nhà cung cấp do bạn tự thêm chỉ được ghi là `custom`). Báo cáo cũng ghi những plugin trong danh sách Discover đã được cài và những máy chủ MCP bạn dùng từ kho Thư viện, theo mã định danh của chúng trong kho, cùng các nhóm định tuyến, quy tắc và bộ chỉ dẫn được chia sẻ trên usemagpie.ai mà bạn đã nhập, theo mã chia sẻ, để hiển thị số người dùng từng mục. Với mỗi đối tác được hiển thị ở đầu bảng thêm mục hoặc trang Plugins, báo cáo ghi số lần đối tác đó được hiển thị, mở và thêm trong ngày, cùng số lần trang Plugins được mở (chỉ ghi số đếm). Báo cáo không chứa tên, URL, tài khoản, khóa, lời nhắc hay dữ liệu sử dụng. Bạn có thể tắt một phần hoặc toàn bộ báo cáo trong **Settings → Privacy & Security** hoặc bằng `DO_NOT_TRACK=1`. Với các máy chủ MCP mà magpie khởi chạy hoặc ghi vào cấu hình của agent, magpie yêu cầu chúng không tự gửi dữ liệu đo từ xa bằng cách đặt `DO_NOT_TRACK=1` và biến môi trường mà máy chủ đã biết đọc (chrome-devtools-mcp, codegraph và các máy chủ khác). Giá trị bạn tự đặt cho máy chủ được giữ nguyên. Bạn có thể tắt cơ chế này trong **Library → MCP → Advanced**. Liên kết đến trang web và liên kết lấy khóa của đối tác đi qua `usemagpie.ai/go/…`, nơi lượt nhấp được đếm. usemagpie.ai cũng đếm số lần tải danh sách đối tác. Máy chủ thấy các yêu cầu này bất kể cài đặt và không lưu mã định danh hay địa chỉ nào. Các biểu tượng do plugin, liên kết nhập cấu hình hoặc thư viện chỉ định được tải qua `usemagpie.ai/api/icon`, vì vậy máy chủ lưu trữ biểu tượng thấy địa chỉ của Cloudflare thay vì địa chỉ của bạn. Máy chủ chỉ chuyển tiếp hình ảnh, không đếm hay lưu gì. Khi bạn chia sẻ một sản phẩm, nhóm định tuyến, quy tắc hoặc bộ chỉ dẫn, mục đó và mọi phiên bản sau của nó được gửi lên usemagpie.ai cho đến khi bạn ngừng chia sẻ. Trong nhóm được chia sẻ, nhà cung cấp do bạn tự thêm chỉ được ghi là `custom` và không có khóa đi kèm. Khách đăng nhập bằng email trên một trang được chia sẻ sẽ nhận mã qua Cloudflare Email Service. Trang web chỉ lưu giá trị băm của địa chỉ email. [Trang Quyền riêng tư](https://usemagpie.ai/docs/privacy) liệt kê mọi dữ liệu magpie tự gửi, kèm ví dụ và tất cả tùy chọn bật tắt. Các quy tắc nằm trong [tài liệu tham khảo](docs/reference.md#counting-users).

## Cộng đồng

Bạn có câu hỏi, ý tưởng hoặc gặp model không hiển thị? Hãy cho chúng tôi biết trên **[Discord](https://discord.gg/vGSnD3ZKQF)**. Đó là nơi chúng tôi nhận phản hồi.

**Kho mã này không nhận pull request.** Chỉ người bảo trì mới có thể mở pull request. Nếu bạn muốn sửa lỗi hoặc thêm tính năng, hãy mô tả trên Discord và chúng tôi sẽ thực hiện.

Nếu magpie giúp bạn bớt phải chỉnh thêm một tệp cấu hình, **một ⭐ sẽ giúp người khác tìm thấy magpie.**

<a href="https://star-history.com/#yetone/magpie&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=yetone/magpie&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=yetone/magpie&type=Date" width="600" alt="Star history">
  </picture>
</a>

## Giấy phép

[MIT](LICENSE)

magpie không liên kết với [Apache Magpie](https://magpie.apache.org) hay [Apache Software Foundation](https://apache.org).
