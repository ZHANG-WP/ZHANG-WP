<!-- ===================== HEADER ===================== -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,40:1a1b27,75:24283b,100:3d59a1&height=240&section=header&text=Wei-Peng%20Chang&fontSize=56&fontColor=c0caf5&fontAlignY=36&desc=Turning%20CBCT%20scans%20into%20clinical%203D%20intelligence&descSize=17&descAlignY=57&descColor=7aa2f7&animation=twinkling" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=700&color=7AA2F7&center=true&vCenter=true&width=600&lines=%F0%9F%8F%86+ICEIB+2026+Best+Paper+Award;%F0%9F%A7%A0+nnU-Net+%C3%97+ST%2B%2B+Semi-Supervised+Learning;%F0%9F%A6%B4+7-Structure+Craniofacial+Segmentation;%F0%9F%8C%8D+Showcased+at+IDS+2025+Cologne;%E2%9A%A1+8+Hours+%E2%86%92+8+Minutes" />
</p>

<p align="center">
  <a href="mailto:grace103430@gmail.com"><img src="https://img.shields.io/badge/Email-1a1b27?style=for-the-badge&logo=gmail&logoColor=7aa2f7"/></a>
  <a href="https://doi.org/10.3390/engproc2026159016"><img src="https://img.shields.io/badge/Best_Paper-ICEIB_2026-e0af68?style=for-the-badge&logo=bookstack&logoColor=1a1b27"/></a>
  <img src="https://komarev.com/ghpvc/?username=ZHANG-WP&color=3d59a1&style=for-the-badge&label=PROFILE+VIEWS" />
</p>

<!-- ===================== HIGHLIGHTS ===================== -->
<table align="center">
  <tr>
    <td align="center" width="200"><h2>🏆</h2><b>Best Paper Award</b><br/><sub>ICEIB 2026 最佳論文獎</sub></td>
    <td align="center" width="200"><h2>98.9%</h2><b>Dice 分割準確度</b><br/><sub>下顎骨・nnU-Net × ST++</sub></td>
    <td align="center" width="200"><h2>98%+</h2><b>時間節省</b><br/><sub>人工 8～16 小時 → 約 8 分鐘</sub></td>
    <td align="center" width="200"><h2>🌍</h2><b>IDS 2025</b><br/><sub>德國科隆國際牙科展參展</sub></td>
  </tr>
</table>

<!-- 上傳 assets/surgislicer-demo.gif 後，刪掉這行和下面對應的結尾標記即可顯示
<p align="center">
  <img width="88%" src="assets/surgislicer-demo.gif" alt="SurgiSlicer demo" />
  <br/>
  <sub>▲ SurgiSlicer：上傳 CBCT → AI 分割 7 種顱顏結構 → 3D 即時檢視與呼吸道四分段</sub>
</p>
-->

---

## ⚡ About Me

```python
class WeiPengChang:
    role       = "3D Medical Imaging AI × Full-Stack Engineer"
    based_in   = "Taiwan 📍"
    research   = ["CBCT multi-organ segmentation",
                  "Semi-supervised learning (nnU-Net + ST++)",
                  "Standardized 4-region airway analysis"]
    shipped    = ["SurgiSlicer", "SkullMaster", "Dental Lab", "PyClassGPT",
                  "Fire Alarm Monitor App", "Floor-Plan Equipment Counter"]
    awards     = ["🏆 ICEIB 2026 Best Conference Paper",
                  "🌍 IDS 2025 Cologne Exhibitor"]
    stack      = {
        "ai":       ["PyTorch", "nnU-Net", "3D Slicer", "VTK"],
        "backend":  ["FastAPI", "Django", "Flask", "Supabase"],
        "frontend": ["Vue.js", "React", "React Native", "Three.js"],
        "devops":   ["AWS EC2", "Cloudflare", "Docker", "Git"],
        "iot":      ["ESP32"],
    }

    def motto(self):
        return "AI 不只要在論文裡準，還要在診間裡用得上。"
```

---

## 🚀 Projects

### 🧪 Medical AI & 3D

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🩻 SurgiSlicer</h3>
      <sub>醫學影像 AI 分析平台｜獨立開發</sub>
      <ul>
        <li>DICOM / NIfTI 三軸切面與 3D 體積渲染</li>
        <li>AI 分割遮罩即時轉為可 360° 旋轉量測的 3D 模型</li>
        <li>DRR 生成 + 六點標定，自動呼吸道四分段</li>
        <li>FastAPI 低延遲推論微服務</li>
      </ul>
      <code>Python</code> <code>FastAPI</code> <code>Vue.js</code> <code>3D Slicer</code>
    </td>
    <td width="50%" valign="top">
      <h3>💀 SkullMaster</h3>
      <sub>醫療 3D 雲端平台｜🌍 IDS 2025 Cologne</sub>
      <ul>
        <li>整合 CT、臉部、口內掃描的多模態 Web 3D 系統</li>
        <li>Three.js 支援 STL / PLY / Point Cloud，疊合 AI 分割</li>
        <li>組織透明度調整與 XYZ 三軸動態切片</li>
      </ul>
      <code>Vue.js</code> <code>Three.js</code> <code>FastAPI</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🦷 Dental Lab</h3>
      <sub>牙科 3D 數位協作雲端平台</sub>
      <ul>
        <li>瀏覽器內檢視高解析 3D 齒模並線上標註</li>
        <li>降採樣、幾何簡化、分批載入，順暢渲染百萬面模型</li>
        <li>Django RBAC 權限，獨立完成 AWS EC2 部署</li>
      </ul>
      <code>Vue.js</code> <code>Three.js</code> <code>Django</code> <code>AWS</code>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 PyClassGPT</h3>
      <sub>多模態智慧程式教學平台</sub>
      <ul>
        <li>Whisper 自動逐字稿，教師整理時間減少約 80%</li>
        <li>Gemini 多模態理解影片、程式碼與簡報</li>
        <li>AI 助教即時解答與除錯建議</li>
      </ul>
      <code>Python</code> <code>Whisper</code> <code>Gemini</code>
    </td>
  </tr>
</table>

### 🏢 Industry Work

<sub>🔒 公司專案，基於保密不公開原始碼與內部畫面</sub>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🚒 火災警報監控 App</h3>
      <sub>消防 IoT 行動應用｜✅ 已上架 App Store</sub>
      <ul>
        <li>以 ESP32 擷取消防受信總機訊號</li>
        <li>火警即時推播與警報視窗</li>
        <li>樓層平面圖標示火警與離線範圍</li>
        <li>多場域總覽與迴路狀態監控</li>
      </ul>
      <code>React Native</code> <code>ESP32</code> <code>IoT</code>
    </td>
    <td width="50%" valign="top">
      <h3>📐 消防設備自動計數系統</h3>
      <sub>平面圖 PDF 辨識｜交付客戶使用</sub>
      <ul>
        <li>取代人工逐一清點，單一區域從小時縮短至分鐘</li>
        <li>自動統計各棟別、樓層設備，避免人工漏數與重複計算</li>
        <li>直接產出法定數量表（Word／Excel／PDF）</li>
        <li>人機協作覆核，未知圖示標註一次即自動學會</li>
      </ul>
      <code>Python</code> <code>Flask</code> <code>PyMuPDF</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛒 採購追蹤系統</h3>
      <sub>企業內部工具</sub>
      <ul>
        <li>追蹤每筆採購的收貨、付款與發票狀態</li>
        <li>取代人工表單對帳</li>
      </ul>
      <code>Supabase</code> <code>Cloudflare</code>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 公司官方網站</h3>
      <sub>企業形象網站</sub>
      <ul>
        <li>重新設計視覺與資訊架構</li>
        <li>完成網域 DNS 設定與正式上線</li>
      </ul>
      <code>React</code> <code>DNS</code>
    </td>
  </tr>
</table>

---

## 📄 Publications

> **Semi-Supervised Airway Segmentation in CBCT Using an Enhanced No-New-Net Framework**  
> Yen-Kun Lin, **Wei-Peng Chang\***, Han-Jen Hsu, Wan-Lung Yang  
> *Engineering Proceedings* 2026, 159(1), 16 · 🏆 **ICEIB 2026 Best Conference Paper Award**  
> [![DOI](https://img.shields.io/badge/DOI-10.3390%2Fengproc2026159016-3d59a1?style=flat-square)](https://doi.org/10.3390/engproc2026159016)

<details>
  <summary>🔍 研究重點</summary>

- nnU-Net × ST++ Teacher-Student 架構，自動篩選高可信偽標籤再訓練
- 四段氣道分割 Dice **96.4%～99.1%**，氣道標註時間減少 **89%**

</details>

> **An Enhanced Semi-Supervised Framework for Simultaneous Craniomaxillofacial Multi-Organ and Airway Segmentation in CBCT**  
> Han-Jen Hsu†, **Wei-Peng Chang†**, Yen-Kun Lin\*, Wan-Lung Yang, Yu-Hsun Kao　<sub>† Co-first authors</sub>  
> *Journal of Dental Sciences* · ![Under Review](https://img.shields.io/badge/Under_Review-e0af68?style=flat-square)

<details>
  <summary>🔍 研究重點</summary>

- 以 144 筆 CBCT 同時分割上顎骨、下顎骨、鼻竇、神經管、牙冠、牙根與呼吸道共 **7 種結構**
- 半監督模型全面優於全監督基準；呼吸道 Dice 0.892 → **0.929**，HD95 降低 **33.4%**
- 單一個案從人工 8～16 小時縮短至約 **8 分鐘**

</details>

> **🎓 碩士論文｜結合 nnU-Net 與 ST++ 半監督式學習之 CBCT 頭顱特徵器官分割**  
> 國立虎尾科技大學 資訊管理系碩士班 · 2026

<details>
  <summary>🔍 研究重點</summary>

- 下顎骨 Dice **0.9892**、鼻竇 **0.985**、上顎骨 **0.974**，超越近年同類研究
- 自研 SurgiSlicer 平台，整合 DRR 生成與六點標定，自動完成呼吸道四分段

</details>

---

## 🧭 Journey

- **2026**　🚒 消防科技領域全端工程師：開發火警監控 App、平面圖設備自動計數系統等產品
- **2026**　🎓 國立虎尾科技大學 資管碩士　·　🏆 ICEIB 2026 Best Paper　·　📄 JDS 投稿審閱中
- **2025**　🌍 SkullMaster 登上德國科隆 IDS 國際牙科展
- **2023**　📱 軟體研發實習：主導首款 iOS App 開發上架
- **2020**　💻 嶺東科技大學 資管系，踏入軟體開發

---

## 🛠️ Tech Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,django,flask,vue,react,threejs,js,swift,cs,cpp,java,mysql,mongodb,supabase,aws,cloudflare,docker,git,qt&perline=11&theme=dark" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/nnU--Net-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ST++-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/3D_Slicer-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/VTK-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/DICOM_%2F_NIfTI-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/STL_%2F_PLY_%2F_Point_Cloud-1a1b27?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ESP32_IoT-1a1b27?style=for-the-badge"/>
</p>

---

## 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ZHANG-WP&show_icons=true&theme=tokyonight&hide_border=true" width="48%" />
  <img src="https://streak-stats.demolab.com/?user=ZHANG-WP&theme=tokyonight&hide_border=true" width="48%" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ZHANG-WP&theme=tokyo-night&hide_border=true&area=true" width="97%" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=ZHANG-WP&theme=tokyonight&no-frame=true&row=1&column=6" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ZHANG-WP/ZHANG-WP/output/github-snake-dark.svg" width="97%" />
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:3d59a1,45:24283b,100:0d1117&height=120&section=footer" />
