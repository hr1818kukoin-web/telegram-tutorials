# تبدیل ویس به متن با Whisper

## قدم‌ها

1. Python و ابزار ffmpeg را نصب کنید.
2. Whisper را نصب کنید: `pip install -U openai-whisper`
3. برای متن فارسی اجرا کنید: `whisper voice.ogg --language fa --model small --output_format txt`
4. برای زیرنویس خروجی را srt بگیرید: `whisper voice.ogg --language fa --model small --output_format srt`

## نکته‌ها

- مدل small برای شروع تعادل خوبی بین سرعت و دقت دارد.
- بدون کارت گرافیک ممکن است کند باشد.
- خروجی را با صدای اصلی مقایسه کنید؛ اسم‌ها و عددها ممکن است اشتباه شنیده شوند.

منبع: مخزن openai/whisper در GitHub
