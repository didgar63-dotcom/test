# برنامه ارزیابی مدل‌های هوش مصنوعی (v1)

## سنجه‌ها
- Pricing: MAPE, SMAPE, P50/P90 error
- Authenticity: Precision/Recall/F1, ROC-AUC
- Uncertainty: Prediction interval coverage probability (PICP), width
- Latency: p50/p95 end-to-end
- Drift: Population Stability Index (PSI)

## پروتکل‌ها
- Cross-validation طبقه‌ای بر اساس دسته‌ی کالا
- Holdout زمانی برای کالاهای جدید
- Adversarial set (تصاویر استوک/فیک/AI-generated)
- Human-in-the-loop برای موارد نامطمئن (threshold)

## توضیح‌پذیری
- Feature attributions (SHAP-like)
- Evidence list: الگوهای بصری/نشانه‌های سریال/تطابق بازار
- Counterfactual tips: چگونه قیمت/اعتماد را بهبود دهیم

## ایمنی و سوگیری
- پایش خطای طبقات خاص (نو/دست‌دوم/برندهای کم‌نماینده)
- تعادل نمونه‌ها و reweighting