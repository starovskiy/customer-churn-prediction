# 🛒 Customer Churn Prediction — Online Retail II

Mijozning o'tmishdagi xaridlariga qarab, u **keyingi 90 kun ichida qaytib xarid qiladimi yoki ketib qoladimi (churn)** ekanini bashorat qiluvchi ML loyiha.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Natija qisqacha

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (Dummy) | 0.565 | 0.565 | 1.000 | 0.722 | 0.500 |
| **Logistic Regression** | **0.738** | **0.747** | **0.811** | **0.778** | **0.802** |
| Random Forest | 0.713 | 0.732 | 0.775 | 0.753 | 0.785 |

5-fold cross-validation: ROC-AUC **0.79 ± 0.01** (ikkala model).

## 🎯 Biznes muammo

Yangi mijozni jalb qilish mavjudini saqlab qolishdan bir necha barobar qimmat. Agar do'kon qaysi mijozlar ketish arafasida ekanini oldindan bilsa, ularga chegirma yoki eslatma yuborib, qaytarib olishi mumkin.

## 📊 Ma'lumot

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) — Buyuk Britaniyadagi onlayn sovg'a do'konining 2 yillik tranzaksiyalari: **1 067 371 qator, 5 852 mijoz, 40+ davlat**. Yuklab olish: [`data/README.md`](data/README.md).

## 🔧 Yondashuv

### 1. Data preparing
| Qadam | Sabab |
|---|---|
| 34 335 dublikat o'chirildi | Ikki Excel varag'i 2010-12-01…09 sanalarida ustma-ust tushadi |
| `Customer ID` bo'sh qatorlar (22.8%) o'chirildi | Churn mijoz darajasida hisoblanadi |
| Bekor qilingan buyurtmalar (`C...`) olib tashlandi | Ular xarid emas |
| `Quantity ≤ 0`, `Price ≤ 0` olib tashlandi | Qaytarishlar va xato yozuvlar |
| Xizmat kodlari (`POST`, `M`, `BANK CHARGES`...) olib tashlandi | Mahsulot emas |

Natija: **776 577** toza tranzaksiya (73%).

### 2. Data analytics
<p>
<img src="images/monthly_revenue.png" width="49%">
<img src="images/weekday_hour.png" width="49%">
</p>

- Kuchli **mavsumiylik**: har yili sentyabr–noyabrda tushum keskin oshadi (Rojdestvo).
- Tushumning **84%** Buyuk Britaniyadan.
- Shanba kuni buyurtma deyarli yo'q, faol vaqt 10:00–15:00 → mijozlarning katta qismi **B2B (ulgurji)**.
- Median mijoz atigi **3 marta** xarid qilgan, oz sonli sodiq mijozlar esa yuzlab marta.

### 3. Feature engineering — leakage'siz churn ta'rifi

```
──────────── o'tmish (belgilar X) ────────────┤ cutoff ├──── 90 kun (label y) ────┤
2009-12-01                                2011-09-10                     2011-12-09
```

- **Belgilar** faqat `cutoff`dan oldingi ma'lumotdan: `recency_days`, `frequency`, `monetary` (RFM) + `tenure_days`, `avg_order_value`, `n_products`, `total_items`, `orders_last_90d`, `is_uk`.
- **Label:** `cutoff`dan keyingi 90 kunda xarid bo'lmasa → `churn = 1` (5 256 mijozdan **56.4%**).

### 4. Modellar
- **Baseline** — doim eng ko'p sinfni aytadi.
- **Logistic Regression** — `log1p` → `StandardScaler` → LR (belgilar juda qiyshiq taqsimlangan).
- **Random Forest** — 300 daraxt, `min_samples_leaf=5`.

<p>
<img src="images/roc_confusion.png" width="66%">
<img src="images/feature_importance.png" width="32%">
</p>

Eng muhim belgilar: **recency** (oxirgi xariddan beri o'tgan kun), **monetary** va xarid hajmi. Churn bo'lgan mijozlarning median recency'si **285 kun**, qolganlarniki **67 kun**.

## 💡 Xulosa
- Oddiy, tushunarli Logistic Regression Random Forest'dan qolishmaydi (ROC-AUC 0.80).
- Model churn bo'ladiganlarning **81%** ini topadi (recall).
- Amaliy foydalanish: churn ehtimoli yuqori **va** ko'p pul sarflagan mijozlar ro'yxati — marketing kampaniyasi uchun tayyor.

## 🚀 Ishga tushirish

```bash
git clone https://github.com/starovskiy/customer-churn-prediction.git
cd customer-churn-prediction
python -m venv .venv
.venv\Scripts\activate        # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
# data/online_retail_II.xlsx ni yuklab qo'ying (data/README.md)
jupyter notebook notebooks/churn_prediction.ipynb
```

## 📁 Tuzilma
```
├── notebooks/
│   └── churn_prediction.ipynb   # to'liq tahlil: EDA → tozalash → features → model
├── data/
│   └── README.md                # datasetni yuklab olish yo'riqnomasi
├── images/                      # README grafiklari
├── requirements.txt
└── README.md
```

## 🛣️ Keyingi qadamlar
- [ ] Gradient boosting (HistGradientBoosting / LightGBM)
- [ ] Hyperparameter tuning (GridSearchCV / Optuna)
- [ ] Classification threshold'ni biznes maqsadiga moslash
- [ ] Bir nechta cutoff bilan vaqtga asoslangan validatsiya
- [ ] SHAP bilan model tushuntirish
