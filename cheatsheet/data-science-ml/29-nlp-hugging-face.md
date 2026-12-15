# 29. NLP & Hugging Face

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#604** (`Senior`) — Chức năng chính của tokenization trong xử lý ngôn ngữ tự nhiên là gì?
- **#605** (`Senior`) — Ưu điểm chính của thuật toán BPE (Byte Pair Encoding) so với tokenization cấp từ là gì?
- **#606** (`Senior`) — Sự khác biệt cơ bản giữa WordPiece và BPE để xây dựng từ vựng là gì?
- **#607** (`Senior`) — Sự khác biệt chính giữa word embeddings tĩnh (Word2Vec) và embeddings ngữ cảnh (BERT) là gì?
- **#608** (`Senior`) — Hai nhiệm vụ pre-training mà BERT sử dụng là gì?
- **#609** (`Senior`) — Tại sao BERT được mô tả là mô hình hai chiều không giống GPT?
- **#610** (`Senior`) — Vai trò của token [CLS] trong BERT là gì?
- **#611** (`Senior`) — Đặc điểm chính của GPT với tư cách là mô hình ngôn ngữ là gì?
- **#612** (`Senior`) — Làm thế nào để cài đặt và tải mô hình pre-trained với thư viện Hugging Face Transformers?
- **#613** (`Senior`) — Mục đích của API pipeline() trong Hugging Face Transformers là gì?
- **#614** (`Senior`) — Loại nhiệm vụ nào có sẵn theo mặc định với API pipeline() của Hugging Face?
- **#615** (`Senior`) — Fine-tuning một mô hình pre-trained như BERT có nghĩa là gì?
- **#616** (`Senior`) — Sử dụng lớp Hugging Face nào để fine-tuning mô hình phân loại văn bản?
- **#617** (`Senior`) — Vai trò của class Trainer trong Hugging Face là gì?
- **#618** (`Senior`) — Các tham số thiết yếu cần cấu hình trong TrainingArguments để fine-tuning là gì?
- **#619** (`Senior`) — Cách sử dụng Hugging Face Hub để chia sẻ mô hình fine-tuned?
- **#620** (`Senior`) — Sự khác biệt giữa class AutoModel và AutoModelForCausalLM là gì?
- **#621** (`Senior`) — Cách tối ưu hóa inference của mô hình Hugging Face cho production?
- **#622** (`Senior`) — Vai trò của attention mask trong quá trình inference với mô hình Transformer là gì?
- **#623** (`Senior`) — Cách sử dụng mô hình Hugging Face cho Named Entity Recognition (NER)?
- **#624** (`Senior`) — Zero-shot classification là gì và cách sử dụng nó với Hugging Face?
- **#625** (`Senior`) — Cách xử lý các chuỗi dài vượt quá độ dài tối đa của mô hình?
- **#626** (`Senior`) — Sự khác biệt giữa các chiến lược sinh greedy, beam search và sampling là gì?
- **#627** (`Senior`) — Cách sử dụng Hugging Face Datasets để chuẩn bị dữ liệu fine-tuning?

---

## Câu hỏi & Câu trả lời nhanh

### #604. Chức năng chính của tokenization trong xử lý ngôn ngữ tự nhiên là gì?
**Mức độ:** `Senior`

Tokenization chia văn bản thô thành các đơn vị nhỏ hơn được gọi là token, có thể là từ, sub-word hoặc ký tự. Bước này rất cần thiết vì các mô hình ngôn ngữ không thể xử lý trực tiếp văn bản thô. Mỗi token sau đó được chuyển đổi thành một định danh số mà mô hình có thể xử lý.

### #605. Ưu điểm chính của thuật toán BPE (Byte Pair Encoding) so với tokenization cấp từ là gì?
**Mức độ:** `Senior`

BPE xử lý các từ không xác định (out-of-vocabulary) bằng cách phân tách chúng thành các sub-unit đã biết. Khác với tokenization cấp từ thay thế các từ không xác định bằng token đặc biệt [UNK], BPE có thể biểu diễn bất kỳ từ nào dưới dạng tổ hợp các sub-word có trong từ vựng, cho phép khái quát hóa cho các từ chưa bao giờ thấy trong quá trình huấn luyện.

### #606. Sự khác biệt cơ bản giữa WordPiece và BPE để xây dựng từ vựng là gì?
**Mức độ:** `Senior`

BPE hợp nhất các cặp token thường xuyên nhất, trong khi WordPiece chọn các hợp nhất tối đa hóa khả năng của corpus huấn luyện. Do đó, WordPiece sử dụng tiêu chí xác suất thay vì thuần túy theo tần suất, có thể tạo ra các phân chia hơi khác và có khả năng phù hợp hơn với mô hình ngôn ngữ cuối cùng.

### #607. Sự khác biệt chính giữa word embeddings tĩnh (Word2Vec) và embeddings ngữ cảnh (BERT) là gì?
**Mức độ:** `Senior`

Embeddings tĩnh như Word2Vec gán một vector duy nhất cho mỗi từ, bất kể ngữ cảnh. Embeddings ngữ cảnh của BERT tạo ra một vector khác nhau cho cùng một từ tùy theo ngữ cảnh. Ví dụ, 'bank' sẽ có cùng vector Word2Vec dù nó có nghĩa là bờ sông hay tổ chức tài chính, trong khi BERT tạo ra các vector khác nhau dựa trên ý nghĩa ngữ cảnh.

### #608. Hai nhiệm vụ pre-training mà BERT sử dụng là gì?
**Mức độ:** `Senior`

BERT được pre-train với hai nhiệm vụ: Masked Language Modeling (MLM) dự đoán các token được mask ngẫu nhiên trong một câu, và Next Sentence Prediction (NSP) xác định xem hai câu có nối tiếp nhau trong văn bản gốc hay không. MLM cho phép học các biểu diễn hai chiều, trong khi NSP giúp hiểu mối quan hệ giữa các câu.

### #609. Tại sao BERT được mô tả là mô hình hai chiều không giống GPT?
**Mức độ:** `Senior`

BERT sử dụng masking (MLM) cho phép nó truy cập đồng thời ngữ cảnh từ cả hai phía của token cần dự đoán. Ngược lại, GPT là autoregressive: nó dự đoán mỗi token chỉ thấy các token trước đó (trái sang phải). Tính hai chiều này cho phép BERT nắm bắt các phụ thuộc theo cả hai hướng cho các nhiệm vụ hiểu.

### #610. Vai trò của token [CLS] trong BERT là gì?
**Mức độ:** `Senior`

Token [CLS] (Classification) được thêm vào đầu mỗi chuỗi đầu vào. Embedding cuối cùng của nó tổng hợp thông tin từ toàn bộ chuỗi và được sử dụng như biểu diễn toàn cục cho các nhiệm vụ phân loại. Đối với phân loại văn bản, một layer phân loại thường được thêm lên trên embedding [CLS] để tạo ra dự đoán.

### #611. Đặc điểm chính của GPT với tư cách là mô hình ngôn ngữ là gì?
**Mức độ:** `Senior`

GPT là một mô hình autoregressive tạo ra văn bản từng token một, dự đoán mỗi token mới chỉ dựa trên các token trước đó. Cách tiếp cận causal (một chiều) này giúp nó tự nhiên phù hợp với việc sinh văn bản. Trong quá trình inference, GPT lấy mẫu token tiếp theo, nối vào chuỗi, sau đó lặp lại quy trình cho đến khi hoàn tất.

### #612. Làm thế nào để cài đặt và tải mô hình pre-trained với thư viện Hugging Face Transformers?
**Mức độ:** `Senior`

Sau khi cài đặt qua pip install transformers, sử dụng các lớp AutoModel và AutoTokenizer với phương thức from_pretrained() chỉ định tên mô hình. Ví dụ, AutoTokenizer.from_pretrained('bert-base-uncased') tự động tải tokenizer từ Hugging Face Hub. Cách tiếp cận 'Auto' này tự động phát hiện loại mô hình thích hợp.

### #613. Mục đích của API pipeline() trong Hugging Face Transformers là gì?
**Mức độ:** `Senior`

API pipeline() cung cấp giao diện cấp cao để thực hiện inference trong một dòng code. Nó đóng gói tokenizer, mô hình và xử lý hậu kỳ. Ví dụ, pipeline('sentiment-analysis') tạo ra một pipeline sẵn sàng sử dụng nhận văn bản thô và trực tiếp trả về dự đoán cảm xúc với điểm tin cậy.

### #614. Loại nhiệm vụ nào có sẵn theo mặc định với API pipeline() của Hugging Face?
**Mức độ:** `Senior`

API pipeline() hỗ trợ nhiều nhiệm vụ NLP sẵn sàng sử dụng: sentiment-analysis, text-classification, question-answering, summarization, translation, text-generation, fill-mask, ner (Named Entity Recognition), và zero-shot-classification. Mỗi nhiệm vụ sử dụng một mô hình mặc định được tối ưu hóa, nhưng có thể chỉ định mô hình tùy chỉnh nếu cần.

### #615. Fine-tuning một mô hình pre-trained như BERT có nghĩa là gì?
**Mức độ:** `Senior`

Fine-tuning bao gồm việc tiếp tục huấn luyện một mô hình pre-trained trên một dataset cụ thể cho nhiệm vụ mục tiêu. Chúng tôi khởi tạo với các trọng số pre-trained nắm bắt kiến thức ngôn ngữ chung, sau đó huấn luyện trên dữ liệu nhiệm vụ có nhãn (phân loại, NER, v.v.) với learning rate thấp để thích ứng mô hình mà không mất kiến thức đã thu được.

### #616. Sử dụng lớp Hugging Face nào để fine-tuning mô hình phân loại văn bản?
**Mức độ:** `Senior`

Đối với phân loại văn bản, sử dụng AutoModelForSequenceClassification thêm một classification head lên trên mô hình cơ sở. Lớp này tự động khởi tạo một layer tuyến tính trên embedding [CLS] để tạo ra logit phân loại. Số lượng label phải được chỉ định qua num_labels khi tải.

### #617. Vai trò của class Trainer trong Hugging Face là gì?
**Mức độ:** `Senior`

Class Trainer đơn giản hóa quá trình huấn luyện bằng cách tự động xử lý vòng lặp huấn luyện, đánh giá, lưu checkpoint và logging. Nó chấp nhận một mô hình, dataset, TrainingArguments và tùy chọn hàm compute_metrics. Trainer cũng hỗ trợ huấn luyện phân tán, mixed precision và tích hợp với Weights & Biases.

### #618. Các tham số thiết yếu cần cấu hình trong TrainingArguments để fine-tuning là gì?
**Mức độ:** `Senior`

TrainingArguments kiểm soát huấn luyện với các tham số chính: output_dir (thư mục lưu), num_train_epochs, per_device_train_batch_size, learning_rate (thường 2e-5 đến 5e-5 cho BERT), evaluation_strategy ('epoch' hoặc 'steps'), và save_strategy. Các tùy chọn khác bao gồm warmup_steps, weight_decay và fp16 cho mixed precision.

### #619. Cách sử dụng Hugging Face Hub để chia sẻ mô hình fine-tuned?
**Mức độ:** `Senior`

Sau khi fine-tuning, push mô hình lên Hub với model.push_to_hub('username/model-name') và tokenizer.push_to_hub('username/model-name'). Trước tiên xác thực với huggingface-cli login hoặc sử dụng API token. Sau đó mô hình có thể được tải xuống bởi bất kỳ ai qua from_pretrained().

### #620. Sự khác biệt giữa class AutoModel và AutoModelForCausalLM là gì?
**Mức độ:** `Senior`

AutoModel tải mô hình cơ sở mà không có head cụ thể cho nhiệm vụ, trả về embeddings thô. AutoModelForCausalLM thêm head mô hình hóa ngôn ngữ causal cho việc sinh văn bản autoregressive (như GPT). Có các biến thể khác: AutoModelForSequenceClassification, AutoModelForTokenClassification, AutoModelForQuestionAnswering, mỗi loại có head được điều chỉnh.

### #621. Cách tối ưu hóa inference của mô hình Hugging Face cho production?
**Mức độ:** `Senior`

Có nhiều kỹ thuật tối ưu hóa: quantization (giảm độ chính xác trọng số xuống INT8), ONNX Runtime (xuất và inference được tối ưu hóa), distillation (tạo mô hình nhỏ hơn), và dynamic batching. Thư viện Optimum của Hugging Face hỗ trợ các tối ưu hóa này. Bạn cũng có thể sử dụng model.half() cho FP16 mixed precision.

### #622. Vai trò của attention mask trong quá trình inference với mô hình Transformer là gì?
**Mức độ:** `Senior`

Attention mask cho mô hình biết token nào là thật (1) và token nào là padding (0). Không có mask này, mô hình sẽ tính attention trên các token padding, làm méo các biểu diễn. Tokenizer tự động tạo attention mask khi truyền return_tensors='pt' và các chuỗi được pad đến cùng độ dài.

### #623. Cách sử dụng mô hình Hugging Face cho Named Entity Recognition (NER)?
**Mức độ:** `Senior`

Đối với NER, sử dụng AutoModelForTokenClassification dự đoán một class cho mỗi token. Bạn có thể sử dụng pipeline('ner') cho giải pháp turnkey, hoặc tải một mô hình được fine-tuned cho NER như dslim/bert-base-NER. Mô hình trả về các label BIO (Beginning, Inside, Outside) cho mỗi token, cho biết loại thực thể.

### #624. Zero-shot classification là gì và cách sử dụng nó với Hugging Face?
**Mức độ:** `Senior`

Zero-shot classification cho phép phân loại văn bản vào các danh mục mà không cần huấn luyện mô hình trên các danh mục cụ thể đó. Sử dụng pipeline('zero-shot-classification') với danh sách label ứng viên. Mô hình (thường dựa trên NLI như facebook/bart-large-mnli) đánh giá tính tương thích giữa văn bản và mỗi label để tạo ra điểm số.

### #625. Cách xử lý các chuỗi dài vượt quá độ dài tối đa của mô hình?
**Mức độ:** `Senior`

Có nhiều chiến lược: truncation (cắt chuỗi tại max_length), sliding window (cửa sổ trượt với chồng lấp), hoặc sử dụng các mô hình được thiết kế cho văn bản dài như Longformer hoặc BigBird. Tokenizer chấp nhận truncation=True và max_length cho truncation tự động. Đối với một số nhiệm vụ, bạn cũng có thể chia văn bản thành chunks và tổng hợp kết quả.

### #626. Sự khác biệt giữa các chiến lược sinh greedy, beam search và sampling là gì?
**Mức độ:** `Senior`

Greedy luôn chọn token có xác suất cao nhất tại mỗi bước, tạo ra kết quả xác định nhưng đôi khi lặp lại. Beam search duy trì nhiều giả thuyết song song (num_beams) để tìm chuỗi tối ưu toàn cục. Sampling đưa ra tính ngẫu nhiên bằng cách lấy mẫu từ phân bố xác suất, có thể điều khiển qua temperature và top_k/top_p.

### #627. Cách sử dụng Hugging Face Datasets để chuẩn bị dữ liệu fine-tuning?
**Mức độ:** `Senior`

Thư viện datasets tải dataset từ Hub với load_dataset('dataset_name') hoặc tạo tùy chỉnh với Dataset.from_dict(). Sử dụng dataset.map() để áp dụng tokenization theo batch, với batched=True để hiệu quả. Phương thức train_test_split() tạo các split, và set_format('torch') chuẩn bị tensor cho PyTorch.
