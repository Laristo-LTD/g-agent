# Thiết Kế Hệ Thống OpenCode - Tổng Quan

Tài liệu này cung cấp tổng quan toàn diện về dự án tác tử lập trình AI OpenCode. Nó được thiết kế cho các kiến trúc sư hệ thống, kỹ sư và các bên liên quan cần hiểu tầm nhìn, kiến trúc và khả năng của dự án ở mức độ cao.

## Mục Lục

1. Giới Thiệu Dự Án
2. Các Tính Năng Cấp Cao
3. Môi Trường Hỗ Trợ
4. Các Nhà Cung Cấp AI Được Hỗ Trợ
5. Các Chế Độ Quy Trình Làm Việc Cốt Lõi
6. Các Nguyên Tắc Kiến Trúc Quan Trọng
7. Các Tùy Chọn Triển Khai
8. Siêu Dữ Liệu Dự Án

## 1. Giới Thiệu Dự Án

### 1.1 OpenCode Là Gì?

OpenCode là một tác tử lập trình AI mã nguồn mở được thiết kế để hỗ trợ các nhà phát triển với các tác vụ phát triển phần mềm. Nó tận dụng các mô hình ngôn ngữ lớn (LLM) để hiểu ý định của người dùng, phân tích codebase, lập kế hoạch triển khai và thực hiện thay đổi — tất cả trong khi duy trì tính minh bạch hoàn toàn và quyền kiểm soát của người dùng.

Dự án định vị mình là một giải pháp thay thế không phụ thuộc vào nhà cung cấp, ưu tiên quyền riêng tư so với các công cụ lập trình AI độc quyền. Không giống như các giải pháp khóa người dùng vào một nhà cung cấp AI duy nhất, OpenCode hỗ trợ hơn 75 nhà cung cấp LLM và thậm chí có thể chạy với các mô hình cục bộ, mang lại cho người dùng tự do lựa chọn mô hình tốt nhất cho nhu cầu và ngân sách của họ.

### 1.2 Sứ Mệnh và Tầm Nhìn

Sứ mệnh cốt lõi của OpenCode là:

- **Trao quyền cho các nhà phát triển** với sự hỗ trợ AI tôn trọng quyền tự chủ và quyền riêng tư của họ
- **Dân chủ hóa các công cụ lập trình AI** thông qua một nền tảng mở và có thể mở rộng
- **Đẩy xa giới hạn của các giao diện AI dựa trên terminal**, được xây dựng bởi những nhà phát triển sống trong terminal
- **Cho phép áp dụng trong doanh nghiệp** thông qua triển khai tự lưu trữ và tích hợp SSO

Dự án được xây dựng bởi các nhà phát triển đã tạo ra terminal.shop và đam mê với những gì có thể thực hiện trong môi trường terminal. Tầm nhìn là tạo ra một tác tử lập trình AI mạnh mẽ thoải mái như các IDE dựa trên GUI truyền thống.

### 1.3 Người Dùng Mục Tiêu

OpenCode phục vụ một loạt đa dạng người dùng:

| Danh Mục Người Dùng | Trường Hợp Sử Dụng |
|---------------------|-------------------|
| Nhà Phát Triển Cá Nhân | Hỗ trợ lập trình hàng ngày, khám phá mã, tái cấu trúc |
| Nhóm Phát Triển | Quy trình phát triển hợp tác với hỗ trợ AI |
| Doanh Nghiệp | Lập trình AI tự lưu trữ với SSO và cấu hình tập trung |
| Người Bảo Trì Mã Nguồn Mở | Đánh giá mã và quản lý đóng góp hiệu quả |
| Kỹ Sư DevOps | Hỗ trợ infrastructure-as-code và viết script |
| Sinh Viên/Người Học | Khám phá mã và hỗ trợ học tập |

## 2. Các Tính Năng Cấp Cao

OpenCode cung cấp một bộ tính năng toàn diện cho phát triển phần mềm có hỗ trợ AI:

### 2.1 Các Tính Năng Phát Triển Cốt Lõi

- **Chỉnh sửa đa tệp**: Đọc, viết, sửa đổi và tổ chức các tệp trên toàn bộ dự án
- **Thực thi lệnh shell**: Chạy các lệnh bash/terminal với quyền có thể cấu hình
- **Tích hợp Git**: Các hoạt động Git gốc cho quy trình kiểm soát phiên bản
- **Khởi tạo dự án**: Phân tích dự án tự động và tạo `AGENTS.md`
- **Tìm kiếm và điều hướng**: Tìm kiếm codebase với grep, glob và tìm tệp fuzzy
- **So sánh và khôi phục mã**: Xem các thay đổi và các hoạt động hoàn tác/làm lại
- **Chia sẻ phiên**: Chia sẻ cuộc trò chuyện AI với đồng đội để cộng tác

### 2.2 Các Tính Năng AI và Trí Tuệ

- **Hỗ trợ đa mô hình**: Sử dụng bất kỳ nhà cung cấp LLM nào trong hơn 75 nhà cung cấp hoặc mô hình cục bộ
- **Tác tử tích hợp sẵn**: Các tác tử được cấu hình sẵn cho các tác vụ khác nhau (Build, Plan, General, Explore)
- **Tác tử tùy chỉnh**: Định nghĩa các tác tử chuyên biệt với lời nhắc và quyền tùy chỉnh
- **Quản lý ngữ cảnh**: Nén ngữ cảnh thông minh cho các cuộc trò chuyện dài
- **Hệ thống quyền**: Kiểm soát chi tiết các hành động AI (hỏi/cho phép/từ chối)
- **MCP (Giao Thức Ngữ Cảnh Mô Hình)**: Hỗ trợ mở rộng khả năng AI với các công cụ tùy chỉnh

### 2.3 Các Tính Năng Trải Nghiệm Nhà Phát Triển

- **Hỗ trợ LSP**: Tích hợp Giao Thức Máy Chủ Ngôn Ngữ cho trí tuệ mã
- **Định dạng mã**: Định dạng mã tự động với các bộ định dạng có thể cấu hình
- **Lệnh tùy chỉnh**: Định nghĩa các mẫu lệnh có thể tái sử dụng cho các tác vụ lặp đi lặp lại
- **Giao diện**: Giao diện TUI có thể tùy chỉnh với nhiều tùy chọn giao diện
- **Tùy chỉnh phím tắt**: Cấu hình phím tắt bàn phím hoàn toàn
- **Tài liệu đa ngôn ngữ**: Có sẵn bằng hơn 20 ngôn ngữ

### 2.4 Các Tính Năng Cộng Tác

- **Chia sẻ cuộc trò chuyện**: Chia sẻ các phiên AI qua các liên kết công khai
- **Không gian làm việc nhóm**: Quản lý mô hình cộng tác (qua OpenCode Zen)
- **Triển khai doanh nghiệp**: Cấu hình tập trung cho các tổ chức

## 3. Môi Trường Được Hỗ Trợ

OpenCode được thiết kế để có thể truy cập trên nhiều nền tảng và giao diện:

### 3.1 CLI (Terminal/TUI)

Giao diện chính là Giao Diện Người Dùng Terminal (TUI) được xây dựng với SolidJS và opentui. Nó cung cấp trải nghiệm phong phú, tương tác trực tiếp trong terminal.

**Các Nền Tảng Được Hỗ Trợ:**
- macOS (Intel và Apple Silicon)
- Linux (nhiều bản phân phối)
- Windows (qua WSL được khuyến nghị, hỗ trợ gốc đang được phát triển)
- Các biến thể BSD

### 3.2 Ứng Dụng Desktop (Beta)

Một ứng dụng desktop gốc được xây dựng với Tauri bao bọc giao diện web để có trải nghiệm gốc.

### 3.3 Giao Diện Web

Một giao diện dựa trên trình duyệt có thể truy cập qua lệnh `opencode web`. Điều này khởi động một máy chủ web cục bộ phục vụ giao diện OpenCode.

### 3.4 Tích Hợp IDE

OpenCode có thể tích hợp với nhiều môi trường phát triển:
- **VS Code**: Qua phần mở rộng OpenCode VSCode
- **GitHub Actions**: Sử dụng OpenCode trong pipeline CI/CD
- **Nền Tảng GitLab Duo Agent**: Tích hợp gốc GitLab cho người đăng ký Duo

### 3.5 Kiến Trúc Client-Server

OpenCode sử dụng kiến trúc client-server trong đó:
- **Server** xử lý logic nghiệp vụ, giao tiếp LLM và các hoạt động tệp
- **Client** (TUI, web hoặc desktop) xử lý tương tác người dùng và hiển thị

## 4. Các Nhà Cung Cấp AI Được Hỗ Trợ

OpenCode được xây dựng trên AI SDK và models.dev, cung cấp hỗ trợ cho hơn 75 nhà cung cấp LLM và mô hình cục bộ.

### 4.1 Các Nhà Cung Cấp Đám Mây Lớn

| Nhà Cung Cấp | Các Mô Hình Chính |
|--------------|-------------------|
| Anthropic | Claude Opus 4.x, Sonnet 4.x, Haiku 4.x |
| OpenAI | Dòng GPT-5, GPT-4o, các mô hình suy luận dòng o |
| Google | Dòng Gemini 3.x |
| Amazon Bedrock | Claude qua AWS, Titan, Llama qua Bedrock |
| Microsoft Azure | Các mô hình Azure OpenAI |

### 4.2 Các Mô Hình Cục Bộ và Tự Lưu Trữ

OpenCode hỗ trợ chạy các mô hình cục bộ để có quyền riêng tư và kiểm soát tối đa:

| Giải Pháp | Mô Tả |
|-----------|-------|
| Ollama | Trình chạy mô hình cục bộ phổ biến với cấu hình tự động |
| LM Studio | Ứng dụng desktop để phục vụ mô hình cục bộ |
| llama.cpp | Thực hiện suy luận mô hình GGML/GGUF hiệu quả |
| API tương thích OpenAI tùy chỉnh | Bất kỳ máy chủ nào triển khai đặc tả API OpenAI |

## 5. Các Chế Độ Quy Trình Làm Việc Cốt Lõi

OpenCode cung cấp hai chế độ quy trình làm việc chính, có thể chọn qua phím Tab:

### 5.1 Chế Độ Build (Mặc Định)

Mục đích: Công việc phát triển toàn quyền truy cập

Chế độ Build là chế độ mặc định với tất cả các công cụ được bật. Nó được thiết kế để triển khai các tính năng mới, viết và sửa đổi mã, chạy các lệnh phát triển và các hoạt động tệp.

### 5.2 Chế Độ Plan (Chỉ Đọc)

Mục đích: Phân tích và lập kế hoạch mà không thực hiện thay đổi

Chế độ Plan là chế độ bị hạn chế được thiết kế để khám phá các codebase xa lạ, tạo kế hoạch triển khai, đánh giá và phân tích mã, và hiểu kiến trúc hiện có.

### 5.3 Hệ Thống Tác Tử

Vượt xa hai chế độ chính, OpenCode triển khai một hệ thống tác tử tinh vi:

- **Build**: Tác tử phát triển mặc định với quyền truy cập đầy đủ
- **Plan**: Tác tử bị hạn chế để phân tích và lập kế hoạch
- **General**: Thực hiện tác vụ nhiều bước (sử dụng nội bộ)
- **Explore**: Khám phá codebase nhanh (chỉ đọc)
- **Compaction**: Tóm tắt ngữ cảnh (ẩn, tự động)
- **Title**: Tạo tiêu đề phiên (ẩn, tự động)
- **Summary**: Tóm tắt cuộc trò chuyện (ẩn, tự động)

## 6. Các Nguyên Tắc Kiến Trúc Quan Trọng

OpenCode được xây dựng trên một số nguyên tắc kiến trúc cốt lõi:

### 6.1 Thiết Kế Ưu Tiên Quyền Riêng Tư

**Triết Lý Cốt Lõi**: Mã của bạn không bao giờ rời khỏi cơ sở hạ tầng của bạn trừ khi bạn chọn chia sẻ nó một cách rõ ràng.

### 6.2 Tính Mô-đun và Khả Năng Mở Rộng

OpenCode được thiết kế như một hệ thống mô-đun với:
- **Hệ Thống Plugin**: Công cụ và lệnh tùy chỉnh qua các gói npm
- **MCP (Giao Thức Ngữ Cảnh Mô Hình)**: Hỗ trợ máy chủ MCP gốc
- **Các Lớp Cấu Hình**: Cấu hình dự án > Toàn cục > Ưu tiên từ xa

### 6.3 Độc Lập Nhà Cung Cấp

OpenCode không bị ràng buộc với bất kỳ nhà cung cấp AI cụ thể nào. Nó hỗ trợ hơn 75 nhà cung cấp với tự do lựa chọn mô hình tốt nhất cho mỗi tác vụ.

### 6.4 Kiến Trúc Client-Server

Kiến trúc tách biệt các mối quan tâm giữa clients và servers. Server xử lý giao tiếp LLM, các hoạt động tệp, các hoạt động Git, thực thi công cụ, quản lý phiên và nén ngữ cảnh. Client xử lý tương tác người dùng, hiển thị tin nhắn và hiển thị terminal/web.

### 6.5 Cấu Hình Như Mã

OpenCode áp dụng các nguyên tắc cấu hình như mã với định dạng JSON/JSONC, hỗ trợ biến môi trường, các mẫu lời nhắc dựa trên tệp và các định nghĩa tác tử dựa trên Markdown.

## 7. Các Tùy Chọn Triển Khai

OpenCode hỗ trợ nhiều kịch bản triển khai:

### 7.1 Triển Khai Cá Nhân
Phát triển cá nhân trên máy cục bộ với cài đặt TUI cục bộ và truy cập API trực tiếp.

### 7.2 Tự Lưu Trữ (Tự Quản Lý)
Các nhóm hoặc cá nhân muốn kiểm soát hoàn toàn với máy chủ OpenCode tự lưu trữ.

### 7.3 Triển Khai Doanh Nghiệp
Các tổ chức có yêu cầu bảo mật và tuân thủ với:
- Cấu Hình Tập Trung
- Tích Hợp SSO
- Cổng AI Nội Bộ
- Khóa Nhà Cung Cấp
- Cài Đặt Quản Lý
- Hỗ Trợ MDM
- Ghi Nhật Ký Kiểm Toán

### 7.4 Dịch Vụ Đám Mây

**OpenCode Zen (SaaS)**: Thị trường mô hình được quản lý hoàn toàn với quản lý không gian làm việc nhóm và thanh toán thống nhất.

## 8. Siêu Dữ Liệu Dự Án

| Thuộc Tính | Giá Trị |
|------------|---------|
| Tên Dự Án | OpenCode |
| Loại | Tác Tử Lập Trình AI Mã Nguồn Mở |
| Giấy Phép | MIT |
| Kho Lưu Trữ | github.com/anomalyco/opencode |
| Trang Web | opencode.ai |

### Ngăn Xếp Kỹ Thuật

**Thời Gian Chạy Cốt Lõi:**
- **Bun**: Thời gian chạy JavaScript/TypeScript chính
- **TypeScript**: Ngôn ngữ lập trình chính
- **Effect**: Xử lý lỗi chức năng và tiêm phụ thuộc

**Các Phụ Thuộc Chính:**
- **AI SDK (Vercel)**: Trừu tượng hóa nhà cung cấp và giao tiếp LLM
- **Hono**: Khung máy chủ HTTP
- **SolidJS**: Khung UI cho TUI và web
- **Tauri**: Khung ứng dụng desktop
- **Drizzle ORM**: Truy cập cơ sở dữ liệu

### So Sánh Với Các Alternatif

| Tính Năng | OpenCode | Claude Code | GitHub Copilot |
|-----------|----------|-------------|----------------|
| Giấy Phép | MIT (Mã Nguồn Mở) | Độc quyền | Độc quyền |
| Phụ Thuộc Nhà Cung Cấp | Không (75+ nhà cung cấp) | Chỉ Anthropic | OpenAI/Microsoft |
| Mô Hình Cục Bộ | Có | Không | Không |
| Tập Trung TUI | Có (chính) | Phụ | Không |
| Tự Lưu Trữ Doanh Nghiệp | Có | Hạn chế | Có |
| Client-Server | Có | Không | Không |

## Tóm Tắt

OpenCode đại diện cho một thế hệ mới của các tác tử lập trình AI được xây dựng trên các nguyên tắc về tính mở, quyền riêng tư và khả năng mở rộng. Với hỗ trợ cho hơn 75 nhà cung cấp AI, nhiều tùy chọn triển khai từ sử dụng cá nhân đến quy mô doanh nghiệp, và kiến trúc mô-đun được thiết kế để tùy chỉnh, OpenCode cung cấp cho các nhà phát triển sự linh hoạt chưa từng có trong cách họ tận dụng sự hỗ trợ AI cho phát triển phần mềm.

Cam kết của dự án đối với mã nguồn mở, kết hợp với hệ thống tác tử tinh vi, kiểm soát quyền và cách tiếp cận cấu hình như mã, định vị nó như một lựa chọn hấp dẫn cho các nhà phát triển và tổ chức đang tìm kiếm một tác tử lập trình AI thực sự mở và có thể kiểm soát được.
