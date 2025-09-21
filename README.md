# 💳 Fraud Detection ML

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0%2B-orange)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**Обнаружение мошеннических операций с помощью машинного обучения** — система, способная выявлять подозрительные транзакции с точностью 83%.

## 📊 Результаты

| Метрика | Значение | Описание |
|---------|----------|----------|
| **Recall** | `0.83` | Обнаруживаем 83% мошеннических операций |
| **Precision** | `0.87` | Всего 13% ложных срабатываний |
| **F1-Score** | `0.85` | Идеальный баланс точности и полноты |

## 🎯 Ключевые особенности

### 🔍 Бизнес-инсайты
- **+38% к сумме** — мошеннические операции крупнее
- **58.7% ночью** — основная активность с 22:00 до 6:00  
- **Пик в 11:00** — утренний всплеск мошенничества

### 🛠 Технические достижения
- Работа с **экстремальным дисбалансом** (0.17% мошенничества)
- **SMOTE** для синтетического oversampling
- **Временные фичи** — анализ временных паттернов
- **Random Forest** с оптимизацией гиперпараметров

## 📁 Структура проекта
fraud-detection-ml/  
├── 📓 notebooks/  
│ └── fraud_detection_analysis.ipynb # Полный анализ и обучение  
├── 📦 artifacts/  
│ ├── best_model.pkl # Обученная модель  
│ └── model_metadata.pkl # Метаданные модели  
├── 📊 data/  
│ └── creditcard.csv # Исходные данные  
├── 📋 requirements.txt # Зависимости  
└── 📖 README.md # Документация  

## 🚀 Быстрый старт

### 1. Установка зависимостей
```bash
pip install -r requirements.txt
```
### 2. Запуск анализа
```bash
jupyter notebook notebooks/fraud_detection_analysis.ipynb
```
### 3. Использование модели
```python
import joblib

# Загрузка модели
model = joblib.load('artifacts/best_model.pkl')

# Предсказание
predictions = model.predict(new_data)
```

## 📈 Данные
Датасет: [Credit Card Fraud Detection от Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) от Kaggle

| Характеристика | Значение | 
|---------|----------|
| **Операций** | `284,807` | 
| **Мошенничеств** | `492 (0.17%)` | 
| **Признаков** | `31 (V1-V28 + Time + Amount)` | 
| **Тип задачи** | `Бинарная классификация` | 

## 🧮 Методы борьбы с дисбалансом
### ⚖️ SMOTE (Synthetic Minority Oversampling)
```python
from imblearn.over_sampling import SMOTE

smote = SMOTE(random_state=42)
X_resampled, y_resampled = smote.fit_resample(X_train, y_train)
```
### 📊 Результаты обработки
| Этап | Нормальные | Мошеннические | Соотношение |
|---------|----------|----------|----------|
| **До SMOTE** | `227,451` | 394 | 577:1 |
| **После SMOTE** | `227,451` | 227,451 | 1:1 |

## 👥 Автор
### **Швед Максим Петрович**

GitHub: @doomer2009

LinkedIn: [me >>](https://www.linkedin.com/in/%D1%88%D0%B2%D0%B5%D0%B4-%D0%BC%D0%B0%D0%BA%D1%81%D0%B8%D0%BC/)