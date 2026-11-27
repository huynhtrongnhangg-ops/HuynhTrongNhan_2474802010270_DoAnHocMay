# HuynhTrongNhan_2474802010270_DoAnHocMay
# PHISHGUARD

## Xây dựng hệ thống dự báo nguy cơ lừa đảo phishing thông qua phân tích URL bằng học máy

> **Mục đích tài liệu:** 
> giải thích cách hệ thống hoạt động, ghi lại quá trình phát triển,
> hướng dẫn kiểm tra mã nguồn và hỗ trợ xây dựng báo cáo học thuật 6
> trang.
>
> **Lưu ý:** PhishGuard là hệ thống **dự báo nguy cơ** dựa trên đặc
> trưng URL và mô hình đã huấn luyện. Kết quả không phải bằng chứng
> tuyệt đối rằng một website an toàn hoặc độc hại.

------------------------------------------------------------------------

## 1. Tổng quan dự án

### 1.1 PhishGuard là gì?

PhishGuard là ứng dụng web sử dụng học máy (Machine Learning) để phân
tích các đặc trưng được trích xuất từ URL và dự báo URL có dấu hiệu
phishing hay không. Phishing là hình thức lừa đảo trực tuyến trong đó kẻ
tấn công thường giả mạo dịch vụ, tổ chức hoặc trang đăng nhập nhằm dụ
người dùng cung cấp thông tin nhạy cảm.

Ứng dụng nhận URL do người dùng nhập, kiểm tra định dạng, trích xuất đặc
trưng, đưa các đặc trưng vào mô hình đã huấn luyện và trả về nhãn dự
đoán cùng điểm của hai lớp. Hệ thống còn sử dụng SHAP để cho biết những
đặc trưng nào đóng góp nhiều nhất vào đầu ra của mô hình.

### 1.2 Tên đề tài

**PHISHGUARD: Xây dựng hệ thống dự báo nguy cơ lừa đảo phishing thông
qua phân tích URL bằng học máy.**

Tên này sử dụng từ "dự báo nguy cơ" để thể hiện đúng giới hạn của mô
hình: hệ thống đưa ra dự đoán dựa trên dữ liệu và đặc trưng, không xác
minh chắc chắn độ an toàn của website.

### 1.3 Mục tiêu

-   Xây dựng ứng dụng web cho phép người dùng nhập URL để phân tích.
-   Sử dụng mô hình học máy đã huấn luyện để phân loại URL thành
    `benign` hoặc `phish`.
-   Hiển thị kết quả theo cách dễ hiểu, gồm điểm của hai lớp và các đặc
    trưng quan trọng.
-   Cung cấp giải thích dự đoán bằng SHAP để người dùng hiểu mô hình đã
    dựa vào những tín hiệu nào.
-   Cung cấp hai trải nghiệm giao diện: Basic Mode và Advanced Mode.

### 1.4 Phạm vi và giới hạn

PhishGuard phân tích các đặc trưng lấy từ chuỗi URL. Không nên mặc định
hệ thống truy cập website, kiểm tra nội dung trang, chứng chỉ, danh
tiếng tên miền hoặc xác minh website theo thời gian thực nếu các chức
năng đó không có trong mã nguồn.

Kết quả có thể sai do giới hạn dữ liệu huấn luyện, đặc trưng đầu vào, sự
khác biệt giữa URL thực tế và dữ liệu huấn luyện, hoặc do URL được viết
ở dạng khác nhau. Không dùng PhishGuard làm căn cứ duy nhất để quyết
định cung cấp mật khẩu, thông tin tài chính hoặc dữ liệu cá nhân.

------------------------------------------------------------------------

## 2. Quá trình hình thành và phát triển

### 2.1 Lựa chọn đề tài

Ban đầu, khi bắt đầu môn học Máy học, người phát triển chưa xác định rõ
chủ đề phù hợp. Sau khi tìm hiểu những khái niệm nền tảng, ý tưởng xây
dựng website kiểm tra URL phishing được lựa chọn vì có tính ứng dụng và
có thử thách về dữ liệu, mô hình dự đoán và tích hợp thành ứng dụng web.

### 2.2 Nghiên cứu và xây dựng mô hình

Quá trình phát triển bắt đầu bằng việc tìm hiểu tài liệu trên Internet,
kết hợp sử dụng AI để hỗ trợ giải thích kiến thức, viết và điều chỉnh
code, cũng như tìm hướng xử lý lỗi. Theo ghi nhận của người phát triển,
giai đoạn nghiên cứu, thử nghiệm và sửa lỗi ban đầu kéo dài khoảng 5--7
ngày hoặc hơn.

Quá trình này gồm nhiều vòng thử nghiệm, cập nhật và khắc phục lỗi. Mục
tiêu là cải thiện khả năng phân tích, dự đoán và độ ổn định, không phải
tuyên bố đạt độ chính xác tuyệt đối.

### 2.3 Lịch sử phiên bản mô hình

  -----------------------------------------------------------------------
  Phiên bản                           Ghi nhận quá trình phát triển
  ----------------------------------- -----------------------------------
  V1                                  Bản sơ khai, còn nhiều lỗi và đôi
                                      khi không trả kết quả như mong đợi.
                                      Đây là nền tảng ban đầu cho các
                                      phiên bản sau.

  V2                                  Mã nguồn và thông tin trả về rõ
                                      ràng hơn, số lỗi gặp phải giảm theo
                                      ghi nhận của người phát triển.

  V3                                  Tiếp tục cải tiến dựa trên các
                                      phiên bản trước. Các thay đổi cụ
                                      thể cần được đối chiếu với code và
                                      báo cáo phiên bản.

  V4                                  Phiên bản được người phát triển
                                      chốt để sử dụng trong sản phẩm hiện
                                      tại. Quá trình hướng đến cải thiện
                                      dự đoán, độ ổn định và mức độ giải
                                      thích kết quả.
  -----------------------------------------------------------------------

Không nên tự suy diễn rằng từng phiên bản đã cải thiện một chỉ số cụ thể
nếu không có kết quả đối chiếu. Trong bộ mã nguồn có các script và báo
cáo riêng cho V2, V3 và V4; có thể dùng chúng làm minh chứng khi viết
báo cáo so sánh.

### 2.4 Quá trình xây dựng website

Backend và giao diện được phát triển song song, vừa tích hợp vừa kiểm
tra và xử lý lỗi. Backend Flask tiếp nhận URL và gọi logic dự đoán; giao
diện HTML/CSS/JavaScript cho phép người dùng thao tác và xem kết quả.

### 2.5 Định hướng giao diện

-   **Advanced Mode:** được xây dựng trước, lấy ý tưởng hình ảnh từ
    radar quét tín hiệu, tạo cảm giác hệ thống đang phân tích URL.
-   **Basic Mode:** được bổ sung sau nhằm làm website đa dạng và dễ tiếp
    cận hơn cho người không rành công nghệ thông tin. Phong cách trực
    quan tham khảo ý tưởng từ
    [Speedtest.net](https://www.speedtest.net/).

Đây là lịch sử dựa trên lời kể của người phát triển. Khi cần trình bày
mốc thời gian chính xác, chỉ ghi ngày tháng nếu có nhật ký hoặc minh
chứng tương ứng.

------------------------------------------------------------------------

## 3. Kiến trúc và luồng hoạt động

### 3.1 Các thành phần chính

  -----------------------------------------------------------------------
  Thành phần                          Vai trò
  ----------------------------------- -----------------------------------
  `templates/index.html`              Cấu trúc HTML của giao diện web

  `static/css/style.css`              Kiểu dáng, bố cục và hiệu ứng

  `static/js/app.js`                  Tương tác giao diện, gọi API, hiển
                                      thị kết quả và bản dịch

  `app.py`                            Điểm vào ứng dụng, cần kiểm tra nội
                                      dung file này để xác nhận cách khởi
                                      chạy

  `src/web_backend.py`                Logic xử lý yêu cầu phân tích, dự
                                      đoán và giải thích SHAP

  `src/predict_url_v4.py`             Nạp mô hình V4, kiểm tra URL và
                                      trích xuất 19 đặc trưng

  `src/train_model_v4.py`             Huấn luyện, lựa chọn và đánh giá mô
                                      hình V4

  `src/build_dataset_v4.py`           Tạo dữ liệu đặc trưng V4

  `models/random_forest_v4.joblib`    File mô hình Random Forest V4 đã
                                      lưu

  `data/*_url_features_v4.csv`        Dữ liệu đặc trưng dùng cho train và
                                      test V4

  `reports/`                          Các báo cáo đánh giá, dự đoán, phân
                                      tích lỗi và độ quan trọng đặc trưng

  `static/img/risk/`                  GIF minh họa trạng thái/rủi ro trên
                                      giao diện
  -----------------------------------------------------------------------

### 3.2 Luồng xử lý

1.  Người dùng nhập URL trong giao diện.
2.  JavaScript gửi yêu cầu POST đến API `/api/analyze`.
3.  Backend kiểm tra URL bằng `validate_url()`.
4.  Nếu hợp lệ, `extract_features()` trích xuất 19 đặc trưng theo đúng
    thứ tự mô hình V4.
5.  Backend tạo bảng dữ liệu một dòng với 19 cột, sau đó gọi
    `model.predict()` và `model.predict_proba()`.
6.  Backend lấy điểm của hai lớp `benign` và `phish`.
7.  SHAP tính giá trị giải thích cho lớp `phish`; các đặc trưng được sắp
    xếp theo trị tuyệt đối của giá trị SHAP.
8.  API trả dữ liệu để giao diện hiển thị nhãn, điểm, đặc trưng và phần
    giải thích.

### 3.3 API `/api/analyze`

API nhận yêu cầu POST với JSON chứa URL. Ví dụ về hình thức dữ liệu đầu
vào:

``` json
{
  "url": "https://example.com"
}
```

Khi phân tích thành công, backend `analyze_url()` trả về các trường
chính:

-   `success`: trạng thái xử lý.
-   `prediction`: nhãn mô hình dự đoán, ví dụ `benign` hoặc `phish`.
-   `benign_score`: điểm đầu ra của lớp `benign`.
-   `phish_score`: điểm đầu ra của lớp `phish`.
-   `features`: các giá trị của 19 đặc trưng.
-   `explanations`: tối đa 10 đặc trưng được xếp theo độ lớn tuyệt đối
    của giá trị SHAP.
-   `warning`: cảnh báo rằng điểm mô hình không chứng minh an toàn hay
    phishing ngoài thực tế.

Nếu URL không hợp lệ, API trả `success: false` cùng thông báo lỗi.

**Lưu ý:** `predict_proba()` trả điểm xác suất theo mô hình. Điểm này
không đồng nghĩa với xác suất đã được hiệu chuẩn hoàn hảo cho mọi tình
huống ngoài thực tế. Nhãn dự đoán và điểm rủi ro hiển thị trên Basic
Mode cũng cần được phân biệt; ngưỡng hiển thị giao diện không phải tiêu
chuẩn an toàn được xác nhận độc lập.

------------------------------------------------------------------------

## 4. Mô hình Machine Learning V4

### 4.1 Dữ liệu

Script `src/train_model_v4.py` đọc:

-   `data/train_url_features_v4.csv`
-   `data/test_url_features_v4.csv`

Code loại `url` và `label` khỏi các cột đầu vào của mô hình; các cột còn
lại là đặc trưng. Code kiểm tra train và test có cùng thứ tự đặc trưng,
có đúng 19 đặc trưng và không có giá trị thiếu trong các cột đặc trưng.

Theo báo cáo dự án đã được xem, tập train có 2.000 mẫu (1.000 `benign`,
1.000 `phish`) và tập test có 1.000 mẫu (500 `benign`, 500 `phish`).
Script tạo dữ liệu V4 có tham chiếu nguồn dữ liệu PhreshPhish trên
Hugging Face. Khi trích dẫn nguồn dữ liệu trong báo cáo học thuật, cần
ghi đúng thông tin nguồn và phiên bản dataset thực sự được dùng.

### 4.2 Quy trình huấn luyện

Trong `src/train_model_v4.py`:

1.  Đọc tập train và test.
2.  Tách 20% của tập train thành validation bằng `train_test_split`,
    `random_state=42`, `stratify=y`.
3.  So sánh Logistic Regression (có `StandardScaler`) với Random Forest.
4.  Random Forest được cấu hình với `n_estimators=200`,
    `random_state=42`, `n_jobs=-1`.
5.  Chọn mô hình dựa trên F1-score của lớp `phish` trên validation.
6.  Huấn luyện lại mô hình được chọn trên toàn bộ tập train.
7.  Đánh giá một lần trên tập test và lưu mô hình cùng báo cáo.

Mô hình hiện được nạp bởi `src/predict_url_v4.py` từ
`models/random_forest_v4.joblib`. Script huấn luyện có khả năng lưu
Logistic Regression nếu mô hình đó thắng trên validation; do đó, khi tái
huấn luyện cần kiểm tra tên mô hình thực tế được chọn và file được tạo.

### 4.3 Kết quả đánh giá

File `reports/model_comparison_v4.csv` là nguồn chính để ghi các chỉ số
test V4. Các chỉ số cần trình bày gồm:

-   Accuracy: tỷ lệ dự đoán đúng trên tổng số mẫu.
-   Precision (phish): trong số URL được dự đoán là phishing, tỷ lệ thực
    sự thuộc lớp phishing theo nhãn test.
-   Recall (phish): trong số URL phishing theo nhãn test, tỷ lệ được mô
    hình nhận diện đúng.
-   F1-score (phish): trung bình điều hòa giữa Precision và Recall.
-   Confusion matrix: thể hiện số dự đoán đúng và nhầm ở từng lớp.

Khi đưa số liệu vào bản báo cáo, hãy đọc trực tiếp giá trị trong file
CSV hiện tại và giữ nguyên độ chính xác làm tròn. Không chép số liệu từ
một phiên bản khác hoặc từ một lần chạy khác nếu chưa xác minh.

### 4.4 Ý nghĩa và giới hạn của kết quả

False Positive là URL `benign` bị dự đoán nhầm là `phish`; False
Negative là URL `phish` bị dự đoán nhầm là `benign`. False Negative đặc
biệt đáng lưu ý vì một URL có dấu hiệu phishing có thể không được cảnh
báo.

Kết quả trên bộ test không đảm bảo hiệu năng tương tự trên mọi URL ngoài
đời. Dữ liệu triển khai có thể khác dữ liệu huấn luyện; các đặc trưng
URL cũng chỉ phản ánh một phần thông tin liên quan đến nguy cơ.

------------------------------------------------------------------------

## 5. Giải thích 19 đặc trưng URL

Các tên và thứ tự dưới đây lấy từ `FEATURE_COLUMNS` trong
`src/predict_url_v4.py`.

  ---------------------------------------------------------------------------------------------
                           STT Đặc trưng                   Ý nghĩa theo code
  ---------------------------- --------------------------- ------------------------------------
                             1 `url_length`                Độ dài chuỗi URL gốc sau khi loại
                                                           khoảng trắng ở hai đầu

                             2 `hostname_length`           Độ dài hostname sau khi phân tích và
                                                           chuyển về chữ thường

                             3 `dot_count`                 Số dấu chấm trong hostname

                             4 `subdomain_count`           `max(hostname.count(".") - 1, 0)`;
                                                           đây là quy tắc đếm đơn giản của
                                                           chương trình

                             5 `host_is_ip`                1 nếu hostname phân tích được là địa
                                                           chỉ IP, ngược lại 0

                             6 `hyphen_count`              Số dấu gạch ngang trong hostname

                             7 `uses_https`                1 nếu scheme của URL gốc là HTTPS,
                                                           ngược lại 0

                             8 `has_at_symbol`             1 nếu chuỗi URL có ký tự `@`, ngược
                                                           lại 0

                             9 `path_length`               Độ dài phần path sau khi phân tích
                                                           URL

                            10 `path_depth`                Số phần path không rỗng sau khi tách
                                                           bằng `/`

                            11 `query_param_count`         Số cặp tham số được `parse_qsl()`
                                                           phân tích, có giữ tham số với giá
                                                           trị rỗng

                            12 `digit_ratio`               Số ký tự số chia cho độ dài chuỗi
                                                           URL gốc; mẫu số tối thiểu là 1

                            13 `has_suspicious_keyword`    1 nếu toàn URL chứa ít nhất một từ:
                                                           `login`, `verify`, `secure`,
                                                           `account`, `update`, `password`,
                                                           `signin`, `confirm`

                            14 `has_double_slash_path`     1 nếu path có chuỗi `//`, ngược lại
                                                           0

                            15 `percent_encoded_count`     Số ký tự `%` trong chuỗi URL gốc

                            16 `has_punycode`              1 nếu hostname chứa `xn--`, ngược
                                                           lại 0

                            17 `nested_url_count`          Số lần xuất hiện `http://` hoặc
                                                           `https://` trong path + query sau
                                                           khi giải mã URL tối đa 3 lần

                            18 `has_encoded_url`           1 nếu path + query có mẫu mã hóa
                                                           `%3a`, `%2f`, `%253a` hoặc `%252f`
                                                           theo biểu thức chính quy

                            19 `suspicious_path_keyword`   1 nếu path + query chứa ít nhất một
                                                           từ khóa trong danh sách đáng ngờ mở
                                                           rộng, gồm cả `support`, `customer`,
                                                           `recover`, `wallet`
  ---------------------------------------------------------------------------------------------

### 5.1 Mười thông số hiển thị trên giao diện

Ảnh giao diện Basic/Advanced từng được cung cấp hiển thị 10 thông số như
`path_length`, `path_depth`, `url_length`, `hostname_length`,
`subdomain_count`, `dot_count`, `hyphen_count`, `uses_https`,
`digit_ratio`, `query_param_count`.

Đây là 10 thông số được trình bày trên giao diện, không phải toàn bộ đầu
vào mô hình. Mô hình V4 dùng 19 đặc trưng. Khi viết báo cáo, cần phân
biệt **thông số hiển thị** và **toàn bộ đặc trưng mô hình**.

### 5.2 Cách hiểu các đặc trưng

Các đặc trưng là tín hiệu đầu vào chứ không phải quy tắc kết luận độc
lập. Ví dụ:

-   URL dài không tự động có nghĩa là phishing.
-   Nhiều dấu chấm hoặc dấu gạch ngang không tự động chứng minh website
    độc hại.
-   HTTPS chỉ cho biết URL dùng scheme HTTPS; nó không bảo đảm website
    đáng tin cậy.
-   Từ khóa như `login`, `verify` hoặc `account` cũng xuất hiện trong
    website hợp pháp.
-   Tên miền phụ được đếm bằng công thức đơn giản, không thay thế việc
    xác định tên miền đăng ký theo Public Suffix List.

------------------------------------------------------------------------

## 6. Vì sao các biến thể URL có thể cho kết quả khác nhau?

Một điểm cần lưu ý khi chạy ứng dụng là URL có vẻ dẫn đến cùng website
vẫn có thể cho ra các đặc trưng và kết quả dự đoán khác nhau.

Ví dụ:

-   `https://youtube.com`
-   `https://youtube.com/`
-   `https://youtube.com/watch?v=abc123`

Trong code hiện tại, `url_length` được tính từ chuỗi URL gốc;
`path_length` và `path_depth` phụ thuộc path; `query_param_count` phụ
thuộc query; `digit_ratio` phụ thuộc toàn chuỗi URL. Hàm
`parse_url_consistently()` không tự động loại bỏ dấu `/` cuối để quy tất
cả biến thể về một chuỗi chuẩn duy nhất.

Do đó, các URL trên có thể tạo vector đặc trưng khác nhau và mô hình có
thể đưa ra điểm hoặc nhãn dự đoán khác nhau. Sự khác biệt này không có
nghĩa mức độ an toàn thực tế của website đã thay đổi tương ứng; nó có
thể phản ánh độ nhạy của mô hình đối với biểu diễn đầu vào.

### Cách kiểm tra hiện tượng này

1.  Chạy từng URL biến thể riêng biệt.
2.  Ghi lại URL chính xác, nhãn dự đoán, `benign_score`, `phish_score`
    và các đặc trưng.
3.  So sánh những đặc trưng đã thay đổi.
4.  Nếu kết quả chênh lệch lớn, kiểm tra quy trình chuẩn hóa, phân bố dữ
    liệu huấn luyện và các trường hợp dự đoán sai.
5.  Không kết luận URL an toàn chỉ vì mô hình trả điểm `benign` cao;
    không kết luận URL độc hại chỉ vì điểm `phish` cao.

Đây là một hạn chế và hướng kiểm thử quan trọng của PhishGuard. Nếu cần
cải thiện, có thể cân nhắc chiến lược chuẩn hóa URL và kiểm thử nhiều
biến thể tương đương, nhưng mọi thay đổi phải được đánh giá để tránh làm
mất những dấu hiệu có ý nghĩa.

------------------------------------------------------------------------

## 7. SHAP và giải thích kết quả

SHAP (SHapley Additive exPlanations) được dùng để giải thích mức độ đóng
góp của các đặc trưng vào đầu ra của mô hình.

Trong `src/web_backend.py`, hệ thống tạo `shap.TreeExplainer(model)` khi
cần và lấy giá trị SHAP cho lớp `phish`. Các đặc trưng được sắp xếp theo
trị tuyệt đối của giá trị SHAP, sau đó trả về tối đa 10 đặc trưng để
giao diện hiển thị.

Cách diễn giải cần thận trọng:

-   SHAP giải thích hành vi dự đoán của mô hình, không chứng minh một
    website thật sự là phishing.
-   Giá trị SHAP lớn thể hiện mức đóng góp lớn hơn đối với đầu ra được
    giải thích, không đồng nghĩa đặc trưng đó luôn là dấu hiệu nguy hiểm
    trong mọi URL.
-   Cần đọc cùng nhãn dự đoán, điểm mô hình và cấu trúc URL cụ thể.

------------------------------------------------------------------------

## 8. Cài đặt và chạy ứng dụng

### 8.1 Yêu cầu

Dự án dùng Python, Flask, pandas, scikit-learn, joblib và SHAP. Phiên
bản Python và các phiên bản thư viện chính xác nên được xác minh trong
môi trường đang chạy. Không nên chia sẻ thư mục `.venv` như một cách cài
đặt chuẩn cho máy khác.

### 8.2 Tạo môi trường ảo

Từ thư mục gốc dự án, mở Terminal/PowerShell:

``` bash
python -m venv .venv
```

Kích hoạt trên Windows:

``` powershell
.\.venv\Scripts\Activate.ps1
```

Nếu dùng Command Prompt:

``` bat
.venv\Scripts\activate.bat
```

Cài các thư viện cần thiết trong môi trường phù hợp với code:

``` bash
pip install flask pandas scikit-learn joblib shap
```

Nếu quá trình chạy báo thiếu thư viện khác, hãy kiểm tra import trong mã
nguồn và cài đúng gói tương ứng. Để tái lập môi trường đáng tin cậy, nên
tạo `requirements.txt` sau khi xác minh các phiên bản thực tế.

### 8.3 Khởi chạy

Kiểm tra `app.py` để xác nhận cách khởi chạy của phiên bản hiện tại. Nếu
file có tạo ứng dụng Flask và hỗ trợ chạy trực tiếp, lệnh thường dùng
là:

``` bash
python app.py
```

Sau đó mở địa chỉ local được Flask in ra trong Terminal, thường là
`http://127.0.0.1:5000/` nếu cấu hình dùng cổng mặc định.

Nếu xảy ra lỗi import, hãy chạy từ thư mục gốc dự án và giữ nguyên cấu
trúc thư mục `src/`, `models/`, `templates/`, `static/`.

### 8.4 Kiểm thử cơ bản

-   URL hợp lệ bắt đầu bằng `http://` hoặc `https://`.
-   URL thiếu scheme, thiếu hostname, có khoảng trắng hoặc thông tin
    đăng nhập nhúng sẽ bị từ chối theo `validate_url()`.
-   Thử nhiều biến thể của cùng URL và ghi kết quả.
-   Kiểm tra cả Basic Mode lẫn Advanced Mode.
-   Nếu SHAP báo lỗi về shape hoặc phiên bản thư viện, cần kiểm tra
    phiên bản SHAP/scikit-learn và cấu trúc giá trị trả về.

------------------------------------------------------------------------

## 9. Lỗi thường gặp và lưu ý

  -----------------------------------------------------------------------
  Hiện tượng                          Hướng kiểm tra
  ----------------------------------- -----------------------------------
  Không tìm thấy file model           Kiểm tra
                                      `models/random_forest_v4.joblib` và
                                      chạy từ cấu trúc thư mục gốc

  Không import được module `src`      Chạy ứng dụng từ thư mục gốc và
                                      không tách riêng file backend khỏi
                                      package

  URL bị từ chối                      Kiểm tra scheme HTTP/HTTPS,
                                      hostname, khoảng trắng, thông tin
                                      đăng nhập và port

  Kết quả đổi khi thêm `/` hoặc query So sánh các đặc trưng URL được
                                      trích xuất; không giả định các
                                      chuỗi đầu vào là giống nhau

  SHAP không hoạt động                Kiểm tra phiên bản thư viện và
                                      shape đầu ra của SHAP

  GIF không hiện                      Kiểm tra các file trong
                                      `static/img/risk/` và đường dẫn
                                      tham chiếu từ CSS/JavaScript

  Kết quả mô hình không giống kỳ vọng Kiểm tra nhãn, đặc trưng, mô hình
                                      được nạp và dữ liệu; ghi lại URL
                                      chính xác để tái hiện lỗi
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Nhật ký phát triển và minh chứng

Phần lịch sử dự án nên phân biệt giữa thông tin do người phát triển nhớ
lại và kết quả có thể xác minh bằng code/báo cáo.

  --------------------------------------------------------------------------
  Giai đoạn               Nội dung đã ghi nhận    Minh chứng nên đính kèm
  ----------------------- ----------------------- --------------------------
  Chọn đề tài             Chọn website dự báo     Ghi chú/đề cương ban đầu
                          nguy cơ phishing URL vì nếu còn
                          có tính ứng dụng và     
                          thách thức              

  Nghiên cứu ban đầu      Tìm tài liệu trên       Lịch sử trao đổi hoặc ghi
                          Internet và dùng AI hỗ  chú nếu có
                          trợ phát triển, sửa     
                          lỗi; khoảng 5--7 ngày   
                          hoặc hơn theo trí nhớ   

  V1                      Bản sơ khai, nhiều lỗi, Code cũ hoặc ảnh lỗi nếu
                          đôi khi không trả kết   còn
                          quả như mong đợi        

  V2                      Kết quả rõ hơn và giảm  Script và báo cáo V2
                          lỗi theo ghi nhận của   
                          người phát triển        

  V3                      Tiếp tục cải tiến       Script và báo cáo V3

  V4                      Phiên bản được chốt; có `src/train_model_v4.py`,
                          script huấn luyện, dự   `src/predict_url_v4.py`,
                          đoán và báo cáo đánh    các file `reports/*v4.csv`
                          giá                     

  Giao diện               Advanced Mode trước,    Ảnh chụp giao diện và mã
                          Basic Mode bổ sung sau; HTML/CSS/JS
                          lấy ý tưởng radar và    
                          Speedtest.net           

  Tích hợp                Backend và frontend     `src/web_backend.py`,
                          được phát triển song    `app.py`,
                          song                    `static/js/app.js`
  --------------------------------------------------------------------------

### Mẫu nhật ký cho từng thay đổi

-   Thời gian (chỉ ghi nếu xác định được).
-   Mục tiêu.
-   Công việc đã thực hiện.
-   Vấn đề gặp phải.
-   Cách xử lý.
-   Kết quả trước/sau.
-   Minh chứng: file code, log, ảnh chụp hoặc số liệu.

Không nên tạo ngày tháng, kết quả hoặc nội dung thay đổi cụ thể khi
không còn minh chứng.

------------------------------------------------------------------------

## 11. Hướng dẫn viết báo cáo Word 6 trang

Nếu báo cáo yêu cầu 6 trang A4, trang dọc chia hai cột như mẫu đã thống
nhất, có thể phân bổ như sau:

  -----------------------------------------------------------------------
  Trang                               Nội dung
  ----------------------------------- -----------------------------------
  1                                   Tên đề tài, tóm tắt, từ khóa, vấn
                                      đề và mục tiêu

  2                                   Tổng quan giải pháp, kiến trúc và
                                      luồng xử lý

  3                                   Dữ liệu, 19 đặc trưng và quy trình
                                      huấn luyện V4

  4                                   Backend Flask, API, giao diện
                                      Basic/Advanced và SHAP

  5                                   Kết quả đánh giá, confusion matrix,
                                      ảnh giao diện và phân tích lỗi

  6                                   Hạn chế, hướng phát triển, kết luận
                                      và tài liệu tham khảo
  -----------------------------------------------------------------------

### Hình ảnh nên dùng

-   Ảnh Basic Mode và Advanced Mode.
-   Sơ đồ luồng xử lý URL.
-   Bảng hoặc biểu đồ kết quả đánh giá V4.
-   Một ví dụ giải thích SHAP.
-   Ví dụ so sánh các biến thể URL nếu đã chạy kiểm thử và lưu kết quả.

### Những điều không nên làm trong báo cáo

-   Không nói mô hình chính xác 100%.
-   Không gọi điểm mô hình là bằng chứng tuyệt đối về an toàn website.
-   Không khẳng định V4 tốt hơn mọi phiên bản trước nếu thiếu so sánh
    tương ứng.
-   Không đưa kết quả thử URL chưa chạy thành số liệu thực nghiệm.
-   Không nhầm 10 thông số hiển thị với 19 đặc trưng đầu vào mô hình.

------------------------------------------------------------------------

## 12. Hướng phát triển đề xuất

Các hướng dưới đây là đề xuất, không phải chức năng đã hoàn thành:

1.  Kiểm thử độ ổn định trên các biến thể URL tương đương.
2.  Đánh giá trên dữ liệu độc lập và đa dạng hơn.
3.  Phân tích sâu các trường hợp False Positive và False Negative.
4.  Chuẩn hóa URL một cách có kiểm soát và đo tác động trước khi áp
    dụng.
5.  Cải thiện giải thích kết quả để người dùng không hiểu nhầm điểm mô
    hình.
6.  Ghi lại phiên bản thư viện, cấu hình và quy trình tái huấn luyện để
    tăng khả năng tái lập.

------------------------------------------------------------------------

## 13. Bảng thuật ngữ

  -----------------------------------------------------------------------
  Thuật ngữ                           Giải thích
  ----------------------------------- -----------------------------------
  Phishing                            Hình thức lừa đảo trực tuyến nhằm
                                      dụ người dùng cung cấp thông tin
                                      hoặc thực hiện hành động có hại

  URL                                 Địa chỉ tài nguyên trên Internet

  Feature                             Đặc trưng được trích xuất từ URL và
                                      đưa vào mô hình

  Machine Learning                    Học máy, phương pháp học quy luật
                                      từ dữ liệu

  Random Forest                       Thuật toán tập hợp nhiều cây quyết
                                      định

  Logistic Regression                 Mô hình phân loại dựa trên hàm
                                      logistic

  Validation set                      Tập dùng để so sánh/chọn mô hình
                                      trong quá trình phát triển

  Test set                            Tập dùng để đánh giá cuối cùng sau
                                      khi lựa chọn mô hình

  Accuracy                            Tỷ lệ dự đoán đúng trên tổng mẫu

  Precision                           Tỷ lệ dự đoán dương tính đúng trong
                                      các dự đoán dương tính

  Recall                              Tỷ lệ mẫu dương tính thực tế được
                                      nhận diện đúng

  F1-score                            Trung bình điều hòa của Precision
                                      và Recall

  False Positive                      URL benign bị dự đoán nhầm là
                                      phishing

  False Negative                      URL phishing bị dự đoán nhầm là
                                      benign

  SHAP                                Phương pháp giải thích mức đóng góp
                                      của đặc trưng vào đầu ra mô hình

  API                                 Giao diện để các thành phần phần
                                      mềm trao đổi dữ liệu
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Checklist bàn giao cho thành viên mới

-   [ ] Đọc phần tổng quan và mô tả được mục tiêu PhishGuard.
-   [ ] Chạy được ứng dụng trên máy của mình.
-   [ ] Giải thích được luồng xử lý một URL từ giao diện đến mô hình.
-   [ ] Phân biệt 10 thông số giao diện và 19 đặc trưng mô hình.
-   [ ] Hiểu vai trò của Random Forest V4 và SHAP.
-   [ ] Đọc được báo cáo đánh giá V4 và giải thích được False
    Positive/False Negative.
-   [ ] Thử nghiệm một số biến thể URL và ghi lại kết quả thực tế.
-   [ ] Thu thập ảnh giao diện, sơ đồ và số liệu có nguồn.
-   [ ] Viết báo cáo Word 6 trang theo yêu cầu môn học.
-   [ ] Kiểm tra mọi khẳng định kỹ thuật và không tự tạo số liệu.

------------------------------------------------------------------------

## 15. Tài liệu tham khảo và nguồn cần ghi

-   Mã nguồn PhishGuard trong dự án: `src/`, `app.py`, `templates/`,
    `static/`.
-   Các file dữ liệu và báo cáo đi kèm trong `data/` và `reports/`.
-   Nguồn dataset được script xây dựng dữ liệu sử dụng; cần ghi thông
    tin chính xác theo phiên bản thực tế.
-   Tài liệu chính thức của Flask, scikit-learn và SHAP nếu được sử dụng
    trong báo cáo.
-   Speedtest.net --- nguồn cảm hứng giao diện Basic Mode:
    https://www.speedtest.net/

**Trạng thái tài liệu:** Đây là tài liệu bàn giao nội bộ dựa trên mã
nguồn hiện có và lịch sử do người phát triển cung cấp. Trước khi nộp báo
cáo học thuật, hãy đối chiếu lại các con số từ CSV hiện tại, xác nhận
lệnh chạy của `app.py`, và bổ sung thông tin thư viện/nguồn dữ liệu
chính xác.
