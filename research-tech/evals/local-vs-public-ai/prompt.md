---
tags: [skill-creator]
max_turns: 50
timeout_seconds: 1500
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, WebSearch, WebFetch]
---

So sánh giúp tôi: nên chạy AI local (tự host model open-weight bằng Ollama/vLLM, kiểu Llama, Qwen) hay dùng AI public qua API (OpenAI, Gemini, Claude...) cho chatbot hỗ trợ khách hàng trên website bán hàng của tôi? Khoảng 2.000 hội thoại/ngày, mỗi hội thoại tầm 6-8 lượt. Có thông tin khách hàng (tên, số điện thoại, đơn hàng) nên tôi lo chuyện dữ liệu. Ngân sách tầm 200 USD/tháng cho phần AI. Team 2 dev Node.js, chưa làm ML bao giờ. Server hiện tại là VPS Ubuntu không có GPU. Xuất kết quả ra file markdown.
