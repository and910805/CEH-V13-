# CEH v13 應試心得｜2025 年 7 月

我用約一個月至一個半月準備這次考試，其中五個週末各上一天課，共 40 小時。後來為了能在零碎時間練習，我做了一個 LINE 機器人，把出題、翻譯與錯題回顧放進同一個聊天室。

**這次結果是通過。** 下文記錄我當時的報名和應試經驗。不同考期、考場或考試方式的要求可能有變動，請以個人收到的官方通知為準。

[我的準備方式](#我的準備方式) · [個人複習筆記](https://github.com/and910805/CEHv13-) · [LINE 練習工具原始碼](https://github.com/and910805/CEH-robot)

## 證照與應試紀錄

![CEH_2E345519D3F7](https://hackmd.io/_uploads/rkp74hpLeg.png)
![image](https://hackmd.io/_uploads/HJtBEnaIgx.png)

![image](https://hackmd.io/_uploads/rk433K38ee.png)
![image](https://hackmd.io/_uploads/SyVrWi28gx.png)


---

## 我在考前會再確認的事

在正式考試前，記得完成以下步驟，避免像我一樣考完才發現資料填錯還要補救 😅

1. 前往官方考試平台 **[https://www.eccexam.com/](https://www.eccexam.com/)** 註冊帳號。
2. 註冊後將你收到的 **考試證號**（Exam Eligibility Code）輸入上去完成綁定。
3. 注意！註冊時的 **名字一定要填正確（與證件一致）**，我就是名字順序填錯，考完後還得寄信給官方請他們協助修改（雖然最後有成功）。
4. 考試當天要攜帶兩樣東西：
   - **影印一份 EC-Council 原廠寄來的考試通知信**，上面會有你的考試證號。
   - **有效證件**，我本人是帶 **護照**，官方會確認名字、照片、證件號碼。

---

## 成績資訊（Exam Score Report）

| 題目數 | 考試時間 | 成績 | 通過標準 | 結果   |
|--------|----------|------|-----------|--------|
| 125 題 | 4 小時   | 120  | 未知      | 通過 ✅ |

---

## 考後心得

這次能夠順利拿下 CEH V13 證照，真的非常開心。整體準備時間加上上課以及考古題大約花了 1~1.5 個月。  
我認為如果**只靠上課而不刷題**，會有點危險，因為考試題目偏向知識應用與情境題，細節很多。

---

## 我的準備方式

### 1. 上課內容：打基礎

我把五天課程的內容另外整理成[這份上課筆記](https://hackmd.io/@LKanFpXQTUSJayug7EHeiA/Sk3bRkqAkl)。

---

### 2. 用練習題找出盲點

我認為刷題是非常關鍵的一步。

- 熟悉題目類型與出題語氣
- 找出自己容易混淆的概念
- 模擬考試節奏與心態

---

### 3. 自製刷題工具：LINE Bot + Google Sheet + Apps Script

為了強化練習，我將整理好的考古題匯入 Google 試算表，並配合 Google Apps Script 製作了一個 LINE Bot：

![image](https://hackmd.io/_uploads/rkLyTDsLlx.png)

- 即時答題  
  ![image](https://hackmd.io/_uploads/S1AlpvoLle.png)

- 支援中英文題目  
  ![image](https://hackmd.io/_uploads/SyLz6Dj8lx.png)

- 自動隨機產生 Google 表單作為小測驗  
  ![image](https://hackmd.io/_uploads/H1Cp2PiUll.png)

我把實作整理在 [CEH-robot](https://github.com/and910805/CEH-robot)，裡面有試算表欄位示例和常用指令。可以先用自己寫的一題測試。

---

## 當時整理的複習主題

| 主題                   | 出題類型       | 建議準備方式                                 |
|------------------------|----------------|----------------------------------------------|
| Enumeration            | 工具＋協定知識 | 熟悉 SNMP、LDAP、DNS 的工具與查詢方式        |
| Web Security           | 攻擊手法題     | XSS、SQLi、XXE、CSRF 的差異與防禦手法         |
| Vulnerability Scanning | 工具題         | Nessus、Nikto、OpenVAS 的功能與應用區別       |
| Risk Management        | 理論題         | CTI 四層級（Strategic / Tactical / ...）概念 |
| Tools / Parameters     | 工具題         | 熟悉 nmap、Metasploit 常見參數與使用場景     |

以上是我當時複習的一部分，不能據此預測出題比例。

---

## 結語

這次 CEH 考試讓我收穫很多，也體會到：

> 上課是打底，刷題是關鍵，實作才是王道。

想用 LINE 複習的話，可以搭配自己的題庫使用這份[開源練習工具](https://github.com/and910805/CEH-robot)。
