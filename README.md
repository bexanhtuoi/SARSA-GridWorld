## 📌 Giới thiệu

Repo này cài đặt thuật toán **SARSA(λ)** và áp dụng cho bài toán **GridWorld** dạng lưới `N x N`.

Agent học cách di chuyển từ **Start** đến **Goal** trong khi **tránh Trap** và **giảm chi phí di chuyển**, qua đó thể hiện hành vi **đi vòng an toàn thay vì đi thẳng nguy hiểm**.

---

## 🧩 Môi trường GridWorld

* Môi trường dạng lưới `N x N`
* Mỗi ô trong lưới tương ứng với **một trạng thái**
* Tập hành động của agent:

  * `↑` (Up), `↓` (Down), `←` (Left), `→` (Right)

### Các loại ô đặc biệt

* **Start**: vị trí bắt đầu của agent
* **Goal**: trạng thái kết thúc (reward dương)
* **Trap**: bẫy nguy hiểm (reward âm)

Mục tiêu của agent là **đến Goal với tổng reward lớn nhất**, đồng thời **tránh các Trap**.

---

## 🤖 Thuật toán SARSA(λ)

### SARSA

**SARSA** là thuật toán **on-policy Temporal Difference (TD) learning**, cập nhật giá trị hành động dựa trên chuỗi tương tác:

```
(S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1})
```

Công thức cập nhật SARSA:

```
Q(S_t, A_t) ← Q(S_t, A_t)
            + α [ R_{t+1}
                  + γ Q(S_{t+1}, A_{t+1})
                  − Q(S_t, A_t) ]
```

Trong đó:

* `α` là learning rate
* `γ` là discount factor

---

### SARSA(λ) và Eligibility Trace

**SARSA(λ)** mở rộng SARSA bằng cách sử dụng **eligibility trace**, cho phép **lan truyền phần thưởng về nhiều bước trước đó**, thay vì chỉ cập nhật trạng thái hiện tại.

#### TD error

```
δ_t = R_{t+1}
    + γ Q(S_{t+1}, A_{t+1})
    − Q(S_t, A_t)
```

#### Cập nhật eligibility trace

```
e_t(s, a) = γ λ e_{t−1}(s, a)

e_t(S_t, A_t) = e_t(S_t, A_t) + 1
```

#### Cập nhật Q-value

```
Q(s, a) ← Q(s, a) + α δ_t e_t(s, a)
```

#### Ý nghĩa của eligibility trace

* Các cặp `(s, a)` được ghé **gần thời điểm hiện tại** có trace lớn hơn
* Khi nhận reward, **nhiều bước trước đó được cập nhật đồng thời**
* Giúp agent **học nhanh hơn** và **tránh Trap từ xa**, không cần rơi vào Trap mới học được

---

## 🎯 ε-greedy Policy

Agent sử dụng **ε-greedy policy** để cân bằng giữa:

* **Exploration** (khám phá)
* **Exploitation** (khai thác kiến thức đã học)

Quy tắc lựa chọn hành động:

```
Với xác suất ε:
    chọn hành động ngẫu nhiên
Với xác suất 1 − ε:
    chọn argmax_a Q(s, a)
```

### Ý nghĩa của ε

* `ε` lớn → agent khám phá nhiều, dễ thử các đường đi mới
* `ε` nhỏ → agent đi theo policy đã học, ổn định hơn

Thông thường, `ε` được **giảm dần theo episode** để:

* tránh hội tụ sớm
* tìm được đường đi **an toàn và tối ưu** trong GridWorld có Trap

---

## 🧠 Vai trò của tham số λ

| Giá trị λ   | Ý nghĩa                   |
| ----------- | ------------------------- |
| `λ = 0`     | SARSA chuẩn (TD(0))       |
| `0 < λ < 1` | Kết hợp TD và Monte Carlo |
| `λ → 1`     | Lan truyền reward dài hạn |

Trong môi trường có **Trap**, `λ > 0` giúp agent:

* học tránh vùng nguy hiểm **trước khi rơi vào Trap**
* hình thành hành vi **đi vòng an toàn thay vì đi thẳng**


