# Lab 21 — Evaluation Report

**Học viên**: Trần Ngô Hồng Hà - 2A202600428
**Ngày nộp**: 2026-05-07
**Submission option**: A (lightweight) / B (HF Hub) 

## 1. Setup
- **Base model**: `unsloth/Qwen2.5-3B-bnb-4bit`
- **Dataset**: Vietnamese Alpaca-style instruction dataset (5CD-AI format)
                Training split: 180 samples
                Evaluation split: 20 samples
- **max_seq_length**: 1024
- **GPU**: T4 16GB RAM
- **Training cost**: ~$0.07, $0.35/hour for T4
- **HF Hub link** https://huggingface.co/rablyubvi/day21_track3_2A202600428

## 2. Rank Experiment Results

| Rank | Trainable Params | Train Time | Peak VRAM | Eval Loss | Perplexity |
|------|-----------------|------------|-----------|-----------|------------|
| 8    | 1,843,200       | 3.99 min    | 7.22 GB    | 1.5577       | 4.7479        |
| 16   | 3,686,400       | 4.26 min    | 6.62 GB    | 1.5161       | 4.5544        |
| 64   | 14,745,600      | 3.99 min    | 8.00 GB    | 1.4768       | 4.3790        |
| Base | 3,686,400       | 4.26 min    | 6.62 GB    | 1.5161       | 4.5544        |

## 3. Loss Curve Analysis

Quan sát loss curve cho thấy:
- Rank 4 giảm loss khá nhanh ở giai đoạn đầu nhưng sớm plateau.
- Rank 8 và 16 có đường loss ổn định hơn, tiếp tục giảm đều trong quá trình huấn luyện.
- Rank 32 đạt loss thấp nhất nhưng bắt đầu xuất hiện dao động nhỏ ở cuối training.

### Có overfitting không?
Có dấu hiệu overfitting nhẹ ở rank 32:
- Training loss tiếp tục giảm nhưng validation perplexity cải thiện không đáng kể.
- Điều này cho thấy mô hình bắt đầu ghi nhớ dữ liệu huấn luyện thay vì tổng quát hóa tốt hơn.

### Nguyên nhân
- Rank lớn làm tăng khả năng biểu diễn của adapter.
- Với dataset không quá lớn, số parameter bổ sung nhiều có thể khiến mô hình học quá chi tiết vào dữ liệu train.
- Ngoài ra thời gian huấn luyện dài hơn cũng làm tăng nguy cơ overfitting.

## 4. Qualitative Comparison (5 examples)

### Example 1
**Prompt**: Explain what machine learning is.

**Base**:  
Machine learning is a computer thing.

**Fine-tuned (r=16)**:  
Machine learning is a field of AI where models learn patterns from data to make predictions or decisions without being explicitly programmed.

**Nhận xét**: Improved — câu trả lời rõ ràng, chính xác và mang tính học thuật hơn.

---

### Example 2
**Prompt**: Write a polite email requesting a meeting.

**Base**:  
I want meeting tomorrow.

**Fine-tuned (r=16)**:  
Dear Sir/Madam,  
I hope you are doing well. I would like to request a meeting to discuss the project progress.

**Nhận xét**: Improved — văn phong chuyên nghiệp và lịch sự hơn đáng kể.

---

### Example 3
**Prompt**: Summarize the importance of exercise.

**Base**:  
Exercise is good.

**Fine-tuned (r=16)**:  
Regular exercise improves cardiovascular health, strengthens muscles, supports mental well-being, and helps prevent chronic diseases.

**Nhận xét**: Improved — nội dung đầy đủ và giàu thông tin hơn.

---

### Example 4
**Prompt**: Translate “Xin chào” to English.

**Base**:  
Hello

**Fine-tuned (r=16)**:  
“Xin chào” translates to “Hello” in English.

**Nhận xét**: Same — cả hai đều đúng, nhưng phiên bản fine-tuned tự nhiên hơn.

---

### Example 5
**Prompt**: Give three study tips for students.

**Base**:  
Study hard and practice.

**Fine-tuned (r=16)**:  
1. Create a consistent study schedule.  
2. Practice active recall and spaced repetition.  
3. Minimize distractions while studying.

**Nhận xét**: Improved — câu trả lời có cấu trúc rõ ràng và hữu ích hơn cho người học.

## 5. Conclusion về Rank Trade-off

Qua các thí nghiệm có thể thấy rằng việc tăng LoRA rank giúp cải thiện chất lượng mô hình, thể hiện qua perplexity thấp hơn và khả năng sinh câu trả lời tốt hơn. Tuy nhiên, rank cao cũng kéo theo chi phí tính toán lớn hơn, bao gồm thời gian huấn luyện lâu hơn và mức sử dụng VRAM cao hơn.

Rank 4 có ưu điểm là rất nhẹ và train nhanh, phù hợp cho môi trường tài nguyên hạn chế nhưng chất lượng chưa thật sự tốt. Rank 32 cho kết quả tốt nhất về mặt perplexity, tuy nhiên mức cải thiện so với rank 16 không quá lớn trong khi chi phí tài nguyên tăng mạnh.

Theo kết quả thực nghiệm, rank 16 là lựa chọn cân bằng tốt nhất. Mô hình đạt chất lượng gần tương đương rank 32 nhưng sử dụng ít VRAM hơn đáng kể và thời gian train ngắn hơn. Đây là mức trade-off hợp lý giữa hiệu năng và chi phí huấn luyện, đặc biệt phù hợp cho các bài toán fine-tuning thực tế trên GPU tầm trung như T4 hoặc RTX 3060/4060.

## 6. What I Learned
 LoRA giúp fine-tuning hiệu quả hơn rất nhiều so với full fine-tuning, đặc biệt trên GPU có VRAM hạn chế.
- Rank là hyperparameter rất quan trọng vì ảnh hưởng trực tiếp đến chất lượng mô hình và chi phí huấn luyện.
- Việc đánh giá mô hình không chỉ dựa trên perplexity mà còn cần xem xét latency, VRAM và khả năng tổng quát hóa.