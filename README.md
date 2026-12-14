# 波茲曼 H 定理 Boltzmann H-Theorem

速度分布鬆弛與 Kac 環的互動演示，單一自包含 `index.html`，零外部相依，繁體中文介面。

## 功能
- 速度分布 f(v) 以 **BGK 碰撞算子** ∂f/∂t=(f_M−f)/τ 演化（f_M 為同質量／動量／能量的 Maxwellian），精確積分步進保證矩守恆與 H=∫f ln f 單調不增。
- H(t) 曲線與 Maxwellian 下限 H_Maxwell 對照；四種初始分布預設（雙峰／方波／偏斜／冷束+熱浴）、τ 與速度控制。
- **Kac 環**：黑白球沿環移動、經標記翻色；磁化 m 粗粒化衰減符合 Boltzmann 預測 m₀(1−2μ)^t，且恰好 2N 步完全復現（recurrence），可一鍵跳至復現。
- 展示 Loschmidt／Zermelo 質疑與 H 定理如何並存。

## 免責聲明
非營利教育用途。BGK 算子與 Kac 環為教學模型／近似，H 曲線為數值積分示意，不代表真實氣體的精確非平衡預測。
