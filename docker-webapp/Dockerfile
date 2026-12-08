# ============================================================
# Dockerfile — Herfa Web App (OS-2 Project)
# Base Image: nginx:alpine
# ============================================================

# 1) نستخدم nginx:alpine كـ Base Image (صغيرة الحجم ~7MB)
FROM nginx:alpine

# 2) نضيف ملفات الويب بتاعتنا فوق صورة nginx
# index.html موجود في نفس مجلد الـ Dockerfile (Build Context)
COPY index.html /usr/share/nginx/html/index.html

# (اختياري) نسخ nginx.conf مخصص لو موجود
# COPY nginx.conf /etc/nginx/conf.d/default.conf

# 3) المنفذ الافتراضي بتاع nginx
EXPOSE 80

# 4) أمر تشغيل nginx (مع وراثته من الصورة الأساسية)
CMD ["nginx", "-g", "daemon off;"]
