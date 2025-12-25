## 📌 Giới thiệu

Repo này cài đặt thuật toán **SARSA(λ)** và áp dụng cho bài toán **GridWorld** dạng lưới (N \times N).
Agent học cách di chuyển từ **Start** đến **Goal** trong khi **tránh Trap** và **giảm chi phí di chuyển**, qua đó thể hiện hành vi **đi vòng an toàn thay vì đi thẳng nguy hiểm**.

---

## 🧩 Môi trường GridWorld

* Môi trường dạng lưới (N \times N)

* Mỗi ô là một trạng thái

* Tập hành động:

  * ↑ (Up), ↓ (Down), ← (Left), → (Right)

* Các loại ô:

  * **Start**: vị trí bắt đầu
  * **Goal**: trạng thái kết thúc (reward dương)
  * **Trap**: bẫy (reward âm)

---

## 🤖 Thuật toán SARSA(λ)

### SARSA

**SARSA** là thuật toán **on-policy Temporal Difference learning**, cập nhật giá trị hành động dựa trên chuỗi:

[
(S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1})
]

Công thức cập nhật SARSA:

[
Q(S_t,A_t) \leftarrow Q(S_t,A_t)

* \alpha \Big[
  R_{t+1} + \gamma Q(S_{t+1},A_{t+1})

- Q(S_t,A_t)
  \Big]
  ]

---

### SARSA(λ) và Eligibility Trace

**SARSA(λ)** mở rộng SARSA bằng **eligibility trace**, cho phép lan truyền phần thưởng về nhiều bước trước đó thay vì chỉ cập nhật trạng thái hiện tại.

**TD error:**

[
\delta_t
========

R_{t+1}

* \gamma Q(S_{t+1},A_{t+1})

- Q(S_t,A_t)
  ]

**Eligibility trace update:**

[
e_t(s,a)
========

\gamma \lambda e_{t-1}(s,a)

* \mathbf{1}_{{s=S_t,,a=A_t}}
  ]

**Q-value update:**

[
Q(s,a)
\leftarrow
Q(s,a)

* \alpha , \delta_t , e_t(s,a)
  ]

Trong đó:

* ( \alpha ): learning rate
* ( \gamma ): discount factor
* ( \lambda \in [0,1] ): trace decay parameter

**Ý nghĩa của eligibility trace**:

* Các cặp ((s,a)) được ghé gần đây sẽ có trace lớn hơn
* Khi nhận reward, **nhiều bước trước đó được cập nhật cùng lúc**
* Giúp agent **học nhanh hơn và tránh trap từ xa**

---

## 🎯 ε-greedy Policy

Trong repo này, agent sử dụng **ε-greedy policy** để cân bằng giữa **exploration** và **exploitation**:

[
\pi(a|s) =
\begin{cases}
\text{random action}, & \text{với xác suất } \varepsilon \
\arg\max_a Q(s,a), & \text{với xác suất } 1-\varepsilon
\end{cases}
]

* Khi ( \varepsilon ) lớn: agent **khám phá nhiều**, dễ thử các đường đi mới
* Khi ( \varepsilon ) nhỏ: agent **khai thác policy đã học**, đi ổn định hơn

Thông thường, ( \varepsilon ) được **giảm dần theo episode**, giúp agent:

* tránh hội tụ sớm
* tìm được đường đi an toàn tối ưu trong GridWorld có trap

---

## 🧠 Vai trò của tham số λ

| Giá trị ( \lambda ) | Ý nghĩa                   |
| ------------------- | ------------------------- |
| ( \lambda = 0 )     | SARSA chuẩn (TD(0))       |
| ( 0 < \lambda < 1 ) | Kết hợp TD và Monte Carlo |
| ( \lambda \to 1 )   | Lan truyền reward dài hạn |

Trong môi trường có **trap**, ( \lambda > 0 ) giúp agent:

* học tránh vùng nguy hiểm **trước khi rơi vào trap**
* hình thành hành vi **đi vòng an toàn**


