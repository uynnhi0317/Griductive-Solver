# Griductive Solver

> Đồ án 2 môn **CSC14003 – Cơ sở Trí tuệ nhân tạo** · Trường Đại học Khoa học tự nhiên, ĐHQG-HCM

Bản cài đặt lại trò chơi **Griductive** (Grid Deduction Logic Puzzle) sử dụng thuật toán **DPLL (SAT Solver)** và giao diện đồ họa **Pygame**.

**Video demo:** <Link>
[[24_21] Demo Project 2 - Griductive Solver | Môn Cơ sở Trí tuệ nhân tạo | Nhóm 16](https://drive.google.com/file/d/1-H73Ycb1Cs0LixKYQV7dwSXLNqH7Nz_v/view?usp=drive_link)

## Mục lục
- [1. Giới thiệu](#1-giới-thiệu) 
- [2. Tính năng](#2-tính-năng)
- [3. Cài đặt & chạy](#3-cài-đặt--chạy)
- [4. Cấu trúc thư mục](#4-cấu-trúc-thư-mục) 
- [5. Thành viên](#5-Thành-viên) 
- [6. Tham khảo](#6-tham-khảo)

## 1. Giới thiệu

**Griductive** là trò chơi giải đố suy luận trên lưới. Một lưới gồm các nghi phạm, mỗi người bí mật là tội phạm (CRIMINAL) hoặc vô tội (INNOCENT) — mọi manh mối được tiết lộ trên thẻ của họ đều là sự thật, với duy nhất một lời giải phù hợp với tất cả các manh mối đó.

Khi đưa ra phán quyết chính xác về một nghi phạm, thẻ sẽ được lật mở để tiết lộ một phát biểu mới, giúp bạn từng bước phá giải vụ án thông qua suy luận.

Dự án gồm: game với giao diện đồ họa, solver (DPLL), và bộ thực nghiệm so sánh hiệu năng.

## 2. Tính năng
**Gameplay:** Chọn một thẻ nghi phạm để đưa ra phán quyết. Phán quyết đúng sẽ lật thẻ, hiện ra manh mối mới. Chọn **Hint** để xem gợi ý, **Auto Solve** để chạy tự động giải. Danh sách manh mối, lịch sử chơi, và số liệu được hiển thị trong tab bên tay phải của màn hình game.

**Điều khiển**
<div align="center">

| Thao tác trên giao diện| Phím | Chức năng |
|---|---|---|
| Click chuột | Mũi tên | Chọn thẻ |
| Nhấn INNOCENT / CRIMINAL | C / I | Ra phán quyết |
| Nhấn Hint | H | Hiện gợi ý |
| Nhấn Auto Solve / Stop | A | Tự động giải / Tạm dừng |
| Nhấn Previous / Next Stage | PgUp / PgDn | Chọn màn trước / sau |
| Nhấn Load | L | Tải một màn chơi |
| _ | F1 | Hiện hướng dẫn điều khiển |

</div>

## 3. Cài đặt & chạy
### Yêu cầu
- Python 3.10 – 3.12
- Các thư viện trong `requirements.txt` (pygame, numpy, pandas, matplotlib, psutil, tabulate, pytest)

### Cài đặt
**Clone repo**
```bash
git clone https://github.com/uynnhi0317/Griductive-Solver.git
cd Griductive-Solver/Source
```
**Tạo và kích hoạt môi trường ảo**
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1      # Windows
# source .venv/bin/activate     # macOS / Linux
```
**Cài đặt thư viện**
```bash
pip install -r requirements.txt
```
### Chạy chương trình
> Chạy các lệnh sau khi đứng từ thư mục Source/ của dự án

**Trò chơi**
```bash
python main.py 
```

**Benchmark - Đo số liệu các thuật giải và vẽ biểu đồ**
```bash
# Đo số liệu 
python -m experiments.run_benchmark
python -m experiments.run_benchmark --model-reuse both --repeat 5

# Vẽ biểu đồ
python -m experiments.plot_results
```

**Test - Kiểm tra logic game và thuật giải**
```bash
python -m pytest tests/ -v
```

## 4. Cấu trúc thư mục
```
Source/                                      # Mã nguồn dự án
├── main.py                                  # Điểm vào chương trình: khởi chạy GUI (App().run())
├── README.md                                # Hướng dẫn cài đặt, chạy và mô tả dự án
├── requirements.txt                         # Thư viện cần cài (pygame, numpy, pandas, matplotlib, psutil, tabulate, pytest)
│
├── engine/                                  # Game Engine: giữ đáp án ẩn, phán xử verdict
│   └── game_engine.py                       # Thành phần duy nhất giữ PuzzleFull; phán xử entailment trên PublicState, lật thẻ, restart
│
├── agent/                                   # Logic Agent: suy diễn tất suy, hint, trace
│   ├── entailment.py                        # Phân loại tất suy cho từng nhân vật chưa giải (CRIMINAL / INNOCENT / UNKNOWN)
│   ├── logic_agent.py                       # Vòng suy diễn không đoán trên public state, tìm hint, tái sử dụng model
│   ├── trace.py                             # Deduction trace: ghi lại từng bước suy diễn và số liệu solver
│   └── uniqueness.py                        # Kiểm tra tính duy nhất nghiệm của bộ clue đầy đủ
│
├── experiments/                             # Scripts đo đạc các thuật giải và trực quan hóa dữ liệu
│   ├── metrics.py                           # Thu thập số liệu một lần chạy: KB, SAT calls, solver, uniqueness
│   ├── run_benchmark.py                     # Chạy agent + uniqueness check trên mọi puzzle, xuất CSV và trace
│   ├── plot_results.py                      # Đọc CSV, tổng hợp theo kích thước, xuất bảng báo cáo và vẽ biểu đồ
│   └── results/                             # Nơi ghi kết quả benchmark (CSV, biểu đồ, trace)
│
├── game/                                    # Mô hình dữ liệu
│   ├── board.py                             # Board: lưới N x N chứa các nhân vật
│   ├── cell.py                              # Cell: một ô trên lưới (cột chữ, hàng số, vd. A1)
│   ├── character.py                         # Status (CRIMINAL / INNOCENT) và Character (tên, nghề)
│   ├── clue.py                              # Các loại clue có cấu trúc, đăng ký loại clue và tạo clue từ dict
│   ├── region.py                            # Region: hàng, cột, ô kề, danh sách chỉ định / theo nghề
│   ├── semantics.py                         # Semantic Evaluator: đánh giá trực tiếp clue trên một phép gán
│   ├── phrasing.py                          # Sinh câu tiếng Anh tự nhiên cho clue (hiển thị trên GUI, trace)
│   ├── public_state.py                      # PublicState và RevealedCard: những gì người chơi / agent được thấy
│   └── puzzle_loader.py                     # Đọc puzzle JSON, tách thành PuzzleFull và PublicState ban đầu
│
├── gui/                                     # Đồ họa, hoạt ảnh
│
├── logic/                                   # Biểu diễn logic mệnh đề
│   ├── cnf.py                               # Kiểu dữ liệu CNF dùng chung (literal theo kiểu DIMACS)
│   ├── variable_map.py                      # Ánh xạ hai chiều giữa nhân vật và biến (biến chính, biến phụ)
│   ├── cardinality.py                       # Mã hóa ràng buộc đếm (at most / at least / exactly) sang CNF
│   ├── clue_encoder.py                      # Chuyển từng loại clue sang CNF
│   ├── kb_builder.py                        # Dựng KB_t = CNF(clue đã lộ) ∧ unit clause của verdict đã chứng minh
│   └── encoding_stats.py                    # Thống kê kích thước mã hóa: số biến chính, biến phụ, mệnh đề
│
├── puzzles/                                 # Bộ câu đố 3x3, 4x4, 5x5 (JSON)
│
├── solver/                                  # Thuật toán giải màn chơi
│   ├── dpll.py                              # SAT solver DPLL: unit propagation, pure literal, backtrack, assumptions
│   └── stats.py                             # SolverStats: decisions, propagations, pure literals, backtracks, runtime
│
├── tools/                                   # Tiện ích xuất avatar PNG cho nhân vật trong các puzzle
│
└── tests/                                   # Kiểm tra các tính năng của dự án
```

## 5. Thành viên
<div align="center">

| Họ tên | MSSV | GitHub |
|---|---|---|
| Hoàng Diễm Phương | 24120125 | [dp-24ctt3](https://github.com/dp-24ctt3)|
| Dương Ngọc Minh Thư | 24120144 | [dnmthuw](https://github.com/dnmthuw)|
| Trần Ngô Uyên Nhi | 24120210 | [uynnhi0317](https://github.com/uynnhi0317)|
| Trần Tuấn Kiệt | 24120359 | [tkiet06-us](https://github.com/tkiet06-us)|

</div>

## 6. Tham khảo
- Griductive – Daily Grid-Deduction Puzzle: https://knotwise.games/games/griductive
